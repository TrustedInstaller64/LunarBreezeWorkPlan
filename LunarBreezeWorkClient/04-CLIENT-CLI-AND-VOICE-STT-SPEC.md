# 04 · 同核 Ollama 风格终端客户端（`lbw` · macOS & Linux）与全端本地离线语音转文字专册

> **范围**：纯客户端侧 **macOS 原生签名伴侣 CLI（`lbw`）** + **Linux 原生 Swift 6 CLI（`lbw`）** + **全平台 100% 端侧离线语音转文字（`LocalVoiceTranscriber`）**。

---

## 1. 核心设计原则：反 DMA 先行、同核同权、极简流式、零明文出站

1. **启动第 0 步强制「硬件反 DMA + 免提权 OS 全盘加密」双硬门禁**：
   - `lbw`（macOS 与 Linux）在解封本机密钥、打开本地密文库、检出同步热集、连接宿主套接字或发起网络请求前，必须先执行 `LunarBreezeVault.DMAAndFullDiskEncryptionChecking`：
     - **macOS `lbw`**：校验 Apple DART/VT-d 与系统数据卷 APFS FileVault 状态，未通过时向 `stderr` 打印 **`[LB-DMA-ERR-101]`** 或 **`[LB-DMA-ERR-102]`** 并以非零退出码终止；
     - **Linux `lbw`**：检查 `/sys/class/iommu/` 非空、`/proc/cmdline` 无直通参数且数据挂载卷运行于 `CRYPT-LUKS*` 之上；分别按故障场景打印 **`[LB-DMA-ERR-301 / 302 / 303]`** 并立即退出；同时启用 `prctl(PR_SET_DUMPABLE, 0)` 与 `#if os(Linux)` `MADV_DONTDUMP`。
2. **GUI 与 CLI 100% 同核同权（L0 + L1 跨平台同源复用）**：
   - **macOS**：`lbw` 与 `LunarBreezeWork.app` 共同链接 **`LunarBreezeEngines`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`**，共用 Data Protection Keychain、CloudKit 密文库、无 UI 云盘 CAS 同步核与受保护内存索引；
   - **Linux**：L1 四包通过 `#if canImport(SwiftData)` / `SQLite3` + `AsyncHTTPClient` 解耦 Apple 独占框架，使 Linux `lbw` 直接同核编译 **L0 三包 + L1 四包** 为原生 Swift 6.4 二进制（通话自动协商免专利 `.opus48kFallback510k`，异步语音条通过 Apache-2.0 AOSP `Cixheaacd` 纯内存互解 Apple `AAC-LC`），使用 TPM 2.0 / `libsecret` + `keyctl` 保护独立子设备密钥，支持在无头 SSH 终端以 **UTF-8 半块字符（`▀▄█`）渲染 `~110B` `lbpair://v1?code=&th=` 光通道哈希钉扎二维码**供 iPhone 扫码经 7-Emoji SAS、`consume` Ed25519 PoP 验签与轨道二 `ACK` 完成登录批准及全域密钥归档（含 `accountRecallMasterSeed`）移交。
3. **全端 100% 本地离线自动语音转文字（On-Device Auto-STT）**：严禁任何音频出站调用云端 ASR；发送端实时直转随密文发出，接收端无转写语音自动在内存解密补转，GUI 气泡与 CLI 消息流行内直出文字。
4. **Ollama 风零框线流式 REPL + 显式确认下载**：不使用 `ncurses` 全屏框线牢笼；收到文件仅展示解密元数据卡片，经用户显式执行 `/save` 后按四道安全护栏流式写出至 `~/Downloads`（Linux 优先 `$XDG_DOWNLOAD_DIR`）。

---

## 2. 签名闭环与 `EngineRuntimeCoordinator` 双活零锁冲突架构

1. **macOS 内嵌签名 Helper Bundle**：由操作者在 Xcode 手动新建签名 Helper Target `LunarBreezeCLI`，打包于 `LunarBreezeWork.app/Contents/Helpers/LunarBreezeCLI.app/Contents/MacOS/lbw`（共享 Team ID、App Group 与 Keychain Access Group）；在 `LunarBreezeSettings` 中提供一键软链至 `/usr/local/bin/lbw` 或 `~/.local/bin/lbw`。
2. **双活协调状态机（`LunarBreezeStorage.EngineRuntimeCoordinator`）**：
   - **协调套接字**：macOS 位于 `group.<ORG_IDENTIFIER>.LunarBreezeWork/runtime/engine.sock`；Linux 位于 `$XDG_RUNTIME_DIR/lunarbreeze/engine.sock`（`tmpfs` `0o600`）；
   - **模式 A · 独立直连（GUI 未运行）**：`lbw` 直接持有双 `ModelContainer` / 密文 SQLite 写锁与 `/ws/im` 长连接；
   - **模式 B · IPC 零延迟附着（GUI 运行中）**：`lbw` 通过本地 Unix Domain Socket / XPC 附着至 GUI 单实例核心引擎，彻底杜绝 SQLite `BUSY` 写锁争抢，终端发消息 GUI `0ms` 上屏；关闭 GUI 时 `< 300ms` 自动生成全新随机 `16B connEpochNonce` 平滑接管为模式 A（彻底避免轨道二 `seq` 回退触发 `403` 死锁）。

