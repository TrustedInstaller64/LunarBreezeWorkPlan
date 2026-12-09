# `02-VaultChunkTransfer` · 2GB `.lbvault` 分片断点续传契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/HTTP/`）
- `LBVaultChunkUploader.swift` — `init -> chunk/{idx} -> complete` 断点续传上传器（上限 `2GB / 4096` 片）
- `LBVaultChunkDownloader.swift` — 全量流式与 HTTP `Range` 单块下载器
- `BlindStorageHeaderInjector.swift` — 针对 `.personal / .imAttachment / .imEphemeralAttachment` 空间强制注入 `X-LB-Blind-Pubkey / Ts / Sig` 无状态盲化鉴权头（服务端本地加密 POSIX 流网关日志零 `user_id` 暴露）

## Swift 6 公开接口契约
```swift
public struct ChunkTransferProgress: Sendable, Equatable {
    public let uploadOrFileID: String
    public let completedChunks: Int
    public let totalChunks: Int
    public let transferredBytes: UInt64
    public let totalBytes: UInt64
}

public protocol FileChunkTransferring: Sendable {
    func uploadEncryptedVault(
        localPlaintextURL: URL,
        spaceType: DriveSpaceType,
        parentFolderID: Int64?,
        fileKey: borrowing SecureBuffer,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(NetworkError) -> DriveFileDTO

    func downloadChunkRange(
        fileID: Int64,
        byteRange: ClosedRange<UInt64>
    ) async throws(NetworkError) -> Data
}
```

## 性能与隐私不变量
- 严禁 Base64 包装或全文件读入内存；分片尺寸默认 `4,194,304` 字节（`4MB`），并发上传/下载内存峰值恒定 `< 16MB`。
- 当目标空间为 `.personal / .imAttachment / .imEphemeralAttachment` 时，自动切换 `BlindedUploadAuthenticator` 三头无状态签名直传本地加密 POSIX 流网关，绝不在 URL Query 或 Header 中携带明文 `user_id` 或主会话 `sid`。
