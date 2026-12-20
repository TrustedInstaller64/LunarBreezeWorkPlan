# `03-VoiceApprovalAndLiveCall` · 受限证书隔离、黄牌告警、离线转写与 SFrame 免专利重协商契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Stores/`、`Views/`、`Components/`）
- `Public/MessagingRichError.swift` — 设备证书用途违规、临时附件导出拦截与实时通话协商错误枚举
- `Stores/SenderCertificateVerifier.swift` — 发言设备证书根签名校验器（强隔离 `SYSTEM_BOT_ONLY` 受限证书与追踪成员 `UserDTO.identityGeneration` 递增黄牌状态）
- `Stores/LiveVoiceCallStore.swift` — SFrame 强制随机双中继（`forcedRandomTwoRelay`）通话管理、中途跨端入会动态热重协商 `.opus48kFallback510k` 与单中继回退态势状态机
- `Views/LiveCallCapsuleView.swift` — 实时通话悬浮胶囊条（显示当前编码档位、耳机 `48kHz Hi-Fi` 直通徽章与单机中继回退提示）
- `Components/IdentityResetYellowBannerView.swift` — 成员无 24 词强制重置身份（`identityGeneration` 递增）持久黄牌告警横幅
- `Components/VoiceTranscriptBubbleView.swift` — 默认展开微磨砂本地离线 STT 转写语音气泡（无 `String` 堆驻留）
- `Components/ApprovalCardBubbleView.swift`、`Components/DrivePRCardBubbleView.swift` — 内嵌审批直审卡片与云盘冲突 `DRIVE_PR_CARD` 深链跳转卡片（点击抛 `AppRoute.drivePullRequest(prID:)`）
- `Components/FileConsentBubbleView.swift` — 持久会话文件显式确认后调用 `ControlledFileExporting` 四道护栏落盘 `~/Downloads` 气泡

## Swift 6 公开接口契约
```swift
public enum MessagingRichError: Error, Sendable, Equatable {
    case unauthorizedSystemBotCertificateInHumanConversation(deviceUUID: UUID)
    case invalidMasterSignatureOnDevice(deviceUUID: UUID)
    case ephemeralAttachmentDiskExportForbidden
    case unsupportedCodecRenegotiation
    case exportFailure(ExportError)
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 会话成员身份世代变更黄牌告警描述符（当某成员因无 24 词重置身份导致 identityGeneration 递增时持久提示）。
public struct IdentityGenerationWarning: Sendable, Equatable, Identifiable {
    public var id: Int64 { userID }
    public let userID: Int64
    public let displayName: String
    public let previousGeneration: Int
    public let currentGeneration: Int
}

@MainActor
public protocol MessagingRichInteractionHandling {
    /// 校验发言者设备证书与会话类型匹配度，并检测成员 UserDTO.identityGeneration 变更：
    /// ① 仅当 conversationType == .botApproval 时允许接受 device.keyUsage == .systemBotOnly 的可轮换受限审批机器人证书；
    /// ② 普通 DIRECT / GROUP / TEMPORARY_* 会话遇到 .systemBotOnly 证书 100% 抛出 .unauthorizedSystemBotCertificateInHumanConversation 阻断幽灵设备；
    /// ③ 检测到成员 identityGeneration > knownGeneration 时返回非空 IdentityGenerationWarning 驱动 UI 持久展示黄牌告警。
    func verifySenderDeviceAndCheckIdentityGeneration(
        sender: UserDTO,
        device: DeviceDTO,
        in conversationType: ConversationType
    ) throws(MessagingRichError) -> IdentityGenerationWarning?

    /// 录制内存环形语音（Apple AAC-LC 48kHz 256kbps / 跨端免专利 .opus48kFallback510k）并纯离线端侧 STT 转写封装出站。
    func sendRecordedVoiceAndAutoTranscribe() async throws(MessagingRichError)

    /// 收到 transcriptUTF8Bytes 为空的 VOICE 切片时在受保护内存静默离线补转：
    /// 普通持久会话回写 CloudKit PersonalChatBackup 密文归档；独立临时会话（isTemporarySession == true）严禁回写 CloudKit。
    func backfillTranscriptInMemoryIfNeeded(slice: EncryptedMessageSlice) async throws(MessagingRichError)

    func handleInlineApprovalCard(taskID: Int64, approve: Bool, comment: String) async throws(MessagingRichError)

    /// 前置条件：独立临时会话（slice.isTemporarySession == true）仅允许 lbvault:// 纯内存预览，硬性禁止导出明文至 ~/Downloads！
    func approveAndExportChatFile(
        slice: EncryptedMessageSlice,
        consent: UserExportConsentToken
    ) async throws(MessagingRichError) -> URL

    /// 发起或加入 SFrame 端到端加密实时语音通话（全站强制 CallRelayPrivacyPolicy.forcedRandomTwoRelay，0 直连 IP 暴露）：
    /// 全 Apple 原生房间默认协商 AAC-ELD 48kHz（192kbps / 戴耳机 320kbps 立体声）；
    /// 若房间存在或中途有 Linux / Win / Android 终端入会，自动触发 CallSignalPayload(action: .renegotiateCodec) 动态热重协商至免专利 .opus48kFallback510k；
    /// 若服务端返回 isSingleNodeRelayFallback == true，UI 自动展示单机中继自适应回退提示。
    func startOrJoinEncryptedVoiceCall(conversationID: Int64) async throws(MessagingRichError)

    /// 响应远端中途跨端入会的编码动态热重协商信令（不中断通话连接无缝切换至 .opus48kFallback510k 并轮换 SFrame MediaEpochKey）。
    func handleDynamicCallSignal(_ signal: CallSignalPayload, in conversationID: Int64) async throws(MessagingRichError)
}
```

