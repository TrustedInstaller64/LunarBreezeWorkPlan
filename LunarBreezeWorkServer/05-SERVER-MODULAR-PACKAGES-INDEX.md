# 05 · 服务端全 17 个专属独立 Package 文件夹与分模块接口契约总导航地图

> **位置说明**：服务端全部 **17 个纯粹单一职责专属独立 SwiftPM Packages** 的分模块接口契约存放于本目录 `./packages/<ServerPackageName>/` 下（共 **17 个文件夹 · 42 份契约 `.md` 文件**；物理工程代码收敛存放于单一顶层 `.git` 组件大仓 `<WORKSPACE_ROOT>/LunarBreezePackages/Server/<ServerPackageName>/`，子包内不建嵌套 `.git`），外加直接同源复用 `<WORKSPACE_ROOT>/LunarBreezePackages/Shared/` 中的 **L0 核心 3 包（共 17 份契约）**，共同构成基于 **`Hummingbird 2 + swift-service-lifecycle + SQLKit`** 的服务端 **20 包四层无环 DAG** + 纯可执行薄壳 `LunarBreezeServer` (`lb-server`)。全栈原子分期顺序见 [`../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`](../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md)。  
> **编译与并发基线**：`// swift-tools-version: 6.4` | 全部服务端 Package 与主可执行 Target 保持默认 **`nonisolated` / 显式 `actor`**（严禁开启 UI 层的 `MainActor` 默认隔离）| 开启 `.enableUpcomingFeature("MemberImportVisibility")` | 单元测试统一使用 **`Swift Testing`** 与无副作用依赖注入。

---

## 一、复用 L0 · 跨平台零 UI 核心层（3 包 · 17 份契约 · Client & Server 100% 同源 · 第 01~07 阶段）

- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeCrypto/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeCrypto/)（第 01~03 阶段；含 Slab 锁页池、`CompressedSecurePayload`、`SecureKeyedBufferBatch`、`05-MetadataPrivacyAndRatchet` 与 `06-SecureCompressionPipeline`：锁页 `zstd` 实时压缩、密文域外层冷备归档、`256B/1024B` 填充、`2B` 指示符与 4/8 槽位洗牌 `K_max = 2`、`Argon2id` SAS、1v1 单向子链 `computeBlindedChainID` 与 `1 - u^N` 轮换）
- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeModels/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeModels/)（第 04~05 阶段；承载**全栈 100% 跨网 `Codable` DTO**：补齐 11 核心 DTO、全字段签名 `SealedInnerMessageEnvelope`、`AttachmentCapabilityEmbed`、`ConversationType.temporaryDirect / temporaryGroup`、`DurationSeconds`、`CellRecalcDeltaBatch`、`DrivePullRequestDTO`、**43 表 DTO** 与 RBAC 纯函数）
- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeEngines/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeEngines/)（第 06~07 阶段；`18` 位 `HALF_UP` + 表时区 + DAG 判环的 22 函数 `FormulaEvaluator`、`WikiBlock` 净化与块级合并器、`MiniXLSX` 编解码器与 `SecureBuffer` 结构化三路合并核）

---

## 二、S1 · 服务端安全网关与持久化底座层（3 包 · 10 份契约 · `nonisolated` / `actor`）

| # | 独立 Package 文件夹 | 申请/实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 01 | [`packages/ServerCryptoGateway/`](./packages/ServerCryptoGateway/) | 第 09~10 阶段 | `00-Package-Manifest.md`、`01-L2ThreeTrackGateway-Contract.md`、`02-L4ColumnEnvelopeCipher-Contract.md`、`03-RealIPAndRateLimiter-Contract.md` |
| 02 | [`packages/ServerPersistence/`](./packages/ServerPersistence/) | 第 08 阶段 | `00-Package-Manifest.md`、`01-DatabaseMigrationsAndPool-Contract.md`、`02-ClusterEventBusAndReplayStore-Contract.md` |
| 03 | [`packages/ServerOutboundGuard/`](./packages/ServerOutboundGuard/) | 第 11 阶段 | `00-Package-Manifest.md`、`01-SSRFGuardAndWebhookSigner-Contract.md`、`02-ControlledSMTPClient-Contract.md` |

