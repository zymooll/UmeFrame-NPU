# UmeFrame-NPU

[English](README.md) | **简体中文**

**面向 Valve Steam Frame 的摄像头手部追踪方案（集成裸机 Hexagon v75 CDSP NPU 979.2 MHz HMX FP16 + 750 MHz AXI Master 硬件加速）。**

**UmeFrame-NPU** 是从原项目 [Minty245/UmeFrame](https://github.com/Minty245/UmeFrame)（已同步至上游 `v1.3.2`）独立分离出来的自主研究仓库。它利用 Steam Frame 自带的追踪摄像头实时识别双手并作为标准追踪手部输入 SteamVR——在支持手指追踪的游戏中提供完整手指骨骼，在其它游戏中将捏合手势映射为手柄按键，同时支持仪表板、滚动、视角重置、透视切换以及 Meta 实验性桌面键盘与触控板，覆盖 Frame 本机与 Steam Link 串流 PC VR。

> **独立仓库说明**：上游 UmeFrame 希望等待外部共享 NPU 守护进程（如 Hexecutor）或 Valve 官方接口后再集成 NPU 支持；本仓库继续面向 Steam Frame 开展独立的裸机 Hexagon v75 HMX + HVX 研究与性能优化——在**纯单线程 `htid 4`**、**零内核模块**、**零修改 `/opt/steamvr`**、**与 Valve 原生眼动追踪（`Gazenet`）及手柄追踪（`K2v3`）完全共存**的前提下，实现 **FP16 近似无损精度（`cos_sim >= 0.999999`）**、**1.6×–2.9× 反超 3 核大核 CPU** 并卸载 **~55–75% 单核大核 CPU 占用**。

---

## 快速安装指南

以下全部安装脚本与源码地址均已指向**当前 Git 仓库（`https://github.com/zymooll/UmeFrame-NPU`）**。

### 方式一：直接在 Steam Frame 本机安装（无需 PC）

在 Steam Frame 终端（桌面模式 Konsole，或从任意设备 SSH 登录 `steamos@frame.local`）执行：

#### A. 从当前 Git 仓库克隆并安装（推荐）

```bash
git clone https://github.com/zymooll/UmeFrame-NPU.git ~/UmeFrame-NPU \
  && cd ~/UmeFrame-NPU \
  && bash installer/frame_install.sh install . --restart-steamvr
```

#### B. 通过 GitHub 源码归档一行命令安装（无需 `git`）

```bash
cd ~ \
  && curl -fLO https://raw.githubusercontent.com/zymooll/UmeFrame-NPU/main/installer/frame_install.sh \
  && curl -fL -o fht-src.tar.gz https://github.com/zymooll/UmeFrame-NPU/archive/refs/heads/main.tar.gz \
  && bash frame_install.sh install fht-src.tar.gz --restart-steamvr; rm -f fht-src.tar.gz
```

**首次在 Frame 上构建手追模型**（追加在 `install .` 或 `install fht-src.tar.gz` 之后；首次约 1.5–2.5 分钟、约 1 GB 下载，后续更新会自动复用已构建模型）：
- **UmeTrack（默认公开模型）**：追加 `--build-models umetrack`
- **Meta Quest 3 模型**（精度最佳，支持拇指微手势 + 桌面键盘/触控板，基于用户自备固件本地构建）：
  追加 `--build-models meta --firmware <你的固件归档基础 URL>`（本地已有压缩包可用 `--firmware-zip <路径或 URL>`）。

#### 启用裸机 CDSP HMX NPU 加速

在 Frame 上完成上方安装后，执行以下 3 步即可开启 NPU 加速：

```bash
# 1. 使用 Frame 预装的 clang 21 + ld.lld 编译 14.4 KB Hexagon v75 HMX 内核，
#    并启用 SHA256 校验的 systemd drop-in（绝不修改 /opt/steamvr 与内核/DTB）
sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable

# 2. 在 handtracking.conf 中启用 NPU 卷积主干
sed -i 's/^umetrack_backbone = .*/umetrack_backbone = cdsp_hmx/' ~/.config/frame-hand-tracking/handtracking.conf

# 3. 重启手追服务生效
systemctl --user restart fht-trackerd

# 可选：运行精度（vs FP32）与延迟（vs 3 核 A720 CPU）基准测试
~/.local/share/frame-hand-tracking/build/fht_hmx_bench ~/.local/share/frame-hand-tracking/models/umetrack 20
```

**随时一键回退原版 CPU 模式：**

```bash
sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh disable
sed -i 's/^umetrack_backbone = .*/umetrack_backbone = ncnn_int8/' ~/.config/frame-hand-tracking/handtracking.conf
systemctl --user restart fht-trackerd
```

---

### 方式二：从 PC 通过 SSH 部署（适用于同时需要 Steam Link 串流 PC VR）

在运行 Windows 10/11（64 位）或 64 位 Linux 的 PC 上克隆本仓库（需 Frame 开启 SSH 且与 PC 处于同一局域网）：

```powershell
# 1. 在 PC 上克隆本仓库
git clone https://github.com/zymooll/UmeFrame-NPU.git
cd UmeFrame-NPU

# 2. 通过 SSH 推送源码并在 Frame 上编译安装（如非默认主机名请将 frame.local 替换为 Frame IP）
powershell -ExecutionPolicy Bypass -File installer\install_frame.ps1 -Target steamos@frame.local

# 可选：在 PC 端构建模型并同步至 Frame：
#   ... -Models umetrack
#   ... -Models meta -Firmware <你的固件归档基础 URL>

# 3. 通过 SSH 在 Frame 上启用 CDSP HMX NPU 加速
ssh steamos@frame.local "sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable && sed -i 's/^umetrack_backbone = .*/umetrack_backbone = cdsp_hmx/' ~/.config/frame-hand-tracking/handtracking.conf && systemctl --user restart fht-trackerd"
```

#### 编译并安装匹配版本的 PC 端 SteamVR 驱动（Steam Link 串流必需）

请保证 PC 端驱动与 Frame 端协议版本一致（`v1.3.2`）：
- **Windows（Visual Studio 2022 + CMake）**：
  ```powershell
  cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DFHT_BUILD_TESTS=OFF
  cmake --build build --config Release --target driver_fht
  ```
  将生成的 `build\fht\*` 复制到 `%LOCALAPPDATA%\FrameHandTracking\driver\fht`（或通过 SteamVR `vrpathreg.exe adddriver` 注册，详见 [docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md)），重启 PC 端 SteamVR，并在防火墙放行 **UDP 27870** 端口。
- **构建全平台本地发布包**（Windows + Linux PC 驱动 + Frame 预编译包 + 单元测试）：运行 `powershell -ExecutionPolicy Bypass -File release\build_local.ps1`（需 WSL Ubuntu 或 Docker + VS2022）。

### 日常更新与卸载

- **在 Frame 上从 Git 拉取更新**：
  ```bash
  cd ~/UmeFrame-NPU && git pull \
    && bash installer/frame_install.sh install . --restart-steamvr \
    && sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh enable \
    && systemctl --user restart fht-trackerd
  ```
  更新会自动保留现有配置（`~/.config/frame-hand-tracking/`）和已构建模型，并无损合并新配置项。
- **卸载 Frame 端组件**：
  ```bash
  sudo bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh disable
  bash ~/.local/share/frame-hand-tracking/src/installer/frame_install.sh uninstall --restart-steamvr
  # 追加 --purge 可同时删除 ~/.config/frame-hand-tracking 配置文件
  ```

---

## Steam Frame NPU 加速方案（Hexagon v75 HMX + 750 MHz AXI）

Steam Frame 搭载的 SM8650 内置 Hexagon v75 CDSP（含 HMX 矩阵引擎与 8 MB 片上 VTCM），系统未启用高通官方 QNN / FastRPC 栈，而是采用 Valve 自研裸机驱动 `dsp-sm8650` + `@dsp_service`。完整技术报告见 **[docs/CDSP_HMX_TECHNICAL_REPORT.md](docs/CDSP_HMX_TECHNICAL_REPORT.md)** 与研究档案 **[docs/STEAM_FRAME_NPU_HMX_RESEARCH.md](docs/STEAM_FRAME_NPU_HMX_RESEARCH.md)**。

### 方案亮点

- **零侵入、版本安全**：[tools/cdsp_hmx_setup.sh](tools/cdsp_hmx_setup.sh) 校验原版 `/opt/steamvr/drivers/cv/bin/linuxarm64/cdsp_sm8650.mbn` 的 SHA256，仅对缓存副本做 4 字节跳板补丁并向 `0x87020000` 全零空洞写入 **14.4 KB** Hexagon v75 内核（[src/cdsp/hmx_kernel.c](src/cdsp/hmx_kernel.c)，完整驻留 32 KB L1I 且严格低于 `htid 0` 栈区），通过 systemd drop-in 加载。**不改动 `/opt/steamvr`、不改内核/DTB、无需重启**；若系统升级导致哈希不匹配或运行期连续出错，自动平滑回退 CPU `ncnn_fp16`。
- **979.2 MHz 满血 HMX + 750 MHz AXI Master 按次动态升频**：
  - 首次调用时幂等点亮 979.2 MHz TURBO HMX（实测 **11.73 TFLOPS FP16**，5.56 ns / 32×32 tile）；
  - 每次推理期间，在已映射的 `TLB[6]` 中安全配置 `Core2 PLL`（`0x32002000`）与 `AXIM RCG`（`0x32008254`），将 Q6 AXI Master 从 Valve 原版 19.2 MHz 晶振（~1.21 GB/s DDR）提升至 **750 MHz**（~11 GB/s DDR，硬件发现致谢 [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)），推理结束后严格按序还原原始寄存器值，不增加待机功耗。
- **纯单线程 `htid 4` 执行，与 Valve 眼追及手柄追踪完全原生共存**：
  - 全程仅在当前被 Valve 固件调度进入的 `htid 4`（借用休眠 `htid 0` 的 `XA=0` + HMX）上单线程执行，**零写入 Valve 固件私有 worker 分发槽、零 `resume()` 唤醒**，不触碰 `htid 0/1/2` 与并发眼动追踪 `htid 3`（`XA=3`，无需 `SIGSTOP`）；
  - 权重常驻 32 MB DMA-BUF 空闲区（Slot 0 `3 MB` 放 `det_v81`，Slot 1 `8.5 MB` 放 `fwdpe`/`umetrack`，控制块位于 `+0x1fff000`，避开 `cdspSharedData`）；
  - VTCM 工作区严格限定于 `0x31000000..0x316f0000`（`TLB[8]` 放激活缓冲与静态小权重，`TLB[9]` 放 2.66 MB 权重缓冲与 288 KB AH 池，绝不跨 4 MB TLB 边界），与并发运行的 `Gazenet`（`0x31700000..0x31776600`）物理隔离，并与 `K2v3` 复用原子功能锁 `sh[2]` 互斥。
- **全链路算子与宿主深度优化**：原生 HMX 2-pixel 交织 VTCM 排布、滑动窗口行段 3×3 im2col（1 读 + 2 `vror` + 1 `vmux`）、2 周期倒数乘法索引、无分支第 0 层组装、非负 FP16 MaxPool 快速路径、双缓冲 HMX 输出流水线、非活跃检测槽位跳过，以及 ARM64 NEON 硬件 FP16 转换与 `poll()` 零轮询 IPC。

### 真机性能与精度实测（Steam Frame）

#### 1. 独立主干基准测试（`fht_hmx_bench`，20 轮均值，纯单线程 `htid 4` + 750 MHz AXI）

| 模型主干 | 输入 → 输出 | NPU (`cdsp_hmx` FP16) 精度 vs FP32 | CPU (`ncnn_int8`) 精度 vs FP32 | NPU 端到端延迟（CDSP 核内） | 3T A720 CPU 延迟 |
|---|---|---|---:|---:|---:|
| `det_v81_backbone`（双摄） | `2×128×160 → 2×256×16×20` | **`cos_sim=0.999999`**, `max_abs=0.00051` | `cos_sim=0.622763`, `max_abs=0.33644` | **2.54–3.06 ms**（核内 **2.15 ms**，**2.5×–2.9× 快于 CPU**） | 7.34–7.54 ms |
| `fwdpe_backbone`（双手双摄） | `4×96×96 → 4×60×4×4` | **`cos_sim=1.000000`**, `max_abs=0.00053` | `cos_sim=0.999747`, `max_abs=0.01352` | **4.22–4.57 ms**（核内 **3.75 ms**，**1.6×–1.9× 快于 CPU**） | 7.45–7.90 ms |
| `umetrack_backbone`（双手双摄） | `4×96×96 → 4×72×6×6` | **`cos_sim=1.000000`**, `max_abs=0.00080` | `cos_sim=0.998099`, `max_abs=0.15808` | **4.13–4.56 ms**（核内 **3.70 ms**，**1.6×–1.9× 快于 CPU**） | 7.44–7.80 ms |

*(支持通过环境变量 `FHT_HMX_AXIM` 免重编 A/B 对比：`1` = 默认按次 750 MHz 升降频、`0` = 原版 19.2 MHz XO、`2` = 常驻 750 MHz。)*

#### 2. 实机 `fht-trackerd` 端到端系统对比（SteamVR + 眼追并发运行）

| 指标 | ARM CPU 基线（`ncnn_int8`, 3×A720） | Steam Frame NPU（`cdsp_hmx`, 1T HMX FP16 + 750 MHz AXI） | 提升效果 |
|---|---|---|---|
| **`DET_V81` 全流程手部搜索** | `21.4 – 23.7 ms` | **`7.1 – 8.5 ms`** | **提速 ~3.0×**，且彻底消除 INT8 检测精度退化 |
| **实时追踪帧耗时** | 单手 `6.0–8.6 ms` / 双手 `~15.3 ms` | 单手 `~3.2–4.9 ms` / 双手主干 **`4.22–4.57 ms`** | 轻松覆盖 30 / 60 / 90 Hz 全部帧率档位 |
| **`fht-trackerd` CPU 占用** | **~48–66% 单核大核** | **约 `13–23%` 单核** | **卸载 ~55–75% 大核 CPU**，显著降低游戏抢核抖动 |
| **数值精度（vs FP32）** | INT8 量化（`det_v81` 退化明显） | **纯 FP16 近似无损（`cos_sim >= 0.999999`）** | 无需针对个人手型重做 INT8 校准 |
| **Valve 眼动追踪（`Gazenet`）并发** | 正常 | **正常（无需暂停 `eyetracking`，约 2.2% CPU，全程零冲突）** | 完整原生共存 |

---

## 核心功能与使用说明

- **SteamVR 完整双手**：在 Frame 本机与 Steam Link 串流 PC VR 游戏中提供完整手指骨骼；仅支持手柄的游戏中自动将捏合映射为 Trigger、Grip、A/B/X/Y、Menu 与摇杆方向。
- **手柄与手部无缝切换**：拿起 Frame 手柄即自动切换至手柄控制；放下手柄且手部回到视野内后自动切回手部追踪。
- **快捷手势**：打开/关闭仪表板、中指捏合滚动、长按重置视角、双手透视切换（可在 Frame 应用列表打开 **UmeFrame → Guide** 查看图解说明）。
- **桌面虚拟键盘与触控板**（v1.3.0+，需 Meta 模型）：双手平放桌面停留 `0.5 s` 即可唤出键盘打字或滑行拼词；触控板默认关闭，可在 **UmeFrame → Keyboard** 标签页中启用并配置左手模式、配色与自动纠错。
- **手部可视化**：支持默认半透明手模、Valve 手套、*The Lab* 机械手（需自有副本）、[自定义 `.glb` 模型](docs/HAND_MODELS.md) 或 **Real hands**（从追踪摄像头抠出黑白真实双手）。
- **Tracking frequency（追踪频率）**（**SteamVR 设置 → UmeFrame → Tracking**）：支持 30 Hz / 60 Hz（保留手柄追踪）/ 90 Hz（仅手追）热切换，仅在 XRService 内存中生效、不改动 Valve 磁盘文件。

### 系统架构

```
 Frame 追踪摄像头 ──> camera tap ──> 追踪服务 (fht-trackerd) ──> Frame 本机 SteamVR 驱动
                                        │  [NPU cdsp_hmx / CPU ncnn] │
                                        │  手部检测、追踪、手势、键盘 └──> UDP 27870 ──> PC 端 SteamVR 驱动
                                        └──> 手模渲染 (hand view) + UmeFrame 设置
```

更多架构文档：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)、[docs/CAMTAP.md](docs/CAMTAP.md)、[docs/TRACKERD.md](docs/TRACKERD.md)、[docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md)。

