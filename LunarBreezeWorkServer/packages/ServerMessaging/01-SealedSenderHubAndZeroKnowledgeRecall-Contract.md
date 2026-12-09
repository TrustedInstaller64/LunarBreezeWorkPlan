# `01-SealedSenderHubAndZeroKnowledgeRecall` · 盲发件人枢纽与零知识撤回契约

## 对应未来源码文件（`Sources/ServerMessaging/BlindHub/`）
- `WebSocketConnectionRegistryActor.swift` — 本节点活跃连接池与 `ClusterCoordinating` 跨节点广播桥接器
- `SealedSenderIngestionService.swift` — 内存态核验 `im_member` 资格、`256B` 桶对齐校验、无 `sender_id` 盲写 `im_message` 与盲槽离线唤醒分发器
- `ZeroKnowledgeRecallVerifier.swift` — 基于 `SHA384(recallPreimage)[0..<32] == recall_commitment` 的无 `sender_id` 120s 撤回核验器
- `MessagingController.swift` — `/api/im/*` 与 `WSS /ws/im` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerMessagingError: Error, Sendable, Equatable {
    case notConversationMember
    case unalignedCiphertextBucket(actualBytes: Int, requiredMultiple: Int)
    case staleConversationEpoch(submitted: UInt32, current: UInt32)
    case epochCASConflict(currentEpoch: UInt32)
    case invalidEnvelopeSlotMultiple(slotCount: Int)
    case recallWindowExpiredOrInvalidPreimage
    case temporaryChatDisabledByEnterprisePolicy
    case operationForbiddenInTemporaryChat
    case unauthorizedTemporaryChatTermination
}

public struct BlindMessageSubmission: Codable, Sendable, Equatable {
    public let clientMessageUUID: UUID
    public let conversationID: Int64
    public let outerFrameKind: OuterBlindFrameKind
    public let keyEpoch: UInt32
    public let keyIndicator: UInt16?
    public let ratchetChainIndex: UInt32?
    public let paddedSealedEnvelope: Data       // 长度必须对齐 256B 步进（合并转发对齐 1KB/4KB 粗桶）
    public let recallCommitmentSHA384: Data     // 32B
    /// 仅当目标会话为 TEMPORARY_DIRECT / TEMPORARY_GROUP 时允许登记 IM_EPHEMERAL_ATTACHMENT 专属附件 UUID 供整会话连根销毁。
    public let ephemeralAttachmentUUIDs: [UUID]
    /// 档位 A 发送端附带的纪元盲化授权唤醒票据。
    public let offlineBlindPushTickets: [BlindPushTriggerTicketDTO]
}

public protocol BlindMessageIngesting: Sendable {
    /// 仅在内存验证 callerUserID 属于 conversationID 的合法成员且 keyEpoch == current_epoch，落库零 sender_id！
    /// 若目标会话为 TEMPORARY_* 独立临时会话，自动滑动续期会话级 temporary_expires_at = NOW() + temporary_idle_timeout_sec（默认 24h）。
    func ingestBlindMessage(
        caller: AuthenticatedGatewayContext,
        submission: BlindMessageSubmission
    ) async throws(ServerMessagingError) -> EncryptedMessageSlice

    /// 前置条件：独立临时会话（TEMPORARY_*）硬性拒绝置顶（抛 .operationForbiddenInTemporaryChat）。
    func setMessagePinned(caller: AuthenticatedGatewayContext, messageID: Int64, pinned: Bool) async throws(ServerMessagingError)

    /// 零知识撤回：常数时间核对 SHA384(recallPreimage)[0..<32] == row.recall_commitment 且 now - created_at <= 120s。
    func recallMessageZeroKnowledge(
        caller: AuthenticatedGatewayContext,
        messageID: Int64,
        recallPreimage: borrowing SecureBuffer
    ) async throws(ServerMessagingError)
}
```

## 前置条件与安全不变量
- **零发言社交图谱不变量**：`ingestBlindMessage` 核验完 `im_member` 权限与 `keyEpoch == conversation.current_epoch` 后，立刻丢弃 `caller.userID` 引用，写入 `im_message` 的行不包含任何发送者外键；撤回后自动将 `padded_sealed_envelope` 覆写为零字节、`recalled = true`、`pinned = false`。
- **`256B` 体积抗侧信道不变量**：若内层 AEAD 密文未对齐 `DeterministicBucketPadder.defaultIMBucketBytes (256)` 步进，服务端直接抛 `.unalignedCiphertextBucket` 拒绝入库。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：客户端发来的 `recallPreimage` 置于 `borrowing SecureBuffer`，完成 `SHA-384` 比对后立即清零，永不落盘。
- **测试注入边界**：单测验证 ① 同群非发送者无法猜出 `32B recallPreimage` 撤回他人消息（失败率 100%）；② 超过 `120s` 虚拟时钟后本人原像亦被拒绝；③ SQL 查询 `im_message` 表结构确证不存在 `sender_id` 列。
