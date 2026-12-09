# `LunarBreezeAttendance` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，与 `Approval`、`Calendar` 彻底独立解耦）
- **单一职责**：多班次排班规则（`att_shift`）、员工专属班次匹配、原生 `CoreLocation` Haversine 球面距离电子围栏（`1 ~ 50,000m`）+ 公司 IP 白名单 `soft_gps_wifi` / `strict_geo` 双模防作弊打卡、异常补卡申诉与主管审核、以及全员/个人考勤月报 `.xlsx`/`.csv` 导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-ShiftAndGeoFencePunch-Contract.md` — 多班次管理与双模防作弊打卡
2. `02-AppealAndMonthlyReport-Contract.md` — 补卡申诉审核与考勤月报导出
