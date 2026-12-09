# `01-ConversationAndEpoch` · 会话管理与后量子纪元轮换契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Public/`、`Stores/`、`Views/`）
- `Public/MessagingModule.swift` — 实现 `FeatureModuleContract`（`.messaging`）
- `Stores/ConversationListStore.swift`（个人置顶/静音偏好采用 `seqno + SHA384` 状态哈希增量收敛）
- `Stores/EpochKeyCoordinator.swift`（**群组/会话密钥严禁合并**、`409` 并发冲突重生成、`ReadOnlyGrace` 只读宽限期擦除与 1v1 `1 - u^N` 统计掩蔽轮换）
- `Views/MessagingSplitView.swift`、`Views/GroupSettingsSheet.swift`

## Swift 6 公开接口契约
```swift
/// 会话纪元密钥生命周期状态机（严禁像常规 UI 偏好一样执行 Merge）。
public enum EpochKeyLifecycleState: Sendable, Equatable {
    case activeReadWrite(epoch: UInt32)
    /// 被新纪元替代后转入只读宽限态：硬禁止加密任何新发消息，仅解密轮换前离线在途消息，追平或到期后立即 Zeroize。
    case readOnlyGrace(epoch: UInt32, zeroizeDeadline: Date)
    case zeroized(epoch: UInt32)
}

@MainActor
public protocol ConversationEpochManaging {
    func createDirectConversation(targetUserID: Int64) async throws -> ConversationDTO
    func createGroup(name: String, memberUserIDs: [Int64]) async throws -> ConversationDTO
    /// 对标 ChatGPT / Gemini 发起完全独立于普通会话之外的「临时无痕聊天」（普通聊天 100% 不启用阅后即焚，零历史误删风险）。
    func createTemporaryDirectConversation(targetUserID: Int64) async throws -> ConversationDTO
    func createTemporaryGroup(name: String, memberUserIDs: [Int64]) async throws -> ConversationDTO
    /// 主动点击「结束临时聊天」（1v1 任一方或临时群发起人/群主）：触发服务端整会话级联物理抹除并向全端广播 < 5ms 连根无痕销毁，侧边栏不留任何条目。
    func terminateAndPurgeTemporaryConversation(conversationID: Int64) async throws
    /// 增删群成员、单设备吊销或 1v1 到达 `12h + ε`（`1 - u^N` 统计掩蔽偏移）时推进 epoch + 1：
    /// 拉取全体成员活跃设备双公钥 -> 校验 masterSignature -> 按每用户 4 槽位补齐洗牌并写入 2B keyIndicator -> 批量提交。
    /// 若遇服务端 409 Conflict（另一管理员并发抢先旋转），绝不合并密钥，立即拉取最新成员表重新生成随机 EpochKey 重试下一纪元。
    func rotateConversationEpoch(conversationID: Int64) async throws -> UInt32
    func updateGroupAnnouncement(conversationID: Int64, plaintext: borrowing SecureBuffer) async throws
}
```

## 前置条件、清零责任与可测试性
- **No-Merge 不变量**：`EpochKeyCoordinator` 绝不实现任何密钥合并函数；旧 `epoch` 转入 `.readOnlyGrace` 瞬间立即封禁其 `seal` 写路径。
- **Zeroize 与测试注入**：离线队列水位追平或超过 `zeroizeDeadline`（默认最多宽限在途同步期）时调用 `PrekeyShieldPage` / `SecureBuffer.zeroizeNow()`；单元测试通过模拟双管理员并发 `409` 响应注入验证 100% 触发全新 CSPRNG 重生成且无分叉死锁。
