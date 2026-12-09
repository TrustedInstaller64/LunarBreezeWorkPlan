# 06 · 客户端五阶段实施路线图、20 包分批申请表与客户端红队门禁

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android）分阶段研发计划、Xcode 工程准入变更单与客户端验收门禁。  
> *(注：服务端迁移与后端压测路线图见 `../LunarBreezeWorkServer/04-SERVER-ROADMAP-AND-VERIFICATION.md`。)*

---

## 1. 客户端五阶段里程碑与 20 独立包人工申请映射

| 阶段 | 本阶段向操作者申请手动新建的独立 Package / Target | 客户端核心交付目标 | 客户端阶段验收门禁 |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br>加密核、反 DMA 门禁、保险箱与认证组织首屏 | **独立 Packages（9 个）**：<br>• L0：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`<br>• L1：`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`<br>• L2：`LunarBreezeDesignSystem`<br>• L3：`LunarBreezeAuth`、`LunarBreezeOrg` | 1. `X25519 + ML-KEM-1024 + HKDF-SHA384`、`~Copyable SecureBuffer`、`16KB` 护盾页、`.lbvault` 流式器与 22 函数 `FormulaEvaluator`；<br>2. 启动第 0 步 **硬件反 DMA 强制门禁**与不可跳过 `DMABlockedView`；<br>3. Apple App-Bound Vault（SEP `MLKEM1024`、全密文 `SwiftData` 双独立容器、同步 Keychain、24 词恢复码、双 SPKI Pinning、`< 5ms` 睡眠/失焦零化总控）；<br>4. 邀请激活、Passkey 登录、扫码配对、部门树、花名册、RBAC 角色矩阵与设备吊销界面。 | ① `CryptoKit` ↔ Linux 向量与 22 公式参数化单测 100% 全绿；<br>② 模拟无 DART/VT-d/`iommu=pt` 必在第 0 步弹 `LB-DMA-ERR-*` 退出且零密钥解封；<br>③ `sqlite3` / Hex 盲检双 `.store` 零业务明文，冷启零 CloudKit 崩溃。 |
| **Phase 2**<br>E2EE IM、独立临时无痕聊天、高清 `AAC-ELD 320kbps` 语音、离线 STT 与双平台 `lbw` CLI | **独立 Packages（2 个）**：<br>• L1：`LunarBreezeMediaVoice`<br>• L3：`LunarBreezeMessaging`<br>**Xcode Targets（2 个）**：<br>• `LunarBreezeCLI`（macOS 签名 Helper）<br>• `LunarBreezeNotificationService`（iOS 盲槽推送 30s 自愈解密扩展） | 1. Sealed Sender 盲发件人 + `256B` 填充、4 槽位洗牌信封、群纪元禁合并 `409` + `ReadOnlyGrace`、`SecureZstd` 合并转发，以及**对标 GPT/Gemini 的独立临时无痕聊天（点击结束或闲置 `24h` 6 点连根无痕物理抹除）**；<br>2. `RasterizeAndZeroizeTextView`（`< 0.5ms` 光栅化即焚 + 30s 剪贴板清空）与系统防截屏合成表面；<br>3. 内存环形 `AAC-LC 48kHz 256kbps` 语音条直封 `.lbvault` + `LocalVoiceTranscriber` 纯离线自动转写 + **`AAC-ELD 48kHz 320kbps` + 全站默认强制 `forcedRandomTwoRelay` 实时通话**；<br>4. **macOS `lbw` CLI**（App Group 双活）与 **Linux 原生 Swift 6 `lbw` CLI**（IOMMU 门禁、SSH UTF-8 二维码 + 7-Emoji SAS 配对、`/temp` 临时会话、`~/Downloads` 四道护栏）。 | ① **亮屏 RAM Dump 与临时聊天销毁盲检**：显示期堆内存 **0 条 UTF-8 明文字符串**；点击结束临时会话 `< 5ms` 销毁本地暂存、纹理、通知横幅且 CloudKit `0` 行入库；<br>② 通话响铃与接通抓包验证 **0 个直连 `host/srflx` IP 出站**，飞行模式语音转写 0 字节外联；<br>③ GUI + `lbw` 双活 0 次 SQLite `BUSY`；恶意文件名与 Zstd 压缩炸弹 100% 拦截。 |
| **Phase 3**<br>工作台、审批、考勤、日程与 `.lbvault` 云盘 | **独立 Packages（5 个）**：<br>• L3：`LunarBreezeWorkspace`<br>• L3：`LunarBreezeApproval`<br>• L3：`LunarBreezeAttendance`<br>• L3：`LunarBreezeCalendar`<br>• L3：`LunarBreezeDrive` | 1. 工作台四合一态势、公告通知与 `⌘K` 双路联邦搜索浮窗；<br>2. 16 层条件分支审批设计器、明细子表汇总、四模式签批/加签/退回/委托与内存签批 PDF 生成；<br>3. `CoreLocation` 软/硬围栏打卡、补卡申诉、月报导出与共享日程会议室冲突提醒；<br>4. `.lbvault` 三层云盘（`2GB` 断点续传、多版本、防环移动、`lbvault://` 纯内存音视频/图片/PDF 预览、`#fileKey` 零知识分享）。 | ① `2GB` `.lbvault` 流式上传与 `lbvault://` 视频播放客户端内存峰值 `< 16MB`，磁盘与 `/tmp` 零明文临时文件；<br>② `⌘K` 搜索毫秒级融合远端与端侧受保护内存索引。 |
| **Phase 4**<br>跨端原生多维表格、块级 Wiki、CRM 与企业设置 | **独立 Packages（4 个）**：<br>• L3：`LunarBreezeBitable`<br>• L3：`LunarBreezeWiki`<br>• L3：`LunarBreezeCRM`<br>• L3：`LunarBreezeSettings` | 1. 冻结首列双向虚拟网格（macOS `NSTableView` + UIKit 二维 Layout）、14 字段含多选 `USER`、6 大视图（Swift Charts `DASHBOARD`）、AST 实时预览与 Excel 导入导出；<br>2. 原生 `WikiBlock` 块编辑器、`/` 浮窗、TOC、心跳锁、乐观锁 `409` 双栏合并与 `WIKI_MEDIA` 内存密文配图；<br>3. 客户台账 CRM 与企业换标/插槽/审计/快照净库面板。 | ① macOS `1440×900` 与 iOS `390×844` XCTest UI 零横向溢出、零裁切；<br>② 120Hz 滚动大表与长文档无主线程掉帧；<br>③ 审美盲审通过 Liquid Glass 通透呼吸感标准。 |
| **Phase 5**<br>Windows & Linux GUI (`DesktopShell`) + Android 旗舰壳 | *(跨平台 Tauri Rust / Android Kotlin 工程)* | 1. `DesktopShell`（Tauri v2 + Rust `aws-lc-rs` + `cosmic-text`）：产出 Windows 与 Linux `.deb/.rpm/.AppImage`（`LB-DMA-ERR-201/301/302` 门禁、`WDA_EXCLUDEFROMCAPTURE`/Wayland 隔离、TPM2/`libsecret`+`keyctl`、`$XDG_RUNTIME_DIR` 双活、离线 `SenseVoice-Small` STT）；<br>2. `AndroidShell`（Kotlin + JNI `aws-lc` + StrongBox + `FLAG_SECURE` + `LB-DMA-ERR-401` + Galaxy S26 Ultra `1440×3120` 校准）。 | ① 全 7 端扫码配对实时互通 PQ-Hybrid 消息、语音转写与 `.lbvault` 文件；<br>② Win/Linux/Android 关停 IOMMU 或解锁 Bootloader 100% 触发精确错误码退出；<br>③ 单设备吊销毫秒级断连清缓存。 |

