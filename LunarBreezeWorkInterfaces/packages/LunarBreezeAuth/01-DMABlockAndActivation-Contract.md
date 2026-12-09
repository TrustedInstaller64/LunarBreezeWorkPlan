# `01-DMABlockAndActivation` · DMA 阻断页与受控邀请激活契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Public/`、`Stores/`、`Views/`）
- `Public/AuthModule.swift` — 实现 `FeatureModuleContract`（`.auth`）与 `AuthDependencies`
- `Views/DMABlockedView.swift` — 不可关闭、不可降级跳过的启动第 0 步阻断页（精确显示 `[LB-DMA-ERR-*]` 与修复步骤）
- `Stores/InviteActivationStore.swift` — `@MainActor @Observable` 激活状态机
- `Views/InviteActivationView.swift`、`Views/RecoveryKeyBackupWizardView.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public struct AuthDependencies: Sendable {
    public let dmaChecker: any DMAProtectionChecking
    public let vaultLifecycle: any VaultLifecycleControlling
    public let keychain: any SynchronizableKeychainStoring
    public let recoverySealer: any RecoveryMnemonicSealing
    public let transport: any EncryptedTransporting
}

@MainActor
public protocol InviteActivating {
    func verifyInviteCode(_ code: String, serverBaseURL: URL) async throws(NetworkError) -> UserDTO
    /// 绑定 Passkey -> 生成主密钥对(X25519+MLKEM1024) + BackupKey -> 写入同步 Keychain -> 返回 24 词待确认。
    func completeActivationAndGenerateRecoveryWords() async throws -> [String]
    func confirmRecoveryWordsBackedUpAndUploadColdBackup() async throws
}
```
