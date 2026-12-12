> **中文** · **English**（同一文件双语 / bilingual in one file）

# 中文

## v1.0.1 修复了什么

这是替换 v1.0.0 的修复版，只改客户端界面，模型和服务端没有变化。

- **麦克风能选了**：v1.0.0 里「文件 / 麦克风」和 START 挤在一行，麦克风点不到；选中态在深色主题下也看不出来。现在选中项用橙色高亮，一眼可见。
- **START / STOP 正常切换**：v1.0.0 点 START 后按钮文字不会变成 STOP，看着像没反应。现在点下立即变「■ STOP」，停止变回「● START」。
- 权重和服务端未改动，v1.0.0 的旧包已从 Release 移除，避免下错版本。

修复后的打包客户端实测：12 秒连续播放 286 帧，欠载 0、丢帧 0、30.0 ms/帧，12 层风格 token。

## 这一版是真的能一键装

下载 4 个文件到同一个文件夹，解压 app 包，双击 `Music-M Setup.exe` 就装完；双击 `Music-M Live.exe` 就能用。

- **环境全打包**：客户端是 PyInstaller 独立 exe，Python 运行时、PySide6、numpy、sounddevice、PortAudio、websocket-client 全部随包，不需要装 Python，不需要装任何依赖
- **权重全打包**：q8 权重随包分发（3 个分卷，约 3.4 GB），安装器自动解压并校验 15 个模型文件，不需要另外下载
- **没有 .bat / .ps1**：安装器和启动器都是独立 exe
- **运行不弹黑窗**：服务以无窗口方式启动，输出写进 `server.log`
- **带图标**：启动器与桌面快捷方式都用同一个图标（音符 + 汉字「粘」，`docs/icon.svg`）
- **桌面快捷方式**：`Music-M Live` 启动，`Music-M GitHub` 打开仓库主页
- **不写死路径**：所有路径都从程序自身目录推导

## 安装配置要求

| 项目 | 最低要求 | 实测机器（本说明所有数据都来自这台） |
| --- | --- | --- |
| 系统 | Windows 10 / 11，64 位 | Windows 11 家庭版 64 位（Build 26300） |
| 显卡 | 支持 Vulkan 或 DX12 的独立显卡，显存 ≥ 4 GB | RTX 4070 Laptop 8 GB（走 Vulkan） |
| 处理器 | 6 核 x86-64，建议支持 AVX2 | i7-14650HX（16 核 24 线程） |
| 内存 | 8 GB | 32 GB |
| 硬盘 | 剩余 ≥ 8 GB（权重 3.4 GB + 程序约 0.4 GB + 下载的压缩包 3.6 GB） | — |
| 声卡 | 任意可用输出设备，支持 16 / 24 / 48 kHz | — |
| 显卡驱动 | 近期版本 | NVIDIA 610.62 |

实测占用（q8，实时播放中）：显存约 2.5 GB（模型常驻，播不播放都占）；服务进程工作集约 1.2 GB、私有内存约 3.4 GB；安装后目录约 3.8 GB。

「最低要求」是按实测机器折算的，**没有在更低配置的机器上实机验证**。配置更低时服务照样能起来，但每帧耗时可能超过 40 ms，表现为掉帧或断续（状态栏的欠载计数上涨），不会崩溃。集成显卡未测试；按实测折算，q8 transformer 在核显上达不到实时。

## 安装步骤

1. 下载下面 4 个文件到同一个文件夹
2. 解压 `Music-M-live-win64-app.zip`
3. 双击 `Music-M Setup.exe`（解压权重 + 校验 + 建快捷方式）
4. 双击 `Music-M Live.exe` 或桌面上的 `Music-M Live`

## 自检

服务起来以后，用打包好的客户端跑一遍真实伴奏：

```bat
client\live_native.exe --file your_vocal.wav --selftest 15 --selftest-out result.json
```

实测（全新目录安装后）：15 秒 366 帧，**欠载 0、丢帧 0**，32.5 ms/帧，12 层风格 token 全部生效。

## 成果

- **Windows 完整移植**：上游作者写明 Windows/Linux 只跑过单元测试、没实际做过音乐；本仓库在 Windows + NVIDIA（Vulkan）上把整条链路跑通并实测实时
- 端到端每帧 86.9 ms → **35.6 ms**，实时比 2.17× → **0.89×**
- 12 个风格预设**全部生效**，切换 2.3–2.7 秒
- STFT 480×960 DFT：CPU 4.407 ms → **GPU 0.247 ms**，编码器整体 17.5 → 14.3 ms
- 离线整曲伴奏：259.5 秒清唱，6487 帧，39.6 ms/帧，RTF 0.99
- 浏览器界面回归测试 **45/45**

仓库：<https://github.com/superalp1985/Music-M.rs>

