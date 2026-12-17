# FL Studio 2026 桥接项目接续记录

记录日期为 2026-12-14，时区 Asia/Hong_Kong。

本文件整理用户需求、工作区中的实现、验证结果和待定事项。另一个 Codex 可将本文件作为任务上下文读取。文件内容来自本次对话及本机测试记录。

## 给接手 Codex 的起始指令

请先读取本文件，再检查当前工作区的实际文件。用户最近要求导出上下文，目前没有授权立即开始开发 Mac 版。用户后续要求继续时，以其最新指令确定任务。现有 Windows 桥接已经完成安装和下述验证。保留原版授权及 Trial 行为，后续修改应验证原有插件 ID、旧项目恢复和音频输出。

## 用户需求与经过

1. 用户最初希望把 Fruity Parametric EQ 2 转为 VST3，供其他 DAW 使用，也询问过能否脱离 FL 或逆向源码。
2. 最终采用调用本机原版插件引擎的桥接方法，先完成 PEQ2 Bridge 1.0.0，使用 FL Studio 2024。
3. 用户要求用同样方法桥接 Vocodex、Fruity Reeverb 2、Fruity Filter（原文 fliter）、Soundgoodizer、Harmor、Sakura、Slicex。
4. 用户随后要求所有桥接切换到 FL Studio 2026，包括原有 PEQ2。
5. 用户一度要求导出成果及上下文，随后要求先继续移植。已完成八个 FL 2026 桥接器 1.1.0 的编译、测试及安装。
6. 用户询问 Mac 版的几种方案，已给出下文四条路线。目前没有选定方案。
7. 当前要求为“导出当前上下文，生成文件”。

## 环境与关键路径

