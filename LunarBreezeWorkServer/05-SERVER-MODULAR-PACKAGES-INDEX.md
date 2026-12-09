# 05 · 服务端全 17 个专属独立 Package 文件夹与分模块接口契约总导航地图

> **位置说明**：服务端全部 **17 个纯粹单一职责专属独立 SwiftPM Packages** 的分模块接口契约存放于本目录 `./packages/<ServerPackageName>/` 下（共 **17 个文件夹 · 41 份契约 `.md` 文件**；物理工程代码存放于 `<WORKSPACE_ROOT>/LunarBreezePackages/Server/<ServerPackageName>/`，新建时必勾选独立 `.git`），外加直接同源复用 `<WORKSPACE_ROOT>/LunarBreezePackages/Shared/` 中的 **L0 核心 3 包（共 16 份契约）**，共同构成基于 **`Hummingbird 2 + swift-service-lifecycle + SQLKit`** 的服务端 **20 包四层无环 DAG** + 薄壳启动器 `LunarBreezeServer`。  
> **编译与并发基线**：`// swift-tools-version: 6.4` | 全部服务端 Package 与主 Target 保持默认 **`nonisolated` / 显式 `actor`**（严禁开启 UI 层的 `MainActor` 默认隔离）| 开启 `.enableUpcomingFeature("MemberImportVisibility")` | 单元测试统一使用 **`Swift Testing`** 与无副作用依赖注入。

---

## 一、复用 L0 · 跨平台零 UI 核心层（3 包 · 16 份契约 · Client & Server 100% 同源）

- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeCrypto/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeCrypto/)（含 `05-MetadataPrivacyAndRatchet` 与 `06-SecureCompressionPipeline`：锁页 `zstd / LZMA2` 安全压缩、`256B` 填充、`2B` 指示符与 4 槽位洗牌、`Argon2id` SAS、对称链棘轮、`1 - u^N` 轮换与盲化上传签名）
- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeModels/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeModels/)（含 `SealedInnerMessageEnvelope` 盲发件人 DTO、`ConversationType.temporaryDirect / temporaryGroup` 独立临时无痕会话、`BlindPushSlotRegistrationDTO` 档位 A 盲票 + B/A 预留、41 表 DTO 与 RBAC 纯函数）
- [`../LunarBreezeWorkInterfaces/packages/LunarBreezeEngines/`](../LunarBreezeWorkInterfaces/packages/LunarBreezeEngines/)（22 函数 `FormulaEvaluator`、`WikiBlock` 净化器、`MiniXLSX` 编解码器）

---

## 二、S1 · 服务端安全网关与持久化底座层（3 包 · 10 份契约 · `nonisolated` / `actor`）

| # | 独立 Package 文件夹 | 申请阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 01 | [`packages/ServerCryptoGateway/`](./packages/ServerCryptoGateway/) | Phase 1 | `00-Package-Manifest.md`、`01-L2ThreeTrackGateway-Contract.md`、`02-L4ColumnEnvelopeCipher-Contract.md`、`03-RealIPAndRateLimiter-Contract.md` |
| 02 | [`packages/ServerPersistence/`](./packages/ServerPersistence/) | Phase 1 | `00-Package-Manifest.md`、`01-DatabaseMigrationsAndPool-Contract.md`、`02-ClusterEventBusAndReplayStore-Contract.md` |
| 03 | [`packages/ServerOutboundGuard/`](./packages/ServerOutboundGuard/) | Phase 3 | `00-Package-Manifest.md`、`01-SSRFGuardAndWebhookSigner-Contract.md`、`02-ControlledSMTPClient-Contract.md` |

---

## 三、S2 · 零元数据隐私推送与实时媒体基础设施层（2 包 · 4 份契约 · 吸收 Session 设计独立成包）

| # | 独立 Package 文件夹 | 申请阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 04 | [`packages/ServerBlindPush/`](./packages/ServerBlindPush/) | Phase 2 | `00-Package-Manifest.md`、`01-BlindPushSlotAndDispatcher-Contract.md` |
| 05 | [`packages/ServerSFrameMedia/`](./packages/ServerSFrameMedia/) | Phase 2 | `00-Package-Manifest.md`、`01-SFrameBlindRelayAndTurnPool-Contract.md` |

---

## 四、S3 · 纯粹单一职责业务领域层（12 包 · 27 份契约 · 彼此 0 横向依赖 · 与客户端 L3 1:1 镜像）

| # | 独立 Package 文件夹 | 申请阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 06 | [`packages/ServerAuth/`](./packages/ServerAuth/) | Phase 1 | `00-Package-Manifest.md`、`01-InviteAndPasskeyAuth-Contract.md`、`02-QRPairingSASAndRevocation-Contract.md` |
| 07 | [`packages/ServerOrg/`](./packages/ServerOrg/) | Phase 1 | `00-Package-Manifest.md`、`01-DeptRosterAndRBACService-Contract.md` |
| 08 | [`packages/ServerSettings/`](./packages/ServerSettings/) | Phase 4 | `00-Package-Manifest.md`、`01-BrandingAuditAndSnapshot-Contract.md` |
| 09 | [`packages/ServerWorkspace/`](./packages/ServerWorkspace/) | Phase 3 | `00-Package-Manifest.md`、`01-NoticeTodoAndScopedSearch-Contract.md` |
| 10 | [`packages/ServerMessaging/`](./packages/ServerMessaging/) | Phase 2 | `00-Package-Manifest.md`、`01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md`、`02-NoMergeEpochCASAndDisappearingCleaner-Contract.md`、`03-ApprovalBotEnvelopeDelivery-Contract.md` |
| 11 | [`packages/ServerApproval/`](./packages/ServerApproval/) | Phase 3 | `00-Package-Manifest.md`、`01-PessimisticFlowAndBranchBucket-Contract.md` |
| 12 | [`packages/ServerBitable/`](./packages/ServerBitable/) | Phase 4 | `00-Package-Manifest.md`、`01-FormulaRecalcAndPublicForm-Contract.md` |
| 13 | [`packages/ServerWiki/`](./packages/ServerWiki/) | Phase 4 | `00-Package-Manifest.md`、`01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md` |
| 14 | [`packages/ServerDrive/`](./packages/ServerDrive/) | Phase 3 | `00-Package-Manifest.md`、`01-LBVaultStreamAndBlindHeaderAuth-Contract.md` |
| 15 | [`packages/ServerAttendance/`](./packages/ServerAttendance/) | Phase 3 | `00-Package-Manifest.md`、`01-ShiftFencePunchAndAppeal-Contract.md` |
| 16 | [`packages/ServerCalendar/`](./packages/ServerCalendar/) | Phase 3 | `00-Package-Manifest.md`、`01-ScheduleRoomConflictAndReminder-Contract.md` |
| 17 | [`packages/ServerCRM/`](./packages/ServerCRM/) | Phase 4 | `00-Package-Manifest.md`、`01-CustomerPipelineService-Contract.md` |
