# `02-PasskeyAndQRPairing` · Passkey 登录与二合一扫码配对契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Stores/`、`Views/`、`Components/`）
- `Stores/PasskeyLoginStore.swift` — 对接 `AuthenticationServices`（`ASAuthorizationPlatformPublicKeyCredentialProvider`）
- `Views/PasskeyLoginView.swift` — 公网专属服务器地址配置与 Passkey 一键刷 Face ID / Touch ID 登录
- `Stores/QRPairingStore.swift` — 扫码解析、`Argon2id` 7-Emoji SAS 双端视觉核验、主密钥交叉签发子设备证书与 PQ-Hybrid 移交活跃 `EpochKey`
- `Views/QRPairingScannerView.swift`、`Components/DeviceFingerprintCard.swift`、`Components/PairingEmojiSASVerifyCard.swift`

## Swift 6 公开接口契约
```swift
public struct ParsedPairingQR: Sendable, Equatable {
    public let pairingCode: String
    public let targetPlatform: DevicePlatform
    public let targetDeviceName: String
    public let tempPublicKey: HybridKEMPublicKey
    public let senderSigningPublicKey: Data
    public var canonicalTranscript: Data { get }
}

@MainActor
public protocol DevicePairingApproving {
    func parseQRCodePayload(_ raw: String) throws -> ParsedPairingQR
    /// 调用 Argon2id(16MiB, ops=2) 计算 7-Emoji 短认证串供双端肉眼比对，抵抗 120s 窗口内 GPU 快哈希碰撞抢注。
    func deriveVisualSAS(for request: ParsedPairingQR) async throws -> PairingEmojiSAS
    /// 前置条件：用户显式勾选双端 7-Emoji 一致并完成一次 Face ID 批准：
    /// ① 登录授权 ② 主私钥对子设备双公钥及发言验签公钥交叉签名 ③ PQ-Hybrid 加密移交活跃会话 EpochKey。
    func approveAndTransferSessionKeys(
        _ request: ParsedPairingQR,
        userConfirmedSAS: PairingEmojiSAS
    ) async throws
}
```

## 前置条件、清零责任与可测试性
- **前置条件与不变量**：`userConfirmedSAS` 必须与 `deriveVisualSAS(for: request)` 恒等且配对码处于 `120s` 有效期内；不匹配时立即中止并清零临时会话密钥。
- **Zeroize 与测试注入**：`Argon2id` 16MiB 内存块与移交完的明文 `EpochKey` 聚合包必须在出站封装完成后立即 `zeroizeNow()`；测试注入 `BiometricAuthenticating` Mock 验证篡改 `tempPublicKey` 任一字节导致 7-Emoji 完全改变。
