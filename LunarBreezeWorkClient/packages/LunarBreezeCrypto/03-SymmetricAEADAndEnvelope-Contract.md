# `03-SymmetricAEADAndEnvelope` · 一次性子密钥 AEAD 与 L2/L3 信封契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/SymmetricAEAD/` & `MessageE2EE/`）
- `CryptoCipherSuite.swift` — 协议套件枚举（`0x01 = aes256GCM`, `0x02 = chaCha20Poly1305`）
- `SubkeyDeriver.swift` — `32B Salt + HKDF-SHA384` 一次性 `256-bit` 子密钥派生器
- `SubkeyAEADCipher.swift` — 芯片硬件常数时间认证加解密实现
- `L2ZeroRTTEnvelope.swift` — 未登录匿名态 0-RTT 后量子首包信封
- `L2SessionEnvelope.swift` — 已登录态双向防重放控制面信封（绑定 `sid|connEpochNonce|streamKind|Method|Path|Seq|Ts` AAD，配合 `2048` 位滑窗）
- `ConversationEpochEnvelope.swift` — L3 `1.65KB` 全会话与云盘空间多设备纪元信封（亦支持向 `ColdBackupHybridPublicKey` 单向封装增量冷备帧）
- `MessageKeyDeriver.swift` — `HKDF-SHA384(EpochKey, convId||epoch||msgUUID||seq)` 群聊单消息密钥派生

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

/// 隔离轨道二并发慢速 REST 与高频 WebSocket 双向流序号空间（借鉴 QUIC RFC 9000）。
public enum L2StreamKind: UInt8, Codable, Sendable {
    case rest = 0x01
    case wsClientToServer = 0x02
    case wsServerToClient = 0x03
}

public struct L2EnvelopeMetadata: Sendable, Equatable {
    public let sessionID: String
    /// 每次建立连接或 lbw CLI <300ms 接管时生成的 16B 随机连接纪元 Nonce，彻底消除重启回退 403 死锁。
    public let connEpochNonce: Data
    public let streamKind: L2StreamKind
    /// REST 填大写 HTTP Method；WebSocket 二进制帧固定填 "WS"。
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
        scopeDomain: String, // "IM-CONV-V1" | "DRIVE-SPACE-V1" | "COLD-BACKUP-V1"
        scopeID: Int64,
        epoch: UInt32,
        recipientDeviceKey: HybridKEMPublicKey
    ) throws(CryptoError) -> Data

    func unwrapEpochKey(
        _ blob: Data,
        scopeDomain: String,
        scopeID: Int64,
        epoch: UInt32,
        deviceKeyPair: borrowing HybridKEMKeyPair
    ) throws(CryptoError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **一次性子密钥不变量**：严禁多对象共用裸 AES 密钥；每次 `seal` 必须重新生成 CSPRNG `32B salt` 与 `12B nonce`，经 `HKDF-SHA384` 派生单包专用子密钥；`connEpochNonce.count == 16`。
- **轨道一与轨道二防重放不变量**：`L2ZeroRTTEnvelope` 校验 `|now - ts| <= 60_000ms`；轨道二按 `(sessionID, connEpochNonce, streamKind)` 隔离序号空间，WS 帧 `method` 恒为 `"WS"` 防 `AAD` 失配。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`SubkeyAEADSealing.seal / open` 内部派生的 `32B` 临时子密钥在硬件 AEAD 指令完成后的同一栈帧 `defer` 内立即 `zeroizeNow()`；`open` 验签失败立刻抹零已分配输出页并抛出 `.authenticationTagMismatch`。
- **离线单元测试注入边界**：注入虚拟时钟与固定 `connEpochNonce`，在 `SymmetricAEADAndEnvelopeTests` 中验证跨 `streamKind` 移植、篡改 `normalizedPath` 任一字符或跨 `scopeDomain` 解封信封均 100% 抛出 `.authenticationTagMismatch`。
