# `LunarBreezeNetworking` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：TLS 1.3 主备双公钥 SPKI Pinning、L2 三轨加密传输客户端（轨道一 0-RTT 后量子首包 / 轨道二 `(connEpochNonce, streamKind, seq)` `2048` 位滑窗会话 AEAD / 轨道三基于短期 `X-LB-Capability` Header 的 `.lbvault` `4MB` 分片断点续传与历史/PR/IM 附件流拉取）、加密 `/ws/im` 实时长连接 Actor、跨 L3 零横向依赖加密互动卡片投递协议 `EncryptedCardDispatching` 与 SFrame 实时通话信令通道。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（内部使用独立 `actor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **平台与 Linux 同核编译**：`platforms: [.macOS(.v27), .iOS(.v27)]`；通过 `#if canImport(Darwin)` / `#if canImport(Security)` 解耦底层传输栈（Apple 端走 `URLSession` + `SecTrust` SPKI 校验；Linux 回退 `AsyncHTTPClient` + `NIOSSL` SPKI 公钥固定），原生支持 **Linux `lbw` CLI** 100% 同核编译。
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`

## 本包内分模块契约文件
1. `01-PinningAndRESTClient-Contract.md` — 主备双 SPKI Pinning（Apple / Linux `AsyncHTTPClient`）与轨道二 `(connEpochNonce, .rest, seq)` 加密 REST 客户端
2. `02-VaultChunkTransfer-Contract.md` — 统一 `X-LB-Capability` `2GB` `.lbvault` 分片续传、历史/PR 流下载与 IM `objectProofHMAC` 换票
3. `03-RealtimeAndSFrameSignaling-Contract.md` — `/ws/im` 双流向加密长连接、`EncryptedCardDispatching` 跨包发卡与 SFrame 信令
