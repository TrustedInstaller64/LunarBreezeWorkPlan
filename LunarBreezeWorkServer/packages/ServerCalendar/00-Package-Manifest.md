# `ServerCalendar` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**，已与考勤模块彻底解耦）
- **单一职责**：团队共享日程与周期循环事件管理（`cal_event`）、实体会议室（`room_name`）时段重叠冲突硬性阻断、以及后台 5 分钟提前量定时会前提醒（联动站内信箱与 `ServerBlindPush` 盲槽唤醒）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerBlindPush`。
- **硬性红线**：凡指定非空 `room_name` 的日程创建或改期，必须在事务内校验半开区间 `[start_time, end_time)` 与同会议室现存有效日程零交集（相邻首尾相接 `endA == startB` 允许通过）。

## 本包内分模块契约文件
1. `01-ScheduleRoomConflictAndReminder-Contract.md` — 周期日程、会议室冲突阻断与会前 5 分钟提醒契约
