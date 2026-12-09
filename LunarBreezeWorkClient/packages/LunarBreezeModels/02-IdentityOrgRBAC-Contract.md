# `02-IdentityOrgRBAC` · 身份、设备、组织架构与 RBAC 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/AuthAndOrg/`）
- `RBACPermission.swift` — 10 项功能权限点枚举、`DataScope` 4 级数据范围与防提权纯函数
- `RoleDTO.swift`、`DepartmentDTO.swift`、`UserDTO.swift` — 组织与成员核心 DTO
- `PasskeyDTO.swift` — WebAuthn 注册/登录挑战与凭证描述 DTO
- `DeviceDTO.swift` — 全 9 种终端形态枚举与设备后量子双公钥 + 设备内层发言验签公钥 DTO
- `PairingSessionDTO.swift` — 二合一扫码配对会话与 `Argon2id` 7-Emoji SAS 转录 DTO（`120s` TTL）
- `BlindPushSlotDTO.swift` — 零 `user_id` 外键盲槽加密推送订阅注册与一次性盲化触发票据 DTO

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

public enum DevicePlatform: String, Codable, Sendable {
    case macOS = "macos", iOS = "ios", iPadOS = "ipados", visionOS = "visionos"
    case macOSCLI = "macos_cli", windowsGUI = "windows_gui"
    case linuxGUI = "linux_gui", linuxCLI = "linux_cli", android = "android"
}

public struct DeviceDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let deviceUUID: UUID
    public let platform: DevicePlatform
    public let deviceName: String
    public let publicKey: HybridKEMPublicKey
    /// 用于群内 Sealed Sender 内层消息防伪造验签的设备 Ed25519 / P-256 公钥（经用户主密钥交叉签名背书）。
    public let senderSigningPublicKey: Data
    public let masterSignature: Data
    public let lastSeenAt: Date?
    public let revokedAt: Date?
    public var isActive: Bool { revokedAt == nil }
}

/// 盲槽分类：档位 A 下聊天点对点盲票槽与服务端系统助手（审批/日程/自动化）专用盲槽物理双槽隔离。
public enum BlindPushSlotKind: String, Codable, Sendable {
    case imPeerTicketSlot = "IM_PEER_TICKET"
    case systemBotDedicatedSlot = "SYSTEM_BOT_DEDICATED"
}

/// 盲槽推送路由隔离档位：当前仅激活实现 tierA，完整预留长远 tierBPlusAHybrid（大群易失内存 HMAC 混淆路由 + 绝密 1v1 档位 A）协议扩展位。
public enum BlindPushRoutingTier: String, Codable, Sendable {
    case tierAClientSuppliedTicketsOnly = "TIER_A_CLIENT_TICKETS"
    case tierBPlusAHybridEphemeralHMAC = "TIER_B_PLUS_A_HYBRID_RESERVED"
}

/// 零社交图谱盲槽推送订阅注册请求（服务端落入独立无 user_id 外键的 push_blind_subscription 表）。
public struct BlindPushSlotRegistrationDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let slotKind: BlindPushSlotKind
    public let pushChannel: String        // "APNS" | "FCM"
    public let devicePushToken: String
    public let pushPayloadKey32B: Data    // 客户端生成的 32B 对称推送载荷密钥（服务端 L4 加密存储）
    public let triggerVerifierSHA384: Data
    public let ttlSeconds: Int
}

/// 档位 A 发送端随消息提交的盲化推送触发票据（绑定会话纪元盲化授权证明：踢人或设备吊销推进 epoch 后前成员持有的旧盲票立即作废，杜绝恶意空敲钟耗电）。
public struct BlindPushTriggerTicketDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let boundConversationEpoch: UInt32
    public let epochBlindGrantSignature: Data
    public let hmacAuthToken: Data
}

/// 长远演进预留接口（Phase 当前不启用）：档位 B+A 混合模式下客户端向纯内存无持久化混淆路由登记活跃盲槽。
public struct EphemeralBlindRouteHintReservedDTO: Codable, Sendable, Equatable {
    public let blindSlotID: UUID
    public let routingTier: BlindPushRoutingTier
}

/// 纯函数防越权校验器（前后端 100% 共用，彻底消除硬编码角色名旁路）。
public enum RBACPolicyEvaluator {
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
