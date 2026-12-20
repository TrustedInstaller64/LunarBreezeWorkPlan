# `01-SealedSenderHubAndZeroKnowledgeRecall` · 持久会话管理、盲发件人枢纽与零知识撤回契约

## 对应未来源码文件（`Sources/ServerMessaging/BlindHub/`）
- `WebSocketConnectionRegistryActor.swift` — 本节点活跃连接池与 `ClusterCoordinating` 跨节点广播桥接器（单文件 `<= 280` 行）
- `PersistentConversationMemberService.swift` — 持久单聊/群聊创建、群成员增删（移除成员同事务置 `rotation_required = TRUE`）、已读回执推进服务（单文件 `<= 320` 行）
- `SealedSenderIngestionService.swift` — 内存态核验活跃 `im_member`、强验 `rotation_required == false`、1v1 `sealedSenderChainInit` & `blinded_chain_id` 支持、`256B` 桶门禁、`HLCInt64IDGenerator` 免查库盲写 `im_message` 与档位 A 盲槽唤醒分发器（单文件 `<= 340` 行）
- `ZeroKnowledgeRecallVerifier.swift` — 强验调用者仍属活跃 `im_member`、拦截 `sealedSenderChainInit` 控制帧并调用 L0 `ZeroKnowledgeRecallCrypto.computeSaltedCommitmentSHA384` 常数时间核对完整 **`48B` 盐化 `SHA-384` 承诺（零截断，`192-bit` 抗量子原像安全）**的 120s 撤回核验器（单文件 `<= 220` 行）
- `MessagingController.swift` — `/api/im/*` 与 `WSS /ws/im` 路由装配（单文件 `<= 300` 行）

