# `05-MetadataPrivacyAndRatchet` · 抗元数据侧信道、链棘轮与盲化鉴权原语契约

> **设计渊源与洁净室边界**：吸收 Session Protocol v2 / SPNS v2 / File Server 公开密码学机制，100% 基于纯 Swift 6（`CryptoKit` / `apple/swift-crypto` + 自研纯 Swift `Argon2id` 常数时间内存块运算）洁净室独立实现，**零行 GPL-3.0 代码引用，坚持 `ML-KEM-1024 + X25519 + HKDF-SHA384` 基线不降级**。

## 对应未来源码文件（`Sources/LunarBreezeCrypto/MetadataPrivacy/`）
- `DeterministicBucketPadder.swift` — ISO/IEC 7816-4（`0x80` + `0x00*`）常数时间确定性分桶填充与去填充器
- `EncryptedKeyIndicator.swift` — `2-Byte` 加密密钥指示符（`ki` / `dk_i`）计算与 4/8 槽位（`K_max = 2`）随机诱饵补齐洗牌器
- `Argon2idSASGenerator.swift` — `Argon2id(16MiB, ops=2)` 内存硬哈希派生器与 7-Emoji（42-bit）双端视觉短认证串（SAS）
- `SymmetricChainRatchet.swift` — 1v1 私聊每设备自生单向发送子链（`HKDF-SHA384` Per-Message PFS + iOS NSE 只读 `peek`）
- `BlindedSenderChainIndicator.swift` — 1v1 外层 `2B` 动态盲化子链指示符计算器与免步进表态增量键派生器
- `MaskedRotationSchedule.swift` — 统计掩蔽设备数的去中心化轮换时间偏移计算器（$\varepsilon = -1\text{h} + 2\text{h}(1 - u^N)$）
- `EpochBlindTicketCrypto.swift` — 纪元盲票 Ed25519 公钥派生与盲推槽位签发/验签器（栈内临时私钥 `defer` 清零）
*(注：原 `BlindedUploadSigner.swift` / `X-LB-Blind-*` 已按 `C-ADR-12` & `S-ADR-12` 彻底废除，全数据面统一收敛为 `X-LB-Capability` 短期流票据。)*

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

/// 2-Byte 加密密钥指示符与 4/8 槽位（`K_max = 2`）补齐洗牌包（隐藏员工真实挂载设备数并跳过 99.998% 无关 ML-KEM-1024 解封装）。
public struct ShuffledDeviceEnvelopeSlot: Codable, Sendable, Equatable {
    public let keyIndicator: UInt16   // 2B 掩码指示符，外部观察者不可区分真槽位与诱饵槽位
    public let pqEnvelopeBlob: Data   // 恒定长度 1.65KB 槽位载荷
}

/// 单名成员的 4/8 槽位（`K_max = 2`）整数倍洗牌信封批次（L0 跨端同源共享：供 IM 会话纪元与全云盘 [L3 E2EE] 空间纪元共同复用，消除业务包横向依赖）。
public struct UserFourSlotEnvelopeBatch: Codable, Sendable, Equatable {
    public let recipientUserID: Int64
    /// 长度恒为 4 的正整数倍（真实活跃设备槽位 + CSPRNG 等长诱饵槽位洗牌）。
    public let shuffledSlots: [ShuffledDeviceEnvelopeSlot]
    public init(recipientUserID: Int64, shuffledSlots: [ShuffledDeviceEnvelopeSlot])
}

public enum EncryptedKeyIndicatorCodec: Sendable {
    public static let slotGroupMultiple = 4
    /// 单用户最大洗牌桶倍数 K_max = 2（即单用户最多 8 个洗牌槽位 / 硬上限 8 台活跃设备，防大群写放大与 NSE OOM）。
    public static let maxSlotGroupsKMax = 2
    public static let maxActiveDevicesPerUser = 8

    public static func computeIndicator(
        ephemeralX25519Pub: Data,
        recipientKey: HybridKEMPublicKey,
        sharedHint: borrowing SecureBuffer
    ) -> UInt16

    /// 将真实设备信封（1..8 台）补齐至 4 或 8 个槽位并 Fisher-Yates 洗牌；超过 8 台直接抛出 .invalidKeyLength。
    public static func padAndShuffleToFourSlotBuckets(
        realSlots: [ShuffledDeviceEnvelopeSlot]
    ) throws(CryptoError) -> [ShuffledDeviceEnvelopeSlot]
}

