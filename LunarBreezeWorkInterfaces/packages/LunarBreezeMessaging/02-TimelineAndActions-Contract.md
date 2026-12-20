# `02-TimelineAndActions` · 全字段签名、免步进表态、分层渲染与附件能力换票契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Stores/`、`Views/`、`Components/`）
- `Public/MessagingTimelineError.swift` — 内层全字段验签、零知识撤回、跨会话边界与附件能力换票错误枚举
- `Stores/MessageTimelineStore.swift` — 仅常驻零外层 `senderID` 的 `[EncryptedMessageSlice]`（非视口 `0%` 解密；视口解封时强制校验 `SealedInnerMessageEnvelope` 全字段 Canonical Transcript 签名）
- `Stores/DeterministicRecallDeriver.swift` — 调用 L0 `ZeroKnowledgeRecallCrypto` 基于同步钥匙串账号级撤回种子派生每消息 `32B recallPreimage` 与完整 `48B` 双层盐化 `SHA-384` 抗量子撤回承诺计算器
- `Stores/TemporarySessionPurgeCoordinator.swift` — 独立临时会话主动结束或闲置满 `DurationSeconds` 到期时的 `< 5ms` 6 点同步连根零化调度器
- `Views/ChatTimelineView.swift`、`Views/ReadReceiptSheet.swift` — 虚拟化密文切片时间线与已读回执面板
- `Components/StratifiedEncryptedTextBubbleView.swift` — **按会话分层安全渲染气泡**（`isTemporaryChat == true` 强制 `< 0.5ms` `RasterizeAndZeroizeTextView` 即焚；普通持久会话采用无 `String` 堆驻留的 `SecureCoreTextSurfaceView` + 防截屏表面 + `30s` 自清剪贴板）
- `Components/MessageComposerBar.swift`、`Components/TemporaryChatBannerBar.swift` — 零明文堆输入栏与临时无痕会话倒计时状态条

## Swift 6 公开接口契约
```swift
public enum MessagingTimelineError: Error, Sendable, Equatable {
    case innerTranscriptSignatureMismatch
    case crossSessionTypeTransplantDetected
    case forbiddenInTemporarySession
    case cannotRecallSenderChainInitFrame
    case recallWindowExpired                 // 超过 120s 撤回窗口
    case missingAttachmentObjectProofHMAC
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public protocol MessageTimelineOperating {
    func loadOlderSlices(conversationID: Int64, pageSize: Int) async throws(MessagingTimelineError)

    /// 发送单条加密文本（单条短聊天零压缩 -> 256B ISO/IEC 7816-4 分桶填充 -> AEAD 密封 + 档位 A 盲推票据）：
    /// 内层签名 senderDeviceSignature 强制覆盖 SealedInnerMessageEnvelope 全字段 Canonical Transcript；
    /// 1v1 外层 ratchetChainIndex 经 BlindedSenderChainIndicator.maskOrUnmaskRatchetChainIndex 异或掩码反聚类；
    /// 外层 recallCommitmentSHA384 携带 ZeroKnowledgeRecallCrypto.computeSaltedCommitmentSHA384 产出的完整 48B 零截断盐化 SHA-384 承诺（192-bit 抗 Grover 量子原像安全）。
    func sendEncryptedText(
        _ text: borrowing SecureBuffer,
        replyTo: Int64?,
        mentions: [Int64]
    ) async throws(MessagingTimelineError)

    /// 上传并发送端到端加密聊天附件（IMAGE / FILE）：
    /// 分片上传完成后读取服务端 DriveChunkStateDTO.imObjectProofHMAC（服务端零上传者 user_id 落盘），
    /// 连同随机 32B fileKey 直嵌于 E2EE 内层信封的 AttachmentCapabilityEmbed 中签名发出。
    func sendEncryptedAttachment(
        completedChunkState: DriveChunkStateDTO,
        fileKey: borrowing SecureBuffer,
        innerType: MessageType,
        replyTo: Int64?
    ) async throws(MessagingTimelineError)

    /// 接收端下载/流式预览 IM 附件换票：
    /// 凭解密 AttachmentCapabilityEmbed 获得的根密钥域持久 objectProofHMAC 向轨道二控制面零查归属表换取 300s X-LB-Capability 流票据。
    func exchangeAttachmentStreamCapability(
        embed: AttachmentCapabilityEmbed
    ) async throws(MessagingTimelineError) -> String

    /// 120s 跨端零知识撤回（硬禁撤回 SEALED_SENDER_CHAIN_INIT 控制帧，严禁用群共享 EpochKey 加密撤回凭证防群友越权撤回）：
    /// 由本账号同步钥匙串中的账号级种子调用 ZeroKnowledgeRecallCrypto.deriveMessageRecallPreimage 对 (conversationID, clientMessageUUID) 确定性重算 32B recallPreimage，经 L2 后量子隧道提交服务端核验完整 48B 盐化 SHA-384 承诺与活跃 im_member 资格。
    func recallMessage(id: Int64) async throws(MessagingTimelineError)

    /// 表态点赞增量帧（OuterBlindFrameKind.sealedReactionDelta，256B 分桶填充）：
    /// 采用 BlindedSenderChainIndicator.deriveStatelessReactionKey(epochKey:clientMessageUUID:) 免步进控制子密钥加密，绝不推进 1v1 链棘轮序号。
    func toggleReaction(messageID: Int64, emoji: String) async throws(MessagingTimelineError)

    /// 前置条件：独立临时会话（isTemporarySession == true）硬禁置顶、硬禁参与合并转发（源或目标）、硬禁转待办！
    func togglePin(messageID: Int64) async throws(MessagingTimelineError)

    /// 合并转发（仅限普通持久会话 <-> 普通持久会话）：
    /// 解密选中消息校验原始全字段内层签名后，在锁页内存经 SecureZstd (.mergeForwardBundle, <=128KB 窗, <=2MB 硬上限) 压缩 -> 1KB/4KB 粗桶填充 -> 目标会话 EpochKey 封装。
    func mergeForward(messageIDs: [Int64], toConversationID: Int64) async throws(MessagingTimelineError)

    func convertToHighPriorityTodo(messageID: Int64) async throws(MessagingTimelineError)
    func markReadUpTo(messageID: Int64) async throws(MessagingTimelineError)
}
```

