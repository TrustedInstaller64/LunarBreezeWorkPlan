# `LunarBreezeVault` · Package 清单与边界规范

- **层级**：`L1 · 客户端安全保险箱与无 UI 运行时层`（Apple GUI + macOS `lbw` + Linux `lbw` 共用）
- **单一职责**：启动第 0 步强制硬件反 DMA 门禁（`LB-DMA-ERR-*`）、安全芯片封存（`SecureEnclave.MLKEM1024` / TPM 2.0）、Data Protection Keychain 跨设备同步、24 词零知识冷恢复、以及合盖/锁屏/失焦 `< 5ms` 紧急全清零总控。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（内部用独立 `actor`）** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`

## 本包内分模块契约文件
1. `01-StartupDMAGuard-Contract.md` — 硬件反外设 DMA 强制启动门禁
2. `02-HardwareKeySealing-Contract.md` — 安全芯片主密钥封存与解封
3. `03-KeychainAndRecovery24-Contract.md` — 同步钥匙串与 24 词恢复码
4. `04-VaultLifecycleZeroizer-Contract.md` — 保险箱生命周期与 `< 5ms` 紧急零化