/// Argon2id 内存硬哈希与扫码配对 7-Emoji 短认证串生成器（封死 300s 窗口内 GPU 快哈希碰撞攻击）。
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
    /// 专供 iOS NotificationServiceExtension 后台只读解密通知预览：严禁推进或擦除持久化主棘轮链状态！
    public func peekReceivingKey(targetIndex: UInt32) throws(CryptoError) -> SecureBuffer
}

/// 1v1 每设备自生单向发送子链动态盲化指示符、外层序号反聚类掩码、免步进互动键与完整 48B 盐化抗量子撤回承诺原语。
public enum BlindedSenderChainIndicator: Sendable {
    /// Truncate16(HMAC-SHA384(EpochKey, "LB-CHAIN-ID" || chainSalt16B || UInt32BE(ratchetChainIndex)))：无密钥者不可跨消息聚类发送设备。
    public static func computeBlindedChainID(
        epochKey: borrowing SecureBuffer,
        chainSalt16B: Data,
        ratchetChainIndex: UInt32
    ) throws(CryptoError) -> UInt16

    /// 1v1 外层序号双向对称异或掩码：rawOrMaskedIndex ^ Truncate32(HMAC-SHA384(EpochKey, "LB-CHAIN-IDX-MASK" || clientMessageUUID))，彻底阻断 DBA 按明文单调递增序号聚类多台发送设备。
    public static func maskOrUnmaskRatchetChainIndex(
        rawOrMaskedIndex: UInt32,
        epochKey: borrowing SecureBuffer,
        clientMessageUUID: UUID
    ) throws(CryptoError) -> UInt32

    /// 表态增量帧（SEALED_REACTION_DELTA）专用免步进控制子密钥，避免高频点赞挤爆 128 乱序跳号窗口。
    public static func deriveStatelessReactionKey(
        epochKey: borrowing SecureBuffer,
        clientMessageUUID: UUID
    ) throws(CryptoError) -> SecureBuffer
}

/// 零知识盲撤回双层域分离盐化原语（完整 48B SHA-384 零截断，抗 Grover 量子原像强度 192-bit，超越 AES-256 的 128-bit 量子基线）。
public enum ZeroKnowledgeRecallCrypto: Sendable {
    public static let preimageByteCount = 32
    public static let commitmentByteCount = 48

    /// 每消息独立 32B 原像：HMAC-SHA384(key: accountRecallMasterSeed32B, "LB-RECALL-PREIMAGE-V1" || Int64BE(conversationID) || clientMessageUUID)[0..<32]。
    public static func deriveMessageRecallPreimage(
        accountRecallMasterSeed32B: borrowing SecureBuffer,
        conversationID: Int64,
        clientMessageUUID: UUID
    ) throws(CryptoError) -> SecureBuffer

    /// 完整 48B 盐化承诺：SHA384("LB-RECALL-COMMIT-V1" || Int64BE(conversationID) || clientMessageUUID || recallPreimage32B)。
    public static func computeSaltedCommitmentSHA384(
        conversationID: Int64,
        clientMessageUUID: UUID,
        recallPreimage32B: borrowing SecureBuffer
    ) -> Data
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

/// 纪元盲票 Ed25519 校验公钥派生、盲推槽位签发与无状态验签原语（纯静态方法，严禁将 `~Copyable SecureBuffer` 放入元组返回）。
public enum EpochBlindTicketCrypto: Sendable {
    /// 使用 HKDF-SHA384 `"LB-EPOCH-BLIND-TICKET-V1"` 在栈内派生临时 Ed25519 私钥并返回 32B 校验公钥，defer 立即清零临时私钥。
    public static func deriveEpochBlindVerifyPubkey32B(
        epochKey: borrowing SecureBuffer,
        conversationID: Int64,
        epoch: UInt32
    ) throws(CryptoError) -> Data

    /// 使用同一纪元派生路径的临时 Ed25519 私钥对 `"LB-BLIND-GRANT-V1" || Int64BE(conversationID) || UInt32BE(epoch) || blindSlotID(16B)` 签出 64B Ed25519 签名，defer 立即清零临时私钥。
    public static func signBlindSlotGrant(
        epochKey: borrowing SecureBuffer,
        conversationID: Int64,
        epoch: UInt32,
        blindSlotID: UUID
    ) throws(CryptoError) -> Data

