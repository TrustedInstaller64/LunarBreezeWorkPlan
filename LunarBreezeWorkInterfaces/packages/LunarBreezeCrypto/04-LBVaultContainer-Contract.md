# `04-LBVaultContainer` · `.lbvault` (`LBVE`) 统一流式加密容器契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/VaultContainer/`）
- `VaultMetaDescriptor.swift` — 加密头内层元数据（真实文件名、扩展名、MIME、原总长、总块数、SHA-384）
- `LBVaultHeader.swift` — `39B` 明文魔数头（`LBVE` + 版本 + 套件 + 分块位移 + `32B FileSalt`）与加密头编解码
- `LBVaultChunkNonce.swift` — 确定性块 Nonce（`Prefix 4B || UInt64BE(chunkIndex)`）与块级 AAD 构造器
- `LBVaultStreamWriter.swift` — 顺序流式分块加密写入器（默认 `1MB` / `4MB`，内存恒定 `< 16MB`）
- `LBVaultStreamReader.swift` — 顺序与 Range 随机定位分块验签解密读取器

## Swift 6 公开接口契约
```swift
public enum VaultCompressionCodec: UInt8, Codable, Sendable {
    case none = 0x00
    /// 云盘白名单未压缩源文件（.log/.csv/.json/.txt/.wav/.bmp/.tsv/.xml/.md 等）分块透明压缩。
    case zstdChunked = 0x01
    /// 管理员全库离线冷备份包极限重压缩（zstd --ultra level 22 或 LZMA2 / 7z）。
    case lzma2OrZstdUltraColdArchive = 0x02
}

public struct VaultMetaDescriptor: Codable, Sendable, Equatable {
    public let originalFilename: String
    public let fileExtension: String
    public let mimeType: String
    public let compressionCodec: VaultCompressionCodec
    public let plaintextByteCount: UInt64
    public let totalChunks: UInt64
    public let plaintextSHA384: Data // 48B（压缩前原始明文完整性哈希）
}

public struct LBVaultHeader: Sendable, Equatable {
    public static let magic: [UInt8] = [0x4C, 0x42, 0x56, 0x45] // "LBVE"
    public let formatVersion: UInt8
    public let cipherSuite: CryptoCipherSuite
    public let chunkSizeShift: UInt8 // 20 = 1MB, 22 = 4MB
    public let fileSalt: Data        // 32B
    public var chunkPlaintextSize: Int { 1 << Int(chunkSizeShift) }
}

public struct LBVaultChunkIdentity: Sendable, Equatable {
    public let fileUUID: UUID
    public let fileVersion: UInt32
    public let chunkIndex: UInt64
    public let isFinalChunk: Bool
    public var associatedData: Data { get } // 29B 固定大端字节序
}

public protocol LBVaultStreamWriting: Sendable {
    func encodeHeader(
        meta: VaultMetaDescriptor,
        fileKey: borrowing SecureBuffer,
        chunkSizeShift: UInt8,
        suite: CryptoCipherSuite
    ) throws(CryptoError) -> (header: LBVaultHeader, serializedPrefix: Data)

    func encryptChunk(
        plaintext: borrowing SecureBuffer,
        header: LBVaultHeader,
        identity: LBVaultChunkIdentity,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> Data
}

public protocol LBVaultStreamReading: Sendable {
    func decodeHeader(
        prefixBytes: Data,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> (header: LBVaultHeader, meta: VaultMetaDescriptor)

    func decryptChunk(
        frameBytes: Data,
        header: LBVaultHeader,
        identity: LBVaultChunkIdentity,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> SecureBuffer
}
```

## 安全不变量与测试契约
- 物理磁盘文件名永远仅为随机 `UUID.lbvault`，绝不暴露原始文件名或扩展名。
- **透明压缩顺序与白名单不变量**：仅当原文件扩展名/MIME 命中未压缩白名单（`.log / .csv / .json / .txt / .wav / .bmp / .tsv / .xml / .md`）时启用 `.zstdChunked`（已压缩的音视频/图像/Office ZIP 容器恒为 `.none`）；必须严格按「单块明文 -> `SecureBuffer` 内 `zstd` 压缩 -> 硬件 `AES-256-GCM` 块加密」顺序执行，解压时硬限制单块膨胀后尺寸 `<= header.chunkPlaintextSize` 防块级解压炸弹。
- `LBVaultStreamTests` 必测：分块乱序调包、跨文件嫁接、末尾截断（`isFinalChunk` 篡改）、`Range` 随机定位中间分块解码及透明 `zstd` 分块往返校验，全部异常必须精准抛出 `.authenticationTagMismatch` 或 `.decompressionLimitExceeded`。
