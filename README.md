# LunarBreezeWork · 架构规划与模块化接口契约总仓（Plan）

本仓库仅存放 **LunarBreezeWork** 全栈后量子加密协同办公平台的纯原创架构规划专册与 Swift 6 模块化接口契约文档（与客户端工程、服务端工程及共享 Package 代码仓物理分离）。

---

## 目录结构导航

0. **[`00-WORKSPACE-AGENTS-SSOT.md`](./00-WORKSPACE-AGENTS-SSOT.md) — 规划总仓工作区最高宪法（`../AGENTS.md` 字节一致 Git 追踪镜像）**
   - 保护外层工作区根级 `AGENTS.md` 纳入 `Plan/.git`（SHA-256 `LunarBreezeWorkPlan.git`）版本追踪，同时避免子目录同名 `AGENTS.md` 触发 IDE 规则重复加载与外层嵌套 `.git`。
1. **[`LunarBreezeWorkClient/`](./LunarBreezeWorkClient/00-CLIENT-MASTER-PLAN.md) — 客户端规划与 20 包接口契约主本**
   - 覆盖 Apple 原生端（第 01~48 阶段主线锁定 `macOS 27.0 + iOS/iPadOS 27.2`；macOS 企业直发非沙盒 `Hardened Runtime` + Developer ID 公证）、macOS/Linux 同核 `lbw` CLI、Windows/Linux `DesktopShell` 与 Android 全 7 端架构；
   - 包含后量子保险箱（`X25519 + ML-KEM-1024`）、启动第 0 步「硬件反 DMA + 免提权 OS 全盘加密 FDE」双硬门禁（`[LB-DMA-ERR-101..401]`）、`~Copyable SecureBuffer`（`Atomic` 读者计数 + `Mutex` 串行化 `0<->1` `mprotect` + `64B` Slab Arena）与 `nonisolated Mutex` `< 5ms` 抢占零化、分层渲染（临时会话强制 `< 0.5ms` 光栅化即焚，持久会话走锁页 UTF-16 无 `String` 堆 `CoreText` 防截屏表面）、1v1 设备自生单向发送链 + 完整 `48B` 盐化 `SHA-384` 零知识撤回 + `lbpair://v1` PoP 扫码配对 + `ColdBackupHybridPublicKey` 单向增量冷备、SwiftData 全密文双库（iOS NSE 禁挂）、**全云盘 `[L3 E2EE]` `<= 2GiB/30min` 同加密卷受管热集检出 + 端侧四类办公文档（`md/xlsx/docx/pptx`）与 `zip/tar.gz` `SecureBuffer` 三路合并（`.7z` `<= 4MiB` 流式读头判冲转整版 PR）+ 冲突 PR 三模裁决（OnlyOffice 归档不执行）**、全端离线 STT、`AAC-ELD 48kHz 320kbps` / 跨端免专利 `.opus48kFallback510k`（Linux `Cixheaacd` 互解 `AAC-LC`）实时与异步语音、独立临时无痕聊天、`CB-01 ~ CB-10` 已知能力边界备案，以及 [`packages/`](./LunarBreezeWorkClient/07-CLIENT-PACKAGE-INTERFACE-INDEX.md) 下 **20 个单一职责 Package（78 份 Swift 6 接口契约）**。
2. **[`LunarBreezeWorkServer/`](./LunarBreezeWorkServer/00-SERVER-MASTER-PLAN.md) — 服务端规划与 17 包接口契约**
   - 基于 **Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + 纯 `SQLKit`（`PostgresNIO` / `SQLiteNIO`）**；
   - 采用 **37 个独立 `Package.swift` 编译级无环 DAG + 4(+1) 顶层 Git 大仓**（单一 `.git` `LunarBreezePackages/{Shared,Client,Server}` + 纯可执行 `LunarBreezeServer`）；包含 L2 三轨后量子流式网关（轨道二三流独立 `2048` 位滑窗与双级限流，轨道三统一 `X-LB-Capability` 短期流票据）、L4 生产双机硬件锚点（TPM 2.0 `TPM2_PolicyAuthorize` 半片 ⊕ 机房盲哨兵半片 + 免 L2 `/unseal/attestation` `TPM2_Quote` 临时 PQ 分步 Shamir 解锁 + `vault_keyring.envelope` 双钉扎高管公钥集）、**43 张零社交图谱业务表 + 2 张系统表（`_lb_schema_migrations` / `_lb_transactional_outbox`、`HLCInt64IDGenerator` 免查库发号 + 同会话 `ParameterizedSQLSession` + 锁页内存 `15min` 热投影索引）**、可轮换 `SYSTEM_BOT_ONLY` 受限证书 + 档位 A 双盲槽（单槽 `3s` 冷却）、仅本地加密 POSIX 卷（`.deferred_wipe` 原子隔离 + `st_nlink > 1` 延迟抹零护热备）、双栈 SFrame 盲转发（房间级双中继锚定 + 单机自适应回退）、密文域外层 `zstd --ultra` 冷备（硬排除 `TEMPORARY_*` 四表与临时附件），以及 [`packages/`](./LunarBreezeWorkServer/05-SERVER-MODULAR-PACKAGES-INDEX.md) 下 **17 个单一职责 Server Package（42 份 Swift 6 接口契约）**。
3. **[`LunarBreezeWorkInterfaces/`](./LunarBreezeWorkInterfaces/00-PACKAGE-INTERFACE-INDEX.md) — 跨端通信总契约、51 阶段原子级串行执行总规划、统一能力边界总表与包接口导出副本**
   - 包含 [`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./LunarBreezeWorkInterfaces/01-CLIENT-SERVER-WIRE-API-CONTRACT.md) 前后端线级二进制帧、REST 路由域、`/ws/im`、`.lbvault` 分块流总契约与 **`CB-01 ~ CB-10` 全栈已知架构能力边界总表**，[`02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`](./LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md) **全栈 51 阶段原子级逐模块焊死执行总规划（严守先后端 S3 再前端 L3 真机对接与 0 假桩 DAG）**，以及与客户端主本 100% 字节一致的 20 个 Package 接口契约导出副本（78 份）。

---

## 版权说明

本仓库当前未发布任何开源许可证，保留全部权利（All Rights Reserved）。
