# `03-SymmetricAEADAndEnvelope` · 一次性子密钥 AEAD 与 L2/L3 信封契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/SymmetricAEAD/` & `MessageE2EE/`）
- `CryptoCipherSuite.swift` — 协议套件枚举（`0x01 = aes256GCM`, `0x02 = chaCha20Poly1305`）
- `SubkeyDeriver.swift` — `32B Salt + HKDF-SHA384` 一次性 `256-bit` 子密钥派生器
- `SubkeyAEADCipher.swift` — 芯片硬件常数时间认证加解密实现
- `L2ZeroRTTEnvelope.swift` — 未登录匿名态 0-RTT 后量子首包信封
- `L2SessionEnvelope.swift` — 已登录态双向防重放控制面信封（绑定 `Method|Path|Seq|Ts` AAD）
- `ConversationEpochEnvelope.swift` — L3 `1.65KB` 全会话多设备纪元信封
- `MessageKeyDeriver.swift` — `HKDF-SHA384(EpochKey, convId||epoch||msgUUID||seq)` 单消息密钥派生

## Swift 6 公开接口契约
```swift
public enum CryptoCipherSuite: UInt8, Codable, Sendable {
    case aes256GCM = 0x01
    case chaCha20Poly1305 = 0x02
}

public struct SealedPayload: Codable, Sendable, Equatable {
    public let suite: CryptoCipherSuite
    public let salt: Data       // 32B Random
    public let nonce: Data      // 12B Random
    public let ciphertext: Data
    public let tag: Data        // 16B Auth Tag
}

public struct L2EnvelopeMetadata: Sendable, Equatable {
    public let sessionID: String
    public let method: String
    public let normalizedPath: String
    public let sequence: UInt64
    public let timestampMs: Int64
    public var canonicalAAD: Data { get }
}

public protocol SubkeyAEADSealing: Sendable {
    func seal(
        plaintext: borrowing SecureBuffer,
        baseKey: borrowing SecureBuffer,
        associatedData: Data,
        suite: CryptoCipherSuite
    ) throws(CryptoError) -> SealedPayload

    func open(
        _ sealed: SealedPayload,
        baseKey: borrowing SecureBuffer,
        associatedData: Data
    ) throws(CryptoError) -> SecureBuffer
}

public protocol ConversationEpochSealing: Sendable {
    func wrapEpochKey(
        _ epochKey: borrowing SecureBuffer,
        conversationID: Int64,
        epoch: UInt32,
        recipientDeviceKey: HybridKEMPublicKey
    ) throws(CryptoError) -> Data

    func unwrapEpochKey(
        _ blob: Data,
        conversationID: Int64,
        epoch: UInt32,
        deviceKeyPair: borrowing HybridKEMKeyPair
    ) throws(CryptoError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- 严禁多对象共用裸 AES 密钥；每次 `seal` 必须重新生成 CSPRNG `32B salt` 与 `12B nonce`。
- `L2ZeroRTTEnvelope` 校验时间戳 `|now - ts| <= 60_000ms`；`open` 验签失败必须立刻销毁中间缓冲并返回 `.authenticationTagMismatch`。
