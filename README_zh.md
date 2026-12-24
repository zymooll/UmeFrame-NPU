# UmeFrame

[English](README.md) | **简体中文**

**面向 Valve Steam Frame 的摄像头手部追踪方案（含 Hexagon v75 CDSP NPU 裸机 HMX FP16 加速）。** UmeFrame 利用 Steam Frame 自带的追踪摄像头实时识别你的双手，并以标准追踪手部（Tracked Hands）输入到 SteamVR：在支持手指追踪的游戏中提供完整手指骨骼，在其它游戏中将捏合等手势映射为手柄按键，同时提供仪表板、滚动、视角重置、透视切换以及桌面键盘/触控板功能。支持 Steam Frame 本机 SteamVR 以及通过 Steam Link 串流的 PC VR 游戏。

> **状态说明**：早期预览版，日常使用已较为稳定，但仍可能存在边角问题，且 Steam / SteamOS 更新偶尔可能影响兼容性。  
> **NPU 加速支持**：支持将卷积主干网络卸载至 Steam Frame 内置的高通 SM8650 **Hexagon v75 CDSP NPU（979.2 MHz HMX FP16 + 750 MHz AXI Master + 128B HVX + 8 MB VTCM）** 纯单线程（`htid 4`）运行，在不修改 `/opt/steamvr` 与系统内核、不唤醒额外固件 worker 线程的前提下，实现 FP16 近似无损精度（`cos_sim >= 0.999999`）、**1.6×–2.5× 反超 3 核大核 CPU**，并与 Valve 原生眼动追踪、手柄追踪完全共存。

## 核心功能

- **SteamVR 完整双手**：在 Steam Frame 本机与串流 PC 端提供带完整手指骨骼的双手追踪。
- **捏合点击**：在 SteamVR 仪表板和游戏中用射线指向并捏合即可点击。
- **手柄与手部无缝切换**：拿起 Frame 手柄即自动切换至手柄控制；放下手柄且手部回到视野内后自动切回手部追踪（左右手独立切换）。
- **快捷手势**：无需手柄即可打开仪表板、滚动、重置视角（Recenter）与开关透视（Passthrough）。
- **桌面虚拟键盘与触控板**（需 Meta 模型，v1.3.0+）：双手平放桌面即可唤出键盘打字、滑动拼词或移动光标（详见下方[桌面键盘与触控板](#桌面键盘与触控板)）。
- **可视化手部模型与真实手部画面**：在仪表板与 SteamVR Home 中叠加显示手模（默认半透明手模、Valve 手套、*The Lab* 机械手或[自定义 `.glb` 模型](docs/HAND_MODELS.md)），或开启 **Real hands** 直接从追踪摄像头抠出黑白真实双手。
- **内置 SteamVR 设置与手势指南**：在 **SteamVR 设置 → UmeFrame** 中调整设置，并可在 **UmeFrame** 独立应用中查看 **Keyboard** 与带图示的 **Guide** 标签页。
- **CDSP HMX NPU 硬件加速（可选）**：通过 `umetrack_backbone = cdsp_hmx` 将手部检测（`det_v81`）与追踪（`fwdpe` / `umetrack`）卷积主干卸载至裸机 979.2 MHz HMX + 750 MHz AXI NPU 纯单线程执行，支持空槽位跳过及异常自动回退 CPU `ncnn_fp16`，零修改 `/opt/steamvr` 与系统内核。

## 适用场景

| 使用场景 | 支持效果 |
|---|---|
| 串流至 Frame 的 PC 游戏（Steam Link） | 完整双手。支持 SteamVR 手指追踪的游戏（如 *Half-Life: Alyx*、*The Lab* 等）直接获得完整手指数据；其余游戏将手势映射为手柄按键。VRChat 可直接读取手指并运行自带手势。 |
| 运行在 Frame 本机的 SteamVR 游戏 | 与 PC 端一致。 |
| Frame 本机独立 OpenXR 游戏（含 Android 版本） | 手势映射为 Frame 手柄按键；仅当游戏主动向 SteamVR 请求手部追踪时启用完整手指（目前多数尚未请求，例如 VRChat 的 Frame 版本）。 |
| 使用 Meta 私有手追扩展的 Quest 移植版 | 不支持：SteamVR 不提供 Meta 私有手追扩展。 |

当游戏仅支持手柄输入时，手势对应的按键映射如下：

| 手势 | 对应按键 |
|---|---|
| 食指捏合 | Trigger（扳机） |
| 握拳 | Grip（侧握键） |
| 中指捏合 | B（左手：Y） |
| 无名指捏合 | A（左手：X） |
| 小指捏合 | Menu（Frame 手柄游戏菜单键） |
| 拇指滑动（Meta 模型） | 摇杆方向 |

## 工作原理

```
 Frame 追踪摄像头 ──> camera tap ──> 追踪服务 (fht-trackerd) ──> Frame 本机 SteamVR 驱动
                                        │  [CPU ncnn / NPU HMX]     │
                                        │  手部检测、追踪、手势识别  └──> 局域网 ──> PC 端 SteamVR 驱动
                                        └──> 手模渲染 (hand view) + UmeFrame 设置
```

1. **Camera tap**：轻量级注入库，在 Valve 自带追踪服务（XRService）接收摄像头帧时旁路拷贝图像。默认只读，仅在调整 **Tracking frequency**（追踪频率）时才会切换摄像头模式（详见 [docs/CAMTAP.md](docs/CAMTAP.md)）。
2. **追踪服务（`fht-trackerd`）**：运行在 Frame 上的后台服务，从最多 4 路摄像头中检测手部、运行手部追踪神经网络（支持 ARM CPU `ncnn` 或 Hexagon v75 NPU `cdsp_hmx`）、在房间空间中持续追踪双手并解算捏合、微手势与桌面键盘/触控板。
3. **SteamVR 驱动（`fht`）**：同一份驱动同时运行于 Frame 本机与 PC 端 SteamVR，将手部数据转换为符合 Valve 骨骼规范的 SteamVR 手部输入、射线、按键信号，并负责手部/手柄自动切换。

更多架构细节见：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)、[docs/TRACKERD.md](docs/TRACKERD.md)、[docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md)。

