# 00 · 全套 20 个独立 Package 接口规范导出总索引

> **目录性质**：本目录（`<PLAN_REPO_ROOT>/LunarBreezeWorkInterfaces/`）是从 `LunarBreezeWorkClient` 单独导出的权威接口契约副本，并承载前后端线级通信契约 [`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./01-CLIENT-SERVER-WIRE-API-CONTRACT.md) 与全栈 51 阶段原子串行研发路线图 [`02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`](./02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md)，供服务端架构设计与跨平台工程（Linux/Windows/Android）直接查阅。  
> **双端同源提示**：其中 **L0 层 3 个独立包（`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`）** 由客户端与 `LunarBreezeServer` 服务端 **100% 同源共享**（全栈第 01~07 阶段分 7 个子阶段率先焊死）。

---

## 1. L0 · 双端同源核心接口（Client & Server 100% 共享 · 17 份契约 · 物理路径 `/Xcode/LunarBreezePackages/Shared/`）
- [`packages/LunarBreezeCrypto/`](./packages/LunarBreezeCrypto/) — `SecureBuffer`（`Atomic` 读者计数 + `Mutex` 串行化 `0<->1` `mprotect` + `64B` Slab Arena）、`PrekeyShieldPage`、`SecureKeyedBufferBatch`、`CompressedSecurePayload`、`X25519 + ML-KEM-1024`、`HKDF-SHA384` 子密钥 AEAD、L2 三流独立 `2048` 位滑窗信封、`.lbvault` 流式容器（`"LBVE-META-V1"` 独立 HKDF + `29B` 物理块 AAD 解耦版本号 + 定长 `<= 32KB` 偏移表）、`256B/1024B` ISO/IEC 7816-4 分桶填充、`2B` 密钥指示符与 4/8 槽位洗牌（`K_max = 2`，支持 `<= 8` 台设备）、`Argon2id` 7-Emoji SAS、1v1 每设备自生单向发送链（`computeBlindedChainID` + 异或掩码序号）、完整 `48B` 盐化 `SHA-384` 撤回承诺、`EpochBlindTicketCrypto`、`1 - u^N` 统计掩蔽轮换，以及**锁页 `SecureZstd` 实时/透明压缩与密文域外层 `zstd --ultra` 冷备归档管线**
- [`packages/LunarBreezeModels/`](./packages/LunarBreezeModels/) — `AppRoute`、`APIResponseEnvelope`、`DurationSeconds`、全量细分 `DomainErrorCode`（含 `LB-DMA-ERR-101..401`、双 `409`、`503`）、10 权限 + 4 级 `DataScope` `RBACPolicyEvaluator`、**全栈 100% 跨网 `Codable & Sendable` DTO（43 表 + 补齐 11 核心 DTO + 全字段签名 `SealedInnerMessageEnvelope` + `AttachmentCapabilityEmbed` + `CellRecalcDeltaBatch` + `DrivePullRequestDTO`）**
- [`packages/LunarBreezeEngines/`](./packages/LunarBreezeEngines/) — `18` 位 `HALF_UP` 定点 + 表时区 + DAG 判环的 22 函数 `FormulaEvaluating`、`WikiDocumentConverting`（含基于 `WikiBlock.id` 的块级合并）、`SpreadsheetCoding` (`MiniXLSX`)、以及**全程 `borrowing SecureBuffer` 的四类办公文档（`md / xlsx / docx / pptx`）纯内存零损坏三路合并与冲突提取核 `StructuredDocumentThreeWayMerging`**

## 2. L1 · 客户端安全保险箱与跨端无 UI 运行时接口（4 包 · 19 份契约 · `#if canImport` 支持 Linux `lbw`）
- [`packages/LunarBreezeVault/`](./packages/LunarBreezeVault/) — `DMAAndFullDiskEncryptionChecking`（双硬门禁）、`HardwareKeySealing`、`SynchronizableKeychainStoring`、`ColdBackupHybridSealing`（`ColdBackupHybridPublicKey` 单向增量冷备）、`VaultLifecycleControlling`（`nonisolated Mutex` `< 5ms` 抢占清零）
- [`packages/LunarBreezeStorage/`](./packages/LunarBreezeStorage/) — `ChatArchiveStoring`、`RuntimeCacheStoring`、`MemorySearchIndexing`、`EngineRuntimeCoordinating`、`ControlledFileExporting`（含 `exportBufferToDownloads`）、`SelectiveSyncTreeManaging`（`<= 2GiB/30min` 双向 `O_NOFOLLOW` 同加密卷热集检出、`baseVersion` 快照、无 UI 云盘 CAS 同步器、`zip/tar.gz` 锁页内存重打包与 `.7z` `<= 4MiB` 流式读头判冲转整版 PR）
- [`packages/LunarBreezeNetworking/`](./packages/LunarBreezeNetworking/) — `EncryptedTransporting`（`(connEpochNonce, streamKind, seq)`）、`FileChunkTransferring`（`X-LB-Capability` 流票据 + 历史 Base / PR 候选块下载）、`RealtimeEventStreaming`、`EncryptedCardDispatching`
- [`packages/LunarBreezeMediaVoice/`](./packages/LunarBreezeMediaVoice/) — `OnDeviceVoiceTranscribing`、`VoiceAudioCapturing`、`EncryptedMediaLoading`、`LiveAudioCallControlling`（Apple `AAC-ELD 320kbps` + 跨端免专利 `.opus48kFallback510k` 动态重协商，iOS NSE 硬禁挂载 SwiftData）

## 3. L2 · 视觉与安全渲染组件接口（1 包 · 5 份契约）
- [`packages/LunarBreezeDesignSystem/`](./packages/LunarBreezeDesignSystem/) — `FeatureModuleContract`、`RasterizeAndZeroizeTextView`（临时会话/凭据卡强制即焚）+ `SecureCoreTextSurfaceView`（持久会话无 `String` 堆驻留）、`AutoExpiringClipboardControlling`、`ScreenCaptureShield`、`EncryptedImageView`/`VideoPlayerView`/`PDFMemoryView`（`CGDataProvider` 直绑 `SecureBuffer`）

## 4. L3 · 12 个纯粹单一职责业务功能包接口（12 包 · 37 份契约）
- [`packages/LunarBreezeAuth/`](./packages/LunarBreezeAuth/) | [`packages/LunarBreezeOrg/`](./packages/LunarBreezeOrg/) | [`packages/LunarBreezeSettings/`](./packages/LunarBreezeSettings/) | [`packages/LunarBreezeWorkspace/`](./packages/LunarBreezeWorkspace/)
- [`packages/LunarBreezeMessaging/`](./packages/LunarBreezeMessaging/) | [`packages/LunarBreezeApproval/`](./packages/LunarBreezeApproval/) | [`packages/LunarBreezeBitable/`](./packages/LunarBreezeBitable/) | [`packages/LunarBreezeWiki/`](./packages/LunarBreezeWiki/)
- [`packages/LunarBreezeDrive/`](./packages/LunarBreezeDrive/) | [`packages/LunarBreezeAttendance/`](./packages/LunarBreezeAttendance/) | [`packages/LunarBreezeCalendar/`](./packages/LunarBreezeCalendar/) | [`packages/LunarBreezeCRM/`](./packages/LunarBreezeCRM/)
