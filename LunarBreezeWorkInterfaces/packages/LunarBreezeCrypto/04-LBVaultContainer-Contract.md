# `04-LBVaultContainer` · `.lbvault` (`LBVE`) 统一流式加密容器契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/VaultContainer/`）
- `VaultMetaDescriptor.swift` — 加密头内层元数据（真实文件名、扩展名、MIME、原总长、总块数、SHA-384 及 `<= 32KB` 变长分块物理偏移表 `chunkByteOffsets`）
- `LBVaultHeader.swift` — `39B` 明文魔数头（`LBVE` + 版本 + 套件 + 分块位移 + `32B FileSalt`）与加密头编解码
- `LBVaultChunkNonce.swift` — 跨四栈锁死子密钥公式（`HKDF-SHA384("LBVE-CHUNK-V1")`）、确定性块 Nonce（`Prefix 4B || UInt64BE(chunkIndex)`）与解耦逻辑版本号的 **`29B` 物理块级 AAD**
- `LBVaultStreamWriter.swift` — 顺序流式分块加密写入器（每块帧前缀 `4B frameLen`，支持 `0B` 空文件封尾帧，内存恒定 `< 16MB`）
- `LBVaultStreamReader.swift` — 顺序与基于 `chunkByteOffsets` 的 `O(1)` Range 随机定位分块验签解密读取器

