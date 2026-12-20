# `01-SpaceTreeAndChunkUpload` · 三层空间、脏纪元旋转冷备追加与 `X-LB-Capability` 租约续传契约

## 对应未来源码文件（`Sources/LunarBreezeDrive/Public/`、`Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Public/DriveModule.swift` — 实现 `FeatureModuleContract`（`.drive`），响应 `AppRoute.driveSpace` 与 `AppRoute.drivePullRequest`
- `Public/DriveClientError.swift` — 云盘客户端编译级错误枚举（零跨网 `Codable` 定义）
- `Stores/DriveBrowserStore.swift` — 三层空间目录树解密、馈入 `ProtectedMemorySearchIndex`、防环移动与级联回收站管理
- `Stores/ChunkTransferStore.swift` — 写前 `rotationRequired` 脏纪元自愈 + `ColdBackupHybridPublicKey` `append-cas` 冷备帧追加、以及 `uploadSessionID` 租约 + 短期 `X-LB-Capability` Header + `X-LB-Chunk-SHA384` 分片断点续传协调器
- `Views/DriveBrowserView.swift`、`Views/DriveTrashView.swift`、`Components/TransferProgressOverlay.swift`

## Swift 6 公开接口契约
```swift
public enum DriveClientError: Error, Sendable, Equatable {
    case hiddenSpaceDirectBrowseForbidden(DriveSpaceType)
    case cyclicOrCrossSpaceMoveRejected
    case epochRotationCASExhausted
    case coldBackupAppendFailed
    case uploadLeaseExpiredOrMissing(UUID)
    case chunkIntegrityMismatch(chunkIndex: Int)
    case crossVolumeOrSymlinkCheckoutBlocked
    case hotWorkingSetQuotaExceeded(limitBytes: Int64)
    case personalSpaceReviewerMustBeSelf
    case documentMergeFailed(DocumentMergeError)
    case storageFailed(StorageError)
    case exportFailed(ExportError)
    case cryptoFailed(CryptoError)
    case network(NetworkError)
}

@MainActor
public protocol DriveSpaceOperating {
    /// 仅允许浏览 .shared / .dept / .personal（严禁传入 .wikiMedia / .imAttachment / .imEphemeralAttachment 私有隔离空间）。
    func listFiles(
        space: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        trashed: Bool
    ) async throws(DriveClientError) -> [DriveFileDTO]

    /// 写操作前置脏纪元门禁检查：
    /// 若目标 SHARED / DEPT 空间命中 rotationRequired == true（或写请求返回 DomainErrorCode.epochRotationRequired），
    /// 客户端必须先执行禁合并 409 CAS 旋转生成全新 SpaceEpochKey（4/8 槽位洗牌封装），
    /// 随后立即使用本机缓存的只加密公钥 ColdBackupHybridPublicKey (1600B) 单向封装新空间纪元帧，调用 /api/auth/cold-backup/append-cas（校验 expectedKeyBackupVersion 乐观锁 CAS，409 按帧头去重重试）静默追加冷备，全程免输入 24 词助记词。
    func ensureCleanSpaceEpochForWrite(
        space: DriveSpaceType,
        deptID: Int64?
    ) async throws(DriveClientError) -> UInt32

    func createFolder(
        space: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        name: String
    ) async throws(DriveClientError) -> DriveFileDTO

    /// 禁止跨空间移动或将文件夹移入自身/下级子目录（防环形死锁）。
    func moveItem(
        fileID: Int64,
        toParentFolderID: Int64?
    ) async throws(DriveClientError)

    func trashItem(fileID: Int64) async throws(DriveClientError)
    func restoreSubtree(fileID: Int64) async throws(DriveClientError)
    func permanentlyDelete(fileID: Int64) async throws(DriveClientError)

    /// 分片加密上传至暂存租约（chunks/init -> PUT chunks/{uploadSessionID}/{idx} -> complete）：
    /// 全程先通过写前脏纪元检查并用 SpaceEpochKey 封装 encryptedMetaBlob，再经轨道二申请 DriveChunkStateDTO 维护 uploadSessionID 租约，在轨道三 PUT 请求注入短期 X-LB-Capability Header（exp <= 300s，临期自动续签）与 X-LB-Chunk-SHA384 Header，返回已封尾的租约状态供新文件落库、sync-cas 升版或创建冲突 PR 原子消费。
    func stageEncryptedVaultUpload(
        localPlaintextURL: URL,
        space: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        expectedBaseVersion: Int?,
        freshFileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(DriveClientError) -> DriveChunkStateDTO

    /// 纯锁页内存零落盘分片加密上传至暂存租约（支撑端侧三路合并/PR 合成/压缩包重打包结果零明文落盘直接获取已封尾的 uploadSessionID 租约）。
    func stageEncryptedVaultBufferUpload(
        plaintext: borrowing SecureBuffer,
        space: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        expectedBaseVersion: Int?,
        freshFileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(DriveClientError) -> DriveChunkStateDTO

    func enqueueEncryptedUpload(
        localURL: URL,
        space: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(DriveClientError) -> DriveFileDTO
}
```

