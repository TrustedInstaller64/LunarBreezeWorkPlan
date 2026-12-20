# `LunarBreezeAttendance` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `LunarBreezeApproval`、`LunarBreezeCalendar` 彻底独立解耦，**0 跨网 `Codable` 定义**）
- **单一职责**：多班次排班规则（对接 L0 `AttendanceShiftDTO.dayCutoffHour` 跨零点夜班切日线与「员工专属班次 > 默认班次 > 企业全局兜底规则」覆盖优先级）、原生 `CoreLocation` Haversine 球面距离电子围栏（`1 ~ 50,000m`）+ 公司 IP 白名单 `soft_gps_wifi` / `strict_geo` 双模防作弊打卡、**按上/下班槽位（`CHECK_IN / CHECK_OUT`）独立展示与审核的异常补卡申诉**、以及全程基于锁页 `SecureBuffer` 防公式注入的全员/个人考勤月报 `.xlsx`/`.csv` 受控导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（严禁依赖任何其他 L3 业务包）
- **硬性红线**：严禁在本包定义任何跨网 `Codable` DTO（100% 引用 `nonisolated` L0 `LunarBreezeModels`）；瞬时打卡经纬度与月报导出明文流全程通过 `SecureBuffer` 托管并在落库/导出后立即 `zeroizeNow()`。

## 本包内分模块契约文件
1. `01-ShiftAndGeoFencePunch-Contract.md` — `dayCutoffHour` 跨零点切日线、班次覆盖优先级与双模电子围栏打卡契约
2. `02-AppealAndMonthlyReport-Contract.md` — 分槽位（上/下班独立）补卡申诉审核与 `SecureBuffer` 考勤月报导出契约
