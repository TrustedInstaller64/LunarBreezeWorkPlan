# `ServerAttendance` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**，已与日程模块彻底解耦）
- **单一职责**：企业全局考勤规则配置与多班次 `att_shift` 全量 CRUD（`attendance:manage`，**含 `dayCutoffHour` 跨零点夜班切日线，且员工匹配班次时班次时间/容差优先覆盖全局规则**）、Haversine 地球球面地理围栏（`1..50,000m`）+ 可信企业办公网 IP 前缀白名单软/硬双模上下班打卡判定、打卡坐标与真实 IP 的 L4 密文落盘、**按上/下班槽位（`CHECK_IN / CHECK_OUT`）独立修正的补卡申诉与审核 `reviewAppeal`（绝不盲目洗白另一槽位异常）**、**同会话审批请假回写 `applyApprovedLeave(..., on session: any ParameterizedSQLSession)`**、以及按 RBAC `DataScope` 范围聚合月度考勤统计与复用本地 L0 包 `LunarBreezeEngines` 的防公式注入 `MiniXLSX` 导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：打卡客户端 IP 必须取自经 `RealIPGuardMiddleware` 收敛净化后的可信 `verifiedClientIP`，严禁读取客户端报文自报 IP；打卡经纬度 `punch_coords_enc`、真实 IP `punch_ip_enc` 与申诉理由 `reason` 100% 走 `HLCInt64IDGenerator` 主键 AAD L4 行列绑定加密；导出 `.xlsx` / `.csv` 必须启用防公式注入单引号转义。

## 本包内分模块契约文件
1. `01-ShiftFencePunchAndAppeal-Contract.md` — 规则与多班次（`dayCutoffHour` 切日与班次覆盖）CRUD、双模打卡、分槽位补卡审核、同会话请假回写与 `MiniXLSX` 月报导出契约
