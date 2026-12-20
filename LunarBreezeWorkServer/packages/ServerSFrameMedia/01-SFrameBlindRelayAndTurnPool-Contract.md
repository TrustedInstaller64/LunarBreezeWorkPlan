# `01-SFrameBlindRelayAndTurnPool` · 单二进制双栈 SFrame 盲转发、`forcedRandomTwoRelay` 单机回退与编码热重协商契约

## 对应未来源码文件（`Sources/ServerSFrameMedia/`）
- `MediaRelayPoolSelector.swift` — 健康中继节点探测、`healthyDistinctNodes >= 2` 无放回 CSPRNG 双节点抽取与 **`healthyDistinctNodes == 1` 单节点 `UDP + TLS-443` 双栈平滑回退**选择器
- `SFrameRoomCoordinatorActor.swift` — 活跃语音房间成员平台表、**跨端中途入会动态热重协商（Apple `AAC-ELD 48kHz 192k/320k` <-> 跨端混编免专利 `.opus48kFallback510k`）**与成员进出触发端侧 `MediaEpochKey` 轮换协调器
- `SFrameDualStackBlindRelayServer.swift` — 基于 `SwiftNIO` `DatagramChannel`（`SO_REUSEPORT` UDP 低延迟）+ `TLS 1.3 over TCP 443`（严苛企业防火墙穿透）的单二进制 `1 -> N-1` 零拷贝盲转发管线（支持 `--role media-relay` 无数据库独立边缘模式）
- `DirectCandidateStripper.swift` — 信令层强制净化器（硬性剥离一切客户端 `host` / `srflx` 直连 IP 候选，杜绝响铃阶段暴露公网 IP）

## Swift 6 公开接口契约
```swift
public enum ServerSFrameMediaError: Error, Sendable, Equatable {
    case noHealthyRelayNodesAvailable
    case unauthorizedCallParticipant
    case callRoomNotFound(conversationID: Int64)
    case invalidRelaySessionToken
}

// 跨网入会中继许可 DTO（VoiceCallJoinGrant）已统一归口至 L0 LunarBreezeModels。

public protocol SFrameCallCoordinating: Sendable {
    /// 签发入会中继许可与初始房间权威编解码档位：
    /// - 全员均为 Apple 终端（macOS / macOSCLI / iOS / iPadOS / visionOS）时允许协商 .aacELD48kStereo320k / .aacELD48kMono192k；
    /// - 一旦房间存在任一 Linux / Windows / Android 终端，立即锁定免专利 .opus48kFallback510k。
    func issueJoinGrant(
        conversationID: Int64,
        callerUserID: Int64,
        callerDeviceID: Int64,
        callerPlatform: DevicePlatform,
        preferredCodec: RealtimeVoiceCodecProfile
    ) async throws(ServerSFrameMediaError) -> VoiceCallJoinGrant

    /// 跨端中途入会动态热重协商：当纯 Apple AAC-ELD 通话进行中，有 Windows / Linux / Android 成员中途接听入会时，
    /// 原子将房间权威编解码切换至 .opus48kFallback510k 并通过集群总线向房间全员下发 CallSignalPayload(action: .renegotiateCodec)。
    func renegotiateRoomCodecIfCrossPlatformJoined(
        conversationID: Int64,
        joiningPlatform: DevicePlatform
    ) async throws(ServerSFrameMediaError) -> RealtimeVoiceCodecProfile

    /// 硬性净化经过 /ws/im 转发的通话信令，100% 剔除任何非已签发服务端中继池的客户端 host / srflx IP 地址。
    func sanitizeAndStripDirectIPFromSignal(_ signal: CallSignalPayload) -> CallSignalPayload

    func leaveCallRoom(conversationID: Int64, userID: Int64, deviceID: Int64) async
}
```

## 前置条件与安全不变量
- **`forcedRandomTwoRelay` 房间级双中继锚定与单机平滑回退不变量**：`forceRelayOnly` 恒为 `true`；当 `healthyDistinctNodes >= 2` 时，`SFrameRoomCoordinatorActor` 按通话房间（`conversationID`）粒度由 CSPRNG 无放回抽取并锚定 2 个不同 `relayNodeID` 共享主备中继节点下发给同房间全体参会人（`relayCandidates.count == 2, isSingleNodeRelayFallback == false`，避免 `3+` 节点池下不同参会人抽中无交集中继子集导致 `1 -> N-1` 盲转发孤岛）；**当 `healthyDistinctNodes == 1` 时，自动回退该单节点的 `UDP + TLS-443` 双栈端点并置 `isSingleNodeRelayFallback == true`**，仅在 `healthyDistinctNodes == 0` 时抛 `.noHealthyRelayNodesAvailable`。
- **免专利跨端编解码兼容不变量**：Windows / Linux / Android 端不依赖专有 AAC-ELD 编解码授权；只要房间内活跃成员包含任一非 Apple `DevicePlatform`，`negotiatedCodec` 必须收敛为 `RealtimeVoiceCodecProfile.opus48kFallback510k`。
- **信令零直连 IP 与 SFrame 盲转发不变量**：`sanitizeAndStripDirectIPFromSignal` 确保员工即便响铃未接通也 **0% 暴露家庭/差旅公网 IP**；`SFrameDualStackBlindRelayServer` 仅核验包头短期 `shortTermRelayToken` HMAC，绝不触碰音频明文或端侧 `MediaEpochKey`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：中继池短期票据 HMAC 共享根密钥驻留于 `SecureBuffer`，每次签发 `shortTermRelayToken` 的瞬时派生缓冲在 `defer` 内立即 `zeroizeNow()`。
- **测试注入边界**：单测覆盖 ① 中继池配置 3 节点、1 节点（`--env standalone`）与 0 节点三种拓扑下的双选、`isSingleNodeRelayFallback == true` 回退与错误抛出；② macOS + iOS 正在 `.aacELD48kStereo320k` 通话时 Linux/Windows 成员中途入会，断言立即返回 `.opus48kFallback510k` 并广播 `.renegotiateCodec`；③ 伪造内嵌客户端私有/公网 IP 的 `CallSignalPayload` 经净化后 100% 仅剩合法服务端中继端点。
