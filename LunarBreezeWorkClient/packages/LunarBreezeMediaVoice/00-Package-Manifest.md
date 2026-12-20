# `LunarBreezeMediaVoice` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：全端 100% 离线端侧自动语音转文字（`LocalVoiceTranscriber`）、**异步语音条内存环形录制与纯内存流式播放**（Apple 端硬件 `AAC-LC 48kHz 256kbps`，Linux/Win/Android 跨端免专利内置 Opus，双向互解直封 `.lbvault`）、`lbvault://` 流式 Range 音视频解密加载器，以及 **SFrame（RFC 9605）多人实时语音通话端到端加密**（Apple 原生端硬件 `AAC-ELD 48kHz 192~320kbps` `10.67ms` 帧；Linux/Win/Android 及混编多人房间自动动态重协商切换至 L0 `RealtimeVoiceCodecProfile.opus48kFallback510k` 免专利档，兼容单机中继回退 `isSingleNodeRelayFallback`）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（内部使用独立后台 `actor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与 Linux 同核编译**：`platforms: [.macOS(.v27), .iOS(.v27)]`；通过 `#if canImport(Darwin)` / `#if canImport(Security)` 解耦 Apple 媒体栈（Linux 在 `Package.swift` `#if os(Linux)` 分支显式挂载免专利 BSD `Copus`、Apache-2.0 `CSherpaOnnx` 与 Apache-2.0 AOSP 纯解码器 `Cixheaacd` C/SystemLibrary Targets，实现离线 `SenseVoice-Small` INT8 推理、Opus 录制及对 Apple `audio/mp4` `AAC-LC` 语音条的 100% 免 GPL/免 `libfdk-aac` 专利污染纯内存互解），原生支持 **Linux `lbw` CLI** 100% 同核编译。
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`
- **硬性红线**：**① 严禁任何语音数据出站调用云端 ASR；② 严禁在 `/tmp` 或缓存区生成任何明文 `.wav`/`.m4a`/`.opus`/`.mp4` 临时文件；③ 严禁引入 `libfdk-aac` 专利传染依赖；④ iOS NSE 扩展严禁挂载 `SwiftData` 或加载离线 ASR 大模型，仅允许调 `peekReceivingKey` 只读预览**。

## 本包内分模块契约文件
1. `01-OnDeviceSTT-Contract.md` — 100% 离线本地自动语音转文字与 NSE 只读 `peek` 边界
2. `02-InMemoryOpusAudio-Contract.md` — 内存环形缓冲异步语音条录制（Apple `AAC-LC 48kHz 256kbps` / 跨端免专利 Opus）与纯内存播放
3. `03-LBVaultMediaAndSFrame-Contract.md` — `lbvault://` 内存喂帧、SFrame 实时通话跨端免专利动态重协商与单机中继自适应回退
