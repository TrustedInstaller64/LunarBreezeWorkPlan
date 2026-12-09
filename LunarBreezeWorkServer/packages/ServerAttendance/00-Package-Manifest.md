# `ServerAttendance` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**，已与日程模块彻底解耦）
- **单一职责**：企业考勤规则与多班次排班（`attendance:manage`）、Haversine 地球球面地理围栏（`1..50,000m`）+ 企业办公网 IP 前缀白名单软/硬双模上下班打卡判定、打卡坐标与真实 IP 的 L4 密文落盘、异常缺卡/迟到补卡申诉与审核修正、以及按 RBAC `dataScope` 范围聚合月度考勤报表导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：打卡客户端 IP 必须取自经 `RealIPGuardMiddleware` 收敛净化后的可信 `clientIP`，严禁读取客户端报文自报 IP；打卡经纬度 `punch_coords_enc` 与 `punch_ip_enc` 100% 走 L4 行列绑定加密。

## 本包内分模块契约文件
1. `01-ShiftFencePunchAndAppeal-Contract.md` — 多班次围栏/IP 打卡、补卡审核与月报导出契约
