# `01-LBVaultStreamAndBlindHeaderAuth` · 本地加密 POSIX 卷、统一 `X-LB-Capability` 流票据鉴权（废止伪盲签）与孤儿块回收契约

> **鉴权收敛说明（`S-ADR-12`）**：已**彻底废除原 `X-LB-Blind-Pubkey / Ts / Sig` 伪盲签验签逻辑**。全数据面（轨道三 `PUT / GET` `.lbvault` 字节流）统一核验由轨道二控制面签发的短期 `X-LB-Capability` HMAC Header 票据（`exp <= 300s`，严禁拼入 URL Query），对 `PERSONAL`、`IM_ATTACHMENT` 与 `IM_EPHEMERAL_ATTACHMENT` 空间强制执行访问日志零 `user_id` 落盘。

## 对应未来源码文件（`Sources/ServerDrive/VaultStream/`）
- `LocalPOSIXBlobBackend.swift` — **服务端唯一物理块存储引擎**：本地 LUKS2 加密 POSIX 卷 `blobs/ab/cd/<uuid>.lbvault`、`.part` 写入 `fsync` 原子 `rename`、`pread` 亚毫秒级 `Range` 读取、硬链热备快照，以及**先 `fstat` 检查 `st_nlink`（`st_nlink > 1` 禁原地写零首块、仅 `unlink` 并移交热备结束延迟擦除队列）**的安全擦除器（单文件 `<= 320` 行）
- `VaultCapabilityTokenService.swift` — 短期 `X-LB-Capability`（绑定 `storageBlobUUID + spaceType + method + chunkOrByteRange + jti + exp`）HMAC-SHA384 签发与无状态验票器，支持历史版本、PR 候选块与 IM `objectProofHMAC` 免归属表验真换票（单文件 `<= 290` 行）
- `ChunkUploadLeaseService.swift` — 第 35 表 `drive_chunk_upload` 预冻结配额、`lease_expires_at` 租约写入、分片登记与 `completeChunkUpload`（`IM_*` 返回根密钥域 `objectProofHMAC` 并将第 35 表 `user_id` 置 `NULL`；`WIKI_MEDIA` 经 `WikiMediaAccessAuthorizing` 实时核验转正返回完整 `DriveFileDTO`）（单文件 `<= 340` 行）
- `OrphanBlobLeaseReaperActor.swift` — 遵循 `ServiceLifecycle.Service` 的后台定时清扫器：回收超时未认领第 35 表租约块以及 `409` CAS 放弃/PR 驳回淘汰的孤儿 `.lbvault`（单文件 `<= 240` 行）
- `OnlyOfficeDeptSharedBridge.swift` — **`[Reserved Option · 保留备选方案：归档保留设计契约，不参与实际项目编码、测试与部署执行]`**（单文件 `<= 80` 行）
- `DriveStreamController.swift` — 轨道三流式 `PUT /api/drive/chunks/{uploadId}/{idx}` 与五类 `GET .../download` 路由装配（含 IM 零归属附件 `/api/drive/blobs/{storageBlobUUID}/download`）（单文件 `<= 280` 行）