## Swift 6 公开接口契约
```swift
public enum ServerMessagingError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case conversationNotFound
    case notConversationMember
    case groupAdminPermissionRequired
    /// 会话处于设备吊销或成员移除后的持久化脏纪元态（映射 HTTP 409 LB-EPOCH-DIRTY-409），客户端必须先旋转纪元再发信。
    case epochRotationRequired
    case unalignedCiphertextBucket(actualBytes: Int, requiredMultiple: Int)
    case staleConversationEpoch(submitted: UInt32, current: UInt32)
    case epochCASConflict(currentEpoch: UInt32)
    case invalidEnvelopeSlotMultiple(slotCount: Int)
    /// 1v1 设备自生单向发送子链初始化帧 SEALED_SENDER_CHAIN_INIT 与系统纪元通知帧硬禁撤回。
    case controlFrameRecallForbidden(OuterBlindFrameKind)
    case recallWindowExpiredOrInvalidPreimage
    case botCertificateForbiddenInStandardConversation
    case botCertificateNotYetActivated
    case invalidSuperAdminBotCertificateSignature
    case temporaryChatDisabledByEnterprisePolicy
    case operationForbiddenInTemporaryChat
    case unauthorizedTemporaryChatTermination
    case invalidEphemeralAttachmentBinding
}

// 跨网盲化消息投递 DTO（BlindMessageSubmission）已统一归口至 L0 LunarBreezeModels。

public protocol PersistentConversationManaging: Sendable {
    func listConversations(
        caller: AuthenticatedGatewayContext
    ) async throws(ServerMessagingError) -> [ConversationDTO]

    func listMessageSlices(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        beforeMessageID: Int64?,
        limit: Int
    ) async throws(ServerMessagingError) -> [EncryptedMessageSlice]

    /// 按 (conversationID, epoch) 定向查询全部 outer_frame_kind == .sealedSenderChainInit 的 1v1 子链初始化切片（供离线重连设备 O(1) 补齐发送链种子，免倒翻万条历史记录）。
    func listEpochChainInitSlices(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        epoch: UInt32
    ) async throws(ServerMessagingError) -> [EncryptedMessageSlice]

    /// 使用 HLCInt64IDGenerator 免查库生成会话与信封主键，创建持久单聊（DIRECT，按规范化 direct_pair_key = "minID:maxID" 唯一索引幂等复用既有 1v1 单聊）或持久群聊（GROUP），硬禁掺入 systemBotOnly 成员，返回填充完整 memberUserIDs 的 ConversationDTO。
    func createPersistentConversation(
        caller: AuthenticatedGatewayContext,
        isGroup: Bool,
        name: String,
        memberUserIDs: [Int64],
        initialEpochBlindTicketPubkey: Data,
        initialEnvelopes: [UserFourSlotEnvelopeBatch],
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> ConversationDTO

    /// 邀请新成员入持久群：在 session.rowWriteLockClause 下校验群主/管理员资格并校验新成员无 systemBotOnly 受限设备，
    /// 强验 current_epoch == expectedPreviousEpoch && (dirty_since_epoch_ms == nil || dirty_since_epoch_ms! < directorySnapshotEpochMs) 阻断并发吊销设备导致盲槽重加密 TOCTOU，
    /// 同事务推进纪元至 expectedPreviousEpoch + 1、写入全员 4/8 槽位信封并同步清零 rotation_required = FALSE, dirty_since_epoch_ms = NULL（失配立即回滚抛 .epochCASConflict）。
    func addGroupMembers(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        newMemberUserIDs: [Int64],
        expectedPreviousEpoch: UInt32,
        directorySnapshotEpochMs: Int64,
        newEpochBlindTicketPubkey: Data,
        envelopesByMember: [UserFourSlotEnvelopeBatch],
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> UInt32

    /// 更新持久群加密群公告：仅限持久群（type == .group）群主/管理员，且 im_conversation.rotation_required == false、current_epoch == expectedEpoch 时在 rowWriteLockClause 下更新 encryptedAnnouncement（[L3 E2EE]），返回更新后的 ConversationDTO；
    /// 若命中脏纪元抛 .epochRotationRequired，若非持久群抛 .operationForbiddenInTemporaryChat，若非群主/管理员抛 .groupAdminPermissionRequired，若纪元失配抛 .staleConversationEpoch。
    func updateGroupAnnouncement(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        expectedEpoch: UInt32,
        encryptedAnnouncement: Data,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> ConversationDTO

    /// 移除持久群成员：在 session.rowWriteLockClause 同事务内物理删除目标 im_member 行，并立即置位 im_conversation.rotation_required = TRUE, dirty_since_epoch_ms = epochMillis，阻断旧纪元后续发信。
    func removeGroupMember(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        targetUserID: Int64,
        epochMillis: Int64
    ) async throws(ServerMessagingError)

    /// 推进调用者在该会话的已读游标 last_read_message_id 并清零 unread_count，跨节点广播 readReceiptAdvanced。
    func advanceReadReceipt(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        lastReadMessageID: Int64
    ) async throws(ServerMessagingError)
}

public protocol BlindMessageIngesting: Sendable {
    /// 发信前置强验：① caller.userID 属于活跃 im_member；② im_conversation.rotation_required == false（若为 true 立即抛 .epochRotationRequired 返 409）；③ keyEpoch == current_epoch 且 recallCommitmentSHA384.count == 48；
    /// ④ 若目标会话非 TEMPORARY_* 却携带非空 submission.ephemeralAttachmentUUIDs，立即拦截抛 .invalidEphemeralAttachmentBinding；若为 TEMPORARY_* 且携带非空 ephemeralAttachmentUUIDs，同事务强验其属 IM_EPHEMERAL_ATTACHMENT 且仅绑定至当前 conversationID（禁止跨临时会话借刀误删他人附件）。
    /// 支持 1v1 禁撤回控制帧 OuterBlindFrameKind.sealedSenderChainInit、blinded_chain_id INT 与经异或掩码后的 ratchet_chain_index BIGINT 落库并跨节点广播，落盘 0 sender_id！
    /// 若目标会话为 TEMPORARY_*，按会话强量纲 temporary_idle_timeout_sec 滑动续期 temporary_expires_at = epochMillis + timeoutSec * 1000。
    func ingestBlindMessage(
        caller: AuthenticatedGatewayContext,
        submission: BlindMessageSubmission,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> EncryptedMessageSlice

    /// 置顶/取消置顶：校验活跃 im_member；独立临时会话（TEMPORARY_*）硬性拒绝置顶（抛 .operationForbiddenInTemporaryChat）。
    func setMessagePinned(
        caller: AuthenticatedGatewayContext,
        messageID: Int64,
        pinned: Bool
    ) async throws(ServerMessagingError)

    /// 零知识撤回：强制补验 ① caller.userID 当前仍属该会话活跃 im_member（封死被踢前成员凭残留原像撤回群消息）；② row.outer_frame_kind != .sealedSenderChainInit 且 != .systemEpochNotice；
    /// ③ epochMillis - row.created_at <= 120_000 且常数时间核对完整 48B 盐化承诺 ZeroKnowledgeRecallCrypto.computeSaltedCommitmentSHA384(conversationID: row.conversation_id, clientMessageUUID: row.client_msg_uuid, recallPreimage32B: recallPreimage) == row.recall_commitment（零截断，192-bit 抗 Grover 量子原像安全）。
    func recallMessageZeroKnowledge(
        caller: AuthenticatedGatewayContext,
        messageID: Int64,
        recallPreimage: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerMessagingError)
}
```

