# 02 · 全栈原子级 51 阶段串行焊死执行总规划（Full-Stack Staged Execution Roadmap）

> **设计动机与核心铁律**：
> 1. **极小爆炸半径 · 逐模块焊死**：将原粗粒度 5 阶段彻底拆细拉长为 **第 01 阶段 ~ 第 51 阶段** 共 **51 个原子级串行执行阶段**。重型底层 Package 按职责拆分为 2~3 个子阶段；业务域严格执行 **「先写 1 个服务端 S3 Package 并真机/双模测通焊死 -> 下一阶段再写对应 1 个客户端 L3 Package 对接真实后端」**，单阶段绝不同时跨端修改端云两套逻辑。
> 2. **严守无环 DAG · 零假桩 TODO**：严格遵循 `L0 (01~07) -> S1/S2 (08~13) -> L1/L2 (14~21) -> Auth/Org/Settings (22~27) -> Messaging/NSE/CLI (28~31) -> Drive (32~34) -> Wiki (35~36) -> Attendance (37~38) -> Calendar (39~40) -> Bitable (41~42) -> Approval (43~44) -> CRM (45~46) -> Workspace (47~48) -> Cross-Shells (49~50) -> 生产混沌终验 (51)`。确保云盘先于 Wiki/审批/多维表，考勤与多维表先于审批同会话联动，全部 5 类 L4 与 L3 资产域先于工作台与联邦搜索。
> 3. **未 100% 实测放行严禁进入下一阶段**：每个阶段必须通过本专册列出的硬核实测门禁（含编译零警告、退出码 `0`、用例数 `> 0` 与对抗探针），方可提交并开启下一阶段。
> 4. **双端配套导航**：[客户端路线图与工程准入单](../LunarBreezeWorkClient/06-CLIENT-ROADMAP-AND-VERIFICATION.md) | [服务端路线图与红队门禁](../LunarBreezeWorkServer/04-SERVER-ROADMAP-AND-VERIFICATION.md) | [跨端通信总契约与 CB-01~CB-10](./01-CLIENT-SERVER-WIRE-API-CONTRACT.md)

---

## 全栈 51 阶段总览导航矩阵

| 阶段区间 | 层次与模块 | 阶段数 | 核心交付摘要 |
| :---: | :--- | :---: | :--- |
| **第 01 ~ 07 阶段** | **L0 跨端同源共享核**（`Crypto` 3阶 + `Models` 2阶 + `Engines` 2阶） | 7 阶段 | `SecureBuffer` Slab 锁页、PQ-Hybrid、`.lbvault` `29B` AAD、锁页 `zstd`、全栈 DTO、22 函数 `18` 位公式、`MiniXLSX` 与四类文档三路合并 |
| **第 08 ~ 13 阶段** | **服务端 S1 & S2 底座**（`Persistence` + `CryptoGateway` 2阶 + `OutboundGuard` + `BlindPush` + `SFrameMedia`） | 6 阶段 | 43+2 表双模迁移、`HLCInt64`、TPM+哨兵双机锚点、L2 三轨网关、双级 NAT 限流、SSRF/SMTP、档位 A 盲槽与 SFrame 双栈盲转发 |
| **第 14 ~ 21 阶段** | **客户端 L1 & L2 底座**（`Vault` 2阶 + `Storage` 2阶 + `Networking` + `MediaVoice` + `DesignSystem` 2阶） | 8 阶段 | 第 0 步反 DMA+FDE 双门禁、SEP/TPM、24 词冷备、`<5ms` 护盾页零化、双密文库、`mlock` 索引、双活 IPC、受管热集、SPKI 钉扎、离线 STT 与安全渲染 |
| **第 22 ~ 31 阶段** | **身份认证、组织、企业设置、IM/NSE 与 `lbw` CLI** | 10 阶段 | `ServerAuth`+最小服务端壳 -> `LunarBreezeAuth`+最小客户端壳 -> `ServerOrg` -> `LunarBreezeOrg` -> `ServerSettings` -> `LunarBreezeSettings` -> `ServerMessaging` -> `LunarBreezeMessaging`(2阶)+iOS NSE -> `lbw` CLI |
| **第 32 ~ 48 阶段** | **云盘、协同 Wiki、考勤、日程、多维表、审批、CRM 与工作台** | 17 阶段 | `ServerDrive` -> `LunarBreezeDrive`(2阶) -> `ServerWiki` -> `LunarBreezeWiki` -> `ServerAttendance` -> `LunarBreezeAttendance` -> `ServerCalendar` -> `LunarBreezeCalendar` -> `ServerBitable` -> `LunarBreezeBitable` -> `ServerApproval` -> `LunarBreezeApproval` -> `ServerCRM` -> `LunarBreezeCRM` -> `ServerWorkspace` -> `LunarBreezeWorkspace` |
| **第 49 ~ 51 阶段** | **跨端外壳矩阵与生产混沌终验** | 3 阶段 | `/form/:id` + Win/Linux `DesktopShell` -> `AndroidShell` -> 全 7 端 × `noble-slim` 双机锚点生产混沌与 RAM Dump 终极验收 |

---

## 第一部分 · L0 跨端同源共享核（第 01 ~ 07 阶段）

### 第 01 阶段：`LunarBreezeCrypto`（子阶 1/3 · 安全物理内存锁页池与后量子 KEM）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Shared/LunarBreezeCrypto/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、默认 `nonisolated`、开启 `MemberImportVisibility`；Linux 条件依赖 `apple/swift-crypto` 含 `CCryptoBoringSSL`；包内预登记 BSD-3-Clause `Czstd` C Target，硬禁 Apple `Compression`/`SwiftUI`/`Security`）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeCrypto/00-Package-Manifest.md)、[`01-MemorySafety-Contract.md`](./packages/LunarBreezeCrypto/01-MemorySafety-Contract.md)、[`02-PostQuantumKEM-Contract.md`](./packages/LunarBreezeCrypto/02-PostQuantumKEM-Contract.md)
   - `Sources/LunarBreezeCrypto/MemorySafety/`：`CryptoError.swift`、`MemoryZeroizer.swift`、`LockedSlabArena.swift`、`SecureBuffer.swift`、`SecureKeyedBufferBatch.swift`、`PrekeyShieldPage.swift`、`ProcessDumpGuard.swift`
   - `Sources/LunarBreezeCrypto/PostQuantumKEM/`：`HybridKEMPublicKey.swift`、`HybridKEMKeyPair.swift`、`HybridKEMCombiner.swift`、`HybridKEMEngine.swift`、`LinuxMLKEMBridge.swift`
3. **核心功能与密码学/状态机要点**：
   - `SecureBuffer`（`~Copyable`）：`<= 256B` 走 `16KB` 切分 `64B` Canary 掩码 `LockedSlabArena`；`> 256B` 走匿名 `mmap + mlock` + 前后 `PROT_NONE` 哨兵页 + `Atomic<Int>` 读者计数配合 `Synchronization.Mutex` 串行化 `0<->1` `mprotect` 边界；
   - `SecureKeyedBufferBatch<Key>` 线性非拷贝批容器；`16KB PrekeyShieldPage`（`nonisolated Mutex` `< 5ms` 同步抢占清零）；`MemoryZeroizer`（Darwin `memset_s` / Linux `explicit_bzero`）；`ProcessDumpGuard`（`PT_DENY_ATTACH` / `PR_SET_DUMPABLE=0` + `MADV_DONTDUMP`）；
   - `X25519(32B) + ML-KEM-1024(1568B/1568B) + HKDF-SHA384("LB-PQ-HYBRID-V1")` 抗降级混合 KEM（Apple `CryptoKit` vs Linux `CCryptoBoringSSL`，严禁 GPU/NPU/查表法）。
4. **前置已焊死阶段**：无（全栈 DAG 起点）。
5. **本阶段「不出问题」硬核放行实测标准**：
   - macOS 与 Linux `swift:6.4-noble` 容器均通过 `swift test --filter MemorySafety|PostQuantumKEM`（零警告、退出码 `0`、用例数 `> 0`）；
   - Apple `CryptoKit` 与 Linux `CCryptoBoringSSL` 跨栈 KEM 封装/解封 KAT 向量 100% 比特互通；
   - 64 并发线程高频交替 `withUnsafeReadableBytes` 与 `zeroizeNow` 压力测试 `0 SIGSEGV`、`0` Canary 破坏。

### 第 02 阶段：`LunarBreezeCrypto`（子阶 2/3 · 对称 AEAD 三轨信封与 `.lbvault` 流式容器）
1. **所属仓库与新建 Package 申请**：沿用已建 `LunarBreezePackages/Shared/LunarBreezeCrypto/` 增量编码（无新 Package 申请）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`03-SymmetricAEADAndEnvelope-Contract.md`](./packages/LunarBreezeCrypto/03-SymmetricAEADAndEnvelope-Contract.md)、[`04-LBVaultContainer-Contract.md`](./packages/LunarBreezeCrypto/04-LBVaultContainer-Contract.md)
   - `Sources/LunarBreezeCrypto/SymmetricAEAD/` & `MessageE2EE/`：`CryptoCipherSuite.swift`、`SubkeyDeriver.swift`、`SubkeyAEADCipher.swift`、`L2ZeroRTTEnvelope.swift`、`L2SessionEnvelope.swift`、`ConversationEpochEnvelope.swift`、`MessageKeyDeriver.swift`
   - `Sources/LunarBreezeCrypto/VaultContainer/`：`VaultMetaDescriptor.swift`、`LBVaultHeader.swift`、`LBVaultChunkNonce.swift`、`LBVaultStreamWriter.swift`、`LBVaultStreamReader.swift`
3. **核心功能与密码学/状态机要点**：
   - 硬件 `AES-256-GCM (0x01)` / `ChaCha20-Poly1305 (0x02)` + `32B Salt` HKDF-SHA384；L2 0-RTT 首包信封与已登录双向 `(sid, connEpochNonce, streamKind, seq)` 信封；L3 `1.65KB` 会话/空间/单向冷备纪元信封；
   - `.lbvault` 容器：`39B` `"LBVE"` 头 + `UInt32BE(metaCipherAndTagLen)` + 独立 `"LBVE-META-V1"` HKDF Key/Nonce + `55B` Meta AAD + 定长 `totalChunks * 8B UInt64BE` `ChunkOffsetTable`（`<= 32KB`）；数据块 `UInt32BE(chunkCipherAndTagLen) + Ciphertext + 16B Tag` + `29B` 物理块 AAD（`storageBlobUUID || plainChunkLen || chunkIndex || flags`，解耦逻辑版本号）+ `O(1)` Range 随机定位流式读写（内存 `< 16MB`）。
4. **前置已焊死阶段**：第 01 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `0B` 空文件、单块、跨 `4MB` 多块及 `Range` 随机读取在 Darwin/Linux 双向互解比特一致；
   - 篡改 Meta AAD、`29B` 块 AAD 任意 1 bit 或交换块序 100% 抛出 `.authenticationTagMismatch`；验证 `"LBVE-META-V1"` 与 `chunkIndex = 0` Nonce 零复用。

### 第 03 阶段：`LunarBreezeCrypto`（子阶 3/3 · 抗元数据侧信道、1v1 单向子链、盲票与锁页 `zstd` 压缩管线）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Shared/LunarBreezeCrypto/` 封包（挂载免 GPL BSD-3-Clause `Czstd` C Target）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift` + `Czstd`）**：
   - 契约：[`05-MetadataPrivacyAndRatchet-Contract.md`](./packages/LunarBreezeCrypto/05-MetadataPrivacyAndRatchet-Contract.md)、[`06-SecureCompressionPipeline-Contract.md`](./packages/LunarBreezeCrypto/06-SecureCompressionPipeline-Contract.md)
   - `Sources/LunarBreezeCrypto/MetadataPrivacy/`：`DeterministicBucketPadder.swift`、`EncryptedKeyIndicator.swift`、`Argon2idSASGenerator.swift`、`SymmetricChainRatchet.swift`、`BlindedSenderChainIndicator.swift`、`MaskedRotationSchedule.swift`、`EpochBlindTicketCrypto.swift`
   - `Sources/LunarBreezeCrypto/Compression/`：`CompressionProfile.swift`、`CompressedSecurePayload.swift`、`SecureZstdCodec.swift`、`TransparentMimeWhitelist.swift`、`ColdCipherArchivePacker.swift`
3. **核心功能与密码学/状态机要点**：
   - ISO/IEC 7816-4 `256B/1024B` 常数时间填充；`2B` `ki` + `4/8` 槽位诱饵补齐洗牌（`K_max = 2`）；`Argon2id(16MiB, ops=2)` 7-Emoji SAS；
   - 1v1 每设备自生单向子链（`SymmetricChainRatchet` + NSE 只读 `peek` + `2B blindedChainID` + 异或掩码序号）；`1 - u^N` 统计掩蔽轮换；`EpochBlindTicketCrypto`（栈内临时 Ed25519 私钥 `defer` 抹除）；
   - `CompressedSecurePayload`（`~Copyable`）与 `ZSTD_customMem` 绑定 `SecureBuffer` 锁页分配器（`<= 128KB` 窗口）、解压炸弹硬配额及管理员密文域外层 `zstd --ultra` 冷备归档（内存 `0` 明文字典）。
4. **前置已焊死阶段**：第 01~02 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `LunarBreezeCrypto` 全部 36 份 `.swift` 源文件在 macOS + Linux `swift test` 100% 全绿、零警告；
   - 构造 `100:1` 恶意压缩炸弹 100% 触发 `.decompressionLimitExceeded` 熔断；`ColdCipherArchivePacker` 验证高熵密文块直通零解压且 0 明文字典分配。

### 第 04 阶段：`LunarBreezeModels`（子阶 1/2 · 路由错误、强量纲秒数与身份组织 RBAC DTO）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Shared/LunarBreezeModels/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`、依赖 `LunarBreezeCrypto`）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeModels/00-Package-Manifest.md)、[`01-RoutingAndError-Contract.md`](./packages/LunarBreezeModels/01-RoutingAndError-Contract.md)、[`02-IdentityOrgRBAC-Contract.md`](./packages/LunarBreezeModels/02-IdentityOrgRBAC-Contract.md)
   - `Sources/LunarBreezeModels/PublicInterfaces/`：`AppRoute.swift`、`DurationSeconds.swift`、`APIResponseEnvelope.swift`、`DomainErrorCode.swift`
   - `Sources/LunarBreezeModels/AuthAndOrg/`：`RBACPermission.swift`、`RoleDTO.swift`、`DepartmentDTO.swift`、`UserDTO.swift`、`PasskeyDTO.swift`、`DeviceDTO.swift`、`PairingSessionDTO.swift`、`BlindPushSlotDTO.swift`