- 工作区根目录为 `C:\Users\XuanK17\Documents\Codex\2026-12-14\new-chat`。
- Windows PowerShell 环境，使用 MSVC 2022 Build Tools、CMake、Ninja 和 JUCE 8.0.4。
- FL 2026 安装根目录为 `I:\WangZiXuan\xiazai\FL Studio 2026`。
- 实测 FL 版本为 26.1.6.5639。当前桥接对本机指定引擎及部分资源做哈希校验。
- 八个已安装插件位于 `C:\Program Files\Common Files\VST3\`。
- 工作区内交付副本位于 `outputs\FL2026-Bridges-1.1.0\`，内含八个完整 `.vst3` 文件夹和 `使用说明.md`。
- 1.0.0 回退包为 `outputs\PEQ2-Bridge-1.0.0-Win64.zip`。
- 原始 1.0.0 源码及发布副本位于 `work\`、`work\release\`。
- `work\CodexHandoff-FL2026\` 是中途暂停时形成的旧接续暂存目录，其内容早于最终测试和安装，继续工作应参考本文件和实际源码。

## Windows 1.1.0 实现

主要源码位于 `work\suite\`。

| 文件 | 内容 |
| --- | --- |
| `Core.cpp` | 七个新增插件共用的处理器、引擎加载、参数、MIDI、预设、状态和原生界面承载 |
| `Host.h` | 原生 FL SDK 宿主回调、侧链、音符、临时缓冲和锁 |
| `Entry.cpp` | 根据 BRIDGE_ID 创建各插件 |
| `PEQ.cpp` | 保持旧插件 ID 和状态格式的独立 PEQ2 实现，已切换 FL 2026 引擎 |
| `EQHost.h` | PEQ2 对应的宿主实现 |
| `CMakeLists.txt` | 八个 VST3 目标和 Verify 测试宿主 |
| `Verify.cpp` | 实际加载 VST3 并检测界面、音频、侧链、采样和部分状态恢复 |
| `Probe.cpp` | 用于诊断原生 SDK 调用的独立探测程序 |
| `build.cmd` | 配置本机编译器并调用 Ninja |

| CMake 目标 | BRIDGE_ID | 插件名称 | 插件代码 |
| --- | --- | --- | --- |
| Voco | 0 | Vocodex Bridge | Vc26 |
| Rv02 | 1 | Fruity Reeverb 2 Bridge | Rr26 |
| Filt | 2 | Fruity Filter Bridge | Ff26 |
| Good | 3 | Soundgoodizer Bridge | Sd26 |
| Harm | 4 | Harmor Bridge | Hm26 |
| Saku | 5 | Sakura Bridge | Sk26 |
| Slcx | 6 | Slicex Bridge | Sx26 |
| Peq2 | 7 | PEQ2 Bridge | XqB7 |

厂商名称为 Local Audio Tools，代码为 Laeq。PEQ2 的 VST3 component ID 保持 `{ABCDEF019182FAEB4C61657158714237}`。七个新增插件的构造器加载本地 DLL 的 `CreatePlugInstance`，通过 FL SDK 接口处理音频和界面。引擎资源未复制进交付插件。

七个新增插件的 `Contents\Resources\engine.txt` 填写 FL 安装根目录。PEQ2 的同名文件填写该安装下 `Plugins\Fruity\Effects\Fruity Parametric EQ 2` 的完整目录。更换 FL 引擎版本需要重新核验适配及哈希。

原生参数数量依次为 20、15、6、0、825、207、352。VST3 宿主可能添加旁通或 MIDI 控制等参数，显示的总数会更大。

### 本轮解决的具体问题

- Vocodex 默认加载已安装原厂 `Configuration\Sidechained modulator.fst`。主输入接载波，侧链接调制信号。默认配置未调整时曾出现侧链静音仍有输出的问题，最终配置已通过独立实例的侧链对比。
- Sakura 初始状态静音，最终默认加载已安装原厂 `Default\Asian Keys.fst`，并发送正常的 MIDI 音量、声像及复音初始化事件。最终 VST3 已实测响应 MIDI 发声。
- 原厂 `.fst` 解析读取 FLhd/FLdt 事件流中的事件 213，传给原生状态接口，仅从当前插件的已安装原厂预设目录读取。
- Slicex 增加 Load sample 文件选择按钮，以及承载窗口的 WM_DROPFILES 接收处理。文件名以 UTF-8 传入原生 FPD_LoadFile。带两个切片标记的测试 WAV 已能由 MIDI 60、61 播放。普通无切片采样的全面处理仍未验证。
- Soundgoodizer 无原生可枚举参数，Amount 通过原版界面调节。验证了正常鼠标滚轮操作后保存状态并恢复到另一个实例，输出能量匹配。
- 共用 Host 临时音频缓冲受 renderGate 保护，防止同一模块的多实例并发渲染共用缓冲。设计使用锁，实时性能仍需在用户工程中观察。
- 原生界面以 Windows HWND 嵌入 JUCE 编辑器，新增插件编辑器会跟随原生窗口尺寸更新。

## 授权和保存限制

在本机桥接中，Vocodex、Harmor、Sakura 和 Slicex 的原生引擎报告 Trial。当前实现遇到该标志时跳过原生状态保存与恢复。因此这四个插件当前声音及 Slicex 已加载采样无法依靠桥接状态在工程重开时恢复。用户已被明确告知，并建议保存处理后的音频及源采样。

请保留原版引擎报告的授权行为。Mac 上的授权识别尚未测试，不能从 Windows 结果推断。

## 已完成的验证

- 从系统 VST3 安装目录运行最终 Verify，八个插件全部 `FINAL PASS`。
- 八个插件均打开原版编辑器，并在 48 kHz / 256 采样、44.1 kHz / 4096 采样组合下产生有限且非零的音频输出。
- Vocodex 使用新建第二实例测试侧链静音，能量从约 7.3402561 降为 0。
- Fruity Reeverb 2 检测到混响尾音，且参数与状态恢复通过。
- Fruity Filter 参数与状态恢复通过。
- Soundgoodizer 原版 Amount 调节后能量从约 836.01402 变为 633.15687，另一实例恢复后仍约 633.15687。
- Harmor 和 Sakura 响应测试 MIDI，Slicex 从空载零输出变为两个切片均有输出。
- PEQ2 从系统安装目录额外通过 26 项检查，覆盖频响、LIN 延迟及恢复、原生控制回写、窗口缩放、单声道、双实例及多个采样率和缓冲组合。
- REAPER 7.83 x64 在隔离配置中扫描并插入八个 VST3，日志为 `PASS 8/8`。
- REAPER 新进程加载系统目录的新版 PEQ2，并打开旧 1.0.0 保存的测试工程，第 4 段恢复为 +6.00 dB，日志为 PASS。
- 未在其他 DAW 实测，未完成与 FL 混音器输出的逐采样抵消比较，也未对所有原版功能进行全面验证。

关键日志位于以下工作区相对路径。

- `work\suite\qa\installed0.txt` 至 `installed7.txt`
- `work\suite\qa\installed-peq2.txt`
- `work\suite\qa\reaper\scan.txt`
- `work\suite\qa\reopen\reload.log`
- `work\suite\qa\sliced.wav` 为自生成双切片测试采样

已安装的八个 bundle 文件均与 `outputs\FL2026-Bridges-1.1.0\` 中副本逐文件校验一致。旧 PEQ2 安装更新前与 1.0.0 已知发布文件核对，随后更新指定文件并重新验证。

## 构建入口

在工作区执行以下 PowerShell 命令。

```powershell
Set-Location work/suite
.\build.cmd Voco_VST3 Rv02_VST3 Filt_VST3 Good_VST3 Harm_VST3 Saku_VST3 Slcx_VST3 Peq2_VST3 Verify
```

JUCE 本机源码路径为 `C:\Users\XuanK17\AppData\Local\flpeq2-deps\JUCE-8.0.4\JUCE-8.0.4`。FL SDK 头文件在 `work\` 下，CMake 的 FLSDK_DIR 可配置。build.cmd 中包含当前机器的工具链路径，迁移机器时需要调整。具体依赖及许可可参考 `work\BUILD.md`、`work\COPYING` 和 `work\release\Source\` 内的第三方许可。

编译产物位于 `work\suite\build\<目标>_artefacts\Release\VST3\<名称> Bridge.vst3`。Verify 程序位于 `work\suite\build\Verify_artefacts\Release\Verify.exe`，命令行参数为完整 bundle 路径、BRIDGE_ID，以及 Slicex 所需的第三个测试采样路径。该测试创建屏幕外窗口并在内存中处理音频。

前一轮沙箱访问 JUCE 及 Program Files 写入时提示 Access denied。用户已批准所需路径权限和相应构建、安装命令，最终通过提权执行完成。后续应依据新会话实际权限处理。

## Mac 版讨论和待定事项

用户询问是否可以再做 Mac 版，并要求几个方案。已解释四条路线。

1. 原生 Mac 桥接。加载 macOS 版 FL 2026 的原生插件，分别提供 VST3，必要时增加 AU。推荐先用 PEQ2 或 Fruity Filter 做可行性原型。可复用部分音频、MIDI、参数和状态逻辑，但 DLL 加载、Windows HWND、Windows SDK/IStream 等依赖需要适配。Mac 原生接口、架构、界面承载和授权行为均未实测。
2. 官方 FL Studio 插件承载。在其他 Mac DAW 内加载 FL Studio 的 VST/AU，再使用 FL 内部插件。整套 FL 在插件中运行。目标宿主、外部音频输入和输出路由需实测。
3. Mac 前端加 Windows 后端。Mac 插件通过局域网发送音频、MIDI、控制给 Windows 电脑上的现有桥接引擎。需要实现通信、延迟补偿、断线恢复和界面控制，尚无相关代码。
4. 自行开发同类跨平台插件。依据公开原理编写新的 DSP 和界面。滤波器、混响适合起步，Harmor、Sakura、Slicex 完整重现工作量大，声音和预设兼容性没有保证。

下一步若用户选择原生 Mac 路线，应先确认可访问的 Mac、Intel 或 Apple Silicon、macOS 与 FL 版本、目标 DAW，以及是否需要 AU。当前环境为 Windows，Mac 代码和二进制均未开始制作。原生引擎可被第三方自制宿主使用的可行性仍须验证。

官方参考资料如下。

- FL Studio 作为 VST/AU 插件的手册 https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/flstudio_vst_plugin.htm
- FL 插件格式及平台区别 https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/basics_externalplugins.htm
- Image-Line 关于 macOS 插件的知识库检索页 https://support.image-line.com/action/knowledgebase?keyword=harmor&s=plugins

## 文件迁移范围

本文件可独立上传给另一位 Codex，供其理解上下文。实际继续修改和复现还需要当前工作区。建议至少迁移 `work\suite\` 的源码、`work\` 的必要 SDK 头文件和构建说明、测试日志，以及 `outputs\FL2026-Bridges-1.1.0\`。原版 FL 安装与 JUCE 依赖需在新环境准备。本文件中的绝对路径指向当前 Windows 机器。
