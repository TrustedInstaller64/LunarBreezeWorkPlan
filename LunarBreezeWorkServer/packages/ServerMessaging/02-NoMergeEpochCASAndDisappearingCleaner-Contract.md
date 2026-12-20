# `02-NoMergeEpochCASAndDisappearingCleaner` · 群纪元禁合并 CAS（清零脏位）与独立临时无痕聊天连根销毁契约

## 对应未来源码文件（`Sources/ServerMessaging/EpochAndTemporaryChat/`）
- `EpochNoMergeCASService.swift` — `im_conversation.current_epoch` 纯 `SQLKit` 原子 CAS 推进、`rotation_required` 脏位清零、`epoch_blind_ticket_pubkey` 轮换与 4/8 槽位（`K_max = 2`）洗牌信封批持久化服务（单文件 `<= 290` 行）
- `TemporaryChatLifecycleService.swift` — 强量纲 `DurationSeconds`（默认 `86400s`）独立临时无痕会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）创建、主动结束连根擦除器（单文件 `<= 280` 行）
- `TemporaryChatIdleReaperActor.swift` — 遵循 `ServiceLifecycle.Service` 的后台定时清扫器：每 `60s` 按显式 `nowEpochMillis: Int64` 扫描过期临时会话执行连根覆写与 `st_nlink > 1` 热备安全附件清理（单文件 `<= 240` 行）

## Swift 6 公开接口契约
```swift
/// 由宿主 LunarBreezeServer 桥接至 ServerDrive（严守 S3 业务包零横向 import 铁律）：
/// 内部双重强验 space_type == .imEphemeralAttachment 并执行 fstat st_nlink > 1 热备保护延迟抹零。
public protocol EphemeralAttachmentBlobPurging: Sendable {
    func purgeEphemeralChatBlobsSafely(storageBlobUUIDs: [UUID]) async throws
}

/// 复用 L0 LunarBreezeCrypto.UserFourSlotEnvelopeBatch（单用户 4 或 8 个洗牌槽位，K_max = 2）。
public protocol ConversationEpochCASManaging: Sendable {
    /// 严禁合并铁律：在 session.rowWriteLockClause 保护下校验调用者为活跃 im_member 且每名成员槽位数为 4 或 8（<= 8 台设备）；
    /// 仅当 current_epoch == expectedPreviousEpoch && (dirty_since_epoch_ms == nil || dirty_since_epoch_ms! < directorySnapshotEpochMs) 时（严格小于 `<` 阻断同毫秒并发吊销设备导致盲槽重加密 TOCTOU），
    /// 原子推进至 expectedPreviousEpoch + 1、更新 epoch_blind_ticket_pubkey、自动置 rotation_required = FALSE, dirty_since_epoch_ms = NULL 并批量插入 HLCInt64IDGenerator 主键信封；
    /// 若纪元或脏快照时间戳失配立即回滚并抛出 .epochCASConflict(currentEpoch)（HTTP 409 LB-SYNC-409）。
    func rotateEpochCAS(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        expectedPreviousEpoch: UInt32,
        directorySnapshotEpochMs: Int64,
        newEpochBlindTicketPubkey: Data,
        envelopesByMember: [UserFourSlotEnvelopeBatch],
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> UInt32

    /// 客户端或 iOS NSE 30s 自愈按用户拉取指定纪元的 4 或 8 个洗牌槽位，端侧用 2B keyIndicator 毫秒级短路定位本机槽位。
    func fetchShuffledEnvelopeSlots(
        callerUserID: Int64,
        conversationID: Int64,
        epoch: UInt32
    ) async throws(ServerMessagingError) -> [ShuffledDeviceEnvelopeSlot]
}

public protocol TemporaryChatLifecycleManaging: Sendable {
    /// 创建完全独立于普通持久会话之外的临时无痕聊天（idleTimeout 统一采用强量纲 DurationSeconds，缺省传 .defaultTemporaryChatIdleTimeout = 86_400s）；
    /// 若企业全局设置关闭临时聊天则抛 .temporaryChatDisabledByEnterprisePolicy。
    func createTemporaryConversation(
        caller: AuthenticatedGatewayContext,
        isGroup: Bool,
        name: String,
        memberUserIDs: [Int64],
        idleTimeout: DurationSeconds,
        initialEpochBlindTicketPubkey: Data,
        initialEnvelopes: [UserFourSlotEnvelopeBatch],
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> ConversationDTO

    /// 主动点击「结束临时聊天」（TEMPORARY_DIRECT 双方任一成员均可；TEMPORARY_GROUP 仅发起人 owner_user_id 可执行）：
    /// 单事务覆写并物理硬删四表关联行 + 仅收集并校验归属当前被终止临时 conversationID 的 IM_EPHEMERAL_ATTACHMENT storageBlobUUIDs（严禁跨会话擦除其他临时会话附件）写入 _lb_transactional_outbox 保底防崩溃孤儿 -> 立即执行 EphemeralAttachmentBlobPurging 安全删除 -> 广播 temporaryConversationPurged。
    func terminateAndPurgeTemporaryConversation(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        epochMillis: Int64
    ) async throws(ServerMessagingError)

    /// 供后台定时清扫器与确定性单测调用：清理 temporary_expires_at <= nowEpochMillis 的全部独立临时会话，返回清理会话数。
    func reapExpiredTemporaryConversations(
        nowEpochMillis: Int64
    ) async throws(ServerMessagingError) -> Int
}
```

