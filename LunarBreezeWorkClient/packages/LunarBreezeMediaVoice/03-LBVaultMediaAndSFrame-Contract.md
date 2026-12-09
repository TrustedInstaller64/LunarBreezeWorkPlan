# `03-LBVaultMediaAndSFrame` · `lbvault://` 内存媒体流与 SFrame 语音通话契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/MediaLoader/` & `LiveCall/`）
- `LBVaultResourceLoaderDelegate.swift` — 拦截 `lbvault://` 自定义协议，按播放器 Range 请求实时分块解密喂帧
- `InMemoryImageDecoder.swift` — 内存解密字节流直转平台像素图像并即时清零源缓冲
- `SFrameMediaCipher.swift` — SFrame（RFC 9605）**`AAC-ELD 48kHz` 超低延迟最高码率帧（`10.67ms` 帧长，单声道超清人声 `192kbps` / 立体声 Hi-Fi `320kbps`，保留 `Opus 510kbps` 备用档）** 硬件 `AES-256-GCM` 加密器与弱网单 UDP 包 `N + (N-1)` 双帧冗余抗丢包封装器
- `HeadphoneHiFiRouteDetector.swift` — 实时耳机/耳麦路由检测器（佩戴耳机时自动切换 `48kHz Hi-Fi Studio` 无损直通采集，关闭破坏泛音的系统窄带电话滤波；仅外放时开启 `48kHz` 全频回声消除）
- `SFrameCallSessionActor.swift` — 房间 `MediaEpochKey` 协商、成员进出自动轮换、**全站默认强制随机双选（`random: 2`）中继（`UDP` 首选 + `TLS 1.3 TCP 443` 防火墙穿透回退）**会话管理

## Swift 6 公开接口契约
```swift
public enum RealtimeVoiceCodecProfile: String, Codable, Sendable {
    /// 主力单声道超清人声档：AAC-ELD 48kHz @ 192 kbps（10.67ms 超低延迟）。
    case aacELD48kMono192k = "AAC_ELD_48K_192K"
    /// 主力双声道录音棚 Hi-Fi 最高档：AAC-ELD 48kHz @ 320 kbps（佩戴耳机/外接声卡自动激活直通）。
    case aacELD48kStereo320k = "AAC_ELD_48K_320K"
    /// 跨平台备用免专利高码率档：Opus 48kHz @ 510 kbps。
    case opus48kFallback510k = "OPUS_48K_510K"
}

/// 实时语音通话网络中继隐私策略（全站默认强制锁定 forcedRandomTwoRelay，杜绝响铃阶段泄露员工家庭/酒店公网 IP）。
public enum CallRelayPrivacyPolicy: String, Codable, Sendable {
    public static let globalDefault: CallRelayPrivacyPolicy = .forcedRandomTwoRelay
    /// 全站默认：强制走服务端 CSPRNG 随机挑选的 2 个 SwiftNIO SFrame 中继端点（主用 + 0ms 热备，UDP/TLS-443 双栈），硬禁收集或外发任何 host/srflx 直连 IP。
    case forcedRandomTwoRelay = "FORCED_RANDOM_TWO_RELAY"
}

public protocol EncryptedMediaLoading: Sendable {
    func registerStreamSession(fileUUID: UUID, fileKey: borrowing SecureBuffer, totalBytes: UInt64) async -> URL // lbvault://<uuid>
    func revokeStreamSession(fileUUID: UUID) async
    func revokeAllSessionsOnZeroize() async
}

public enum LiveCallState: Sendable, Equatable {
    case idle
    case joining
    case active(roomID: String, epoch: UInt32, participants: [Int64], codec: RealtimeVoiceCodecProfile, hiFiDirectHeadphoneMode: Bool)
    case ended
}

public protocol LiveAudioCallControlling: Sendable {
    var state: LiveCallState { get async }
    func joinRoom(
        conversationID: Int64,
        epochKey: borrowing SecureBuffer,
        preferredCodec: RealtimeVoiceCodecProfile,
        relayPolicy: CallRelayPrivacyPolicy
    ) async throws(VoiceError)
    func rotateMediaEpoch(_ newEpochKey: borrowing SecureBuffer, newEpoch: UInt32) async
    func setMuted(_ muted: Bool) async
    func leaveAndZeroize() async
}
```

## 前置条件、清零责任与可测试性
- **默认强制双中继零 IP 泄露不变量**：`CallRelayPrivacyPolicy.globalDefault` 恒为 `.forcedRandomTwoRelay`，拨号响铃全过程 0 个本地/公网直连候选出站；当移动网络丢包率 `> 1%` 时自动激活单 UDP 包（`~920B < MTU`）携带 `Frame_N + Frame_{N-1}` 双密文帧前向纠错。
- **耳机 Hi-Fi 物理隔离不变量**：音频编解码走系统 `AudioToolbox` / `MediaCodec` / `libfdk-aac`，产出的 AAC-ELD 裸帧随即转入 CPU 专用密码硬件电路做 SFrame `AES-256-GCM` 密封（严禁 GPU/ANE 执行密码运算）。
- **Zeroize 与测试注入**：`leaveAndZeroize()` 在 `< 5ms` 内擦除全部 `MediaEpochKey` 与抖动缓冲；单测模拟 `10%` 随机丢包断言双帧冗余 0 掉帧还原，并断言佩戴耳机路由下自动关闭窄带滤波。
