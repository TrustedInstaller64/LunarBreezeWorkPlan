# `01-InviteAndPasskeyAuth` · 受控邀请激活与 Passkey 验签契约

## 对应未来源码文件（`Sources/ServerAuth/Passkey/`）
- `InviteActivationService.swift` — 一次性邀请码 `SHA-384` 常数时间核验与事务内原子作废器
- `WebAuthnCeremonyActor.swift` — 注册/登录 Challenge 签发（Redis/内存 `120s` 单次有效）与 COSE 公钥/`sign_count` 验签器
- `ColdRecoveryBackupService.swift` — `sys_user.encrypted_key_backup` (`[L3 E2EE]` 24 词 `Argon2id` 冷备包) 盲存取服务
- `AuthPasskeyController.swift` — `/api/auth/invite/*` 与 `/api/auth/passkey/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerAuthError: Error, Sendable, Equatable {
    case invalidOrExpiredInviteCode
    case accountDisabledOrLocked
    case passkeyVerificationFailed
    case clonedAuthenticatorDetected(storedCount: UInt32, incomingCount: UInt32)
    case pairingSessionExpiredOrTranscriptMismatch
}

public protocol PasskeyAuthenticating: Sendable {
    func verifyInviteAndBeginRegistration(username: String, inviteCode: borrowing SecureBuffer) async throws(ServerAuthError) -> Data
    func finishRegistrationAndIssueSession(attestationJSON: Data, masterPublicKey: HybridKEMPublicKey, firstDevice: DeviceDTO) async throws(ServerAuthError) -> AuthenticatedGatewayContext
    func verifyAssertionAndIssueSession(assertionJSON: Data, deviceUUID: UUID) async throws(ServerAuthError) -> AuthenticatedGatewayContext
}
```

## 前置条件与安全不变量
- **一次性激活不变量**：`finishRegistrationAndIssueSession` 必须在单个数据库事务内同时校验 `invite_expires_at > NOW()`、清空 `invite_code_hash = NULL`、写入 `master_*_pub` 与首台设备记录，并发重复提交必有一方失败回滚。
- **防克隆验证器不变量**：当验证器支持签名计数器（`sign_count > 0`）且收到的 `incomingCount <= storedCount` 时，立即抛出 `.clonedAuthenticatorDetected` 并冻结该凭证告警。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：客户端发来的邀请码明文置于 `SecureBuffer`，计算完 `SHA-384` 哈希后立即清零；刚派生的 L2 双向会话密钥写入会话存储后立刻擦除本地栈副本。
- **测试注入边界**：注入固定 WebAuthn `RelyingParty` 测试配置与虚拟时钟，覆盖过期邀请码、重放 Challenge 与回退 `sign_count` 三类负向用例。
