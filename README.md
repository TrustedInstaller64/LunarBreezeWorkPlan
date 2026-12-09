# LunarBreezeWork · 架构规划与模块化接口契约总仓（Plan）

本仓库仅存放 **LunarBreezeWork** 全栈后量子加密协同办公平台的纯原创架构规划专册与 Swift 6 模块化接口契约文档（与客户端工程、服务端工程及共享 Package 代码仓物理分离）。

---

## 目录结构导航

1. **[`LunarBreezeWorkClient/`](./LunarBreezeWorkClient/00-CLIENT-MASTER-PLAN.md) — 客户端规划与 20 包接口契约主本**
   - 覆盖 Apple 原生四端、macOS/Linux 同核 `lbw` CLI、Windows/Linux `DesktopShell` 与 Android 全 7 端架构；
   - 包含后量子保险箱（`X25519 + ML-KEM-1024`）、启动第 0 步硬件反 DMA 强制门禁、`~Copyable SecureBuffer`、`< 0.5ms` 光栅化即焚、SwiftData 全密文双库、全端本地离线 STT、`AAC-ELD 48kHz 320kbps` 高清实时语音、对标 GPT/Gemini 的独立临时无痕聊天，以及 [`packages/`](./LunarBreezeWorkClient/07-CLIENT-PACKAGE-INTERFACE-INDEX.md) 下 **20 个单一职责 Package（75 份 Swift 6 接口契约）**。
2. **[`LunarBreezeWorkServer/`](./LunarBreezeWorkServer/00-SERVER-MASTER-PLAN.md) — 服务端规划与 17 包接口契约**
   - 基于 **Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + 纯 `SQLKit`（`PostgresNIO` / `SQLiteNIO`）**；
   - 包含物理零嵌套 39 独立 `.git` 三目录拓扑、L2 三轨后量子流式网关、L4 生产强制双机硬件锚点（本机 TPM 2.0 四层 PCR 半片 ⊕ 机房独立内网盲哨兵半片 + Shamir `2-of-3` 0-RTT 熔断兜底）、41 张零社交图谱持久化表、档位 A 纪元盲票加密推送（预留 B+A 混合接口）、仅本地加密 POSIX 卷、单二进制双栈 SFrame 盲转发（全站默认强制 `forcedRandomTwoRelay`）、锁页 `zstd / LZMA2` 分层安全压缩与一致性热备，以及 [`packages/`](./LunarBreezeWorkServer/05-SERVER-MODULAR-PACKAGES-INDEX.md) 下 **17 个单一职责 Server Package（41 份 Swift 6 接口契约）**。
3. **[`LunarBreezeWorkInterfaces/`](./LunarBreezeWorkInterfaces/00-PACKAGE-INTERFACE-INDEX.md) — 跨端通信总契约与包接口导出副本**
   - 包含 [`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./LunarBreezeWorkInterfaces/01-CLIENT-SERVER-WIRE-API-CONTRACT.md) 前后端线级二进制帧、REST 路由域、`/ws/im` 与 `.lbvault` 分块流总契约，以及与客户端主本 100% 字节一致的 20 个 Package 接口契约导出副本。

---

## 版权说明

本仓库当前未发布任何开源许可证，保留全部权利（All Rights Reserved）。
