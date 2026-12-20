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
| **macOS** | `>= 1440×900`（分屏 `>= 1024×700` 零溢出）；三栏 `NavigationSplitView` + `.inspector` 详情抽屉 | 企业直发非沙盒 `Hardened Runtime` + Developer ID 公证；多窗口、`⌘K` 联邦 Spotlight、`~/LunarBreezeDrive/` `<=2GiB/30min` 热集同步、引导安装 `lbw` 终端伴侣 |
| **iPadOS** | 自适应 `NavigationSplitView` + 悬浮侧栏与键盘导航 | Apple Pencil 审批签批、跨应用分屏拖拽、纯内存红绿卡片批云盘 PR |
| **iOS** | `390×844` ~ `440×956`；液态玻璃底部 `TabView` + Sheet 抽屉 | Face ID Passkey 秒登、相机扫描跨端配对二维码（7-Emoji SAS）、CoreLocation 围栏打卡、手机端纯内存秒批 PR |
| **visionOS（兼容预留）** | 源码保留 `#if canImport(UIKit)` 跨端兼容宏 | **第 01~48 阶段编译验收门禁聚焦 `macOS 27.0 + iOS/iPadOS 27.2 + Linux`**（暂挂起 `visionOS` 专属空间 UI 调试包袱） |

### 2.2 针对 `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` 的 20 独立包防卡顿与 DTO 下沉规范
- **L0 + L1 零 UI 并发包（7 个独立包，保持默认 `nonisolated`）**：`LunarBreezeCrypto`、`LunarBreezeModels`（**承载全栈 100% 跨网 `Codable` DTO，彻底消除 SE-0466 `@MainActor` `Codable` 合成隔离冲突**）、`LunarBreezeEngines`、`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`；
- **L2 + L3 视图与业务包（13 个独立包，开启 `.defaultIsolation(MainActor.self)`，零跨网 `Codable` 定义）**：`LunarBreezeDesignSystem` 与 12 个平级独立业务包仅通过显式契约消费不可变 `Sendable` 快照或瞬时借用 `SecureBuffer`，**View 层严禁直接执行文件读写、加解密或裸网络请求**。

### 2.3 启动第 0 步双门禁阻断页与分层防明文显示管线
1. **启动第 0 步双硬门禁阻断页（`LunarBreezeAuth/DMABlockedView.swift`）**：未通过硬件反 DMA 或免提权 OS 全盘加密（FileVault/BitLocker/LUKS）自检时，直接渲染不可跳过、不可降级的安全阻断页，精准展示 `[LB-DMA-ERR-101 / 102 / 201 / 202 / 301 / 302 / 303 / 401]` 与修复指引。
2. **分层无明文堆渲染组件（`LunarBreezeDesignSystem`）**：
   - **独立临时无痕会话与高敏凭据卡片**：强制使用 **`RasterizeAndZeroizeTextView`**（`SecureBuffer` -> `CoreText`/`cosmic-text` 单气泡位图 -> **`< 0.5ms` 立即 `memset_s` 清零 UTF-8 字节**）；
   - **普通持久办公会话**：使用 **`SecureCoreTextSurfaceView`**（锁页原地 UTF-16 + `CFStringCreateWithCharactersNoCopy(secureZeroizingCFAllocator)` 无 `String` 堆驻留排版 + 流畅划词 + `30s` 自动清空剪贴板 + 锁屏 `< 5ms` `Mutex` 互锁同步抹零）；PDF 预览走 `CGDataProviderSequentialCallbacks` 直绑 `SecureBuffer`（`getBytePointer = nil`、`releaseInfo` 延后解绑，禁 `PDFDocument(data:)` CoW 堆拷贝）。
3. **系统级显存防回读合成表面（`ScreenCaptureShield.swift`）**：macOS `NSWindow.sharingType = .none`、iOS 安全图层防快照、Windows `WDA_EXCLUDEFROMCAPTURE`、Android `FLAG_SECURE`、Linux Wayland 窗口隔离。
4. **合盖 / 锁屏 / 失焦 `< 5ms` 雾化清显存**：收到 `VaultLifecycleController` 零化广播后 `< 5ms` 销毁全部已光栅化位图纹理并切换为 Liquid Glass 毛玻璃锁屏遮罩。

---

## 3. 12 个独立 L3 业务 Package 原生视图职责

