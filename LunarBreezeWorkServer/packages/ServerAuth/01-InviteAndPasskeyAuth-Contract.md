# `01-InviteAndPasskeyAuth` · 单事务原子激活、Passkey 验签管理、冷备 CAS 与双因子重绑契约

## 对应未来源码文件（`Sources/ServerAuth/Passkey/`）
- `InviteAtomicActivationService.swift` — 单事务原子核验 `(username, inviteCode)`、绑定 Passkey、写入 `(master_signing_pub, cold_backup_kem_pub, encrypted_key_backup)` 与首台设备激活器
- `WebAuthnCeremonyActor.swift` — 注册/登录/重绑 Challenge 签发（`120s` 单次有效）、COSE 公钥/`sign_count` 防克隆验签与多 Passkey 凭证生命周期管理器
- `ColdBackupAndDualFactorRecoveryService.swift` — `key_backup_version` 乐观锁 CAS 增量冷备追加、「管理员 `15min` 一次性恢复码 + 24 词主钥挑战签名」双因子重绑 Passkey 及无 24 词递增 `identity_generation` 强制重置服务
- `AuthPasskeyController.swift` — `/api/auth/invite/*`、轨道一 0-RTT `/api/auth/passkey/assertion/*`、轨道二已登录 `/api/auth/passkey/credentials*`、`/api/auth/cold-backup/*` 与 `/api/auth/recovery/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerAuthError: Error, Sendable, Equatable {
    case invalidOrExpiredInviteCode
    case invalidOrExpiredRecoveryCode
    case masterSigningSignatureInvalid
    case accountDisabledOrLocked
    case passkeyVerificationFailed
    case cannotDeleteLastPasskeyCredential
    case clonedAuthenticatorDetected(storedCount: UInt32, incomingCount: UInt32)
    case coldBackupVersionConflict(expected: Int, actual: Int)
    case activeDeviceQuotaExceeded(maxAllowed: Int)
    case pairingSessionExpiredOrTranscriptMismatch
    case pairingInvalidStateTransition(current: PairingSessionStatus)
    case deviceNotFoundOrUnauthorized
    /// 基础设施 503 保险库锁定熔断透传（映射 DomainErrorCode.serverVaultSealed）。
    case vaultSealed
    /// 基础设施持久化错误透传。
    case persistence(PersistenceError)
}

// 跨网 DTO（ColdBackupSnapshot / ColdRecoveryChallengeInfo）已统一归口至 L0 LunarBreezeModels。

public protocol PasskeyAuthenticating: Sendable {
    /// 第一步预检（零消耗邀请码防弱网断流废码）：核验 PENDING 账号与 inviteCode SHA-384 有效性，签发 120s WebAuthn 注册 Challenge JSON。
    func beginInviteRegistrationChallenge(
        username: String,
        inviteCode: borrowing SecureBuffer
    ) async throws(ServerAuthError) -> Data

    /// POST /api/auth/invite/activate 单事务原子激活（根除消码与上传 24 词冷备分两步导致断网孤儿号）：
    /// 在单个数据库事务内以 session.rowWriteLockClause 锁住 sys_user 行，同时核验 invite_expires_at > nowMs 与 invite_code_hash、
    /// 验签 Passkey Attestation 与首台设备 masterSignature，原子清空 invite_code_hash = NULL、置 status = ACTIVE、
    /// 写入 master_signing_pub(32B) / master_*_pub / cold_backup_kem_pub(1600B) / initialEncryptedKeyBackup (key_backup_version = 1)，
    /// 插入 auth_passkey_credential 与首台 auth_user_device，登记 L2 会话并返回封装于 0-RTT 回包内的 IssuedSessionBootstrapDTO（含 sessionID + 32B c2sKey + 32B s2cKey）。
    func activateAccountAtomically(
        _ request: AtomicInviteActivationRequestDTO
    ) async throws(ServerAuthError) -> IssuedSessionBootstrapDTO

    /// Passkey 登录挑战与断言验签（前置不变量强校验 `user.status == .active && device.revoked_at == nil` 阻断停用用户或已吊销设备凭未删除 Passkey 凭证继续登录，否则抛 `.accountDisabledOrLocked` / `.deviceNotFoundOrUnauthorized`；同时强校验 `sign_count` 单调递增防验证器克隆，返回 IssuedSessionBootstrapDTO 供客户端注入轨道二会话双钥）。
    func beginPasskeyAssertionChallenge(username: String?) async throws(ServerAuthError) -> Data
    func verifyAssertionAndIssueSession(
        _ assertion: PasskeyAssertionPayload,
        deviceUUID: UUID
    ) async throws(ServerAuthError) -> IssuedSessionBootstrapDTO

    /// 已登录态 Passkey 凭证列表与安全删除（硬禁止删除用户名下最后一枚有效 Passkey）。
    func listPasskeyCredentials(caller: AuthenticatedGatewayContext) async throws(ServerAuthError) -> [PasskeyDTO]
    func deletePasskeyCredential(caller: AuthenticatedGatewayContext, passkeyID: Int64) async throws(ServerAuthError)

    /// 单向增量冷备拉取与乐观锁 CAS 追加（入新群/轮换云盘纪元时凭 ColdBackupHybridPublicKey 单向封装帧追加，失配抛 .coldBackupVersionConflict 返 409）。
    func fetchEncryptedColdBackup(caller: AuthenticatedGatewayContext) async throws(ServerAuthError) -> ColdBackupSnapshot
    func appendColdBackupFrameCAS(
        caller: AuthenticatedGatewayContext,
        request: ColdBackupAppendCASRequestDTO
    ) async throws(ServerAuthError) -> Int

    /// 全丢机双因子恢复第 1 步：核验管理员 15min 一次性恢复码有效后签发绑定 username 的主钥签名挑战与新 Passkey 注册选项。
    func initColdRecoveryChallenge(
        username: String,
        recoveryCode: borrowing SecureBuffer
    ) async throws(ServerAuthError) -> ColdRecoveryChallengeInfo

    /// 全丢机双因子恢复第 2 步（「管理员 15min 一次性恢复码 + 24 词 MasterSigningPrivateKey 挑战签名」双因子重绑 Passkey）：
    /// 单事务同时验过 recovery_code_hash（立即置 NULL 作废）与库内 master_signing_pub 挑战签名，注册新 Passkey 与新主设备，
    /// 吊销已丢失旧设备、清理旧 Passkey 凭证、递增 token_version 断开旧会话并置位关联群（第 14 表）与云盘（第 42 表）rotation_required = TRUE, dirty_since_epoch_ms = nowMs，原 24 词冷备与 identity_generation 完好延续，返回 IssuedSessionBootstrapDTO！
    func rebindPasskeyWithDualFactor(
        _ request: ColdRecoveryRebindRequestDTO
    ) async throws(ServerAuthError) -> IssuedSessionBootstrapDTO

    /// 无 24 词助记词灾难强制身份重置：核验管理员 15min 一次性恢复码后，同事务原子递增 sys_user.identity_generation += 1、
    /// 覆写全新主公钥与全新冷备包、吊销全部旧设备与旧 Passkey、递增 token_version 并置位所属全部群聊与部门/公共云盘 rotation_required = TRUE, dirty_since_epoch_ms = nowMs（触发全群身份变更黄牌告警），返回 IssuedSessionBootstrapDTO。
    func forceResetIdentityWithoutMnemonic(
        _ request: ColdRecoveryForceResetRequestDTO
    ) async throws(ServerAuthError) -> IssuedSessionBootstrapDTO
}
```

