# 03 · Apple 原生 Liquid Glass 视觉体系与全平台客户端设计专册

> **设计基线**：融合 Apple HIG（macOS 27 / iOS 27 原生 Liquid Glass 液态光学材质）、`MathAtlas` 克制通透组件哲学、个人审美红线（`taste_profile.md`）以及 **内存安全显示管线（启动第 0 步 DMA 阻断页 + 光栅化即焚 + 系统防截屏合成表面）**。

---

## 1. 核心视觉美学铁律与光学色彩令牌

1. **严禁工科服务器监控后台味**：彻底禁止死灰发闷的 `1px` 密集牢笼网格、参数堆砌文本墙、以及用廉价系统 Emoji 替代业务功能图标（功能图标一律采用 **SF Symbols** / 精绘线性矢量图标，仅聊天表情表态与用户自定义空间徽标保留 Emoji）。
2. **第一眼通透心动与呼吸留白**：浅色模式拥抱清透云白与液态磨砂层级；深色模式针对 Mac Mini-LED / iPhone OLED 与 **Samsung Galaxy S26 Ultra（`1440×3120`，Gorilla Armor 2 低反光抗眩光屏）** 校准纯净暗阶与克制微光高光边，拒绝发灰惨白与低质感死黑。
3. **6 套光学强调色 + 企业换标**：内置晴空曜蓝 `#0071E3`、青琉璃、松石翠、琥珀金、暮霞紫、绯樱红 6 套光学色板，动态兼容企业换标主色与自定义 Logo。

---

## 2. Apple Multiplatform 容器、20 独立包并发边界与安全显示管线

### 2.1 四端自适应布局与条件编译规范
| 端侧形态 | 视口与导航骨架 | 交互与原生能力特色 |
| :--- | :--- | :--- |
| **macOS** | `>= 1440×900`（分屏 `>= 1024×700` 零溢出）；三栏 `NavigationSplitView` + `.inspector` 详情抽屉 | 多窗口、菜单栏快捷键、`⌘K` 联邦 Spotlight、全窗口 `.lbvault` 拖拽上传、一键软链安装 `lbw` 终端伴侣 |
| **iPadOS** | 自适应 `NavigationSplitView` + 悬浮侧栏与键盘导航 | Apple Pencil 审批签批、跨应用分屏拖拽 |
| **iOS** | `390×844` ~ `440×956`；液态玻璃底部 `TabView` + Sheet 抽屉 | Face ID Passkey 秒登、相机扫描 Windows/Linux/Android 配对二维码、CoreLocation 围栏打卡 |
| **visionOS（待拍板）** | 复用三栏 `NavigationSplitView` + 空间玻璃材质 | 跨平台条件编译铁律：**统一用 `#if os(macOS)` 与 `#if canImport(UIKit)`**，避免只写 `#if os(iOS)` 漏掉 `xros` |

