# `LunarBreezeAuth` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：启动第 0 步 DMA 阻断告警界面、受控邀请码激活、WebAuthn Passkey 注册与登录、iPhone 扫描二合一二维码授权子设备、24 词恢复码生成/冷恢复向导、以及已授权全平台设备管理与单设备秒级吊销。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-DMABlockAndActivation-Contract.md` — DMA 阻断页与受控邀请码激活
2. `02-PasskeyAndQRPairing-Contract.md` — Passkey 登录与二合一扫码子设备授权
3. `03-DeviceManagementAndRecovery-Contract.md` — 设备吊销与 24 词冷恢复