## 前置条件与安全不变量
- **单事务零孤儿号不变量**：`activateAccountAtomically` 中任一步（邀请码哈希失配、WebAuthn 验签失败、`masterSigningPublicKey.count != 32` 或首设备证书签名无效）均整事务原子回滚，邀请码保持未消耗状态。
- **双因子缺一不可重绑不变量**：仅凭管理员签发的 `15min` 一次性恢复码而无 24 词派生的 `MasterSigningPrivateKey` 有效签名，**100% 无法执行 `rebindPasskeyWithDualFactor` 冒用原身份公钥**（防内部管理员单点接管员工 E2EE 身份）；若走 `forceResetIdentityWithoutMnemonic`，则 `identity_generation` 必然递增，全公司联系人在密码学层立即可见黄牌身份变更告警。
- **停用/吊销阻断、防克隆与冷备 CAS 不变量**：`verifyAssertionAndIssueSession` 在颁布会话前必须强校验 `user.status == .active && device.revoked_at == nil`，严禁停用账户或已吊销设备凭未删 Passkey 凭证继续登录；验证器 `sign_count > 0` 且 `incomingCount <= storedCount` 必抛 `.clonedAuthenticatorDetected`；`appendColdBackupFrameCAS` 必须以 `WHERE id = $1 AND key_backup_version = $2` 原子 CAS 更新，杜绝双端同时入群静默覆盖密钥帧。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`inviteCode`、`recoveryCode` 及刚派生的 L2 双向会话密钥在完成常数时间 `SHA-384` 比对或写入会话存储的同一栈帧 `defer` 内立即 `zeroizeNow()`。
- **测试注入边界**：注入固定 WebAuthn `RelyingParty` 与虚拟时钟，覆盖 ① 断网重试 `activateAccountAtomically` 零孤儿号；② 并发 `appendColdBackupFrameCAS` 精准一方成功一方返 `.coldBackupVersionConflict`；③ 持真恢复码但伪造 24 词主钥签名调 `rebindPasskeyWithDualFactor` 100% 抛 `.masterSigningSignatureInvalid`；④ 删除最后一枚 Passkey 100% 抛 `.cannotDeleteLastPasskeyCredential`。
