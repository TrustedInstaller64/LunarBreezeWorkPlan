# `03-LBVaultMediaAndSFrame` · `lbvault://` 内存媒体流、SFrame 跨端免专利通话与单机中继回退契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/MediaLoader/` & `LiveCall/`）
- `LBVaultResourceLoaderDelegate.swift` — `#if canImport(Darwin)` 拦截 `lbvault://` 自定义协议，按 `VaultMetaDescriptor.chunkByteOffsets` `O(1)` Range 定位实时分块解密喂帧
- `InMemoryImageDecoder.swift` — 内存解密字节流直转平台像素图像（`CGImage`）并即时清零源 `SecureBuffer`
- `SFrameMediaCipher.swift` — SFrame（RFC 9605）硬件 `AES-256-GCM` 媒体帧加密器与弱网单 UDP 包 `Frame_N + Frame_{N-1}` 双帧冗余封装器（Apple 原生端硬件 `AudioToolbox` **`AAC-ELD 48kHz 192~320kbps`** `10.67ms` 帧；Linux/Win/Android 及跨平台混编房间自动切换至免专利内置 **`RealtimeVoiceCodecProfile.opus48kFallback510k`** `20ms` 帧，**零 `libfdk-aac` 依赖**）
- `HeadphoneHiFiRouteDetector.swift` — 实时耳机/外接声卡路由检测器（佩戴耳机自动激活 `48kHz Hi-Fi Studio` `320kbps` 直通采集并关闭窄带电话滤波；外放自动启用 `48kHz` 全频回声消除）
- `SFrameCallSessionActor.swift` — 房间 `MediaEpochKey` 协商、混编房间中途入会动态编码热重协商（`CallSignalPayload.Action.renegotiateCodec`）、**全站默认强制随机双中继 `forcedRandomTwoRelay` 及单机部署 `isSingleNodeRelayFallback` 自适应回退**会话管理

## Swift 6 公开接口契约
```swift
// 注：实时语音编码档位枚举 RealtimeVoiceCodecProfile（.aacELD48kMono192k / .aacELD48kStereo320k / .opus48kFallback510k）
// 已统一归口定义于 L0 LunarBreezeModels（03-MessagingApprovalBitable-Contract.md），本包直接 import LunarBreezeModels 引用，严禁在 L1 重复定义跨网 Codable 枚举！

/// 实时语音通话网络中继隐私策略（全站默认强制锁定 forcedRandomTwoRelay，杜绝响铃与通话阶段泄露员工家庭/酒店公网 IP）。
public enum CallRelayPrivacyPolicy: String, Sendable, Equatable {
    public static let globalDefault: CallRelayPrivacyPolicy = .forcedRandomTwoRelay
    /// 全站默认：强制走服务端 CSPRNG 随机挑选的 2 个 SwiftNIO SFrame 中继端点（主用 + 0ms 热备，UDP 首选 + TLS 1.3 TCP 443 穿透回退）；
    /// 当服务端私有化单节点部署显式标记 CallSignalPayload.isSingleNodeRelayFallback == true 时，自动平滑兼容单中继端点，全程硬禁收集或外发任何客户端 host/srflx 直连 IP。
    case forcedRandomTwoRelay = "FORCED_RANDOM_TWO_RELAY"
}

public protocol EncryptedMediaLoading: Sendable {
    func registerStreamSession(
        storageBlobUUID: UUID,
        fileKey: borrowing SecureBuffer,
        totalBytes: UInt64
    ) async -> URL // lbvault://<storageBlobUUID>

    func revokeStreamSession(storageBlobUUID: UUID) async
    func revokeAllSessionsOnZeroize() async
}

public enum LiveCallState: Sendable, Equatable {
    case idle
    case joining
    case active(
        roomID: String,
        epoch: UInt32,
        participants: [Int64],
        codec: RealtimeVoiceCodecProfile,
        hiFiDirectHeadphoneMode: Bool,
        isSingleNodeRelayFallback: Bool
    )
    case ended
}

public protocol LiveAudioCallControlling: Sendable {
    var state: LiveCallState { get async }

    /// 加入或响应实时语音房间：
    /// 纯 Apple 房间默认协商 .aacELD48kMono192k / .aacELD48kStereo320k；
    /// 凡本机为 Linux/Windows/Android 或房间内存在非 Apple 端成员，强制自动协商为免专利 .opus48kFallback510k。
    func joinRoom(
        conversationID: Int64,
        initialSignal: CallSignalPayload,
        epochKey: borrowing SecureBuffer,
        relayPolicy: CallRelayPrivacyPolicy
    ) async throws(VoiceError)

    /// 处理远端信令（含非 Apple 成员中途入会触发的 .renegotiateCodec -> .opus48kFallback510k 无断流热切帧，以及 isSingleNodeRelayFallback 单机中继绑定）。
    func applyIncomingCallSignal(_ signal: CallSignalPayload) async throws(VoiceError)

    func rotateMediaEpoch(_ newEpochKey: borrowing SecureBuffer, newEpoch: UInt32) async
    func setMuted(_ muted: Bool) async
    func leaveAndZeroize() async
}
```

