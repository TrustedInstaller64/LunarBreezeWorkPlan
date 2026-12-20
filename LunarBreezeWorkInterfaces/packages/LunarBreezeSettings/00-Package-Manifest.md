# `LunarBreezeSettings` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：企业一键换标（名称/Logo/光学强调色预设）、外部服务插槽零 `String` 堆残留脱敏配置（基于 `SecureKeyedBufferBatch<String>` 移交 Webhook Secret / SMTP 密钥、防头注入 IP 直连 SMTP 测试发信、考勤围栏模式、强量纲 `DurationSeconds` 独立临时聊天阈值；*原 OnlyOffice 插槽作为 `[Reserved Option · 保留备选方案]` 归档兼容保留不参与执行*）、macOS `lbw` 终端伴侣企业直发 `3B` 受控引导授权安装或写入 `~/.local/bin/lbw`、全操作安全审计日志检索、密文域外层 `zstd --ultra` 离线冷备导出与灾备恢复导入、服务端 `SEALED` 态核验 `TPM2_Quote` 分步签名投递 Shamir `2-of-3` 分片及异机双高管 `EK -> AK` 换锚仪式、以及仅限非生产评估环境的 `CONFIRM_RESET` 净库初始化。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（补入 `LunarBreezeCrypto` 以使用 `SecureKeyedBufferBatch<String>` 与 `SecureBuffer`；0 横向 L3 依赖；全部跨网 `Codable` DTO 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-BrandingAndIntegrations-Contract.md` — 企业换标、零 `String` 堆插槽密钥配置与企业直发 `3B` `lbw` CLI 安装
2. `02-AuditSnapshotAndReset-Contract.md` — 安全审计、密文域冷备导入导出、`TPM2_Quote` Shamir 分步解锁/换锚与评估净库