## Swift 6 公开接口契约
```swift
public enum VaultCompressionCodec: UInt8, Codable, Sendable {
    case none = 0x00
    /// 云盘白名单未压缩源文件（.log/.csv/.json/.txt/.wav/.bmp/.tsv/.xml/.md 等）分块透明压缩（遇单块高熵自动回退 .none）。
    case zstdChunked = 0x01
    /// 管理员全库离线冷备密文域外层归档压缩（zstd --ultra）。
    case zstdUltraCipherArchive = 0x02
}

public struct VaultMetaDescriptor: Codable, Sendable, Equatable {
    public static let maxOffsetTableBytes = 32_768 // 4096 块 * 8B = 32KB
    public let originalFilename: String
    public let fileExtension: String
    public let mimeType: String
    public let compressionCodec: VaultCompressionCodec
    public let plaintextByteCount: UInt64
    public let totalChunks: UInt64
    /// 每块密文帧在 .lbvault 流中的物理起始字节偏移（<= 4096 项）；头部 MetaCiphertext 强制采用跨四栈确定性大端二进制序列化（本表固定占 totalChunks * 8B UInt64BE <= 32KB，彻底消除变长 JSON 自指偏移漂移）。
    public let chunkByteOffsets: [UInt64]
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

/// 绑定不可变物理 storageBlobUUID 的块级身份（彻底解耦逻辑 file_id / fileVersion，确保 PR 整版采纳与历史版本回滚 O(1) 指针切换 100% 验签通过）。
public struct LBVaultChunkIdentity: Sendable, Equatable {
    public let storageBlobUUID: UUID            // 16B 物理 .lbvault UUID
    public let plainChunkByteCount: UInt32      // 4B 该块解压后精确明文字节数（<= chunkPlaintextSize，AEAD 硬件防炸弹；0B 空文件为 0）
    public let chunkIndex: UInt64               // 8B 块序号
    public let isFinalChunk: Bool               // 打包至末尾 1B flags bit0
    public let perChunkCodec: VaultCompressionCodec // 打包至末尾 1B flags bit1..3
    /// 恒定 29B 大端字节序：storageBlobUUID(16B) || plainChunkByteCount(4B) || chunkIndex(8B) || flags(1B)
    public var associatedData: Data { get }

    /// 混合高熵块随机 Range 读取确定性还原器：因写入端仅在 compressed.count < raw.count 时启用 .zstdChunked（>= 自动回退 .none 且无块内填充），
    /// 读取端恒按 (plainChunkByteCount > 0 && cipherByteCount < Int(plainChunkByteCount)) ? .zstdChunked : .none 唯一还原 perChunkCodec。
    public static func inferPerChunkCodec(
        metaCodec: VaultCompressionCodec,
        plainChunkByteCount: UInt32,
        cipherByteCount: Int
    ) -> VaultCompressionCodec
}

public protocol LBVaultStreamWriting: Sendable {
    /// 输出首片头部精确二进制布局：39B LBVaultHeader || UInt32BE(metaCipherAndTagLen) || MetaCiphertext || 16B MetaTag。
    /// 必须使用独立域分离 HKDF-SHA384(IKM: fileKey, Salt: header.fileSalt, Info: "LBVE-META-V1", L: 44) 派生专用 (32B metaKey, 12B metaNonce)，
    /// 并以 55B (39B LBVaultHeader || 16B storageBlobUUID) 作为 Meta AAD 封装 VaultMetaDescriptor（彻底杜绝与 chunkIndex=0 数据块发生 AES-256-GCM Nonce Reuse）。
    func encodeHeader(
        meta: VaultMetaDescriptor,
        storageBlobUUID: UUID,
        fileKey: borrowing SecureBuffer,
        chunkSizeShift: UInt8,
        suite: CryptoCipherSuite
    ) throws(CryptoError) -> (header: LBVaultHeader, serializedPrefix: Data)

    /// 输出数据块帧格式：UInt32BE(chunkCipherAndTagLen) || Ciphertext || 16B Tag（其中 chunkCipherAndTagLen == Ciphertext.count + 16，整帧总字节数 == 4 + Int(chunkCipherAndTagLen)，与头部 metaCipherAndTagLen 严格同构防跨四栈 off-by-16；12B DeterministicNonce 由 "LBVE-CHUNK-V1" 确定性算出，绝不随块落盘；当 identity.perChunkCodec == .zstdChunked 时输入缓冲为压缩后锁页字节）。
    func encryptChunk(
        plaintext: borrowing SecureBuffer,
        header: LBVaultHeader,
        identity: LBVaultChunkIdentity,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> Data
}

public protocol LBVaultStreamReading: Sendable {
    /// 解析 39B LBVaultHeader + UInt32BE(metaCipherAndTagLen) 帧长前缀，并以 "LBVE-META-V1" + 55B AAD 验证解封 VaultMetaDescriptor，同时返回第 0 块起始字节偏移 firstChunkOffset (= 43 + Int(metaCipherAndTagLen))。
    func decodeHeader(
        prefixBytes: Data,
        storageBlobUUID: UUID,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> (header: LBVaultHeader, meta: VaultMetaDescriptor, firstChunkOffset: Int)

    func decryptChunk(
        frameBytes: Data,
        header: LBVaultHeader,
        identity: LBVaultChunkIdentity,
        fileKey: borrowing SecureBuffer
    ) throws(CryptoError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **跨四技术栈确定性双域派生与零 Nonce 重用不变量**：① 变长头部元数据采用 `HKDF-SHA384(IKM: fileKey, Salt: header.fileSalt, Info: "LBVE-META-V1", L: 44)` 派生独立 `(32B metaKey, 12B metaNonce)` + `55B` Meta AAD（`39B Header || 16B storageBlobUUID`），前置 `4B UInt32BE(metaCipherAndTagLen)` 帧长（使服务端 `secureHeaderOverwriteAndUnlink` 仅读前 `43B` 即可精确定位需抹零的完整头部区间）；② 数据块采用 `HKDF-SHA384(IKM: fileKey, Salt: header.fileSalt, Info: "LBVE-CHUNK-V1", L: 36)` 前 `32B` 为块级 AEAD 密钥，后 `4B` 为 `noncePrefix`（每块 `12B Nonce = noncePrefix || UInt64BE(chunkIndex)`，不写入帧字节流）；文件每一次升版必须重新生成全新随机 `32B fileKey` 与全新 `storageBlobUUID`。
- **物理块 AAD 解耦、定长二进制偏移表与混合熵块确定性还原不变量**：`VaultMetaDescriptor` 在 `.lbvault` 头内采用确定性大端二进制编码（`chunkByteOffsets` 固定 `totalChunks * 8B UInt64BE`，填入绝对偏移前后 `metaCipherAndTagLen` 与 `firstChunkOffset` 恒定不变）；`29B` `associatedData` 绝不依赖数据库可变的逻辑 `version_no`；`0B` 空文件固定写入 `totalChunks = 1` 且 `plainChunkByteCount = 0, chunkIndex = 0, isFinalChunk = true` 的认证封尾空帧；分块不做块内填充，混合高熵块自动标记 `perChunkCodec = .none` 并由读取端通过 `LBVaultChunkIdentity.inferPerChunkCodec` `O(1)` 无歧义还原。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`encryptChunk / decryptChunk` 内部派生的 `32B` 块密钥与瞬时解压缓冲在单块处理完毕的 `defer` 内立即 `zeroizeNow()`；校验 `plainChunkByteCount` 或 AEAD Tag 失配时立即抹零输出页并抛出 `.authenticationTagMismatch` / `.decompressionLimitExceeded`。
- **离线单元测试注入边界**：`LBVaultStreamTests` 必测 ① `0B` 空文件、内嵌高熵 JPEG Base64 的混合 `.md`（部分块 `.zstdChunked`、部分块直通 `.none`）往返与 `chunkByteOffsets` 随机 `Range` 定位；② 同一物理 `.lbvault` 在 PR 模式 ② 整版采纳（逻辑版本 `v6 -> v8`）与版本回滚下 100% 零重传解密成功；③ 分块调包、跨 `storageBlobUUID` 嫁接与末尾截断 100% 拒绝。