## 前置条件与安全不变量
- **脏纪元写屏障不变量（`LB-EPOCH-DIRTY-409`）**：凡因成员移除、员工停用或设备吊销置位 `im_conversation.rotation_required == true` 的会话，`ingestBlindMessage` 必须在首步拦截并抛出 `.epochRotationRequired`（HTTP `409`），直至在线客户端成功调用 `rotateEpochCAS` 轮换至新纪元并清零脏位。
- **1v1 单向发送子链防断链与零发言图谱不变量**：`ingestBlindMessage` 校验完活跃 `im_member` 后即刻丢弃 `caller.userID`，以 `HLCInt64IDGenerator` 预生 `Int64` 主键写入无 `sender_id` 列的 `im_message`（`blindedChainID` 以 `Int(blindedChainID)` 零扩展无损存入 `blinded_chain_id INT`，消除 PG `INT2 >= 32768` 有符号溢出）；`outer_frame_kind == .sealedSenderChainInit` 的子链种子帧被 `recallMessageZeroKnowledge` 100% 抛出 `.controlFrameRecallForbidden` 硬性拒撤，防止恶意撤回导致对端后续链棘轮永久失步。
- **临时附件跨会话隔离不变量**：`ingestBlindMessage` 强制拦截非 `TEMPORARY_*` 会话携带非空 `ephemeralAttachmentUUIDs`（抛 `.invalidEphemeralAttachmentBinding`），并在 `TEMPORARY_*` 会话落库同事务内校验并绑定所引用 `IM_EPHEMERAL_ATTACHMENT` UUID 唯一归属当前 `conversationID`，杜绝攻击者向自身临时会话注入其他临时会话附件 UUID 引发跨会话误删。
- **活跃成员撤回双验与 `256B` 填充不变量**：已被移出 `im_member` 的前成员即使持有 `120s` 内的合法 `recallPreimage`，调用 `recallMessageZeroKnowledge` 亦 100% 抛 `.notConversationMember`；密文长度未对齐 `256B`（转发包 `1024B/4096B`）必抛 `.unalignedCiphertextBucket`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`recallPreimage` 全程借用于锁页 `SecureBuffer`，完成 `SHA-384` 常数时间比对后于调用方栈帧立即 `zeroizeNow()`；撤回成功后数据库同事务将 `padded_sealed_envelope` 覆写为零字节、`recalled = true`、`pinned = false`，且若被撤回消息为会话最新消息则同步将 `im_conversation.last_message_preview` 置 `NULL` 防止列表摘要残留。
- **离线单元测试注入边界**：注入虚拟时钟 `epochMillis` 与内存 SQLite 双模 `ParameterizedSQLSession`，验证 ① 移除成员后未旋转纪元发信 100% 返 `.epochRotationRequired`；② 被移除成员在 `120s` 内持真 `recallPreimage` 撤回 100% 抛 `.notConversationMember`；③ 尝试撤回 `.sealedSenderChainInit` 帧 100% 抛 `.controlFrameRecallForbidden`。
