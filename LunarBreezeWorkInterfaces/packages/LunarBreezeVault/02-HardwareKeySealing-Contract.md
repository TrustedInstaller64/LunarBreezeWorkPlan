# `02-HardwareKeySealing` · 安全芯片主密钥封存与跨平台解封契约

## 对应未来源码文件（`Sources/LunarBreezeVault/HardwareSeal/`）
- `VaultError.swift` — 保险箱统一编译级错误域（覆盖双门禁、硬件芯片、钥匙串、`1-Pro` 冷备与零化世代号）
- `HardwareKeySealing.swift` — 硬件安全芯片包裹协议与默认平台工厂
- `SecureEnclaveMLKEMSealer.swift` — `#if canImport(Security)` 隔离：Apple SEP 原生 `SecureEnclave.MLKEM1024.PrivateKey`（旧款不支持 PQ-SEP 芯片自动回退 `SecureEnclave.P256`）
- `LinuxTPMKeyringSealer.swift` — `#if !canImport(Security)` 隔离：Linux TPM 2.0（`tss-esapi`）硬件封存与 `libsecret` + Linux Kernel Keyring（`keyctl` 会话内存环）实现
- `InMemoryTestKeySealer.swift` — 仅单元测试注入使用的锁页内存隔离桩（零真实 SEP / TPM 访问）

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
    case coldBackupPublicKeyMissing
    case coldBackupFrameCorrupted(index: Int)
    case keyArchiveSerializationFailed(String)
    case generationTokenInvalidated
    case vaultLocked
}

public enum HardwareSealBackend: String, Sendable {
    case appleSEPMLKEM1024
    case appleSEPP256
    case linuxTPM2
    case linuxSecretServiceAndKeyctl
    case inMemoryTest
}

public protocol HardwareKeySealing: Sendable {
    var activeBackend: HardwareSealBackend { get }
    func sealVaultMasterKey(_ key: borrowing SecureBuffer) async throws(VaultError) -> Data
    func unsealVaultMasterKey(from sealedBlob: Data) async throws(VaultError) -> SecureBuffer
}

public enum HardwareKeySealerPlatformFactory: Sendable {
    /// 编译期通过 #if canImport(Security) 自动绑定 Apple SEP ML-KEM-1024 封存器，#else 绑定 Linux TPM 2.0 / libsecret + keyctl 封存器。
    public static func makeDefaultSealer(
        dmaGateVerified: Bool
    ) throws(VaultError) -> any HardwareKeySealing
}
```

## 前置条件与安全不变量
- **双硬门禁前置条件**：调用 `makeDefaultSealer`、`sealVaultMasterKey` 或 `unsealVaultMasterKey` 前必须已通过 `DMAAndFullDiskEncryptionChecking.verifyHardwareDMAAndFullDiskEncryption()`（`dmaGateVerified == true`），否则立即抛出 `.dmaGateNotPassed`。
- **`#if canImport(Security)` 跨平台物理隔离不变量**：
  - Apple 端（`#if canImport(Security)`）：SEP 硬件包裹私钥在芯片内生成且永不可导出，优先绑定 `SecureEnclave.MLKEM1024.PrivateKey` 抗量子硬件句柄，解封出的 `LocalVaultMasterKey` 直接写入 `SecureBuffer`；
  - Linux `lbw` 端（`#else`）：零 Apple `Security` 框架引用，优先通过 `/dev/tpmrm0`（TPM 2.0）封装，无物理 TPM 的开发机回退 `libsecret` 配合 `keyctl` 会话内核环（`KEY_SPEC_SESSION_KEYRING`），严禁将裸 `LocalVaultMasterKey` 落盘至明文配置文件。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`sealVaultMasterKey` / `unsealVaultMasterKey` 内部计算出的芯片 KEM/ECDH 共享秘密与 `HKDF-SHA384` 包裹子密钥必须在同一栈帧 `defer` 内立即执行 `MemoryZeroizer.wipe` / `zeroizeNow()`；生物识别取消或 AEAD Tag 校验失败时立即抹零预分配输出页。
- **离线单元测试注入边界**：测试套件统一注入 `InMemoryTestKeySealer`（`activeBackend == .inMemoryTest`），无需触发 macOS Touch ID 系统弹窗或挂载 Linux `/dev/tpmrm0` 即可离线验证主密钥封解往返、密文篡改拒绝与未过 DMA 门禁阻断。
