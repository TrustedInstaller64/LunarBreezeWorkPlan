# `03-RuntimeDualActiveIPC` · GUI 与 `lbw` CLI 双活零锁冲突契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/IPCAndExport/`）
- `RuntimeCoordinating.swift` — 模式枚举与协调协议
- `EngineRuntimeCoordinator.swift` — macOS App Group（`group.<ORG_IDENTIFIER>.LunarBreezeWork/runtime/engine.sock`）与 Linux `$XDG_RUNTIME_DIR/lunarbreeze/engine.sock`（`0o600`）宿主锁与故障转移控制器
- `UnixSocketIPCChannel.swift` — 同 UID 鉴权本地 JSON-RPC over UDS 传输

## Swift 6 公开接口契约
```swift
public enum RuntimeAttachmentMode: Sendable, Equatable {
    /// GUI 未运行：CLI 独立持有 SwiftData/SQLite 与 WebSocket 连接。
    case standaloneDirect
    /// GUI 运行中：CLI 经 UDS/XPC 零延迟附着至单实例宿主，杜绝 SQLite BUSY 冲突。
    case attachedToHost(socketPath: String, hostPID: Int32)
}

public enum DualActiveIPCEvent: Codable, Sendable, Equatable {
    case hostDisconnecting
    /// 独立临时聊天结束或闲置 24h 连根销毁时，宿主实时通知附着态 lbw CLI 擦除当前终端临时会话上下文与 ANSI 滚屏缓冲。
    case temporaryConversationPurged(conversationID: Int64)
}

public protocol EngineRuntimeCoordinating: Sendable {
    func acquireRuntimeMode(preferHostRole: Bool) async throws(StorageError) -> RuntimeAttachmentMode
    func observeIPCEvents() -> AsyncStream<DualActiveIPCEvent>
    func broadcastTemporaryConversationPurged(conversationID: Int64) async
    func releaseLockGracefully() async
}
```

## 不变量
- 任何时刻同一台机器对同一租户 `.store` 仅允许 **1 个进程**持有直接写锁；宿主退出时 `lbw` 在 `< 300ms` 内自动平滑接管为 `.standaloneDirect`。
