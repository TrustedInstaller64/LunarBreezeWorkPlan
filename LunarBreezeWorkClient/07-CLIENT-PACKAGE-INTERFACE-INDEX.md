# 07 · 客户端全 20 个独立 Package 文件夹与分模块接口契约总导航地图

> **位置说明**：全部 20 个独立 Package 的分模块接口规范保留于本客户端规划目录 `./packages/<PackageName>/` 下（共 **20 个文件夹 · 78 份契约 `.md` 文件**；物理代码收敛于单一顶层 `.git` 组件仓 `<WORKSPACE_ROOT>/LunarBreezePackages/{Shared,Client}/`）；同时已单独导出一份 100% 字节一致的副本至 `../LunarBreezeWorkInterfaces/packages/` 供服务端与跨端联调查阅。各包对应全栈原子分期顺序见 [`../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`](../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md)。

---

## 一、L0 · 跨平台零 UI 核心层（3 包 · 17 份契约 · `nonisolated` · Client & Server 同源共享 · 物理路径 `/Xcode/LunarBreezePackages/Shared/`）

| # | 独立 Package 文件夹 | 实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 01 | [`packages/LunarBreezeCrypto/`](./packages/LunarBreezeCrypto/) | 第 01~03 阶段 | `00-Package-Manifest.md`、`01-MemorySafety-Contract.md`、`02-PostQuantumKEM-Contract.md`、`03-SymmetricAEADAndEnvelope-Contract.md`、`04-LBVaultContainer-Contract.md`、`05-MetadataPrivacyAndRatchet-Contract.md`、`06-SecureCompressionPipeline-Contract.md` |
| 02 | [`packages/LunarBreezeModels/`](./packages/LunarBreezeModels/) | 第 04~05 阶段 | `00-Package-Manifest.md`、`01-RoutingAndError-Contract.md`、`02-IdentityOrgRBAC-Contract.md`、`03-MessagingApprovalBitable-Contract.md`、`04-WikiDriveAttendanceCRM-Contract.md` |
| 03 | [`packages/LunarBreezeEngines/`](./packages/LunarBreezeEngines/) | 第 06~07 阶段 | `00-Package-Manifest.md`、`01-FormulaEngine-Contract.md`、`02-WikiBlockConverter-Contract.md`、`03-MiniXLSXCodec-Contract.md`、`04-StructuredThreeWayMerge-Contract.md` |

## 二、L1 · 客户端安全保险箱与无 UI 运行时层（4 包 · 19 份契约 · `nonisolated` / `actor`）

| # | 独立 Package 文件夹 | 实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 04 | [`packages/LunarBreezeVault/`](./packages/LunarBreezeVault/) | 第 14~15 阶段 | `00-Package-Manifest.md`、`01-StartupDMAGuard-Contract.md`、`02-HardwareKeySealing-Contract.md`、`03-KeychainAndRecovery24-Contract.md`、`04-VaultLifecycleZeroizer-Contract.md` |
| 05 | [`packages/LunarBreezeStorage/`](./packages/LunarBreezeStorage/) | 第 16~17 阶段 | `00-Package-Manifest.md`、`01-DualEncryptedStore-Contract.md`、`02-ProtectedMemoryIndex-Contract.md`、`03-RuntimeDualActiveIPC-Contract.md`、`04-ControlledDownloadExporter-Contract.md`、`05-SelectiveSyncTreeAndArchiveMerge-Contract.md` |
| 06 | [`packages/LunarBreezeNetworking/`](./packages/LunarBreezeNetworking/) | 第 18 阶段 | `00-Package-Manifest.md`、`01-PinningAndRESTClient-Contract.md`、`02-VaultChunkTransfer-Contract.md`、`03-RealtimeAndSFrameSignaling-Contract.md` |
| 07 | [`packages/LunarBreezeMediaVoice/`](./packages/LunarBreezeMediaVoice/) | 第 19 阶段 | `00-Package-Manifest.md`、`01-OnDeviceSTT-Contract.md`、`02-InMemoryOpusAudio-Contract.md` *(涵盖 Apple `AAC-LC 256kbps` 与跨端免专利 `.opus48kFallback510k` 纯内存音频编码)*、`03-LBVaultMediaAndSFrame-Contract.md` |