## Swift 6 公开接口契约
```swift
public enum DriveVaultLimits: Sendable {
    public static let maxFileBytes: UInt64 = 2_147_483_648 // 2 GiB
    public static let maxChunkCount: Int = 4_096           // 4MB * 4096
    public static let maxCapabilityTTLSeconds: Int64 = 300
}

public enum ServerDriveError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case spaceQuotaOrChunkLimitExceeded
    case invalidLBVEFrameOrChunkAAD
    case chunkSHA384Mismatch
    case invalidOrExpiredCapabilityToken
    case uploadLeaseNotFoundOrExpired
    case uploadChunksIncomplete(missingCount: Int)
    case invalidIMObjectProofHMAC
    case wikiMediaCrossSpaceAccessDenied
    case spaceAccessDenied
    case fileOrVersionNotFound
    case pullRequestNotFoundOrUnauthorized
    case nonEphemeralSpacePurgeRejected
    case reservedOptionDisabled
}

/// 物理删除结果：保护正在并发执行硬链热备（st_nlink > 1）的密文块不被原地写零破坏。
public enum BlobSecureEraseOutcome: Sendable, Equatable {
    case overwrittenHeaderAndUnlinkedImmediately
    case unlinkedOnlineAndQueuedForPostBackupWipe(activeHardlinkCount: Int)
}

public struct VerifiedStreamCapability: Sendable, Equatable {
    public let storageBlobUUID: UUID
    public let spaceType: DriveSpaceType
    public let allowedHTTPMethod: String
    public let allowedChunkIndex: Int?
    public let allowedByteRange: ClosedRange<UInt64>?
    /// PERSONAL / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT 恒为 true，网关与流控制器严禁记录任何 user_id 访问日志。
    public let zeroUserIDAccessLog: Bool
}

// 跨网流能力与分片转正结果 DTO（IssuedStreamCapabilityDTO / ChunkUploadCompletionResult）已统一归口至 L0 LunarBreezeModels。

/// 由顶层宿主 LunarBreezeServer 桥接至 ServerWiki（严守 S3 零横向 import 铁律）：上传 WIKI_MEDIA 强验编辑权，下载强验读权。
public protocol WikiMediaAccessAuthorizing: Sendable {
    func canUserReadWikiSpace(userID: Int64, wikiSpaceID: Int64) async throws -> Bool
    func canUserEditWikiSpace(userID: Int64, wikiSpaceID: Int64) async throws -> Bool
}

public protocol LocalPOSIXBlobStoring: Sendable {
    /// Swift 6.4 显式 some AsyncSequence 流式零缓冲写片：首片（chunkIndex == 0）校验 39B "LBVE" 魔数头，全程校验 X-LB-Chunk-SHA384，内存峰值 < 16MB。
    func writeChunkPart(
        storageBlobUUID: UUID,
        chunkIndex: Int,
        expectedChunkSHA384: Data,
        stream: some AsyncSequence<ByteBuffer, any Error>
    ) async throws(ServerDriveError)

    func finalizeAtomicRename(
        storageBlobUUID: UUID,
        totalChunks: Int
    ) async throws(ServerDriveError)

    func readByteRange(
        storageBlobUUID: UUID,
        range: ClosedRange<UInt64>
    ) async throws(ServerDriveError) -> ByteBuffer

    /// 基于 `stat(2)` 查询已落盘 `.lbvault` 物理密文文件实际字节大小（供 PR 下载流算界与 Mode ② 整版采纳晋升原子更新 `drive_file.size_bytes` / `drive_file_version.size_bytes`；文件不存在时抛 `.fileOrVersionNotFound`）。
    func blobByteSize(
        storageBlobUUID: UUID
    ) async throws(ServerDriveError) -> Int64

    func createHardlinkForBackupSnapshot(
        storageBlobUUID: UUID,
        snapshotDirectory: URL
    ) async throws(ServerDriveError)

    /// 安全删除核心铁律：先将线上路径同卷原子 rename(2) 至受控隔离目录 blobs/.deferred_wipe/<uuid>.lbvault（阻断并发 link(2) TOCTOU，同时保留受控路径防止热备端卸载后 st_nlink 直接归 0 漏擦首块！），再对打开的 fd 执行 fstat 检查 st_nlink：
    /// - 若 st_nlink == 1：读取前 43B（39B "LBVE" 头 + UInt32BE(metaCipherAndTagLen)），原地将 [0 ..< 43 + Int(metaCipherAndTagLen)] 完整头部与 EncryptedFileMeta 区覆写全零 + fsync 后 unlink 隔离路径；
    /// - 若 st_nlink > 1（正被活跃硬链热备快照引用）：严禁原地写零破坏备份一致性！保留 .deferred_wipe 隔离路径于延迟队列，待热备结束释放硬链目录使 st_nlink 降归 1 后由 drainDeferredPostBackupWipeQueue 补做首块覆写清零与 unlink。
    @discardableResult
    func secureHeaderOverwriteAndUnlink(
        storageBlobUUID: UUID
    ) async throws(ServerDriveError) -> BlobSecureEraseOutcome

    /// 热备快照生命周期结束释放硬链目录后调用，统一将延迟队列中 st_nlink 降归 1 的淘汰文件补做首块覆写清零与释放。
    func drainDeferredPostBackupWipeQueue() async throws(ServerDriveError) -> Int
}

public protocol EncryptedDriveStreamManaging: Sendable {
    /// 轨道三全数据面唯一鉴权入口（彻底废除 X-LB-Blind-*）：无状态常数时间核验 X-LB-Capability Header HMAC、过期时间、请求方法与目标块/Range。
    func verifyCapabilityHeader(
        capabilityToken: String,
        httpMethod: String,
        storageBlobUUID: UUID,
        chunkIndex: Int?,
        requestedRange: ClosedRange<UInt64>?,
        nowEpochMillis: Int64
    ) throws(ServerDriveError) -> VerifiedStreamCapability

    /// 初始化分片上传：使用 HLCInt64IDGenerator 写入第 35 表 drive_chunk_upload（预冻结空间配额、设置 lease_expires_at）；
    /// 对 IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT 额外由服务端根密钥域 K_im_obj_proof 计算并返回 imObjectProofHMAC。
    func initChunkUpload(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        wikiSpaceID: Int64?,
        parentFolderID: Int64?,
        expectedBaseVersion: Int?,
        totalSizeBytes: Int64,
        totalChunks: Int,
        encryptedMetaBlob: Data,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> DriveChunkStateDTO

    /// 完成分片上传：
    /// - 对直接转正落盘的 `IM_*` 与 `WIKI_MEDIA` 空间，必须在同一 ACID 事务内同步置 `drive_chunk_upload.claimed_at = epochMillis, status = 'CLAIMED'`（彻底封死 `OrphanBlobLeaseReaperActor` 误删合法在用附件或 Wiki 配图）；其中 `IM_*` 同步将第 35 表 `user_id` 置 `NULL` 斩断发送者归属，`WIKI_MEDIA` 调 `WikiMediaAccessAuthorizing` 实时核验并将客户端经轨道二提交的 `wikiMediaFileKey32B` 即刻拷入 `SecureBuffer` 以 `L4ColumnSealing` 封存于 `drive_file.encrypted_meta_blob`（随后清零输入缓冲），返回完整 `DriveFileDTO`；
    /// - 对正式三层云盘（`PERSONAL` / `DEPT` / `SHARED`）校验分片完整并完成原子合并后，在同事务内将第 35 表置 `status = 'COMPLETED', claimed_at = NULL`，等待后续 `commitSyncCAS` 或 `createConflictPullRequest` 认领消费。
    func completeChunkUpload(
        caller: AuthenticatedGatewayContext,
        uploadSessionID: UUID,
        wikiMediaFileKey32B: Data?,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> ChunkUploadCompletionResult

    // MARK: - 四类受控下载短期 X-LB-Capability 流票据签发（exp <= 300s）
    /// 签发文件当前主版本下载流票据（WIKI_MEDIA 强制实时回调 WikiMediaAccessAuthorizing 核验当前读权限，通过后解封 L4 encrypted_meta_blob 填充 IssuedStreamCapabilityDTO.wikiMediaFileKey32B 经轨道二加密回传阅读端）。
    func issueCurrentVersionDownloadCapability(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        byteRange: ClosedRange<UInt64>?,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> IssuedStreamCapabilityDTO

    /// 签发指定历史版本（versionNo）下载流票据（支撑客户端收到 409 LB-DRIVE-CAS-409 后拉取共同祖先 Base 版本执行端侧三路合并）。
    func issueHistoricalVersionDownloadCapability(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        versionNo: Int,
        byteRange: ClosedRange<UInt64>?,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> IssuedStreamCapabilityDTO

    /// 签发冲突 PR 候选块（prID -> pr_head_storage_key）下载流票据（强验 caller 为该 PR 作者或被选审核人；PERSONAL 盘硬锁仅 author_user_id 本人）。
    func issuePRCandidateDownloadCapability(
        caller: AuthenticatedGatewayContext,
        prID: Int64,
        byteRange: ClosedRange<UInt64>?,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> IssuedStreamCapabilityDTO

    /// 接收端凭 E2EE 消息内嵌的 AttachmentCapabilityEmbed.objectProofHMAC 免查会话归属表换取短期下载 X-LB-Capability（0 user_id 访问日志）。
    func issueIMObjectProofDownloadCapability(
        caller: AuthenticatedGatewayContext,
        storageBlobUUID: UUID,
        spaceType: DriveSpaceType,
        objectProofHMAC: Data,
        byteRange: ClosedRange<UInt64>?,
        epochMillis: Int64
    ) async throws(ServerDriveError) -> IssuedStreamCapabilityDTO

    /// 供独立临时聊天销毁桥接调用：在 SQL 与文件系统双重强校验 space_type == .imEphemeralAttachment（否则立即抛 .nonEphemeralSpacePurgeRejected），再调用支持 st_nlink > 1 保护的 secureHeaderOverwriteAndUnlink。
    func purgeEphemeralChatBlobsStrictly(
        storageBlobUUIDs: [UUID]
    ) async throws(ServerDriveError)

    /// [Reserved Option · 保留备选方案，不参与实际项目执行] 原 OnlyOffice 短期票据签发接口（恒抛 .reservedOptionDisabled）。
    func issueOnlyOfficeTicketReserved(
        callerUserID: Int64,
        fileID: Int64
    ) async throws(ServerDriveError) -> Data
}

/// 孤儿块与过期上传租约定时清扫器（回收超时未认领第 35 表分片、409 CAS 放弃块及 PR 驳回/关闭淘汰候选块）。
public actor OrphanBlobLeaseReaperActor {
    public init(
        blobStore: any LocalPOSIXBlobStoring,
        db: any TransactionalExecuting
    )

    public func sweepExpiredLeasesAndUnreferencedBlobs(
        nowEpochMillis: Int64
    ) async throws(ServerDriveError) -> Int
}
```

