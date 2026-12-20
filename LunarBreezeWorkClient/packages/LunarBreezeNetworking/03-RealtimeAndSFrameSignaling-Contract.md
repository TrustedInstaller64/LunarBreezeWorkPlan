# `03-RealtimeAndSFrameSignaling` · 加密 `/ws/im`、`EncryptedCardDispatching` 与 SFrame 信令契约

## 对应未来源码文件（`Sources/LunarBreezeNetworking/Realtime/`）
- `WebSocketSessionActor.swift` — 轨道二双向加密帧长连接（上行 `L2StreamKind.wsClientToServer`、下行 `L2StreamKind.wsServerToClient`，固定 `method = "WS"` 与 `2048` 位滑窗验签）
- `RealtimeReconnectPolicy.swift` — 指数退避 + 随机抖动重连策略（重连成功即调用 `rotateConnectionEpochNonce()` 刷新 `16B connEpochNonce`）
- `SFrameSignalingChannel.swift` — 实时通话中继候选、动态编码热重协商（`renegotiateCodec`）与 `MediaEpochKey` 轮换加密信令通道
- `EncryptedCardDispatching.swift` — 下沉至 L1 的跨 L3 业务包零横向依赖端到端加密互动卡片（如 `DRIVE_PR_CARD`）投递协议

## Swift 6 公开接口契约
```swift
public enum ServerRealtimeEvent: Sendable, Equatable {
    case newMessage(EncryptedMessageSlice)
    case messageUpdated(EncryptedMessageSlice)
    case readReceipt(conversationID: Int64, userID: Int64, lastReadMessageID: Int64)
    case epochRotated(conversationID: Int64, newEpoch: UInt32)
    case conversationMarkedDirtyForRotation(conversationID: Int64, currentEpoch: UInt32)
    case driveSpaceMarkedDirtyForRotation(spaceType: DriveSpaceType, deptID: Int64?, currentEpoch: UInt32)
    case presenceChanged(onlineUserIDs: Set<Int64>)
    case notificationBadge(unreadCount: Int)
    case callSignal(CallSignalPayload)
    /// 独立临时聊天被主动结束或闲置满 24h 被服务端连根抹除时实时下发，驱动全端 < 5ms 无痕清零并从侧边栏与系统通知栏移除。
    case temporaryConversationPurged(conversationID: Int64)
    case forceDisconnect(reason: DomainErrorCode)
}

public protocol RealtimeEventStreaming: Sendable {
    /// 建立 /ws/im 长连接：客户端出站二进制帧统一绑定 L2StreamKind.wsClientToServer（method = "WS"），
    /// 服务端入站帧严格按 L2StreamKind.wsServerToClient（method = "WS"）与 2048 位滑窗校验 AEAD Tag。
    func connect() async throws(NetworkError)
    func disconnect() async
    var events: AsyncStream<ServerRealtimeEvent> { get }
    func sendCallSignal(_ signal: CallSignalPayload) async throws(NetworkError)
}

/// 云盘冲突合并请求（PR）加密互动卡片结构化摘要（由实现层二进制封入 [L3 E2EE] SealedInnerMessageEnvelope，innerMessageType == .drivePRCard）。
public struct DrivePRInteractiveCardEnvelope: Sendable, Equatable {
    public let prID: Int64
    public let fileID: Int64
    public let spaceType: DriveSpaceType
    public let deptID: Int64?
    public let baseVersion: Int
    public let targetHeadVersion: Int
    public let conflictCount: Int
    /// 零耦合跨包跳转深链：固定为 AppRoute.drivePullRequest(prID: prID)。
    public let targetRoute: AppRoute

    public init(
        prID: Int64,
        fileID: Int64,
        spaceType: DriveSpaceType,
        deptID: Int64?,
        baseVersion: Int,
        targetHeadVersion: Int,
        conflictCount: Int
    )
}

/// 下沉至 L1 的跨 L3 零横向依赖加密互动卡片投递协议：
/// 供 LunarBreezeDrive 提交冲突 PR 后向选定审核人端到端加密投递 DRIVE_PR_CARD（Sealed Sender + 全字段签名 + 256B 分桶填充），彻底避免 LunarBreezeDrive 横向 import LunarBreezeMessaging。
public protocol EncryptedCardDispatching: Sendable {
    func dispatchDrivePullRequestCard(
        _ card: DrivePRInteractiveCardEnvelope,
        encryptedFileTitleUTF8: borrowing SecureBuffer,
        authorNoteUTF8: borrowing SecureBuffer,
        toReviewerUserIDs reviewerUserIDs: [Int64]
    ) async throws(NetworkError)
}
```

## 前置条件与安全不变量
- **WebSocket 双流向 AAD 绑定不变量**：所有 `/ws/im` 帧严禁传输明文 JSON 事件；客户端发送帧必须构造 `L2EnvelopeMetadata(..., streamKind: .wsClientToServer, method: "WS", normalizedPath: "/ws/im", ...)`，接收服务端推送帧必须固定以 `streamKind: .wsServerToClient` 和 `method: "WS"` 解封并更新接收侧 `2048` 位滑窗，彻底阻断将服务端下行帧反射回上行（Reflection Attack）或与 `.rest` 流序号互串。
- **跨 L3 零横向依赖发卡不变量**：`LunarBreezeDrive` 仅调用注入的 `EncryptedCardDispatching` 投递 `DRIVE_PR_CARD`，实现层（由主工程组装）在发送前自动检查目标 1v1/会话 `rotationRequired` 脏纪元写屏障（为 `true` 时先旋转纪元并确保 1v1 已初始化 `SEALED_SENDER_CHAIN_INIT`），且 `SealedInnerMessageEnvelope.senderDeviceSignature` 覆盖 `innerMessageType == .drivePRCard` 全字段防伪。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`WebSocketSessionActor` 每解封一帧 WebSocket 二进制载荷构造出 `ServerRealtimeEvent` 后，同一栈帧 `defer` 内立即 `zeroizeNow()` 原始解密页；`dispatchDrivePullRequestCard` 在拼装完 `256B` 填充的 `SealedInnerMessageEnvelope` 密文后立即抹零内部拼接缓冲；`disconnect()` 或锁屏信号到达时清空当前连接会话密钥。
- **离线单元测试注入边界**：`RealtimeAndCardDispatchTests` 注入内存双工帧管道与 `EncryptedCardDispatching` 假桩，验证 ① 将 `.wsServerToClient` 密文帧反射喂入客户端上行或篡改 `method != "WS"` 100% 验签拒绝；② `LunarBreezeDrive` 在 `0` `import LunarBreezeMessaging` 条件下提交 PR 成功产出 `AppRoute.drivePullRequest(prID:)` 加密卡片投递记录。
