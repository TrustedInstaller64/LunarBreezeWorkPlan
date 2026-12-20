# `02-PostQuantumKEM` · `X25519 + ML-KEM-1024` 混合密钥封装契约

## 对应未来源码文件（`Sources/LunarBreezeCrypto/PostQuantumKEM/`）
- `HybridKEMPublicKey.swift` — 组合公钥值类型（`X25519 32B + ML-KEM-1024 1568B = 1600B`）
- `HybridKEMKeyPair.swift` — `~Copyable` 私钥持有者（私钥落入 `SecureBuffer`）
- `HybridKEMCombiner.swift` — `HKDF-SHA384` 上下文绑定抗降级混合器
- `HybridKEMEngine.swift` — 封装/解封统一公开入口
- `LinuxMLKEMBridge.swift` — `#if !canImport(Darwin)` 薄封装 `CCryptoBoringSSL` `MLKEM1024_*`

## Swift 6 公开接口契约
```swift
public struct HybridKEMPublicKey: Codable, Sendable, Equatable, Hashable {
    public static let x25519ByteCount = 32
    public static let mlkem1024ByteCount = 1568
    public let x25519Raw: Data
    public let mlkem1024Raw: Data
    public init(x25519Raw: Data, mlkem1024Raw: Data) throws(CryptoError)
    /// SHA-384 公钥指纹（用于抗降级上下文与 UI 安全码核验）。
    public var fingerprintSHA384: Data { get }
}

public struct HybridKEMCiphertext: Codable, Sendable, Equatable {
    public let ephemeralX25519PublicKey: Data // 32B
    public let mlkem1024Ciphertext: Data      // 1568B
    public let combinerSalt: Data             // 32B Random
}

public struct HybridKEMEncapsulationResult: ~Copyable, Sendable {
    public let ciphertext: HybridKEMCiphertext
    public let rootKey: SecureBuffer          // 32B HKDF-SHA384 派生根密钥
}

public struct HybridKEMKeyPair: ~Copyable, @unchecked Sendable {
    public let publicKey: HybridKEMPublicKey
    public static func generate() throws(CryptoError) -> HybridKEMKeyPair
    public init(x25519Seed: borrowing SecureBuffer, mlkemSeed: borrowing SecureBuffer) throws(CryptoError)
    public func decapsulate(_ ct: HybridKEMCiphertext) throws(CryptoError) -> SecureBuffer
}

public protocol HybridKEMSealing: Sendable {
    func encapsulate(to recipient: HybridKEMPublicKey) throws(CryptoError) -> HybridKEMEncapsulationResult
}
```

## 前置条件与安全不变量
- **前置条件**：`x25519Raw.count == 32` 且 `mlkem1024Raw.count == 1568`（长度失配立即抛 `.invalidKeyLength`）；严禁降级至 `ML-KEM-768`。
- **抗降级混合公式不变量**：`RootKey = HKDF-SHA384(IKM: SS_X25519 || SS_MLKEM1024, Salt: Random32B, Info: "LB-PQ-HYBRID-V1" || Pub_X25519 || SHA384(Pub_MLKEM))`，任何一侧共享秘密或公钥指纹被篡改必导出完全无关的 256-bit 密钥。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`SS_X25519`、`SS_MLKEM1024` 及种子缓冲必须在派生完 `RootKey` 或构建完 `HybridKEMKeyPair` 的同一栈帧 `defer` 内立即 `zeroizeNow()`。
- **离线单元测试注入边界**：支持注入确定性种子对 `(x25519Seed, mlkemSeed)`，`HybridKEMVectorTests` 同时在 macOS (`CryptoKit`) 与 Linux (`CCryptoBoringSSL`) 跑通固定 FIPS 203 互操作向量，断言篡改任一密文字节均导致后续 AEAD 解封精准抛出 `.authenticationTagMismatch`。
