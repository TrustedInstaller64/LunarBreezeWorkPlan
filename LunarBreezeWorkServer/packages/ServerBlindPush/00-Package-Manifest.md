# `ServerBlindPush` · Package 清单与边界规范

- **层级**：`S2 · 零元数据隐私推送与实时媒体基础设施层`（吸收 Session SPNS v2 独立成包，`nonisolated` / `actor`）
- **单一职责**：管理无 `user_id` / `device_id` 外键关联的独立盲槽表 `push_blind_subscription`（第 11 表），执行单包 `offlineBlindPushTickets` 按 `blindSlotID` 去重限额（`<= 512`）与**单盲槽 `3s` 合并唤醒冷却（`NX PX 3000`）**，通过查询 `auth_user_device.system_blind_slot_envelope` `[L4 Enc]` 解封目标员工全部活跃设备第 2 盲槽（`SYSTEM_BOT_DEDICATED`）实现审批/日程/自动化系统唤醒寻址闭环，基于 **`AsyncHTTPClient`** 将二次加密载荷直推至 HTTP/2 APNs（通用占位文案 + `mutable-content: 1`）/ FCM，并提供移动端 `NotificationServiceExtension` 30s 窗口内的只读 4/8 槽位信封自愈拉取网关。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`；外部依赖 **`swift-server/async-http-client`**（直推 APNs/FCM，Linux 严禁引入 `URLSession` / `FoundationNetworking`）。
- **硬性红线**：严禁在第 11 表 `push_blind_subscription`、Redis 或任何日志中记录 `user_id <-> IM_PEER_TICKET APNs/FCM Token` 关联；严禁向 Apple APNs 或 Google FCM 外层字段发送任何发送者姓名、会话标题或消息摘要明文。

## 本包内分模块契约文件
1. `01-BlindPushSlotAndDispatcher-Contract.md` — 零外键盲槽订阅、盲票去重与 `3s` 冷却、第 2 盲槽 L4 解封系统唤醒及 NSE 30s 自愈契约