    /// 无状态验签 64B Ed25519 盲推槽位授权签名（供服务端盲推网关校验，零持有 `epochKey`）。
    public static func verifyBlindSlotGrant(
        _ signature64B: Data,
        verifyPubkey32B: Data,
        conversationID: Int64,
        epoch: UInt32,
        blindSlotID: UUID
    ) -> Bool
}
```

## 前置条件与安全不变量
- **填充顺序不变量**：所有 `[L3 E2EE]` 聊天载荷与服务端 L4 大 JSON 列必须**先序列化/压缩 -> 执行 `DeterministicBucketPadder.pad`（IM `256B`；转发包 `1KB/4KB`；L4 JSON `256B/1KB`）-> 再交由 AEAD 加密**；解密时先验证 AEAD Tag 通过后再常数时间 `unpad`。
- **4/8 槽位配额不变量**：`1 <= realSlots.count <= 8`，`padAndShuffleToFourSlotBuckets` 输出长度仅可能为 `4` 或 `8`（`K_max = 2`），诱饵槽位取自 CSPRNG 且与合法 `ML-KEM-1024` 封装等长。
- **1v1 设备自生单向发送链、掩码序号与碰撞试解不变量**：每台授权设备在纪元首次发信前必须先发送禁撤回控制帧 `SEALED_SENDER_CHAIN_INIT`（`EpochKey` 直封）广播本设备独立 `SenderChainSeed` 与 `chainSalt16B`；外层传输与落库的 `ratchetChainIndex` 必须经 `maskOrUnmaskRatchetChainIndex` 异或掩码；当 `16-bit` `blindedChainID` 命中多条候选子链（约 $0.18\%$ 生日碰撞）时，接收端必须先调用只读 `peekReceivingKey` 验证 AEAD Tag 通过后再调用 `deriveReceivingKey` 推进棘轮；`nextSendingKey()` 推进至 `ChainKey_{n+1}` 的同一栈帧内立即清零 `ChainKey_n`；跳号超 `128` 或快进超 `16_384` 抛出 `.ratchetWindowExceeded`；iOS NSE 仅允许调用 `peekReceivingKey`。
- **完整 `48B` 盐化抗量子撤回承诺不变量**：`ZeroKnowledgeRecallCrypto.computeSaltedCommitmentSHA384` 输出恒为完整 **`48B` `SHA-384`（零截断，`192-bit` 抗 Grover 量子原像强度）**，严禁使用群共享 `EpochKey` 加密撤回凭证防群友越权撤回他人消息。
- **纪元盲票域分离与零残留清零不变量**：`EpochBlindTicketCrypto` 锁定域分离常量 `"LB-EPOCH-BLIND-TICKET-V1"`（HKDF-SHA384 派生栈内临时 Ed25519 私钥）与 `"LB-BLIND-GRANT-V1"`（签发原像固定为 `"LB-BLIND-GRANT-V1" || Int64BE(conversationID) || UInt32BE(epoch) || blindSlotID(16B)`）；`deriveEpochBlindVerifyPubkey32B` 与 `signBlindSlotGrant` 严禁将 `~Copyable SecureBuffer` 放入元组返回或跨函数留存，必须在派生/签发同一栈帧 `defer` 内执行 `MemoryZeroizer.wipe` 彻底清零临时私钥；`verifyBlindSlotGrant` 仅依赖 `32B` 校验公钥，确保盲推网关零接触 `epochKey`。
- **`1 - u^N` 统计同分布不变量**：`activeDeviceCount >= 1`；当 $u \in (0, 1)$ 由 `HMAC-SHA384(epochSeed, deviceUUID)` 映射生成时，$N$ 台设备的最早触发偏移严格服从 $\text{Unif}[-W, +W]$。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`Argon2id` 的 `16MiB` 工作内存矩阵必须分配于 `mmap + mlock` 匿名受保护页并在派生返回前全量 `explicit_bzero` / `memset_s`；`SymmetricChainRatchetState` 销毁或纪元切换时清零当前链种子与全部跳号缓存键；`EpochBlindTicketCrypto` 派生临时 Ed25519 私钥的缓冲在 `deriveEpochBlindVerifyPubkey32B` 与 `signBlindSlotGrant` 返回或抛错路径的 `defer` 块内立即清零，保证零明文私钥残留。
- **离线单元测试注入边界**：提供确定性随机源闭包 `(Int) -> Data` 与虚拟时钟 `nowSeconds` 参数，在 `MetadataPrivacyVectorTests` 中验证 ① `1..1024B` 任意明文填充往返零误差及篡改末尾字节常数时间拒绝；② `N = 1, 2, 4, 8` 台设备的蒙特卡洛KS检验符合均匀分布；③ `2B` 指示符误命中率严格贴合 $1/65536$；④ `EpochBlindTicketCrypto` 在不同 `conversationID` / `epoch` / `blindSlotID` 下的域分离正反向验签与跨会话防重放拒绝。