协议：本仓库新增代码 MIT，上游代码保持 Apache-2.0；模型权重 CC-BY-4.0。

---

# English

## What v1.0.1 fixes

This replaces v1.0.0. Only the client UI changed; the model and server are untouched.

- **The microphone can now be selected**: in v1.0.0 the File / Microphone radios shared a row with START, so the microphone was unreachable, and the selected state was invisible on the dark theme. The active option now shows an orange highlight.
- **START / STOP now switch correctly**: in v1.0.0 pressing START never changed the button to STOP, so it looked like nothing happened. It now switches to "■ STOP" immediately and back to "● START" on stop.
- The weights and server are unchanged. The broken v1.0.0 packages have been removed from the Release so nobody downloads the wrong build.

The rebuilt client passed a 12-second live test: 286 frames played, 0 underruns, 0 dropped frames, 30.0 ms per frame, 12 style layers.

## This release really is one-click

Download the 4 files into one folder, unzip the app package, double-click `Music-M Setup.exe` and you are installed; double-click `Music-M Live.exe` and you are running.

- **The whole runtime ships with it**: the client is a standalone PyInstaller exe, and the Python runtime, PySide6, numpy, sounddevice, PortAudio and websocket-client all come with it. No Python to install, no dependencies to install
- **The weights ship with it**: the q8 weights are distributed in the package (3 parts, about 3.4 GB). The installer unpacks them and verifies all 15 model files, so there is nothing to download separately
- **No .bat / .ps1**: both the installer and the launcher are standalone exes
- **No black console window**: the server starts without a window and writes to `server.log`
- **With an icon**: the launcher and the desktop shortcuts share one icon (a music note and the character 粘, `docs/icon.svg`)
- **Desktop shortcuts**: `Music-M Live` starts the app, `Music-M GitHub` opens the repository
- **No hard-coded paths**: every path is derived from the program's own folder

## System requirements

| Item | Minimum | Machine we measured on (every number here comes from it) |
| --- | --- | --- |
| OS | Windows 10 / 11, 64-bit | Windows 11 Home 64-bit (Build 26300) |
| GPU | Discrete GPU with Vulkan or DX12, ≥ 4 GB VRAM | RTX 4070 Laptop 8 GB (Vulkan) |
| CPU | 6-core x86-64, AVX2 recommended | i7-14650HX (16 cores, 24 threads) |
| RAM | 8 GB | 32 GB |
| Disk | ≥ 8 GB free (3.4 GB weights + about 0.4 GB program + 3.6 GB of downloaded archives) | — |
| Sound card | Any working output device, 16 / 24 / 48 kHz | — |
| GPU driver | A recent version | NVIDIA 610.62 |

Measured usage (q8, while playing live): about 2.5 GB VRAM (the model stays resident whether or not it is playing); the server process uses about 1.2 GB working set and about 3.4 GB private memory; the installed folder is about 3.8 GB.

The "minimum" column is extrapolated from the machine we measured on; it has **not been verified on weaker hardware**. Below that the server still starts, but a frame may take longer than 40 ms, which shows up as dropped or broken audio (the underrun counter in the status bar goes up). It does not crash. Integrated GPUs are untested; by extrapolation the q8 transformer will not reach real time on them.

## How to install

1. Download the 4 files below into one folder
2. Unzip `Music-M-live-win64-app.zip`
3. Double-click `Music-M Setup.exe` (unpack weights + verify + create shortcuts)
4. Double-click `Music-M Live.exe`, or the `Music-M Live` shortcut on your desktop

## Self-test

With the server running, drive the packaged client through a real session:

```bat
client\live_native.exe --file your_vocal.wav --selftest 15 --selftest-out result.json
```

Measured (after installing into a clean folder): 366 frames in 15 s, **0 underruns, 0 dropped frames**, 32.5 ms per frame, all 12 style tokens in effect.

## Results

- **A complete Windows port**: the upstream author states that Windows/Linux were only run through unit tests and never actually made music; this repository runs the whole chain on Windows + NVIDIA (Vulkan) and measures it in real time
- End-to-end 86.9 ms → **35.6 ms** per frame, real-time factor 2.17× → **0.89×**
- All 12 style presets **take effect**, switching in 2.3–2.7 s
- STFT 480×960 DFT: 4.407 ms on CPU → **0.247 ms on GPU**, encoder 17.5 → 14.3 ms
- Offline full-song accompaniment: a 259.5 s a cappella track, 6487 frames, 39.6 ms/frame, RTF 0.99
- Browser interface regression tests **45/45**

Repository: <https://github.com/superalp1985/Music-M.rs>

Licences: the code added in this repository is MIT, upstream code stays Apache-2.0, and the model weights are CC-BY-4.0.
