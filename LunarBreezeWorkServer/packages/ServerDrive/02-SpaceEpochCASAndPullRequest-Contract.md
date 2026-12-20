# `02-SpaceEpochCASAndPullRequest` · 脏空间纪元门禁、事务租约消费 CAS/PR、`PERSONAL` 本人裁决硬锁与静态版本分享契约

> **零攻击面核心原则**：服务端对全云盘（`PERSONAL / DEPT / SHARED`）100% 盲存，**绝不解析任何 `md / xlsx / docx / pptx / 7z / zip` 文件内容**；同时通过**第 35 表 `uploadSessionID` 事务级 `rowWriteLockClause` 认领与 `space_type` 一致性核验**、**第 42 表 `rotation_required` 脏纪元写屏障**、**`PERSONAL` 盘 PR 本人裁决硬锁**及**第 34 表静态历史版本绑定分享**，在密文域构筑滴水不漏的状态机防越权边界。

## 对应未来源码文件（`Sources/ServerDrive/GitSyncAndPR/`）
- `DriveSpaceEpochCASService.swift` — 第 42 表 `drive_space_key_envelope` `rotation_required` 脏空间纪元门禁校验、4/8 槽位（`K_max = 2`）禁合并原子旋转 CAS 与脏位清零器（单文件 `<= 260` 行）
- `FileVersionCASCommitter.swift` — 事务内 `session.rowWriteLockClause` 消费第 35 表 `uploadSessionID` 租约（强验 `space_type` 一致防跨空间嫁接）、`expected_base_version` 原子升版与历史版本回滚器（单文件 `<= 320` 行）
- `DrivePullRequestBlindService.swift` — 第 43 表 `drive_pull_request` 租约消费创建、`listPullRequests`、防越权审核人校验（`PERSONAL` 盘硬锁仅 `author_user_id` 本人，排除 `ADMIN` 越权）与 `resolvePullRequest` 或签裁决服务（单文件 `<= 340` 行）
- `DriveShareLinkService.swift` — 第 34 表 `drive_share_link` 静态 `(bound_version_no, bound_space_epoch)` 创建、防爆破提取码核验签发只读 `X-LB-Capability`、显式吊销 `revokeShareLink` 与回收站即时拦截器（单文件 `<= 270` 行）
- `DriveHierarchyAndTrashService.swift` — 目录列表（隐藏 `WIKI_MEDIA / IM_*`）、新建文件夹、父链防环移动、级联移入回收站/还原/安全物理彻底删除服务（单文件 `<= 290` 行）