3. **核心功能与密码学/状态机要点**：
   - 覆盖 12 业务包的 `AppRoute`（含 `.messagingDirectWithUser`）；强量纲 `DurationSeconds`；`APIResponseEnvelope`（兼容 `63-bit HLC Int64` JSON 整数与数字字符串双解）；`DomainErrorCode`（含 `LB-DMA-ERR-101..401`、双 `409`、`503`）；
   - 10 权限 × 4 级 `DataScope` + `RBACPolicyEvaluator` 防提权纯函数；`IssuedSessionBootstrapDTO`、`PairingInitRequestDTO`、`ParsedPairingQR`（`lbpair://v1?code=&th=`）、`DeviceCertificateKeyUsage.systemBotOnly`、`ColdBackupHybridPublicKey`。
4. **前置已焊死阶段**：第 01~03 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `> 2^53 - 1` `63-bit HLC Int64` 整数/字符串双格式 `Codable` 往返零精度丢失；`RBACPolicyEvaluator` 防提权全排列单测全绿。

### 第 05 阶段：`LunarBreezeModels`（子阶 2/2 · 全栈业务域跨网 `Codable & Sendable` DTO 封口）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Shared/LunarBreezeModels/` 完成封包（全栈 100% 跨网 `Codable` DTO 唯一归口）。
2. **本阶段精确对应的契约与未来源码清单（31 份 `.swift`）**：
   - 契约：[`03-MessagingApprovalBitable-Contract.md`](./packages/LunarBreezeModels/03-MessagingApprovalBitable-Contract.md)、[`04-WikiDriveAttendanceCRM-Contract.md`](./packages/LunarBreezeModels/04-WikiDriveAttendanceCRM-Contract.md)
   - `Sources/LunarBreezeModels/Messaging/`、`Approval/`、`Bitable/`：`ConversationDTO.swift`、`EncryptedMessageSlice.swift`、`SealedInnerMessageEnvelope.swift`、`AttachmentCapabilityEmbed.swift`、`VoiceMessagePayload.swift`、`CallSignalPayload.swift`、`ApprovalTemplateDTO.swift`、`ApprovalInstanceDTO.swift`、`ApprovalTaskDTO.swift`、`ApprovalFlowNode.swift`、`BitableAppDTO.swift`、`BitableFieldSchema.swift`、`BitableViewDTO.swift`、`BitableRecordDTO.swift`、`BitableAutomationDTO.swift`、`CellRecalcDeltaBatch.swift`
   - `Sources/LunarBreezeModels/Collaboration/`：`WikiSpaceDTO.swift`、`WikiBlock.swift`、`WikiDocDTO.swift`、`WikiConflictPayloadDTO.swift`、`DriveFileDTO.swift`、`DriveFileVersionDTO.swift`、`DriveShareLinkDTO.swift`、`DriveChunkStateDTO.swift`、`DrivePullRequestDTO.swift`、`AttendanceDTO.swift`、`CalendarEventDTO.swift`、`TodoItemDTO.swift`、`CRMContactDTO.swift`、`BrandSettingsDTO.swift`、`AuditLogDTO.swift`
3. **核心功能与密码学/状态机要点**：
   - `SealedInnerMessageEnvelope` 规范化签名 Transcript（含 `senderBlindPushTicket`）、`AttachmentCapabilityEmbed`（`imObjectProofHMAC`）、`RealtimeVoiceCodecProfile.opus48kFallback510k`、`AddSignPosition`/`RejectStrategy`、`CellRecalcDeltaBatch`、`WikiDocDTO.version: Int64`、`DrivePullRequestDTO`、`AttendanceMonthlySummaryItemDTO`、`CreateCalendarEventInput`、`CRMDuplicateCheckResultDTO`、`OpticalAccentPreset`、`IntegrationSlotsDTO`、`TemporaryChatEnterprisePolicy`、`ColdBackupImportReceipt`。
4. **前置已焊死阶段**：第 04 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `LunarBreezeModels` 全量 43 份源文件在 Darwin + Linux 下 `swift test` 100% 全绿、零警告；全量 DTO 编解码与 `SealedInnerMessageEnvelope` Transcript 字段闭合性单测通过。

### 第 06 阶段：`LunarBreezeEngines`（子阶 1/2 · `18` 位 `HALF_UP` 22 函数公式引擎与 `MiniXLSX` 编解码器）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Shared/LunarBreezeEngines/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`、依赖 `LunarBreezeCrypto` + `LunarBreezeModels`，Linux 分支挂载 SystemLibrary Target `CZlib`）。
2. **本阶段精确对应的契约与未来源码清单（13 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeEngines/00-Package-Manifest.md)、[`01-FormulaEngine-Contract.md`](./packages/LunarBreezeEngines/01-FormulaEngine-Contract.md)、[`03-MiniXLSXCodec-Contract.md`](./packages/LunarBreezeEngines/03-MiniXLSXCodec-Contract.md)
   - `Sources/LunarBreezeEngines/Formula/`：`FormulaToken.swift`、`FormulaLexer.swift`、`FormulaASTNode.swift`、`FormulaParser.swift`、`FixedScale18Decimal.swift`、`FormulaDependencyDAG.swift`、`FormulaBuiltinFunctions.swift`、`FormulaEvaluator.swift`
   - `Sources/LunarBreezeEngines/MiniXLSX/`：`OOXMLSharedStrings.swift`、`OOXMLSheetReader.swift`、`OOXMLSheetWriter.swift`、`CSVTableCodec.swift`、`MiniXLSXCodec.swift`
3. **核心功能与密码学/状态机要点**：
   - 递归下降 AST（深度硬限 `32`）、跨 Darwin/Linux 比特一致 `18` 位小数定点 `HALF_UP`、表级 `timeZoneIdentifier`、DAG 拓扑排序防循环引用、22 函数求值与级联脏格增量；
   - 纯内存 `SecureBuffer` 读写 `.xlsx/.csv`（防 XXE、防 Zip Bomb、防 Excel `=+-@` 公式注入单引号转义）。
4. **前置已焊死阶段**：第 01~05 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 22 函数 × 边界（`A->B->A` 判环、深度 `33` 拒绝、跨零点/夏令时、18 位精度舍入）在 macOS 与 Linux 100% 比特一致通过；
   - XXE / Zip Bomb / 公式注入探针 100% 拦截或安全转义。

### 第 07 阶段：`LunarBreezeEngines`（子阶 2/2 · Wiki 块转换合并器与四类办公文档纯内存三路合并核）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Shared/LunarBreezeEngines/` 完成封包。
2. **本阶段精确对应的契约与未来源码清单（11 份 `.swift`）**：
   - 契约：[`02-WikiBlockConverter-Contract.md`](./packages/LunarBreezeEngines/02-WikiBlockConverter-Contract.md)、[`04-StructuredThreeWayMerge-Contract.md`](./packages/LunarBreezeEngines/04-StructuredThreeWayMerge-Contract.md)
   - `Sources/LunarBreezeEngines/WikiConverter/`：`WikiBlockToMarkdown.swift`、`MarkdownToWikiBlock.swift`、`WikiBlockToHTML.swift`、`HTMLSanitizerRules.swift`、`WikiBlockThreeWayMerger.swift`、`WikiTOCExtractor.swift`
   - `Sources/LunarBreezeEngines/ThreeWayMerge/`：`TextDiff3Merger.swift`、`XLSXCellThreeWayMerger.swift`、`DOCXParagraphThreeWayMerger.swift`、`PPTXSlidePageThreeWayMerger.swift`、`StructuredDocumentMerger.swift`
3. **核心功能与密码学/状态机要点**：
   - `WikiBlock <-> Markdown / XSS 净化 HTML`、`WikiBlock.id` 块级三路合并与 TOC 提取；
   - 全程 `borrowing SecureBuffer` 的四类办公文档（`md/txt/csv/json`、`xlsx` 单元格与公式偏移保护、`docx` `w14:paraId` + `<w:tbl>`、`pptx` 单页 `slideN.xml` 与 `presentation.xml`）纯内存零损坏三路合并；工作集 `>= 20 MiB` 或真冲突产出 `[DriveConflictItemDTO]` 路由 Mode ② 整版 PR。
4. **前置已焊死阶段**：第 06 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - L0 全部 3 包在 macOS 与 Linux `swift test` 100% 全绿；`.md/.xlsx/.docx/.pptx` 并发改不同块/页/格无冲突 100% 静默合入且文件校验合法；同单元格/段落/公式偏移与 `>= 20 MiB` 阈准确产出冲突项转 PR。

---

## 第二部分 · 服务端 S1 & S2 安全底座与核心通信层（第 08 ~ 13 阶段）

### 第 08 阶段：`ServerPersistence`（43+2 表双模迁移、`HLCInt64` 发号、双模 `rowWriteLockClause` 与 Redis 总线）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerPersistence/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`sql-kit`、`postgres-nio`、`sqlite-nio`、`RediStack`、`swift-service-lifecycle`；零 `vapor/fluent` / `URLSession`）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerPersistence/00-Package-Manifest.md)、[`01-DatabaseMigrationsAndPool-Contract.md`](../LunarBreezeWorkServer/packages/ServerPersistence/01-DatabaseMigrationsAndPool-Contract.md)、[`02-ClusterEventBusAndReplayStore-Contract.md`](../LunarBreezeWorkServer/packages/ServerPersistence/02-ClusterEventBusAndReplayStore-Contract.md)
   - `Sources/ServerPersistence/Database/` & `Migrations/`：`PersistenceError.swift`、`DatabaseModeConfig.swift`、`DBSchemaConstants.swift`、`HLCInt64IDGenerator.swift`、`SQLKitMigrationRunner.swift`、`TypedSQLTransactionExecutor.swift`、`TransactionalOutboxStore.swift`
   - `Sources/ServerPersistence/ClusterBus/`：`ClusterRealtimeEvent.swift`、`IsolatedZeroRTTDedupStore.swift`、`SlidingWindowAndCooldownStore.swift`、`RedisClusterCoordinator.swift`、`InMemoryStandaloneCoordinator.swift`
3. **核心功能与密码学/状态机要点**：
   - 系统表 `_lb_schema_migrations` + `_lb_transactional_outbox`（`PENDING_BOT_CERT` 挂起与指数退避重试）+ **43 张业务表** DDL（含表 `09/16/42` `INT` 无损扩容 `UInt16`、表 `08/32/33/36/42/43` 最新列约束）；
   - `DBSchemaConstants` 同源绑定 `SQLQueryString` 与 L4 AAD；`HLCInt64IDGenerator` 免查库生成正数 `63-bit Int64`；`TypedSQLTransactionExecutor` 仅接受 `SQLQueryString` + 双模 `rowWriteLockClause`；隔离 0-RTT `reqId` 去重池、`2048` 位滑窗位图与 `3s` 盲槽冷却锁。
4. **前置已焊死阶段**：第 01~05 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - SQLite WAL 与 PostgreSQL 16 双模完整执行 43+2 表迁移 DDL、`HLCInt64` 并发生成 `100,000` 主键零碰撞；双模 `rowWriteLockClause` 并发读写 0 死锁、0 方言报错；2048 位滑窗与隔离 0-RTT Redis 配额压测全绿。

### 第 09 阶段：`ServerCryptoGateway`（子阶 1/2 · L4 `4-Pro` 双机锚点、`TPM2_Quote` Shamir 解封、异机换锚与列加密）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerCryptoGateway/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`hummingbird`、`swift-service-lifecycle`、`async-http-client`；Linux 分支挂载 `CTSS2` SystemLibrary Target）。
2. **本阶段精确对应的契约与未来源码清单（5 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerCryptoGateway/00-Package-Manifest.md)、[`02-L4ColumnEnvelopeCipher-Contract.md`](../LunarBreezeWorkServer/packages/ServerCryptoGateway/02-L4ColumnEnvelopeCipher-Contract.md)
   - `Sources/ServerCryptoGateway/L4ColumnCipher/`：`TPM2PolicyAuthorizeSealer.swift`、`TangBlindSentinelClient.swift`、`EphemeralUnsealCeremonyActor.swift`、`VaultKeyringEnvelopeStore.swift`、`L4ColumnEnvelopeCipher.swift`
3. **核心功能与密码学/状态机要点**：
   - `--env prod` 强制「`/dev/tpmrm0` `PCR 0,2,4,7,8,9` + `PCR 15 TPM2_PolicyAuthorize` 半片 ⊕ 钉死 JWK 指纹盲哨兵半片」+ `vault_keyring.envelope`（AAD 钉扎高管法定仲裁根公钥集）；
   - 缺一即退守 `SEALED` 态现生锁页 `EphemeralUnsealPQKeyPair` + `TPM2_Quote`，支持双高管分步签名 Shamir `2-of-3` 解封与主板损毁双签 `EK->AK` 换锚；`MasterKeyVaultActor` `SIGTERM < 5ms` 全清零；
   - L4 大 JSON 列 `CompressedSecurePayload`（`<= 128KB` 锁页 `zstd` -> `256B/1KB` 填充 -> `DBSchema` AAD 加密）。
4. **前置已焊死阶段**：第 01~05 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 模拟拔除盲哨兵强制退守 `SEALED` 返回合法 `TPM2_Quote` 与临时 PQ 公钥；双高管分步 Shamir 解锁成功，伪造 JWK 指纹或篡改 `vault_keyring.envelope` AAD 100% 拒绝；合法新签名 `PCR 15` `< 30ms` 自动恢复；`SIGTERM < 5ms` 清零验证通过。

### 第 10 阶段：`ServerCryptoGateway`（子阶 2/2 · 进程硬化、L2 三轨网关与双级 NAT 防爆破限流）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Server/ServerCryptoGateway/` 完成封包。
2. **本阶段精确对应的契约与未来源码清单（10 份 `.swift`）**：
   - 契约：[`01-L2ThreeTrackGateway-Contract.md`](../LunarBreezeWorkServer/packages/ServerCryptoGateway/01-L2ThreeTrackGateway-Contract.md)、[`03-RealIPAndRateLimiter-Contract.md`](../LunarBreezeWorkServer/packages/ServerCryptoGateway/03-RealIPAndRateLimiter-Contract.md)
   - `Sources/ServerCryptoGateway/L2Gateway/`：`ServerProcessHardener.swift`、`L2ZeroRTTWhitelistAndCodec.swift`、`L2SessionSlidingWindowVerifier.swift`、`StreamCapabilityTokenCodec.swift`、`L2VaultStreamHeaderFilter.swift`、`L2PQCryptoMiddleware.swift`
   - `Sources/ServerCryptoGateway/Perimeter/`：`TrustedProxyCIDRSet.swift`、`RealIPGuardMiddleware.swift`、`CoarseIPRateLimitMiddleware.swift`、`FineTargetRateLimiter.swift`