### 2.2 针对 `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` 的 20 独立包防卡顿规范
- **L0 + L1 零 UI 并发包（7 个独立包，保持默认 `nonisolated`）**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`——全部密码运算、DMA 自检、`.lbvault` 分块、公式求值、`LocalVoiceTranscriber`、网络与 `@ModelActor` 密文入库均在后台核心执行；
- **L2 + L3 视图与业务包（13 个独立包，开启 `.defaultIsolation(MainActor.self)`）**：`LunarBreezeDesignSystem` 与 12 个平级独立业务包仅通过显式契约消费不可变 `Sendable` 快照或瞬时 `SecureBuffer`，**View 层严禁直接执行文件读写、加解密或裸网络请求**。

### 2.3 启动第 0 步 DMA 阻断告警与显示期防明文管线
1. **启动第 0 步阻断门禁页（`LunarBreezeAuth/DMABlockedView.swift`）**：未通过 `DMAProtectionChecking.verifyHardwareDMAIsolation()` 时直接渲染不可跳过、不可降级的安全阻断页，完整展示 `[LB-DMA-ERR-101 / 201 / 301 / 302 / 401]` 与修复指引。
2. **「光栅化即焚」气泡组件（`LunarBreezeDesignSystem/RasterizeAndZeroizeTextView.swift`）**：在 `SecureBuffer` 内瞬时解密 UTF-8 -> `CoreText`（Win/Linux 调 Rust `cosmic-text`）绘制为单气泡位图 -> **`< 0.5ms` 返回前立即 `memset_s` 清零 UTF-8 字节**；复制走受控按钮并在 `30s` 后自动清空剪贴板。
3. **系统级显存防回读合成表面（`ScreenCaptureShield.swift`）**：macOS `NSWindow.sharingType = .none`、iOS 安全图层防快照、Windows `WDA_EXCLUDEFROMCAPTURE`、Android `FLAG_SECURE`、Linux Wayland 窗口隔离。
4. **合盖 / 锁屏 / 失焦 `< 5ms` 雾化清显存**：收到 `VaultLifecycleController` 零化广播后 `< 5ms` 销毁全部已光栅化位图纹理并切换为 Liquid Glass 毛玻璃锁屏遮罩。

---

## 3. 12 个独立 L3 业务 Package 原生视图职责

- **`LunarBreezeAuth`**：DMA 阻断页、受控邀请激活、Passkey 登录、二合一扫码授权、24 词恢复向导、全平台设备管理与单设备吊销。
- **`LunarBreezeOrg`**：树形多级部门、花名册与 CSV 导入、邀请码发放、10 项 RBAC + 4 级 `DataScope` 角色矩阵与企业通讯录。
- **`LunarBreezeSettings`**：企业一键换标、外部插槽脱敏配置（OnlyOffice/Webhook/SMTP 测试发信/围栏模式）、`lbw` 终端软链安装、安全审计检索、快照导出与 `CONFIRM_RESET` 净库。
- **`LunarBreezeWorkspace`**：时段问候、置顶公告横幅、四合一指标卡、个人待办、通知信箱与 `⌘K` 双路联邦搜索浮窗。
- **`LunarBreezeMessaging`**：`EncryptedMessageSlice` 气泡流（光栅化即焚）、默认展开微磨砂本地转写语音气泡、120s 撤回/已读回执/合并转发/转待办、互动审批直审卡片与 WebRTC SFrame 实时语音通话胶囊条。
- **`LunarBreezeApproval`**：拖拽表单与明细子表自动汇总设计器、16 层条件分支预览、四模式签批/加签/退回/委托与 PDF 签批存档。
- **`LunarBreezeBitable`（深水区一）**：调用 `FormulaEvaluator` 实时重算预览；macOS 虚拟化 `NSTableView`（冻结首列、列宽拖拽、键盘巡航）+ UIKit 二维 `UICollectionViewLayout`；6 大视图（含原生 **Swift Charts** `DASHBOARD`）+ 升级版组织多选 `USER` 选人器。
- **`LunarBreezeWiki`（深水区二）**：三级空间与 ACL、无限文档树、纯原生 `WikiBlock` 块级编辑器、`/` 指令浮窗、实时 TOC、心跳协同锁、乐观锁 `409` 双栏对比合并与 `WIKI_MEDIA` 内存密文配图。
- **`LunarBreezeDrive`**：`SHARED / DEPT / PERSONAL` 三层空间、全窗口拖拽 `4MB` `.lbvault` 断点续传、同名多版本、防环移动、级联回收站、`lbvault://` 纯内存预览、`#fileKey` 零知识分享、确认导出 `~/Downloads` 与 `DEPT/SHARED` OnlyOffice 弹窗。
- **`LunarBreezeAttendance`**：多班次排班、`CoreLocation` Haversine 围栏 + IP 白名单软/硬双模打卡、补卡申诉审核与月报导出。
- **`LunarBreezeCalendar`**：单次/周/月重复共享日程、参会人隔离、实体会议室占用冲突实时拦截与会前提醒跳转。
- **`LunarBreezeCRM`**：轻量客户台账、四阶段看板流转、负责人与 `crm:manage` 编辑边界、L4 密文联系方式安全展示。

---

## 4. 跨平台桌面 GUI（Windows + Linux `DesktopShell`）与 Android 外壳

| 层次 | Windows 11 (`DesktopShell` · Tauri v2) | Linux 桌面 (`DesktopShell` · Tauri v2) | Android (`AndroidShell` · Kotlin) |
| :--- | :--- | :--- | :--- |
| **第 0 步反 DMA 门禁** | `SystemDmaProtectionInformation`（失败弹 `LB-DMA-ERR-201` 退出） | `/sys/class/iommu` + `/proc/cmdline`（失败弹 `LB-DMA-ERR-301/302` 退出） | VerifiedBoot green + SELinux + StrongBox（失败弹 `LB-DMA-ERR-401` 退出） |
| **渲染与防回读** | Edge WebView2 + `WDA_EXCLUDEFROMCAPTURE` + Rust `cosmic-text` | WebKitGTK 6（Wayland 隔离）+ Rust `cosmic-text`；输出 `.deb/.rpm/.AppImage` | Jetpack WebView + `FLAG_SECURE` + `1440×3120` QHD+ 安全区校准 |
| **密码核与芯片门禁** | Rust `aws-lc-rs` + TPM 2.0 / CNG + Windows Hello | Rust `aws-lc-rs` + TPM 2.0 / `libsecret` + `keyctl` | JNI `aws-lc` (ARMv8 Crypto) + Android Keystore `StrongBox` |
| **本地离线 STT & 音频** | 离线 `SenseVoice-Small` INT8 + WASAPI 内存环形录音 | 离线 `SenseVoice-Small` INT8 + `PipeWire/ALSA` + `$XDG_RUNTIME_DIR` 双活 | 端侧 `SenseVoice-Small` ONNX + `AudioRecord` 内存环形录音 |
