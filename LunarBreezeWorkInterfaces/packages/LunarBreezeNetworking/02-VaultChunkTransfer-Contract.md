# `02-VaultChunkTransfer` · 统一 `X-LB-Capability` `2GB` `.lbvault` 分片续传与多源密文流拉取契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/HTTP/`）
- `CapabilityHeaderInjector.swift` — 全数据面统一短期 `X-LB-Capability` 与分片 `X-LB-Chunk-SHA384` HTTP Header 注入器（内置 URL Query 零票据污染守卫）
- `LBVaultChunkUploader.swift` — `init -> PUT chunk/{idx} -> complete` 断点续传流式加密上传器（单文件上限 `2GB / 4096` 片，支持云盘白名单透明锁页 `zstd` 压缩与 IM 附件 `imObjectProofHMAC` 提取）
- `LBVaultChunkDownloader.swift` — 云盘当前版 Range 块、历史 `versionNo` 版本流、冲突 PR `prID` 候选块流及 IM `objectProofHMAC` 换票下载器

## Swift 6 公开接口契约
```swift
public struct ChunkTransferProgress: Sendable, Equatable {
    public let transferID: String
    public let completedChunks: Int
    public let totalChunks: Int
    public let transferredBytes: UInt64
    public let totalBytes: UInt64
    public init(transferID: String, completedChunks: Int, totalChunks: Int, transferredBytes: UInt64, totalBytes: UInt64)
}

/// 轨道二控制面签发的短期（TTL <= 300s）轨道三流网关访问能力凭证。
public struct ShortTermStreamCapability: Sendable, Equatable {
    public let storageBlobUUID: UUID
    /// 仅允许置于 HTTP Header `X-LB-Capability`，代码级硬禁拼入 URL Query 参数！
    public let capabilityToken: String
    public let expiresAtEpochMs: Int64
    public init(storageBlobUUID: UUID, capabilityToken: String, expiresAtEpochMs: Int64)
}

/// IM 附件上传加密数据源（支持语音条纯内存 .lbvault 字节或本地加密缓存文件 URL）。
public enum IMAttachmentVaultSource: Sendable, Equatable {
    case inMemoryVault(Data)
    case localEncryptedVaultFile(URL)
}

public protocol FileChunkTransferring: Sendable {
    /// 云盘两阶段租约流式分块上传（init 获取 DriveChunkStateDTO.capabilityToken 与 storageBlobUUID -> PUT 携带 X-LB-Capability + X-LB-Chunk-SHA384 -> complete 封尾返回 DriveChunkStateDTO 租约供 L3 发起 commitSyncCAS 或创建冲突 PR，不越权直接落库）。
    func uploadEncryptedVault(
        localPlaintextURL: URL,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        expectedBaseVersion: Int?,
        encryptedMetaBlob: Data,
        fileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(NetworkError) -> DriveChunkStateDTO

    /// 云盘纯锁页内存零落盘两阶段分片上传（支撑端侧三路合并/PR 合成/压缩包重打包结果零明文落盘直接获取已封尾的 uploadSessionID 租约）。
    func uploadEncryptedVaultFromBuffer(
        plaintext: borrowing SecureBuffer,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        parentFolderID: Int64?,
        expectedBaseVersion: Int?,
        encryptedMetaBlob: Data,
        fileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(NetworkError) -> DriveChunkStateDTO

    /// Wiki 私有配图（.wikiMedia）纯锁页内存零落盘上传：绑定所属 wikiSpaceID 申请租约，以服务端分配的 storageBlobUUID 构造 55B/29B AAD 加密并经轨道二 complete 提交 32B fileKey 交服务端 L4 封存。
    func uploadWikiMediaVault(
        wikiSpaceID: Int64,
        imagePlaintext: borrowing SecureBuffer,
        filename: String,
        mimeType: String,
        fileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(NetworkError) -> DriveFileDTO

    /// IM 附件/异步语音条第 1 步：预先向服务端申请分配权威 storageBlobUUID 与 imObjectProofHMAC 租约（供发送端据此绑定 55B/29B AAD 封出 .lbvault，彻底根除先封包后拿 UUID 的 AAD 因果死锁）。
    func allocateIMAttachmentUploadLease(
        spaceType: DriveSpaceType,
        totalSizeBytes: Int64,
        totalChunks: Int
    ) async throws(NetworkError) -> DriveChunkStateDTO

    /// IM 持久/临时附件（.imAttachment / .imEphemeralAttachment）第 2 步流式上传：基于已分配 lease 上传绑定了 lease.storageBlobUUID 的 .lbvault 字节并完成转正。
    func uploadIMAttachmentVault(
        lease: DriveChunkStateDTO,
        source: IMAttachmentVaultSource,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(NetworkError) -> DriveChunkStateDTO

    /// 凭 IM E2EE 消息内嵌的 AttachmentCapabilityEmbed（storageBlobUUID + spaceType + objectProofHMAC）零查归属表换取 300s 下载 X-LB-Capability 流票据。
    func exchangeIMAttachmentDownloadCapability(
        embed: AttachmentCapabilityEmbed
    ) async throws(NetworkError) -> ShortTermStreamCapability

    /// 按 HTTP Range 下载云盘当前版本或已换票能力流的指定密文字节区间（支撑 lbvault:// O(1) 拖动播放与缩略预览）。
    func downloadChunkRange(
        fileID: Int64?,
        capability: ShortTermStreamCapability?,
        byteRange: ClosedRange<UInt64>
    ) async throws(NetworkError) -> Data

    /// 流式下载云盘指定历史版本（versionNo）的 .lbvault 密文块（支撑三路合并 Base 拉取、版本回溯与静态版本分享链接预览）。
    func downloadHistoricalVersionStream(
        fileID: Int64,
        versionNo: Int,
        byteRange: ClosedRange<UInt64>?,
        onEncryptedChunk: @Sendable (Data) async throws -> Void
    ) async throws(NetworkError) -> DriveFileVersionDTO

    /// 流式下载云盘冲突合并请求（prID）的候选 prHeadStorageUUID .lbvault 密文块（支撑桌面/手机端管理人员三模 PR 裁决）。
    func downloadPRCandidateStream(
        prID: Int64,
        byteRange: ClosedRange<UInt64>?,
        onEncryptedChunk: @Sendable (Data) async throws -> Void
    ) async throws(NetworkError) -> UUID
}
```