3. **核心功能与密码学/状态机要点**：
   - `PR_SET_DUMPABLE=0`、`RLIMIT_CORE=0` 与 SEV-SNP/TDX 探测；TLS 1.3 免 L2 封装 3 白名单 & 0-RTT 白名单（仅 `/api/auth/passkey/assertion/*`，不含 `/credentials*`）；轨道二 `(sid, connEpochNonce, streamKind, seq)` `2048` 滑窗；轨道三短期 `X-LB-Capability` 与 `K_im_obj_proof` `objectProofHMAC` 流头校验；
   - `RealIPGuard(127.0.0.1 & 172.29.0.0/24)` -> 解密前粗粒度 IP 漏斗 -> 解密后 `(RealIP, targetKey)` 细粒度限流（`300s/5次锁180s`）。
4. **前置已焊死阶段**：第 08~09 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 非可信源 IP 伪造 `X-Forwarded-For` 100% 忽略；同 NAT 下单人输错 5 次仅锁定该目标账号，同公司同事 0 连坐；0-RTT/轨道二 `reqId`/`seq` 重放 100% 拦截；`X-LB-Capability` 拼入 URL Query 100% 拒绝。

### 第 11 阶段：`ServerOutboundGuard`（SSRF + SNI 钉死 IP 直连 Webhook 与防头注入 SMTP）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerOutboundGuard/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`async-http-client`、`NIOPosix`、`NIOSSL`）。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerOutboundGuard/00-Package-Manifest.md)、[`01-SSRFGuardAndWebhookSigner-Contract.md`](../LunarBreezeWorkServer/packages/ServerOutboundGuard/01-SSRFGuardAndWebhookSigner-Contract.md)、[`02-ControlledSMTPClient-Contract.md`](../LunarBreezeWorkServer/packages/ServerOutboundGuard/02-ControlledSMTPClient-Contract.md)
   - `Sources/ServerOutboundGuard/SSRFAndWebhook/`：`BlockedIPRangeClassifier.swift`、`SsrfGuardEndpointResolver.swift`、`PinnedIPHTTPExecutor.swift`、`SignedWebhookDispatcher.swift`
   - `Sources/ServerOutboundGuard/SMTP/`：`SMTPHeaderInjectionSanitizer.swift`、`SMTPConfiguration.swift`、`ControlledSMTPMailer.swift`
3. **核心功能与密码学/状态机要点**：
   - 拦截 IPv4/IPv6 私网/环回/CGNAT/云元数据/IPv4-mapped IPv6；**直接按已审 `verifiedIPAddress` 建 `NIOPosix` Socket + `NIOSSL` SNI & `Host` 回绑域名**（硬禁 `30x` 重定向）；`X-LB-Webhook-Signature` HMAC-SHA256；常数时间拦截 `\r`/`\n`/`\0` 防 SMTP 注入。
4. **前置已焊死阶段**：第 01~05 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 模拟 DNS Rebinding 攻击（先返公网后切内网 `169.254.169.254`/`127.0.0.1`）与 `302` 跳转内网 100% 拦截；含 `\r\nRCPT TO:` 注入测试 100% 拒发。

### 第 12 阶段：`ServerBlindPush`（档位 A 纪元盲票去重 `3s` 冷却、第 2 盲槽 L4 绑定与 NSE 自愈端点）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerBlindPush/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`async-http-client`）。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerBlindPush/00-Package-Manifest.md)、[`01-BlindPushSlotAndDispatcher-Contract.md`](../LunarBreezeWorkServer/packages/ServerBlindPush/01-BlindPushSlotAndDispatcher-Contract.md)
   - `Sources/ServerBlindPush/`：`BlindPushSlotRepository.swift`、`EpochBoundTicketVerifier.swift`、`SystemDedicatedSlotResolver.swift`、`PushPayloadSealer.swift`、`APNsAndFCMBlindDispatcher.swift`、`NSESelfHealingEnvelopeEndpoint.swift`、`HybridEphemeralRouteExtensionPoint.swift`
3. **核心功能与密码学/状态机要点**：
   - 第 11 表 `push_blind_subscription`（双轨 `slot_kind` 硬隔离、零 `user_id`）；单帧 `<= 512` 盲票按 `blindSlotID` 原地去重 + `boundConversationEpoch == currentEpoch` 校验 + `3s` 冷却（`NX PX 3000`）；第 08 表第 2 盲槽 `[L4 Enc]` 绑定；临时会话置 `ephemeral_desensitized_only = true`；iOS NSE 30s 自愈端点；预留 `HybridEphemeralRouteExtensionPoint`。
4. **前置已焊死阶段**：第 08~10 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 单包塞 10,000 张或重复盲票严格去重限额且 `3s` 内仅唤醒 1 次；推进 `epoch` 后旧盲票 100% 拒绝；跨轨复用 `slot_kind` 100% 拦截。

### 第 13 阶段：`ServerSFrameMedia`（`SwiftNIO` 单二进制双栈 SFrame 盲转发、双中继锚定与单机回退）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerSFrameMedia/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`）。
2. **本阶段精确对应的契约与未来源码清单（4 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerSFrameMedia/00-Package-Manifest.md)、[`01-SFrameBlindRelayAndTurnPool-Contract.md`](../LunarBreezeWorkServer/packages/ServerSFrameMedia/01-SFrameBlindRelayAndTurnPool-Contract.md)
   - `Sources/ServerSFrameMedia/`：`MediaRelayPoolSelector.swift`、`SFrameRoomCoordinatorActor.swift`、`SFrameDualStackBlindRelayServer.swift`、`DirectCandidateStripper.swift`
3. **核心功能与密码学/状态机要点**：
   - 房间级锚定 `forcedRandomTwoRelay`（`healthyDistinctNodes >= 2` 无放回双中继；`== 1` 时自动平滑回退单节点 `UDP + TLS 1.3 over TCP 443` 热备）；`DirectCandidateStripper` 强制剥离一切 `host/srflx` 直连 IP；跨端入会热重协商 `AAC-ELD 320kbps <-> .opus48kFallback510k`；支持 `--role media-relay`。
4. **前置已焊死阶段**：第 08~10 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 信令注入 `host/srflx` IP 100% 被剥离；2+ 节点按 `roomID` 稳定锚定主备中继，1 节点自动置 `isSingleNodeRelayFallback = true` 并通过 UDP/TCP-443 零拷贝 `1 -> N-1` 转发测试。

---

## 第三部分 · 客户端 L1 & L2 安全保险箱、存储、网络、媒体与安全渲染（第 14 ~ 21 阶段）

### 第 14 阶段：`LunarBreezeVault`（子阶 1/2 · 第 0 步反 DMA + OS 全盘加密双硬门禁与硬件密钥封装）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeVault/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`；Linux 分支挂载 `CTSS2` & `CLinuxKeyring`）。
2. **本阶段精确对应的契约与未来源码清单（10 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeVault/00-Package-Manifest.md)、[`01-StartupDMAGuard-Contract.md`](./packages/LunarBreezeVault/01-StartupDMAGuard-Contract.md)、[`02-HardwareKeySealing-Contract.md`](./packages/LunarBreezeVault/02-HardwareKeySealing-Contract.md)
   - `Sources/LunarBreezeVault/DMAGuard/`：`StartupSecurityBlockError.swift`、`DMAAndFullDiskEncryptionChecking.swift`、`AppleDARTAndFileVaultChecker.swift`、`LinuxIOMMUAndLUKSChecker.swift`、`StartupSecurityGate.swift`
   - `Sources/LunarBreezeVault/HardwareSeal/`：`VaultError.swift`、`HardwareKeySealing.swift`、`SecureEnclaveMLKEMSealer.swift`、`LinuxTPMKeyringSealer.swift`、`InMemoryTestKeySealer.swift`
3. **核心功能与密码学/状态机要点**：
   - 启动第 0 步双硬门禁（macOS DART/VT-d + 免 root FileVault；iOS 真机静态 DART + Data Protection；Linux `/sys/class/iommu` + `/proc/cmdline` + `CRYPT-LUKS*`，阻断码 `[LB-DMA-ERR-101..401]`）；Apple `SecureEnclave.MLKEM1024`（回退 `P256`）、Linux TPM 2.0/`keyctl` 与内存测试桩。
4. **前置已焊死阶段**：第 01~05 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 模拟关闭 FileVault/LUKS 或注入 `iommu=pt` 100% 触发精确 `LB-DMA-ERR-*` 错误码并阻断；`InMemoryTestKeySealer` / SEP 密钥包裹与解封往返单测全绿（零污染宿主真实芯片）。

### 第 15 阶段：`LunarBreezeVault`（子阶 2/2 · 24 词冷备钥匙串、扫码全密钥归档与 `< 5ms` 护盾页抢占零化）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Client/LunarBreezeVault/` 完成封包。
2. **本阶段精确对应的契约与未来源码清单（10 份 `.swift`）**：
   - 契约：[`03-KeychainAndRecovery24-Contract.md`](./packages/LunarBreezeVault/03-KeychainAndRecovery24-Contract.md)、[`04-VaultLifecycleZeroizer-Contract.md`](./packages/LunarBreezeVault/04-VaultLifecycleZeroizer-Contract.md)
   - `Sources/LunarBreezeVault/Keychain/` & `Recovery/`：`SynchronizableKeychainStoring.swift`、`DataProtectionKeychainStore.swift`、`InMemoryTestKeychainStore.swift`、`RecoveryMnemonic24Deriver.swift`、`IncrementalColdBackupSealer.swift`、`FullDomainKeyArchivePacker.swift`
   - `Sources/LunarBreezeVault/Lifecycle/`：`VaultLifecycleControlling.swift`、`PreemptiveShieldControlBlock.swift`、`VaultLifecycleController.swift`、`SleepAndLockObserver.swift`
3. **核心功能与密码学/状态机要点**：
   - `kSecUseDataProtectionKeychain` / Linux `libsecret+keyctl`；24 词确定性四把根密钥派生（含 `accountRecallMasterSeed`）即焚；`ColdBackupHybridPublicKey (1600B)` 单向增量冷备封装；扫码配对锁页 `zstd` + `pairingCanonicalTranscript` AAD `FullDomainKeyArchivePacker`；
   - `nonisolated Mutex` 托管 `16KB` 护盾页 `< 5ms` 抢占清零 + 递增 `currentGenerationToken`；显式分名 `withScopedUnshieldedVaultKey` / `withUnshieldedVaultKey`。
4. **前置已焊死阶段**：第 14 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 24 词派生与 `IncrementalColdBackupSealer` 追加/全丢机解封往返 100% 互通；触发锁屏/休眠 `< 5ms` 清零护盾页并递增世代号；100% 跑通 `InMemoryTestKeychainStore` 零宿主钥匙串污染。

### 第 16 阶段：`LunarBreezeStorage`（子阶 1/2 · SwiftData 双密文库/Linux SQLite、锁页检索索引与双活 IPC）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeStorage/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeVault`；Linux 分支挂载 `CSQLite3`）。
2. **本阶段精确对应的契约与未来源码清单（17 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeStorage/00-Package-Manifest.md)、[`01-DualEncryptedStore-Contract.md`](./packages/LunarBreezeStorage/01-DualEncryptedStore-Contract.md)、[`02-ProtectedMemoryIndex-Contract.md`](./packages/LunarBreezeStorage/02-ProtectedMemoryIndex-Contract.md)、[`03-RuntimeDualActiveIPC-Contract.md`](./packages/LunarBreezeStorage/03-RuntimeDualActiveIPC-Contract.md)
   - `Sources/LunarBreezeStorage/SwiftDataModels/`、`Containers/`、`Actors/`：`StorageError.swift`、`EncryptedChatThreadModel.swift`、`EncryptedMessageArchiveModel.swift`、`EncryptedPersonalDraftModel.swift`、`EncryptedRuntimeCacheModel.swift`、`ChatBackupContainerFactory.swift`、`RuntimeCacheContainerFactory.swift`、`ChatArchiveActor.swift`、`RuntimeCacheActor.swift`、`LinuxEncryptedSQLiteStore.swift`、`NSEPendingCiphertextQueue.swift`
   - `Sources/LunarBreezeStorage/Actors/`：`MemorySearchIndexing.swift`、`LockedPostingArena.swift`、`ProtectedMemorySearchIndex.swift`
   - `Sources/LunarBreezeStorage/IPCAndExport/`：`RuntimeCoordinating.swift`、`EngineRuntimeCoordinator.swift`、`UnixSocketIPCChannel.swift`
3. **核心功能与密码学/状态机要点**：
   - 互斥双容器（CloudKit 库禁用 `@Attribute(.unique)`；本地库分文件；`.appex` 阻断哨兵；Linux `PRAGMA secure_delete = ON`）+ `NSEPendingCiphertextQueue` `flock` 纯追加队列；
   - `LockedPostingArena` 仅驻留 `mlock` 内存页（禁 `FTS5`）且挂载 `VaultLifecycleControlling` `< 5ms` 零化；`EngineRuntimeCoordinator` UDS 同 UID `PEERCRED` 与 `< 300ms` 故障接管。
4. **前置已焊死阶段**：第 06~07 阶段、第 14~15 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `/private/tmp/LunarBreezeTests/<uuid>/` 下 `sqlite3`/Hex 盲检双 `.store` 0 明文；模拟 `.appex` 调用工厂 100% 阻断；`ProtectedMemorySearchIndex` 锁屏 `< 5ms` 归零；UDS 双进程接管 `< 300ms` 0 `SQLITE_BUSY`。