---

## 2. 白版 Xcode 工程开工前准入变更核对单（规划期保持只读不动）

1. **`LunarBreezeWork/LunarBreezeWork.entitlements`**（及后续 `LunarBreezeCLI.entitlements`）：
   - `com.apple.security.network.client = true`
   - `com.apple.developer.icloud-container-identifiers = ["iCloud.<ORG_IDENTIFIER>.LunarBreezeWork"]`
   - `com.apple.security.application-groups = ["group.<ORG_IDENTIFIER>.LunarBreezeWork"]`
   - `keychain-access-groups = ["$(AppIdentifierPrefix)<ORG_IDENTIFIER>.LunarBreezeWork"]`
   - `com.apple.security.files.user-selected.read-write = true` 及 `com.apple.security.files.downloads.read-write = true`
   - `com.apple.developer.associated-domains = ["webcredentials:<最终拍板域名>"]`
2. **`LunarBreezeWork/Info.plist`**：
   - `CFBundleDisplayName = 月兔办公`
   - `NSCameraUsageDescription`、`NSPhotoLibraryUsageDescription`、`NSLocationWhenInUseUsageDescription`、`NSMicrophoneUsageDescription`、`NSSpeechRecognitionUsageDescription`
   - 严禁添加 `NSAllowsArbitraryLoads`。
