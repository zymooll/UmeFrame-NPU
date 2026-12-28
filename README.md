# UmeFrame-NPU

**English** | [简体中文](README_zh.md)

**Camera hand tracking for the Valve Steam Frame with bare-metal Hexagon v75 CDSP NPU acceleration (979.2 MHz HMX FP16 + 750 MHz AXI Master).**

**UmeFrame-NPU** is an independent research repository derived from upstream [Minty245/UmeFrame](https://github.com/Minty245/UmeFrame) (synced with `v1.3.2`). It uses the Steam Frame's own tracking cameras to deliver full tracked hands to SteamVR—finger skeletons in games that support SteamVR hand tracking, pinches as controller inputs everywhere else, dashboard/scroll/recenter/passthrough gestures, and Meta's experimental desk keyboard & touchpad—both natively on the Frame and over Steam Link to PC VR.

> **Why this standalone repository exists**: Upstream UmeFrame prefers to wait for an external shared NPU daemon (such as Hexecutor) or an official Valve API before adopting NPU execution. This repository continues independent bare-metal Hexagon v75 HMX + HVX research and optimization—delivering **1.6×–2.9× faster inference than 3-core Cortex-A720 CPU** on a **single CDSP hardware thread (`htid 4`)**, at near-lossless FP16 accuracy (`cos_sim >= 0.999999`), with **~55–75% CPU offload**, **zero kernel modules**, **zero edits to `/opt/steamvr`**, and **native coexistence with Valve's `Gazenet` eye tracking and `K2v3` controller tracking**.

---

## Quick Start / Installation

All installation commands below pull directly from **this Git repository (`https://github.com/zymooll/UmeFrame-NPU`)**.

### Option 1: Install directly on the Steam Frame (No PC required)

Open a terminal on the Steam Frame (Desktop Mode Konsole, or SSH into `steamos@frame.local`):

#### A. Clone from Git and install (Recommended)

```bash
git clone https://github.com/zymooll/UmeFrame-NPU.git ~/UmeFrame-NPU \
  && cd ~/UmeFrame-NPU \
  && bash installer/frame_install.sh install . --restart-steamvr
```

#### B. One-line install from GitHub archive (no `git` needed)

```bash
cd ~ \
  && curl -fLO https://raw.githubusercontent.com/zymooll/UmeFrame-NPU/main/installer/frame_install.sh \
  && curl -fL -o fht-src.tar.gz https://github.com/zymooll/UmeFrame-NPU/archive/refs/heads/main.tar.gz \
  && bash frame_install.sh install fht-src.tar.gz --restart-steamvr; rm -f fht-src.tar.gz
```

**First-time model build on the Frame** (appended right after `install .` or `install fht-src.tar.gz`; takes ~1.5–2.5 min and ~1 GB downloads on the first run; later updates reuse your built models):
- **UmeTrack (default public model)**: add `--build-models umetrack`
- **Meta Quest 3 models** (best tracking + thumb microgestures + desk keyboard & touchpad, built locally from Quest 3 firmware *you* provide):
  add `--build-models meta --firmware <your firmware archive base URL>` (or `--firmware-zip <path-or-url>` for local OTA zips).

#### Enable bare-metal CDSP HMX NPU acceleration

After installing on the Frame, run:

```bash
# 1. Compile the 14.4 KB Hexagon v75 HMX kernel with Frame's preinstalled clang 21 + ld.lld
#    and enable the SHA256-verified systemd drop-in (never modifies /opt/steamvr or kernel/DTB)
sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable

# 2. Switch handtracking.conf to the NPU backbone
sed -i 's/^umetrack_backbone = .*/umetrack_backbone = cdsp_hmx/' ~/.config/frame-hand-tracking/handtracking.conf

# 3. Restart the tracker service
systemctl --user restart fht-trackerd

# Optional: verify accuracy vs FP32 and latency vs 3-core A720 CPU
~/.local/share/frame-hand-tracking/build/fht_hmx_bench ~/.local/share/frame-hand-tracking/models/umetrack 20
```

**Revert to CPU mode at any time:**

```bash
sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh disable
sed -i 's/^umetrack_backbone = .*/umetrack_backbone = ncnn_int8/' ~/.config/frame-hand-tracking/handtracking.conf
systemctl --user restart fht-trackerd
```

---

### Option 2: Install from a PC over SSH (Frame + PC VR over Steam Link)

If you want tracked hands in PC VR games streamed via Steam Link, clone this repo on your PC (Windows 10/11 64-bit or 64-bit Linux, with OpenSSH enabled on the Frame):

```powershell
# 1. Clone this repository on your PC
git clone https://github.com/zymooll/UmeFrame-NPU.git
cd UmeFrame-NPU

# 2. Build and install the Frame side over SSH (replace frame.local with your Frame's IP if needed)
powershell -ExecutionPolicy Bypass -File installer\install_frame.ps1 -Target steamos@frame.local

# Optional: also build models on your PC and upload them to the Frame:
#   ... -Models umetrack
#   ... -Models meta -Firmware <your firmware archive base URL>

# 3. Enable CDSP HMX NPU acceleration on the Frame over SSH
ssh steamos@frame.local "sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable && sed -i 's/^umetrack_backbone = .*/umetrack_backbone = cdsp_hmx/' ~/.config/frame-hand-tracking/handtracking.conf && systemctl --user restart fht-trackerd"
```

#### Build & install the matching PC SteamVR driver (for Steam Link)

Make sure the PC driver matches the Frame's version (`v1.3.2`):
- **Windows (Visual Studio 2022 + CMake)**:
  ```powershell
  cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DFHT_BUILD_TESTS=OFF
  cmake --build build --config Release --target driver_fht
  ```
  Then copy `build\fht\*` into `%LOCALAPPDATA%\FrameHandTracking\driver\fht` (or register `build\fht` with SteamVR's `vrpathreg.exe adddriver` — see [docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md)), restart SteamVR on the PC, and allow **UDP port 27870** through your firewall.
- **Full local release bundle** (Windows + Linux PC driver + Frame tarball + unit tests): run `powershell -ExecutionPolicy Bypass -File release\build_local.ps1` (requires WSL Ubuntu or Docker + VS2022).

### Updating & Uninstalling

- **Update from Git on the Frame**:
  ```bash
  cd ~/UmeFrame-NPU && git pull \
    && bash installer/frame_install.sh install . --restart-steamvr \
    && sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable \
    && systemctl --user restart fht-trackerd
  ```
  Your existing settings (`~/.config/frame-hand-tracking/`) and built models are preserved and new config keys are merged automatically.
- **Uninstall from the Frame**:
  ```bash
  sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh disable
  bash ~/.local/share/frame-hand-tracking/src/installer/frame_install.sh uninstall --restart-steamvr
  # Add --purge to also delete ~/.config/frame-hand-tracking
  ```

---

## Steam Frame NPU Architecture (Hexagon v75 HMX + 750 MHz AXI)

The Steam Frame's SM8650 SoC includes a Hexagon v75 CDSP with an HMX matrix engine and 8 MB of on-chip VTCM, driven through Valve's bare-metal `dsp-sm8650` kernel driver and `@dsp_service` rather than Qualcomm's QNN / FastRPC stack. Full engineering details are documented in [docs/CDSP_HMX_TECHNICAL_REPORT.md](docs/CDSP_HMX_TECHNICAL_REPORT.md) and [docs/STEAM_FRAME_NPU_HMX_RESEARCH.md](docs/STEAM_FRAME_NPU_HMX_RESEARCH.md).

### Highlights

- **Non-invasive and update-safe**: [tools/cdsp_hmx_setup.sh](tools/cdsp_hmx_setup.sh) SHA256-verifies `/opt/steamvr/drivers/cv/bin/linuxarm64/cdsp_sm8650.mbn`, patches only a cached copy with a 4-byte trampoline, writes a **14.4 KB** freestanding Hexagon v75 kernel ([src/cdsp/hmx_kernel.c](src/cdsp/hmx_kernel.c), fitting well inside the 32 KB L1I cache below `htid 0`'s stack) into the unused zero cave at `0x87020000`, and loads it via a systemd drop-in. Nothing in `/opt/steamvr`, the kernel, or the DTB is touched, and no reboot is required; if a SteamOS update changes the firmware hash or the NPU hits repeated runtime errors, UmeFrame falls back automatically to CPU `ncnn_fp16`.
- **979.2 MHz HMX + 750 MHz AXI Master boost**: on first call, idempotently powers on and locks `MXU_PLL` to 979.2 MHz TURBO (**11.73 TFLOPS** measured FP16, 5.56 ns per 32×32 tile). During each inference call, safely raises SM8650 `Core2 PLL` (`0x32002000`) and `AXIM RCG` (`0x32008254`) from Valve's stock 19.2 MHz XO (~1.21 GB/s DDR) to **750 MHz** (~11 GB/s DDR, hardware finding credited to [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)) and restores the exact original clock registers before returning—keeping idle power unchanged.
- **Pure single-thread `htid 4` execution & full native Valve coexistence**:
  - Executes strictly on the dispatched caller thread (`htid 4`, `XA=0` + HMX) with **zero Valve firmware worker-slot writes and zero `resume()` calls**—never touching `htid 0/1/2` or concurrent `Gazenet` eye tracking (`htid 3`, `XA=3`, no `SIGSTOP`).
  - Weights live in the unused region of the 32 MB DMA-BUF (Slot 0: `3 MB` for `det_v81`, Slot 1: `8.5 MB` for `fwdpe`/`umetrack`, control block at `+0x1fff000`, clear of `cdspSharedData`).
  - VTCM workspace is strictly confined to `0x31000000..0x316f0000` (`TLB[8]` for activations and small static weights, `TLB[9]` for the 2.66 MB weight buffer and 288 KB AH pool, never crossing a 4 MB TLB boundary), physically isolated from `Gazenet` (`0x31700000..0x31776600`) and synchronized with `K2v3` via the firmware's atomic lock `sh[2]`.
- **End-to-end kernel & host optimizations**: native HMX 2-pixel interleaved VTCM layout, sliding-window 3×3 im2col (1 load + 2 `vror` + 1 `vmux`), 2-cycle reciprocal-multiply indexing, branchless layer-0 packing, non-negative FP16 MaxPool fast path, double-buffered HMX output pipeline, inactive detector slot skipping, plus ARM64 NEON hardware FP16 conversion and `poll()`-based zero-spin IPC.

### Benchmarks (measured on Steam Frame)

#### 1. Standalone backbone benchmark (`fht_hmx_bench`, 20-run average, pure 1T `htid 4` + 750 MHz AXI)

| Backbone | Input → Output | NPU (`cdsp_hmx` FP16) vs FP32 | CPU (`ncnn_int8`) vs FP32 | NPU latency (CDSP kernel) | 3T A720 CPU latency |
|---|---|---|---:|---:|---:|
| `det_v81_backbone` (2 cams) | `2×128×160 → 2×256×16×20` | **`cos_sim=0.999999`**, `max_abs=0.00051` | `cos_sim=0.622763`, `max_abs=0.33644` | **2.54–3.06 ms** (**2.15 ms** kernel, **2.5×–2.9× faster**) | 7.34–7.54 ms |
| `fwdpe_backbone` (2 hands, 2 cams) | `4×96×96 → 4×60×4×4` | **`cos_sim=1.000000`**, `max_abs=0.00053` | `cos_sim=0.999747`, `max_abs=0.01352` | **4.22–4.57 ms** (**3.75 ms** kernel, **1.6×–1.9× faster**) | 7.45–7.90 ms |
| `umetrack_backbone` (2 hands, 2 cams) | `4×96×96 → 4×72×6×6` | **`cos_sim=1.000000`**, `max_abs=0.00080` | `cos_sim=0.998099`, `max_abs=0.15808` | **4.13–4.56 ms** (**3.70 ms** kernel, **1.6×–1.9× faster**) | 7.44–7.80 ms |

*(Environment variable `FHT_HMX_AXIM` supports A/B testing without recompiling: `1` = default per-call 750 MHz raise+restore, `0` = stock 19.2 MHz XO, `2` = persistent 750 MHz.)*

#### 2. Live `fht-trackerd` comparison (SteamVR + Valve eye tracking running concurrently)

| Metric | ARM CPU (`ncnn_int8`, 3×A720) | Steam Frame NPU (`cdsp_hmx`, 1T HMX FP16 + 750 MHz AXI) | Improvement |
|---|---|---|---|
| **`DET_V81` full hand search** | `21.4 – 23.7 ms` | **`7.1 – 8.5 ms`** | **~3.0× faster**, with no INT8 detection degradation |
| **Live tracking frame time** | 1 hand `6.0–8.6 ms` / 2 hands `~15.3 ms` | 1 hand `~3.2–4.9 ms` / 2-hand backbone **`4.22–4.57 ms`** | Comfortably fits 30 / 60 / 90 Hz budgets |
| **`fht-trackerd` CPU usage** | **~48–66% of one big core** | **~13–23% of one core** | **~55–75% CPU offload**, less contention with VR games |
| **Numerical accuracy (vs FP32)** | INT8 quantized (`det_v81` degrades notably) | **Pure FP16 near-lossless (`cos_sim >= 0.999999`)** | No per-user INT8 calibration needed |
| **Valve eye tracking (`Gazenet`)** | Working | **Working (zero conflicts under load, ~2.2% CPU, no `SIGSTOP`)** | Full native coexistence |

---

## Features & Usage

- **Hands in SteamVR**: two tracked hands with a full finger skeleton, on the Frame and on PC games streamed via Steam Link.
- **Pinch to click & controller buttons**: laser pointing + index pinch to click; in controller-only games, pinches map to Trigger, Grip, A/B/X/Y, Menu, and thumbstick swipes.
- **Seamless controller ↔ hand switching**: pick up a Frame controller and it takes over that hand; put it down and your hand resumes automatically.
- **Gestures**: open/close dashboard, pinch-scroll, recenter, and passthrough toggle (see the visual **Guide** tab inside the **UmeFrame** app on the Frame).
- **Desk keyboard & touchpad** (`v1.3.0+`, Meta models): rest both hands flat on a desk for 0.5 s to type, swipe words, or enable the touchpad in **UmeFrame → Keyboard**.
- **Hand visuals**: default see-through hand, Valve's glove, *The Lab* robot hands (from your own copy), [custom `.glb` models](docs/HAND_MODELS.md), or **Real hands** (camera cutout).
- **Tracking frequency** (**SteamVR Settings → UmeFrame → Tracking**): Default (30 Hz), 60 Hz (keeps controller tracking), or 90 Hz (hands only), switched live in XRService memory without editing Valve's files.

### System Pipeline

```
 Frame's tracking cameras ──> camera tap ──> tracker (fht-trackerd) ──> SteamVR driver on the Frame
                                              │  [NPU cdsp_hmx / CPU ncnn]  │
                                              │  finds hands, runs models,  └──> UDP 27870 ──> SteamVR driver
                                              │  gestures, desk keyboard                       on your PC
                                              └──> hand view (the hand you see) + UmeFrame settings
```

More architecture docs: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/CAMTAP.md](docs/CAMTAP.md), [docs/TRACKERD.md](docs/TRACKERD.md), [docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md).

### Hand Tracking Models (not shipped in Git)

| Models | What they are | Notes |
|---|---|---|
| **UmeTrack** (default) | Meta's public research model, [facebookresearch/UmeTrack](https://github.com/facebookresearch/UmeTrack) | Built locally from Meta's GitHub. CC BY-NC 4.0 (non-commercial use only). |
| **Meta's Quest 3 models** | Quest 3 models (`det_v81`, `fwdpe`, `mg_v32`, `skb_v32`, `stp_v32`) | Best tracking, thumb swipes/taps, and desk keyboard/touchpad. Built locally from Quest 3 firmware *you* provide; nothing Meta-owned is in this repo. |

### Settings Files

- **On the Frame**: `~/.config/frame-hand-tracking/handtracking.conf` (tracking & CPU/NPU backend) and `~/.config/frame-hand-tracking/driver.txt` (SteamVR driver & hand model).
- **On the PC**: `%LOCALAPPDATA%\FrameHandTracking\driver.txt` (Linux: `~/.config/frame-hand-tracking/driver.txt`).

---

## Troubleshooting

| Problem | Try |
|---|---|
| No hands on the Frame | In **SteamVR Settings → UmeFrame → Tracking**, check **Hand tracking**. Check live logs: `journalctl --user -u fht-trackerd -f`. |
| `cdsp_hmx` not activating or falling back to CPU | Run `bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh status` to confirm `dsp_service` and the drop-in are active, and verify FP32 `.ncnn.param`/`.bin` files exist in `~/.local/share/frame-hand-tracking/models/umetrack/`. |
| No hands in PC games | Check PC `vrserver.txt` (`C:\Program Files (x86)\Steam\logs\vrserver.txt`) for `[fht] listening on UDP`; ensure firewall allows **UDP 27870** and PC driver matches Frame's version. |
| Desk keyboard doesn't appear | Requires Meta models built with `v1.3.0+` (`skb_v32_int8.onnx` + updated `hand_model.json`), a hand model that isn't **Off**, and both hands resting flat side-by-side in view. |
| A controller doesn't reach the PC while streaming | Turn controllers on before starting Steam Link, or set **While streaming from a PC, prioritize** to **Controllers** under **Gestures**. |
| Hands drop out | Avoid very dark or overexposed rooms and keep hands in front of you rather than low at your sides. |

---

## Credits and Licences

Original UmeFrame is created by **Minty** and **Lumince** ([Minty245/UmeFrame](https://github.com/Minty245/UmeFrame)) and released under the [MIT licence](LICENSE).  
This standalone NPU research repository (`UmeFrame-NPU`) builds on:
- **Hexagon / HMX ISA & Steam Frame CDSP references**: `CUB3D/ghidra-hexagon-sleigh`, `n-o-o-n/idp_hexagon`, `haozixu/htp-ops-lib`, `taowen/hexagon-tutorial`, `omnimind-ai/OmniOp-NPU`, and [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame) (SM8650 Q6 AXI Master 750 MHz clock finding).
- **Meta**: [UmeTrack](https://github.com/facebookresearch/UmeTrack) (CC BY-NC 4.0, built locally, not shipped) and Quest 3 hand tracking models (built locally from user-provided firmware, not shipped).
- **Google**: [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) models (Apache-2.0).
- **Destin Moss**: [Swipe Keyboard](https://github.com/itsdestin/swipe-keyboard) (MIT), **Wolf Garbe**: [SymSpell](https://github.com/wolfgarbe/SymSpell) (MIT), [BetterFrameKeyboard](https://github.com/hardwaresteam/BetterFrameKeyboard) (MIT).
- **Ultraleap**: GenericHand model (Apache-2.0).
- **Valve**: SteamVR Unity Plugin glove model (BSD-3-Clause) and OpenVR SDK headers (BSD-3-Clause).
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [ncnn](https://github.com/Tencent/ncnn) (BSD-3-Clause), [RmlUi](https://github.com/mikke89/RmlUi) (MIT), [stb](https://github.com/nothings/stb) (MIT / public domain), Inter & JetBrains Mono fonts (OFL), [uv](https://github.com/astral-sh/uv) (MIT / Apache-2.0).

See `third_party/` for component licences and [docs/LEGAL.md](docs/LEGAL.md) for repository boundaries. Not affiliated with or endorsed by Valve or Meta.

## AI Disclosure

The original UmeFrame project was built with substantial help from AI: Minty and Lumince led product design,
interaction quality, research, real-hardware testing, and engineering decisions, while Claude (Anthropic) wrote much of
the code and documentation and helped diagnose issues under their direction. The SM8650 Hexagon v75 bare-metal HMX
reverse engineering, kernel porting, and performance optimization in this fork were likewise completed and verified on
Steam Frame hardware through collaboration between zymooll and Gemini 4 Neno.