### 手部追踪模型（不随仓库分发）

| 模型 | 说明 | 备注 |
|---|---|---|
| **UmeTrack**（默认） | Meta 公开研究模型 [facebookresearch/UmeTrack](https://github.com/facebookresearch/UmeTrack) | 本地从 Meta GitHub 拉取构建。协议 CC BY-NC 4.0（仅限非商业用途）。 |
| **Meta Quest 3 模型** | Quest 3 模型（`det_v81`、`fwdpe`、`mg_v32`、`skb_v32`、`stp_v32`） | 追踪精度最佳，支持拇指微手势与桌面键盘/触控板。由用户自备固件本地构建，本仓库不包含任何 Meta 专有文件。 |

### 配置文件路径

- **Frame 端**：`~/.config/frame-hand-tracking/handtracking.conf`（追踪与 CPU/NPU 后端）与 `~/.config/frame-hand-tracking/driver.txt`（SteamVR 驱动与手模）。
- **PC 端**：`%LOCALAPPDATA%\FrameHandTracking\driver.txt`（Linux：`~/.config/frame-hand-tracking/driver.txt`）。

---

## 故障排查

| 现象 | 排查建议 |
|---|---|
| Frame 本机看不到手 | 在 **SteamVR 设置 → UmeFrame → Tracking** 中确认 **Hand tracking** 已开启；查看实时日志：`journalctl --user -u fht-trackerd -f`。 |
| 启用 `cdsp_hmx` 后未走 NPU 或回退 CPU | 运行 `bash ~/.local/share/frame-hand-tracking/src/tools/cdsp_hmx_setup.sh status` 确认 `dsp_service` 与 drop-in 处于 active 状态，并核实 `~/.local/share/frame-hand-tracking/models/umetrack/` 下存在 FP32 `.ncnn.param/.bin` 文件。 |
| PC 串流游戏中看不到手 | 检查 PC 端 `vrserver.txt`（`C:\Program Files (x86)\Steam\logs\vrserver.txt`）中是否有 `[fht] listening on UDP`；确认防火墙已放行 **UDP 27870** 且 PC 端驱动与 Frame 端版本一致。 |
| 桌面键盘不出现 | 需使用 v1.3.0+ 重新构建的 Meta 模型（含 `skb_v32_int8.onnx` 与新版 `hand_model.json`），手模不能设为 **Off**，并在头显视野内平放双手。 |
| 串流时手柄无法传到 PC | 启动 Steam Link 前先开启手柄，或在 **Gestures** 标签页中将 **While streaming from a PC, prioritize** 设为 **Controllers**。 |
| 手部容易丢失 | 避免过暗或过亮环境，尽量将双手保持在视野前方而非身体两侧过低位置。 |

---

## 致谢与开源协议

UmeFrame 原项目由 **Minty** 与 **Lumince** 创作（[Minty245/UmeFrame](https://github.com/Minty245/UmeFrame)），基于 [MIT 协议](LICENSE) 发布。  
本独立 NPU 研究仓库（`UmeFrame-NPU`）基于以下开源社区成果：
- **HMX 指令集与 Steam Frame CDSP 参考**：`CUB3D/ghidra-hexagon-sleigh`、`n-o-o-n/idp_hexagon`、`haozixu/htp-ops-lib`、`taowen/hexagon-tutorial`、`omnimind-ai/OmniOp-NPU`，以及 [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)（SM8650 Q6 AXI Master 750 MHz 时钟发现）。
- **Meta**：[UmeTrack](https://github.com/facebookresearch/UmeTrack)（CC BY-NC 4.0，本地构建、不随仓库分发）及 Quest 3 手部追踪模型（由用户自备固件本地构建、不随仓库分发）。
- **Google**：[MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) 模型（Apache-2.0）。
- **Destin Moss**：[Swipe Keyboard](https://github.com/itsdestin/swipe-keyboard)（MIT）；**Wolf Garbe**：[SymSpell](https://github.com/wolfgarbe/SymSpell)（MIT）；[BetterFrameKeyboard](https://github.com/hardwaresteam/BetterFrameKeyboard)（MIT）。
- **Ultraleap**：GenericHand 手部模型（Apache-2.0）。
- **Valve**：SteamVR Unity Plugin 手套模型（BSD-3-Clause）与 OpenVR SDK 头文件（BSD-3-Clause）。
- 开源组件：[ONNX Runtime](https://github.com/microsoft/onnxruntime)（MIT）、[ncnn](https://github.com/Tencent/ncnn)（BSD-3-Clause）、[RmlUi](https://github.com/mikke89/RmlUi)（MIT）、[stb](https://github.com/nothings/stb)（MIT / Public Domain）、Inter & JetBrains Mono 字体（OFL）、[uv](https://github.com/astral-sh/uv)（MIT / Apache-2.0）。

各第三方组件来源与协议见 `third_party/` 目录，仓库合规边界说明见 [docs/LEGAL.md](docs/LEGAL.md)。UmeFrame-NPU 与 Valve 或 Meta 均无官方关联或背书。

## AI 协作说明

UmeFrame 原项目在开发过程中深度借助了 AI 协助：Minty 与 Lumince 负责产品设计、交互体验把控、研究调研、真机测试与工程决策，由 Claude（Anthropic）在其指导下编写大量代码、文档并协助定位问题。本 Fork 的 SM8650 Hexagon v75 裸机 HMX 逆向验证、内核移植与性能优化同样通过 zymooll 和 Gemini 4 Neno 协同在 Steam Frame 真机上实测完成。
