# `05-MetadataPrivacyAndRatchet` · 抗元数据侧信道、链棘轮与盲化鉴权原语契约

> **设计渊源与洁净室边界**：吸收 Session Protocol v2 / SPNS v2 / File Server 公开密码学机制，100% 基于纯 Swift 6（`CryptoKit` / `apple/swift-crypto` + 自研纯 Swift `Argon2id` 常数时间内存块运算）洁净室独立实现，**零行 GPL-3.0 代码引用，坚持 `ML-KEM-1024 + X25519 + HKDF-SHA384` 基线不降级**。

## 对应未来源码文件（`Sources/LunarBreezeCrypto/MetadataPrivacy/`）
- `DeterministicBucketPadder.swift` — ISO/IEC 7816-4（`0x80` + `0x00*`）常数时间确定性分桶填充与去填充器
- `EncryptedKeyIndicator.swift` — `2-Byte` 加密密钥指示符（`ki` / `dk_i`）计算与 4 槽位随机诱饵补齐洗牌器
- `Argon2idSASGenerator.swift` — `Argon2id(16MiB, ops=2)` 内存硬哈希派生器与 7-Emoji（42-bit）双端视觉短认证串（SAS）
- `SymmetricChainRatchet.swift` — 1v1 私聊纪元内 `HKDF-SHA384` 逐条前向保密（Per-Message PFS）对称链棘轮
- `MaskedRotationSchedule.swift` — 统计掩蔽设备数的去中心化轮换时间偏移计算器（$\varepsilon = -1\text{h} + 2\text{h}(1 - u^N)$）
- `BlindedUploadSigner.swift` — `.lbvault` 独立对象存储网关租户盲化公钥派生与三头（`X-LB-Blind-*`）无状态签名器

## Swift 6 公开接口契约
```swift
/// ISO/IEC 7816-4 确定性分桶填充器（默认 IM 步进桶 256B，抹平短回复与表情表态体积侧信道）。
public enum DeterministicBucketPadder: Sendable {
    public static let defaultIMBucketBytes = 256
    public static func pad(
        _ plaintext: borrowing SecureBuffer,
        bucketSize: Int
    ) throws(CryptoError) -> SecureBuffer

    /// 常数时间扫描末尾 `0x80` 终止符（严禁提前短路分支防 Padding Oracle）。
    public static func unpad(
        _ padded: borrowing SecureBuffer,
        bucketSize: Int
    ) throws(CryptoError) -> SecureBuffer
}

/// 2-Byte 加密密钥指示符与 4 槽位补齐洗牌包（隐藏员工真实挂载设备数并跳过 99.998% 无关 ML-KEM-1024 解封装）。
public struct ShuffledDeviceEnvelopeSlot: Codable, Sendable, Equatable {
    public let keyIndicator: UInt16   // 2B 掩码指示符，外部观察者不可区分真槽位与诱饵槽位
    public let pqEnvelopeBlob: Data   // 恒定长度 1.65KB 槽位载荷
}

public enum EncryptedKeyIndicatorCodec: Sendable {
    public static let slotGroupMultiple = 4

    public static func computeIndicator(
        ephemeralX25519Pub: Data,
        recipientKey: HybridKEMPublicKey,
        sharedHint: borrowing SecureBuffer
    ) -> UInt16

    /// 将真实设备信封补齐至 4 的整数倍CSPRNG随机诱饵槽位并 Fisher-Yates 洗牌。
    public static func padAndShuffleToFourSlotBuckets(
        realSlots: [ShuffledDeviceEnvelopeSlot]
    ) throws(CryptoError) -> [ShuffledDeviceEnvelopeSlot]
}

/// Argon2id 内存硬哈希与扫码配对 7-Emoji 短认证串生成器（封死 120s 窗口内 GPU 快哈希碰撞攻击）。
public struct PairingEmojiSAS: Sendable, Equatable {
    public let emojis: [String]       // 固定 7 个来自 64-Emoji 正交高辨识度词表的图标（42-bit 视觉熵）
    public let compactIndices: [UInt8]
}

public enum Argon2idSASGenerator: Sendable {
    public static let defaultMemoryKiB: Int = 16_384
    public static let defaultIterations: Int = 2

    public static func deriveKey(
        secret: borrowing SecureBuffer,
        salt16B: Data,
        memoryKiB: Int,
        iterations: Int,
        outputByteCount: Int
    ) throws(CryptoError) -> SecureBuffer

    public static func generatePairingSAS(
        canonicalTranscript: Data
    ) throws(CryptoError) -> PairingEmojiSAS
}

/// 1v1 私聊纪元内对称链棘轮（零网络往返实现逐条前向保密 Per-Message PFS）。
public struct RatchetedMessageKey: ~Copyable, Sendable {
    public let chainIndex: UInt32
    public let messageKey: SecureBuffer
}

public struct SymmetricChainRatchetState: ~Copyable, @unchecked Sendable {
    /// 未到达的乱序跳号最大驻留内存密钥数（防内存耗尽）。
    public static let maxOutOfOrderCachedKeys = 128
    /// 已撤回或历史跳过序号的最大单向快进步数（推进即清零中间键，0 内存驻留）。
    public static let maxFastForwardSteps = 16_384
    public init(initialChainSeed: borrowing SecureBuffer) throws(CryptoError)
    public mutating func nextSendingKey() throws(CryptoError) -> RatchetedMessageKey
    public mutating func deriveReceivingKey(targetIndex: UInt32, skipMode: Bool) throws(CryptoError) -> SecureBuffer
}

/// 统计掩蔽关联设备数的轮换调度器：确保 N 台设备的 min(ε_1..ε_N) 严格同分布于 Unif[-1h, +1h]。
public enum MaskedRotationSchedule: Sendable {
    public static func nextRotationOffsetSeconds(
        epochSeed: Data,
        deviceUUID: UUID,
        activeDeviceCount: Int,
        windowHalfWidthSeconds: Double
    ) -> Double
}

/// `.lbvault` 盲化公钥请求头无状态签名与验签契约（供对象存储网关零 user_id 访问日志鉴权）。
public struct BlindStorageAuthHeaders: Sendable, Equatable {
    public let blindPublicKeyHex: String // X-LB-Blind-Pubkey
    public let timestampSeconds: Int64   // X-LB-Blind-Ts
    public let signatureHex: String      // X-LB-Blind-Sig
}

public enum BlindedUploadAuthenticator: Sendable {
    public static func signRequest(
        deviceSigningSeed: borrowing SecureBuffer,
        serverBlindingFactor: Data,
        method: String,
        normalizedPath: String,
        lbveHeaderSHA384: Data,
        timestampSeconds: Int64
    ) throws(CryptoError) -> BlindStorageAuthHeaders

    public static func verifyRequest(
        headers: BlindStorageAuthHeaders,
        allowedBlindedPublicKeys: Set<String>,
        method: String,
        normalizedPath: String,
        lbveHeaderSHA384: Data,
        nowSeconds: Int64,
        toleranceSeconds: Int64
    ) -> Bool
}
```

