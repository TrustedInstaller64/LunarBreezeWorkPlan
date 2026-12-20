---
description: LunarBreezeWork 规划与接口契约总仓宪法：保障架构严谨性、三域 SSOT 防漂移、模块化契约完备性与双工作区同步。
---

# LunarBreezeWork 规划与接口契约总仓宪法 (`AGENTS.md`)

本文件为 `LunarBreezeWork` 规划总仓最高准则，对本工作区所有智能体强制生效。

## 0. 核心决策思维与意图对齐铁律（最高优先级）

1. **【首要铁律 · 重要！！】洞察真实目标与问题本质**：响应前必先明确**“操作者的真实目标与核心本质问题是什么？”** 直击痛点，禁机械执行或陷入 XY 问题。
2. **前置提问对齐喜好**：遇模糊边界、设计取舍或交互偏好，必先提问对齐确认后再出方案，禁主观抢跑。
3. **跨领域类比寻优**：设计架构/协议/交互时，借鉴微内核、芯片安全、分布式库、金融账本、航空容错、编译原理成熟方案求全局最优。
4. **二阶与三阶连锁推演**：不只看一阶效果，必推演对上下游模块、用户行为、复杂度与长期维护的二阶、三阶冲击。
5. **真 Bug 与能力边界分治**：严禁将总纲第 6 节及 Wire 契约第 4 节备案的架构/OS/密码学能力边界（`CB-01~CB-10`，Non-Bug）误判为 Bug 魔改基线；新识别的能力边界须及时说明并备案。

## 1. 总仓定位与三域物理分仓规范

1. **唯一文档归口、Git 追踪边界与代码仓零污染**：外层挂载本根级 `AGENTS.md` 与离线不入库 `Research/`（禁在外层嵌套 `git init`）；唯一架构与契约 SHA-256 Git 仓位于 `Plan/`（`LunarBreezeWorkPlan.git`，本文件镜像至 `Plan/00-WORKSPACE-AGENTS-SSOT.md` 纳入版本追踪防重复注入）。**严禁向 `<WORKSPACE_ROOT>/` 三大代码仓写入任何规划说明或 `/Docs`**（除根级 `AGENTS.md` 外零文档污染）。
2. **三大规划子目录职责隔离（`Plan/` 下）**：
   - `Plan/LunarBreezeWorkClient/`：全 7 端客户端总纲、`01..07` 专册及 `packages/<20包>/` 接口契约**主本（78 份）**。
   - `Plan/LunarBreezeWorkServer/`：服务端总纲、43 表 Schema、`01..05` 专册及 `packages/<17包>/` 服务端契约**（42 份）**。
   - `Plan/LunarBreezeWorkInterfaces/`：跨网线级契约（`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`）与客户端 20 包契约**导出副本（78 份）**。
3. **快照保护**：根目录下 `*.tar.gz` 历史备份包未经明确指示严禁删除、移动或覆写。

## 2. 模块化契约治理铁律（一包一夹、一模块一档）

1. **严禁复合缝合包与巨型单文件**：客户端 20 包（L0 3 + L1 4 + L2 1 + L3 12）与服务端 17 包（S1 3 + S2 2 + S3 12，同源复用 L0 3 包）均设独立同名文件夹，拆分为 `00-Package-Manifest.md` 与 `01..N-*-Contract.md`。
2. **契约四要素必填标准**：① **源码映射**（`Sources/<Name>/<Subdir>/<File>.swift` 纯 ASCII 单功能文件，`<= 300~350` 行）；② **Swift 6 精确签名**（`public protocol/struct/enum`、Typed Throws、隔离域、`Sendable`/`~Copyable` `borrowing`/`consuming`，禁将 `~Copyable` 放入 Tuple/Array/Dictionary，禁 `protocol` 内写 `public`，`AsyncSequence` 必带 `some/any`）；③ **前置条件与不变量**；④ **清零与可测试性**（`Zeroize` 时机与无副作用 Mock 注入点，对标 `MathAtlas`）。

## 3. 跨三域单一事实源（SSOT）与五大锁死基线

