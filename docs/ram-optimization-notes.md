# RAM Optimization Notes (16 GB Apple Silicon)

Analysis of 23 local runs (`runs/*/baremetal.log`, `console=series-s`, Apple M2 Pro 16 GB, `recommended_working_set_mib=12124`, `title_memory_mib=7776`) and the resulting launch recommendations and `perf` branch changes.

## 1. Where Memory Goes in 16 GB Runs

In `BAREMETAL_TRACE_MEMORY` runs on arm64 (`20261203-003531`, `20261203-004205`) with texture budgeting off:

| Bucket | Observed Size | Notes |
|---|---:|---|
| Title memory pools | 7,754 MiB mapped (6,732–7,754 MiB resident) | 41 pools wrapped as Metal buffers |
| Host Metal texture copies | 4,057–5,032 MiB (27k–32k textures) | 89–93% marked `in use` by descriptor heaps |
| — Memory-only sampled textures | 2,303–3,298 MiB (26k–31k copies) | Includes 8,441–9,919 identical-byte copies (268–521 MiB) and 3,292–4,384 blank copies |
| — Render targets & depth | 1,443–1,462 MiB (792–795 copies) | Includes 352 depth textures (362 MiB) and ~1.08 GiB colour targets |
| — GPU-written & UAV | 290 MiB | 399–403 copies |
| Host `malloc` heap | 2,089–2,107 MiB in use / 2,537–2,541 MiB held | Title's own CRT heap is 0 MiB; driven by `MTLBinaryArchive`s, Metal compiler/PSO state, and prewarmed DXIL |
| Span buffers | 292–380 MiB | 87–190 stitched span buffers |
| Process footprint / swap | 12.8–13.4 GiB footprint, ~10.9 GiB compressed/swapped | Exceeds Metal's 12,124 MiB working set and triggers `kIOGPUCommandBufferCallbackErrorOutOfMemory` |

## 2. Recommended Launch Switches for 16 GB Macs

These existing switches in [switches.md](switches.md) were off in the OOM traces and directly target the largest buckets:

```bash
BAREMETAL_TARGETS_IN_TITLE=1 \
BAREMETAL_METAL_TEXTURE_BUDGET_MB=1536 \
BAREMETAL_COLD_HEAP_EVICT=1 \
BAREMETAL_SPAN_PRUNE=1 \
BAREMETAL_PLACED_SHARE=1
```

Key interactions observed in the logs:

- **`BAREMETAL_METAL_TEXTURE_BUDGET_MB` needs `BAREMETAL_COLD_HEAP_EVICT=1`:** In `20261203-005424` (`texture_budget_mib=1536` without `BAREMETAL_COLD_HEAP_EVICT=1`), `metal_mb` still reached `12,185 MiB` because 89–93% of texture bytes remain referenced by descriptor heap entries (`in use`). `keep_to_budget()` skips `texture_in_use(key)` textures unless `BAREMETAL_COLD_HEAP_EVICT=1` is enabled.
- **`BAREMETAL_TARGETS_IN_TITLE=1`:** Backs single-level 2D colour render targets over the title's pool buffers instead of allocating ~1.08 GiB of separate host Metal textures.
- **`BAREMETAL_SPAN_PRUNE=1`:** Retires idle unreferenced stitched span buffers beyond 64 (observed at 292–380 MiB with pruning off).
- **`BAREMETAL_PLACED_SHARE=1`:** Shares placed views over GPU-written textures (`152` same-range / `226` same-start overlaps observed with `keys sharing another's copy = 0`).
- **Keep `BAREMETAL_METAL_RESIDENCY_SETS` unset (or `0`) on 16 GB Macs:** Setting `BAREMETAL_METAL_RESIDENCY_SETS=1` (as in [2-best-picture.json](../apps/macos-launcher/presets/2-best-picture.json)) pinned `heap_set_mb=11,359 MiB` in residency sets in `20261203-005424`, which ended with exit code `137`. Leaving it unset uses `useResource` per encoder and avoids pinning the entire heap.

## 3. Shader Cache Maintenance

- Each run opens all `.metalarchive` files in `~/.cache/baremetal/cache/native-shaders/metal/` up to the archive cap.
- Before the `perf` branch cap scaling, 69 `.metalarchive` files totaled **1,971.4 MiB** on disk (nearly the 2 GiB cap), inflating `malloc` and `MALLOC_LARGE` on every launch.
- Clearing stale `.metalarchive` files from older runs/commits keeps archive memory minimal:
  ```bash
  rm -f ~/.cache/baremetal/cache/native-shaders/metal/pipelines-*.metalarchive
  ```

## 4. Code-Side RAM Reductions (`perf` branch)

1. **Scaled `MTLBinaryArchive` caps on ≤16 GiB Macs** (`crates/baremetal-metal/src/archive.rs`):
   - `archive_limits(physical_memory)` caps loaded archives at **256 MiB / 8 files** on ≤16 GiB hosts (down from 2 GiB / 64 files on ≥24 GiB hosts).
2. **Disk-only prewarm for `first_binds` & release of compiled DXIL** (`crates/baremetal-gpu/src/pipeline.rs`, `crates/baremetal-gpu/src/native/glue.rs`):
   - `keeps_translation` no longer keeps `first_binds` DXIL (~220–243 MiB across ~6,600 shaders) resident in RAM when the disk cache is enabled.
   - `Shader::release_native()` drops standalone `HostShader` DXIL and `Shader::release_linked()` drops `Linked` mesh+pixel DXIL once Metal pipeline compilation succeeds, while keeping refusals cached and `native_ready()` true.
3. **Content-hash & blank texture sharing with copy-on-write** (`crates/baremetal-gpu/src/native/textures.rs`, `title.rs`):
   - Memory-only sampled textures with identical `(dim, format, width, height, depth_or_layers, mips, swizzle, content_hash)` (including blank uploads) share a single `Rc<B::Texture>` via `Title::content_pool` and count zero extra bytes on borrowers, with automatic copy-on-write if backing memory mutates.
4. **Faster covered reclamation & idle unshown RT/depth eviction** (`crates/baremetal-gpu/src/native/textures.rs`):
   - `give_up_covered()` sweeps `4 * COVERED_CHECKS` entries per sync while over the texture budget.
   - `keep_to_budget()` evicts unshown, unreferenced render-target and depth textures idle for at least 512 submissions past a retired GPU epoch when memory-only evictions do not reach the target free size, and shrinks `probe_buf` back to 1 MiB if it grew past 4 MiB.
5. **Automatic ≤16 GiB low-memory defaults & preset fix** (`crates/baremetal-metal/src/metal.rs`, `baremetal-gpu/src/native/`, `apps/macos-launcher/presets/2-best-picture.json`):
   - On Macs with ≤16 GiB RAM (`baremetal_metal::low_memory_host()`), `BAREMETAL_METAL_TEXTURE_BUDGET_MB=1536`, `BAREMETAL_COLD_HEAP_EVICT=1`, `BAREMETAL_SPAN_PRUNE=1`, `BAREMETAL_TARGETS_IN_TITLE=1`, and `BAREMETAL_PLACED_SHARE=1` now default on unless explicitly overridden via environment variables.
   - Removed `"BAREMETAL_METAL_RESIDENCY_SETS": "1"` from `apps/macos-launcher/presets/2-best-picture.json` so 16 GiB Macs do not pin ~11.3 GiB in residency sets.
