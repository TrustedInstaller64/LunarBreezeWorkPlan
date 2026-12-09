# `02-TimelineAndActions` · 密文切片流与消息动作契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Stores/`、`Views/`、`Components/`）
- `Stores/MessageTimelineStore.swift`（仅常驻无外层 `senderID` 的 `[EncryptedMessageSlice]`，非视口 0% 解密；视口解密时强制校验内层 `senderDeviceSignature` 与 `isTemporarySessionBound`）
- `Stores/TemporarySessionPurgeCoordinator.swift`（独立临时会话主动结束或闲置 `24h` 到期时的 6 点同步连根零化调度器 + `ContinuousClock` 单调闲置倒计时提示）
- `Views/ChatTimelineView.swift`、`Views/ReadReceiptSheet.swift`
- `Components/EncryptedTextBubbleView.swift`（复用 `RasterizeAndZeroizeTextView`）、`Components/MessageComposerBar.swift`、`Components/TemporaryChatBannerBar.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol MessageTimelineOperating {
    func loadOlderSlices(conversationID: Int64, pageSize: Int) async throws
    /// 将真实 senderUserID、isTemporarySessionBound、mentions 与设备签名封入 SealedInnerMessageEnvelope，
    /// 单条聊天不压缩，直接经 256B ISO/IEC 7816-4 分桶填充后 AEAD 加密出站，并附带档位 A 纪元授权盲推票据。
    func sendEncryptedText(_ text: borrowing SecureBuffer, replyTo: Int64?, mentions: [Int64]) async throws
    /// 前置条件：距 createdAt <= 120 秒，向服务端出示本地保管的 32B recallPreimage（服务端核验 SHA384 承诺，无需落盘 sender_id）。
    func recallMessage(id: Int64) async throws
    /// 表态点赞作为同样 256B 分桶填充的 SEALED_REACTION_DELTA 盲化帧发送，端侧聚合，服务端零表态元数据。
    func toggleReaction(messageID: Int64, emoji: String) async throws
    /// 前置条件：独立临时聊天（isTemporarySession == true）硬性禁止置顶。
    func togglePin(messageID: Int64) async throws
    /// 前置条件：源会话与目标会话均不得为临时会话（硬禁临时聊天内容外流）；端侧解密选中普通会话消息后，先经 SecureZstd (<=128KB 锁页窗, <=2MB 解压上限) 实时压缩 -> 1KB/4KB 粗桶填充 -> 目标会话 EpochKey 封装为 FORWARD_BUNDLE。
    func mergeForward(messageIDs: [Int64], toConversationID: Int64) async throws
    /// 前置条件：独立临时聊天消息硬性禁止转待办（防明文逃逸至服务端 L4 todo_item 表）。
    func convertToHighPriorityTodo(messageID: Int64) async throws
    func markReadUpTo(messageID: Int64) async throws
}
```

## 前置条件、清零责任与可测试性
- **防群内伪造与防跨会话嫁接不变量**：解密 `SealedInnerMessageEnvelope` 后必须校验 `senderDeviceSignature` 及 `envelope.isTemporarySessionBound == conversation.type.isTemporaryChat`；不匹配立即拒绝。
- **独立临时聊天 6 点连根无痕抹除不变量**：收到 `temporaryConversationPurged(conversationID)` 或点击结束瞬间，`< 5ms` 原子执行：① 移除会话与全部切片、清零临时 `EpochKey`；② 触发 `RasterizeAndZeroizeTextView` 销毁视口位图纹理；③ 调用 `RuntimeCacheStoring.purgeTemporaryConversationLocally` 覆写删除本地暂存与 `IM_EPHEMERAL_ATTACHMENT` 块；④ `EncryptedMediaLoading.revokeStreamSession`；⑤ `AutoExpiringClipboardControlling.purgeImmediately()`；⑥ `UNUserNotificationCenter.removeDeliveredNotifications` / Android `NotificationManager.cancel` 撤下系统通知横幅并通知双活 `lbw` CLI 擦屏。