### 第 17 阶段：`LunarBreezeStorage`（子阶 2/2 · 世代号受控导出、受管热集与 `zip/tar.gz` 合并 + `.7z` 读头判冲）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Client/LunarBreezeStorage/` 完成封包。
2. **本阶段精确对应的契约与未来源码清单（8 份 `.swift`）**：
   - 契约：[`04-ControlledDownloadExporter-Contract.md`](./packages/LunarBreezeStorage/04-ControlledDownloadExporter-Contract.md)、[`05-SelectiveSyncTreeAndArchiveMerge-Contract.md`](./packages/LunarBreezeStorage/05-SelectiveSyncTreeAndArchiveMerge-Contract.md)
   - `Sources/LunarBreezeStorage/IPCAndExport/`：`FilenameSanitizer.swift`、`ControlledDownloadExporter.swift`
   - `Sources/LunarBreezeStorage/DriveSyncTree/`：`SameEncryptedVolumeGuard.swift`、`SelectiveSyncWorkspaceManager.swift`、`EncryptedBaseSnapshotStore.swift`、`ArchiveSubpathThreeWayMerger.swift`、`HeadlessDriveCASSyncEngine.swift`、`WorkspaceSecureShredder.swift`
3. **核心功能与密码学/状态机要点**：
   - 导出四道护栏（`~/Downloads`、穿越/Bidi/ANSI 清洗、`.` 前置 `_`、`currentGenerationToken` 复核 + `.part` 原子转正 + `0o644`）；
   - `O_NOFOLLOW + fstatfs` 同加密卷校验 + `<= 2GiB` LRU + `30min` 自动收拢 + 退登/`401` 毫秒 `unlink` + `PendingShredJournal`；`.zip/.tar.gz` 锁页纯内存重打包、`.7z` `<= 4MiB` 流式读头判冲转 PR；无 UI `HeadlessDriveCASSyncEngine`。
4. **前置已焊死阶段**：第 16 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 路径穿越/Bidi 文件名与导出中途锁屏跳变 `generationToken` 100% 清洗或粉碎 `.part`；软链逃逸至不同卷被 `SameEncryptedVolumeGuard` 100% 拦截；`.zip/.tar.gz` 无冲突重打包与 `.7z` 读头判冲单测全绿。

### 第 18 阶段：`LunarBreezeNetworking`（TLS 双 SPKI 钉扎、三轨传输、`X-LB-Capability` 断点续传与 `EncryptedCardDispatching`）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeNetworking/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`；Linux 条件依赖 `AsyncHTTPClient`）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeNetworking/00-Package-Manifest.md)、[`01-PinningAndRESTClient-Contract.md`](./packages/LunarBreezeNetworking/01-PinningAndRESTClient-Contract.md)、[`02-VaultChunkTransfer-Contract.md`](./packages/LunarBreezeNetworking/02-VaultChunkTransfer-Contract.md)、[`03-RealtimeAndSFrameSignaling-Contract.md`](./packages/LunarBreezeNetworking/03-RealtimeAndSFrameSignaling-Contract.md)
   - `Sources/LunarBreezeNetworking/Security/` & `HTTP/`：`NetworkError.swift`、`SPKIPinningVerifier.swift`、`ConnectionEpochSlidingWindow.swift`、`APIEndpoint.swift`、`EncryptedAPIClient.swift`、`CapabilityHeaderInjector.swift`、`LBVaultChunkUploader.swift`、`LBVaultChunkDownloader.swift`
   - `Sources/LunarBreezeNetworking/Realtime/`：`WebSocketSessionActor.swift`、`RealtimeReconnectPolicy.swift`、`SFrameSignalingChannel.swift`、`EncryptedCardDispatching.swift`
3. **核心功能与密码学/状态机要点**：
   - Apple `SecTrust` / Linux `NIOSSL` 主备双 SPKI 钉扎（硬禁 `http://`）；`16B connEpochNonce` 按 `L2StreamKind` 隔离单调 `seq` 与 `2048` 滑窗（断线重连即刷新 `connEpochNonce`）；短期 `X-LB-Capability` Header 注入与 `4MB` 流式分片/历史/PR/IM `objectProofHMAC` 下载；`EncryptedCardDispatching`。
4. **前置已焊死阶段**：第 10 阶段（服务端 L2 三轨协议联调）、第 14~15 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 对接第 10 阶段 `ServerCryptoGateway` 跑通 0-RTT、REST/WS 三流 `2048` 滑窗与双 `409` 分流测试；错误 SPKI 证书与 Query 混入 `capability` 100% 拒绝；`4MB` 分片断点续传全绿。

### 第 19 阶段：`LunarBreezeMediaVoice`（全端离线 STT、纯内存环形语音条与 SFrame 媒体核）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeMediaVoice/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、`nonisolated`、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`；Linux 分支挂载 BSD `Copus`、Apache-2.0 `CSherpaOnnx` 与 `Cixheaacd`，零 `libfdk-aac`）。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeMediaVoice/00-Package-Manifest.md)、[`01-OnDeviceSTT-Contract.md`](./packages/LunarBreezeMediaVoice/01-OnDeviceSTT-Contract.md)、[`02-InMemoryOpusAudio-Contract.md`](./packages/LunarBreezeMediaVoice/02-InMemoryOpusAudio-Contract.md)、[`03-LBVaultMediaAndSFrame-Contract.md`](./packages/LunarBreezeMediaVoice/03-LBVaultMediaAndSFrame-Contract.md)
   - `Sources/LunarBreezeMediaVoice/VoiceSTT/`：`VoiceError.swift`、`AppleSpeechAnalyzerTranscriber.swift`、`OfflineModelAssetManager.swift`、`LinuxOnnxTranscriberBridge.swift`
   - `Sources/LunarBreezeMediaVoice/AudioCapture/`：`InMemoryRingAudioBuffer.swift`、`AsyncVoiceNoteVaultRecorder.swift`、`InMemoryVoiceNotePlayer.swift`
   - `Sources/LunarBreezeMediaVoice/MediaLoader/` & `LiveCall/`：`LBVaultResourceLoaderDelegate.swift`、`InMemoryImageDecoder.swift`、`SFrameMediaCipher.swift`、`HeadphoneHiFiRouteDetector.swift`、`SFrameCallSessionActor.swift`
3. **核心功能与密码学/状态机要点**：
   - Apple `SpeechAnalyzer`（硬锁 `requiresOnDeviceRecognition = true`）与 Linux `SenseVoice-Small` INT8 纯离线 STT；纯内存环形录制（Apple `AAC-LC 256kbps` vs Linux Opus，经 `OggS`/`Cixheaacd` 纯内存双向互解）；`lbvault://` 资源加载；SFrame `AES-256-GCM` + 弱网双帧冗余 + Apple `AAC-ELD 320kbps` / 跨端 `.opus48kFallback510k` 热重协商 + `forcedRandomTwoRelay`。
4. **前置已焊死阶段**：第 13 阶段（服务端 SFrame 联调）、第 14~15 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 断网沙盒跑通离线 STT（0 网络出站、0 `/tmp` 音频临时文件）；Apple `AAC-LC` 与 Linux Opus 纯内存双向互解 100% 通过；对接第 13 阶段 `ServerSFrameMedia` 跑通动态编码热重协商。

### 第 20 阶段：`LunarBreezeDesignSystem`（子阶 1/2 · 光学令牌、模块入口协议、`< 0.5ms` 光栅化即焚与锁页 UTF-16 `CoreText` 防截屏）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeDesignSystem/`（**首次人工申请新建**：`MultiPlatform -> Library`、`Swift Testing`、`Create Git: ❌ 不勾选`、**开启 `.defaultIsolation(MainActor.self)`**、`MemberImportVisibility`；依赖 `LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeMediaVoice`；零跨网 `Codable` 定义）。
2. **本阶段精确对应的契约与未来源码清单（13 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeDesignSystem/00-Package-Manifest.md)、[`01-OpticalTokensAndModuleShell-Contract.md`](./packages/LunarBreezeDesignSystem/01-OpticalTokensAndModuleShell-Contract.md)、[`02-RasterizeAndZeroize-Contract.md`](./packages/LunarBreezeDesignSystem/02-RasterizeAndZeroize-Contract.md)、[`03-ScreenCaptureAndPrivacy-Contract.md`](./packages/LunarBreezeDesignSystem/03-ScreenCaptureAndPrivacy-Contract.md)
   - `Sources/LunarBreezeDesignSystem/Tokens/` & `Materials/`：`OpticalColorTokens.swift`、`TypographyScale.swift`、`SpacingMetrics.swift`、`LiquidGlassSurface.swift`、`AdaptiveSplitShell.swift`、`FeatureModuleContract.swift`
   - `Sources/LunarBreezeDesignSystem/SecurityRendering/`：`CoreTextBubbleRasterizer.swift`、`RasterizeAndZeroizeTextView.swift`、`SecureCoreTextSurfaceView.swift`、`AutoExpiringClipboard.swift`、`ScreenCaptureShield.swift`、`PrivacyBlurLockOverlay.swift`、`SpotlightRevealContainer.swift`
3. **核心功能与密码学/状态机要点**：
   - 6 套光学色板 + Liquid Glass + `FeatureModuleContract`；`CoreTextBubbleRasterizer` 锁页 UTF-16 + `CFStringCreateWithCharactersNoCopy(secureZeroizingCFAllocator)` 杜绝中文退化普通 `malloc` 堆（`< 0.5ms` 位图光栅化即焚）；`SecureCoreTextSurfaceView`（普通持久会话无 `String` 堆驻留 + `30s` 自动清剪贴板 + 锁屏 `< 5ms` 同步抹零）；`NSWindow.sharingType = .none` / 安全图层防截屏。
4. **前置已焊死阶段**：第 04~05 阶段、第 19 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 含生僻中文的 `SecureBuffer` 经 `CoreTextBubbleRasterizer` 与 `SecureCoreTextSurfaceView` 渲染后堆扫描 0 普通 `String`/`CFString` 拷贝；`< 0.5ms` 源字节归零与 `AutoExpiringClipboard` 30s 抹除单测全绿。

### 第 21 阶段：`LunarBreezeDesignSystem`（子阶 2/2 · `.lbvault` 流式图片/视频/`CGDataProvider` PDF 视图与反馈组件）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Client/LunarBreezeDesignSystem/` 完成封包。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`04-EncryptedMediaViews-Contract.md`](./packages/LunarBreezeDesignSystem/04-EncryptedMediaViews-Contract.md)
   - `Sources/LunarBreezeDesignSystem/MediaPreview/` & `Feedback/`：`EncryptedImageView.swift`、`EncryptedVideoPlayerView.swift`、`SecureBufferCGDataProvider.swift`、`EncryptedPDFMemoryView.swift`、`EmptyStateCard.swift`、`ErrorBannerView.swift`、`ShimmerSkeletonView.swift`
3. **核心功能与密码学/状态机要点**：
   - `EncryptedImageView` 内存直转 `CGImage` 即焚源字节；`EncryptedVideoPlayerView` 绑定 `lbvault://`；`SecureBufferCGDataProvider`（`getBytePointer = nil`、`getBytesAtPosition` 受锁拷贝、`releaseInfo` 延后解绑，**禁 `PDFDocument(data:)`**）按可视页光栅化渲染加密 PDF。
4. **前置已焊死阶段**：第 19~20 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 多页加密 PDF 与 `.lbvault` 图片/视频渲染后触发锁屏信号 `< 5ms` 释放，磁盘与堆 0 明文 PDF 拷贝；L2 全包 20 文件 macOS + iOS 零警告全绿。

---

## 第四部分 · 认证、组织、设置、IM/NSE 与 `lbw` CLI（第 22 ~ 31 阶段）

### 第 22 阶段：`ServerAuth` + `LunarBreezeServer` 最小可运行壳（单事务激活、Passkey、双因子恢复、`lbpair://v1` PoP 扫码与 `<= 8` 设备）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerAuth/`（**首次人工申请新建**：依赖 L0 `Crypto`/`Models`、`ServerCryptoGateway`、`ServerPersistence`、`webauthn-swift`），并在纯可执行仓 `LunarBreezeServer/`（`.executable(name: "lb-server")`）装配最小入口壳与六道中间件。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift` + 宿主最小壳）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerAuth/00-Package-Manifest.md)、[`01-InviteAndPasskeyAuth-Contract.md`](../LunarBreezeWorkServer/packages/ServerAuth/01-InviteAndPasskeyAuth-Contract.md)、[`02-QRPairingSASAndRevocation-Contract.md`](../LunarBreezeWorkServer/packages/ServerAuth/02-QRPairingSASAndRevocation-Contract.md)
   - `Sources/ServerAuth/Passkey/`：`InviteAtomicActivationService.swift`、`WebAuthnCeremonyActor.swift`、`ColdBackupAndDualFactorRecoveryService.swift`、`AuthPasskeyController.swift`
   - `Sources/ServerAuth/PairingAndDevices/`：`PairingTwoPhaseACKService.swift`、`DeviceBlindSlotAndRevocationService.swift`、`DeviceAuthController.swift`
   - `LunarBreezeServer/Sources/LunarBreezeServer/`：`ServerBootstrap.swift`、`MiddlewarePipeline.swift`、`HealthAndVaultRoutes.swift`
3. **核心功能与密码学/状态机要点**：
   - 单事务激活（`IssuedSessionBootstrapDTO`）、WebAuthn Passkey、`key_backup_version` CAS 冷备、双因子重绑 & 无 24 词递增 `identity_generation`；
   - `300s` 两阶段 ACK 扫码（分离长期/即焚公钥、`claimed_device_id`、`sender_signing_pub` Ed25519 PoP 验签、未 ACK 仅放行 `/pairing/ack` 轨道二）；`<= 8` 台设备、吊销同事务置脏第 14/42 表并清空第 2 盲槽。
4. **前置已焊死阶段**：第 08~12 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `lb-server --env standalone` 真实启动并跑通：激活 -> Passkey 0-RTT 登录 -> 偷拍 `lbpair://v1` 缺 PoP 拦截 -> 两阶段 ACK -> 第 9 台设备 `403` 拒签 -> 吊销同步置脏第 14/42 表全绿。