## 前置条件与安全不变量
- **填充顺序不变量**：所有 `[L3 E2EE]` 聊天载荷必须**先序列化内层信封 -> 执行 `DeterministicBucketPadder.pad(..., bucketSize: 256)` -> 再交由 `SubkeyAEADSealing.seal` 加密**；解密时先验证 AEAD Tag 通过后再执行常数时间 `unpad`。
- **4 槽位恒长不变量**：`padAndShuffleToFourSlotBuckets` 输出数组长度恒满足 `count >= 4 && count % 4 == 0`，诱饵槽位的 `pqEnvelopeBlob` 必须取自 CSPRNG 且与合法 `ML-KEM-1024` 封装字节长度完全一致。
- **棘轮单向不可逆不变量**：`nextSendingKey()` 推进至 `ChainKey_{n+1}` 的同一栈帧内，旧 `ChainKey_n` 必须立即清零；未达乱序跳号缓存超过 `maxOutOfOrderCachedKeys (128)` 或单向快进超过 `maxFastForwardSteps (16_384)` 直接拒绝抛出 `.ratchetWindowExceeded` 防内存与算力耗尽攻击。
- **`1 - u^N` 统计同分布不变量**：`activeDeviceCount >= 1`；当 $u \in (0, 1)$ 由 `HMAC-SHA384(epochSeed, deviceUUID)` 确定性映射生成时，$N$ 台设备的最早触发偏移严格服从均匀分布 $\text{Unif}[-W, +W]$。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`Argon2id` 的 `16MiB` 工作内存矩阵必须分配于 `mmap + mlock` 匿名受保护页并在派生返回前全量 `explicit_bzero` / `memset_s`；`SymmetricChainRatchetState` 销毁或纪元切换时清零当前链种子与全部跳号缓存键。
- **离线单元测试注入边界**：提供确定性随机源闭包 `(Int) -> Data` 与虚拟时钟 `nowSeconds` 参数，在 `MetadataPrivacyVectorTests` 中验证 ① `1..1024B` 任意明文填充往返零误差及篡改末尾字节常数时间拒绝；② `N = 1, 2, 4, 8` 台设备的蒙特卡洛KS检验符合均匀分布；③ `2B` 指示符误命中率严格贴合 $1/65536$。