---

## 3. `LocalVoiceTranscriber` 跨平台端侧推理栈

| 平台 | 离线 ASR 推理引擎 | 零外联与内存安全保障 |
| :--- | :--- | :--- |
| **Apple 全平台（GUI + macOS `lbw`）** | 原生 **`Speech` 框架（`SpeechAnalyzer` + `SpeechTranscriber` 端侧大模型）**，兼容回退强制 `requiresOnDeviceRecognition = true` | 经 `AssetInventory` 管理本地离线语音包，**代码级硬禁服务端识别回退**；内存环形缓冲区 `AAC-LC 48kHz 256kbps` 录音零 `/tmp` 明文文件 |
| **Linux（GUI & `lbw`）/ Windows / Android** | 本地量化 **`SenseVoice-Small`（INT8）或 `Whisper-turbo`（`sherpa-onnx` / `whisper.cpp`）**，CPU `AVX2` / `NEON` 离线推理 | 推理全程 **0 字节网络出站**；无麦克风的 Linux SSH 终端同样自动在内存解密并转写收到的 `VOICE` 消息 |

---

## 4. Ollama 风格终端交互与斜杠指令集

采用 ANSI 行内擦除与无损光标恢复，后台来信绝不打断 `>>> ` 正在敲入的半截文字：

| 指令 | 功能说明 |
| :--- | :--- |
| `<直接输入回车>` / `"""` | 在当前会话发送 L3 PQ-Hybrid 加密文本 / 开启或结束多行文本与代码块 |
| `/to <名称>` | 模糊匹配切换普通持久单聊、群聊或「审批助手」（支持 `Tab` 补全） |
| `/temp <同事或成员列表>` / `/endtemp` | **发起独立临时无痕聊天**（对标 GPT/Gemini 临时会话，禁 `/save` 落盘导出）/ **主动结束并连根擦除当前临时会话与终端屏幕** |
| `/chats` / `/unread` | 无框极简列出活跃会话及未读计数 |
| `/save [#f编号]` / `/ignore` | **显式同意下载**：流式验签解密待收 `.lbvault` 至 `~/Downloads` / 忽略下载提示 |
| `/send <本地路径>` | 将本地文件按 `4MB` `.lbvault` 分块流式加密发送（支持拖入终端自动填路径） |
| `/checkout <云盘路径>` / `/sync` | 桌面/Linux 终端按需检出云盘文件至 `~/LunarBreezeDrive/` 外部编辑 / **一键触发端侧三路自动合并升版（冲突则引导提交管理人员 PR）** |
| `/voice` / `/play [#v编号]` | 终端快捷录音（内存环形缓冲 + 实时本地转写预览）/ 纯内存解密播放语音原声 |
| `/approve <#a编号> [意见]` | 在终端直接同意/驳回（`/reject`）「审批助手」推送的待审单据 |
| `/recall` / `/search <词>` | 撤回 120 秒内本人消息 / 检索端侧受保护内存索引（聊天正文 + 语音转写 + 文件名） |
| `/pair` / `/devices` | 渲染终端 UTF-8 二维码扫码配对 / 查看并吊销已授权子设备 |
| `/clear` / `/?` / `/bye` | 清屏 / 精简帮助 / 优雅清零内存密钥退出（兼容 `Ctrl+D`） |

---

## 5. 文件落盘 `~/Downloads` 四道安全护栏

1. **精准落盘目录**：macOS 写出至 `~/Downloads`；Linux 优先遵循 `$XDG_DOWNLOAD_DIR`。
2. **`.lbvault` `4MB` 流式验签 + 零化世代号复核 + `.part` 原子重命名**：凭短期 `X-LB-Capability` 流式拉取并逐块校验 `AES-256-GCM` Tag 与全文件 SHA-384，写 `.lbw_<uuid>.part` 完毕后**复核 `VaultLifecycleController` 零化世代号未发生锁屏跳变**，方可执行原子 `moveItem`（失配或失败立刻抹除残片，内存 `< 16MB`）。
3. **路径穿越、Unicode Bidi 与 ANSI 注入清洗**：仅取最后路径组件，剥离 `/`、`\`、`..`、NUL、Unicode Bidi 控制符（`U+202A..202E, U+2066..2069`）与全部控制字符/ANSI 转义序列；`.` 开头隐藏文件名强制前置 `_`（防覆盖 `.zshrc`）。
4. **防同名覆盖、去执行位与隔离属性**：同名自动递增为 `报告 (1).pdf`，POSIX 权限锁定 `0o644`（严禁 `+x`，macOS 同步写入 `com.apple.quarantine` 激活 Gatekeeper）。