## 前置条件与安全不变量
- **`SYSTEM_BOT_ONLY` 受限证书硬边界不变量**：`device.keyUsage == .systemBotOnly` 的设备证书仅由创始超管主钥签发且**仅限 `ConversationType.botApproval` 会话验签通过**；在任何 `DIRECT / GROUP / TEMPORARY_DIRECT / TEMPORARY_GROUP` 会话中出现均被视为幽灵注入攻击，100% 硬拒绝解密与渲染。
- **身份世代递增黄牌不静默不变量**：一旦某群成员 `UserDTO.identityGeneration` 相比本地已钉扎世代号递增，在该用户显式点击“我已线下核实同事新身份”前，`IdentityResetYellowBannerView` 必须在对应单聊与所在群聊顶部持久展示。
- **免专利音频热重协商与零直连 IP 不变量**：所有 `CallSignalPayload.relayCandidates` 严禁包含客户端 `host/srflx` IP；一旦非 Apple 终端加入通话，编码档位必收敛至内置免专利 `.opus48kFallback510k`（零 `libfdk-aac` 专利依赖）；单机部署 `isSingleNodeRelayFallback == true` 时正常接通并在 `LiveCallCapsuleView` 透明提示中继拓扑状态。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：内存环形录音 PCM/编码帧与离线 STT 产出的 `transcriptUTF8Bytes` 全程位于 `SecureBuffer`，封装进 `VoiceMessagePayload` 或挂断通话（`leaveAndZeroize()`）`< 5ms` 内全量覆写擦除全部 `MediaEpochKey` 与音频抖动缓冲。
- **离线单元测试注入边界**：注入 `keyUsage == .systemBotOnly` 的伪造群聊发言夹具、`identityGeneration: 1 -> 2` 变更夹具与中途 Android 入会 `.renegotiateCodec` 信令，断言 ① 普通群聊 100% 抛出 `.unauthorizedSystemBotCertificateInHumanConversation` 而 `BOT_APPROVAL` 正常放行；② 世代号递增精准产出 `IdentityGenerationWarning`；③ 通话中收到 `.opus48kFallback510k` 重协商信令后编码器无缝热切换且 `isSingleNodeRelayFallback` 状态正确同步至 Store；④ 临时聊天附件调用 `approveAndExportChatFile` 必抛 `.ephemeralAttachmentDiskExportForbidden`。
