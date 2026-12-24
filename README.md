# UmeFrame

**English** | [简体中文](README_zh.md)

**Camera hand tracking for the Valve Steam Frame.** UmeFrame uses the Frame's own tracking cameras to follow your
hands, and gives them to SteamVR as real tracked hands: finger tracking in games that support it, pinches as button
presses in everything else, and gestures for the dashboard and passthrough. It works in the Frame's own SteamVR and in
PC games streamed to the Frame with Steam Link.

> Status: early release. It works well day to day for us and our testers, but expect rough edges, and expect a
> Steam or SteamOS update to break something now and then.

## What it does

- **Hands in SteamVR**: two tracked hands with a full finger skeleton, on the Frame and on the PC you stream from.
- **Pinch to click**: point with the laser and pinch to click, in the SteamVR dashboard and in games.
- **Controller and hand switching**: pick up a Frame controller and it takes over that hand; put it down and your
  hand takes over again, one hand at a time.
- **Gestures**: open the dashboard, scroll, recenter and toggle passthrough without a controller.
- **A keyboard and touchpad on your desk** (with Meta's models): rest your hands on the desk and type, swipe words or
  move the pointer. [More below](#desk-keyboard-and-touchpad).
- **A hand you can see**: a hand model drawn over your real hand in the dashboard and SteamVR Home. Use the default
  see-through hand, Valve's glove, The Lab's robot hands (from your own copy), or [your own `.glb`](docs/HAND_MODELS.md).
- **Your real hands** instead of a model: cut out of the tracking cameras' pictures, in black and white.
- **Settings on the Frame**: a page in SteamVR Settings, and the **UmeFrame** app with a picture guide to every gesture.
- **Optional CDSP HMX NPU acceleration**: set `umetrack_backbone = cdsp_hmx` to offload the hand detector (`det_v81`)
  and tracking (`fwdpe` / `umetrack`) convolutional backbones onto the Frame's bare-metal 979.2 MHz Hexagon v75 HMX
  NPU with 750 MHz AXI Master clock boost—running **1.6×–2.5× faster than 3-core A720 CPU** on a single hardware thread
  (`htid 4`), cutting tracker CPU usage by ~50–75% at near-lossless FP16 accuracy (`cos_sim >= 0.999999`) with automatic
  CPU `ncnn_fp16` fallback, without modifying `/opt/steamvr` or the kernel.

## Where it works

| Where | What you get |
|---|---|
| PC games streamed to the Frame (Steam Link) | Full hands. Games that read SteamVR's finger tracking (Half-Life: Alyx, The Lab and others) get your fingers; other games get pinches as controller buttons. VRChat reads your fingers directly and does its own pinches and gestures. |
| SteamVR games running on the Frame | The same as on the PC. |
| Standalone OpenXR games on the Frame (including Android ones) | Pinches as Frame controller buttons. Finger tracking only if the game asks SteamVR for hand tracking; most don't yet (VRChat's Frame build doesn't). |
| Quest ports that use Meta's own hand tracking add-ons | No hands: those add-ons aren't available on SteamVR. |

Pinches as buttons, when a game only knows controllers:

| Gesture | Button |
|---|---|
| Index pinch | Trigger |
| Fist | Grip |
| Middle pinch | B (left hand: Y) |
| Ring pinch | A (left hand: X) |
| Pinky pinch | Menu (Frame controller games) |
| Thumb swipes (Meta's models) | Thumbstick |

## How it works

```
 Frame's tracking cameras ──> camera tap ──> tracker (fht-trackerd) ──> SteamVR driver on the Frame
                                              │  [CPU ncnn / NPU HMX]       │
                                              │  finds hands, runs the      └──> over the network ──> SteamVR driver
                                              │  hand model, gestures                                 on your PC
                                              └──> hand view (the hand you see) + UmeFrame settings
```

1. **Camera tap**: a small library that copies the Frame's tracking camera images as Valve's own tracking service
   receives them. It only reads, except when you change **Tracking frequency** (below): then it also switches the cameras'
   mode (see [docs/CAMTAP.md](docs/CAMTAP.md)).
2. **Tracker** (`fht-trackerd`, a service on the Frame): finds hands in up to four cameras, runs a hand tracking
   model on them (on the ARM CPU via `ncnn`, or optionally on the Hexagon v75 NPU via `cdsp_hmx`), follows each hand
   in room space and works out pinches and gestures.
3. **SteamVR driver** (`fht`): the same driver runs in the Frame's SteamVR and in your PC's SteamVR. It turns the hand
   data into SteamVR hands: a skeleton fitted to Valve's hand (so game hand models fit), a laser, button inputs, and
   the switching between hands and controllers.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/TRACKERD.md](docs/TRACKERD.md),
[docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md).

### The hand tracking models

UmeFrame doesn't ship any hand tracking model of its own. The installer builds one on your PC:

| Models | What they are | Notes |
|---|---|---|
| **UmeTrack** (default) | Meta's public research model, [facebookresearch/UmeTrack](https://github.com/facebookresearch/UmeTrack) | Downloaded from Meta's GitHub and built on your PC. CC BY-NC 4.0: non-commercial use only. Always installed, as the fallback. |
| **Meta's Quest 3 models** | The models Meta's Quest 3 uses (`det_v81` + `fwdpe` + `mg_v32`) | The best tracking, plus thumb swipes and taps, and the desk keyboard and touchpad. Built on your PC from Quest 3 firmware *you* provide. Nothing of Meta's is in this repo or its downloads. |

## Steam Frame NPU acceleration (Hexagon v75 HMX + HVX)

The Steam Frame's SM8650 SoC includes a Hexagon v75 CDSP with an HMX matrix engine and 8 MB of on-chip VTCM, driven
through Valve's bare-metal `dsp-sm8650` kernel driver and `@dsp_service` rather than Qualcomm's QNN / FastRPC stack.
This fork includes a self-contained, zero-closed-dependency bare-metal NPU backbone (`cdsp_hmx`) for the hand detector
and tracking models. Full technical details are in
[docs/CDSP_HMX_TECHNICAL_REPORT.md](docs/CDSP_HMX_TECHNICAL_REPORT.md) and
[docs/STEAM_FRAME_NPU_HMX_RESEARCH.md](docs/STEAM_FRAME_NPU_HMX_RESEARCH.md).

### Highlights

- **Non-invasive and update-safe**: [tools/cdsp_hmx_setup.sh](tools/cdsp_hmx_setup.sh) verifies the SHA256 of
  `/opt/steamvr/drivers/cv/bin/linuxarm64/cdsp_sm8650.mbn`, patches a cached copy with a 4-byte trampoline, writes a
  **~15 KB** Hexagon v75 kernel ([src/cdsp/hmx_kernel.c](src/cdsp/hmx_kernel.c), fitting well inside the 32 KB L1I cache
  below `htid 0`'s stack) into the unused zero cave at `0x87020000`, and loads it via a systemd drop-in. Nothing in
  `/opt/steamvr`, the kernel, or the DTB is touched, and no reboot is required; if a SteamOS update changes the
  firmware hash or the NPU encounters repeated runtime errors, UmeFrame falls back automatically to CPU `ncnn_fp16`.
- **Full-speed 979.2 MHz HMX + 750 MHz AXI Master boost**: on first call, idempotently brings up 979.2 MHz HMX
  (**11.73 TFLOPS** measured FP16, 5.56 ns per 32×32 tile). During each inference call, safely raises SM8650 `Core2 PLL`
  (`0x32002000`) and `AXIM RCG` (`0x32008254`) from stock 19.2 MHz XO (~1.21 GB/s DDR) to **750 MHz** (~11 GB/s DDR,
  hardware finding credited to [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)) and restores the
  exact original clock registers before returning—keeping idle power unchanged.
- **Pure single-thread `htid 4` execution & full Valve coexistence**:
  - Runs exclusively on the dispatched caller thread (`htid 4`, `XA=0` + HMX) with **zero Valve firmware worker-slot
    writes and zero `resume()` calls**—never touching `htid 0/1/2` or concurrent `Gazenet` eye tracking (`htid 3`, `XA=3`).
  - Weights live in the unused region of the 32 MB DMA-BUF (Slot 0: `3 MB` for `det_v81`, Slot 1: `8.5 MB` for
    `fwdpe`/`umetrack`, control block at `+0x1fff000`, clear of `cdspSharedData`).
  - VTCM workspace is confined to `0x31000000..0x316f0000` (`TLB[8]` for activations and small static weights,
    `TLB[9]` for the 2.66 MB weight buffer and 288 KB AH pool, never crossing a 4 MB TLB boundary), physically isolated
    from concurrent `Gazenet` eye tracking (`0x31700000..0x31776600`) and synchronized with `K2v3` via the firmware's
    atomic lock `sh[2]`.
- **End-to-end kernel & host optimizations**: native HMX 2-pixel interleaved VTCM layout, sliding-window 3×3 im2col
  (1 load + 2 `vror` + 1 `vmux`), 2-cycle reciprocal-multiply indexing, branchless layer-0 packing, non-negative FP16
  MaxPool fast path, double-buffered HMX output pipeline, inactive detector slot skipping, plus ARM64 NEON hardware
  FP16 conversion and `poll()`-based zero-spin IPC.

### CPU vs NPU benchmarks (measured on Steam Frame)

#### 1. Standalone backbone benchmark (`fht_hmx_bench`, 20-run average, 1T `htid 4` + 750 MHz AXI save/restore)

| Backbone | Input → Output | NPU (`cdsp_hmx` FP16) vs FP32 | CPU (`ncnn_int8`) vs FP32 | NPU latency (CDSP kernel) | 3T A720 CPU latency |
|---|---|---|---:|---:|---:|
| `det_v81_backbone` (2 cams) | `2×128×160 → 2×256×16×20` | **`cos_sim=0.999999`**, `max_abs=0.00051` | `cos_sim=0.622763`, `max_abs=0.33644` | **3.06 ms** (**2.15 ms** kernel, **2.46× faster**) | 7.54 ms |
| `fwdpe_backbone` (2 hands, 2 cams) | `4×96×96 → 4×60×4×4` | **`cos_sim=1.000000`**, `max_abs=0.00053` | `cos_sim=0.999747`, `max_abs=0.01352` | **4.57 ms** (**3.75 ms** kernel, **1.63× faster**) | 7.45 ms |
| `umetrack_backbone` (2 hands, 2 cams) | `4×96×96 → 4×72×6×6` | **`cos_sim=1.000000`**, `max_abs=0.00080` | `cos_sim=0.998099`, `max_abs=0.15808` | **4.56 ms** (**3.70 ms** kernel, **1.63× faster**) | 7.44 ms |

#### 2. Live `fht-trackerd` comparison (SteamVR + eye tracking running concurrently)

| Metric | ARM CPU (`ncnn_int8`, 3×A720) | Steam Frame NPU (`cdsp_hmx`, 1T HMX FP16 + 750 MHz AXI) | Improvement |
|---|---|---|---|
| **`DET_V81` full hand search** | `21.4 – 23.7 ms` | **`9.9 – 10.5 ms`** | **~2.2× faster**, with no INT8 detection degradation |
| **Live tracking frame time** | 1 hand `6.0–8.6 ms` / 2 hands `~15.3 ms` | 1 hand `~2.4–4.7 ms` / 2-hand backbone **`4.57 ms`** | Comfortably fits 30 / 60 / 90 Hz budgets |
| **`fht-trackerd` CPU usage** | **~48–66% of one big core** | **~13–23% of one core** | **~55–75% CPU offload**, less contention with VR games |
| **Numerical accuracy (vs FP32)** | INT8 quantized (`det_v81` degrades notably) | **Pure FP16 near-lossless (`cos_sim >= 0.999999`)** | No per-user INT8 calibration needed |
| **Valve eye tracking (Gazenet)** | Working | **Working (zero conflicts under load, no `SIGSTOP`)** | Full native coexistence |

### Enabling and disabling NPU acceleration

After building on the Steam Frame:

```bash
# 1. Build the Hexagon v75 HMX kernel and install the SHA256-verified drop-in (does not touch /opt/steamvr)
sudo bash tools/cdsp_hmx_setup.sh enable

# 2. Enable the NPU backbone in ~/.config/frame-hand-tracking/handtracking.conf:
#    umetrack_backbone = cdsp_hmx

# 3. Restart the tracker service
systemctl --user restart fht-trackerd

# Optional: run accuracy and latency benchmarks (FHT_HMX_AXIM=0 compares against stock 19.2 MHz XO AXI)
./build/fht_hmx_bench ~/.local/share/frame-hand-tracking/models/umetrack 20

# To revert to CPU mode at any time:
sudo bash tools/cdsp_hmx_setup.sh disable
# Then set umetrack_backbone = ncnn_int8 in handtracking.conf and restart fht-trackerd
```

## Requirements

- A **Steam Frame** with SSH enabled, on the same network as your PC.
- A **PC** with Windows 10/11 (64-bit) or 64-bit Linux, an OpenSSH client, and SteamVR (run at least once) if you
  want hands in PC games.
- Free space on the PC for the model build: the installer fetches its own Python, PyTorch (CPU) and a few packages the first time.

## Install

1. Download the latest **UmeFrame** release for your PC from the [Releases](https://github.com/Minty245/UmeFrame/releases) page and unpack it.
2. Run the installer: **Windows**: double-click `install.bat`. **Linux**: run `./install.sh` in a terminal.
3. Answer its questions (what to install, the Frame's address, which models, the camera tap). Then it builds the
   models, installs everything on the Frame and on this PC, and restarts SteamVR on the Frame.
4. If SteamVR is open on your PC, restart it. The hands arrive on UDP port 27870, so your firewall has to let them
   in. **Windows**: if it asks whether SteamVR may use the network, allow it. **Linux**: if you use a firewall,
   open the port: `sudo ufw allow 27870/udp`, or with firewalld
   `sudo firewall-cmd --permanent --add-port=27870/udp && sudo firewall-cmd --reload`. The installer reminds you
   if it sees one.

The download's `README.txt` has every option, including installing without questions, PC only or Frame only.
To update, run the newer installer the same way: it reuses the models it built before. To remove it: run
`uninstall.bat` (Linux: `./uninstall.sh`). It asks whether to remove it from the Frame, this PC or both, and whether
to keep your settings files for a later reinstall.

### Installing or updating from the Frame itself (no PC)

In a terminal on the Frame (Desktop Mode's Konsole, or SSH from any computer), this downloads the latest release's
Frame part and installs it:

```bash
cd ~ && curl -fLO https://github.com/Minty245/UmeFrame/releases/latest/download/frame_install.sh && curl -fLO https://github.com/Minty245/UmeFrame/releases/latest/download/fht-frame.tar.gz && bash frame_install.sh install-prebuilt fht-frame.tar.gz; rm -f fht-frame.tar.gz
```

It's one line: copy all of it. Then restart SteamVR on the Frame (or add `--restart-steamvr` right after
`fht-frame.tar.gz`, before the `;`). It keeps your settings and the
models you have, so it's the quick way to **update**.

**No PC at all?** The models can be built on the Frame itself, in a few minutes: measured on a Frame, downloads
included, UmeTrack's took about 1.5 minutes. It needs about 1 GB of downloads the first
time and ~1.3 GB of space for the build tools. (With a PC, the PC installer does the same and also sets up hands in
PC games.) The installer offers it on a first install, or add an option in the same place:

- `--build-models umetrack`: UmeTrack's models, from Meta's public release.
- `--build-models meta --firmware <your firmware archive's base URL>`: Meta's Quest 3 models from firmware you
  provide (UmeTrack's are built too, as the fallback). `--firmware-zip <zip>` takes a firmware zip you
  already have instead.

Do it while you're not playing. Later updates keep the models, so it's a one-time step. It installs nothing on a PC, so hands in PC games over
Steam Link still need the PC installer.

## Using it

**Gestures**

| Gesture | What it does |
|---|---|
| Point, pinch thumb and index | Click with the laser |
| Pinky pinch | Right click (dashboard) / menu (games) |
| Middle pinch, move up or down | Scroll the dashboard. Let go while moving to flick; any pinch stops it |
| Open palm towards you, pinch and let go | Open or close the SteamVR dashboard |
| Open palm towards you, pinch and keep holding | Recenter (like holding the Steam button: let go once the indicator is ready) |
| Both open palms towards you, pinch both, hold still a moment | Toggle passthrough |
| Thumb swipes (Meta's models) | Scroll |
| Tap your thumb on the side of your index finger (Meta's models) | Click |

The same with pictures, and only what you have turned on: open **UmeFrame** from your apps on the Frame and pick **Guide**.

**Controllers**: just pick one up. That hand switches to the controller as soon as it moves in your hand, and back
to your hand a second or two after you put it down and your hand is in view.

### Desk keyboard and touchpad

New, and still experimental. They need **Meta's models**, a hand model that isn't **Off**, and a desk or table.

Rest both hands flat on the desk for a moment and the keyboard appears under them. What you type goes to the Frame as from
a real keyboard. While your hands are on it they don't point or pinch: lift one about 10 cm (4 in) to get its laser back.

| On the keyboard | What it does |
|---|---|
| Pat the desk twice with both hands, then leave them there | Moves the keyboard under them |
| Press a word's first letter, slide over the others, lift | Types the word (English). Wrong one? Tap another above the keys, or Backspace |
| Tap Shift twice | Caps Lock on or off (a light on Shift shows it) |
| Keep your finger on Backspace, Enter or an arrow | Repeats it |
| Press the space bar and slide along it | Moves the text cursor |
| Press Backspace and slide left | Highlights words, to erase or type over |

The **touchpad** is off at first. Turn it on in the **Keyboard** tab, beside the keys, below them, or on
its own if your desk is small. Left-handed? Set **Touchpad hand** to **Left**, and it moves to the left of the keys:

| On the touchpad | What it does |
|---|---|
| Slide one finger | Moves the pointer |
| Tap with one, two or three fingers | Click, right click, middle click |
| Tap, then touch again and slide | Drags |
| Slide two fingers | Scrolls |
| Tap "abc" in its corner | Turns it into a small keyboard to swipe words on with one hand. The same corner turns it back |

The **Keyboard** tab is in the **UmeFrame** app (not in SteamVR Settings). It also has themes, colors, key sounds, how
see-through the keys are, and **Autocorrect** (off at first). Autocorrect can't tell when you're typing a password, so leave
it off for those.

**Updating from 1.2.0 or older?** Meta's models have to be built once more to add the keyboard. The installer notices and
offers it: say yes and give it your firmware again. Said no? Run it again any time.

### Settings

On the Frame, open **SteamVR Settings → UmeFrame** in the dashboard.

Navigate between the different sections of the settings page by selecting it from the "Tab" select box at the top of the page.

- **Tracking** - Enable/disable UmeFrame, select a model to use, or tweak tracking parameters.
- **Hand model** - All settings related to how & when your hands are rendered. **Real hands** shows your own hands, with a
  slider for how much around them you see.
- **Gestures** - Behavioral tweaks for hand tracking - customize the dashboard, recenter and passthrough gestures, and more.

Most changes apply immediately. Some will ask for confirmation, allowing you to undo the change.

You may also open the standalone **UmeFrame** app from the system dashboard's "+" menu. It has the same settings, plus the
**Keyboard** and **Guide** tabs.

**Tracking → Tracking frequency** sets how often the cameras capture your hands. Higher frequencies make tracking
smoother, quicker and use more battery. Will ask for confirmation first.

| Tracking frequency | Hands | Controllers |
|---|---|---|
| Default | 30 frames a second | Tracked |
| 60 Hz | 60 frames a second | Tracked |
| 90 Hz | 90 frames a second | **Not tracked** (the cameras stop taking the controllers' frames) |

How it works, so you know what it touches: the Frame's tracking service (Valve's XRService) can switch its cameras
between modes and frame rates while it runs, but only from inside, through its own hidden dashboard. When you change
**Tracking frequency**, the camera tap (which already runs inside XRService) calls those same two functions, and also sets the
camera mode XRService has configured, **in XRService's memory only**, so XRService doesn't switch it straight back.
Nothing in Valve's files changes: when XRService restarts it starts from its own settings, and the camera tap applies
your choice again a few seconds later. It only does this on the exact XRService version it was made for (checked
before every switch); on any other version it does nothing and the switch falls back to editing XRService's settings
file and restarting it (head tracking pauses ~15 s). The camera tap only applies a saved **Tracking frequency** choice.

**[Prediction strength](docs/STEAMVR_DRIVER.md#filtering-prediction-and-upsampling)** scales
predicted hand motion. Frame and PC each default to 50%. At 0%, hands still move at display rate.

**Settings files**, for everything else (each setting is explained in the file):
- On the Frame: `~/.config/frame-hand-tracking/handtracking.conf` (tracking and CPU/NPU backend) and `~/.config/frame-hand-tracking/driver.txt` (SteamVR driver, hand model).
- On the PC: `%LOCALAPPDATA%\FrameHandTracking\driver.txt` (Linux: `~/.config/frame-hand-tracking/driver.txt`).

**Your own hand model**: [docs/HAND_MODELS.md](docs/HAND_MODELS.md).

## Troubleshooting

| Problem | Try |
|---|---|
| No hands on the Frame | In **SteamVR Settings → UmeFrame → Tracking**, check **Hand tracking**. Check the tracker's log: `journalctl --user -u fht-trackerd -f` on the Frame. |
| UmeFrame says "Tracker not running" | Restart the headset (a full restart, not sleep). If it says "No hand models installed", run the [on-headset installer](#installing-or-updating-from-the-frame-itself-no-pc) again and press Enter when it offers to build them. |
| No hands in PC games | Look in SteamVR's `vrserver.txt` on the PC for lines starting `[fht]`. `[fht] listening on UDP` means the driver loaded; if hands never arrive, check your firewall allows SteamVR on UDP 27870. |
| `cdsp_hmx` not activating or falling back to CPU | Run `bash tools/cdsp_hmx_setup.sh status` to verify `dsp_service` and the drop-in are active, and confirm FP32 `.ncnn.param`/`.bin` files exist in the model directory. |
| The desk keyboard doesn't appear | It needs Meta's models, built with 1.3.0 or newer ([how](#desk-keyboard-and-touchpad)), and a hand model that isn't **Off**. Rest both hands flat and side by side, where the headset sees them. |
| Babble Frame Runtime loses the PC after a few minutes of streaming | Update Babble Frame Runtime and SteamVR: both have fixed it. |
| A controller doesn't reach the PC while streaming | Steam Link only shares controllers that are on when streaming starts: turn them on first. Or set **While streaming from a PC, prioritize** to **Controllers** under **Gestures**: controllers can then join any time, but the Frame's own windows need a controller while streaming. |
| Hands drop out | Light helps: very dark or very bright rooms make tracking harder. Keep your hands in front of you, not low at your sides. |

When reporting a problem, please attach the tracker log (`journalctl --user -u fht-trackerd --since "20 min ago" --no-pager > ~/fht_trackerd.txt`)
and `vrserver.txt` from the Frame and the PC (`C:\Program Files (x86)\Steam\logs\vrserver.txt` on Windows).

## Building from source

The release workflow (`.github/workflows/release.yml`) builds everything: the Frame's programs on an ARM64 Linux
runner, the PC driver for Windows and Linux. To build and install onto a Frame from a checkout instead, see
`installer/install_frame.ps1` and [docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md). The C++ code builds with CMake;
`fht_tests` and `fht_model_tests` run the unit tests. On the Frame, `sudo bash tools/cdsp_hmx_setup.sh enable` builds
and installs the Hexagon v75 NPU kernel using the Frame's preinstalled `clang 21` and `ld.lld`.

## Credits and licences

UmeFrame is made by **Minty** and **Lumince**, and released under the [MIT licence](LICENSE).

It stands on other people's work:
- **Hexagon / HMX ISA & Steam Frame CDSP references**: `CUB3D/ghidra-hexagon-sleigh`, `n-o-o-n/idp_hexagon`,
  `haozixu/htp-ops-lib`, `taowen/hexagon-tutorial`, `omnimind-ai/OmniOp-NPU`, and
  [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame) (SM8650 Q6 AXI Master 750 MHz clock finding).
- **Meta**: [UmeTrack](https://github.com/facebookresearch/UmeTrack) (CC BY-NC 4.0, built on your PC, not shipped), and
  the Quest 3 hand tracking models (built on your PC from your own firmware, not shipped).
- **Google**: [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) models (Apache-2.0).
- **Destin Moss**: the model and word search for swiped words, from [Swipe Keyboard](https://github.com/itsdestin/swipe-keyboard) (MIT).
- **Wolf Garbe**: [SymSpell](https://github.com/wolfgarbe/SymSpell)'s English word list (MIT), for autocorrect.
- [BetterFrameKeyboard](https://github.com/hardwaresteam/BetterFrameKeyboard) (MIT): the color themes for the desk keyboard.
- **Ultraleap**: the GenericHand model (Apache-2.0).
- **Valve**: the glove model from the SteamVR Unity Plugin (BSD-3-Clause) and the OpenVR SDK headers (BSD-3-Clause).
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [ncnn](https://github.com/Tencent/ncnn) (BSD-3-Clause),
  [RmlUi](https://github.com/mikke89/RmlUi) (MIT),
  [stb](https://github.com/nothings/stb) (MIT / public domain), the Inter and JetBrains Mono fonts (OFL),
  [uv](https://github.com/astral-sh/uv) (MIT / Apache-2.0).

Each folder in `third_party/` has its source and licence. What may and may not go in this repo: [docs/LEGAL.md](docs/LEGAL.md).
UmeFrame isn't affiliated with or endorsed by Valve or Meta.

## AI disclosure

The original UmeFrame project was built with substantial help from AI: Minty and Lumince led product design,
interaction quality, research, real-hardware testing, and engineering decisions, while Claude (Anthropic) wrote much of
the code and documentation and helped diagnose issues under their direction. The SM8650 Hexagon v75 bare-metal HMX
reverse engineering, kernel porting, and performance optimization in this fork were likewise completed and verified on
Steam Frame hardware through collaboration between zymooll and Gemini 4 Neno.

## To do

- [ ] Demo video showing it all off
- [x] Pure single-thread `htid 4` CDSP HMX FP16 kernel + per-call 750 MHz Q6 AXI Master clock boost (`det_v81` 3.06 ms / `fwdpe` 4.57 ms / `umetrack` 4.56 ms)
