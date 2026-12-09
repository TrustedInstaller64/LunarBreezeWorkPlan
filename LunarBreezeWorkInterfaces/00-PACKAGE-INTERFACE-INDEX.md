# 00 · 全套 20 个独立 Package 接口规范导出总索引

> **目录性质**：本目录（`<PLAN_REPO_ROOT>/LunarBreezeWorkInterfaces/`）是从 `LunarBreezeWorkClient` 单独导出的权威接口契约副本，供服务端架构设计与跨平台工程（Linux/Windows/Android）直接查阅。  
> **双端同源提示**：其中 **L0 层 3 个独立包（`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`）** 由客户端与 `LunarBreezeServer` 服务端 **100% 同源共享**。

---

## 1. L0 · 双端同源核心接口（Client & Server 100% 共享 · 16 份契约 · 物理路径 `/Xcode/LunarBreezePackages/Shared/`）
- [`packages/LunarBreezeCrypto/`](./packages/LunarBreezeCrypto/) — `SecureBuffer`、`PrekeyShieldPage`、`X25519 + ML-KEM-1024`、`HKDF-SHA384` 子密钥 AEAD、L2/L3 信封、`.lbvault` 流式容器、`256B` ISO/IEC 7816-4 分桶填充、`2B` 加密密钥指示符与 4 槽位洗牌、`Argon2id` 7-Emoji SAS、对称链棘轮、`1 - u^N` 统计掩蔽轮换、`.lbvault` 盲签头，以及**锁页 `SecureZstd` 实时/透明压缩与离线冷备 `LZMA2 / zstd --ultra` 重压缩管线**
- [`packages/LunarBreezeModels/`](./packages/LunarBreezeModels/) — `AppRoute`、`APIResponseEnvelope`、`DomainErrorCode`（含 `LB-DMA-ERR-*`）、10 权限 + 4 级 `DataScope` `RBACPolicyEvaluator`、**41 表**全量 `Codable & Sendable` DTO（含 **Sealed Sender 盲发件人切片、档位 A 纪元授权盲推票据 + B/A 预留接口、对标 GPT/Gemini 独立临时会话 `TEMPORARY_*`、6 隔离云盘空间 `IM_EPHEMERAL_ATTACHMENT`**）
- [`packages/LunarBreezeEngines/`](./packages/LunarBreezeEngines/) — 22 函数 `FormulaEvaluating`、`WikiDocumentConverting`、`SpreadsheetCoding` (`MiniXLSX`)

## 2. L1 · 客户端安全保险箱与运行时接口（4 包 · 18 份契约）
- [`packages/LunarBreezeVault/`](./packages/LunarBreezeVault/) — `DMAProtectionChecking`、`HardwareKeySealing`、`SynchronizableKeychainStoring`、`RecoveryMnemonicSealing`、`VaultLifecycleControlling`
- [`packages/LunarBreezeStorage/`](./packages/LunarBreezeStorage/) — `ChatArchiveStoring`、`RuntimeCacheStoring`、`MemorySearchIndexing`、`EngineRuntimeCoordinating`、`ControlledFileExporting`
- [`packages/LunarBreezeNetworking/`](./packages/LunarBreezeNetworking/) — `EncryptedTransporting`、`FileChunkTransferring`、`RealtimeEventStreaming`
- [`packages/LunarBreezeMediaVoice/`](./packages/LunarBreezeMediaVoice/) — `OnDeviceVoiceTranscribing`、`VoiceAudioCapturing`、`EncryptedMediaLoading`、`LiveAudioCallControlling`

## 3. L2 · 视觉与安全渲染组件接口（1 包 · 5 份契约）
- [`packages/LunarBreezeDesignSystem/`](./packages/LunarBreezeDesignSystem/) — `FeatureModuleContract`、`RasterizeAndZeroizeTextView`、`AutoExpiringClipboardControlling`、`ScreenCaptureShield`、`EncryptedImageView`/`VideoPlayerView`/`PDFMemoryView`

## 4. L3 · 12 个纯粹单一职责业务功能包接口（12 包 · 36 份契约）
- [`packages/LunarBreezeAuth/`](./packages/LunarBreezeAuth/) | [`packages/LunarBreezeOrg/`](./packages/LunarBreezeOrg/) | [`packages/LunarBreezeSettings/`](./packages/LunarBreezeSettings/) | [`packages/LunarBreezeWorkspace/`](./packages/LunarBreezeWorkspace/)
- [`packages/LunarBreezeMessaging/`](./packages/LunarBreezeMessaging/) | [`packages/LunarBreezeApproval/`](./packages/LunarBreezeApproval/) | [`packages/LunarBreezeBitable/`](./packages/LunarBreezeBitable/) | [`packages/LunarBreezeWiki/`](./packages/LunarBreezeWiki/)
- [`packages/LunarBreezeDrive/`](./packages/LunarBreezeDrive/) | [`packages/LunarBreezeAttendance/`](./packages/LunarBreezeAttendance/) | [`packages/LunarBreezeCalendar/`](./packages/LunarBreezeCalendar/) | [`packages/LunarBreezeCRM/`](./packages/LunarBreezeCRM/)
