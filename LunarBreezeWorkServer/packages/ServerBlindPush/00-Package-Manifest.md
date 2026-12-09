# `ServerBlindPush` · Package 清单与边界规范

- **层级**：`S2 · 零元数据隐私推送与实时媒体基础设施层`（吸收 Session SPNS v2 独立成包，`nonisolated` / `actor`）
- **单一职责**：管理无 `user_id` / `device_id` 外键关联的独立盲槽表 `push_blind_subscription`（第 11 表），使用客户端自持并注册的 `32B push_payload_key` 将 `<= 2.5KB` 内层 E2EE 消息密文二次封装投递至 APNs（固定通用占位文案 + `mutable-content: 1`）/ FCM，并提供移动端 `NotificationServiceExtension` 30s 窗口内的轻量 4 槽位信封自愈拉取网关。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：严禁在数据库或任何日志中记录 `user_id <-> APNs/FCM Token` 关联；严禁向 Apple APNs 或 Google FCM 外层字段发送任何发送者姓名、会话标题或消息摘要明文。

## 本包内分模块契约文件
1. `01-BlindPushSlotAndDispatcher-Contract.md` — 零外键盲槽订阅、双层密文封装推送与 NSE 30s 自愈契约