## 前置条件与安全不变量
- **跨端免专利动态热重协商不变量**：Apple 原生端仅调用系统内置硬件 `AudioToolbox` 处理 `AAC-ELD 48kHz 192~320kbps`；Linux `lbw`、Windows、Android 客户端**代码级严禁引入 `libfdk-aac`**，一旦任一跨平台终端发起通话或中途加入已有 Apple 通话房间，`SFrameCallSessionActor` 立即处理/广播 `CallSignalPayload(action: .renegotiateCodec, negotiatedCodec: .opus48kFallback510k, ...)`，全房间无缝切入免专利内置 `Opus 48kHz @ 510kbps`。
- **`forcedRandomTwoRelay` 零 IP 泄露与 `isSingleNodeRelayFallback` 兼容不变量**：客户端严禁采集或发送本地网卡 `host` / STUN `srflx` 候选；多节点集群下同时维护 2 条中继通道实现 `0ms` 切换，私有化单机部署收到 `signal.isSingleNodeRelayFallback == true`（`relayCandidates.count == 1`）时自动平滑降为单中继双栈（`UDP + TLS-443`）运行；音频裸帧编码后立即转入 CPU 专用密码硬件电路执行 SFrame `AES-256-GCM` 密封（严禁 GPU/ANE 执行密码运算）。
- **iOS NSE 后台严禁挂载 `SwiftData` 不变量**：iOS NSE 收到 `CALL_SIGNAL` 盲推提醒时，严禁挂载 `SwiftData` 容器或初始化 `LiveAudioCallControlling` 音频会话，仅基于 `LockedSlabArena` 调用 `SymmetricChainRatchetState.peekReceivingKey` 只读验证来电摘要。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：每一帧 `10.67ms AAC-ELD` 或 `20ms Opus` 明文编码帧在完成 SFrame `AES-256-GCM` 加密出站后立即原地擦除；`leaveAndZeroize()`、`revokeAllSessionsOnZeroize()` 或收到 `VaultLifecycleControlling` `< 5ms` 抢占信号时，立即清零全部 `MediaEpochKey`、`lbvault://` 文件密钥槽与音频抖动缓冲。
- **离线单元测试注入边界**：`SFrameLiveCallTests` 模拟 ① 双 Apple 端 `.aacELD48kStereo320k` 通话中途第 3 名 Linux `lbw` 成员入会发送 `.renegotiateCodec`，断言房间状态毫秒级切换为 `.opus48kFallback510k` 且 `0` 掉线；② 注入 `isSingleNodeRelayFallback: true` 单中继候选与 `10%` 随机 UDP 丢包，断言单机回退正常建连、双帧冗余 `0` 爆音且出站包 `0` 客户端直连 IP。