- **`LunarBreezeAuth`**：反 DMA+FDE 双门禁阻断页、单事务原子邀请激活（`borrowing SecureBuffer` 邀请码）、Passkey 登录、`300s` 两阶段 ACK 扫码授权（`~110B` `lbpair://v1` 光通道哈希钉扎 + `consume` 子设备 Ed25519 PoP 签名）、「管理员 `15min` 恢复码 + 24 词主钥签名」双因子锁页重绑向导、`<= 8` 台设备管理与单设备吊销。
- **`LunarBreezeOrg`**：树形多级部门、花名册与 CSV 导入、邀请码与短期恢复码发放、10 项 RBAC + 4 级 `DataScope` 角色矩阵与企业通讯录。
- **`LunarBreezeSettings`**：企业一键换标、外部插槽 `SecureKeyedBufferBatch<String>` 零明文堆配置（Webhook/SMTP 测试发信/围栏模式/临时聊天开关；*OnlyOffice 标为保留备选不执行*）、`lbw` 终端受控安装引导、安全审计检索、密文域冷备直存导出/导入、异机双高管签认 `EK->AK` 换锚仪式与非生产评估环境净库（`prod` 硬锁禁用）。
- **`LunarBreezeWorkspace`**：时段问候、置顶公告横幅、四合一指标卡、个人待办、通知信箱与 `⌘K` 双路联邦搜索浮窗。
- **`LunarBreezeMessaging`**：`EncryptedMessageSlice` 气泡流（临时会话强制光栅化即焚，持久会话 `SecureCoreTextSurfaceView`）、1v1 单向子链棘轮（掩码序号）、微磨砂本地转写语音气泡、`120s` 完整 `48B` 盐化 `SHA-384` 零知识撤回（`accountRecallMasterSeed` 跨端可撤）/已读回执/合并转发/转待办、`SYSTEM_BOT_ONLY` 互动审批直审卡片与 SFrame 实时语音通话胶囊条（Apple `AAC-ELD 320kbps` + 跨端 `.opus48kFallback510k` 自动协商）。
- **`LunarBreezeApproval`**：拖拽表单与明细子表自动汇总设计器、16 层条件分支预览、四模式签批/批量逐单审批/加签/退回/多跳判环委托与内存签批 PDF 生成。
- **`LunarBreezeBitable`（深水区一）**：Apple 原生端调 L0 `18` 位 `HALF_UP` `FormulaEvaluator` 实时预览并消费服务端 `CellRecalcDeltaBatch` 增量脏格回包（轻端直接消费 `CellRecalcDeltaBatch` 免重复维护公式引擎）；macOS `NSTableView` + UIKit 二维 Layout；6 大视图 + 多选 `USER` 选人器。
- **`LunarBreezeWiki`（深水区二）**：三级空间与 ACL、无限文档树、`WikiBlock` 块编辑器、`/` 浮窗、TOC、`45s` 心跳锁获取与释放、统一 `Int64` 乐观锁（禁强制覆盖，`409` 基于 `WikiBlock.id` 块级三路合并）与 `WIKI_MEDIA` 实时空间 ACL `X-LB-Capability` 内存密文配图。
- **`LunarBreezeDrive`**：全 `[L3 E2EE]` 三层空间、桌面 `<= 2GiB/30min` 同加密卷热集检出 + 一键「同步」`SecureBuffer` 四类办公文档（`md/xlsx/docx/pptx`）与 `zip/tar.gz` 三路合并（`.7z` `<= 4MiB` 流式读头判冲转整版 PR）、冲突转管理人员 PR（经 L1 `EncryptedCardDispatching` 发卡，`PERSONAL` 硬限本人裁决，支持历史 Base / PR 候选块流拉取）、`X-LB-Capability` `4MB` 断点续传、静态版本 `#fileKey` 分享与 `~/Downloads` 导出。
- **`LunarBreezeAttendance`**：多班次排班（含跨零点 `dayCutoffHour`）、`CoreLocation` Haversine 围栏 + IP 双模打卡、分槽位补卡申诉审核与月报导出。
- **`LunarBreezeCalendar`**：单次/周/月重复共享日程（含 `color_hex`）、实体会议室周期展开冲突拦截与统一会前 `15min` 提醒。
- **`LunarBreezeCRM`**：严格遵循 `RBAC DataScope`（固化立项 `owner_dept_id`、非管理新建强绑本人）、四阶段看板流转、L4 密文联系方式展示与 `HMAC-SHA384` 盲索引脱敏防撞单查询。

---

## 4. 跨平台桌面 GUI（Windows + Linux `DesktopShell`）与 Android 外壳

| 层次 | Windows 11 (`DesktopShell` · Tauri v2) | Linux 桌面 (`DesktopShell` · Tauri v2) | Android (`AndroidShell` · Kotlin) |
| :--- | :--- | :--- | :--- |
| **第 0 步反 DMA + FDE 双门禁** | VT-d + 免提权 BitLocker 检测（失败弹 `LB-DMA-ERR-201/202` 退出） | `/sys/class/iommu` + LUKS 检测（失败弹 `LB-DMA-ERR-301/302/303` 退出） | VerifiedBoot green + SELinux + FBE + StrongBox（失败弹 `LB-DMA-ERR-401` 退出） |
| **渲染、公式与防回读** | WebView2 (`BigInt` JSON) + `WDA_EXCLUDEFROMCAPTURE` + `cosmic-text` + 消费 `CellRecalcDeltaBatch` | WebKitGTK 6 (Wayland 隔离, `BigInt` JSON) + `cosmic-text` + 消费 `CellRecalcDeltaBatch` | Jetpack WebView + `FLAG_SECURE` + `1440×3120` QHD+ + 消费 `CellRecalcDeltaBatch` |
| **密码核与芯片门禁** | Rust `aws-lc-rs` + TPM 2.0 / CNG + Windows Hello | Rust `aws-lc-rs` + TPM 2.0 / `libsecret` + `keyctl` | JNI `aws-lc` (ARMv8 Crypto) + Android Keystore `StrongBox` |
| **本地离线 STT & 免专利音频** | 离线 `SenseVoice-Small` INT8 + WASAPI 环形缓冲 + 内置 `.opus48kFallback510k` | 离线 `SenseVoice-Small` INT8 + `PipeWire/ALSA` + 内置 `.opus48kFallback510k` | 端侧 `SenseVoice-Small` ONNX + `AudioRecord` + 内置 `.opus48kFallback510k` |