---

## 三、S2 · 零元数据隐私推送与实时媒体基础设施层（2 包 · 4 份契约 · 吸收 Session 设计独立成包）

| # | 独立 Package 文件夹 | 申请/实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 04 | [`packages/ServerBlindPush/`](./packages/ServerBlindPush/) | 第 12 阶段 | `00-Package-Manifest.md`、`01-BlindPushSlotAndDispatcher-Contract.md` |
| 05 | [`packages/ServerSFrameMedia/`](./packages/ServerSFrameMedia/) | 第 13 阶段 | `00-Package-Manifest.md`、`01-SFrameBlindRelayAndTurnPool-Contract.md` |

---

## 四、S3 · 纯粹单一职责业务领域层（12 包 · 28 份契约 · 彼此 0 横向依赖 · 与客户端 L3 1:1 镜像）

| # | 独立 Package 文件夹 | 申请/实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 06 | [`packages/ServerAuth/`](./packages/ServerAuth/) | 第 22 阶段 | `00-Package-Manifest.md`、`01-InviteAndPasskeyAuth-Contract.md`、`02-QRPairingSASAndRevocation-Contract.md` |
| 07 | [`packages/ServerOrg/`](./packages/ServerOrg/) | 第 24 阶段 | `00-Package-Manifest.md`、`01-DeptRosterAndRBACService-Contract.md` |
| 08 | [`packages/ServerSettings/`](./packages/ServerSettings/) | 第 26 阶段 | `00-Package-Manifest.md`、`01-BrandingAuditAndSnapshot-Contract.md` |
| 09 | [`packages/ServerWorkspace/`](./packages/ServerWorkspace/) | 第 47 阶段 | `00-Package-Manifest.md`、`01-NoticeTodoAndScopedSearch-Contract.md` |
| 10 | [`packages/ServerMessaging/`](./packages/ServerMessaging/) | 第 28 阶段 | `00-Package-Manifest.md`、`01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md`、`02-NoMergeEpochCASAndDisappearingCleaner-Contract.md`、`03-ApprovalBotEnvelopeDelivery-Contract.md` |
| 11 | [`packages/ServerApproval/`](./packages/ServerApproval/) | 第 43 阶段 | `00-Package-Manifest.md`、`01-PessimisticFlowAndBranchBucket-Contract.md` |
| 12 | [`packages/ServerBitable/`](./packages/ServerBitable/) | 第 41 阶段 | `00-Package-Manifest.md`、`01-FormulaRecalcAndPublicForm-Contract.md` |
| 13 | [`packages/ServerWiki/`](./packages/ServerWiki/) | 第 35 阶段 | `00-Package-Manifest.md`、`01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md` |
| 14 | [`packages/ServerDrive/`](./packages/ServerDrive/) | 第 32 阶段 | `00-Package-Manifest.md`、`01-LBVaultStreamAndBlindHeaderAuth-Contract.md`、`02-SpaceEpochCASAndPullRequest-Contract.md` |
| 15 | [`packages/ServerAttendance/`](./packages/ServerAttendance/) | 第 37 阶段 | `00-Package-Manifest.md`、`01-ShiftFencePunchAndAppeal-Contract.md` |
| 16 | [`packages/ServerCalendar/`](./packages/ServerCalendar/) | 第 39 阶段 | `00-Package-Manifest.md`、`01-ScheduleRoomConflictAndReminder-Contract.md` |
| 17 | [`packages/ServerCRM/`](./packages/ServerCRM/) | 第 45 阶段 | `00-Package-Manifest.md`、`01-CustomerPipelineService-Contract.md` |
