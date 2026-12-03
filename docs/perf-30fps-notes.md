# 30 FPS Optimization Notes (16 GB Apple Silicon)

Frame-time analysis from the latest arm64 runs (`runs/20261203-003531`, `runs/20261203-004205`, M2 Pro 16 GB, Series S profile) and the defaults enabled on the `perf` branch to target playable 30 FPS (`<= 33.3 ms` frame time).

## 1. Frame-Time Bottlenecks Observed

While late-run loading/intro frames had medians of 45.9–48.3 ms, filtering specifically for **world frames (`draws >= 50`)** in `20261203-003531` (`n=7`) and `20261203-004205` (`n=18`) revealed the true bottlenecks:

| Metric (World Frames `draws >= 50` Median) | `20261203-003531` | `20261203-004205` | Root Cause |
|---|---:|---:|---|
| `wall` | 31,596 ms | 20,940 ms | Swap/OOM + Metal `useResource` + `TITLE` lock |
| `gpu_union` | 30,905 ms | 15,352 ms | 118–193 render + 100–129 compute passes/frame |
| `cpu_union` | 7,325 ms | 3,414 ms | `enc_compute`/`enc_render` + `mirror` + `execute` |
| `lock_held` / `lock_wait` (`lock_takes`) | 7,536 / 11,504 ms (32,463) | 3,598 / 7,191 ms (20,993) | `hold_sync`, `hold_timer` (1 ms poll), `hold_list` |
| `enc_compute` / `enc_render` | 1,295 / 643 ms | 634 / 195 ms | Per-encoder `useResource` (5.28M calls in `005424`) |
| `mirror` (`mirrors`) | 439 ms (166,204) | 199 ms (68,419) | Descriptor cache evictions (`8192`) + `kernel_reads` |
| `kernel_reads` | 237,177 | 135,075 | `mach_vm_read_overwrite` syscalls (`PLAIN_READS=0`) |
| `alloc_mib` | 13,248 MiB (20 OOMs) | 12,399 MiB (20 OOMs) | Uncapped textures/archives/DXIL on 16 GB |

## 2. Code-Level Optimizations Implemented on `perf`

- **Per-encoder `useResource` deduplication & batching (`crates/baremetal-metal/src/gfx.rs`)**:
  - Added `UsedResources` tracking per compute and render encoder (`encode_compute`, `encode_render`), deduplicating `d.resources`, `StaticSamplers::table`, `d.indirect`, `d.vertex_buffers`, `d.index_buffer`, and gate record/count buffers by `(ptr, usage, stages)` so a resource already covered in the encoder skips redundant Metal `useResource` calls.
  - Batched per-dispatch/per-draw `d.resources` and gate buffers into single `useResources_count_usage` / `useResources_count_usage_stages` calls instead of one ObjC call per buffer.
  - Verified with unit test `gfx::unaligned_typed_view_tests::used_resources_deduplicates_subset_and_upgrades_superset`.
- **Zero-alloc Metal encoding & state deduplication (`crates/baremetal-metal/src/gfx.rs`, `metal.rs`)**:
  - Added reusable `EncoderScratch` on `Metal` (`UsedResources`, `res_batch`, `root_scratch`) so compute and render passes avoid per-pass hash-map/vector heap allocations.
  - Replaced per-draw `Vec<u8>` allocation and `table.gpuAddress()` ObjC call in `StaticSamplers::args` with `StaticSamplers::args_into` using cached `gpu_address` and `root_scratch` (verified by `patch_static_sampler_args_reuses_scratch_and_extends_if_short`).
  - Added `index_type` and `vertex_buffers` state deduplication to `SentRender` to skip redundant `setVertexBytes` (`UNIFORMS`) and `setVertexBuffer_offset_atIndex` calls.
