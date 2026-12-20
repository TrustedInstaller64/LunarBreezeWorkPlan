# `ServerCRM` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：客户关系台账（第 06 表 `crm_contact`）全量 CRUD（新建/编辑/删除）与商机四阶段流转（`LEAD / FOLLOWING / SIGNED / ARCHIVED`）、**严守 RBAC 4 级 `DataScope`（`SELF / DEPT / DEPT_AND_SUB / ALL`）边界裁剪**、**立项固化 `owner_dept_id`（防销售调岗把原部门客户底牌带走）**、**非管理员（无 `crm:manage` 且非 `ADMIN`）新建客户强制绑定本人**、敏感联系方式与纪要（`phone` / `email` / `notes`）的 L4 行列绑定密文落盘，以及**限流 `20 req/min` 的租户 `HMAC-SHA384` 盲索引（`company_norm_hmac / phone_e164_hmac`）跨范围脱敏防撞单查询 `checkDuplicateContact`**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：严禁越过 `DataScope` 枚举或修改管辖范围外的客户记录；普通销售新建客户时严禁指定他人为 `owner_id` 或篡改立项固化的 `owner_dept_id`；`checkDuplicateContact` 严禁解密或返回任何 `phone / email / notes` 明文，且必须受 `20 req/min` 频率硬限流保护防止盲索引字典枚举。

## 本包内分模块契约文件
1. `01-CustomerPipelineService-Contract.md` — `DataScope` 台账 CRUD、立项固化 `owner_dept_id`、阶段流转与 `20 req/min` `HMAC-SHA384` 盲索引脱敏防撞单契约
