# `01-DMABlockAndActivation` · 反 DMA + 全盘加密阻断页与单事务原子激活契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Public/`、`Stores/`、`Views/`）
- `Public/AuthModule.swift` — 实现 `FeatureModuleContract`（`.auth`）与 `AuthDependencies` 依赖装配容器
- `Public/AuthActivationError.swift` — 激活、门禁与助记词确认领域错误枚举
- `Views/DMABlockedView.swift` — 不可关闭、不可降级跳过的启动第 0 步双硬门禁阻断页（完整覆盖 `[LB-DMA-ERR-101/102/201/202/301/302/303/401]` 8 项错误码与修复指引）
- `Stores/InviteActivationStore.swift` — `@MainActor @Observable` 单事务原子邀请激活与助记词即焚状态机
- `Views/InviteActivationView.swift` — 服务器地址绑定、邀请码校验与 Passkey 硬件注册页
- `Views/RecoveryKeyBackupWizardView.swift` — 24 词光栅化展示、随机抽词核验与确认抄写销毁向导

## Swift 6 公开接口契约
```swift
public enum AuthActivationError: Error, Sendable, Equatable {
    case unsupportedDMABlockCode(DomainErrorCode)
    case invalidInviteCodeOrUsername
    case passkeyRegistrationCancelled
    case mnemonicNotYetGenerated
    case mnemonicVerificationMismatch
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public struct AuthDependencies: Sendable {
    public let dmaChecker: any DMAProtectionChecking
    public let vaultLifecycle: any VaultLifecycleControlling
    public let keychain: any SynchronizableKeychainStoring
    public let recoverySealer: any RecoveryMnemonicSealing
    public let transport: any EncryptedTransporting

    public init(
        dmaChecker: any DMAProtectionChecking,
        vaultLifecycle: any VaultLifecycleControlling,
        keychain: any SynchronizableKeychainStoring,
        recoverySealer: any RecoveryMnemonicSealing,
        transport: any EncryptedTransporting
    )
}

/// 完整渲染反 DMA + 免提权 OS 全盘加密（FileVault / BitLocker / LUKS）双硬门禁 8 项阻断码，零“忽略继续”入口。
@MainActor
public struct DMABlockedView: View {
    public static let supportedGateCodes: Set<DomainErrorCode> = [
        .dmaAppleUnavailable,       // [LB-DMA-ERR-101]
        .macOSFileVaultDisabled,    // [LB-DMA-ERR-102]
        .dmaWindowsDisabled,         // [LB-DMA-ERR-201]
        .windowsBitLockerDisabled,  // [LB-DMA-ERR-202]
        .dmaLinuxIOMMUMissing,      // [LB-DMA-ERR-301]
        .dmaLinuxIOMMUPassthrough,  // [LB-DMA-ERR-302]
        .linuxLUKSDisabled,         // [LB-DMA-ERR-303]
        .dmaAndroidIntegrityFailed  // [LB-DMA-ERR-401]
    ]

    public init(blockCode: DomainErrorCode, diagnosticDetail: String)
    public var body: some View { get }
}

@MainActor
public protocol InviteActivating {
    /// 第一步预检（零消耗邀请码防弱网断流废码）：经轨道一 0-RTT 核验 PENDING 账号与 inviteCode 有效性，返回 120s WebAuthn 注册 Challenge JSON 以衔接 `activateAccountAtomically`。
    func beginInviteRegistrationChallenge(
        username: String,
        inviteCode: borrowing SecureBuffer,
        serverBaseURL: URL
    ) async throws(AuthActivationError) -> Data

    /// 单事务原子激活（POST /api/auth/invite/activate）：
    /// 端侧先由 24 词确定性派生 (MasterSigningKeyPair, ColdBackupHybridKeyPair, CloudKitBackupKey, PersonalDriveRootKey) 并封装初始冷备块，
    /// 再将 username、inviteCode、Passkey 注册对象、32B 根验签公钥、1600B ColdBackupHybridPublicKey、初始冷备块与首台设备证书单请求原子提交，
    /// 消费服务端 0-RTT 回包 IssuedSessionBootstrapDTO 注入 EncryptedTransporting 会话双钥并即刻抹零解码缓冲；返回待用户抄写确认的 24 词。
    func activateAccountAtomically(
        _ request: AtomicInviteActivationRequestDTO,
        serverBaseURL: URL
    ) async throws(AuthActivationError) -> [String]

    /// 用户完成随机抽词核验并确认已离线抄写 24 词后立即调用：
    /// 同步擦除内存中的 24 词缓冲与 ColdBackupHybridKeyPair 私钥（ColdBackupPriv），
    /// 同步钥匙串仅保留根身份密钥、CloudKitBackupKey 与只加密公钥 ColdBackupHybridPublicKey（1600B）。
    func confirmRecoveryWordsTranscribedAndPurgeSecrets() throws(AuthActivationError)
}
```

## 前置条件与安全不变量
- **双硬门禁 8 码全覆盖零降级不变量**：`DMABlockedView` 必须对 `[LB-DMA-ERR-101/102/201/202/301/302/303/401]` 全部 8 个 `DomainErrorCode` 提供平台精确修复指引（含 macOS 开启 FileVault、Windows 开启内核 DMA 保护与 BitLocker、Linux 开启 IOMMU 非直通与 LUKS、Android StrongBox 完整性），严禁提供跳过按钮或解封任何本地密钥。
- **单事务原子激活防孤儿号不变量**：`AtomicInviteActivationRequestDTO` 必须非空携带 `username`、`inviteCode`、`passkeyRegistrationObject`、`masterSigningPublicKey`（`32B`）、`coldBackupKEMPublicKey`（`1600B`）与 `initialEncryptedKeyBackup`；服务端任一校验失败则整事务回滚且邀请码保持未核销态。
- **冷备单向公钥驻留不变量**：激活闭环后本机及同步钥匙串严禁保留 24 词原文与 `ColdBackupPriv` 解密私钥，仅保留 `ColdBackupHybridPublicKey` 供后续入群/云盘纪元轮换执行单向封装增量追加。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`beginInviteRegistrationChallenge` 的 `inviteCode` 借用缓冲在封装 0-RTT 请求帧后由调用方立即 `zeroizeNow()`；`activateAccountAtomically` 生成 `initialEncryptedKeyBackup` 的同一栈帧 `defer` 内清零派生种子；`confirmRecoveryWordsTranscribedAndPurgeSecrets()`（或激活向导退场/锁屏广播时）立即覆写清零内存中的 24 词字节缓冲、`ColdBackupPriv` 及光栅化位图纹理。
- **离线单元测试注入边界**：注入 `InMemoryTestKeychainStore`、确定性 `RecoveryMnemonicSealing` Mock 与拦截式 `EncryptedTransporting` Mock，断言 ① 8 种 `LB-DMA-ERR-*` 枚举值 100% 映射非空标题与指引；② 模拟 `/api/auth/invite/activate` 网络超时不会残留半激活本地凭据；③ 调用确认抄写后钥匙串内 `ColdBackupPriv` 查询恒为 `nil` 而 `ColdBackupHybridPublicKey` 完整可读。
