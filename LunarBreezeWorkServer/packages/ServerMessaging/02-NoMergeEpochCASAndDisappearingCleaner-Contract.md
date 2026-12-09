# `02-NoMergeEpochCASAndDisappearingCleaner` · 群纪元禁合并 CAS 与独立临时无痕聊天连根销毁契约

## 对应未来源码文件（`Sources/ServerMessaging/EpochAndTemporaryChat/`）
- `EpochNoMergeCASService.swift` — `im_conversation.current_epoch` 纯 `SQLKit` 原子比较并递增（CAS）、`epoch_blind_ticket_pubkey` 轮换与 4 槽位洗牌信封批持久化服务
- `TemporaryChatLifecycleService.swift` — 对标 ChatGPT / Gemini 的独立临时无痕会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）创建、主动点击「结束临时聊天」连根擦除器
- `TemporaryChatIdleReaperActor.swift` — 遵循 `ServiceLifecycle.Service` 的后台定时清扫器：每 `60s` 扫描 `type IN ('TEMPORARY_DIRECT','TEMPORARY_GROUP') AND temporary_expires_at <= NOW()` 执行整会话连根覆写与物理删除

## Swift 6 公开接口契约
```swift
public struct UserFourSlotEnvelopeBatch: Codable, Sendable, Equatable {
    public let recipientUserID: Int64
    /// 长度恒为 4 的正整数倍（真实活跃设备槽位 + CSPRNG 等长诱饵槽位洗牌）。
    public let shuffledSlots: [ShuffledDeviceEnvelopeSlot]
}

public protocol ConversationEpochCASManaging: Sendable {
    /// 严禁合并铁律：仅当数据库 current_epoch == expectedPreviousEpoch 时原子推进至 expectedPreviousEpoch + 1、更新纪元盲票公钥并写入全体 4 槽位信封；
    /// 若另一管理员已并发推进，立即回滚事务并抛出 .epochCASConflict(currentEpoch)（HTTP 409）。
    func advanceEpochAtomically(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64,
        expectedPreviousEpoch: UInt32,
        newEpochBlindTicketPubkey: Data,
        envelopesByMember: [UserFourSlotEnvelopeBatch]
    ) async throws(ServerMessagingError) -> UInt32

    /// 客户端或 iOS NSE 30s 自愈按用户拉取该纪元全部 4*K 个洗牌槽位，端侧用 2B keyIndicator 毫秒级定位本机槽位。
    func fetchShuffledEnvelopeSlots(
        callerUserID: Int64,
        conversationID: Int64,
        epoch: UInt32
    ) async throws -> [ShuffledDeviceEnvelopeSlot]
}

public protocol TemporaryChatLifecycleManaging: Sendable {
    /// 创建完全独立于普通持久会话之外的临时无痕聊天（若 ServerSettings 关闭了企业全局开关则抛 .temporaryChatDisabledByEnterprisePolicy）。
    func createTemporaryConversation(
        caller: AuthenticatedGatewayContext,
        isGroup: Bool,
        name: String,
        memberUserIDs: [Int64],
        initialEpochBlindTicketPubkey: Data,
        initialEnvelopes: [UserFourSlotEnvelopeBatch]
    ) async throws(ServerMessagingError) -> ConversationDTO

    /// 主动点击「结束临时聊天」（TEMPORARY_DIRECT 双方任一成员均可；TEMPORARY_GROUP 仅发起人 owner_user_id 可执行）：
    /// 立即整会话连根覆写 + 物理删除 + 擦除专属 IM_EPHEMERAL_ATTACHMENT .lbvault + 广播 temporaryConversationPurged。
    func terminateAndPurgeTemporaryConversation(
        caller: AuthenticatedGatewayContext,
        conversationID: Int64
    ) async throws(ServerMessagingError)
}
```

## 前置条件与安全不变量
- **普通持久会话 100% 免删保护不变量（零办公信息丢失铁律）**：`terminateAndPurgeTemporaryConversation` 与 `TemporaryChatIdleReaperActor` 在 SQL `WHERE` 子句中**硬编码锁死 `type IN ('TEMPORARY_DIRECT', 'TEMPORARY_GROUP')`**；任何对普通持久会话（`DIRECT / GROUP / BOT_APPROVAL`）的调用 100% 拒绝抛 `.operationForbiddenInTemporaryChat`，从物理 SQL 层彻底杜绝误删任何一条普通办公聊天记录！
- **整会话连根覆写与附件空间硬隔离不变量**：销毁临时会话时，在单个事务内依次 ① 将该会话全部 `im_message`、`im_conversation_key_envelope`、`im_conversation` 密文列覆写定长零字节；② 物理 `DELETE` `im_message` -> `im_conversation_key_envelope` -> `im_member` -> `im_conversation`（侧边栏彻底归零）；③ 仅对 `drive_file.space_type = 'IM_EPHEMERAL_ATTACHMENT'` 的关联 UUID 执行本地 POSIX 卷魔数头覆写与 `unlink`（**0% 可能误删任何 `SHARED / DEPT / PERSONAL / IM_ATTACHMENT` 正式文件**）。
- **No-Merge 原子不变量**：20 个并发任务针对同一 `expectedPreviousEpoch` 调用 `advanceEpochAtomically` 时，严格仅 1 个成功，其余 19 个必收到 `.epochCASConflict` 触发客户端重生成新随机密钥。

## 零明文清零责任与可测试注入点
- **测试注入边界**：单测同时创建普通持久会话与独立临时会话并各自挂载附件，触发主动结束与 `24h` 虚拟时钟闲置超时清扫，断言临时会话四张表记录与 `IM_EPHEMERAL_ATTACHMENT` 文件 100% 物理归零，而普通持久会话与云盘文件 100% 毫发无损。
