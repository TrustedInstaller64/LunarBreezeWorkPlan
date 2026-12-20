# `LunarBreezeAuth` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：启动第 0 步「硬件反 DMA + 免提权 OS 全盘加密 FDE」双硬门禁 8 码阻断告警界面、单事务原子受控邀请码激活（一次性写入 Passkey、根验签公钥、`ColdBackupHybridPublicKey` 与初始冷备块）、WebAuthn Passkey 登录、`300s` 两阶段 `ACK` 二合一扫码子设备授权（移交全域压缩密钥归档）、`<= 8` 台活跃设备管理与单设备秒级吊销、以及全丢机「管理员 `15min` 一次性恢复码 + 24 词主钥挑战签名」双因子重绑与无 24 词身份世代重置黄牌告警。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（0 横向 L3 依赖；全部跨网 `Codable` DTO 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-DMABlockAndActivation-Contract.md` — 反 DMA + 全盘加密双硬门禁阻断页与单事务原子邀请激活
2. `02-PasskeyAndQRPairing-Contract.md` — Passkey 登录与 `300s` 两阶段 `ACK` 二合一扫码配对
3. `03-DeviceManagementAndRecovery-Contract.md` — `<= 8` 台设备吊销、双因子重绑与身份重置黄牌告警
