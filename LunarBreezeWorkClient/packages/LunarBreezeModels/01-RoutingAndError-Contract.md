# `01-RoutingAndError` · 跨模块路由与全局错误码契约

## 对应未来源码文件（`Sources/LunarBreezeModels/PublicInterfaces/`）
- `AppRoute.swift` — 覆盖全部 12 个 L3 独立业务包的强类型深链路由枚举
- `APIResponseEnvelope.swift` — 服务端统一 REST 响应外层结构与分页 DTO
- `DomainErrorCode.swift` — 跨平台统一业务与安全错误码（含 `LB-DMA-ERR-*`）

## Swift 6 公开接口契约
```swift
public enum AppRoute: Hashable, Sendable, Codable {
    public enum Category: String, Hashable, Sendable, CaseIterable, Codable {
        case auth, org, settings, workspace, messaging, approval
        case bitable, wiki, drive, attendance, calendar, crm
    }

    case dmaBlocked(code: String)
    case authLogin
    case authInviteActivation(prefillCode: String?)
    case authDeviceManagement
    case workspaceHome
    case workspaceSpotlight(initialQuery: String?)
    case messagingConversation(id: Int64?, highlightMessageID: Int64?)
    case approvalCenter(instanceID: Int64?)
    case bitableApp(appID: Int64?, tableID: Int64?)
    case wikiDocument(spaceID: Int64?, docID: Int64?)
    case driveSpace(spaceType: DriveSpaceType, folderID: Int64?)
    case attendanceHome(month: String?)
    case calendarHome(focusDateISO: String?)
    case orgDirectory(deptID: Int64?)
    case crmContacts(contactID: Int64?)
    case settingsSection(String?)

    public var category: Category { get }
}

public struct APIResponseEnvelope<T: Codable & Sendable>: Codable, Sendable {
    public let code: Int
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

public enum DomainErrorCode: String, Codable, Sendable {
    case dmaAppleUnavailable = "LB-DMA-ERR-101"
    case dmaWindowsDisabled = "LB-DMA-ERR-201"
    case dmaLinuxIOMMUMissing = "LB-DMA-ERR-301"
    case dmaLinuxIOMMUPassthrough = "LB-DMA-ERR-302"
    case dmaAndroidIntegrityFailed = "LB-DMA-ERR-401"
    case unauthorized = "LB-AUTH-401"
    case forbidden = "LB-RBAC-403"
    case optimisticLockConflict = "LB-SYNC-409"
    case rateLimited = "LB-RATE-429"
    case deviceRevoked = "LB-DEV-410"
}
```

## 不变量
- 12 个 L3 业务 Package 之间**严禁互相 `import`**，所有跨模块跳转一律发送 `AppRoute` 交由薄壳主工程协调分发。