## Swift 6 公开接口契约
```swift
public enum DriveSyncServerError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case spaceAccessDenied
    case fileOrPullRequestNotFound
    /// 第 42 表 drive_space_key_envelope.rotation_required == true（员工离职/调岗或设备吊销后尚未旋转空间纪元，映射 HTTP 409 LB-EPOCH-DIRTY-409）。
    case epochRotationRequired(currentSpaceEpoch: UInt32)
    case spaceEpochCASConflict(currentSpaceEpoch: UInt32)
    case staleSpaceEpoch(submitted: UInt32, current: UInt32)
    /// 远端文件已被抢先升版（映射 HTTP 409 LB-DRIVE-CAS-409）：客户端据此拉取 Base 与最新主版执行本机 SecureBuffer 三路合并。
    case baseVersionAdvanced(latestVersion: Int, latestStorageUUID: UUID, latestEncryptedMeta: Data)
    /// uploadSessionID 不存在、已过期、已被消费，或上传租约的 space_type / dept_id 与目标文件不一致（封死跨空间嫁接 IM_EPHEMERAL_ATTACHMENT 删正式公文漏洞）。
    case uploadLeaseInvalidOrSpaceTypeMismatch
    case ineligibleReviewerSelected(userID: Int64)
    /// PERSONAL 个人云盘硬禁指定他人（含 ADMIN 超管）为 PR 审核人，亦硬禁 ADMIN 枚举或介入裁决他人 PERSONAL PR！
    case personalSpaceAdminOrOtherReviewerForbidden
    case callerNotAuthorizedReviewer
    case pullRequestAlreadyResolved(status: DrivePullRequestStatus)
    case cyclicFolderMoveRejected
    case crossSpaceMoveForbidden
    case shareLinkUnsupportedSpaceType(DriveSpaceType)
    case shareLinkNotFoundExpiredOrRevoked
    case shareLinkTargetFileTrashed
    case shareLinkInvalidAccessCode
    case shareLinkRateLimited
}

public protocol DriveGitLikeSyncCoordinating: Sendable {
    // MARK: - 第 42 表空间纪元脏位门禁与禁合并原子旋转 CAS
    /// 推进 DEPT 或 SHARED 空间纪元：仅当 MAX(space_epoch) == expectedPreviousEpoch 且目标空间全部脏行的 (dirty_since_epoch_ms == nil || dirty_since_epoch_ms! < directorySnapshotEpochMs) 时（严格小于 `<` 阻断同毫秒拉取设备目录后并发调岗/吊销 TOCTOU 穿透），
    /// 原子写入 expectedPreviousEpoch + 1 的全体成员 4/8 槽位洗牌信封并在同事务内将该空间全部行的 rotation_required 置为 FALSE, dirty_since_epoch_ms = NULL；并发或脏时间戳失配立即抛 .spaceEpochCASConflict（HTTP 409）。
    func rotateDriveSpaceEpochCAS(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        expectedPreviousEpoch: UInt32,
        directorySnapshotEpochMs: Int64,
        envelopesByMember: [UserFourSlotEnvelopeBatch],
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> UInt32

    func fetchDriveSpaceEnvelopeSlots(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        spaceEpoch: UInt32
    ) async throws(DriveSyncServerError) -> [ShuffledDeviceEnvelopeSlot]

    // MARK: - 强制事务消费 uploadSessionID 租约的乐观 CAS 升版与冲突 PR 全闭环
    /// 新建文件（fileID == nil, expectedBaseVersion == 0）或同步升版（fileID != nil）：
    /// ① 对 DEPT/SHARED 强验第 42 表 rotation_required == false 且 spaceEpoch == 最新纪元；
    /// ② 在同一事务内用 session.rowWriteLockClause 锁定第 35 表 uploadSessionID 租约行，强验 lease.status == 'COMPLETED'、claimed_at == nil、未过期、user_id == caller.userID、lease.space_type ∈ {.personal, .dept, .shared} 且 lease.space_type == targetSpaceType && lease.dept_id == targetDeptID，同事务原子置 claimed_at = epochMillis, status = 'CLAIMED'；
    /// ③ 强验 drive_file.current_version == expectedBaseVersion 原子递增版本并归档第 33 表 drive_file_version（升版必换全新 32B FileKey 与 storageBlobUUID）。
    func commitSyncCAS(
        caller: AuthenticatedGatewayContext,
        fileID: Int64?,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        uploadSessionID: UUID,
        expectedBaseVersion: Int,
        spaceEpoch: UInt32,
        newEncryptedMetaBlob: Data,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DriveFileDTO

    /// 列出合法 PR 审核人：当目标文件 spaceType == .personal 时恒仅返回 [author] 本人（0% 包含 ADMIN）；DEPT/SHARED 返回同时拥有该空间访问权与管理/负责身份的活跃成员。
    func listEligiblePRReviewers(
        caller: AuthenticatedGatewayContext,
        fileID: Int64
    ) async throws(DriveSyncServerError) -> [DriveEligibleReviewerDTO]

    /// 创建冲突合并请求（PR）：强制改收 uploadSessionID 在事务内 session.rowWriteLockClause 锁定认领第 35 表候选块租约，强验 lease.status == 'COMPLETED'、claimed_at == nil、未过期、user_id == caller.userID、lease.space_type ∈ {.personal, .dept, .shared} 且 lease.space_type == file.space_type && lease.dept_id == file.dept_id，同事务原子置 claimed_at = epochMillis, status = 'CLAIMED'（并将租约的 encrypted_meta_blob 原子拷入第 43 表 pr_encrypted_meta_blob 供审核端解密与模式 ② 跨纪元重封）；
    /// 对 PERSONAL 盘强制校验 selectedReviewerIDs == [caller.userID]（传入 ADMIN 或任何他人立即抛 .personalSpaceAdminOrOtherReviewerForbidden）。
    func createConflictPullRequest(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        baseVersion: Int,
        targetHeadVersion: Int,
        uploadSessionID: UUID,
        spaceEpoch: UInt32,
        encryptedConflictManifest: Data,
        selectedReviewerIDs: [Int64],
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DrivePullRequestDTO

    /// 查询 PR 列表：支持 spaceType == nil 全空间筛选；无论指定 .personal 或 spaceType == nil，PERSONAL 空间记录均硬锁 author_user_id == caller.userID（超管 ADMIN 亦无权列出他人个人盘 PR）；DEPT/SHARED 按空间可见性过滤。
    func listPullRequests(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType?,
        deptID: Int64?,
        fileID: Int64?,
        statusFilter: DrivePullRequestStatus?
    ) async throws(DriveSyncServerError) -> [DrivePullRequestDTO]

    /// 裁决冲突 PR（合并或驳回）：在 session.rowWriteLockClause 下同时锁定 drive_pull_request 与 drive_file；
    /// - PERSONAL 盘硬锁仅 reviewer.userID == pr.authorUserID 本人可裁决（彻底排除 ADMIN 越权裁决个人盘多端冲突！）；
    /// - DEPT/SHARED 验证 reviewer.userID ∈ selected_reviewer_ids（或拥有该空间合法访问权的管理员）；
    /// - 批准合并时：模式 ② 整版采纳要求非空 mergedEncryptedMetaBlob（由审核端解封 pr_encrypted_meta_blob 并以当前最新干净 SpaceEpochKey 重封）并直接切换至 prHeadStorageUUID（29B 块 AAD 解耦版本号零重传），同时调用 LocalPOSIXBlobStoring.blobByteSize(storageBlobUUID:) 查询物理密文大小并同步更新 drive_file.size_bytes 与第 33 表 drive_file_version.size_bytes；模式 ①/③ 传入 mergedUploadSessionID 在同事务内认领消费新合成块租约（强验 lease.status == 'COMPLETED'、claimed_at == nil、lease.space_type ∈ {.personal, .dept, .shared} 且空间一致并置 claimed_at = epochMillis, status = 'CLAIMED'），原子升版并将旧淘汰候选块移交安全擦除；驳回时置 .rejected 并回收候选块。
    func resolvePullRequest(
        reviewer: AuthenticatedGatewayContext,
        prID: Int64,
        acceptMerge: Bool,
        resolutionMode: DrivePRResolutionMode,
        expectedCurrentHeadVersion: Int,
        mergedSpaceEpoch: UInt32?,
        mergedUploadSessionID: UUID?,
        mergedEncryptedMetaBlob: Data?,
        encryptedReviewNote: Data,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DrivePullRequestDTO
}

public protocol DriveShareAndHierarchyManaging: Sendable {
    // MARK: - 第 34 表 drive_share_link 静态版本绑定分享公开协议
    /// 创建内部分享链接：显式校验 caller 对目标 fileID 具备所在空间读权限（PERSONAL 硬锁 owner_id == caller.userID，DEPT/SHARED 核验所属部门/空间可见性）且 drive_file.trashed == false（无权抛 .spaceAccessDenied，不存在或已移入回收站抛 .fileOrPullRequestNotFound）；仅允许 PERSONAL / DEPT / SHARED 三类正式云盘空间（对 .wikiMedia / .imAttachment / .imEphemeralAttachment 立即抛 .shareLinkUnsupportedSpaceType）；
    /// 强制校验客户端显式指定的静态版本号 boundVersionNo 在第 33 表中真实存在并固化 (boundVersionNo -> bound_version_no, space_epoch -> bound_space_epoch)（消除并发升版导致 URL #fileKey 与服务端绑定版本错配的 TOCTOU）；accessCode 非空时计算慢哈希存入 access_code_hash。
    func createShareLink(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        boundVersionNo: Int,
        accessCode: borrowing SecureBuffer,
        expireDuration: DurationSeconds,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DriveShareLinkDTO

    func listShareLinks(
        caller: AuthenticatedGatewayContext,
        fileID: Int64
    ) async throws(DriveSyncServerError) -> [DriveShareLinkDTO]

    /// 轨道二企业成员核验分享提取码（受 FineTargetRateLimiting FineRateLimitScope.driveShareAccessCode 300s/5次失败防爆破保护）、强验 caller 处于活跃登录态、revoked_at == nil、未过期且目标文件 trashed == false（移入回收站即时拦截！），
    /// 精准定位第 33 表静态历史版本 bound_version_no 的 storage_key 签发只读 X-LB-Capability 流票据并原子递增 download_count。
    func verifyShareLinkAndIssueDownloadCapability(
        caller: AuthenticatedGatewayContext,
        clientIP: String,
        token: String,
        accessCode: borrowing SecureBuffer,
        byteRange: ClosedRange<UInt64>?,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> IssuedStreamCapabilityDTO

    /// 显式吊销分享链接：置 revoked_at = epochMillis，后续换票立即拒绝。
    func revokeShareLink(
        caller: AuthenticatedGatewayContext,
        shareLinkID: Int64,
        epochMillis: Int64
    ) async throws(DriveSyncServerError)

    // MARK: - 目录树、防环移动、级联回收站与历史版本回滚
    func listDirectoryItems(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        trashed: Bool
    ) async throws(DriveSyncServerError) -> [DriveFileDTO]

    func createFolder(
        caller: AuthenticatedGatewayContext,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        spaceEpoch: UInt32,
        encryptedMetaBlob: Data,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DriveFileDTO

    func moveNodePreventingCycle(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        targetParentFolderID: Int64?,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DriveFileDTO

    func trashSubtree(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        epochMillis: Int64
    ) async throws(DriveSyncServerError)

    func restoreTrashedSubtree(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        epochMillis: Int64
    ) async throws(DriveSyncServerError)

    func permanentlyDeleteTrashedSubtree(
        caller: AuthenticatedGatewayContext,
        fileID: Int64
    ) async throws(DriveSyncServerError)

    func listFileVersions(
        caller: AuthenticatedGatewayContext,
        fileID: Int64
    ) async throws(DriveSyncServerError) -> [DriveFileVersionDTO]

    func rollbackFileToVersionCAS(
        caller: AuthenticatedGatewayContext,
        fileID: Int64,
        targetVersionNo: Int,
        expectedCurrentVersion: Int,
        currentSpaceEpoch: UInt32,
        rewrappedEncryptedMetaBlob: Data,
        epochMillis: Int64
    ) async throws(DriveSyncServerError) -> DriveFileDTO
}
```

