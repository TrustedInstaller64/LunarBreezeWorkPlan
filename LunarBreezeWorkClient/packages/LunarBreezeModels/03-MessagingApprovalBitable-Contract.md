# `03-MessagingApprovalBitable` · IM、审批与多维表 DTO 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/Messaging/`、`Approval/`、`Bitable/`）
- `ConversationDTO.swift`、`EncryptedMessageSlice.swift`、`SealedInnerMessageEnvelope.swift`、`AttachmentCapabilityEmbed.swift`
- `VoiceMessagePayload.swift`、`CallSignalPayload.swift`
- `ApprovalTemplateDTO.swift`、`ApprovalInstanceDTO.swift`、`ApprovalTaskDTO.swift`、`ApprovalFlowNode.swift`（含下沉自 L3 的 `AddSignPosition` / `RejectStrategy`）
- `BitableAppDTO.swift`、`BitableFieldSchema.swift`、`BitableViewDTO.swift`、`BitableRecordDTO.swift`、`BitableAutomationDTO.swift`、`CellRecalcDeltaBatch.swift`

## Swift 6 公开接口契约
```swift
public enum ConversationType: String, Codable, Sendable, Equatable {
    case direct = "DIRECT"
    case group = "GROUP"
    case botApproval = "BOT_APPROVAL"
    case temporaryDirect = "TEMPORARY_DIRECT"
    case temporaryGroup = "TEMPORARY_GROUP"

    public var isTemporaryChat: Bool {
        self == .temporaryDirect || self == .temporaryGroup
    }
}

public struct ConversationDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let type: ConversationType
    public let name: String
    public let ownerUserID: Int64?
    public let memberUserIDs: [Int64]
    public let currentEpoch: UInt32
    /// 设备吊销或成员离职触发的持久化脏纪元写屏障：为 true 时客户端发信前必须先旋转 currentEpoch + 1。
    public let rotationRequired: Bool
    public let temporaryIdleTimeout: DurationSeconds?
    public let temporaryIdleExpiresAtEpochMs: Int64?
    public let encryptedLastMessagePreview: Data?
    public let encryptedAnnouncement: Data?
    public let lastMessageAtEpochMs: Int64?
}

public enum MessageType: String, Codable, Sendable {
    case text = "TEXT", voice = "VOICE", image = "IMAGE", file = "FILE"
    case forwardBundle = "FORWARD_BUNDLE", approvalCard = "APPROVAL_CARD"
    case drivePRCard = "DRIVE_PR_CARD"
    case senderChainInit = "SENDER_CHAIN_INIT"
    case callSignal = "CALL_SIGNAL", reactionDelta = "REACTION_DELTA", system = "SYSTEM"
}

/// 服务端可见的外层盲化帧分类（SEALED_SENDER_CHAIN_INIT 为 1v1 设备自生单向发送子链种子分发帧，硬禁撤回）。
public enum OuterBlindFrameKind: String, Codable, Sendable {
    case sealedContent = "SEALED_CONTENT"
    case sealedReactionDelta = "SEALED_REACTION_DELTA"
    case sealedSenderChainInit = "SEALED_SENDER_CHAIN_INIT"
    case systemEpochNotice = "SYSTEM_EPOCH_NOTICE"
}

/// 直嵌于 E2EE 消息密文内的 IM 附件零归属能力凭证（接收端凭根密钥域持久 objectProofHMAC 零查归属表换取 300s X-LB-Capability 流票据）。
public struct AttachmentCapabilityEmbed: Codable, Sendable, Equatable {
    public let storageBlobUUID: UUID
    public let spaceType: DriveSpaceType // .imAttachment | .imEphemeralAttachment
    public let fileKey32B: Data          // 仅在 SecureBuffer 解封态瞬时解码，严禁写入明文日志
    public let objectProofHMAC: Data     // HMAC-SHA384(K_im_obj_proof, storageBlobUUID || spaceType)
    public let sizeBytes: Int64
}

/// 仅存在于 [L3 E2EE] 分桶填充密文内部的真实发送者与协同元数据信封（全字段纳入 Canonical Transcript 防伪签名）。
public struct SealedInnerMessageEnvelope: Codable, Sendable, Equatable {
    public let senderUserID: Int64
    public let senderDeviceUUID: UUID
    public let innerMessageType: MessageType
    public let isTemporarySessionBound: Bool
    public let mentionedUserIDs: [Int64]
    public let reactionEmojiDelta: String?
    public let reactionTargetMessageID: Int64?
    public let replyToMessageID: Int64?
    public let attachmentEmbed: AttachmentCapabilityEmbed?
    /// 会话内端到端捎带本设备当前纪元的第 1 盲槽（IM_PEER_TICKET）离线唤醒票据，供同伴缓存发信唤醒（服务端第 11 表保持零 user_id 外键）。
    public let senderBlindPushTicket: BlindPushTriggerTicketDTO?
    public let bodyCipherOrUTF8Payload: Data
    public let replyPreviewUTF8: Data?
    /// 必须覆盖 (conversationID || keyEpoch || clientMessageUUID || senderUserID || senderDeviceUUID || innerMessageType || isTemporarySessionBound || mentionedUserIDs || reaction* || reply* || attachmentEmbed || senderBlindPushTicket || SHA384(bodyCipherOrUTF8Payload) || SHA384(replyPreviewUTF8)) 全字段规范化 Transcript！
    public let senderDeviceSignature: Data
}

public struct EncryptedMessageSlice: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let clientMessageUUID: UUID
    public let conversationID: Int64
    public let isTemporarySession: Bool
    public let outerFrameKind: OuterBlindFrameKind
    public let keyEpoch: UInt32
    public let keyIndicator: UInt16?
    /// 1v1 设备自生单向发送链动态盲化 2B 指示符（无 EpochKey 者不可跨消息聚类设备）。
    public let blindedChainID: UInt16?
    /// 1v1 外层经 HMAC-SHA384 异或掩码后的子链序号（阻断 DBA 按单调递增序号聚类设备）。
    public let ratchetChainIndex: UInt32?
    public let paddedSealedEnvelope: Data
    /// 完整 48B 零截断盐化 SHA-384 撤回承诺（192-bit 抗 Grover 量子原像强度）。
    public let recallCommitmentSHA384: Data
    public let serverIssuedAtEpochMs: Int64
    public let sortBucket: Int64
    public let isRecalled: Bool
    public let isPinned: Bool
    public let estimatedHeightPt: Double?
}

/// 语音条载荷（不存普通 String 明文密钥或转写文稿，统一以字节数组置于 E2EE 密文内瞬时解入 SecureBuffer）。
public struct VoiceMessagePayload: Codable, Sendable, Equatable {
    public let attachment: AttachmentCapabilityEmbed
    public let audioMime: String
    public let durationMs: Int
    public let waveform: [UInt8]
    public let transcriptUTF8Bytes: Data?
    public let transcriptLang: String?
    public let transcriptOrigin: String? // "sender_on_device" | "receiver_on_device"
}

/// 实时语音编码协商档位（下沉至 L0 供跨网信令共用：Linux/Win/Android 及混编房间自动重协商至免专利 .opus48kFallback510k）。
public enum RealtimeVoiceCodecProfile: String, Codable, Sendable, Equatable {
    case aacELD48kMono192k = "AAC_ELD_48K_192K"
    case aacELD48kStereo320k = "AAC_ELD_48K_320K"
    case opus48kFallback510k = "OPUS_48K_510K_ROYALTY_FREE"
}

public struct RelayEndpointCandidateDTO: Codable, Sendable, Equatable {
    public let relayNodeID: String
    public let host: String
    public let udpPort: UInt16
    public let tlsTcpPort: UInt16 // 默认 443
    public let shortTermRelayToken: String
}

/// 通话信令载荷：携带目标 conversationID 与 mediaEpoch，物理切分服务端可调度的明文中继候选与端到端签名加密的 SFrame MediaEpochKey（支持中途跨端入会动态热重协商编码）。
public struct CallSignalPayload: Codable, Sendable, Equatable {
    public enum Action: String, Codable, Sendable {
        case offer, answer, renegotiateCodec, hangup, heartbeat
    }
    public let conversationID: Int64
    public let callUUID: UUID
    public let mediaEpoch: UInt32
    public let action: Action
    public let negotiatedCodec: RealtimeVoiceCodecProfile
    public let isSingleNodeRelayFallback: Bool
    public let relayCandidates: [RelayEndpointCandidateDTO] // 严禁包含任何客户端直连 host/srflx IP
    /// [L3 E2EE] 封装 SFrame MediaEpochKey 与发起设备签名。
    public let encryptedSFrameKeyEnvelope: Data?
}

public enum ApproveMode: String, Codable, Sendable {
    case any = "ANY", all = "ALL", sequential = "SEQUENTIAL", anySequential = "ANY_SEQUENTIAL"
}

public enum AddSignPosition: String, Codable, Sendable { case before = "BEFORE", after = "AFTER" }
public enum RejectStrategy: String, Codable, Sendable { case terminate = "TERMINATE", previousNode = "PREVIOUS" }

public struct ApprovalTemplateDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let name: String
    public let category: String
    public let timeoutHours: Int
    public let timeoutAction: String
    public let leaveLinkEnabled: Bool
    public let targetBitableTableID: Int64?
    public let enabled: Bool
}

public struct ApprovalInstanceDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let serialNo: String
    public let version: Int64
    public let templateID: Int64
    public let initiatorID: Int64
    public let initiatorDeptID: Int64
    public let currentStepIndex: Int
    public let status: String
    public let createdAtEpochMs: Int64
    public let finishedAtEpochMs: Int64?
}

public struct ApprovalTaskDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let instanceID: Int64
    public let stepIndex: Int
    public let stepRound: Int
    public let nodeName: String
    public let approveMode: ApproveMode
    public let assigneeID: Int64
    public let seqOrder: Int64
    public let status: String
    public let handledAtEpochMs: Int64?
}

/// 提交前动态条件路由解析预览节点（客户端与服务端 previewResolvedFlow 统一返回此类型）。
public struct ApprovalFlowNode: Codable, Sendable, Identifiable, Equatable {
    public var id: Int { stepIndex }
    public let stepIndex: Int
    public let nodeName: String
    public let approveMode: ApproveMode
    public let resolvedAssigneeUserIDs: [Int64]
    public let requiresSelfSelection: Bool
}

public struct ApprovalInstanceDetailDTO: Codable, Sendable, Equatable {
    public let instance: ApprovalInstanceDTO
    public let titleUTF8Bytes: Data
    public let formDataJSONUTF8Bytes: Data
    public let resolvedNodes: [ApprovalFlowNode]
    public let tasks: [ApprovalTaskDTO]
    public let comments: [ApprovalCommentRecord]
    public let ccUserIDs: [Int64]
}

public struct ApprovalWebhookLogDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let instanceID: Int64
    public let targetURL: String
    public let httpStatus: Int
    public let success: Bool
    public let attemptCount: Int
    public let responseSnippetUTF8Bytes: Data
    public let createdAtEpochMs: Int64
}

public enum BitableFieldType: String, Codable, Sendable, CaseIterable {
    case text = "TEXT", number = "NUMBER", progress = "PROGRESS"
    case singleSelect = "SINGLE_SELECT", multiSelect = "MULTI_SELECT"
    case date = "DATE", checkbox = "CHECKBOX", url = "URL"
    case user = "USER", attachment = "ATTACHMENT"
    case link = "LINK", lookup = "LOOKUP", rollup = "ROLLUP", formula = "FORMULA"
}

public enum BitableViewType: String, Codable, Sendable {
    case grid = "GRID", kanban = "KANBAN", calendar = "CALENDAR"
    case gallery = "GALLERY", dashboard = "DASHBOARD", form = "FORM"
}

public struct BitableFieldSchema: Codable, Sendable, Identifiable, Equatable {
    public let id: String
    public let name: String
    public let type: BitableFieldType
    public let formulaExpression: String?
    public let options: [String]
    /// 跨表关联（LINK / LOOKUP / ROLLUP）拓扑元数据，支撑 validateSyntaxAndDAG 跨表无环校验与级联重算。
    public let targetTableID: Int64?
    public let sourceLinkFieldID: String?
    public let targetFieldID: String?
    public let rollupAggregation: String?
}

public struct BitableAppDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let name: String
    public let icon: String
    public let description: String
    public let ownerUserID: Int64
}

public struct BitableViewDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: String
    public let name: String
    public let type: BitableViewType
    public let filterConfigJSON: String?
}

public struct BitableRecordDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let tableID: Int64
    public let rowOrder: Int64
    public let updatedAtEpochMs: Int64
}

public struct BitableAutomationDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let tableID: Int64
    public let name: String
    public let triggerType: String
    public let conditionFieldID: String?
    public let conditionOp: String
    public let actionType: String
    public let enabled: Bool
}

/// 服务端权威公式级联重算增量回包：updateCell 直接返回受影响行与关联 ROLLUP/LOOKUP 脏格新值，Tauri/Android 轻端直接消费渲染（免维护多语言公式引擎与整页重拉）。
public struct CellRecalcDeltaBatch: Codable, Sendable, Equatable {
    public struct CellDelta: Codable, Sendable, Equatable {
        public let tableID: Int64
        public let recordID: Int64
        public let fieldID: String
        public let formattedDisplayValue: String
        public let rawJSONValue: String
    }
    public let updatedAtEpochMs: Int64
    public let deltas: [CellDelta]
}

public struct BlindMessageSubmission: Codable, Sendable, Equatable {
    public let clientMessageUUID: UUID
    public let conversationID: Int64
    public let outerFrameKind: OuterBlindFrameKind
    public let keyEpoch: UInt32
    public let keyIndicator: UInt16?
    public let blindedChainID: UInt16?
    public let ratchetChainIndex: UInt32?
    public let paddedSealedEnvelope: Data
    public let recallCommitmentSHA384: Data
    public let ephemeralAttachmentUUIDs: [UUID]
    public let offlineBlindPushTickets: [BlindPushTriggerTicketDTO]

    public init(
        clientMessageUUID: UUID,
        conversationID: Int64,
        outerFrameKind: OuterBlindFrameKind,
        keyEpoch: UInt32,
        keyIndicator: UInt16?,
        blindedChainID: UInt16?,
        ratchetChainIndex: UInt32?,
        paddedSealedEnvelope: Data,
        recallCommitmentSHA384: Data,
        ephemeralAttachmentUUIDs: [UUID],
        offlineBlindPushTickets: [BlindPushTriggerTicketDTO]
    )
}

public struct SystemBotCertificateCSRDTO: Codable, Sendable, Equatable {
    public let botDeviceUUID: UUID
    public let keyUsage: DeviceCertificateKeyUsage
    public let keyRotationGeneration: Int
    public let botKEMPublicKey: HybridKEMPublicKey
    public let botSenderSigningPublicKey: Data
    public let canonicalSigningTranscript: Data
}

public struct VoiceCallJoinGrant: Codable, Sendable, Equatable {
    public let roomID: String
    public let currentParticipantCount: Int
    public let forceRelayOnly: Bool
    public let isSingleNodeRelayFallback: Bool
    public let negotiatedCodec: RealtimeVoiceCodecProfile
    public let relayCandidates: [RelayEndpointCandidateDTO]
}

public struct ApprovalCommentRecord: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let instanceID: Int64
    public let authorUserID: Int64
    public let actionTag: String
    public let contentText: String
    public let createdAtEpochMs: Int64
}

public struct ApprovalDelegateRecord: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let delegatorUserID: Int64
    public let delegateUserID: Int64
    public let startDateISO: String
    public let endDateISO: String
    public let enabled: Bool
    public let updatedAtEpochMs: Int64
}

public struct BatchApprovalExecutionReport: Codable, Sendable, Equatable {
    public let succeededTaskIDs: [Int64]
    public let failedByTaskID: [Int64: DomainErrorCode]
}

public struct ApprovalStatisticsSummary: Codable, Sendable, Equatable {
    public let totalSubmitted: Int
    public let approvedCount: Int
    public let rejectedCount: Int
    public let pendingCount: Int
    public let withdrawnCount: Int
    public let averageHandleDurationSeconds: Int64
}

public enum BitableSpreadsheetFormat: String, Codable, Sendable, Equatable {
    case xlsx = "XLSX"
    case csv = "CSV"
}

public struct BitableTableSchemaDTO: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let appID: Int64
    public let name: String
    public let timeZoneID: String
    public let fields: [BitableFieldSchema]
    public let views: [BitableViewDTO]
    public let editPolicy: String
    public let allowedUserIDs: [Int64]
    public let publicFormEnabled: Bool
    public let sortOrder: Int
}

public struct BitableProjectedQueryResult: Codable, Sendable, Equatable {
    public let records: PageSlice<BitableRecordDTO>
    public let projectedCells: [CellRecalcDeltaBatch.CellDelta]
}

/// 轨道一 0-RTT 免登录公开收集表单（/form/:tableId）脱敏字段定义：仅暴露可填写的非计算列与表时区，0% 泄露表内既有记录。
public struct PublicFormSchemaDTO: Codable, Sendable, Equatable {
    public let tableID: Int64
    public let formTitle: String
    public let timeZoneID: String
    public let writableFields: [BitableFieldSchema]
}
```

## 前置条件与安全不变量
- **内层全字段签名不变量**：`SealedInnerMessageEnvelope.senderDeviceSignature` 必须绑定全部协同元数据字段，防止在 `FORWARD_BUNDLE` 合并转发中携真签名篡改 `@提及`、表态或引用。
- **信令零直连 IP 不变量**：`CallSignalPayload.relayCandidates` 仅允许承载服务端中继端点，发现私有或客户端公网 `host/srflx` 地址立即丢弃。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`AttachmentCapabilityEmbed.fileKey32B` 与 `VoiceMessagePayload.transcriptUTF8Bytes` 仅在解封出内层信封的瞬时栈帧拷入 `SecureBuffer`，外层 `Data` 缓冲在解码后立即覆写清零。
- **离线单元测试注入边界**：`MessagingAndBitableModelTests` 验证 `"STATS"` 自动兼容解码为 `BitableViewType.dashboard`、`CallSignalPayload` `.opus48kFallback510k` 重协商编码往返与 `CellRecalcDeltaBatch` 增量合并幂等性。
