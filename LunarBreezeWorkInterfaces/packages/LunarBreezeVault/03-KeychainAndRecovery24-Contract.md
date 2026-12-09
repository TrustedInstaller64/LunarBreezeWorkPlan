# `03-KeychainAndRecovery24` · 同步钥匙串与 24 词零知识冷恢复契约

## 对应未来源码文件（`Sources/LunarBreezeVault/Keychain/` & `Recovery/`）
- `SynchronizableKeychainStoring.swift` — 钥匙串存取协议
- `DataProtectionKeychainStore.swift` — 强制 `kSecUseDataProtectionKeychain: true` + `kSecAttrSynchronizable: true` + 共享 Access Group
- `InMemoryTestKeychainStore.swift` — 测试隔离内存钥匙串（对标 `MathAtlas` `KeychainManager` 测试隔离）
- `RecoveryMnemonic24.swift` — 256-bit 高熵 24 词助记词编解码与校验和验证
- `RecoveryBackupSealer.swift` — `Argon2id + HKDF-SHA384` 零知识根私钥冷备包封解

## Swift 6 公开接口契约
```swift
public enum KeychainItemKind: String, Sendable {
    case masterIdentityPrivateKey, cloudKitBackupKey, deviceSubPrivateKey, sessionEnvelopeKey
}

public protocol SynchronizableKeychainStoring: Sendable {
    func saveSecret(_ secret: borrowing SecureBuffer, kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError)
    func loadSecret(kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError) -> SecureBuffer?
    func deleteSecret(kind: KeychainItemKind, account: String, synchronizable: Bool) throws(VaultError)
}

public protocol RecoveryMnemonicSealing: Sendable {
    func generate24Words() throws(VaultError) -> [String]
    func validateChecksum(_ words: [String]) -> Bool
    func sealRootKeys(masterAndBackup: borrowing SecureBuffer, mnemonic: [String]) throws(VaultError) -> Data
    func unsealRootKeys(backupBlob: Data, mnemonic: [String]) throws(VaultError) -> SecureBuffer
}
```

## 安全不变量
- macOS 读写同步条目时**必须同时携带 `kSecUseDataProtectionKeychain: true`** 与共享组 `$(AppIdentifierPrefix)<ORG_IDENTIFIER>.LunarBreezeWork`，禁止落入老式本地文件钥匙串。
