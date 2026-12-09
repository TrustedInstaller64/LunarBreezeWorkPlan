# `03-VoiceApprovalAndLiveCall` · 语音转写气泡、审批卡片与 SFrame 通话契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Stores/`、`Views/`、`Components/`）
- `Stores/LiveVoiceCallStore.swift`、`Views/LiveCallCapsuleView.swift`
- `Components/VoiceTranscriptBubbleView.swift`（默认展开微磨砂本地转写区）
- `Components/ApprovalCardBubbleView.swift`（内嵌直点同意/驳回，同步状态回刷）
- `Components/FileConsentBubbleView.swift`（显式点击确认后调用 `ControlledFileExporting` 导出至 `~/Downloads`）

## Swift 6 公开接口契约
```swift
@MainActor
public protocol MessagingRichInteractionHandling {
    func sendRecordedVoiceAndAutoTranscribe() async throws
    /// 收到 transcript 为空的 VOICE 消息时触发内存静默补转：普通持久会话回写 CloudKit PersonalChatBackup 密文归档；独立临时会话（isTemporarySession == true）严禁回写 CloudKit，仅在存活期本地内存/暂存持有。
    func backfillTranscriptInMemoryIfNeeded(slice: EncryptedMessageSlice) async throws
    func handleInlineApprovalCard(taskID: Int64, approve: Bool, comment: String) async throws
    /// 前置条件：独立临时会话（isTemporarySession == true）的附件仅允许 lbvault:// 纯内存预览，硬性禁止导出明文至 ~/Downloads！
    func approveAndExportChatFile(slice: EncryptedMessageSlice, consent: UserExportConsentToken) async throws -> URL
    func startOrJoinEncryptedVoiceCall(conversationID: Int64) async throws
}
```
