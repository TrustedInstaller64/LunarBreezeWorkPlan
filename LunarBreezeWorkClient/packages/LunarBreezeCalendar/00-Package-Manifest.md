# `LunarBreezeCalendar` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeAttendance` 彻底独立解耦，**0 跨网 `Codable` 定义**）
- **单一职责**：团队共享日程（直接复用已下沉至 L0 `LunarBreezeModels` 的 `CreateCalendarEventInput`——含 `colorHex` 与 `recurrenceUntilEpochMs`，支持单次 / 每周 `WEEKLY` / 每月 `MONTHLY` 周期区间展开）、创建人/参会人/管理员可见性隔离、实体会议室半开区间 `[start, end)` 重叠占用冲突检测、以及**全栈统一会前 `15` 分钟自动去重提醒直达视图**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（严禁依赖任何其他 L3 业务包）
- **硬性红线**：严禁在本包重复定义 `CreateCalendarEventInput` 或任何跨网 `Codable` DTO（100% 引用 `nonisolated` L0 `LunarBreezeModels`）；日程敏感标题与会议纪要按需解入安全内存渲染，锁屏 `< 5ms` 零化。

## 本包内分模块契约文件
1. `01-ScheduleAndRoomConflict-Contract.md` — 共享周期日程、L0 输入契约复用、会议室冲突阻断与会前 `15` 分钟提醒契约