### 第 23 阶段：`LunarBreezeAuth` + `LunarBreezeWork` 最小首屏壳（反 DMA+FDE 双门禁、Passkey/扫码配对/冷恢复 UI 与双端 `.entitlements`）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeAuth/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），并在 `LunarBreezeWork` 主工程落盘双端拆分 `LunarBreezeWork-{macOS,iOS}.entitlements`（macOS `ENABLE_APP_SANDBOX = NO` + `Hardened Runtime`）与最小启动首屏壳。
2. **本阶段精确对应的契约与未来源码清单（18 份 `.swift` + `LunarBreezeWork` 最小壳）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeAuth/00-Package-Manifest.md)、[`01-DMABlockAndActivation-Contract.md`](./packages/LunarBreezeAuth/01-DMABlockAndActivation-Contract.md)、[`02-PasskeyAndQRPairing-Contract.md`](./packages/LunarBreezeAuth/02-PasskeyAndQRPairing-Contract.md)、[`03-DeviceManagementAndRecovery-Contract.md`](./packages/LunarBreezeAuth/03-DeviceManagementAndRecovery-Contract.md)
   - `Public/`：`AuthModule.swift`、`AuthActivationError.swift`、`AuthPairingError.swift`、`DeviceRecoveryError.swift`
   - `Stores/`：`InviteActivationStore.swift`、`PasskeyLoginStore.swift`、`QRPairingStore.swift`、`DeviceManagementStore.swift`、`ColdRecoveryStore.swift`
   - `Views/`：`DMABlockedView.swift`、`InviteActivationView.swift`、`RecoveryKeyBackupWizardView.swift`、`PasskeyLoginView.swift`、`QRPairingScannerView.swift`、`DeviceListView.swift`、`ColdRecoveryInputView.swift`
   - `Components/`：`DeviceFingerprintCard.swift`、`PairingEmojiSASVerifyCard.swift`
3. **核心功能与密码学/状态机要点**：
   - 启动第 0 步不可跳过 `DMABlockedView`；`borrowing SecureBuffer` 邀请码/恢复码/24 词（0 普通 `String` 堆驻留）；7-Emoji SAS 核验与移交含 `accountRecallMasterSeed` 的全域压缩密钥归档；macOS/iOS 真实连接第 22 阶段 `lb-server`。
4. **前置已焊死阶段**：第 14~22 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - macOS + iOS 真机/模拟器直连第 22 阶段 `lb-server` 端到端通过第 0 步阻断（关 FileVault 必阻断）、激活、24 词光栅化即焚向导、扫码配对与双因子恢复；双端 `.entitlements` 零冲突。

### 第 24 阶段：`ServerOrg`（树形部门、花名册 CSV、邀请码/恢复码签发、停用/调岗置脏纪元与 RBAC 矩阵）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerOrg/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/org/*`。
2. **本阶段精确对应的契约与未来源码清单（5 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerOrg/00-Package-Manifest.md)、[`01-DeptRosterAndRBACService-Contract.md`](../LunarBreezeWorkServer/packages/ServerOrg/01-DeptRosterAndRBACService-Contract.md)
   - `Sources/ServerOrg/`：`DepartmentTreeService.swift`、`RoleMatrixGuardService.swift`、`RosterLifecycleAndDirtyEpochService.swift`、`VerifiedDeviceKeyDirectory.swift`、`OrgController.swift`
3. **核心功能与密码学/状态机要点**：
   - `DEPT_AND_SUB` 递归与移动防环；`RBACPolicyEvaluator` 防提权；停用/跨部门调岗同事务置脏第 14/42 表 `rotation_required = TRUE, dirty_since_epoch_ms = epochMillis`；`VerifiedDeviceKeyDirectory` 硬过滤 `SYSTEM_BOT_ONLY` 并返回只读提交后单调毫秒 `snapshotEpochMs`。
4. **前置已焊死阶段**：第 08~10 阶段、第 22 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 员工调岗/停用同步置脏群聊与部门/公共云盘 `rotation_required`；非超管越权授权 100% 返回 `403`；`snapshotEpochMs` 严格 `<` 防 TOCTOU 单测通过。

### 第 25 阶段：`LunarBreezeOrg`（组织部门树、花名册导入、10×4 RBAC 矩阵、通讯录与同事名片）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeOrg/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（14 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeOrg/00-Package-Manifest.md)、[`01-DepartmentAndRoster-Contract.md`](./packages/LunarBreezeOrg/01-DepartmentAndRoster-Contract.md)、[`02-RBACMatrixAndDirectory-Contract.md`](./packages/LunarBreezeOrg/02-RBACMatrixAndDirectory-Contract.md)
   - `Public/`：`OrgModule.swift`、`OrgRosterError.swift`、`OrgDirectoryError.swift`
   - `Stores/`：`DepartmentTreeStore.swift`、`RosterStore.swift`、`RoleMatrixStore.swift`、`ContactsDirectoryStore.swift`
   - `Views/`：`DepartmentTreeEditorView.swift`、`RosterManagementView.swift`、`CSVImportSheet.swift`、`InviteAndRecoveryCodeSheet.swift`、`RoleMatrixEditorView.swift`、`ContactsDirectoryView.swift`
   - `Components/`：`ColleagueProfileCard.swift`
3. **核心功能与密码学/状态机要点**：
   - 一次性邀请码与 `15min` 恢复码 `< 0.5ms` 光栅化即焚展示；10×4 RBAC 矩阵编辑；`ColleagueProfileCard` 展示 `identityGeneration` 并支持 `.messagingDirectWithUser(targetUserID:)` 深链。
4. **前置已焊死阶段**：第 20~21、23~24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 24 阶段 `ServerOrg` 跑通部门防环移动、CSV 批量导入、邀请码/恢复码光栅化即焚（堆内 0 明文残余）与按 `DataScope` 过滤通讯录。

### 第 26 阶段：`ServerSettings`（公共换标、插槽批密钥、审计分页、密文冷备导出/导入与 `--env prod` 硬禁净库）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerSettings/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/brand/public`、`/api/settings/*`、`/api/audit-logs`、`/metrics`。
2. **本阶段精确对应的契约与未来源码清单（6 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerSettings/00-Package-Manifest.md)、[`01-BrandingAuditAndSnapshot-Contract.md`](../LunarBreezeWorkServer/packages/ServerSettings/01-BrandingAuditAndSnapshot-Contract.md)
   - `Sources/ServerSettings/`：`BrandAndIntegrationService.swift`、`AuditLogQueryService.swift`、`InternalDesensitizedMetricsExporter.swift`、`EncryptedColdBackupStreamService.swift`、`DemoResetProductionGuardService.swift`、`SettingsController.swift`
3. **核心功能与密码学/状态机要点**：
   - `SecureKeyedBufferBatch<String>` `"******"` 掩码不覆盖；`/metrics` 仅允许 `127.0.0.1 / ::1 / 172.29.0.0/24`；冷备先建 `.lbvault` 硬链屏障（`st_nlink >= 2`）再开 `REPEATABLE READ` 43 表转储，硬排除 `TEMPORARY_*` 四表行与 `IM_EPHEMERAL_ATTACHMENT`，密文域外层 `zstd --ultra`；`--env prod` 双层硬禁 `CONFIRM_RESET`。
4. **前置已焊死阶段**：第 08~11、24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - `--env prod` 调用 `CONFIRM_RESET` 100% 返回 `403`；外部 IP 访问 `/metrics` 100% `403`；跨多轮轮换冷备包在异机换锚后 100% 恢复历代密钥且临时会话复原数为 `0`。

### 第 27 阶段：`LunarBreezeSettings`（换标、外接插槽、`lbw` 安装引导、审计日志、密文冷备与 `TPM2_Quote` Shamir 仪式）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeSettings/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（13 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeSettings/00-Package-Manifest.md)、[`01-BrandingAndIntegrations-Contract.md`](./packages/LunarBreezeSettings/01-BrandingAndIntegrations-Contract.md)、[`02-AuditSnapshotAndReset-Contract.md`](./packages/LunarBreezeSettings/02-AuditSnapshotAndReset-Contract.md)
   - `Public/`：`SettingsModule.swift`、`SettingsConfigError.swift`、`SystemMaintenanceError.swift`
   - `Stores/`：`BrandConfigStore.swift`、`IntegrationsStore.swift`、`AuditLogStore.swift`、`SystemMaintenanceStore.swift`
   - `Views/`：`BrandSettingsView.swift`、`IntegrationsSettingsView.swift`、`TerminalCompanionInstallView.swift`、`AuditLogView.swift`、`ColdArchiveAndResetView.swift`、`VaultShamirCeremonyView.swift`
3. **核心功能与密码学/状态机要点**：
   - 6 套 `OpticalAccentPreset` 换标；`SecureKeyedBufferBatch<String>` 外部密钥提交；`TerminalCompanionInstallView` 受控引导软链；`VaultShamirCeremonyView` 核验 `TPM2_Quote` 并分步签名投递 Shamir 分片与异机 `EK->AK` 换锚。
4. **前置已焊死阶段**：第 20~21、26 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 26 阶段 `ServerSettings` 与第 09 阶段 `SEALED` 态跑通换标、`"******"` 掩码保持、冷备导出/导入与 `TPM2_Quote` Shamir 解锁；插槽密钥 0 普通 `String` 堆驻留。

### 第 28 阶段：`ServerMessaging`（`/ws/im` 枢纽、Sealed Sender 全字段签名、`48B` 盐化撤回、1v1 子链、脏纪元 CAS、`TEMPORARY_*` 与 Bot 证书）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerMessaging/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/im/*`、`WSS /ws/im`（本阶段 `EphemeralAttachmentBlobPurging` 使用协议适配器，待第 32 阶段无缝接管真实 `ServerDrive` POSIX 卷）。
2. **本阶段精确对应的契约与未来源码清单（10 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerMessaging/00-Package-Manifest.md)、[`01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md`](../LunarBreezeWorkServer/packages/ServerMessaging/01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md)、[`02-NoMergeEpochCASAndDisappearingCleaner-Contract.md`](../LunarBreezeWorkServer/packages/ServerMessaging/02-NoMergeEpochCASAndDisappearingCleaner-Contract.md)、[`03-ApprovalBotEnvelopeDelivery-Contract.md`](../LunarBreezeWorkServer/packages/ServerMessaging/03-ApprovalBotEnvelopeDelivery-Contract.md)
   - `BlindHub/`：`WebSocketConnectionRegistryActor.swift`、`PersistentConversationMemberService.swift`、`SealedSenderIngestionService.swift`、`ZeroKnowledgeRecallVerifier.swift`、`MessagingController.swift`
   - `EpochAndTemporaryChat/`：`EpochNoMergeCASService.swift`、`TemporaryChatLifecycleService.swift`、`TemporaryChatIdleReaperActor.swift`
   - `ApprovalBot/`：`ApprovalBotIdentityActor.swift`、`BotEncryptedCardDeliverer.swift`
3. **核心功能与密码学/状态机要点**：
   - 零外层 `sender_id` 入 `im_message`、`256B` 桶门禁、1v1 `direct_pair_key` 幂等复用 + `SEALED_SENDER_CHAIN_INIT`（禁撤回）+ `2B blindedChainID` + 掩码序号；强验活跃 `im_member` 完整 `48B` 盐化 `SHA-384` 撤回；`dirty_since_epoch_ms < directorySnapshotEpochMs` + `409` CAS；`DurationSeconds`（`86400s`）独立临时聊天四表物理抹除（强验附件归属当前临时 `conversationID`）；可轮换 `SYSTEM_BOT_ONLY` 受限证书审批 Bot。
4. **前置已焊死阶段**：第 08~10、12~13、24、26 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 20 并发协程 `rotateEpochCAS` 严格 1 胜 19 返 `409`；Bot 证书混入普通群 100% 拒绝；非活跃成员或撤回 `CHAIN_INIT` 100% 拦截；推进 `DurationSeconds(hours: 24)` 后临时会话四表物理归零且持久会话 0 影响。

### 第 29 阶段：`LunarBreezeMessaging` 上半阶（会话纪元、1v1 子链、分层光栅化/`CoreText` 气泡、`48B` 撤回与临时无痕 6 点零化）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeMessaging/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），先落 `01` 与 `02` 模块并挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（16 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeMessaging/00-Package-Manifest.md)、[`01-ConversationAndEpoch-Contract.md`](./packages/LunarBreezeMessaging/01-ConversationAndEpoch-Contract.md)、[`02-TimelineAndActions-Contract.md`](./packages/LunarBreezeMessaging/02-TimelineAndActions-Contract.md)
   - `Public/`：`MessagingModule.swift`、`MessagingEpochError.swift`、`MessagingTimelineError.swift`
   - `Stores/`：`ConversationListStore.swift`、`EpochKeyCoordinator.swift`、`SenderChainRegistryStore.swift`、`MessageTimelineStore.swift`、`DeterministicRecallDeriver.swift`、`TemporarySessionPurgeCoordinator.swift`
   - `Views/`：`MessagingSplitView.swift`、`GroupSettingsSheet.swift`、`ChatTimelineView.swift`、`ReadReceiptSheet.swift`
   - `Components/`：`StratifiedEncryptedTextBubbleView.swift`、`MessageComposerBar.swift`、`TemporaryChatBannerBar.swift`
3. **核心功能与密码学/状态机要点**：
   - 非视口 `0%` 解密；视口校验 `SealedInnerMessageEnvelope` 全字段 Canonical Transcript 签名；`fetchEpochChainInitSlices` 消除新设备分页漏种子死锁；`accountRecallMasterSeed` 跨端 48B 盐化撤回；`isTemporaryChat == true` 强制 `< 0.5ms` `RasterizeAndZeroizeTextView` 即焚，持久会话走 `SecureCoreTextSurfaceView`；结束临时会话 `< 5ms` 6 点同步归零。
4. **前置已焊死阶段**：第 16~21、25、28 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 双端并发 1v1 发信 0 `Chain Fork`；亮屏/锁屏 RAM Dump 0 明文 `String` 驻留；结束临时聊天 `< 5ms` 清零且 CloudKit 0 行入库；A 发信 B 凭扫码移交的 `accountRecallMasterSeed` 120s 内成功撤回。

### 第 30 阶段：`LunarBreezeMessaging` 下半阶（语音气泡、Bot 卡片、SFrame 通话胶囊）+ `LunarBreezeNotificationService`（iOS NSE）
1. **所属仓库与新建 Package 申请**：
   - 沿用 `LunarBreezePackages/Client/LunarBreezeMessaging/` 补齐 `03` 模块封包；同时**向操作者申请在 `LunarBreezeWork` Xcode 工程手动新建 `LunarBreezeNotificationService` Extension Target**（共享 App Group & Keychain Access Group，硬禁导入 `SwiftData`）。
