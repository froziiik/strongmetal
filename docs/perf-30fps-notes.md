# 30 FPS Optimization Notes (16 GB Apple Silicon)

Frame-time analysis from the latest arm64 runs (`runs/20261203-003531`, `runs/20261203-004205`, M2 Pro 16 GB, Series S profile) and the defaults enabled on the `perf` branch to target playable 30 FPS (`<= 33.3 ms` frame time).

## 1. Frame-Time Bottlenecks Observed

| Metric (Late-Frame Median) | `20261203-003531` | `20261203-004205` | Target for 30 FPS |
|---|---:|---:|---:|
| `wall` | 48.3 ms (20.7 FPS) | 45.9 ms (21.8 FPS) | <= 33.3 ms |
| `gpu_union` | 48.1 ms | 45.7 ms | <= 33.3 ms |
| `cpu_union` | 12.6 ms | 9.8 ms | < 12 ms |
| `cb_latency` | 296.4 ms | 288.9 ms | lower queue depth |

The workload is GPU-bound (`gpu_union` ~46–48 ms) with secondary CPU title-lock / submission latency overhead.

## 2. Defaults Enabled on `perf` (`apply_perf_defaults` in `apps/baremetal/src/main.rs`)

All switches below are applied at startup in `apps/baremetal/src/main.rs` when unset in the environment, and can still be explicitly disabled by setting `=0`:

### GPU & Shader Pipeline
- **`BAREMETAL_NATIVE_F16=1`** (`baremetal-gpu/src/native/shaders.rs`): Uses native 16-bit half FMad operations (`dx.op.tertiary.f16`) instead of widening to f32 and narrowing back (~10% GPU frame-time reduction on Apple Silicon).
- **`BAREMETAL_SHADER_OPT=0x36DC0`** (`baremetal-shader/src/emit/lower/shader_opt.rs`): Enables all exact semantics-preserving translator speed-ups (`64 | 128 | 256 | 1024 | 2048 | 8192 | 16384 | 65536 | 131072`: wide scalar loads, quad ops, paired compute, lockstep barrier reduction, fast math/flush, grouped dynamic-offset loads, single dynamic min3/max3 zero fixup, shared LDS read barriers).
- **`BAREMETAL_MSC_TARGET=1`** (`baremetal-metal/src/msc.rs`): Targets the local Mac's Apple GPU family and macOS version in `libmetalirconverter`.
- **`BAREMETAL_MERGE_SAME_TARGETS=1`** (`baremetal-gpu/src/native/host.rs`): Merges adjacent render passes on the same texture levels through distinct view objects.
- **`BAREMETAL_DEPTH_CLEAR_SKIP_UNUSED_PLANE=1`** (`baremetal-metal/src/gfx.rs`): Omits untouched depth or stencil planes during standalone clears.
- **`BAREMETAL_PRIVATE_TARGETS=256`** (`baremetal-metal/src/metal.rs`): Uses GPU-only `StorageModePrivate` (enabling lossless framebuffer compression) for colour render targets `>= 256` px wide.
- **`BAREMETAL_TEXBUF_WINDOW=1`** (`baremetal-metal/src/metal.rs`): Shares Metal texture buffers across read-only typed buffer views within 256-element windows.
- **`BAREMETAL_TEXTURE_DROP_TOP_MIP=1` & `BAREMETAL_TEXTURE_VOLUME_MIPS=1`** on ≤16 GiB hosts (`baremetal-gpu/src/native/textures.rs`, `volume_mips.rs`): Cuts texture bandwidth and memory pressure on 16 GiB Macs.

### CPU Lock Contention & Frame Pacing
- **`BAREMETAL_PACKET_PREP=1`** (`baremetal-gpu/src/native/packet_prep.rs`): Prepares immutable command payloads off the `TITLE` lock.
- **`BAREMETAL_FRAME_GENERATION_OVERLAP=1`** (`baremetal-core/src/frame_overlap.rs`): Bounds live frame generations at two, cutting command-buffer queueing latency (`cb_latency`).
- **`BAREMETAL_PREWARM_COMPUTE_REUSE=1`** (`apps/baremetal/src/warm.rs`): Reuses prepared compute pipelines by source digest during startup warm-up.

## 3. Optional Upscaling & Lift-Time Recommendations

- **First run after updating `perf`:** Because `BAREMETAL_NATIVE_F16`, `BAREMETAL_SHADER_OPT`, and `BAREMETAL_MSC_TARGET` change the shader cache keys, the first run will re-translate and re-convert shaders into the cache; measure FPS on the second run once warm.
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