## 三、L2 · Apple 原生视觉与安全渲染组件层（1 包 · 5 份契约 · `MainActor`）

| # | 独立 Package 文件夹 | 实施阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 08 | [`packages/LunarBreezeDesignSystem/`](./packages/LunarBreezeDesignSystem/) | 第 20~21 阶段 | `00-Package-Manifest.md`、`01-OpticalTokensAndModuleShell-Contract.md`、`02-RasterizeAndZeroize-Contract.md`、`03-ScreenCaptureAndPrivacy-Contract.md`、`04-EncryptedMediaViews-Contract.md` |

## 四、L3 · 纯粹单一职责业务功能层（12 包 · 37 份契约 · `MainActor` · 彼此 0 横向依赖）

| # | 独立 Package 文件夹 | 申请阶段 | 分模块契约文件 |
| :---: | :--- | :---: | :--- |
| 09 | [`packages/LunarBreezeAuth/`](./packages/LunarBreezeAuth/) | 第 23 阶段 | `00-Package-Manifest.md`、`01-DMABlockAndActivation-Contract.md`、`02-PasskeyAndQRPairing-Contract.md`、`03-DeviceManagementAndRecovery-Contract.md` |
| 10 | [`packages/LunarBreezeOrg/`](./packages/LunarBreezeOrg/) | 第 25 阶段 | `00-Package-Manifest.md`、`01-DepartmentAndRoster-Contract.md`、`02-RBACMatrixAndDirectory-Contract.md` |
| 11 | [`packages/LunarBreezeSettings/`](./packages/LunarBreezeSettings/) | 第 27 阶段 | `00-Package-Manifest.md`、`01-BrandingAndIntegrations-Contract.md`、`02-AuditSnapshotAndReset-Contract.md` |
| 12 | [`packages/LunarBreezeWorkspace/`](./packages/LunarBreezeWorkspace/) | 第 48 阶段 | `00-Package-Manifest.md`、`01-DashboardAnnouncementAndTodo-Contract.md`、`02-InboxAndFederatedSearch-Contract.md` |
| 13 | [`packages/LunarBreezeMessaging/`](./packages/LunarBreezeMessaging/) | 第 29~30 阶段 | `00-Package-Manifest.md`、`01-ConversationAndEpoch-Contract.md`、`02-TimelineAndActions-Contract.md`、`03-VoiceApprovalAndLiveCall-Contract.md` |
| 14 | [`packages/LunarBreezeApproval/`](./packages/LunarBreezeApproval/) | 第 44 阶段 | `00-Package-Manifest.md`、`01-FormAndConditionFlow-Contract.md`、`02-SigningActionsAndDelegate-Contract.md` |
| 15 | [`packages/LunarBreezeBitable/`](./packages/LunarBreezeBitable/) | 第 42 阶段 | `00-Package-Manifest.md`、`01-DualAxisGridAndFormula-Contract.md`、`02-SixViewsAndAutomation-Contract.md` |
| 16 | [`packages/LunarBreezeWiki/`](./packages/LunarBreezeWiki/) | 第 36 阶段 | `00-Package-Manifest.md`、`01-SpaceACLAndTree-Contract.md`、`02-BlockEditorAndConflict-Contract.md` |
| 17 | [`packages/LunarBreezeDrive/`](./packages/LunarBreezeDrive/) | 第 33~34 阶段 | `00-Package-Manifest.md`、`01-SpaceTreeAndChunkUpload-Contract.md`、`02-VersioningShareAndPreview-Contract.md`、`03-LocalSyncMergeAndPRReview-Contract.md` |
| 18 | [`packages/LunarBreezeAttendance/`](./packages/LunarBreezeAttendance/) | 第 38 阶段 | `00-Package-Manifest.md`、`01-ShiftAndGeoFencePunch-Contract.md`、`02-AppealAndMonthlyReport-Contract.md` |
| 19 | [`packages/LunarBreezeCalendar/`](./packages/LunarBreezeCalendar/) | 第 40 阶段 | `00-Package-Manifest.md`、`01-ScheduleAndRoomConflict-Contract.md` |
| 20 | [`packages/LunarBreezeCRM/`](./packages/LunarBreezeCRM/) | 第 46 阶段 | `00-Package-Manifest.md`、`01-CustomerPipeline-Contract.md` |
