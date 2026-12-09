# `02-HardwareKeySealing` · 安全芯片主密钥封存契约

## 对应未来源码文件（`Sources/LunarBreezeVault/HardwareSeal/`）
- `VaultError.swift` — 保险箱统一错误域
- `HardwareKeySealing.swift` — 硬件芯片包裹协议
- `SecureEnclaveMLKEMSealer.swift` — 优先 `SecureEnclave.MLKEM1024.PrivateKey`，旧芯片自动降级 `SecureEnclave.P256`
- `LinuxTPMKeyringSealer.swift` — Linux TPM 2.0（`tss-esapi`）与 `libsecret` / `keyctl` 会话内存密钥实现
- `InMemoryTestKeySealer.swift` — 仅测试态使用的内存隔离桩（不触碰真实 SEP / TPM）

## Swift 6 公开接口契约
```swift
public enum VaultError: Error, Sendable, Equatable {
    case dmaGateNotPassed
    case hardwareEnclaveUnavailable
    case biometricAuthCanceled
    case sealFailed(String)
    case unsealFailed(String)
    case keychainOSStatus(Int32)
    case invalidRecoveryMnemonic
    case vaultLocked
}

public enum HardwareSealBackend: String, Sendable, Codable {
    case appleSEPMLKEM1024, appleSEPP256, linuxTPM2, linuxSecretService, inMemoryTest
}

public protocol HardwareKeySealing: Sendable {
    var activeBackend: HardwareSealBackend { get }
    func sealVaultMasterKey(_ key: borrowing SecureBuffer) async throws(VaultError) -> Data
    func unsealVaultMasterKey(from sealedBlob: Data) async throws(VaultError) -> SecureBuffer
}
```
