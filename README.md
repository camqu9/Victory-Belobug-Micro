# Victory-Belobug-Micro

A Linux/Proton + low-VRAM (4 GB) optimization fork of `VIctory-Belobug-AMD` (based on [VIctory](https://github.com/Marvisak/VIctory)), tuned to run **GTA VI (Xbox Series S 1.0.2.1)** at **native 1280×720 (`VICTORY_RENDER_SCALE=1.0`)** on **4 GB GPUs** (tested on an NVIDIA GTX 1650 laptop, 16 GB RAM, Intel i5-11400H, Proton Hotfix + `vkd3d-proton`).

> **This repository contains no game files, code, or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

## Measured Results (GTX 1650 4 GB, Linux Proton Hotfix)

- **Menus / Startup:** `60.0 FPS` (`16.7 ms/frame`, 0 dropped draws, 0 errors)
- **3D World (Native 1280×720):** up to **`4.4 FPS` (`227.1 ms/frame` at `4,175–4,642 draws/frame`)**
- **Texture Compression (`over_cap`):** `~27 GB` of streamed console textures compressed to `~4 GB` while keeping UI, HUD, fonts, and render-target aliases at 100% native resolution
- **Stability:** 51+ minute world sessions with zero shader compiler crashes and watchdog timeout protection (`VICTORY_NO_WATCHDOG=1`)

## What Victory-Belobug-Micro Adds

| Feature / Switch | File | What it does |
|---|---|---|
| **Adaptive Per-Texture Judge** | [`resource.rs`](crates/victory-gpu/src/resource.rs) | Keeps UI, HUD, splash/loading screens, fonts, NPOT textures, `<5` mip chains, and uncompressed/RT-aliased formats (`R9G9B9E5`, `RGBA8`) at 100% native resolution. Selectively downscales streamed `BC1`–`BC7` 3D world mips by format role (`BC4`/`BC5` normals `128`/`64`, `<=512` props/signs `512`/`256`, `1K–4K` megatextures `256`/`128`) and live VRAM pressure. |
| **LRU Texture Budget Eviction** | [`resource.rs`](crates/victory-gpu/src/resource.rs) | Evicts oldest idle textures once `VICTORY_TEXTURE_BUDGET_MB` exceeds 85% so 16 GB hosts avoid Linux swap stalls. |
| **VRAM → System RAM Spillover** | [`shadow.rs`](crates/victory-gpu/src/shadow.rs) | `VICTORY_CARD_SPILL=1` lets `>= 128 KiB` `D3D12_HEAP_TYPE_DEFAULT` GPU buffers spill into shared system RAM (GTT) past 4 GB VRAM instead of falling back to CPU snapshotting. |
| **RT / Unused Shader Fast-Skip** | [`make.rs`](crates/victory-gpu/src/pipeline/make.rs) | `VICTORY_ACTIVATE_RAYS=0`, `VICTORY_RT_RESOLVE=0`, and `VICTORY_SKIP_PIPELINES` skip compiling and running ray-tracing compute shaders that stall or crash `libnvidia-glvkspirv.so`. |
| **30s GPU Watchdog Bypass** | [`resolution.rs`](crates/victory-loader/src/resolution.rs) | `VICTORY_NO_WATCHDOG=1` patches `title+0x2215ab8` to cleanly exit RAGE's HangDetector thread so heavy world-streaming frames never kill the game. |
| **BAR1 & `d3dcompiler_47` Fixes** | [`ambient.rs`](crates/victory-gpu/src/ambient.rs), [`compose.rs`](crates/victory-gpu/src/compose.rs), [`host.rs`](crates/victory-gpu/src/host.rs) | Explicit D3D12 root signatures (removing inline `[RootSignature]`), `VKD3D_CONFIG=descriptor_heap,no_upload_hvv,nodxr` to stay within 256 MiB PCIe BAR1, and Proton Hotfix (`vkd3d-proton` Nov 16+) compatibility. |
| **Linux Launch Scripts** | [`scripts/launch_anyxboxx.sh`](scripts/launch_anyxboxx.sh), [`scripts/run_anyxboxx.bat`](scripts/run_anyxboxx.bat) | Pre-configured launch environment for 6C/12T CPUs, GTX 1650 Optimus offload, native `d3dcompiler_47.dll`, `VICTORY_FILL_TITLE=2`, `VICTORY_GUARD_HOT=1000`, and `VICTORY_THIN_THREADS=10`. |

## Quick Start (Linux + Proton Hotfix)

1. Cross-compile `victory.exe` for `x86_64-pc-windows-msvc` (using `clang-cl`, `lld-link`, and `xwin-sdk`):
   ```bash
   XWIN="$HOME/.local/share/xwin-sdk"
   MSVC="$XWIN/VC/Tools/MSVC/14.44.17.14"
   KIT="$XWIN/Windows Kits/10"
   CC_x86_64_pc_windows_msvc=clang-cl \
   AR_x86_64_pc_windows_msvc=llvm-lib \
   CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_LINKER=lld-link \
   CARGO_ENCODED_RUSTFLAGS="-Lnative=${MSVC}/lib/x64"$'\x1f'"-Lnative=${KIT}/Lib/10.0.26100/ucrt/x64"$'\x1f'"-Lnative=${KIT}/Lib/10.0.26100/um/x64" \
   cargo build --release -p victory --target x86_64-pc-windows-msvc
   ```
2. Place a native Microsoft `d3dcompiler_47.dll` (`10.0.26100+`) alongside `target/x86_64-pc-windows-msvc/release/victory.exe`.
3. Update `BASE` and `GAME_WIN` paths in [`scripts/launch_anyxboxx.sh`](scripts/launch_anyxboxx.sh) and [`scripts/run_anyxboxx.bat`](scripts/run_anyxboxx.bat), ensure Steam **Proton Hotfix** is installed, and run:
   ```bash
   bash scripts/launch_anyxboxx.sh
   ```

---

## Upstream Base: VIctory on an RX 7900 XTX

A fork of [VIctory](https://github.com/Marvisak/VIctory), a compatibility layer
that runs an Xbox Series title natively on Windows from files the user supplies.

## The goal

**A stable 30 fps or more without ray tracing, then as high a frame rate and as
low frame times as the PC allows**, on an AMD RX 7900 XTX first and on PCs with
32 GB (later 16 GB) of RAM.

The way there is **porting, not emulating**: patching the title's renderer so it
behaves the way a PC renderer does, rather than having the layer watch and copy
the console's shared memory every frame. Shaders are translated ahead of time
into a versioned store that is kept between builds. Ray tracing stays optional
and off by default. The picture comes after the frame rate: texture pop-in and
lighting that is too bright or too dark when walking indoors are next in line.

**This repository contains no game files, code or assets.** You need your own
copy of the game. It is not affiliated with or endorsed by the game's developer
or publisher.

## Where it stands (2026-11-26)

Tested on one machine only: Windows 11, Intel i9-12900K, 64 GB RAM, Radeon
RX 7900 XTX, ray tracing off.

| | |
|---|---|
| City street, Series S profile, renderer patches 1, 2, 5, 6 and 7 on | about 45 ms a frame (about 22 fps, 44.9 ms in run merge-5) |
| Same, patches 1, 2, 5 and 6 | 45.6 ms, p95 47 ms |
| Same, patches 1, 2 and 5 | 47.3 ms (about 21 fps), p95 49 ms |
| Series X profile, patches 1+2 | about 53 ms (about 19 fps) |
| Same scene before the patches | 57-75 ms (13-17 fps) |
| Shaders the title uses that translate | all of them (25,790 of 25,985; the rest are unused geometry shaders) |
| Memory | about 30 GB of private memory, 10.5 GB of VRAM: **64 GB of RAM recommended** for now |

It started at 280 ms a frame in the same scenes three days earlier. What sets
the frame now is the one thread that submits the title's work to the card
(about 40 ms); the card itself needs about 36 ms and now waits about 7 ms a frame with nothing queued.

### Renderer patches (off by default while they are tested)

| Switch | What it does |
|---|---|
| `VICTORY_PORT_CONSTANTS=1` | The title's 174 MB constants heap is read by the card where the title writes it: no uploads, no fills |
| `VICTORY_PORT_DESCRIPTORS=1` | The title's descriptor-table stores are patched (byte-checked) to report the slots they write, instead of a scan of ~600,000 slots a frame |
| `VICTORY_PORT_CBV=1` | Translated shaders read constant buffers in place as raw bytes (~22,000 fills a frame to none; -4.7 ms) |
| `VICTORY_PORT_GUARD=1` | The write guards' lock is shared by faults and refreshes, with a claim per 64 KiB block; the submission's planning runs beside it (title threads' waits 29 ms to ~2 ms a frame; -2 ms) |
| `VICTORY_PORT_JOURNAL=1` | The heaps' records are asked for at the title's submit, and the journal's notes are split into 64 parts with locks of their own (the submit thread's waits ~5 ms + 1 ms to ~0.3 ms; -1 to -3 ms) |

### Other switches

| Switch | What it does |
|---|---|
| `--console series-s` | The Series S profile: 1080p output, about 5 ms faster, a softer picture |
| `VICTORY_OUTPUT=1920x1080` | The title renders to that output size itself (Series X profile; about 16 ms less card time) |
| `VICTORY_FRAME_INTERVAL_MS=16.667` | Lets the title go above 30 fps (menus and videos reach 60; the game's clock stays right) |
| `VICTORY_AMBIENT_SETTLE` | How fast light settles after walking indoors (on by default, `250,3`; `0` turns it off) |
| `VICTORY_TEXTURE_STORE=1` | Converted textures kept between runs (about 8 ms a frame for now: off) |

What is known to be wrong:

- Trees, signs and far objects flicker in the distance in some places.
- Lighting is too bright or too dark after walking indoors, until the title has
  run for a while; rooms with little direct light are too dark without `-RayTracing`.
- Textures of what just came into view appear late while the title streams.
- The first run of a new build stutters while the driver makes pipelines
  (`victory warm` makes them ahead).
- Recording a frame in the world makes the title's own watchdog end it.

## How to run it

You need Windows 10/11 x64, a CPU with AVX2, a Direct3D 12 GPU with shader
model 6.6 and mesh shaders, Rust (the toolchain is pinned), the MSVC build
tools, and your own dump of the title.

```powershell
git clone https://github.com/avatarmanz/VIctory-7900XTX
cd VIctory-7900XTX
copy victory.example.toml victory.toml      # then set your paths, outside this folder
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path of your copy's executable>
```

`scripts\play.ps1 -Safe` leaves out the newest, faster ways; try it first when
something is wrong. `-RayTracing` turns the title's ray-traced indirect light on.

For PC FSR 4.1.2, set `[paths].fidelityfx_dir` in `victory.toml` or
`VICTORY_FIDELITYFX_DIR` to the folder containing AMD's signed
`amd_fidelityfx_upscaler_dx12.dll`. Use the DirectX 12 upscaler in
`Kits/FidelityFX/signedbin`. [AMD FSR SDK 2.4.0](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/tree/v2.4.0/Kits/FidelityFX/signedbin)

`scripts\play.ps1 -Exe <path> -Fsr4K quality` selects 2560×1440 input for
the retail 1.0.2.1 Series X 4K SDR profile. `balanced` selects 2258×1270
and `performance` selects 1920×1080. All three output 3840×2160. With
`victory run` directly, set `VICTORY_FSR_4K` to the preset name.
The log reports the provider at context creation and the actual input and
output sizes at the first successful temporal dispatch. The title profile
and PC FidelityFX bridge were ported from [DexNom/VIctory](https://github.com/DexNom/VIctory/commit/ab34a8b21477c94da2a6cf07249138e8bc84602e).

On a hybrid-graphics PC, the runtime and offline pipeline checks prefer a
high-performance adapter with Shader Model 6.6. The runtime logs its adapter
name, PCI vendor and device IDs, and dedicated VRAM. Set
`VICTORY_D3D12_ADAPTER` to a zero-based DXGI index or part of the adapter's
name to select it explicitly. With the launcher, pass
`-More @{VICTORY_D3D12_ADAPTER='NVIDIA'}`.

Before the first run, ahead of time (both can be stopped and go on later):

```powershell
target\diag\victory.exe shaders <the shader archives>   # every shader translated, minutes
target\diag\victory.exe warm --used                     # pipelines earlier runs drew with, for a new driver or build
```

Commands, debugging switches and upstream's own description:
[docs/README-fxceless.md](docs/README-fxceless.md). Every `VICTORY_...` switch is
described in a comment where it is read.

## What is different here

In short; the reasons and the measurements are in [docs/findings.md](docs/findings.md).

- **List calls are written down, not carried out, on the title's threads**
  (`VICTORY_THIN`): eight threads of ours translate them.
- **Submissions are prepared by a thread of ours and joined**
  (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`), with what can be spread over
  threads spread: refreshes, compares (AVX2), descriptor records, landings.
- **What shaders wrote comes back beside the write guards**, by the dwords that
  changed, on a thread of its own (`VICTORY_RELAY`, `VICTORY_LAND`).
- **Buffer fills that need bytes still on the card are done on the card**
  (`VICTORY_CARD_STEPS`) instead of waiting for it.
- **The title's writes are caught more cheaply**: one view opened at a fault,
  blocks that rest, places in the title's code that look before they write.
- **Textures go up on a copy queue of their own** and a slot shows one only after
  its upload ran, which also ended a device loss that came every 15 minutes or so.
- **Boats float**: textures that shaders write and the title's CPU reads go back
  to title memory (from fxceless and Geckomacabre, on by default here).
- **Frame record and replay** with per-pass times and shader variants compared
  turn by turn ([docs/replay.md](docs/replay.md)).

## Credits

This is a tree of other people's work with more on top. The history is kept, and
commits taken from elsewhere name the commit and its author.

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the loader, the runtime services, the Direct3D 12 back end and
  the shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: the fork
  this one started from, and the people whose pull requests it carries.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes,
  cube gradients, sparse textures.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  the ambient light idea, pipeline workers, and work by romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: the guard over
  every view of a page (with Spexivus, joroyt and tightfall), and Joshua Odom's
  reads into title memory.
- **Geckomacabre** and **cxy0072019-sketch**: the texture read-back.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was read for how the same
  title behaves under another layer; no code of it is here.
- Victory-Belobug-Micro's changes were made exclusively with **Google Gemini** inside **Antigravity** (on top of `VIctory-Belobug-AMD`, whose earlier fork changes were made with [Claude Code](https://claude.com/claude-code)).

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE); the one file that is not
covered is named in [docs/asset-policy.md](docs/asset-policy.md).
