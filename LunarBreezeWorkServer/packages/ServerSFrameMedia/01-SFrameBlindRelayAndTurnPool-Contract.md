# `01-SFrameBlindRelayAndTurnPool` · `SwiftNIO` 单二进制双栈 SFrame 盲转发与默认强制双中继契约

## 对应未来源码文件（`Sources/ServerSFrameMedia/`）
- `MediaRelayPoolSelector.swift` — CSPRNG 无放回随机抽取 2 个健康 `SwiftNIO` 媒体中继端点（主用 + `0ms` 热备）与短期盲化 HMAC 接入票据签发器
- `SFrameRoomCoordinatorActor.swift` — 活跃语音房间成员表、协商编解码能力（`AAC-ELD 48kHz 192k/320k` 主力，`Opus 510k` 备用）与成员进出触发端侧 `MediaEpochKey` 轮换协调器
- `SFrameDualStackBlindRelayServer.swift` — 基于 `SwiftNIO` `DatagramChannel`（`SO_REUSEPORT` UDP 低延迟）+ `TLS 1.3 over TCP 443`（严苛企业防火墙穿透）的单二进制 `1 -> N-1` 零拷贝盲转发管线（支持 `--role media-relay` 无数据库独立边缘模式）
- `DirectCandidateStripper.swift` — 信令层强制净化器（硬性剥离一切 `host` / `srflx` 直连 IP 候选，杜绝响铃阶段泄密）

## Swift 6 公开接口契约
```swift
public struct AllocatedSFrameRelayEndpoint: Codable, Sendable, Equatable {
    public let udpEndpointURI: String
    public let tls443FallbackURI: String
    public let blindSessionToken: String
    public let expiresAtEpochSeconds: Int64
}

public struct VoiceCallJoinGrant: Codable, Sendable, Equatable {
    public let roomID: String
    public let currentParticipantCount: Int
    /// 全站恒锁定为 true（CallRelayPrivacyPolicy.forcedRandomTwoRelay），硬禁任何 P2P 直连 IP 暴露。
    public let forceRelayOnly: Bool
    public let negotiatedCodec: RealtimeVoiceCodecProfile
    /// 每次入会随机挑选 2 个中继端点（主备双活），均衡负载并抹平单中继流量特征。
    public let randomTwoRelays: [AllocatedSFrameRelayEndpoint]
}

public protocol SFrameCallCoordinating: Sendable {
    func issueJoinGrant(
        conversationID: Int64,
        callerUserID: Int64,
        callerDeviceID: Int64,
        preferredCodec: RealtimeVoiceCodecProfile
    ) async throws -> VoiceCallJoinGrant

    func sanitizeAndStripDirectIPFromSignal(_ signal: CallSignalPayload) -> CallSignalPayload
    func leaveCallRoom(conversationID: Int64, userID: Int64, deviceID: Int64) async
}
```

## 前置条件与安全不变量
- **全站默认强制双中继不变量**：`issueJoinGrant` 返回的 `forceRelayOnly` 恒为 `true`；`sanitizeAndStripDirectIPFromSignal` 对所有经过 `/ws/im` 转发的通话信令 100% 清除任何非中继 IP 字段，确保员工居家或差旅途中哪怕刚响铃未接通也 **0% 暴露家庭/酒店真实公网 IP**。
- **格式无关透明转发不变量**：`SFrameDualStackBlindRelayServer` 仅验证包头短期盲票 HMAC 与房间路由索引，原样转发 `~460B` 单帧或 `~920B` `N+(N-1)` 冗余 `AAC-ELD` SFrame 密文，绝不触碰音频明文或 `MediaEpochKey`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：TURN 共享 HMAC 根密钥驻留于 `SecureBuffer`，签发短期凭证后瞬时派生缓冲立即清零。
- **测试注入边界**：注入包含 host/srflx/relay 混合候选的 SDP/ICE 信令帧，断言在 `forceRelayOnly == true` 下服务端信令净化器 100% 剥离非 `relay` 候选地址。
