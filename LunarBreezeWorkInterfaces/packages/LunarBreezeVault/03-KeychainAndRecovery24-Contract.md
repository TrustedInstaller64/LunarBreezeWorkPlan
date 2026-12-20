# `03-KeychainAndRecovery24` · 同步钥匙串、`1-Pro` 单向增量 24 词冷备与全域密钥归档契约

## 对应未来源码文件（`Sources/LunarBreezeVault/Keychain/` & `Recovery/`）
- `SynchronizableKeychainStoring.swift` — 跨平台钥匙串与只加密冷备公钥存取协议
- `DataProtectionKeychainStore.swift` — `#if canImport(Security)` 强制 `kSecUseDataProtectionKeychain: true` + 共享 Access Group；`#else` Linux `libsecret` + `keyctl` 加密键值存储
- `InMemoryTestKeychainStore.swift` — 测试隔离内存钥匙串（对标 `MathAtlas` 测试零宿主污染）
- `RecoveryMnemonic24Deriver.swift` — 256-bit 24 词助记词编解码、确定性四把根密钥派生与首帧封存即焚器
- `IncrementalColdBackupSealer.swift` — 基于日常只加密公钥 `ColdBackupHybridPublicKey (1600B)` 的单向增量冷备帧封装与全丢机流式解封器
- `FullDomainKeyArchivePacker.swift` — 扫码配对两阶段 `ACK` 专用的全域压缩密钥归档打包与解包器（锁页 `zstd` + PQ-Hybrid）

## Swift 6 公开接口契约
```swift
/// 1600B 只加密单向增量冷备混合公钥（X25519 32B + ML-KEM-1024 1568B）：日常唯一驻留钥匙串的冷备凭证，彻底消除日常设备持有 24 词冷备私钥风险。
public typealias ColdBackupHybridPublicKey = HybridKEMPublicKey
public typealias ColdBackupHybridKeyPair = HybridKEMKeyPair

public enum KeychainItemKind: String, Sendable {
    /// 首台主设备用于交叉签发子设备证书的根签名私钥种子（由硬件安全芯片包裹保护）
    case masterIdentitySigningSeed
    case cloudKitBackupKey
    case personalDriveRootKey
    /// 账号级 32B 零知识撤回主种子（由 24 词 HKDF-SHA384("LB-ACCOUNT-RECALL-SEED-V1") 确定性派生并随扫码配对归档移交跨 7 端子设备）
    case accountRecallMasterSeed
    case deviceSubPrivateKey
    case sessionEnvelopeKey
}

/// 单向增量冷备帧与扫码配对全域归档统一覆盖的历史/活跃密钥域（每帧前置 16B HMAC(EpochKey, "LB-COLDBACKUP-TAG-V1" || scopeTLV) 盲化去重帧头支撑无私钥 409 去重重试）。
public enum ColdBackupEpochScope: Sendable, Equatable, Hashable {
    case imConversation(conversationID: Int64, epoch: UInt32)
    case driveSpace(spaceType: DriveSpaceType, deptID: Int64?, wikiSpaceID: Int64?, epoch: UInt32)
    case personalDriveRoot
    case accountRecallMasterSeed
}

/// 账号首次激活时由 24 词确定性派生的初始化产物（~Copyable；内部 ColdBackupHybridKeyPair 私钥与助记词缓冲在返回前已 100% 抹零）。
public struct InitialColdBackupBootstrapArtifact: ~Copyable, Sendable {
    public let masterSigningPublicKey: Data                     // 32B Ed25519 用户根验签公钥
    public let masterSigningPrivateSeed: SecureBuffer           // 32B 供首台主设备封存签发设备证书后即焚
    public let coldBackupPublicKey: ColdBackupHybridPublicKey   // 1600B 只加密公钥（日常持久化至钥匙串）
    public let initialEncryptedKeyBackup: Data                  // 首帧冷备密文（随 AtomicInviteActivationRequestDTO 单事务上云）
    public let cloudKitBackupKey: SecureBuffer                  // 32B
    public let personalDriveRootKey: SecureBuffer               // 32B
    public let accountRecallMasterSeed: SecureBuffer            // 32B
}

/// 全丢机输入 24 词恢复出的全量密钥包与双因子 Passkey 重绑挑战签名（~Copyable，严禁放入 Tuple / Array）。
public struct RecoveredColdBackupBundle: ~Copyable, Sendable {
    public let masterSigningPublicKey: Data
    public let masterSigningPrivateSeed: SecureBuffer
    public let coldBackupPublicKey: ColdBackupHybridPublicKey
    public let cloudKitBackupKey: SecureBuffer
    public let personalDriveRootKey: SecureBuffer
    public let accountRecallMasterSeed: SecureBuffer
    /// 供「管理员 15min 一次性恢复码 + 24 词主钥签名」双因子重绑（ColdRecoveryRebindRequestDTO）直接提交。
    public let challengeSignature: Data?
    /// 经 L0 标准线性非拷贝批容器承载的全部历史会话 EpochKey 与全云盘历代 SpaceEpochKey。
    public let historicalEpochKeys: SecureKeyedBufferBatch<ColdBackupEpochScope>
}

public protocol SynchronizableKeychainStoring: Sendable {
    func saveSecret(_ secret: borrowing SecureBuffer, kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError)
    func loadSecret(kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError) -> SecureBuffer?
    func deleteSecret(kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError)

    /// 存取 1600B 只加密单向冷备公钥（不含任何私钥材料，供各已授权设备免助记词单向追加冷备帧）。
    func saveColdBackupPublicKey(_ publicKey: ColdBackupHybridPublicKey, account: String, synchronizable: Bool) throws(VaultError)
    func loadColdBackupPublicKey(account: String) throws(VaultError) -> ColdBackupHybridPublicKey?
}

public protocol RecoveryMnemonicSealing: Sendable {
    func generate24Words() throws(VaultError) -> [String]
    func validateChecksum(_ words: [String]) -> Bool

    /// 1-Pro 首次激活确定性派生：(MasterSigningKeyPair, ColdBackupHybridKeyPair, CloudKitBackupKey, PersonalDriveRootKey)；
    /// 生成首帧冷备密文后，在同一栈帧内立即抹零 mnemonicWords 元素缓冲与 ColdBackupHybridKeyPair 私钥！
    func bootstrapInitialColdBackup(
        mnemonicWords: inout [String]
    ) throws(VaultError) -> InitialColdBackupBootstrapArtifact

    /// 日常免助记词单向增量冷备：当入新群或轮换云盘 SpaceEpochKey 时，仅凭钥匙串中的 ColdBackupHybridPublicKey (1600B) 单向 PQ-Hybrid 封装新纪元帧（配合 key_backup_version CAS 追加上云）。
    func sealIncrementalEpochKeyToColdBackupFrame(
        epochKey: borrowing SecureBuffer,
        scope: ColdBackupEpochScope,
        coldBackupPublicKey: ColdBackupHybridPublicKey
    ) throws(VaultError) -> Data

    /// 全丢机恢复与双因子重绑：用 24 词瞬时重派生 ColdBackupHybridKeyPair 解封首帧与全部增量冷备帧，可选对服务端重绑挑战签名，返回前立即再次抹零助记词与冷备私钥。
    func recoverFromColdBackupFrames(
        frames: [Data],
        mnemonicWords: inout [String],
        rebindChallengeToSign: Data?
    ) throws(VaultError) -> RecoveredColdBackupBundle
}

/// 扫码配对解包输出结构体（~Copyable，消除任何含 ~Copyable 成员的 Tuple 返回值）。
public struct UnpackedPairingKeyArchive: ~Copyable, Sendable {
    public let coldBackupPublicKey: ColdBackupHybridPublicKey
    public let keys: SecureKeyedBufferBatch<ColdBackupEpochScope>
}

/// 扫码配对（300s 两阶段 ACK）全域压缩密钥归档打包/解包器：移交全会话 EpochKey、全云盘历代 SpaceEpochKey 与个人盘根包裹键。
public protocol FullDomainKeyArchivePacking: Sendable {
    func packAndSealKeyArchive(
        epochAndRootKeys: borrowing SecureKeyedBufferBatch<ColdBackupEpochScope>,
        coldBackupPublicKey: ColdBackupHybridPublicKey,
        recipientTempPublicKey: HybridKEMPublicKey,
        pairingCanonicalTranscript: Data
    ) throws(VaultError) -> Data

    func unsealAndUnpackKeyArchive(
        ciphertextBlob: Data,
        recipientTempKeyPair: borrowing HybridKEMKeyPair,
        pairingCanonicalTranscript: Data
    ) throws(VaultError) -> UnpackedPairingKeyArchive
}
```