## 前置条件与安全不变量
- **废除伪盲签与零归属日志不变量**：轨道三拒绝一切未携带有效 `X-LB-Capability` Header 或把票据塞入 URL Query 的请求；`completeChunkUpload` 将 `IM_*` 上传记录的 `drive_chunk_upload.user_id` 抹为 `NULL`、`drive_file.owner_id` 置 `0`，接收方下载时凭根密钥域 `K_im_obj_proof` 派生的 `objectProofHMAC` 换取 `300s` 流票据，服务端数据库与日志均无「谁上传/谁下载了哪份聊天附件」的图谱关联。
- **`st_nlink > 1` 热备零破坏不变量**：定时热备通过硬链接（`link(2)`）对线上 `.lbvault` 建立瞬时只读快照（显式排除 `IM_EPHEMERAL_ATTACHMENT`）；在此期间任何回收站硬删、孤儿块清扫触发 `secureHeaderOverwriteAndUnlink` 时，`fstat` 检出 `st_nlink > 1` 绝对禁止覆写原 inode 首块字节，确保正在归档的热备包 `100%` AEAD 验签完整。
- **`WIKI_MEDIA` 读写分权实时空间 ACL 闭环不变量**：`initChunkUpload` 与 `completeChunkUpload`（依赖第 35 表 `drive_chunk_upload.wiki_space_id` 持久化上下文）遇到 `spaceType == .wikiMedia` 时 100% 实时调用 `WikiMediaAccessAuthorizing.canUserEditWikiSpace`（拦截只读成员越权上传），`issueCurrentVersionDownloadCapability` 实时调用 `canUserReadWikiSpace`，空间设为私有或移除成员后旧媒体引用即时断流。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：计算 `X-LB-Capability` 与 `imObjectProofHMAC` 所用的服务端派生子密钥常驻锁页内存，保险库 `SEALED` 或 `SIGTERM` 时 `< 5ms` 零化；轨道三流式读写全程基于 `ByteBuffer` 环形块回压传输，0 明文落盘、0 全文件堆聚合。
- **离线单元测试注入边界**：基于临时目录 POSIX 文件系统与 `Swift Testing` 验证 ① 对某 `.lbvault` 建立硬链接模拟热备（`st_nlink == 2`）后调用 `secureHeaderOverwriteAndUnlink`，断言线上路径已移除而硬链备份首块 `"LBVE"` 魔数头 `100%` 完好无损；② `IM_ATTACHMENT` `completeChunkUpload` 后查第 35 表 `user_id == nil` 且凭正确 `objectProofHMAC` 成功换取下载 `X-LB-Capability`；③ `OrphanBlobLeaseReaperActor` 推进虚拟时钟后精准清扫超时未 `claim` 孤儿块并释放预冻结配额。
