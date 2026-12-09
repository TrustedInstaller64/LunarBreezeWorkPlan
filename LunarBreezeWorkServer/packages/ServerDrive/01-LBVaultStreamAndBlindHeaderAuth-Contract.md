# `01-LBVaultStreamAndBlindHeaderAuth` · 本地加密 POSIX 卷 `.lbvault` 流式存储与分级盲签契约

## 对应未来源码文件（`Sources/ServerDrive/`）
- `LocalPOSIXBlobBackend.swift` — **服务端唯一物理块存储引擎**：基于本地 LUKS2 加密 POSIX 挂载卷的两级哈希目录 `blobs/ab/cd/<uuid>.lbvault`、`.part` 写入 `fsync` 原子 `rename`、`pread` 亚毫秒级 `Range` 读取与 `unlink` 前首块魔数/元数据区零字节覆写器
- `BlindStreamAccessVerifier.swift` — 针对 `PERSONAL / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` 强制校验 `X-LB-Blind-Pubkey / Ts / Sig` 三头的零 `user_id` 日志鉴权器
- `ChunkedLBVaultStreamService.swift` — `Hummingbird 2` `AsyncSequence<ByteBuffer>` 零缓冲流式校验（含白名单透明 `zstd` 压缩描述符头校验）与 HTTP `Range` 读取器
- `DriveHierarchyAndTrashService.swift` — 目录移动防环、同名版本递增、级联回收站还原/物理覆写硬删器
- `OnlyOfficeDeptSharedBridge.swift` — 仅限 `DEPT / SHARED` 空间的短期签名票据与回调保存器（硬拦截 `PERSONAL` 与 `IM_*`）
- `DriveController.swift` — `/api/drive/*` 与 `/api/onlyoffice/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerDriveError: Error, Sendable, Equatable {
    case spaceQuotaOrChunkLimitExceeded
    case invalidLBVEFrameOrChunkAAD
    case blindSignatureRequiredForPrivateOrIMSpace
    case blindSignatureVerificationFailed
    case cyclicFolderMoveRejected
    case personalOrIMSpaceOnlyOfficeForbidden
    case wikiMediaCrossSpaceAccessDenied
    case nonEphemeralSpacePurgeRejected
}

public protocol LocalPOSIXBlobStoring: Sendable {
    func writeChunkPart(fileUUID: UUID, chunkIndex: Int, stream: AsyncSequence<ByteBuffer, any Error>) async throws
    func finalizeAtomicRename(fileUUID: UUID, totalChunks: Int) async throws
    func readByteRange(fileUUID: UUID, range: ClosedRange<UInt64>) async throws -> ByteBuffer
    func createHardlinkForBackupSnapshot(fileUUID: UUID, snapshotDirectory: URL) async throws
    func secureHeaderOverwriteAndUnlink(fileUUID: UUID) async throws
}

public protocol EncryptedDriveManaging: Sendable {
    public static var maxFileBytes: UInt64 { get } // 2_147_483_648 (2 GiB)
    public static var maxChunkCount: Int { get }   // 4096

    func verifyBlindStreamAccess(headers: BlindStorageAuthHeaders, method: String, path: String, lbveHeaderSHA384: Data) async throws(ServerDriveError)
    func moveNodePreventingCycle(callerUserID: Int64, fileID: Int64, targetFolderID: Int64?) async throws(ServerDriveError)
    /// 供独立临时聊天结束时调用：在 SQL 与文件系统双重强校验 space_type == .imEphemeralAttachment，否则立即抛 .nonEphemeralSpacePurgeRejected！
    func purgeEphemeralChatBlobsStrictly(ephemeralFileUUIDs: [UUID]) async throws(ServerDriveError)
    func issueOnlyOfficeTicket(callerUserID: Int64, fileID: Int64) async throws(ServerDriveError) -> Data
}
```

## 前置条件与安全不变量
- **仅本地加密 POSIX 卷与零内存堆积不变量**：不引入任何外部 S3 依赖，`pread` 直通 Linux Page Cache（`< 0.2ms` 随机定位），单并发 `2GB` 流式上传/下载堆内存恒 `< 8~16MB`。
- **空间分级鉴权与物理防误删不变量**：`PERSONAL / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` 强制走盲签通道（访问日志 0 `user_id`）且 100% 拒绝 OnlyOffice 票据；`purgeEphemeralChatBlobsStrictly` 物理拒绝触碰任何非 `IM_EPHEMERAL_ATTACHMENT` 文件。

## 零明文清零责任与可测试注入点
- **物理硬删**：回收站彻底删除、版本淘汰或独立临时会话结束清理 `IM_EPHEMERAL_ATTACHMENT` 时调用 `secureHeaderOverwriteAndUnlink`，先覆写首块魔数头与元数据区并 `fsync` 再 `unlink`。
- **测试注入边界**：注入内存版 `LocalPOSIXBlobStoring` Mock，测试 ① 把父目录移入子孙目录 100% 抛 `.cyclicFolderMoveRejected`；② `PERSONAL` 与 `IM_*` 文件请求 OnlyOffice 票据 100% 拒绝；③ 篡改 `X-LB-Blind-Sig` 1 比特 100% 拦截。
