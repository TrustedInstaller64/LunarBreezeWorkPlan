# `LunarBreezeCalendar` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeAttendance` 彻底独立解耦）
- **单一职责**：团队共享日程（单次 / 每周 `WEEKLY` / 每月 `MONTHLY` 周期重复）、创建人/参会人/管理员可见性隔离、实体会议室时间段重叠占用冲突检测、以及会前 15 分钟自动提醒直达视图。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-ScheduleAndRoomConflict-Contract.md` — 共享日程、重复规则与会议室冲突检测
