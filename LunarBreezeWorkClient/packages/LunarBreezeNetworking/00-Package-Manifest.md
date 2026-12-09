# `LunarBreezeNetworking` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：TLS 1.3 主备双公钥 SPKI Pinning、L2 三轨加密信封 HTTP 客户端（0-RTT / 会话 AEAD / `.lbvault` 4MB 分片断点续传）、加密 `/ws/im` 实时长连接 Actor 与 WebRTC SFrame 信令通道。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（独立 `actor`）** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`

## 本包内分模块契约文件
1. `01-PinningAndRESTClient-Contract.md` — 主备双 SPKI Pinning 与加密 REST 客户端
2. `02-VaultChunkTransfer-Contract.md` — 2GB `.lbvault` 分片断点续传与下载
3. `03-RealtimeAndSFrameSignaling-Contract.md` — `/ws/im` 长连接与 SFrame 信令
