# `04-WikiDriveAttendanceCRM` · Wiki、云盘、考勤、日程、CRM 与设置 DTO 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/Collaboration/`）
- `WikiSpaceDTO.swift`、`WikiBlock.swift`、`WikiDocDTO.swift`
- `DriveFileDTO.swift`、`DriveShareLinkDTO.swift`、`DriveChunkStateDTO.swift`
- `AttendanceDTO.swift`、`CalendarEventDTO.swift`、`TodoItemDTO.swift`
- `CRMContactDTO.swift`、`BrandSettingsDTO.swift`、`AuditLogDTO.swift`

## Swift 6 公开接口契约
```swift
public enum WikiVisibility: String, Codable, Sendable {
    case publicEdit = "PUBLIC_EDIT", publicRead = "PUBLIC_READ", privateSpace = "PRIVATE"
}

public enum WikiACLPermission: String, Codable, Sendable {
    case read = "READ", edit = "EDIT", admin = "ADMIN"
}

public struct WikiBlock: Codable, Sendable, Identifiable, Equatable {
    public enum Kind: String, Codable, Sendable {
        case heading1, heading2, heading3, paragraph, todoItem
        case bulletList, numberedList, callout, codeBlock, divider, table, encryptedImage
    }
    public let id: UUID
    public var kind: Kind
    public var text: String
    public var attributes: [String: String]
}

public enum DriveSpaceType: String, Codable, Sendable, Hashable {
    case shared = "SHARED"
    case dept = "DEPT"
    case personal = "PERSONAL"
    case wikiMedia = "WIKI_MEDIA"
    /// 普通持久会话专属聊天附件隔离空间。
    case imAttachment = "IM_ATTACHMENT"
    /// 独立临时聊天（Temporary Chat）专属无痕附件隔离空间：临时会话结束或闲置 24h 连根销毁时仅擦除此空间关联 UUID，物理上 0% 可能误删任何云盘或持久会话正式文件！
    case imEphemeralAttachment = "IM_EPHEMERAL_ATTACHMENT"
}

public enum AttendanceFenceMode: String, Codable, Sendable {
    case softGPSWifi = "soft_gps_wifi"
    case strictGeo = "strict_geo"
}

public enum CalendarRecurrence: String, Codable, Sendable {
    case none = "NONE", weekly = "WEEKLY", monthly = "MONTHLY"
}

public enum CRMStage: String, Codable, Sendable, CaseIterable {
    case lead = "LEAD", following = "FOLLOWING", signed = "SIGNED", archived = "ARCHIVED"
}

public struct DriveFileDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let fileUUID: UUID
    public let spaceType: DriveSpaceType
    public let parentFolderID: Int64?
    public let isFolder: Bool
    public let sizeBytes: Int64
    public let currentVersion: Int
    public let isTrashed: Bool
    public let encryptedMetaBlob: Data
    public let updatedAt: Date
}
```