## 前置条件与安全不变量
- **旋转成功自动解除脏纪元屏障不变量**：`rotateEpochCAS` 必须在同一 `UPDATE im_conversation` 语句中原子执行 `SET current_epoch = expected + 1, epoch_blind_ticket_pubkey = $1, rotation_required = FALSE, dirty_since_epoch_ms = NULL WHERE id = $2 AND current_epoch = $3`；同时强校验 `envelopesByMember` 完整覆盖当前活跃 `im_member` 集合且每名成员 `shuffledSlots.count` 仅允许为 `4` 或 `8`（`K_max = 2`），防止遗漏合法成员或越界塞入非法槽位。
- **强量纲 `DurationSeconds` 与普通持久会话 100% 免删不变量**：超时配置全程使用 `DurationSeconds`（`rawValue` 秒数写入 `temporary_idle_timeout_sec`，`epochMillis + idleTimeout.rawValue * 1_000` 写入 `temporary_expires_at`），根除小时/秒 3600 倍混用误删隐患；`terminateAndPurgeTemporaryConversation` 与 `reapExpiredTemporaryConversations` 的 SQL `WHERE` 子句硬编码锁死 `type IN ('TEMPORARY_DIRECT', 'TEMPORARY_GROUP')`，对普通持久会话调用 100% 抛 `.operationForbiddenInTemporaryChat`。
- **`st_nlink > 1` 热备一致性与空间隔离不变量**：临时聊天销毁附件时通过 `EphemeralAttachmentBlobPurging` 仅清理经校验唯一归属当前被终止或已过期临时 `conversationID` 的 `IM_EPHEMERAL_ATTACHMENT` 空间对象（严禁跨会话擦除未绑定本会话的附件）；即使极端情况下底层文件带有额外硬链引用（`fstat.st_nlink > 1`，注：正式热备默认已排除 `IM_EPHEMERAL_ATTACHMENT`），底层亦严格遵循「仅 `unlink` 线上路径并推入延迟擦除队列，绝不原地写零污染硬链快照」铁律。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：销毁临时会话时，在物理 `DELETE` 前先在事务内将该会话 `im_message.padded_sealed_envelope`、`im_conversation_key_envelope.pq_envelope_blob` 与 `im_conversation` 预览密文列覆写为零字节并提交刷盘。
- **离线单元测试注入边界**：注入 Mock `EphemeralAttachmentBlobPurging` 与虚拟 `nowEpochMillis`，测试 ① `20` 并发协程对脏纪元会话调用 `rotateEpochCAS` 严格 `1` 胜 `19` 返 `.epochCASConflict` 且胜出后 `rotation_required == false`；② 推进 `DurationSeconds(hours: 24)`（`86_400_000 ms`）后临时会话四表与临时附件 100% 归零，普通 `DIRECT / GROUP` 会话 0 影响。