1. **三域原子同步**：改 `Plan/LunarBreezeWorkClient/packages/` **当轮必须 100% 字节一致同步至 `Plan/LunarBreezeWorkInterfaces/packages/`**；改 REST/WS/`.lbvault`/错误码须同时对齐 Client、Server 与 `01-CLIENT-SERVER-WIRE-API-CONTRACT.md`。
2. **五大核心基线参数全局锁死**：
   - **后量子与对称原语**：`X25519 (32B) + ML-KEM-1024 (1568B/1568B) + HKDF-SHA384`（`"LB-PQ-HYBRID-V1"`）+ `32B Salt` 硬件 `AES-256-GCM (0x01)` / `ChaCha20-Poly1305 (0x02)`；禁 GPU/NPU/ANE/查表法。
   - **`.lbvault`、`X-LB-Capability` 与分层压缩**：`39B` `"LBVE"` 头 + `4B` 长度前缀 `EncryptedFileMeta`（独立 `"LBVE-META-V1"` HKDF Key/Nonce + `55B` AAD，确定性二进制编码 `<= 32KB` 定长 `ChunkOffsetTable`）+ 每块 `4B chunkCipherAndTagLen + Ciphertext + 16B Tag`（确定性 Nonce 不随块落盘）+ **`29B` 物理块 AAD**（绑不可变 `storageBlobUUID || plainChunkLen || chunkIndex || flags`，解耦逻辑版本号；升版必换新 `32B FileKey`），仅存本地加密 POSIX 卷 `UUID.lbvault`；**全数据面废止 `X-LB-Blind-*`，统一凭短期 `X-LB-Capability` Header 鉴权**（IM 附件嵌根密钥域 `objectProofHMAC`）；云盘白名单源文件经 `<= 128KB` 锁页 `zstd` 分块压缩直入 `29B` 块 AAD 加密（免块内填充），转发包与 Wiki/多维表/审批大 JSON 遵循「锁页 `zstd` -> `256B/1024B` 填充 -> 加密」；离线冷备走密文域外层 `zstd --ultra`（硬排除 `TEMPORARY_*` 四表与临时附件；删除先原子 `rename` 入隔离区再检 `st_nlink > 1` 延迟抹零护热备，内存 `0` 明文字典）。
   - **双硬门禁、企业直发 `3B`、双机锚点与内存安全**：客户端第 0 步强验反 DMA + 免提权 OS 全盘加密（FileVault/BitLocker/LUKS），阻断码 `[LB-DMA-ERR-101/102/201/202/301/302/303/401]`；macOS 企业直发 `ENABLE_APP_SANDBOX = NO` + 严格 `Hardened Runtime` + Developer ID 公证 + Provisioning Profile（双端拆分 APNs `.entitlements`）；`SecureBuffer`（`Atomic` 读者计数 + `Mutex` 串行化 `0<->1` `mprotect` + `64B` Slab Arena）、`CompressedSecurePayload`、`SecureKeyedBufferBatch`、`nonisolated Mutex` `16KB` 护盾页锁屏 `< 5ms` 抢占清零（iOS NSE 禁挂 SwiftData 且仅只读 `peek`）；临时会话/凭据卡强制 `< 0.5ms` 光栅化即焚，持久会话走锁页 UTF-16 无 `String` 堆 `CoreText` 防截屏表面（PDF `CGDataProvider` 禁 `getBytePointer`）；服务端生产强制「TPM 2.0 四层 PCR（`PCR 15` 走 `TPM2_PolicyAuthorize`）半片 ⊕ 钉死指纹盲哨兵半片」与 `vault_keyring.envelope`（双钉扎持片高管公钥集），`SEALED` 态 `/unseal/attestation` 免 L2 封装返回内存临时 PQ + `TPM2_Quote`，`/unseal/share` 与 `/reanchor` 统一由该临时 PQ 解封分步投递 Shamir `2-of-3`。
   - **四仓拓扑、43+2 表、全云盘 E2EE 与抗元数据隐私**：Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + `SQLKit`（弃 Vapor/Fluent），保留 **37 个独立 `Package.swift`** 编译级 DAG 并收敛为 **4(+1) 顶层 Git 大仓**（`Plan/`、单一 `.git` `LunarBreezePackages/{Shared,Client,Server}`、`LunarBreezeWork`、纯可执行 `LunarBreezeServer`）；**43 张业务表**（配系统表 `_lb_schema_migrations` 与 `_lb_transactional_outbox`；表 `09/16/42` `UInt16->INT`；100% `SQLQueryString` + `Sendable struct` + `HLCInt64IDGenerator` 免查库发号 + 双模 `rowWriteLockClause` + 锁页 `15min` 热投影 + **全栈跨网 `Codable` DTO 100% 归口 L0 `LunarBreezeModels`**）、10 权限 + 4 级 `DataScope`（CRM `.selfOnly` 调岗隔离 + `owner_dept_id` + 双单列 `HMAC-SHA384` 查重）；**全三层云盘 `[L3 E2EE]` 零文档解析**（`~/LunarBreezeDrive/` `<= 2GiB/30min` 双向 `O_NOFOLLOW` 热集 + `md/xlsx/docx/pptx` 及 `zip/tar.gz` 锁页三路合并、`.7z` `<= 4MiB` 读头判冲转 PR，`IM_*/WIKI_MEDIA` 转正即置 `CLAIMED`，`PERSONAL` PR 硬限本人裁决，分享显式绑 `boundVersionNo`，OnlyOffice 标 `Reserved Option` 不执行）；`im_message` Sealed Sender 全字段签名 + `256B` 填充 + 完整 `48B` 盐化 `SHA-384` 撤回承诺、1v1 `SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID` + 掩码序号、`ColdBackupHybridPublicKey` CAS 冷备 + 双因子重绑、`300s` `lbpair://v1` PoP + 轨道二 `/pairing/ack` 配对、`<= 8` 台设备（`K_max = 2`）、`rotation_required` 脏屏障 + 严格 `<` 防吊销 TOCTOU `409` CAS、`SYSTEM_BOT_ONLY` 受限证书 + L4 绑第 2 盲槽 + L0 `EpochBlindTicketCrypto` 单槽 `3s` 冷却、轨道二 `(connEpochNonce, streamKind, seq)` `2048` 滑窗与双级限流、SFrame 房间级双中继 + 单机回退 + Apple `AAC-ELD 320kbps` / 免专利 `.opus48kFallback510k`（Linux `Cixheaacd` 互解 `AAC-LC`）、独立临时聊天 `24h` 连根抹除、`--env prod` 硬禁 `CONFIRM_RESET`（禁引 GPL/AGPL、公链、洋葱路由或降级 `ML-KEM-1024`）。
   - **领域引擎边界**：审批深度 `16`、`BRANCH_SEQ_BUCKET = 100_000`（间距归 1 重编号、`maxHops = 5` 委托判环、批量逐单短事务、跨 S3 透传 `ParameterizedSQLSession` + Outbox）；多维表 14 字段、6 视图、22 函数 `FormulaEvaluator`（深度 `32`、`18` 位 `HALF_UP` + 表时区 + DAG 判环 + `CellRecalcDeltaBatch`）；Wiki `Int64` 版本、块级合并与 `WIKI_MEDIA` 实时 ACL 桥接；日程排他锁与 `15min` 提醒。

## 4. 架构健康度门禁与双工作区同步铁律

1. **单向无环依赖（DAG）**：严格 `L3 (0 横向依赖) -> L2 -> L1 -> L0` 与 `S3 (0 横向依赖) -> S2 -> S1 -> L0`；跨包协作走 `AppRoute`、L1 `EncryptedCardDispatching` 或同会话 `ParameterizedSQLSession` + Outbox。
2. **ADR 与自检**：重大变更必在 `00-*-MASTER-PLAN.md` 登记递增 `ADR`；每次变更必检 ① 零断链且无废弃包名（`LunarBreezeShared/ClientKit/Features/AuthOrg/WikiDrive/ApprovalAttendance`）；② `diff -qr` 校验 Client 与 Interfaces `packages/` 零差异且 `AGENTS.md` 与 `Plan/00-WORKSPACE-AGENTS-SSOT.md` 字节一致；③ 代码仓零文档污染。
3. **先规划后代码双仓同步**：任何变更必先落盘本规划仓（写明原因、权衡、契约与 `ADR`），再同步至 `<WORKSPACE_ROOT>/` 代码仓；发现架构冲突必立即上报操作者拍板后再实施。