## 前置条件与安全不变量
- **第 35 表租约消费防跨空间块嫁接不变量**：客户端绝不能向 `commitSyncCAS` 或 `createConflictPullRequest` 裸传任意 `storageBlobUUID`！服务端必须接收 `uploadSessionID: UUID`，在 `session.rowWriteLockClause` 行锁内单次原子消费第 35 表租约并强制比对 `lease.space_type == file.space_type && lease.dept_id == file.dept_id`，从物理根源封死恶意客户端将 `IM_EPHEMERAL_ATTACHMENT` 的块 UUID 嫁接至 `SHARED` 公文、再点击「结束临时聊天」连坐销毁企业公文的高危越界漏洞。
- **脏空间纪元屏障与静态版本分享防偷看不变量**：员工跨部门调岗或离职置位第 42 表 `rotation_required = TRUE` 后，原空间一切升版与新建请求均返回 `.epochRotationRequired` 直至在线端旋转 `SpaceEpochKey`；分享链接固化静态 `bound_version_no`，而后续每一次升版均强制更换全新 `32B FileKey`，调岗前获取旧 `#fileKey` 分享链的员工永无可能查看调岗后的后续新版本，且文件移入回收站或调用 `revokeShareLink` 后即时断流。
- **`PERSONAL` 个人盘零超管越权不变量**：`PERSONAL` 盘的多端离线并发冲突 PR 仅服务于员工本人跨设备裁决，`selected_reviewer_ids`、`listPullRequests` 与 `resolvePullRequest` 三道门禁硬编码锁死 `caller.userID == author_user_id`，任何 `ADMIN` 角色均被 `.personalSpaceAdminOrOtherReviewerForbidden` 100% 拦截。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`accessCode` 提取码借用于锁页 `SecureBuffer`，完成哈希生成或常数时间核验后立即 `zeroizeNow()`；`encryptedMetaBlob`、`encryptedConflictManifest` 与 `encryptedReviewNote` 全程 `[L3 E2EE]` 盲存，服务端 0 明文驻留。
- **离线单元测试注入边界**：使用 `Swift Testing` 验证 ① 拿 `IM_EPHEMERAL_ATTACHMENT` 的 `uploadSessionID` 提交至 `SHARED` 文件 `commitSyncCAS` 100% 抛 `.uploadLeaseInvalidOrSpaceTypeMismatch`；② `ADMIN` 尝试读取或调用 `resolvePullRequest` 裁决普通员工 `PERSONAL` 盘 PR 100% 抛 `.personalSpaceAdminOrOtherReviewerForbidden`；③ 创建绑定 `v1` 的分享链后文件升版至 `v2`，分享链换取的 `X-LB-Capability` 依然严格指向 `v1` 的 `storageBlobUUID`，将文件移入回收站或调用 `revokeShareLink` 后换票立即拒绝。