### 手部追踪模型

UmeFrame 仓库本身不内置任何手追模型权重，安装器会在本地构建：

| 模型 | 说明 | 备注 |
|---|---|---|
| **UmeTrack**（默认） | Meta 公开研究模型 [facebookresearch/UmeTrack](https://github.com/facebookresearch/UmeTrack) | 由安装器从 Meta GitHub 拉取并本地构建。协议 CC BY-NC 4.0（仅限非商业用途），始终作为兜底模型安装。 |
| **Meta Quest 3 模型** | Meta Quest 3 使用的手追模型（`det_v81` + `fwdpe` + `mg_v32`） | 追踪精度最佳，支持拇指微手势滑动/轻触及桌面键盘与触控板。由用户自行提供 Quest 3 固件在本地构建，本仓库不包含任何 Meta 专有文件。 |

---

## Steam Frame NPU 加速方案（Hexagon v75 HMX + 750 MHz AXI）

Steam Frame 搭载的 SM8650 内置 Hexagon v75 CDSP（含 HMX 矩阵引擎与 8 MB 片上 VTCM），但系统未启用高通官方 QNN / FastRPC 栈，而是采用 Valve 自研裸机驱动 `dsp-sm8650` + `@dsp_service`。本仓库实现了一套完全独立、无闭源依赖的裸机 NPU 卷积主干引擎（`cdsp_hmx`），完整技术文档见 **[docs/CDSP_HMX_TECHNICAL_REPORT.md](docs/CDSP_HMX_TECHNICAL_REPORT.md)** 与研究档案 **[docs/STEAM_FRAME_NPU_HMX_RESEARCH.md](docs/STEAM_FRAME_NPU_HMX_RESEARCH.md)**。

### 方案亮点

- **零侵入、版本安全**：通过 [tools/cdsp_hmx_setup.sh](tools/cdsp_hmx_setup.sh) 校验原版 `/opt/steamvr/drivers/cv/bin/linuxarm64/cdsp_sm8650.mbn` 的 SHA256，仅对缓存副本做 4 字节跳板补丁并向 `0x87020000` 全零空洞写入约 **15 KB** Hexagon v75 内核（[src/cdsp/hmx_kernel.c](src/cdsp/hmx_kernel.c)，完整驻留 32 KB L1I 缓存且严格低于 `htid 0` 栈区），通过 systemd drop-in 加载。**不改动 `/opt/steamvr`、不改内核/DTB、无需重启**；若系统升级导致哈希不匹配或运行期连续出错，自动平滑回退 CPU `ncnn_fp16`。
- **979.2 MHz 满血 HMX + 750 MHz AXI Master 按次动态升频**：
  - 首次调用时幂等点亮 979.2 MHz TURBO HMX（实测 **11.73 TFLOPS FP16**，5.56 ns / 32×32 tile）；
  - 每次推理期间，在已映射的 `TLB[6]` 中安全配置 `Core2 PLL`（`0x32002000`）与 `AXIM RCG`（`0x32008254`），将 Q6 AXI Master 从原版 19.2 MHz 晶振（~1.21 GB/s DDR）提升至 **750 MHz**（~11 GB/s DDR，硬件发现致谢 [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)），推理结束后严格按序还原原始寄存器值，不增加待机功耗。
- **纯单线程 `htid 4` 执行，与 Valve 眼追及手柄追踪完全原生共存**：
  - 全程仅在当前被 Valve 固件调度进入的 `htid 4`（借用休眠 `htid 0` 的 `XA=0` + HMX）上单线程执行，**零写入 Valve 固件私有 worker 分发槽、零 `resume()` 唤醒**，不触碰 `htid 0/1/2` 与并发眼动追踪 `htid 3`（`XA=3`），兼容性和稳定性最佳；
  - 权重常驻 32 MB DMA-BUF 空闲区（Slot 0 `3 MB` 放 `det_v81`，Slot 1 `8.5 MB` 放 `fwdpe`/`umetrack`，控制块位于 `+0x1fff000`，避开 `cdspSharedData`）；
  - VTCM 工作区锁定于 `0x31000000..0x316f0000`（`TLB[8]` 放激活缓冲与静态小权重，`TLB[9]` 放 2.66 MB 权重缓冲与 288 KB AH 池，绝不跨 4 MB TLB 边界），与并发运行的眼动追踪 `Gazenet`（`0x31700000..0x31776600`）物理隔离，并与 `K2v3` 复用原子功能锁 `sh[2]` 互斥。
- **全链路算子与宿主深度优化**：原生 HMX 2-pixel 交织 VTCM 排布、滑动窗口行段 3×3 im2col（1 读 + 2 `vror` + 1 `vmux`）、2 周期倒数乘法索引、无分支第 0 层组装、非负 FP16 MaxPool 快速路径、双缓冲 HMX 输出流水线、非活跃检测槽位跳过，以及 ARM64 NEON 硬件 FP16 转换与 `poll()` 零轮询 IPC。

### CPU vs NPU 性能与精度对比（Steam Frame 真机实测）

#### 1. 独立主干基准测试（`fht_hmx_bench`，20 轮均值，纯单线程 `htid 4` + 750 MHz AXI 按次升降频）

| 模型主干 | 输入 → 输出 | NPU (`cdsp_hmx` FP16) 精度 vs FP32 | CPU (`ncnn_int8`) 精度 vs FP32 | NPU 端到端延迟（CDSP 核内） | 3T A720 CPU 延迟 |
|---|---|---|---:|---:|---:|
| `det_v81_backbone`（双摄） | `2×128×160 → 2×256×16×20` | **`cos_sim=0.999999`**, `max_abs=0.00051` | `cos_sim=0.622763`, `max_abs=0.33644` | **3.06 ms**（核内 **2.15 ms**，**2.46× 快于 CPU**） | 7.54 ms |
| `fwdpe_backbone`（双手双摄） | `4×96×96 → 4×60×4×4` | **`cos_sim=1.000000`**, `max_abs=0.00053` | `cos_sim=0.999747`, `max_abs=0.01352` | **4.57 ms**（核内 **3.75 ms**，**1.63× 快于 CPU**） | 7.45 ms |
| `umetrack_backbone`（双手双摄） | `4×96×96 → 4×72×6×6` | **`cos_sim=1.000000`**, `max_abs=0.00080` | `cos_sim=0.998099`, `max_abs=0.15808` | **4.56 ms**（核内 **3.70 ms**，**1.63× 快于 CPU**） | 7.44 ms |

#### 2. 实机 `fht-trackerd` 端到端系统对比（SteamVR + 眼追并发运行）

| 指标 | ARM CPU 基线（`ncnn_int8`, 3×A720） | Steam Frame NPU（`cdsp_hmx`, 1T HMX FP16 + 750 MHz AXI） | 提升效果 |
|---|---|---|---|
| **`DET_V81` 全流程手部搜索** | `21.4 – 23.7 ms` | **`9.9 – 10.5 ms`** | **提速 ~2.2×**，且彻底消除 INT8 检测精度退化 |
| **实时追踪帧耗时** | 单手 `6.0–8.6 ms` / 双手 `~15.3 ms` | 单手 `~2.4–4.7 ms` / 双手主干 **`4.57 ms`** | 轻松覆盖 30 / 60 / 90 Hz 全部帧率档位 |
| **`fht-trackerd` CPU 占用** | **~48–66% 单核大核** | **约 `13–23%` 单核** | **卸载 ~55–75% 大核 CPU**，显著降低游戏抢核抖动 |
| **数值精度（vs FP32）** | INT8 量化（`det_v81` 退化明显） | **纯 FP16 近似无损（`cos_sim >= 0.999999`）** | 无需针对个人手型重做 INT8 校准 |
| **Valve 眼动追踪（Gazenet）并发** | 正常 | **正常（无需暂停 `eyetracking`，全程零冲突）** | 完整原生共存 |

### 启用与回退 NPU 加速

在 Steam Frame 上完成构建后执行：

```bash
# 1. 编译 Hexagon v75 HMX 内核并启用 SHA256 校验 drop-in（零修改 /opt/steamvr）
sudo bash tools/cdsp_hmx_setup.sh enable

# 2. 在 ~/.config/frame-hand-tracking/handtracking.conf 中启用 NPU 主干：
#    umetrack_backbone = cdsp_hmx

# 3. 重启手追服务
systemctl --user restart fht-trackerd

# 可选：运行精度与延迟对比基准（传 FHT_HMX_AXIM=0 可与原版 19.2 MHz XO 时钟做 A/B 对比）
./build/fht_hmx_bench ~/.local/share/frame-hand-tracking/models/umetrack 20

# 如需随时回退原版 CPU 模式：
sudo bash tools/cdsp_hmx_setup.sh disable
# 并将 handtracking.conf 中的 umetrack_backbone 改回 ncnn_int8 后重启 fht-trackerd
```

---

## 环境要求

- 一台已开启 SSH 且与 PC 处于同一局域网的 **Steam Frame**。
- 一台运行 Windows 10/11（64 位）或 64 位 Linux 的 **PC**，装有 OpenSSH 客户端；若需在 PC 串流游戏中使用手追，PC 需至少运行过一次 SteamVR。
- PC 端留出足够磁盘空间用于首次构建模型（安装器会自动获取独立 Python、CPU 版 PyTorch 及依赖包）。

## 安装指南

1. 从 [Releases](https://github.com/Minty245/UmeFrame/releases) 页面下载最新原版安装包并解压（如需从源码编译并启用本仓库的 NPU 加速，请参考下方「从源码构建」）。
2. 运行安装程序：**Windows** 双击 `install.bat`；**Linux** 在终端运行 `./install.sh`。
3. 按提示完成配置（安装范围、Frame IP、模型选择、camera tap）。安装器会自动构建模型、部署至 Frame 与本机 PC，并重启 Frame 上的 SteamVR。
4. 若 PC 端 SteamVR 正在运行，请重启它。手部数据通过 **UDP 27870** 端口传输，请确保防火墙放行：
   - **Windows**：弹窗询问 SteamVR 网络权限时点击允许；
   - **Linux**：`sudo ufw allow 27870/udp`，或 firewalld：`sudo firewall-cmd --permanent --add-port=27870/udp && sudo firewall-cmd --reload`。

压缩包内 `README.txt` 列出了完整静默安装、仅装 PC 或仅装 Frame 等参数。更新只需再次运行新版安装器（会复用已构建模型）；卸载请运行 `uninstall.bat`（Linux：`./uninstall.sh`）。

### 仅在 Frame 本机安装或更新（无需 PC）

在 Frame 终端（桌面模式 Konsole 或任意设备 SSH）执行以下命令即可下载并安装 Frame 端组件：

```bash
cd ~ && curl -fLO https://github.com/Minty245/UmeFrame/releases/latest/download/frame_install.sh && curl -fLO https://github.com/Minty245/UmeFrame/releases/latest/download/fht-frame.tar.gz && bash frame_install.sh install-prebuilt fht-frame.tar.gz; rm -f fht-frame.tar.gz
```

完成后重启 Frame 上的 SteamVR（或在 `fht-frame.tar.gz` 后、`;` 前追加 `--restart-steamvr`）。该方式会保留现有设置与模型，适合快速**更新**。

**完全没有 PC？** 也可以直接在 Frame 本机构建模型（含下载在内，UmeTrack 约 1.5 分钟；首次需约 1 GB 下载与 ~1.3 GB 工具空间）。在同一位置追加以下参数即可：

- `--build-models umetrack`：从 Meta 公开仓库构建 UmeTrack 模型。
- `--build-models meta --firmware <你的固件归档基础 URL>`：基于用户自备固件构建 Meta Quest 3 模型（同时构建 UmeTrack 作为兜底）；本地已有压缩包可使用 `--firmware-zip <zip>`。

请在非游玩时段执行，后续更新会复用已构建模型。若需在 Steam Link 串流的 PC 游戏中使用手追，仍需在 PC 端安装驱动。

## 使用说明

**常用手势**

| 手势 | 功能 |
|---|---|
| 射线指向，拇指与食指捏合 | 点击 |
| 小指捏合 | 右键（仪表板）/ 菜单键（游戏） |
| 中指捏合并上下移动 | 滚动仪表板（移动中松手可惯性滑动，任意捏合停止） |
| 掌心朝向自己，捏合并松开 | 打开/关闭 SteamVR 仪表板 |
| 掌心朝向自己，捏合并保持按住 | 重置视角（类似长按 Steam 键，指示圈满后松开） |
| 双手掌心朝向自己，同时捏合并停顿片刻 | 开关透视（Passthrough） |
| 拇指滑动（Meta 模型） | 滚动页面 |
| 拇指轻触食指侧面（Meta 模型） | 点击 |

可在 Frame 应用列表打开 **UmeFrame** 并切换到 **Guide** 标签页查看已启用手势的图解说明。

**手柄切换**：直接拿起手柄移动即可瞬切至手柄；放下手柄且手部进入画面 1–2 秒后自动切回手部追踪。

### 桌面键盘与触控板

实验性新功能（v1.3.0+），需要 **Meta 模型**、手模不能设为 **Off**，并需要桌面或台面。

将双手平放在桌面上片刻即可在手下浮现虚拟键盘，输入内容会作为真实键盘发送给 Frame。手放在键盘上时不会触发射线或捏合，抬起单手约 10 cm 即可恢复射线：

| 键盘操作 | 功能 |
|---|---|
| 双手轻拍桌面两次并停留 | 将键盘移动到当前双手位置 |
| 按住首字母并连续滑过其余字母后抬起 | 英文滑行拼词（拼错可点击上方候选词或退格） |
| 双击 Shift | 开关 Caps Lock（Shift 键亮灯提示） |
| 按住 Backspace / Enter / 方向键 | 连续重复输入 |
| 按住空格键并左右滑动 | 移动文本光标 |
| 按住 Backspace 并向左滑动 | 选中词语以删除或替换 |

**触控板**默认关闭，可在 **UmeFrame** 独立应用的 **Keyboard** 标签页中开启（可置于键盘右侧、下方、左侧或单独显示，左手用户可将 **Touchpad hand** 设为 **Left**）：

| 触控板操作 | 功能 |
|---|---|
| 单指滑动 | 移动光标 |
| 单指 / 双指 / 三指轻点 | 左键 / 右键 / 中键 |
| 轻点后再次触碰并滑动 | 拖拽 |
| 双指滑动 | 滚动 |
| 点击角落 `abc` | 切换为单手滑行小键盘（再次点击切回） |

**Keyboard** 标签页还提供配色主题、按键音效、透明度以及 **Autocorrect**（默认关闭，输入密码时建议保持关闭）。从 1.2.0 或更早版本更新时，需使用固件重新构建一次 Meta 模型以加入桌面键盘/触控板模型。

### 设置

在 Frame 仪表板打开 **SteamVR 设置 → UmeFrame**（也可从系统仪表板 `+` 菜单打开包含 **Keyboard** 与 **Guide** 标签页的独立 **UmeFrame** 应用）：

- **Tracking**：开关手追、选择模型、调节追踪频率等参数。
- **Hand model**：手模显示设置，其中 **Real hands** 可直接显示追踪摄像头拍摄的黑白真实手部。
- **Gestures**：自定义仪表板、视角重置、透视切换手势及串流时的手/手柄优先级。

**Tracking → Tracking frequency（追踪频率）**：为手追分配更高摄像头帧率，追踪更顺滑跟手（略微增加耗电），支持热切换且不中断头部定位：

| 追踪频率档位 | 手部追踪帧率 | 手柄追踪 |
|---|---|---|
| Default（默认） | 30 Hz | 正常追踪 |
| 60 Hz | 60 Hz | 正常追踪 |
| 90 Hz | 90 Hz | **不追踪**（摄像头停止采集手柄帧） |

> **工作原理透明说明**：Frame 的追踪服务（Valve XRService）内部支持运行时切换摄像头模式与帧率。调整 **Tracking frequency** 时，运行于 XRService 进程内的 camera tap 会调用这两个内部函数，并**仅在 XRService 内存中**同步修改已配置模式，**不改动任何 Valve 磁盘文件**。每次切换前都会严格校验 XRService 版本；遇到未知版本时自动回退为修改配置文件并重启 XRService（头显定位会暂停约 15 秒）。camera tap 仅应用已保存的 **Tracking frequency** 选项。

**[Prediction strength（预测强度）](docs/STEAMVR_DRIVER.md#filtering-prediction-and-upsampling)** 用于调节显示时刻的手部运动预测权重（Frame 与 PC 端默认均为 50%；设为 0% 时手部仍以显示器刷新率平滑插值更新）。

**配置文件路径**（各项参数均有详细注释）：
- Frame 端：`~/.config/frame-hand-tracking/handtracking.conf`（追踪与 NPU/CPU 后端配置）与 `~/.config/frame-hand-tracking/driver.txt`（SteamVR 驱动与手模配置）。
- PC 端：`%LOCALAPPDATA%\FrameHandTracking\driver.txt`（Linux：`~/.config/frame-hand-tracking/driver.txt`）。

**自定义手部模型**：参见 [docs/HAND_MODELS.md](docs/HAND_MODELS.md)。

## 故障排查

| 现象 | 排查建议 |
|---|---|
| Frame 本机看不到手 | 在 **SteamVR 设置 → UmeFrame → Tracking** 中确认 **Hand tracking** 已开启；查看实时日志：`journalctl --user -u fht-trackerd -f`。 |
| 提示 "Tracker not running" | 完整重启头显（非休眠）；若提示 "No hand models installed"，请重新运行 Frame 本机安装脚本并按提示构建模型。 |
| PC 串流游戏中看不到手 | 检查 PC 端 SteamVR 日志 `vrserver.txt` 中是否有 `[fht] listening on UDP`；确认防火墙已放行 UDP 27870。 |
| 桌面键盘不出现 | 需使用 v1.3.0+ 重新构建的 Meta 模型，手模不能设为 **Off**，并在头显视野内平放双手。 |
| 启用 `cdsp_hmx` 后未走 NPU 或回退 | 检查 `bash tools/cdsp_hmx_setup.sh status` 确认 `dsp_service` 与 drop-in 处于 active 状态，且模型目录下存在 FP32 `.ncnn.param/.bin` 文件。 |
| Babble Frame Runtime 串流几分钟后断连 PC | 更新 Babble Frame Runtime 与 SteamVR 至最新版（两端均已修复）。 |
| 串流时手柄无法传到 PC | Steam Link 默认仅共享开始串流时已开启的手柄，可提前开机，或在 **Gestures** 标签页中将 **While streaming from a PC, prioritize** 设为 **Controllers**。 |
| 手部容易丢失 | 注意环境光照（过暗或过亮都会影响追踪），尽量将双手保持在视野前方而非身体两侧过低位置。 |

反馈问题时请附上追踪日志（`journalctl --user -u fht-trackerd --since "20 min ago" --no-pager > ~/fht_trackerd.txt`）以及 Frame 与 PC 端的 `vrserver.txt`（Windows 路径：`C:\Program Files (x86)\Steam\logs\vrserver.txt`）。

## 从源码构建

GitHub Actions 发布流程（`.github/workflows/release.yml`）覆盖全部目标平台（ARM64 Linux Frame 端与 Windows / Linux PC 端驱动）。本地构建并部署至 Frame 请参考 `installer/install_frame.ps1` 与 [docs/STEAMVR_DRIVER.md](docs/STEAMVR_DRIVER.md)。C++ 工程使用 CMake 构建，`fht_tests` 与 `fht_model_tests` 用于运行单元测试；在 Frame 上编译并启用 NPU 内核只需执行 `sudo bash tools/cdsp_hmx_setup.sh enable`（使用 Frame 原生预装的 `clang 21` + `ld.lld`）。

## 致谢与开源协议

UmeFrame 由 **Minty** 与 **Lumince** 创作，基于 [MIT 协议](LICENSE) 发布。  
Steam Frame Hexagon v75 CDSP HMX NPU 裸机后端移植与优化基于以下开源社区研究成果：
- **HMX 指令集与 Steam Frame CDSP 参考**：`CUB3D/ghidra-hexagon-sleigh`、`n-o-o-n/idp_hexagon`、`haozixu/htp-ops-lib`、`taowen/hexagon-tutorial`、`omnimind-ai/OmniOp-NPU`，以及 [hexecutor-frame](https://github.com/Futuremappermydud/hexecutor-frame)（SM8650 Q6 AXI Master 750 MHz 时钟发现）。

其他依赖与致谢：
- **Meta**：[UmeTrack](https://github.com/facebookresearch/UmeTrack)（CC BY-NC 4.0，本地构建、不随仓库分发）及 Quest 3 手部追踪模型（由用户自备固件本地构建、不随仓库分发）。
- **Google**：[MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) 模型（Apache-2.0）。
- **Destin Moss**：[Swipe Keyboard](https://github.com/itsdestin/swipe-keyboard)（MIT）滑行拼词模型与词搜索。
- **Wolf Garbe**：[SymSpell](https://github.com/wolfgarbe/SymSpell)（MIT）英文词表，用于自动纠错。
- **[BetterFrameKeyboard](https://github.com/hardwaresteam/BetterFrameKeyboard)**（MIT）：桌面键盘配色主题。
- **Ultraleap**：GenericHand 手部模型（Apache-2.0）。
- **Valve**：SteamVR Unity Plugin 手套模型（BSD-3-Clause）与 OpenVR SDK 头文件（BSD-3-Clause）。
- 开源组件：[ONNX Runtime](https://github.com/microsoft/onnxruntime)（MIT）、[ncnn](https://github.com/Tencent/ncnn)（BSD-3-Clause）、[RmlUi](https://github.com/mikke89/RmlUi)（MIT）、[stb](https://github.com/nothings/stb)（MIT / Public Domain）、Inter & JetBrains Mono 字体（OFL）、[uv](https://github.com/astral-sh/uv)（MIT / Apache-2.0）。

各第三方组件来源与协议见 `third_party/` 目录，仓库合规边界说明见 [docs/LEGAL.md](docs/LEGAL.md)。UmeFrame 与 Valve 或 Meta 均无官方关联或背书。

## AI 协作说明

UmeFrame 原项目在开发过程中深度借助了 AI 协助：Minty 与 Lumince 负责产品设计、交互体验把控、研究调研、真机测试与工程决策，由 Claude（Anthropic）在其指导下编写大量代码、文档并协助定位问题。本 Fork 的 SM8650 Hexagon v75 裸机 HMX 逆向验证、内核移植与性能优化同样通过 zymooll 和 Gemini 4 Neno 协同在 Steam Frame 真机上实测完成。

## 待办事项

- [ ] 录制实机演示视频
- [x] 纯单线程 `htid 4` CDSP HMX FP16 内核 + 750 MHz Q6 AXI Master 按次动态升频（`det_v81` 3.06 ms / `fwdpe` 4.57 ms / `umetrack` 4.56 ms）
