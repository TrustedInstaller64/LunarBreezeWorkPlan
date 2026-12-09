# `03-MessagingApprovalBitable` · IM、审批与多维表 DTO 契约

## 对应未来源码文件（`Sources/LunarBreezeModels/Messaging/`、`Approval/`、`Bitable/`）
- `ConversationDTO.swift`、`EncryptedMessageSlice.swift`、`SealedInnerMessageEnvelope.swift`
- `VoiceMessagePayload.swift`、`CallSignalPayload.swift`
- `ApprovalTemplateDTO.swift`、`ApprovalInstanceDTO.swift`、`ApprovalTaskDTO.swift`、`ApprovalFlowNode.swift`
- `BitableAppDTO.swift`、`BitableFieldSchema.swift`、`BitableViewDTO.swift`、`BitableRecordDTO.swift`、`BitableAutomationDTO.swift`

## Swift 6 公开接口契约
```swift
public enum ConversationType: String, Codable, Sendable, Equatable {
    case direct = "DIRECT"
    case group = "GROUP"
    case botApproval = "BOT_APPROVAL"
    /// 对标 ChatGPT / Gemini 的独立临时 1v1 无痕会话（与普通持久单聊彻底物理隔离）。
    case temporaryDirect = "TEMPORARY_DIRECT"
    /// 对标 ChatGPT / Gemini 的独立临时多人无痕讨论组（与普通持久群聊彻底物理隔离）。
    case temporaryGroup = "TEMPORARY_GROUP"

    public var isTemporaryChat: Bool {
        self == .temporaryDirect || self == .temporaryGroup
    }
}

public struct ConversationDTO: Codable, Sendable, Identifiable, Equatable {
    public static let defaultTemporaryIdleTimeoutSeconds = 86_400 // 连续闲置 24h 自动整会话连根销毁
    public let id: Int64
    public let type: ConversationType
    public let name: String
    public let ownerUserID: Int64?
    public let currentEpoch: UInt32
    /// 普通持久会话恒为 nil（100% 不启用阅后即焚，零误删风险）；仅独立临时会话携带闲置超时与自动连根擦除时间戳。
    public let temporaryIdleTimeoutSeconds: Int?
    public let temporaryIdleExpiresAtEpochMs: Int64?
    public let encryptedLastMessagePreview: Data?
    public let encryptedAnnouncement: Data?
    public let lastMessageAtEpochMs: Int64?
}

public enum MessageType: String, Codable, Sendable {
    case text = "TEXT", voice = "VOICE", image = "IMAGE", file = "FILE"
    case forwardBundle = "FORWARD_BUNDLE", approvalCard = "APPROVAL_CARD"
    case callSignal = "CALL_SIGNAL", reactionDelta = "REACTION_DELTA", system = "SYSTEM"
}

/// 服务端可见的外层盲化帧分类（掩蔽真实业务消息子类型、发送者、@提及与表情表态）。
public enum OuterBlindFrameKind: String, Codable, Sendable {
    case sealedContent = "SEALED_CONTENT"
    case sealedReactionDelta = "SEALED_REACTION_DELTA"
    case systemEpochNotice = "SYSTEM_EPOCH_NOTICE"
}

/// 仅存在于 [L3 E2EE] 分桶填充密文内部的真实发送者与协同元数据信封（服务端与 DBA 0% 可见）。
public struct SealedInnerMessageEnvelope: Codable, Sendable, Equatable {
    public let senderUserID: Int64
    public let senderDeviceUUID: UUID
    public let innerMessageType: MessageType
    /// 硬绑定当前会话是否为临时无痕会话，杜绝攻击者将临时会话密文重放移植至持久会话。
    public let isTemporarySessionBound: Bool
    public let mentionedUserIDs: [Int64]        // 内收 @提及列表
    public let reactionEmojiDelta: String?      // "+👍" / "-👍" 定长填充表态增量
    public let reactionTargetMessageID: Int64?
    public let replyToMessageID: Int64?
    /// 若 innerMessageType == .forwardBundle 则为经 SecureZstd 锁页压缩后的归档载荷。
    public let bodyCipherOrUTF8Payload: Data
    /// 仅允许引用同一会话内的消息；临时会话消息硬禁跨会话引用、合并转发、置顶或转待办。
    public let replyPreviewUTF8: Data?
    /// 发送设备使用 senderSigningPrivateKey 对 (conversationID || isTemporarySessionBound || keyEpoch || clientMessageUUID || payloadSHA384) 的签名。
    public let senderDeviceSignature: Data
}

/// Store 内存列表与服务端 im_message 表对应的盲化密文切片（外层零明文 senderID、零 mentions、零 reactions；非可视区 0% 解密）。
public struct EncryptedMessageSlice: Codable, Sendable, Identifiable, Equatable {
    public let id: Int64
    public let clientMessageUUID: UUID
    public let conversationID: Int64
    public let isTemporarySession: Bool
    public let outerFrameKind: OuterBlindFrameKind
    public let keyEpoch: UInt32
    public let keyIndicator: UInt16?            // 2B 加密密钥指示符，加速离线多世代短路匹配
    public let ratchetChainIndex: UInt32?       // 1v1 外层步进序号，消除乱序/跳号试错
    public let paddedSealedEnvelope: Data       // 经 256B（或合并转发 1KB/4KB 粗桶）填充后的 AEAD 密文
    public let recallCommitmentSHA384: Data     // 32B 零知识撤回承诺 SHA384(recallPreimage)[0..<32]
    public let serverIssuedAtEpochMs: Int64
    public let sortBucket: Int64
    public let isRecalled: Bool
    public let isPinned: Bool
    public let estimatedHeightPt: Double?
}

public struct VoiceMessagePayload: Codable, Sendable, Equatable {
    public let audioFileUUID: UUID
    public let audioFileKeyBase64URL: String
    public let audioMime: String
    public let durationMs: Int
    public let waveform: [UInt8]
    public let transcript: String?
    public let transcriptLang: String?
    public let transcriptOrigin: String? // "sender_on_device" | "receiver_on_device"
}

public enum ApproveMode: String, Codable, Sendable {
    case any = "ANY", all = "ALL", sequential = "SEQUENTIAL", anySequential = "ANY_SEQUENTIAL"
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
    /// 兼容解码原版 "STATS" 映射为 `.dashboard`。
}
```