- **`PoolTable` `RwLock` & `fast_hash` signature cache (`crates/baremetal-gpu/src/native/memory.rs`)**:
  - Switched `PoolTable.inner` from `Mutex` to `RwLock` and moved the `signature()` cache to a separate `Mutex` with `fast_hash::HashMap` so concurrent `read_plain`, `resolve`, `resolve_prefix`, and `signature` calls across `PROBES_ASYNC`, `TEXTURE_HELPERS`, and `PACKET_PREP` workers no longer serialize against each other.
  - Verified with `concurrent_plain_reads_and_signatures_stay_consistent`.

## 3. Defaults Enabled on `perf` (`apply_perf_defaults` in `apps/baremetal/src/main.rs`)

All switches below are applied at startup in `apps/baremetal/src/main.rs` when unset in the environment, and can still be explicitly disabled by setting `=0`:

### GPU & Shader Pipeline
- **`BAREMETAL_NATIVE_F16=1`** (`baremetal-gpu/src/native/shaders.rs`): Uses native 16-bit half FMad operations (`dx.op.tertiary.f16`) instead of widening to f32 and narrowing back (~10% GPU frame-time reduction on Apple Silicon).
- **`BAREMETAL_SHADER_OPT=0x36DC0`** (`baremetal-shader/src/emit/lower/shader_opt.rs`): Enables all exact semantics-preserving translator speed-ups (`64 | 128 | 256 | 1024 | 2048 | 8192 | 16384 | 32768 | 65536 | 131072`: wide scalar loads, quad ops, paired compute, lockstep barrier reduction, fast math/flush, grouped dynamic-offset loads, saturating casts, single dynamic min3/max3 zero fixup, shared LDS read barriers).
- **`BAREMETAL_MSC_TARGET=1`** (`baremetal-metal/src/msc.rs`): Targets the local Mac's Apple GPU family and macOS version in `libmetalirconverter`.
- **`BAREMETAL_AMBIENT_SKY_ONCE=1`** & **`BAREMETAL_SHADER_PARTICLE_LOCAL_WAVES=1`**: Computes constant ambient sky lighting once per pass and uses SIMD-group reduction for the particle light atlas.
- **`BAREMETAL_PREWARM_COMPUTE_REUSE=1`** (`apps/baremetal/src/warm.rs`): Reuses prepared compute pipelines by source digest during startup warm-up.
- **`BAREMETAL_GRAPHICS_BUDGET_MS=4`**: Caps non-screen Metal graphics pipeline waits per frame after frame 300.

### Metal Pass, Barrier & Residency Optimizations
- **`BAREMETAL_MERGE_SAME_TARGETS=1`** (`baremetal-gpu/src/native/host.rs`) & **`BAREMETAL_METAL_FOLD_RENDER_CLEARS=1`**: Merges adjacent render passes on the same texture levels and folds full clears into the next draw pass.
- **`BAREMETAL_DEPTH_CLEAR_SKIP_UNUSED_PLANE=1`** (`baremetal-metal/src/gfx.rs`): Omits untouched depth or stencil planes during standalone clears.
- **`BAREMETAL_BARRIER_LEGACY_READ_ONLY=1`** & **`BAREMETAL_BARRIER_OWNERSHIP=1`**: Elides legacy read-only barriers and marks `DISCARD`/`UNDEFINED` textures GPU-owned to skip stale uploads.
- **`BAREMETAL_FENCE_ON_BARRIER=1`** & **`BAREMETAL_FENCE_CLEAR_BLIT_WAVES=1`**: Chains passes with two-wave fence lists so compute and render passes overlap.
- **`BAREMETAL_METAL_RESIDENCY_SETS=heap`**: Uses per-heap `MTLResidencySet`s on command buffers instead of per-encoder `useResource` across 37k heap entries (safe on 16 GB Macs alongside the `1536 MiB` texture budget + cold eviction).
- **`BAREMETAL_PRIVATE_TARGETS=256`** (`baremetal-metal/src/metal.rs`): Uses GPU-only `StorageModePrivate` (enabling lossless framebuffer compression) for colour render targets `>= 256` px wide.
- **`BAREMETAL_TEXBUF_WINDOW=1`** (`baremetal-metal/src/metal.rs`): Shares Metal texture buffers across read-only typed buffer views within 256-element windows.
- **`BAREMETAL_METALFX_FRAME_INTERPOLATION=1`**: Activates MetalFX frame interpolation once real FPS reaches 25+.
- **`BAREMETAL_TEXTURE_DROP_TOP_MIP=1` & `BAREMETAL_TEXTURE_VOLUME_MIPS=1`** on ≤16 GiB hosts (`baremetal-gpu/src/native/textures.rs`, `volume_mips.rs`): Cuts texture bandwidth and memory pressure on 16 GiB Macs.