## 前置条件与安全不变量
- **内层全字段 Canonical Transcript 签名不变量**：`SealedInnerMessageEnvelope.senderDeviceSignature` 必须完整绑定 `(conversationID || keyEpoch || clientMessageUUID || senderUserID || senderDeviceUUID || innerMessageType || isTemporarySessionBound || mentionedUserIDs || reactionEmojiDelta || reactionTargetMessageID || replyToMessageID || attachmentEmbed || senderBlindPushTicket || SHA384(bodyCipherOrUTF8Payload) || SHA384(replyPreviewUTF8))`；任一协同元数据或 `isTemporarySessionBound` 与当前 `conversation.type.isTemporaryChat` 失配立即拒收抛错。
- **渲染按会话分层零 `String` 堆不变量**：`StratifiedEncryptedTextBubbleView` 在 `conversation.type.isTemporaryChat == true` 时 100% 路由至 `RasterizeAndZeroizeTextView`（`< 0.5ms` 光栅化即焚，不支持文本选中复制）；在普通持久会话路由至无 `String` 堆驻留的 `SecureCoreTextSurfaceView`（直接借用 `SecureBuffer` 排版，支持划词复制至 `30s` `AutoExpiringClipboardControlling` 并启用防截屏表面）。
- **免步进表态、掩码序号与完整 `48B` 盐化确定性撤回不变量**：`SEALED_REACTION_DELTA` 不占用 1v1 `ratchetChainIndex`（保护 `128` 乱序跳号窗口）；1v1 普通帧外层 `ratchetChainIndex` 必须经 `maskOrUnmaskRatchetChainIndex` 异或掩码；`recallPreimage` 与完整 **`48B` `recallCommitmentSHA384`** 由 L0 `ZeroKnowledgeRecallCrypto` 双层域分离盐化生成（`192-bit` 抗量子原像强度），确保同账号多端在 `120s` 内均可零 `sender_id` 撤回且群成员无法冒撤他人消息，`outerFrameKind == .sealedSenderChainInit` 恒拒绝撤回。
- **独立临时聊天 6 点 `< 5ms` 连根抹除不变量**：收到销毁事件瞬间原子清空内存切片与临时 `EpochKey`、销毁光栅化纹理、物理覆写本地暂存与 `IM_EPHEMERAL_ATTACHMENT`、吊销 `lbvault://` 流、立即清空剪贴板、撤下系统通知并通知双活 `lbw` CLI 擦屏。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`sendEncryptedText` 的输入缓冲、`sendEncryptedAttachment` 的 `fileKey`、`AttachmentCapabilityEmbed.fileKey32B` 瞬时解码字节及视口借用 `SecureBuffer`，均在单帧加密/渲染完成或滑出视口/锁屏 `< 5ms` 内立即 `zeroizeNow()`。
- **离线单元测试注入边界**：注入篡改 `mentionedUserIDs` / `replyToMessageID` 的签名信封、连续 300 次高频点赞与跨设备确定性撤回向量，断言 ① 篡改任一内层元数据字段必抛 `.innerTranscriptSignatureMismatch`；② 300 次表态后 1v1 主链 `chainIndex` 推进量为 `0` 且无跳号溢出；③ 同一账号两台设备派生的 `recallPreimage` 恒等而不同账号完全正交；④ 凭 `objectProofHMAC` 可成功换取 `X-LB-Capability`。