## 前置条件与安全不变量
- **`1-Pro` 冷备私钥零常驻不变量**：24 词助记词经 `Argon2id(16MiB, ops=2) + HKDF-SHA384` 确定性派生四把根密钥后，`ColdBackupHybridKeyPair` 的私钥**永不落入任何设备的 Keychain 或本地磁盘**；日常任意一台授权设备只需持有 `1600B` `ColdBackupHybridPublicKey` 即可单向追加新群 `EpochKey` 或云盘 `SpaceEpochKey`，即使单台在线设备被攻破也无法逆向解封历史冷备流。
- **Data Protection Keychain 强制同步组不变量**：`#if canImport(Security)` 下 macOS 与 iOS 读写钥匙串条目必须强制设置 `kSecUseDataProtectionKeychain: true` 与共享组 `$(AppIdentifierPrefix)<ORG_IDENTIFIER>.LunarBreezeWork`，彻底杜绝回落至 macOS 传统文件型 `login.keychain`。
- **全域归档锁页压缩与 Transcript 绑定不变量**：扫码配对打包全域历史密钥时，先在 `SecureBuffer` 内采用锁页 `zstd`（`<= 128KB` 窗口）无损压缩再以 `pairingCanonicalTranscript` 作为 AEAD AAD 封装，子设备在本地持久化成功发送阶段二 `ACK` 前服务端绝不提前销毁密文包。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`bootstrapInitialColdBackup` 与 `recoverFromColdBackupFrames` 在 `defer` 内原地覆写清空传入的 `mnemonicWords` 数组并调用 `ColdBackupHybridKeyPair` 销毁清零；`packAndSealKeyArchive` / `unsealAndUnpackKeyArchive` 内部的锁页 `zstd` 序列化明文缓冲在 AEAD 封装/解包完成的同一栈帧内 `zeroizeNow()`。
- **离线单元测试注入边界**：注入 `InMemoryTestKeychainStore` 与固定 24 词测试向量，在 `ColdBackupAndKeyArchiveTests` 中验证 ① 初始化后钥匙串 `0` 冷备私钥且连续追加 50 个增量帧均可由同一 24 词无损恢复；② 1,000 把历代会话与云盘 `SpaceEpochKey` 经 `FullDomainKeyArchivePacking` 压缩移交往返字节 100% 一致、篡改 `pairingCanonicalTranscript` 1 比特立即拒绝。
