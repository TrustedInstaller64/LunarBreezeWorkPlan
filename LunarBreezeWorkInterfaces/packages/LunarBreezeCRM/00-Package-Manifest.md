# `LunarBreezeCRM` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：轻量企业客户台账管理（`crm_contact`）、潜在/跟进中/已签约/归档四阶段看板流转、全员可读协作与归属负责人/`crm:manage`/超管编辑删除权限隔离、敏感联系方式（电话/邮箱/备注）L4 密文安全展示。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-CustomerPipeline-Contract.md` — 客户台账 CRUD、阶段流转与权限边界
