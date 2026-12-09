# `03-RealtimeAndSFrameSignaling` · 加密 `/ws/im` 与 SFrame 信令契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/Realtime/`）
- `WebSocketSessionActor.swift` — 加密帧长连接管理、心跳保活与序号验签
- `RealtimeReconnectPolicy.swift` — 指数退避 + 抖动重连策略
- `SFrameSignalingChannel.swift` — WebRTC SDP / ICE / `MediaEpochKey` 轮换加密信令

## Swift 6 公开接口契约
```swift
public enum ServerRealtimeEvent: Sendable, Equatable {
    case newMessage(EncryptedMessageSlice)
    case messageUpdated(EncryptedMessageSlice)
    case readReceipt(conversationID: Int64, userID: Int64, lastReadMessageID: Int64)
    case epochRotated(conversationID: Int64, newEpoch: UInt32)
    case presenceChanged(onlineUserIDs: Set<Int64>)
    case notificationBadge(unreadCount: Int)
    case callSignal(CallSignalPayload)
    /// 独立临时聊天被主动结束或闲置满 24h 被服务端连根抹除时实时下发，驱动全端 < 5ms 无痕清零并从侧边栏移除。
    case temporaryConversationPurged(conversationID: Int64)
    case forceDisconnect(reason: DomainErrorCode)
}

public protocol RealtimeEventStreaming: Sendable {
    func connect() async throws(NetworkError)
    func disconnect() async
    var events: AsyncStream<ServerRealtimeEvent> { get }
    func sendCallSignal(_ signal: CallSignalPayload) async throws(NetworkError)
}
```
