# `02-IdentityOrgRBAC` · 身份、设备、组织架构与 RBAC 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/AuthAndOrg/`）
- `RBACPermission.swift` — 10 项功能权限点枚举、`DataScope` 4 级数据范围与防提权纯函数
- `RoleDTO.swift`、`DepartmentDTO.swift`、`UserDTO.swift` — 组织与成员核心编译级 DTO（含根验签公钥、单向冷备混合公钥与身份世代号）
- `PasskeyDTO.swift` — WebAuthn 挑战/断言、单事务原子激活请求、冷备 `key_backup_version` CAS 追加请求与「恢复码 + 24 词主钥签名」双因子重绑 DTO
- `DeviceDTO.swift` — 终端形态枚举、设备后量子双公钥、内层发言验签公钥与受限 `SYSTEM_BOT_ONLY` 证书用途枚举
- `PairingSessionDTO.swift` — `300s` 两阶段 `ACK` 二合一扫码配对会话、`ParsedPairingQR` 与 7-Emoji SAS 转录 DTO
- `BlindPushSlotDTO.swift` — 零 `user_id` 外键盲槽注册、第 2 盲槽 L4 绑定与档位 A 纪元盲化触发票据 DTO

## Swift 6 公开接口契约
```swift
public enum RBACPermission: String, Codable, Sendable, CaseIterable, Hashable {
    case orgManage = "org:manage"
    case roleManage = "role:manage"
    case brandManage = "brand:manage"
    case approvalTemplate = "approval:template"
    case approvalExport = "approval:export"
    case attendanceManage = "attendance:manage"
    case wikiAdmin = "wiki:admin"
    case bitableAdmin = "bitable:admin"
    case driveAdmin = "drive:admin"
    case crmManage = "crm:manage"
}

public enum DataScope: String, Codable, Sendable, Comparable {
    case selfOnly = "SELF"
    case deptOnly = "DEPT"
    case deptAndSub = "DEPT_AND_SUB"
    case allCompany = "ALL"
    public var rank: Int { get }
    public static func < (lhs: DataScope, rhs: DataScope) -> Bool { lhs.rank < rhs.rank }
}

public struct RoleDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let code: String
    public let name: String
    public let dataScope: DataScope
    public let permissions: Set<RBACPermission>
    public let isBuiltin: Bool
}

public struct DepartmentDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let name: String
    public let parentID: Int64?
    public let leaderUserID: Int64?
    public let sortOrder: Int
    public let createdAtEpochMs: Int64
}

public enum UserAccountStatus: String, Codable, Sendable {
    case pendingActivation = "PENDING", active = "ACTIVE", disabled = "DISABLED"
}

public struct UserDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let username: String
    public let displayName: String
    public let deptID: Int64
    public let roleCode: String
    public let status: UserAccountStatus
    public let shiftID: Int64?
    /// 32B Ed25519 用户根身份验签公钥（用于校验名下全部设备证书 masterSignature）。
    public let masterSigningPublicKey: Data?
    public let masterKEMPublicKey: HybridKEMPublicKey?
    /// 1600B 只加密单向增量冷备混合公钥（各端入新群/轮换云盘纪元时无需 24 词私钥即可单向封装追加冷备帧）。
    public let coldBackupKEMPublicKey: HybridKEMPublicKey?
    public let keyBackupVersion: Int
    /// 无 24 词强制身份重置时递增，触发全群身份变更黄牌告警。
    public let identityGeneration: Int
}

public struct PasskeyDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let credentialIDBase64URL: String
    public let label: String
    public let signCount: UInt32
    public let transports: [String]
    public let createdAtEpochMs: Int64
    public let lastUsedAtEpochMs: Int64?
}

public struct PasskeyAssertionPayload: Codable, Sendable, Equatable {
    public let challengeID: UUID
    public let credentialIDBase64URL: String
    public let authenticatorData: Data
    public let clientDataJSON: Data
    public let signature: Data
    public let userHandle: Data?
}

/// 单事务原子激活请求：防止消码与上传 24 词冷备分两步导致断网孤儿号。
public struct AtomicInviteActivationRequestDTO: Codable, Sendable, Equatable {
    public let username: String
    public let inviteCode: String
    public let passkeyRegistrationObject: Data
    public let clientDataJSON: Data
    public let masterSigningPublicKey: Data       // 32B
    public let masterKEMPublicKey: HybridKEMPublicKey
    public let coldBackupKEMPublicKey: HybridKEMPublicKey
    public let initialEncryptedKeyBackup: Data
    public let firstDeviceRegistration: DeviceDTO
}

/// 单向增量冷备乐观锁 CAS 追加请求（绑定 key_backup_version 防双端并发入群覆盖）。
public struct ColdBackupAppendCASRequestDTO: Codable, Sendable, Equatable {
    public let expectedKeyBackupVersion: Int
    public let appendedOpaqueBackupFrame: Data
}

/// 全丢机「管理员 15min 一次性恢复码 + 24 词主钥挑战签名」双因子重绑 Passkey 请求。
public struct ColdRecoveryRebindRequestDTO: Codable, Sendable, Equatable {
    public let username: String
    public let challengeID: UUID
    public let adminOneTimeRecoveryCode: String
    public let masterSigningKeyChallengeSignature: Data
    public let newPasskeyRegistrationObject: Data
    public let clientDataJSON: Data
    public let newPrimaryDevice: DeviceDTO
}

/// 全丢机且无 24 词助记词时的强制身份重置请求（递增 identity_generation += 1 触发全群黄牌告警，独立于邀请码激活 DTO）。
public struct ColdRecoveryForceResetRequestDTO: Codable, Sendable, Equatable {
    public let username: String
    public let challengeID: UUID
    public let adminOneTimeRecoveryCode: String
    public let newPasskeyRegistrationObject: Data
    public let clientDataJSON: Data
    public let newMasterSigningPublicKey: Data
    public let newMasterKEMPublicKey: HybridKEMPublicKey
    public let newColdBackupKEMPublicKey: HybridKEMPublicKey
    public let newInitialEncryptedKeyBackup: Data
    public let newPrimaryDevice: DeviceDTO
}

public struct ColdBackupSnapshot: Codable, Sendable, Equatable {
    public let keyBackupVersion: Int
    public let identityGeneration: Int
    public let encryptedKeyBackup: Data
}

public struct ColdRecoveryChallengeInfo: Codable, Sendable, Equatable {
    public let challengeID: UUID
    public let masterKeyChallengeTranscript: Data
    public let webAuthnRegistrationOptionsJSON: Data
    public let expiresAtEpochMs: Int64
}

public enum DevicePlatform: String, Codable, Sendable {
    case macOS = "macos", iOS = "ios", iPadOS = "ipados", visionOS = "visionos"
    case macOSCLI = "macos_cli", windowsGUI = "windows_gui"
    case linuxGUI = "linux_gui", linuxCLI = "linux_cli", android = "android"
}

public enum DeviceCertificateKeyUsage: String, Codable, Sendable {
    case standardMemberDevice = "MEMBER_DEVICE"
    /// 仅限创始超管主钥签发的审批机器人受限证书：客户端仅在 BOT_APPROVAL 会话接受，硬禁入任何普通单聊/群聊。
    case systemBotOnly = "SYSTEM_BOT_ONLY"
}

public struct DeviceDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let deviceUUID: UUID
    public let platform: DevicePlatform
    public let deviceName: String
    public let keyUsage: DeviceCertificateKeyUsage
    public let publicKey: HybridKEMPublicKey
    public let senderSigningPublicKey: Data
    public let masterSignature: Data
    /// 签发该证书的根身份用户 ID（普通设备为本人 userID；SYSTEM_BOT_ONLY 受限机器人证书为签发该证书的创始超管 userID，供客户端对照已钉扎法定高管公钥集离线验签）。
    public let signedByUserID: Int64?
    public let lastSeenAtEpochMs: Int64?
    public let revokedAtEpochMs: Int64?
    public var isActive: Bool { revokedAtEpochMs == nil }
}

/// 成员活跃标准设备目录快照（附服务端权威快照毫秒时间戳，供 rotateEpochCAS / rotateDriveSpaceEpochCAS 校验并发吊销 dirty_since_epoch_ms 防盲槽 TOCTOU）。
public struct VerifiedDeviceDirectorySnapshotDTO: Codable, Sendable, Equatable {
    public let snapshotEpochMs: Int64
    public let devicesByUserID: [Int64: [DeviceDTO]]
}

public enum PairingSessionStatus: String, Codable, Sendable {
    case pending = "PENDING", approved = "APPROVED", claimed = "CLAIMED", consumed = "CONSUMED", expired = "EXPIRED"
}

/// 轻量光通道哈希钉扎二维码载荷（lbpair://v1?code=<pairingCode>&th=<base64url(transcriptSHA384)>，仅 ~110B Version 5 QR，支持 lbw CLI 终端字符打印与隔屏秒扫，彻底规避双把 1600B ML-KEM-1024 公钥超出 QR Version 40 2953B 物理上限）。
public struct ParsedPairingQR: Codable, Sendable, Equatable {
    public let pairingCode: String
    public let transcriptSHA384: Data // 48B SHA-384(canonicalTranscript)
}

/// 扫码配对阶段 1（子设备 0-RTT 发起）完整公钥组：物理分离长期设备收信公钥 devicePublicKey（写入 auth_user_device 持久解封群/云盘信封）与一次性配对封装公钥 tempPublicKey（ACK 后即焚私钥保障配对归档前向保密）。
public struct PairingInitRequestDTO: Codable, Sendable, Equatable {
    public let pairingCode: String
    public let deviceUUID: UUID
    public let targetPlatform: DevicePlatform
    public let targetDeviceName: String
    public let devicePublicKey: HybridKEMPublicKey
    public let tempPublicKey: HybridKEMPublicKey
    public let senderSigningPublicKey: Data
    public var canonicalTranscript: Data { get }
}

/// 扫码配对阶段 3（子设备 0-RTT 提取）私钥持有证明（PoP）请求：强制使用阶段 1 锁定的 senderSigningPrivateKey 对 ("LB-PAIR-CONSUME-V1" || pairingCode || clientReplyPubSHA384 || timestampEpochMs) 执行 Ed25519 签名，100% 封死办公区被动偷拍二维码抢调 consume 劫持会话或抢发 ACK 毁包。
public struct PairingConsumeRequestDTO: Codable, Sendable, Equatable {
    public let pairingCode: String
    public let timestampEpochMs: Int64
    public let senderPoPSignature: Data
}

/// L2 轨道二已登录会话双钥自举响应 DTO（由单事务激活、Passkey 登录、双因子重绑、无助记词身份重置及扫码配对阶段 3 consume 统一返回；客户端解封后即刻将 c2sKey32B/s2cKey32B 移入 SecureBuffer/钥匙串并抹零外层解码缓冲）。
public struct IssuedSessionBootstrapDTO: Codable, Sendable, Equatable {
    public let sessionID: String
    public let c2sKey32B: Data
    public let s2cKey32B: Data
    public let user: UserDTO
    public let device: DeviceDTO
}

/// 持片高管法定仲裁根公钥钉扎条目（同时钉扎于 PCR 15 TPM2_PolicyAuthorize 镜像只读配置与 vault_keyring.envelope AEAD AAD 认证头中，零 SQL 依赖核验 SEALED 解封与异机换锚双签）。
public struct ExecutiveQuorumPublicKeyPinDTO: Codable, Sendable, Equatable {
    public let executiveUserID: Int64
    public let ed25519PublicKey32B: Data
}

public struct PairingSessionDTO: Codable, Sendable, Equatable {
    public static let defaultTTLSeconds = 300
    public let pairingSessionID: Int64
    public let pairingCode: String
    public let status: PairingSessionStatus
    public let transcriptSHA384: Data
    public let pqKeyBundleCiphertext: Data?
    public let issuedSessionBootstrap: IssuedSessionBootstrapDTO?
    public let registeredDevice: DeviceDTO?
    public let expiresAtEpochMs: Int64
}

/// 盲槽分类：档位 A 下聊天点对点盲票槽与服务端系统助手（审批/日程/自动化）专用盲槽物理双槽隔离。
public enum BlindPushSlotKind: String, Codable, Sendable {
    case imPeerTicketSlot = "IM_PEER_TICKET"
    case systemBotDedicatedSlot = "SYSTEM_BOT_DEDICATED"
}

public enum BlindPushRoutingTier: String, Codable, Sendable {
    case tierAClientSuppliedTicketsOnly = "TIER_A_CLIENT_TICKETS"
    case tierBPlusAHybridEphemeralHMAC = "TIER_B_PLUS_A_HYBRID_RESERVED"
}

public struct BlindPushSlotRegistrationDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let slotKind: BlindPushSlotKind
    public let pushChannel: String        // "APNS" | "FCM"
    public let devicePushToken: String
    public let pushPayloadKey32B: Data
    public let triggerVerifierSHA384: Data
    public let ttlSeconds: Int
}

/// 轨道二将第 2 盲槽（SYSTEM_BOT_DEDICATED）投递凭证绑定至 auth_user_device.system_blind_slot_envelope [L4 Enc]。
public struct SystemBlindSlotBindingDTO: Codable, Sendable, Equatable {
    public let systemBlindSlotID: UUID
    public let systemTriggerHMACToken: Data
}

public struct BlindPushTriggerTicketDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let boundConversationEpoch: UInt32
    public let epochBlindGrantSignature: Data
    public let hmacAuthToken: Data
}

public struct EphemeralBlindRouteHintReservedDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let routingTier: BlindPushRoutingTier
}

public enum RBACPolicyEvaluator: Sendable {
    public static func canActor(
        roleCode actorRole: String,
        permissions actorPerms: Set<RBACPermission>,
        scope actorScope: DataScope,
        manageTargetRole targetRole: String,
        targetPermissions: Set<RBACPermission>,
        targetScope: DataScope
    ) -> Bool
}
```

## 前置条件与安全不变量
- **防提权不变量**：`RBACPolicyEvaluator.canActor` 对任何 `actorRole != "ADMIN"` 操作 `"ADMIN"`、或目标权限集/数据范围超出操作者自身边界的请求恒返回 `false`。
- **设备上限与受限证书不变量**：同一 `UserDTO.id` 下 `isActive == true` 的 `DeviceDTO` 数量恒 `<= 8`；`keyUsage == .systemBotOnly` 的证书严禁出现在普通 `DIRECT / GROUP` 成员设备列表中。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`AtomicInviteActivationRequestDTO.inviteCode`、`ColdRecoveryRebindRequestDTO.adminOneTimeRecoveryCode` 及 `IssuedSessionBootstrapDTO` 中的 `c2sKey32B / s2cKey32B` 在解封转入锁页 `SecureBuffer` 后同一栈帧内立即清零传输缓冲。
- **离线单元测试注入边界**：`IdentityAndRBACModelTests` 参数化遍历 4 级 `DataScope` 与 10 项 `RBACPermission` 子集组合，验证越权组合 100% 拦截及 `PairingInitRequestDTO.canonicalTranscript` 确定性字节编码。
