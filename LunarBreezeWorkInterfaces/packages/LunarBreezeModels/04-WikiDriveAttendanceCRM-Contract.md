# `04-WikiDriveAttendanceCRM` · Wiki、云盘、考勤、日程、CRM 与设置 DTO 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/Collaboration/`）
- `WikiSpaceDTO.swift`、`WikiBlock.swift`、`WikiDocDTO.swift`、`WikiConflictPayloadDTO.swift`
- `DriveFileDTO.swift`、`DriveFileVersionDTO.swift`、`DriveShareLinkDTO.swift`、`DriveChunkStateDTO.swift`、`DrivePullRequestDTO.swift`
- `AttendanceDTO.swift`、`CalendarEventDTO.swift`（含下沉自 L3 的 `CreateCalendarEventInput`）、`TodoItemDTO.swift`
- `CRMContactDTO.swift`（含脱敏查重 `CRMDuplicateCheckResultDTO`）、`BrandSettingsDTO.swift`（含下沉自 L2/L3 的 `OpticalAccentPreset` 与 `IntegrationSlotsDTO`）、`AuditLogDTO.swift`

## Swift 6 公开接口契约
```swift
public enum OpticalAccentPreset: String, CaseIterable, Sendable, Codable {
    case skyAzure = "0071E3", cyanGlass, pineEmerald, warmAmber, twilightViolet, sakuraCrimson
}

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

public struct WikiSpaceDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let name: String
    public let visibility: WikiVisibility
    public let allowedDeptIDs: [Int64]
    public let ownerUserID: Int64
}

public struct WikiDocDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    /// 全栈统一 Int64 乐观锁版本号（彻底消除 Int32 vs Int64 失配，硬禁 forceOverwrite）。
    public let version: Int64
    public let spaceID: Int64
    public let parentID: Int64?
    public let titleUTF8Bytes: Data
    public let sortOrder: Int
    public let authorID: Int64
    public let updatedBy: Int64
    public let updatedAtEpochMs: Int64
}

public struct WikiDocContentDTO: Codable, Sendable, Equatable {
    public let doc: WikiDocDTO
    public let blocks: [WikiBlock]
}

/// Wiki 乐观锁 409 冲突响应载荷：返回最新版本号、修改人与最新块列表驱动客户端执行 WikiBlock.id 块级三路合并。
public struct WikiConflictPayloadDTO: Codable, Sendable, Equatable {
    public let docID: Int64
    public let latestVersion: Int64
    public let latestEditorUserID: Int64
    public let latestBlocks: [WikiBlock]
}

public enum DriveSpaceType: String, Codable, Sendable, Hashable {
    case shared = "SHARED"
    case dept = "DEPT"
    case personal = "PERSONAL"
    case wikiMedia = "WIKI_MEDIA"
    case imAttachment = "IM_ATTACHMENT"
    case imEphemeralAttachment = "IM_EPHEMERAL_ATTACHMENT"
}

public struct DriveFileDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let fileUUID: UUID
    public let spaceType: DriveSpaceType
    public let deptID: Int64?
    public let wikiSpaceID: Int64?
    public let parentFolderID: Int64?
    public let isFolder: Bool
    public let sizeBytes: Int64
    public let currentVersion: Int
    public let spaceEpoch: UInt32
    public let isTrashed: Bool
    public let encryptedMetaBlob: Data
    public let updatedAtEpochMs: Int64
}

public struct DriveFileVersionDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let fileID: Int64
    public let versionNo: Int
    public let spaceEpoch: UInt32
    public let storageBlobUUID: UUID
    public let sizeBytes: Int64
    public let encryptedMetaBlob: Data
    public let uploaderUserID: Int64
    public let createdAtEpochMs: Int64
}

/// 绑定静态历史版本 (boundVersionNo, boundSpaceEpoch) 的内部分享链接（文件升版必换新 FileKey，杜绝跨部门调岗员工偷看后续新版）。
public struct DriveShareLinkDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let token: String
    public let fileID: Int64
    public let boundVersionNo: Int
    public let boundSpaceEpoch: UInt32
    public let creatorUserID: Int64
    public let requiresAccessCode: Bool
    public let expiresAtEpochMs: Int64
    public let revokedAtEpochMs: Int64?
    public let downloadCount: Int
}

/// 分片上传会话与短期 X-LB-Capability 流票据状态（对应第 35 表 drive_chunk_upload 租约）。
public struct DriveChunkStateDTO: Codable, Sendable, Equatable {
    public let uploadSessionID: UUID
    public let storageBlobUUID: UUID
    public let spaceType: DriveSpaceType
    public let totalSizeBytes: Int64
    public let totalChunks: Int
    public let uploadedChunkIndices: [Int]
    /// 访问轨道三 PUT / GET 流端点的短期网关 HMAC 能力令牌（exp <= 300s，置于 X-LB-Capability Header）。
    public let capabilityToken: String
    public let capabilityExpiresAtEpochMs: Int64
    /// 仅 IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT 返回：由根密钥域 K_im_obj_proof 计算，供发送端直嵌 E2EE 消息密文。
    public let imObjectProofHMAC: Data?
    public let leaseExpiresAtEpochMs: Int64
}

public enum DrivePullRequestStatus: String, Codable, Sendable {
    case open = "OPEN", merged = "MERGED", rejected = "REJECTED", closed = "CLOSED"
}

public enum DrivePRResolutionMode: String, Codable, Sendable {
    case itemByItemCherryPick = "ITEM_CHERRY_PICK"
    case acceptWholePROrReject = "WHOLE_DECISION"
    case externalEditorFinalized = "EXTERNAL_FINALIZED"
}

/// 单条冲突描述（位于 [L3 E2EE] encrypted_conflict_manifest 内，预览差异采用 UTF-8 Data 避免常驻 String 堆拷贝）。
public struct DriveConflictItemDTO: Codable, Sendable, Identifiable, Equatable {
    public enum Granularity: String, Codable, Sendable {
        case textLineRange, xlsxCellOrFormulaShift, docxParagraphOrTable, pptxSlidePage, archiveSubpath, opaqueBinaryWholeFile
    }
    public let id: String
    public let granularity: Granularity
    public let locationLabel: String
    public let basePreviewUTF8: Data?
    public let remoteMainPreviewUTF8: Data?
    public let localPRPreviewUTF8: Data?
    public let supportsInlinePick: Bool
}

public struct DriveConflictManifestPayloadDTO: Codable, Sendable, Equatable {
    public let baseVersion: Int
    public let targetHeadVersion: Int
    public let conflictItems: [DriveConflictItemDTO]
}

public struct DriveEligibleReviewerDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let displayName: String
    public let deptID: Int64
    public let qualificationBadge: String
}

public struct DrivePullRequestDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let fileID: Int64
    public let spaceType: DriveSpaceType
    public let deptID: Int64?
    public let authorUserID: Int64
    public let baseVersion: Int
    public let targetHeadVersionAtSubmit: Int
    public let prHeadStorageUUID: UUID
    public let spaceEpoch: UInt32
    /// 认领第 35 表租约时保留的候选版 [L3 E2EE] 元数据（内封候选 .lbvault 的 32B FileKey，供审核端解密候选流及模式 ② 整版采纳跨纪元重封）。
    public let prEncryptedMetaBlob: Data
    public let encryptedConflictManifest: Data
    /// spaceType == .personal 时恒为 [authorUserID]，硬禁 ADMIN 介入裁决。
    public let selectedReviewerIDs: [Int64]
    public let status: DrivePullRequestStatus
    public let resolutionMode: DrivePRResolutionMode?
    public let resolvedByUserID: Int64?
    public let encryptedReviewNote: Data?
    public let createdAtEpochMs: Int64
    public let resolvedAtEpochMs: Int64?
}

public enum AttendanceFenceMode: String, Codable, Sendable {
    case softGPSWifi = "soft_gps_wifi"
    case strictGeo = "strict_geo"
}

public struct AttendanceShiftDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let name: String
    public let workStartHHMM: String
    public let workEndHHMM: String
    public let lateToleranceMinutes: Int
    /// 跨零点夜班切日线小时（默认凌晨 4 点，防凌晨签退错绑次日）。
    public let dayCutoffHour: Int
    public let workDays: [Int]
    public let isDefault: Bool
}

public enum CalendarRecurrence: String, Codable, Sendable {
    case none = "NONE", weekly = "WEEKLY", monthly = "MONTHLY"
}

public struct CreateCalendarEventInput: Codable, Sendable, Equatable {
    public let title: String
    public let startTimeEpochMs: Int64
    public let endTimeEpochMs: Int64
    public let roomName: String?
    public let recurrence: CalendarRecurrence
    public let recurrenceUntilEpochMs: Int64?
    public let participantUserIDs: [Int64]
    public let description: String?
    public let colorHex: String
}

public struct CalendarEventDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let titleUTF8Bytes: Data
    public let descriptionUTF8Bytes: Data?
    public let startTimeEpochMs: Int64
    public let endTimeEpochMs: Int64
    public let roomName: String?
    public let recurrence: CalendarRecurrence
    public let recurrenceUntilEpochMs: Int64?
    public let colorHex: String
    public let creatorUserID: Int64
    public let participantUserIDs: [Int64]
}

public struct TodoItemDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let titleUTF8Bytes: Data
    public let completed: Bool
    public let priority: String
    public let dueDateEpochMs: Int64?
}

public enum CRMStage: String, Codable, Sendable, CaseIterable {
    case lead = "LEAD", following = "FOLLOWING", signed = "SIGNED", archived = "ARCHIVED"
}

public struct CRMContactDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let companyName: String
    public let contactName: String
    public let stage: CRMStage
    public let ownerUserID: Int64
    /// 立项时固化的归属部门 ID（严守 RBAC DataScope，防销售调岗把原部门客户底牌带走）。
    public let ownerDeptID: Int64
    public let ownerDisplayName: String
    public let updatedAtEpochMs: Int64
}

/// CRM 盲索引脱敏防撞单响应：仅告知是否存在撞单及归属部门/跟进人显示名，0% 泄露联系方式与跟进纪要。
public struct CRMDuplicateCheckResultDTO: Codable, Sendable, Equatable {
    public let exists: Bool
    public let matchedOwnerDisplayName: String?
    public let matchedDeptID: Int64?
    public let matchedStage: CRMStage?
}

public struct CRMContactSecretsDTO: Codable, Sendable, Equatable {
    public let contactID: Int64
    public let phoneUTF8Bytes: Data
    public let emailUTF8Bytes: Data
    public let notesUTF8Bytes: Data
}

public struct BrandSettingsDTO: Codable, Sendable, Equatable {
    public let companyName: String
    public let productName: String
    public let subtitle: String
    public let logoURL: String?
    public let accentPreset: OpticalAccentPreset
    public let footerCopyright: String
    public let demoLoginEnabled: Bool
}

public struct IntegrationSlotsDTO: Codable, Sendable, Equatable {
    /// [Reserved Option · 保留备选方案，不参与实际项目执行]
    public var onlyOfficeEnabled: Bool
    public var onlyOfficeURL: String
    public var approvalWebhookURL: String
    public var maskedWebhookSecret: String // 读取恒为 "******"
    public var smtpHost: String
    public var smtpPort: Int
    public var attendanceFenceMode: AttendanceFenceMode
    public var temporaryChatAllowed: Bool
    /// 统一使用强量纲秒数 DurationSeconds（默认 86400s = 24h），彻底根除小时/秒混用误删会话隐患。
    public var temporaryChatIdleTimeout: DurationSeconds
}

public struct AuditLogDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let userID: Int64
    public let userName: String
    public let action: String
    public let targetType: String
    public let targetID: String
    public let createdAtEpochMs: Int64
}

public struct WikiSpaceACLEntryDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let spaceID: Int64
    public let userID: Int64
    public let permission: WikiACLPermission
    public let createdAtEpochMs: Int64
}

public struct WikiRevisionSummaryDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let docID: Int64
    public let versionNo: Int64
    public let editorUserID: Int64
    public let summary: String
    public let createdAtEpochMs: Int64
}

public struct WikiCommentRecordDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let docID: Int64
    public let authorUserID: Int64
    public let contentText: String
    public let createdAtEpochMs: Int64
}

public struct IssuedStreamCapabilityDTO: Codable, Sendable, Equatable {
    public let storageBlobUUID: UUID
    public let capabilityToken: String
    public let expiresAtEpochMs: Int64
    public let sizeBytes: Int64
    /// 仅当空间为 WIKI_MEDIA 且调用者通过实时 wiki_space_acl 校验时经轨道二会话加密回传，供阅读端即刻拷入 SecureBuffer 解密配图。
    public let wikiMediaFileKey32B: Data?
}

public enum ChunkUploadCompletionResult: Codable, Sendable, Equatable {
    case awaitingTransactionalClaim(uploadSessionID: UUID, storageBlobUUID: UUID, sizeBytes: Int64)
    case finalizedWikiMediaFile(DriveFileDTO)
    case finalizedZeroAttributionIMBlob(storageBlobUUID: UUID, spaceType: DriveSpaceType, sizeBytes: Int64, objectProofHMAC: Data)
}

public enum AttendancePunchSlot: String, Codable, Sendable, Equatable, CaseIterable {
    case checkIn = "CHECK_IN"
    case checkOut = "CHECK_OUT"
}

public struct AttendanceRuleDTO: Codable, Sendable, Equatable {
    public let id: Int64
    public let name: String
    public let fallbackWorkStartHHMM: String
    public let fallbackWorkEndHHMM: String
    public let fallbackLateToleranceMinutes: Int
    public let officeLocationName: String
    public let officeLatitude: Double
    public let officeLongitude: Double
    public let fenceRadiusMeters: Int
    public let allowedIPPrefixes: [String]
    public let fenceMode: AttendanceFenceMode
}

public struct AttendanceDailyRecordDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let userID: Int64
    public let workDateISO: String
    public let shiftName: String
    public let checkInEpochMs: Int64?
    public let checkOutEpochMs: Int64?
    public let checkInStatus: String
    public let checkOutStatus: String
    public let leaveType: String?
}

public struct TodayPunchStatusDTO: Codable, Sendable, Equatable {
    public let workDateISO: String
    public let shiftName: String
    public let checkInEpochMs: Int64?
    public let checkOutEpochMs: Int64?
    public let checkInStatus: String?
    public let checkOutStatus: String?
}

public struct AttendanceAppealDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let userID: Int64
    public let workDateISO: String
    public let punchSlot: AttendancePunchSlot
    public let targetTimeHHMM: String
    public let reasonUTF8Bytes: Data
    public let status: String
    public let reviewerUserID: Int64?
    public let reviewNoteUTF8Bytes: Data?
    public let handledAtEpochMs: Int64?
}

public struct AttendanceMonthlySummaryItemDTO: Codable, Sendable, Equatable {
    public let userID: Int64
    public let displayName: String
    public let deptID: Int64
    public let deptName: String
    public let shiftName: String
    public let yearMonthISO: String
    public let normalDays: Int
    public let lateCount: Int
    public let earlyLeaveCount: Int
    public let missingCheckInCount: Int
    public let missingCheckOutCount: Int
    public let approvedLeaveDays: Double
}

public enum L4SearchAssetCategory: String, Codable, Sendable, CaseIterable {
    case colleague = "COLLEAGUE"
    case approvalInstance = "APPROVAL"
    case bitableAppOrTable = "BITABLE"
    case wikiDocument = "WIKI"
    case crmContact = "CRM"
}

public struct L4ScopedSearchHitDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: String
    public let category: L4SearchAssetCategory
    public let targetRoute: AppRoute
    public let titleUTF8Bytes: Data
    public let score: Double
}

public struct WorkspaceDashboardSummary: Codable, Sendable, Equatable {
    public let pendingApprovalTaskCount: Int
    public let todayCheckInStatus: String?
    public let todayCheckOutStatus: String?
    public let unreadAnnouncementCount: Int
    public let unreadNotificationCount: Int
    public let upcomingTodos: [TodoItemDTO]
    public let recentWikiDocIDs: [Int64]
}

public struct AnnouncementItemSummary: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let title: String
    public let level: String
    public let pinned: Bool
    public let authorUserID: Int64
    public let isReadByCaller: Bool
    public let readCount: Int
    public let createdAtEpochMs: Int64
}

public struct AnnouncementDetailDTO: Codable, Sendable, Identifiable, Equatable {
    public var id: Int64 { summary.id }
    public let summary: AnnouncementItemSummary
    public let contentUTF8Bytes: Data
}

public struct InboxNotificationSummary: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let category: String
    public let titleUTF8Bytes: Data
    public let summaryUTF8Bytes: Data
    public let isRead: Bool
    public let targetRoute: AppRoute?
    public let createdAtEpochMs: Int64
}

public struct TemporaryChatEnterprisePolicy: Codable, Sendable, Equatable {
    public let allowed: Bool
    public let idleTimeout: DurationSeconds
}

public struct ColdBackupImportReceipt: Codable, Sendable, Equatable {
    public let restoredTableCount: Int
    public let restoredVaultBlobCount: Int
    public let activeMasterKeyVersion: String
    public let completedAtEpochMs: Int64
}

public struct SealedUnsealAttestationDTO: Codable, Sendable, Equatable {
    public let ceremonyNonce: Data
    public let ephemeralUnsealPublicKey: HybridKEMPublicKey
    public let tpmQuoteBlob: Data
    public let tpmQuoteSignature: Data
    public let akPublicKeyDER: Data
    public let pcrPolicyAuthorizeDigestSHA384: Data
    public let expiresAtEpochMs: Int64
}

public struct HardwareReanchorAuthorizationDTO: Codable, Sendable, Equatable {
    public let reanchorNonce: Data
    public let newMachineEKPublicKeyDER: Data
    public let newMachineAKPublicKeyDER: Data
    public let newMachineTPMQuoteBlob: Data
    public let newMachineTPMQuoteSignature: Data
    public let importedVaultKeyringEnvelope: Data
    public let firstExecutiveUserID: Int64
    public let firstExecutiveMasterSignature: Data
    public let secondExecutiveUserID: Int64
    public let secondExecutiveMasterSignature: Data
}
```

## 前置条件与安全不变量
- **个人盘 PR 自裁决不变量**：当 `DrivePullRequestDTO.spaceType == .personal` 时，`selectedReviewerIDs` 恒等于 `[authorUserID]`，任何超管 `ADMIN` 角色不得出现在审核人列表或介入裁决。
- **静态版本分享不变量**：`DriveShareLinkDTO` 严格绑定 `(boundVersionNo, boundSpaceEpoch)`，原文件升版生成新 `FileKey` 后旧分享链接仅能读取当时绑定的静态版本（吊销或移入回收站即失效）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`DriveConflictItemDTO.*PreviewUTF8` 在解封 `encryptedConflictManifest` 后立即拷入 `SecureBuffer` 供红绿卡片视图借用渲染，退出裁决页时同步清零。
- **离线单元测试注入边界**：`CollaborationModelTests` 校验全部 11 个补齐 DTO 在 `Int64 > 2^53`（HLC ID）下的 JSON 整数与十进制字符串双格式无损解码。
