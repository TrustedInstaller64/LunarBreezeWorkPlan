# `LunarBreezeMediaVoice` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：全端 100% 离线端侧自动语音转文字（`LocalVoiceTranscriber`）、内存环形缓冲区 Opus 录音直写 `.lbvault`、纯内存音频播放、`lbvault://` 流式 Range 音视频解密加载器，以及 WebRTC SFrame（RFC 9605 `20ms` 音频帧）端到端加密。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（独立后台 `actor`）** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`
- **硬性红线**：**① 严禁任何语音数据出站调用云端 ASR；② 严禁在 `/tmp` 或缓存区生成任何明文 `.wav`/`.m4a`/`.mp4` 临时文件**。

## 本包内分模块契约文件
1. `01-OnDeviceSTT-Contract.md` — 100% 离线本地自动语音转文字
2. `02-InMemoryOpusAudio-Contract.md` — 内存环形缓冲 Opus 录音与播放
3. `03-LBVaultMediaAndSFrame-Contract.md` — `lbvault://` 内存喂帧与 SFrame 语音通话