## 前置条件与安全不变量
- **脏纪元写屏障 + 单向增量冷备闭环不变量**：员工离职、调岗或子设备吊销会将受影响空间置为 `rotationRequired = true`；客户端任何写操作前（或捕获 `LB-EPOCH-DIRTY-409` 时）必须先完成禁合并 `SpaceEpochKey` 旋转，并用 `UserDTO.coldBackupKEMPublicKey`（`ColdBackupHybridPublicKey`）经 `/api/auth/cold-backup/append-cas` 静默追加冷备帧后方可继续提交文件元数据，确保全丢机用 24 词恢复时 100% 不丢失任何新轮换纪元。
- **统一 `X-LB-Capability` 流票据与 `uploadSessionID` 租约不变量**：全数据面分片上传与流下载**统一凭短期 `X-LB-Capability` Header 鉴权（PUT 分片强制附带 `X-LB-Chunk-SHA384` 校验头）**，严禁使用任何旧式自定义流公钥签名头，亦严禁将票据拼入 URL Query；白名单源文件（`.log/.csv/.json/.txt/.wav/.bmp/.md` 等）按 `<= 128KB` 锁页 `zstd` 分块透明压缩（高熵块自动直通 `.none`，免块内填充）后直接以 `29B` 物理块 AAD 加密分块流式上传（单文件上限 `2 GiB / 4096` 片，内存峰值 `< 16 MiB`）。
- **隐藏空间隔离与目录无环不变量**：`listFiles` 对 `.wikiMedia / .imAttachment / .imEphemeralAttachment` 恒在本地前置抛出 `.hiddenSpaceDirectBrowseForbidden`；`moveItem` 禁止跨 `DriveSpaceType` 或移入子孙节点。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`stageEncryptedVaultUpload` / `stageEncryptedVaultBufferUpload` / `enqueueEncryptedUpload` 为每个新文件生成的随机 `32B FileKey` 与 `zstd` 块压缩缓冲全程驻留于 `SecureBuffer`，在用 `SpaceEpochKey` 封装完 `encryptedMetaBlob` 并封尾分片流后的 `defer` 块内立即 `zeroizeNow()`；解密出的目录树文件名仅注入锁页 `ProtectedMemorySearchIndex`（锁屏 `< 5ms` 零化）。
- **离线单元测试注入边界**：`DriveSpaceAndChunkUploadTests` 注入 Mock `EncryptedTransporting` 与 `FileChunkTransferring`，断言 ① 空间处于 `rotationRequired = true` 时上传文件必先触发 `SpaceEpoch` 旋转与 `cold-backup/append-cas`；② 全部 `PUT /api/drive/chunks/{uploadSessionID}/{idx}` 请求头 100% 携带 `X-LB-Capability` 与 `X-LB-Chunk-SHA384` 且 URL Query 零敏感令牌；③ 锁屏零化世代号递增时正在上传的分片流立即中止抹零。