### CPU, Mirroring, Texture Sync & Lock-Contention Optimizations
- **`BAREMETAL_PLAIN_READS=1`**: Reads small title-memory ranges directly from pool mappings instead of `mach_vm_read_overwrite` syscalls (~10x faster per read).
- **`BAREMETAL_MIRROR_CACHE_KEEP=1`**, **`BAREMETAL_MIRROR_CACHE_LIMIT=32768`**, **`BAREMETAL_FAST_HASH=1`**, **`BAREMETAL_DESCRIPTOR_BATCH_SYNC=1`**: Preserves unaffected cached mirrors across pool-table updates, avoids cache thrashing past 8,192 descriptors, and batches descriptor syncs.
- **`BAREMETAL_PACKET_PREP=1`** & **`BAREMETAL_FRAME_GENERATION_OVERLAP=1`**: Prepares command payloads off the `TITLE` lock and bounds live frame generations at two.
- **`BAREMETAL_PROBES_ASYNC=1`**, **`BAREMETAL_PROBE_PER_FRAME=1`**, **`BAREMETAL_TEXTURE_HELPERS=1`**: Moves texture probe reads off the critical path onto worker threads with a shared per-frame budget.
- **`BAREMETAL_UAV_DECLARED_ONLY=1`** & **`BAREMETAL_WRITTEN_BEFORE_SYNC=1`**: Tracks only shader-declared UAV writes and stops taking title memory earlier.
- **`BAREMETAL_TIMER_COALESCE_PUMP=1`** & **`BAREMETAL_TIMER_COMPLETION_WAKE=1`**: Coalesces empty 1 ms timer pumps and wakes the progress thread on Metal completion.
- **`BAREMETAL_DSTORAGE_REUSE_FILE_INPUT=1`**, **`BAREMETAL_NATIVE_NO_APPNAP=1`**, **`BAREMETAL_TITLE_QOS=all`**: Reuses DirectStorage decompression buffers, prevents macOS App Nap throttling, and promotes title threads to user-interactive QoS.

## 4. Verification & Benchmarking Notes

- Headless verification runs (`20261203-110332` and `20261203-111407`) completed with **0 GPU errors** and **0 OOMs** while warming the new `NATIVE_F16=1 + SHADER_OPT=0x36dc0` shader cache (19,098+ shaders cached on disk).
- **Important:** Because `BAREMETAL_NATIVE_F16`, `BAREMETAL_SHADER_OPT`, and `BAREMETAL_MSC_TARGET` change the shader cache key, let the initial warm-up finish and run a clean standalone benchmark (with no other 3D game running in the background) to measure steady-state uncontended FPS.
- **MetalFX Upscaling / Frame Interpolation (if needed for >30 FPS):**
  - `BAREMETAL_UPSCALER=9` enables FidelityFX + MetalFX Spatial upscaling.
  - `BAREMETAL_METALFX_FRAME_INTERPOLATION=1` enables MetalFX frame interpolation when base FPS reaches >= 25 FPS.
- **Lift-Time Arm64 Flags (re-lifting the executable for faster CPU execution):**
  ```bash
  BAREMETAL_LIFT_HOST_CPU=1 \
  BAREMETAL_LIFT_FIXED_BASE=1 \
  BAREMETAL_LIFT_ABI_SPILL=1 \
  BAREMETAL_LIFT_WRITE_SPILL=1 \
  BAREMETAL_LIFT_FPCR_AH=1 \
  BAREMETAL_LIFT_HOST_LIB=1 \
  BAREMETAL_LIFT_TSO=relaxed
  ```