2. **本阶段精确对应的契约与未来源码清单（9 份 `.swift` + NSE Target）**：
   - 契约：[`03-VoiceApprovalAndLiveCall-Contract.md`](./packages/LunarBreezeMessaging/03-VoiceApprovalAndLiveCall-Contract.md)、[`02-CLIENT-LOCAL-STORAGE-SPEC.md`](../LunarBreezeWorkClient/02-CLIENT-LOCAL-STORAGE-SPEC.md)（NSE 隔离规范）
   - `Public/`：`MessagingRichError.swift`
   - `Stores/`：`SenderCertificateVerifier.swift`、`LiveVoiceCallStore.swift`
   - `Views/`：`LiveCallCapsuleView.swift`
   - `Components/`：`IdentityResetYellowBannerView.swift`、`VoiceTranscriptBubbleView.swift`、`ApprovalCardBubbleView.swift`、`DrivePRCardBubbleView.swift`、`FileConsentBubbleView.swift`
   - `LunarBreezeNotificationService/NotificationService.swift`（仅 `peekReceivingKey` + 写入 `NSEPendingCiphertextQueue`）
3. **核心功能与密码学/状态机要点**：
   - `SYSTEM_BOT_ONLY` 受限证书与 `identityGeneration` 黄牌；SFrame 强制双中继/单机回退与 `.opus48kFallback510k` 热重协商；iOS NSE `30s / 24 MiB` 硬限制下仅只读 `peek` 预览，绝不挂载 SwiftData 也不推进棘轮。
4. **前置已焊死阶段**：第 29 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 真机/模拟器推送唤醒 `LunarBreezeNotificationService` 验证内存 `< 24 MiB`、0 `SwiftData` 符号、0 棘轮步进，主 App 唤醒单点合并；Apple ↔ Linux SFrame 通话自动协商 `.opus48kFallback510k` 互通且抓包 0 直连 IP。

### 第 31 阶段：`LunarBreezeCLI` (`lbw` · macOS 签名 Helper Target & Linux 原生 Swift 6 二进制)
1. **所属仓库与新建 Package 申请**：
   - **向操作者申请在 `LunarBreezeWork` Xcode 工程手动新建 `LunarBreezeCLI` 签名 Helper Target**（内嵌于 `Contents/Helpers/LunarBreezeCLI.app/Contents/MacOS/lbw` 保留 Provisioning Profile，软链至 `/usr/local/bin/lbw`），同时配置 Linux 同核 SwiftPM `.executableTarget(name: "lbw")`（100% 复用 L0 3 包 + L1 4 包）。
2. **本阶段精确对应的契约与未来源码清单（5 份 `.swift`）**：
   - 契约：[`04-CLIENT-CLI-AND-VOICE-STT-SPEC.md`](../LunarBreezeWorkClient/04-CLIENT-CLI-AND-VOICE-STT-SPEC.md)、[`03-RuntimeDualActiveIPC-Contract.md`](./packages/LunarBreezeStorage/03-RuntimeDualActiveIPC-Contract.md)、[`04-ControlledDownloadExporter-Contract.md`](./packages/LunarBreezeStorage/04-ControlledDownloadExporter-Contract.md)
   - `LunarBreezeCLI/`：`CLIEntry.swift`、`OllamaREPLLoop.swift`、`TerminalQRRenderer.swift`、`DualActiveBridgeClient.swift`、`CLIVoiceAndApprovalHandler.swift`
3. **核心功能与密码学/状态机要点**：
   - 第 0 步 DMA+FDE 门禁（`LB-DMA-ERR-101/102/301..303`）+ `PR_SET_DUMPABLE=0`；Ollama 风零框线流式 REPL；`/temp` & `/endtemp`；`/pair` 终端 `▀▄█` 二维码（`lbpair://v1?code=&th=`）；`EngineRuntimeCoordinator` 双活 `< 300ms` 刷新 `connEpochNonce` 接管；离线 STT 与 `/save` 四道护栏。
4. **前置已焊死阶段**：第 14~19、27、28~30 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - GUI + `lbw` 双活互发消息 0 `SQLITE_BUSY`；强杀 GUI 后 `lbw` `< 300ms` 接管 0 `403`；Linux `lbw` 无头终端打印 `▀▄█` 二维码被 iPhone 扫码登录并离线转写 Apple `AAC-LC` 语音条成功；第 27 阶段安装引导一键软链实测可用。

---

## 第五部分 · 云盘、Wiki、考勤、日程、多维表、审批、CRM 与工作台（第 32 ~ 48 阶段）

### 第 32 阶段：`ServerDrive`（全 `[L3 E2EE]` 本地加密 POSIX 卷、`X-LB-Capability`、租约与 GC、`.deferred_wipe`、`st_nlink > 1` 延迟抹零与 PR 盲服务）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerDrive/`（**首次人工申请新建**），在 `LunarBreezeServer` 挂载 `/api/drive/*` 并将 **`LocalPOSIXBlobBackend` 真实注入第 28 阶段 `ServerMessaging.EphemeralAttachmentBlobPurging`**（声明 `WikiMediaAccessAuthorizing` 待第 35 阶段注入）。
2. **本阶段精确对应的契约与未来源码清单（11 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerDrive/00-Package-Manifest.md)、[`01-LBVaultStreamAndBlindHeaderAuth-Contract.md`](../LunarBreezeWorkServer/packages/ServerDrive/01-LBVaultStreamAndBlindHeaderAuth-Contract.md)、[`02-SpaceEpochCASAndPullRequest-Contract.md`](../LunarBreezeWorkServer/packages/ServerDrive/02-SpaceEpochCASAndPullRequest-Contract.md)
   - `VaultStream/`：`LocalPOSIXBlobBackend.swift`、`VaultCapabilityTokenService.swift`、`ChunkUploadLeaseService.swift`、`OrphanBlobLeaseReaperActor.swift`、`OnlyOfficeDeptSharedBridge.swift` *(Reserved Option)*、`DriveStreamController.swift`
   - `GitSyncAndPR/`：`DriveSpaceEpochCASService.swift`、`FileVersionCASCommitter.swift`、`DrivePullRequestBlindService.swift`、`DriveShareLinkService.swift`、`DriveHierarchyAndTrashService.swift`
3. **核心功能与密码学/状态机要点**：
   - 全数据面短期 `X-LB-Capability` Header（`PERSONAL` 与 `IM_*` 0 `user_id` 日志）；第 35 表租约状态机（`IM_*`/`WIKI_MEDIA` 同事务置 `CLAIMED` 防 Reaper 误删）+ `OrphanBlobLeaseReaperActor`；`.deferred_wipe` 同卷原子 `rename` + `st_nlink > 1` 延迟抹零护热备；`commitSyncCAS` 与 `createConflictPullRequest` 事务消费租约；`PERSONAL` PR 硬限 `author_user_id` 本人裁决；静态 `(bound_version_no, bound_space_epoch)` 分享。
4. **前置已焊死阶段**：第 08~10、24、28 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 遍历他人 `PERSONAL` `fileID` 或 `ADMIN` 裁决他人 `PERSONAL` PR 100% `403`；热备硬链期间删块触发 `.deferred_wipe` + `st_nlink > 1` 延迟抹零，备份包验签 100% 完好且解链后首块补擦归零；IM 附件 `objectProofHMAC` 换票下载与临时附件物理擦除全绿。

### 第 33 阶段：`LunarBreezeDrive` 上半阶（三层加密目录树、`ProtectedMemorySearchIndex`、`X-LB-Capability` 断点续传、静态分享与纯内存预览）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeDrive/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），先落 `01` 与 `02` 模块并挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（13 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeDrive/00-Package-Manifest.md)、[`01-SpaceTreeAndChunkUpload-Contract.md`](./packages/LunarBreezeDrive/01-SpaceTreeAndChunkUpload-Contract.md)、[`02-VersioningShareAndPreview-Contract.md`](./packages/LunarBreezeDrive/02-VersioningShareAndPreview-Contract.md)
   - `Public/`：`DriveModule.swift`、`DriveClientError.swift`
   - `Stores/`：`DriveBrowserStore.swift`、`ChunkTransferStore.swift`、`DriveShareAndVersionStore.swift`、`DrivePDFMemoryPreviewCoordinator.swift`
   - `Views/`：`DriveBrowserView.swift`、`DriveTrashView.swift`、`DriveVersionHistorySheet.swift`、`DriveShareLinkSheet.swift`、`DriveInMemoryPreviewSheet.swift`、`OnlyOfficeWebSheet.swift` *(Reserved Option)*
   - `Components/`：`TransferProgressOverlay.swift`
3. **核心功能与密码学/状态机要点**：
   - 三层空间解密馈入 `ProtectedMemorySearchIndex`；写前 `rotationRequired` 脏纪元自愈与 `ColdBackupHybridPublicKey` `append-cas`；`4MB` 分片 `X-LB-Capability` 断点续传；升版必换全新 `32B FileKey` + 新 `storageBlobUUID`；绑定静态版本 `#fileKey` 分享；`SecureBufferCGDataProvider` 纯内存 PDF/媒体预览。
4. **前置已焊死阶段**：第 16~21、32 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 32 阶段 `ServerDrive` 跑通三层空间上传（白名单自动锁页 `zstd`）、断点续传、回滚版本（旧 `#fileKey` 不可解新版）及纯内存 PDF/视频预览 0 `/tmp` 明文文件。

### 第 34 阶段：`LunarBreezeDrive` 下半阶（桌面 `<= 2GiB/30min` 受管热集、四类文档与 `zip/tar.gz` 三路合并、`.7z` 读头判冲与冲突 PR 裁决）
1. **所属仓库与新建 Package 申请**：沿用 `LunarBreezePackages/Client/LunarBreezeDrive/` 补齐 `03` 模块封包，并同步对接 `lbw /checkout` & `/sync`。
2. **本阶段精确对应的契约与未来源码清单（9 份 `.swift`）**：
   - 契约：[`03-LocalSyncMergeAndPRReview-Contract.md`](./packages/LunarBreezeDrive/03-LocalSyncMergeAndPRReview-Contract.md)
   - `Stores/`：`DriveSpaceEpochKeyCoordinator.swift`、`DriveHotSetCheckoutGuard.swift`、`DriveGitLikeSyncStore.swift`、`DrivePullRequestReviewStore.swift`
   - `Views/`：`DrivePendingSyncBannerView.swift`、`DriveSubmitPRSheet.swift`、`DrivePRReviewDetailView.swift`
   - `Components/`：`EligibleReviewerPicker.swift`、`InlineConflictCherryPickCard.swift`
3. **核心功能与密码学/状态机要点**：
   - 桌面 `~/LunarBreezeDrive/` 检出（`O_NOFOLLOW + statfs`、`<= 2GiB`、`30min` 收拢、退登/`401` 毫秒 `unlink`）；消费 `ThreeWayMergeOutcome: ~Copyable`（`md/xlsx/docx/pptx` & `zip/tar.gz` 静默合入；`.7z` 读头判冲与真冲突转 PR）；`EligibleReviewerPicker` + 经 `EncryptedCardDispatching` 投递 `DRIVE_PR_CARD`；移动端纯内存拉取 Base/Candidate 流三模秒批。
4. **前置已焊死阶段**：第 30~31、33 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 多人并发改 `.xlsx`/`.pptx`/`.zip` 无冲突 100% 静默合入，冲突转 PR 手机端秒批整版采纳（`29B` 块 AAD 100% 验签通过）；软链指向外置 FAT32 U 盘 100% 被 `statfs` 拦截；`30min` 收拢与 `401` 毫秒 `unlink` 全绿。

