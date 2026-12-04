<h1 align="center">StrongMetal</h1>

<p align="center">
A performance-focused fork of <b>BareMetalVI</b> — running a console title <b>natively</b> on Apple Silicon.<br>
No Wine, no CrossOver, no Game Porting Toolkit. Lifted arm64 code in-process, graphics straight to Metal.
</p>

<p align="center">
<img alt="Apple Silicon M1 or newer" src="https://img.shields.io/badge/Apple%20Silicon-M1%2B-555555">
<img alt="macOS 15 or newer" src="https://img.shields.io/badge/macOS-15%2B-blue">
<img alt="16 GB Mac Tuned" src="https://img.shields.io/badge/16%20GB%20Mac-tuned-2ea44f">
<img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-informational">
</p>

> [!IMPORTANT]
> No files from the title are stored here, ever. Everyone runs against their own legally obtained copy.

## About this fork

**StrongMetal** is a fork of [BareMetalVI](https://github.com/BareMetalVI/BareMetalVI) (`fork` branch) focused on **Apple Silicon performance, 16 GB unified-memory stability, correctness backports, and macOS Launcher quality-of-life improvements**.

While the project is rebranded as **StrongMetal**, the underlying Rust crates (`baremetal*`), binary (`baremetal`), and environment switches (`BAREMETAL_*`) keep their upstream names so patches and docs remain compatible with upstream.

### What StrongMetal adds over upstream

#### Performance & 16 GB Mac tuning
- **Out-of-the-box performance defaults** (`apps/baremetal/src/main.rs`): enables native `f16`, warm-cache shader optimization (`BAREMETAL_SHADER_OPT=0x36dc0`), Metal Shader Converter targeting, render pass merging, unused depth-plane clear skipping, private render targets, `BAREMETAL_PLAIN_READS`, `BAREMETAL_FAST_HASH`, packet prep, frame-generation overlap, DirectStorage file-input reuse, AppNap opt-out, and title thread QoS.
- **Dedicated `<= 16 GiB` low-memory profile**: disables `MTLResidencySet` on 16 GB Macs (`BAREMETAL_METAL_RESIDENCY_SETS=0`) to prevent macOS `IOGPUGroupMemory` kernel panics, caps the Metal texture budget at 512 MiB with top-2 mip dropping and reduced volume mips, caps the window at `854x480`, uses disk-only prewarm, and releases linked DXIL after compilation.
- **Opt-in extreme RAM optimization switch (`BAREMETAL_EXTREME_RAM_OPT=1`)**: enables `1280x720` output at `0.5x` render scale, 32 MB/s texture scanning, and zero-RAM kept shader containers (drops already-persisted raw GFX10 shader bytes from RAM) for maximum memory headroom on constrained Macs.
- **Lower CPU & Metal encoding overhead**:
  - Switched `PoolTable` to `RwLock` and added multi-chunk `read_plain` across non-contiguous pool runs to dramatically reduce `mach_vm_read_overwrite` kernel calls.
  - Deduplicated per-encoder `useResource` calls (seeded from heap encoding) and eliminated per-draw Metal encoding allocations.
  - Moved Metal PSO compilation off the `TITLE` lock (`defer_render_compile`) across mesh, graphics, and compute pipelines to prevent multi-second CPU stalls.
  - Packed inline CBVs and shape-interned placed view descriptor records down to 12 bytes.
  - Amortized texture budget eviction bursts (`MAX_EVICT_PER_CHECK = 64`) to avoid long submission hiccups.
- **Audio smoothness**: increased CoreAudio / Spatial Audio cushions, promoted audio clock QoS, and moved logging off the audio callback.

#### Correctness & stability fixes
- **HLE, recompiler & shader fixes** (including ports from `shitisix/native-victory-macos`):
  - HLE synchronization fixes and FLS exit callbacks via drop guard before TLS teardown.
  - Recompiler `MXCSR` and `__fastfail` fixes.
  - `Bc2Srgb` texture format support, shader flush-to-zero (`ftz`) fixes, and float special-value fixes (legacy `mul`/`fma` on denormals, `f32` `abs`/`neg` on sNaN).
  - Pixel shader root-view pairs written after a memory vertex stage.
- **Window & input fixes**: avoids capturing the cursor before the title presents or while shaders are compiling, and swallows `F12` when cursor capture is not allowed.

#### macOS Launcher enhancements
- **Save management**: standalone named save picker, SARC slot importer, separate save routing, and direct save loading from the home toolbar.
- **Quick configuration**: preset dropdown, pinned quick switches, and bundled default app icon.

## Current status

StrongMetal inherits upstream BareMetalVI's bring-up state:
- **Works**: boots natively on arm64 (no Rosetta), plays opening movies, menus, setup screens, CoreAudio sound, keyboard + Xbox / DualShock 4 / DualSense input, and loads into the open world (roads, buildings, foliage, shadows, vehicles, HUD, minimap).
- **Still in progress**: in-world frame rate (especially on 16 GB Macs where `MTLResidencySet` must stay off), remaining picture faults and refused shaders, indoor lighting / BVH structure builder stability, and occasional GPU memory spikes in heavy world scenes.

See [docs/status.md](docs/status.md) and [docs/ROADMAP.md](docs/ROADMAP.md) for detailed tracking.

## How it is built

| Layer | What it does | Code |
| --- | --- | --- |
| Title code (x86-64) | Lifted ahead of time to arm64, then loaded and run in-process | `crates/baremetal-recomp`, `crates/baremetal-rt`, `crates/baremetal-loader` |
| System calls | Windows and console APIs reimplemented in Rust for macOS | `crates/baremetal-hle` |
| Graphics commands (D3D12-style) | Decoded and executed on Metal | `crates/baremetal-gpu`, `crates/baremetal-metal` |
| Shaders (GFX10 machine code) | Translated to DXIL, then converted to Metal | `crates/baremetal-shader` |
| App, window, input, defaults | The `baremetal` binary and StrongMetal perf defaults | `apps/baremetal` |
| macOS Launcher | SwiftUI launcher app with presets and save manager | `apps/macos-launcher` |

Documentation: [docs/native-host.md](docs/native-host.md), [docs/switches.md](docs/switches.md), [docs/architecture.md](docs/architecture.md), and [docs/metal-backend.md](docs/metal-backend.md).

## Get it running

### Requirements
- Apple Silicon Mac (M1 or newer) with macOS 15 or newer and ~20 GB free disk space
- [rustup](https://rustup.rs) (not Homebrew's `rust` package)
- Apple's free [Metal Shader Converter](https://developer.apple.com/metal/shader-converter/) 3.0 or newer
- Your own legally obtained copy of the title's console files

On Macs with less than 24 GB of unified memory, the runtime selects the **Series S** console profile and automatically enables StrongMetal's 16 GB low-memory profile. Macs with 32 GB+ and 14+ GPU cores default to **Series X**. Override any switch via `BAREMETAL_*` environment variables (see [docs/switches.md](docs/switches.md)).

### 1. Build

```bash
tools/macos/native-setup.sh
```

Checks Xcode Command Line Tools, `rustup`, and Metal Shader Converter, then builds the native arm64 `baremetal` binary.

### 2. Run

```bash
tools/macos/run-native.sh /path/to/your/title/folder
```

On the first run, `run-native.sh` lifts the title's x86-64 code to arm64 (`tools/macos/lift-all.sh`, ~40 minutes once per game build) and stores the lift outside the repository under `~/Library/Application Support/BareMetalVI Launcher/lift/`. Subsequent runs reuse the lift. Logs are written under `runs/`.

To inspect a run's frame rate, refused shaders, GPU errors, and memory:

```bash
tools/macos/run-summary.sh
```

### 3. Build the macOS Launcher (optional)

Requires full Xcode (for SwiftUI macros):

```bash
apps/macos-launcher/build-app.sh
open "apps/macos-launcher/build/BareMetalVI Launcher.app"
```

See [apps/macos-launcher/README.md](apps/macos-launcher/README.md) for launcher presets, save importing, and tester reports.

### Controls

| Keys | Pad |
| --- | --- |
| Enter, Space | A |
| Escape, Backspace | B |
| X, Y | X, Y |
| Arrow keys | D-pad |
| W A S D | Left stick |
| Tab | Menu |
| Q, E | Shoulders |
| Z, C | Triggers |

- Xbox, DualShock 4, and DualSense controllers work automatically while the window is focused.
- Click inside the window to capture the mouse (drives the right stick; clicks = triggers; scroll = shoulders); press Escape or switch apps to release. Set `BAREMETAL_MOUSE_LOOK=0` to disable or `BAREMETAL_MOUSE=1` for the standalone mouse device (`F12` toggles capture).

## Contributing & Policy

Nothing from the title may ever be committed to this repository; `cargo xtask policy` enforces the asset rules. See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) for build, test, and PR guidelines.

## Licence and credits

Licensed under [GPL-3.0](LICENSE). If you distribute a build, you must distribute the corresponding source code.

- **StrongMetal** is a fork of [BareMetalVI](https://github.com/BareMetalVI/BareMetalVI), which grew out of [VIctory](https://github.com/Marvisak/VIctory) by Marvisak and contributors and [VIctory for macOS](https://github.com/pragyaangaur/VIctory-macOS) by Pragyaan Gaur and contributors.
- Additional credits: bulbulogludemir's [VIctory-Metal](https://github.com/bulbulogludemir/VIctory-Metal) (probe tracer and structure builder lead) and `shitisix/native-victory-macos` (HLE sync, recompiler MXCSR/fastfail, `Bc2Srgb`, and shader `ftz` fixes).
