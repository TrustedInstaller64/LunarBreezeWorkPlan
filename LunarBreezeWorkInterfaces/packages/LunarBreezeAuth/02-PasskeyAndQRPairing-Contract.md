# `02-PasskeyAndQRPairing` · Passkey 登录与 `300s` 两阶段 `ACK` 扫码配对契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Stores/`、`Views/`、`Components/`）
- `Public/AuthPairingError.swift` — Passkey 断言与两阶段扫码配对错误枚举
- `Stores/PasskeyLoginStore.swift` — 对接 `AuthenticationServices`（`ASAuthorizationPlatformPublicKeyCredentialProvider`）0-RTT 挑战签名登录状态机
- `Views/PasskeyLoginView.swift` — 专属服务器地址配置与 Passkey Face ID / Touch ID 一键登录视图
- `Stores/QRPairingStore.swift` — `300s` 两阶段 `ACK` 配对状态机（含 `Argon2id` 7-Emoji SAS 核验、主私钥签发子设备证书、全域压缩密钥归档封装与子设备落盘 `ACK` 确认）
- `Views/QRPairingScannerView.swift` — 主设备扫码核验与批准界面
- `Components/DeviceFingerprintCard.swift`、`Components/PairingEmojiSASVerifyCard.swift` — 设备公钥指纹与 7-Emoji 视觉比对卡片

## Swift 6 公开接口契约
```swift
public enum AuthPairingError: Error, Sendable, Equatable {
    case malformedQRCodePayload
    case pairingSessionExpired          // 超过 PairingSessionDTO.defaultTTLSeconds (300s)
    case visualSASMismatch
    case biometricApprovalRejected
    case activeDeviceLimitReached       // 触发 <= 8 台活跃设备硬上限 (LB-DEV-422)
    case missingKeyBundleCiphertext
    case localKeyArchiveCommitFailed
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public protocol PasskeyAuthenticating {
    /// 经轨道一 0-RTT 拉取 WebAuthn 挑战并完成平台硬件 Passkey 签名断言登录（消费服务端回包 IssuedSessionBootstrapDTO 注入轨道二 c2sKey/s2cKey 并抹零瞬时解码缓冲）。
    func signInWithPasskey(username: String, serverBaseURL: URL) async throws(AuthPairingError) -> UserDTO
}

@MainActor
public protocol DevicePairingApproving {
    /// 解析子设备展示的轻量光通道哈希钉扎配对二维码（lbpair://v1?code=<pairingCode>&th=<transcriptSHA384>，仅 ~110B 支持 lbw CLI 终端打印，返回 L0 ParsedPairingQR）。
    func parseQRCodePayload(_ raw: String) throws(AuthPairingError) -> ParsedPairingQR

    /// 主设备经轨道二按 qr.pairingCode 拉取 PairingInitRequestDTO 后，先本地强验 SHA384(initDTO.canonicalTranscript) == qr.transcriptSHA384，再调用 Argon2id(16MiB, ops=2) 计算 7-Emoji SAS 供双端比对。
    func deriveVisualSAS(for initRequest: PairingInitRequestDTO, pinnedQR: ParsedPairingQR) async throws(AuthPairingError) -> PairingEmojiSAS

    /// 第一阶段（主设备批准并移交全域压缩密钥归档）：
    /// 前置条件：用户显式勾选双端 7-Emoji 一致、通过生物识别且名下活跃设备数 < 8：
    /// ① 主身份私钥对子设备长期公钥 initRequest.devicePublicKey 交叉签发子设备 DeviceDTO（keyUsage == .standardMemberDevice）；
    /// ② 在锁页 SecureBuffer 内打包并 zstd 压缩全域密钥归档（含全部活跃会话 EpochKey、全云盘历代 SpaceEpochKey、PersonalDriveRootKey 与 accountRecallMasterSeed）；
    /// ③ 使用子设备一次性配对公钥 initRequest.tempPublicKey (X25519 + ML-KEM-1024) 封装上传至配对会话（状态置为 .approved）。
    func approveAndTransferSessionKeys(
        _ initRequest: PairingInitRequestDTO,
        userConfirmedSAS: PairingEmojiSAS
    ) async throws(AuthPairingError)

    /// 第二阶段（子设备凭 senderSigningPrivateKey Ed25519 PoP 签名 0-RTT 消费归档、原子落盘后经轨道二回传 ACK 销毁）：
    /// 子设备构造含 PoP 签名的 PairingConsumeRequestDTO 调用 0-RTT POST /api/auth/pairing/consume（封死被动偷拍二维码抢调劫持会话），
    /// 注入轨道二会话双钥并在锁页内存中用一次性 tempKeyPair 解封全域密钥归档完整落盘后（仅清零一次性 tempKeyPair，长期 deviceKeyPair 持久收信），
    /// 经轨道二调用 POST /api/auth/pairing/ack 物理销毁服务端密文包并推进至 .consumed。
    func consumeAndAcknowledgePairingBundle(
        _ consumeRequest: PairingConsumeRequestDTO
    ) async throws(AuthPairingError) -> PairingSessionDTO
}
```

## 前置条件与安全不变量
- **零跨网 DTO 私定不变量**：`ParsedPairingQR` 与 `PairingSessionDTO` 100% 引用自 `nonisolated` L0 `LunarBreezeModels`，本包严禁重定义任何跨网 `Codable` 结构。
- **`300s` 两阶段 `ACK` 幂等防半残不变量**：配对会话 TTL 硬锁定为 `PairingSessionDTO.defaultTTLSeconds = 300`（`300s`）；服务端在收到子设备 `POST /api/auth/pairing/ack` 前将状态保留在 `.claimed` 而不提前抹除 `pqKeyBundleCiphertext`，确保子设备弱网重试可幂等恢复，仅在本地密钥归档落盘校验通过并发送 `ACK` 后才置为 `.consumed` 彻底擦除。
- **全域密钥完备移交不变量**：主设备移交的压缩归档包必须完整涵盖活跃 IM `EpochKey`、`SHARED / DEPT / PERSONAL` 历代云盘 `SpaceEpochKey`、`PersonalDriveRootKey` 及 `accountRecallMasterSeed`，确保新授权子设备历史会话、全三层 `[L3 E2EE]` 云盘与单向撤回承诺/预像校验能力开箱可读。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`Argon2id` `16MiB` 锁页工作矩阵、主设备端组装的全域明文密钥归档 `SecureBuffer`、以及子设备端的临时 `HybridKEMKeyPair` 私钥，必须在封装出站或落盘回传 `ACK` 的同一作用域 `defer` 内立即 `zeroizeNow()`。
- **离线单元测试注入边界**：注入虚拟时钟、生物识别 Mock 与模拟中途断网的 `EncryptedTransporting` Mock，断言 ① 篡改 `PairingInitRequestDTO.tempPublicKey` 任一比特导致 7-Emoji SAS 剧变并被拦截；② 子设备首次 `consume` 后模拟落盘前崩溃未发 `ACK`，重启重调 `consumeAndAcknowledgePairingBundle` 仍能无损取回全域密钥包并在 `ACK` 后变为 `.consumed`。
