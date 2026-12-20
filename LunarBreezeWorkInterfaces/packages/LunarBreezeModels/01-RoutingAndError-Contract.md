# `01-RoutingAndError` · 跨模块路由与全局错误码契约

## 对应未来源码文件（`Sources/LunarBreezeModels/PublicInterfaces/`）
- `AppRoute.swift` — 覆盖全部 12 个 L3 独立业务包的强类型深链路由枚举
- `DurationSeconds.swift` — 强量纲秒数封装类型（彻底消除 `Hours` vs `Seconds` 3600 倍混用误删隐患）
- `APIResponseEnvelope.swift` — 服务端统一 REST 响应外层结构与分页 DTO（兼容 `63-bit HLC Int64` JSON 整数与数字字符串双解）
- `DomainErrorCode.swift` — 跨平台统一业务与安全错误码（含反 DMA + 全盘加密双门禁 `LB-DMA-ERR-101..401`、云盘双 `409` 区分码与 `503` 保险库锁定码）

## Swift 6 公开接口契约
```swift
/// 强量纲秒数值类型：所有跨网超时配置（如独立临时聊天默认 86400s）统一以此传递，禁止裸传无单位 Int。
public struct DurationSeconds: RawRepresentable, Codable, Sendable, Equatable, Comparable, Hashable {
    public static let defaultTemporaryChatIdleTimeout = DurationSeconds(rawValue: 86_400)
    public let rawValue: Int64
    public init(rawValue: Int64)
    public init(hours: Int64) { self.rawValue = hours * 3_600 }
    public static func < (lhs: DurationSeconds, rhs: DurationSeconds) -> Bool { lhs.rawValue < rhs.rawValue }
}

public enum AppRoute: Hashable, Sendable, Codable {
    public enum Category: String, Hashable, Sendable, CaseIterable, Codable {
        case auth, org, settings, workspace, messaging, approval
        case bitable, wiki, drive, attendance, calendar, crm
    }

    case dmaBlocked(code: String)
    case authLogin
    case authInviteActivation(prefillCode: String?)
    case authColdRecoveryRebind
    case authDeviceManagement
    case workspaceHome
    case workspaceSpotlight(initialQuery: String?)
    case messagingConversation(id: Int64?, highlightMessageID: Int64?)
    /// 通讯录点击同事“发起加密私聊”专用解耦路由（category == .messaging）：由 LunarBreezeMessaging 匹配既有 1v1 会话或创建新单聊，严禁将 targetUserID 混填入 conversationID。
    case messagingDirectWithUser(targetUserID: Int64)
    case approvalCenter(instanceID: Int64?)
    case bitableApp(appID: Int64?, tableID: Int64?)
    case wikiDocument(spaceID: Int64?, docID: Int64?)
    case driveSpace(spaceType: DriveSpaceType, folderID: Int64?)
    /// 零横向依赖跨包深链：供聊天 DRIVE_PR_CARD 互动卡片与通知中心一键直达云盘冲突 PR 裁决页（category == .drive）。
    case drivePullRequest(prID: Int64)
    case attendanceHome(month: String?)
    case calendarHome(focusDateISO: String?)
    case orgDirectory(deptID: Int64?)
    case crmContacts(contactID: Int64?)
    case settingsSection(String?)

    public var category: Category { get }
}

public struct APIResponseEnvelope<T: Codable & Sendable>: Codable, Sendable {
    public let code: Int
    public let errorCode: DomainErrorCode?
    public let message: String?
    public let data: T?
    public let traceID: String?
}

public struct PageSlice<Item: Codable & Sendable>: Codable, Sendable {
    public let items: [Item]
    public let totalCount: Int
    public let page: Int
    public let pageSize: Int
}

extension PageSlice: Equatable where Item: Equatable {}

public enum DomainErrorCode: String, Codable, Sendable, CaseIterable {
    case dmaAppleUnavailable = "LB-DMA-ERR-101"
    case macOSFileVaultDisabled = "LB-DMA-ERR-102"
    case dmaWindowsDisabled = "LB-DMA-ERR-201"
    case windowsBitLockerDisabled = "LB-DMA-ERR-202"
    case dmaLinuxIOMMUMissing = "LB-DMA-ERR-301"
    case dmaLinuxIOMMUPassthrough = "LB-DMA-ERR-302"
    case linuxLUKSDisabled = "LB-DMA-ERR-303"
    case dmaAndroidIntegrityFailed = "LB-DMA-ERR-401"
    case unauthorized = "LB-AUTH-401"
    case forbidden = "LB-RBAC-403"
    case resourceNotFound = "LB-RES-404"
    case optimisticLockConflict = "LB-SYNC-409"
    case epochRotationRequired = "LB-EPOCH-DIRTY-409"
    case driveBaseVersionConflict = "LB-DRIVE-CAS-409"
    case deviceRevoked = "LB-DEV-410"
    case deviceQuotaExceeded = "LB-DEV-422"
    case rateLimited = "LB-RATE-429"
    case serverVaultSealed = "LB-VAULT-503"
}
```

## 前置条件与安全不变量
- **零横向耦合不变量**：12 个 L3 业务 Package 之间**严禁互相 `import`**，跨模块跳转一律发送 `AppRoute` 交由薄壳主工程协调分发。
- **双 `409` 精确分流不变量**：客户端收到 `.epochRotationRequired` 时必须先执行会话/云盘空间 `EpochKey` 旋转再重发；收到 `.driveBaseVersionConflict` 时触发本地 `SecureBuffer` 三路合并或引导创建 PR。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`APIResponseEnvelope.message` 与 `traceID` 严禁携带任何用户 PII、路径名或密钥片段。
- **离线单元测试注入边界**：`RoutingAndErrorTests` 遍历全部 `AppRoute` 分支断言 `category` 映射完备，并验证 `DurationSeconds(hours: 24).rawValue == 86_400` JSON 编解码恒为精确秒数。
