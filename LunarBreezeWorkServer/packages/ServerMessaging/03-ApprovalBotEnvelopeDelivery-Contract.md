# `03-ApprovalBotEnvelopeDelivery` · 审批助手 `BotKeyPair` 加密卡片投递契约

## 对应未来源码文件（`Sources/ServerMessaging/ApprovalBot/`）
- `ApprovalBotIdentityActor.swift` — 服务端内置审批助手 `HybridKEMKeyPair` + 发言签名密钥对受保护内存持有者
- `BotEncryptedCardDeliverer.swift` — 按目标审批人活跃设备公钥封装 4 槽位洗牌信封与 `256B` 分桶填充互动卡片

## Swift 6 公开接口契约
```swift
public protocol ApprovalBotCardDelivering: Sendable {
    func deliverEncryptedApprovalCard(
        targetAssigneeUserID: Int64,
        cardPayloadJSON: borrowing SecureBuffer
    ) async throws
}
```

## 前置条件与安全不变量
- **端到端一致性不变量**：即便卡片由服务端审批状态机生成，写入 `im_conversation (BOT_APPROVAL)` 与 `im_message` 时依然严格执行 `DeterministicBucketPadder.pad(..., 256)`、4 槽位设备信封洗牌与内层 `Bot` 签名，确保 PostgreSQL `im_message` 表全局 0 明文例外。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`BotKeyPair` 私钥常驻 `SecureBuffer`，单次卡片 `cardPayloadJSON` 与临时 `EpochKey` 封装落库后立即 `zeroizeNow()`。
- **测试注入边界**：注入测试接收端 `HybridKEMKeyPair`，验证服务端投递的 `BOT_APPROVAL` 切片可被客户端标准 `MessageTimelineStore` 零特判验签并解密渲染。