## 前置条件与安全不变量
- **全数据面统一 `X-LB-Capability` 与零 URL Query 泄露不变量**：全三层云盘、历史版本、PR 候选块、Wiki 媒体及 IM 持久/临时附件的轨道三二进制流请求**100% 统一通过 HTTP Header `X-LB-Capability` 鉴权**（分片上传同步携带 `X-LB-Chunk-SHA384`）；`CapabilityHeaderInjector` 在发包前强制断言 `url.query == nil`（或不含任何 `token/cap/sid` 字样），若发现票据被拼入 URL Query 立即阻断并抛 `.capabilityInQueryForbidden`，彻底杜绝网关日志泄露流票据。
- **恒定 `< 16MB` 流式内存与 `29B` 块 AAD 绑定不变量**：严禁将整份大文件 Base64 编码或一次性读入内存；上传按 `4,194,304` 字节（`4MB`）分片流式读取，结合 `DriveChunkStateDTO.storageBlobUUID` 构造不可变 `29B` `LBVaultChunkIdentity` AAD 加密直传，断网重连根据 `uploadedChunkIndices` 仅续传缺失分片。
- **IM 附件零归属换票不变量**：接收端下载聊天附件/语音条时，仅提交 `AttachmentCapabilityEmbed` 内的 `(storageBlobUUID, spaceType, objectProofHMAC)` 换取 `TTL <= 300s` 的 `ShortTermStreamCapability`，服务端全程无需建立或查询发送者-附件归属关系表。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`uploadEncryptedVault` / `uploadEncryptedVaultFromBuffer` 每读取或切片 `4MB` 明文块进入 `SecureBuffer` 完成可选锁页 `zstd` 压缩与 `.lbvault` 块加密后，在当前分片循环 `defer` 内立即 `zeroizeNow()`；`ShortTermStreamCapability` 仅驻留内存并在流传输结束或锁屏零化时清空。
- **离线单元测试注入边界**：`VaultChunkTransferTests` 通过 Mock 流网关拦截请求头，断言 ① 全空间上传/历史版本下载/PR 候选下载/IM 附件换票下载 100% 携带 `X-LB-Capability` Header 且 URL Query 零敏感参数；② 模拟第 `3/8` 片断网后重连仅补传 `3..7` 片；③ 分片 `X-LB-Chunk-SHA384` 篡改 1 字节精准返回 `.chunkDigestMismatch`。