### 第 35 阶段：`ServerWiki` + 宿主 `WikiMediaAccessAuthorizing` 实装桥接
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerWiki/`（**首次人工申请新建**），在 `LunarBreezeServer` 挂载 `/api/wiki/*` 并**将 `ServerWiki.canUserReadWikiSpace` 真实注入第 32 阶段 `ServerDrive.WikiMediaAccessAuthorizing`**。
2. **本阶段精确对应的契约与未来源码清单（5 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerWiki/00-Package-Manifest.md)、[`01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md`](../LunarBreezeWorkServer/packages/ServerWiki/01-SpaceACLHeartbeatAndOptimisticDoc-Contract.md)
   - `Sources/ServerWiki/`：`WikiSpaceAndACLService.swift`、`WikiTreeAndCommentService.swift`、`WikiOptimisticDocService.swift`、`WikiPresenceLockService.swift`、`WikiController.swift`
3. **核心功能与密码学/状态机要点**：
   - 三级空间与 `wiki_space_acl`；父链防环文档树；L0 XSS 净化 + L4 `zstd + 256B/1KB` 填充 + `HLCInt64` 主键 AAD；统一 `Int64` `expectedVersion` 乐观锁（禁强制覆盖，`409` 返 `WikiConflictPayloadDTO`）；`45s` 心跳锁与显式释放；`WIKI_MEDIA` 实时 `wiki_space_acl` 鉴权桥接。
4. **前置已焊死阶段**：第 06~10、24、32 阶段（云盘先于 Wiki）。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 旧 `expectedVersion` 保存 100% 返回 `409` 冲突载荷；撤出 `wiki_space_acl` 后立即无法再获取该空间 `WIKI_MEDIA` 下载票据；`releaseHeartbeatLock` 显式释放通过。

### 第 36 阶段：`LunarBreezeWiki`（三级空间 ACL、无限文档树、`WikiBlock` 块编辑器、`409` 块级三路合并与 `WIKI_MEDIA` 配图）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeWiki/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（14 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeWiki/00-Package-Manifest.md)、[`01-SpaceACLAndTree-Contract.md`](./packages/LunarBreezeWiki/01-SpaceACLAndTree-Contract.md)、[`02-BlockEditorAndConflict-Contract.md`](./packages/LunarBreezeWiki/02-BlockEditorAndConflict-Contract.md)
   - `Public/`：`WikiModule.swift`、`WikiClientError.swift`
   - `Stores/`：`WikiSpaceStore.swift`、`WikiEditorStore.swift`、`WikiMediaLoaderStore.swift`
   - `Views/`：`WikiSplitView.swift`、`WikiSpaceACLSheet.swift`、`WikiDocumentTreeSidebar.swift`、`WikiBlockEditorView.swift`、`WikiConflictMergeSheet.swift`、`WikiRevisionHistoryView.swift`
   - `Components/`：`SlashCommandPopover.swift`、`DocumentTOCPanel.swift`、`WikiBlockRowView.swift`
3. **核心功能与密码学/状态机要点**：
   - 统一 `Int64` 版本；`baseBlocks` 快照 + `45s` 心跳续期/退出释放；`409`/重连调用 `WikiDocumentConverting.mergeBlocksThreeWay` 块级合并；`WIKI_MEDIA` 加密上传与 `X-LB-Capability` 实时 ACL 加载 `SecureBuffer` 渲染。
4. **前置已焊死阶段**：第 20~21、33、35 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 35 阶段 `ServerWiki` + 第 32 阶段 `ServerDrive` 跑通并发改不同块静默合入、改同块弹 `WikiConflictMergeSheet`；私有空间 `WIKI_MEDIA` 无 ACL 成员 100% 拒载；`macOS 1440×900` & `iOS 390×844` 零溢出。

### 第 37 阶段：`ServerAttendance`（多班次 `dayCutoffHour`、Haversine+IP 围栏打卡、分槽位补卡审核、`MiniXLSX` 月报与请假回写）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerAttendance/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/attendance/*`。
2. **本阶段精确对应的契约与未来源码清单（6 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerAttendance/00-Package-Manifest.md)、[`01-ShiftFencePunchAndAppeal-Contract.md`](../LunarBreezeWorkServer/packages/ServerAttendance/01-ShiftFencePunchAndAppeal-Contract.md)
   - `Sources/ServerAttendance/`：`AttendanceRuleAndShiftService.swift`、`HaversineAndIPFenceJudge.swift`、`AttendancePunchService.swift`、`AttendanceAppealAndLeaveSyncService.swift`、`AttendanceReportExporter.swift`、`AttendanceController.swift`
3. **核心功能与密码学/状态机要点**：
   - `dayCutoffHour` 跨零点切日；`1..50,000m` Haversine 与 CIDR 白名单软/硬双模判定；`UNIQUE(user_id, work_date)` 双模 `rowWriteLockClause` 幂等打卡与 L4 加密；按 `(workDateISO, AttendancePunchSlot)` 分槽位审核；提供 `on session: any ParameterizedSQLSession` 同事务请假回写接口供后续审批联动；`MiniXLSX` 月报。
4. **前置已焊死阶段**：第 06、08~10、24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 凌晨 02:00 在 `dayCutoffHour = 4` 下准确归属前一日；硬围栏外打卡 100% 拒绝；同日上下班双槽位独立申诉审核互不覆盖；`MiniXLSX` 月报 0 公式注入。

### 第 38 阶段：`LunarBreezeAttendance`（班次配置、`CoreLocation` 围栏打卡、分槽位补卡审核与受控月报导出）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeAttendance/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（12 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeAttendance/00-Package-Manifest.md)、[`01-ShiftAndGeoFencePunch-Contract.md`](./packages/LunarBreezeAttendance/01-ShiftAndGeoFencePunch-Contract.md)、[`02-AppealAndMonthlyReport-Contract.md`](./packages/LunarBreezeAttendance/02-AppealAndMonthlyReport-Contract.md)
   - `Public/`：`AttendanceModule.swift`、`AttendanceClientError.swift`
   - `Stores/`：`ShiftRuleResolver.swift`、`AttendancePunchStore.swift`、`AppealStore.swift`、`MonthlyReportStore.swift`
   - `Views/`：`AttendancePunchView.swift`、`ShiftManagementSheet.swift`、`AppealReviewView.swift`、`SlotAppealSubmitSheet.swift`、`MonthlyReportView.swift`
   - `Components/`：`FenceDistanceCard.swift`
3. **核心功能与密码学/状态机要点**：
   - 注入 `LocationCoordinateProviding` 双模打卡；`ShiftRuleResolver` 跨零点归属计算；按 `(workDateISO, AttendancePunchSlot)` 独立建单审核；月报在 `SecureBuffer` 内生成 `.xlsx/.csv` 经四道护栏导出 `~/Downloads`。
4. **前置已焊死阶段**：第 17、20~21、37 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 37 阶段 `ServerAttendance` 跑通围栏内外打卡、分槽位申诉审核与月报导出隔离目录四道护栏全绿。

### 第 39 阶段：`ServerCalendar`（周期日程区间展开、`room_name` 事务排他锁与会前 `15min` 盲推提醒）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerCalendar/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/calendar/*` 与 `CalendarReminderCronActor`。
2. **本阶段精确对应的契约与未来源码清单（5 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerCalendar/00-Package-Manifest.md)、[`01-ScheduleRoomConflictAndReminder-Contract.md`](../LunarBreezeWorkServer/packages/ServerCalendar/01-ScheduleRoomConflictAndReminder-Contract.md)
   - `Sources/ServerCalendar/`：`RecurrenceWindowExpander.swift`、`MeetingRoomExclusiveLockGuard.swift`、`CalendarScheduleService.swift`、`CalendarReminderCronActor.swift`、`CalendarController.swift`
3. **核心功能与密码学/状态机要点**：
   - `NONE/WEEKLY/MONTHLY` 周期半开区间 `[start, end)` 展开；规范化 `room_name` 双模排他锁（PG `pg_advisory_xact_lock` / SQLite `BEGIN IMMEDIATE`）防双订幻读；`60s` 扫描未来 `15min` 实例按 `last_reminded_occurrence_at` 幂等写通知并经 `ServerBlindPush` 唤醒第 2 盲槽。
4. **前置已焊死阶段**：第 08~10、12、24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 20 并发协程抢订同会议室（含周期展开重叠）严格 1 胜 19 冲突；会前 `15min` 窗口幂等仅触发 1 次第 2 盲槽推送。

### 第 40 阶段：`LunarBreezeCalendar`（共享日程视图、会议室冲突横幅与会前 `15min` 深链直达）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeCalendar/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeCalendar/00-Package-Manifest.md)、[`01-ScheduleAndRoomConflict-Contract.md`](./packages/LunarBreezeCalendar/01-ScheduleAndRoomConflict-Contract.md)
   - `Public/`：`CalendarModule.swift`、`CalendarClientError.swift`
   - `Stores/`：`TeamCalendarStore.swift`
   - `Views/`：`TeamCalendarView.swift`、`EventEditorSheet.swift`
   - `Components/`：`RoomConflictAlertBanner.swift`、`EventTimelineBlock.swift`
3. **核心功能与密码学/状态机要点**：
   - 消费 L0 `CreateCalendarEventInput`（含 `colorHex` 与 `recurrenceUntilEpochMs`）、`AppRoute.calendarHome(focusDateISO:)` 会前 `15min` 提醒深链直达、会议室冲突反馈与时间轴渲染。
4. **前置已焊死阶段**：第 20~21、39 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 39 阶段 `ServerCalendar` 跑通周期日程、会议室冲突横幅与 `15min` 提醒深链精准跳转；双端 UI 零溢出。

### 第 41 阶段：`ServerBitable`（14 字段/6 视图、`18` 位 `HALF_UP` + `CellRecalcDeltaBatch`、`15min` 锁页热投影、`MiniXLSX`、自动化与公开表单）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerBitable/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/bitables/*`。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerBitable/00-Package-Manifest.md)、[`01-FormulaRecalcAndPublicForm-Contract.md`](../LunarBreezeWorkServer/packages/ServerBitable/01-FormulaRecalcAndPublicForm-Contract.md)
   - `Sources/ServerBitable/`：`BitableSchemaAndViewService.swift`、`ServerFormulaAndRollupEngine.swift`、`BitableLockedProjectionCacheActor.swift`、`BitableAutomationService.swift`、`SafeSpreadsheetImportExporter.swift`、`PublicFormZeroRTTReceiver.swift`、`BitableController.swift`
3. **核心功能与密码学/状态机要点**：
   - 表级 `time_zone_id` + `validateSyntaxAndDAG` 判环；`SecureKeyedBufferBatch<Int64>` 批改并产出 `CellRecalcDeltaBatch`（支持透传 `on session: (any ParameterizedSQLSession)?` 并置热投影失效）；`15min` 锁页列投影热缓存；`ServerOutboundGuard` SMTP 自动化；双级限流 0-RTT 公开表单（L4 `zstd + 256B/1KB` 填充）。
4. **前置已焊死阶段**：第 06、08~12、24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 10 万行过滤与 `DASHBOARD` 统计依托热投影 P99 `< 80ms`；跨表 `LINK/LOOKUP/ROLLUP` 返回精确 `CellRecalcDeltaBatch`；公开表单绕过 `writableFields` 写隐藏列 100% 过滤拦截；热投影 `15min` 自动归零。

### 第 42 阶段：`LunarBreezeBitable`（macOS `NSTableView`/UIKit 双向虚拟冻结网格、6 视图、公式预览与消费 `CellRecalcDeltaBatch`）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeBitable/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（17 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeBitable/00-Package-Manifest.md)、[`01-DualAxisGridAndFormula-Contract.md`](./packages/LunarBreezeBitable/01-DualAxisGridAndFormula-Contract.md)、[`02-SixViewsAndAutomation-Contract.md`](./packages/LunarBreezeBitable/02-SixViewsAndAutomation-Contract.md)
   - `Public/`：`BitableModule.swift`、`BitableClientError.swift`
   - `Stores/`：`BitableTableStore.swift`、`BitableViewFilterStore.swift`、`BitableAutomationStore.swift`、`BitableSpreadsheetTransferStore.swift`
   - `Views/`：`BitableGridViewMac.swift`、`BitableGridViewUIKit.swift`、`KanbanBoardView.swift`、`CalendarGridView.swift`、`GalleryView.swift`、`DashboardChartsView.swift`、`PublicFormConfigView.swift`、`AutomationRulesSheet.swift`
   - `Components/`：`UserPickerFieldView.swift`、`CellInlineEditorPopover.swift`、`SummaryFooterRow.swift`
3. **核心功能与密码学/状态机要点**：
   - 冻结首列双向虚拟网格；14 字段含多选 `USER`；本地 `FormulaEvaluating` 预览 + 直接消费 `CellRecalcDeltaBatch` 局部刷新；6 大视图（向后兼容 `"STATS"`）；全程 `SecureBuffer` `.xlsx/.csv` 导入导出。
4. **前置已焊死阶段**：第 17、20~21、41 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 41 阶段 `ServerBitable` 跑通万行双向冻结网格 120Hz 滚动、6 视图切换、`CellRecalcDeltaBatch` 局部刷新与 `macOS 1440×900` / `iOS 390×844` 零裁切。

### 第 43 阶段：`ServerApproval`（16 层分支、加签归 1 重编号、`maxHops=5` 委托判环、逐单短事务与同会话联动考勤/多维表/Bot）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerApproval/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/approvals/*` 且**真实装配 `ApprovalCrossDomainLinking`（同会话 `on session:` 联动第 37 阶段 `ServerAttendance` & 第 41 阶段 `ServerBitable`）与 `_lb_transactional_outbox` Worker（投递第 28 阶段 `ServerMessaging` Bot 卡片 & 第 11 阶段 `ServerOutboundGuard` Webhook）**。
2. **本阶段精确对应的契约与未来源码清单（7 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerApproval/00-Package-Manifest.md)、[`01-PessimisticFlowAndBranchBucket-Contract.md`](../LunarBreezeWorkServer/packages/ServerApproval/01-PessimisticFlowAndBranchBucket-Contract.md)
   - `Sources/ServerApproval/`：`ApprovalTemplateAndPreviewService.swift`、`ApprovalConditionTreeEvaluator.swift`、`BranchSeqBucketAllocator.swift`、`PessimisticApprovalStateMachine.swift`、`BatchApproveShortTxRunner.swift`、`ApprovalTimeoutSupervisorActor.swift`、`ApprovalController.swift`
3. **核心功能与密码学/状态机要点**：
   - 16 层条件树、4 找人、4 会签、`BRANCH_SEQ_BUCKET = 100_000` 归 1 行锁重编号、`maxHops = 5` Visited Set 委托判环、逐单短事务批量同意、同会话 `on session:` 真实联动请假与多维表写入 + Outbox 投递 Bot 互动卡片与 Webhook。
4. **前置已焊死阶段**：第 06、08~12、24、28、37、41 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 50 并发会签 + 100 次连续二分前加签 0 碰撞；`A->B->C->A` 及 6 跳委托 100% 拦截；SQLite & PG 双模跑通「批量同意 -> 考勤请假同会话落库 -> 多维表入表及 `CellRecalcDeltaBatch` -> Outbox 投递 Bot 卡片」0 死锁、0 假桩全绿。

### 第 44 阶段：`LunarBreezeApproval`（拖拽表单/子表设计器、16 层条件预览、四模式签批、加签委托与内存签批 PDF）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeApproval/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（15 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeApproval/00-Package-Manifest.md)、[`01-FormAndConditionFlow-Contract.md`](./packages/LunarBreezeApproval/01-FormAndConditionFlow-Contract.md)、[`02-SigningActionsAndDelegate-Contract.md`](./packages/LunarBreezeApproval/02-SigningActionsAndDelegate-Contract.md)
   - `Public/`：`ApprovalModule.swift`、`ApprovalDesignError.swift`、`ApprovalOperatingError.swift`
   - `Stores/`：`ApprovalDesignerStore.swift`、`ApprovalCenterStore.swift`、`ApprovalDelegateStore.swift`
   - `Views/`：`TemplateDesignerView.swift`、`ApprovalFlowPreviewView.swift`、`ApprovalCenterView.swift`、`ApprovalDetailView.swift`、`ApprovalStatsSheet.swift`
   - `Components/`：`SubtableEditorView.swift`、`ConditionBranchCard.swift`、`ApprovalActionSheet.swift`、`ApprovalPDFRenderer.swift`
3. **核心功能与密码学/状态机要点**：
   - 子表自动汇总、`<= 16` 层条件树编辑预览、四模式签批/逐单批量结果/前后加签/`maxHops=5` 委托、`ApprovalPDFRenderer` 产出水印存档 PDF 锁页 `SecureBuffer` 经 `CGDataProvider` 零 CoW 拷贝喂给 `EncryptedPDFMemoryView`。
4. **前置已焊死阶段**：第 20~21、30、43 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 43 阶段 `ServerApproval` 跑通设计->发起->Bot 卡片审批->加签->委托->水印 PDF 内存预览闭环（第 17 层条件树双拦截，`/tmp` 0 明文 PDF 落盘）。

### 第 45 阶段：`ServerCRM`（`DataScope.selfOnly` 部门锁定、固化 `owner_dept_id` 与 `20 req/min` `HMAC-SHA384` 盲索引防撞单）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerCRM/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/crm/*`。
2. **本阶段精确对应的契约与未来源码清单（4 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerCRM/00-Package-Manifest.md)、[`01-CustomerPipelineService-Contract.md`](../LunarBreezeWorkServer/packages/ServerCRM/01-CustomerPipelineService-Contract.md)
   - `Sources/ServerCRM/`：`CRMDataScopePolicy.swift`、`CRMBlindIndexHasher.swift`、`CRMContactService.swift`、`CRMController.swift`
3. **核心功能与密码学/状态机要点**：
   - 第 06 表 `crm_contact` 固化立项 `owner_dept_id`、`DataScope.selfOnly` 锁死 `owner_id == caller && owner_dept_id == callerDeptID`（调岗隔离）；双单列 `HMAC-SHA384` 盲索引（空手机号写主键绑定哨兵）+ `20 req/min` 限流脱敏防撞单。
4. **前置已焊死阶段**：第 08~10、24 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 模拟销售调岗后读写原部门客户 100% `403`；第 21 次/分钟撞单查重触发 `429`；跨部门撞单 0 泄露手机号/邮箱/备注。

### 第 46 阶段：`LunarBreezeCRM`（四阶段销售看板、盲索引防撞单横幅与 L4 密文联系方式按需解封）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeCRM/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`。
2. **本阶段精确对应的契约与未来源码清单（8 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeCRM/00-Package-Manifest.md)、[`01-CustomerPipeline-Contract.md`](./packages/LunarBreezeCRM/01-CustomerPipeline-Contract.md)
   - `Public/`：`CRMModule.swift`、`CRMClientError.swift`
   - `Stores/`：`CRMContactStore.swift`
   - `Views/`：`CRMContactListView.swift`、`CRMContactDetailView.swift`、`CRMContactEditorSheet.swift`
   - `Components/`：`CRMStageBadge.swift`、`DuplicateCheckStatusBanner.swift`
3. **核心功能与密码学/状态机要点**：
   - `DataScope` 过滤、新建实时撞单横幅、敏感字段按需解封进 `SecureBuffer` 展示、四阶段看板流转。
4. **前置已焊死阶段**：第 20~21、45 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 45 阶段 `ServerCRM` 跑通建单撞单提示、四阶段流转、`DataScope` 隔离及双端 UI 零溢出。

### 第 47 阶段：`ServerWorkspace`（四合一聚合态势、行锁去重公告、个人待办与覆盖全部 5 类已就绪 L4 资产的 `15min` 热投影 `/api/search`）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Server/ServerWorkspace/`（**首次人工申请新建**），并在 `LunarBreezeServer` 挂载 `/api/workspace/*`、`/api/notices/*`、`/api/todos/*`、`/api/search`（此时同事、审批单、多维表、Wiki、CRM 全部 5 类 L4 数据源已 100% 焊死就绪）。
2. **本阶段精确对应的契约与未来源码清单（6 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](../LunarBreezeWorkServer/packages/ServerWorkspace/00-Package-Manifest.md)、[`01-NoticeTodoAndScopedSearch-Contract.md`](../LunarBreezeWorkServer/packages/ServerWorkspace/01-NoticeTodoAndScopedSearch-Contract.md)
   - `Sources/ServerWorkspace/`：`WorkspaceDashboardAggregator.swift`、`AnnouncementAndInboxService.swift`、`PersonalTodoService.swift`、`ProtectedL4SearchProjectionActor.swift`、`DataScopeSearchService.swift`、`WorkspaceController.swift`
3. **核心功能与密码学/状态机要点**：
   - 四合一态势聚合；`sys_announcement` 行锁原子去重已读；`todo_item` `HLCInt64` L4 AAD；`ProtectedL4SearchProjectionActor` 锁页 `SecureBuffer` `15min` 自动清零（并发信号量 + 抢占取消）；先 SQL 按 `DataScope` & `wiki_space_acl` 裁剪主键再毫秒级检索全部 5 类真实 L4 资产。
4. **前置已焊死阶段**：第 08~10、24、35、37、41、43、45 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 5 类真实 L4 资产 `/api/search` 依托热投影 P99 `< 80ms`；越权搜索 0 命中他人私密审批/私有 Wiki/跨部门 CRM；`15min` 空闲锁页归零与连续键入抢占取消单测全绿。

### 第 48 阶段：`LunarBreezeWorkspace`（工作台态势、置顶公告、通知信箱与 `⌘K` 双路联邦搜索浮层）
1. **所属仓库与新建 Package 申请**：
   - 仓库：`LunarBreezePackages/Client/LunarBreezeWorkspace/`（**首次人工申请新建**：`.defaultIsolation(MainActor.self)`），挂载至 `LunarBreezeWork`，**至此 Apple 原生端全部 20 包 + `LunarBreezeServer` 全部 20 包 100% 真实合拢**。
2. **本阶段精确对应的契约与未来源码清单（13 份 `.swift`）**：
   - 契约：[`00-Package-Manifest.md`](./packages/LunarBreezeWorkspace/00-Package-Manifest.md)、[`01-DashboardAnnouncementAndTodo-Contract.md`](./packages/LunarBreezeWorkspace/01-DashboardAnnouncementAndTodo-Contract.md)、[`02-InboxAndFederatedSearch-Contract.md`](./packages/LunarBreezeWorkspace/02-InboxAndFederatedSearch-Contract.md)
   - `Public/`：`WorkspaceModule.swift`、`RequestToken.swift`、`WorkspaceError.swift`
   - `Stores/`：`WorkspaceDashboardStore.swift`、`NotificationInboxStore.swift`、`FederatedSearchStore.swift`
   - `Views/`：`WorkspaceDashboardView.swift`、`AnnouncementSheetView.swift`、`NotificationInboxView.swift`、`SpotlightSearchOverlay.swift`
   - `Components/`：`MetricTileView.swift`、`AnnouncementBannerView.swift`、`TodoQuickListView.swift`
3. **核心功能与密码学/状态机要点**：
   - 单调递增 `RequestToken` 防并发乱序覆盖；通知信箱跨 12 模块 `AppRoute` 分发；`⌘K` 浮层输入直入 `SecureBuffer`，并行调度服务端 `/api/search` + 端侧锁页 `ProtectedMemorySearchIndex`（全云盘文件名 + 聊天正文 + 语音转写）双路融合排序。
4. **前置已焊死阶段**：第 16、20~21、29、33、40、44、47 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 直连第 47 阶段 `ServerWorkspace` 与端侧索引跑通 `⌘K` 双路联邦搜索（同时命中 E2EE 云盘/IM 与 L4 审批/Wiki/多维表/CRM/同事）、`RequestToken` 防乱序及全栈 37 个 Package `0` 横向依赖零警告编译全绿。

---

## 第六部分 · 跨端外壳矩阵与双机锚点生产混沌终极验收（第 49 ~ 51 阶段）

### 第 49 阶段：跨端公开收集表单 `/form/:id` 与 `LunarBreezeShells/DesktopShell`（Win 11 + Linux `.deb/.rpm/.AppImage` · Tauri v2 + Rust）
1. **所属仓库与新建仓申请**：按操作者批准按需新建第 5 顶层仓 `<WORKSPACE_ROOT>/LunarBreezeShells/`，创建 `PublicFormWeb/` 与 `DesktopShell/`（Tauri v2 + Rust `aws-lc-rs` + `cosmic-text`）。
2. **本阶段精确对应的契约与未来源码模块**：
   - 契约：[`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./01-CLIENT-SERVER-WIRE-API-CONTRACT.md)（§3 `BigInt` JSON）、[`03-CLIENT-UIUX-AND-MULTIPLATFORM-SPEC.md`](../LunarBreezeWorkClient/03-CLIENT-UIUX-AND-MULTIPLATFORM-SPEC.md)（§4）、[`01-CLIENT-CRYPTO-VAULT-AND-DMA-SPEC.md`](../LunarBreezeWorkClient/01-CLIENT-CRYPTO-VAULT-AND-DMA-SPEC.md)
   - `PublicFormWeb/`：Wasm SIMD `ML-KEM-1024` + `WebCrypto` + `lossless-json`/`BigInt` `63-bit HLC Int64` 提交器
   - `DesktopShell/src-tauri/src/`：`dma_fde_guard.rs`（Win VT-d+BitLocker `[LB-DMA-ERR-201/202]` & Linux IOMMU+LUKS `[LB-DMA-ERR-301..303]`）、`aws_lc_pq_vault.rs`、`cosmic_text_rasterizer.rs`、`wda_capture_shield.rs`、`drive_hotset_shredder.rs`（含 Windows 启动第 0 步 `PendingShredJournal` 补删队列）、`sensevoice_opus_audio.rs`（`.opus48kFallback510k`）；`DesktopShell/src/`（`BigInt` JSON 消费 `CellRecalcDeltaBatch`）。
3. **核心功能与密码学/状态机要点**：
   - 与 Apple/Linux `lbw` + `LunarBreezeServer` 100% 字节级互通；Win/Linux 第 0 步双门禁精确报错退出；`WDA_EXCLUDEFROMCAPTURE` / Wayland 防回读；Win 句柄锁启动补删；公开表单 `> 2^53 - 1` 主键零精度丢失。
4. **前置已焊死阶段**：第 01~48 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - Win 11 与 Linux 实机关停 VT-d/IOMMU 或关闭 BitLocker/LUKS 100% 弹精确错误码退出；Tauri 端与 Apple 端完成扫码 ACK 配对、IM 互发、通话协商 `.opus48kFallback510k`、多维表消费 `CellRecalcDeltaBatch` 及 `/form/:id` 提交大 `Int64` 主键全绿。

### 第 50 阶段：`LunarBreezeShells/AndroidShell`（Kotlin + JNI `aws-lc` + StrongBox + `FLAG_SECURE` + QHD+ 适配）
1. **所属仓库与新建模块申请**：沿用 `LunarBreezeShells/` 创建 `AndroidShell/`（Kotlin + JNI `aws-lc` + Android Keystore `StrongBox`）。
2. **本阶段精确对应的契约与未来源码模块**：
   - 契约：[`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./01-CLIENT-SERVER-WIRE-API-CONTRACT.md)、[`03-CLIENT-UIUX-AND-MULTIPLATFORM-SPEC.md`](../LunarBreezeWorkClient/03-CLIENT-UIUX-AND-MULTIPLATFORM-SPEC.md)（§1 & §4）
   - `AndroidShell/app/src/main/`：`DMAGuardStrongBoxChecker.kt`（VerifiedBoot green + SELinux + FBE + StrongBox -> `[LB-DMA-ERR-401]`）、`AwsLcNativeBridge.kt` & JNI C/Rust、`FlagSecurePrivacyShield.kt`、`OpusAudioAndSenseVoiceEngine.kt`（`.opus48kFallback510k`）、`CellDeltaGridScreen.kt`（`CellRecalcDeltaBatch` + `BigInt`）、`DrivePRMobileReviewScreen.kt`（纯内存 Base/Candidate PR 秒批，无常驻明文盘）。
3. **核心功能与密码学/状态机要点**：
   - 深度适配 Galaxy S26 Ultra `1440×3120` QHD+ 安全区与暗阶；`FLAG_SECURE`；StrongBox + JNI `aws-lc` 硬件加速与全端互通；移动端禁常驻明文云盘。
4. **前置已焊死阶段**：第 49 阶段。
5. **本阶段「不出问题」硬核放行实测标准**：
   - 触发无 StrongBox/未锁 Bootloader 100% 报 `LB-DMA-ERR-401` 退出；与其余 6 端完成扫码 ACK、混编 `.opus48kFallback510k` 语音通话、移动端纯内存秒批 PR 与 `1440×3120` 暗阶 UI 零裁切。

### 第 51 阶段：全 7 端矩阵联调 × `swift:6.4-noble-slim` (`IPC_LOCK` + `libjemalloc`) 双机锚点生产混沌与 RAM Dump 终极红队验收
1. **所属仓库与部署编排**：`LunarBreezeServer` 生产 `Dockerfile` + `deploy/docker-compose.prod.yml`（全仓集成验收，无新 Package 申请）。
2. **本阶段精确对应的契约与交付产物**：
   - 契约：[`03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md`](../LunarBreezeWorkServer/03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md)（§1.5 & §4）、[`04-SERVER-ROADMAP-AND-VERIFICATION.md`](../LunarBreezeWorkServer/04-SERVER-ROADMAP-AND-VERIFICATION.md)、[`06-CLIENT-ROADMAP-AND-VERIFICATION.md`](../LunarBreezeWorkClient/06-CLIENT-ROADMAP-AND-VERIFICATION.md)、[`01-CLIENT-SERVER-WIRE-API-CONTRACT.md`](./01-CLIENT-SERVER-WIRE-API-CONTRACT.md)（`CB-01~CB-10` 对齐核验）
   - 交付产物：`LunarBreezeServer/Dockerfile`（多阶段 `swift:6.4-noble` -> `swift:6.4-noble-slim` + `libjemalloc2` + `libtss2-esys`）、`deploy/docker-compose.prod.yml`（`cap_add: [IPC_LOCK]`、`memlock: -1`、`/dev/tpmrm0`、`lb-tang-sentinel`、`lb-postgres`、`lb-redis`、`lb-caddy` `172.29.0.0/24`）、密文域热备与双签换锚演练脚本。
3. **核心功能与密码学/状态机要点**：
   - 全 7 端 + `/form/:id` 端到端全业务流回归；生产双机锚点混沌演练（拔除盲哨兵退守 `SEALED`、`TPM2_Quote` 分步 Shamir 解锁、`TPM2_PolicyAuthorize` 常规升级自动恢复、主板损毁双签 `EK->AK` 换锚、冷备归档全库恢复历代密钥）；全端亮屏/锁屏 RAM Dump 盲检；`SIGTERM < 5ms` 确定性主密钥环清零。
4. **前置已焊死阶段**：第 01~50 阶段全部 100% 焊死通过。
5. **本阶段「不出问题」硬核放行实测标准**：
   - ① `swift:6.4-noble-slim` 冷启至 `healthy` `< 3s`，空载常驻内存 **`20~35MB`**，`SIGTERM` `< 5ms` 全量清零；
   - ② 全 7 端亮屏/锁屏 RAM Dump 盲检 ARC/本地堆 **0 明文 `String`、0 裸私钥**；
   - ③ 拔哨兵/改镜像/单设备吊销置脏/热备硬链删块/50 并发会签+加签/跨部门调岗/7 端混编通话全混沌探针 100% 绿灯，且 `CB-01~CB-10` 已知能力边界零误改，正式准予生产发布。
