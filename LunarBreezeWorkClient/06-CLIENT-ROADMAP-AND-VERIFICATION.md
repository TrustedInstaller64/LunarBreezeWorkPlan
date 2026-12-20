# 06 · 客户端五阶段实施路线图、20 包分批申请表与客户端红队门禁

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android）分阶段研发计划、Xcode 工程准入变更单与客户端验收门禁。  
> *(注：服务端迁移与后端压测路线图见 `../LunarBreezeWorkServer/04-SERVER-ROADMAP-AND-VERIFICATION.md`。)*

---

## 1. 客户端五阶段里程碑与 20 独立包人工申请映射

| 阶段 | 本阶段向操作者申请手动新建的独立 Package / Target | 客户端核心交付目标 | 客户端阶段验收门禁 |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br>加密核、反 DMA+FDE 双门禁、保险箱与认证组织首屏 | **独立 Packages（9 个）**：<br>• L0：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`<br>• L1：`LunarBreezeVault`、`LunarBreezeStorage`、`LunarBreezeNetworking`<br>• L2：`LunarBreezeDesignSystem`<br>• L3：`LunarBreezeAuth`、`LunarBreezeOrg` | 1. `X25519 + ML-KEM-1024 + HKDF-SHA384`、`SecureBuffer`（`Atomic` 读者计数 + `64B` Slab Arena）、`CompressedSecurePayload`、`SecureKeyedBufferBatch`、`nonisolated Mutex` `16KB` 护盾页、`.lbvault`（`29B` 物理块 AAD + `32KB` 偏移表）与 `18` 位 `HALF_UP` 22 函数 `FormulaEvaluator`；<br>2. 启动第 0 步 **「反 DMA + 免提权 OS 全盘加密 FDE」双硬门禁**与不可跳过 `DMABlockedView`；<br>3. 企业直发 `3B` 非沙盒公证保险箱（SEP `MLKEM1024`、全密文 `SwiftData` 双容器、`ColdBackupHybridPublicKey` 单向增量冷备、双因子重绑、`< 5ms` 抢占零化）；<br>4. 单事务原子激活、Passkey、`300s` 两阶段 ACK 扫码配对、`<= 8` 台设备管理与 RBAC 矩阵。 | ① `CryptoKit` ↔ Linux 向量、多线程并发借用 `SecureBuffer` 零 `SIGSEGV` 及 22 公式参数化单测 100% 全绿；<br>② 模拟无 DART/VT-d/`iommu=pt` 或关闭 FileVault/BitLocker/LUKS 必在第 0 步弹 `LB-DMA-ERR-101..401` 退出；<br>③ `sqlite3` / Hex 盲检双 `.store` 零业务明文，冷启零 CloudKit 崩溃。 |
| **Phase 2**<br>E2EE IM、1v1 单向子链、临时无痕聊天、跨端免专利语音、离线 STT 与 `lbw` CLI | **独立 Packages（2 个）**：<br>• L1：`LunarBreezeMediaVoice`<br>• L3：`LunarBreezeMessaging`<br>**Xcode Targets（2 个）**：<br>• `LunarBreezeCLI`（签名 Helper）<br>• `LunarBreezeNotificationService`（iOS NSE 只读 `peek` 扩展，硬禁挂 SwiftData） | 1. Sealed Sender 全字段签名 + `256B` 填充、1v1 `SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID` 子链棘轮、`rotation_required` 脏纪元写屏障 + `409` CAS、`SecureZstd` 合并转发，以及**独立临时无痕聊天（结束或闲置 `24h` 连根抹除）**；<br>2. 分层渲染（临时会话/凭据卡强制 `RasterizeAndZeroizeTextView` `< 0.5ms` 即焚；持久会话 `SecureCoreTextSurfaceView` 无 `String` 堆驻留 + `30s` 自清剪贴板）；<br>3. 内存环形 `AAC-LC 256kbps` 语音条 + `LocalVoiceTranscriber` 纯离线 STT + **SFrame 默认 `forcedRandomTwoRelay`（单机自动回退）+ Apple `AAC-ELD 320kbps` / 跨端混编免专利 `.opus48kFallback510k` 自动重协商**；<br>4. **macOS & Linux 同核 `lbw` CLI**（L0+L1 同源编译、`connEpochNonce` `<300ms` 接管、`~/Downloads` 世代号复核四道护栏）。 | ① **亮屏/锁屏 RAM Dump 盲检**：显示期 ARC 堆 **0 条明文 `String`/`Data`**，双端并发 1v1 发信 0 `Chain Fork`；结束临时会话 `< 5ms` 全清零且 CloudKit `0` 行入库；<br>② 通话抓包 **0 个直连 IP 出站**，Apple ↔ Linux 混编自动协商 `.opus48kFallback510k` 清晰互通；<br>③ GUI + `lbw` 双活接管 0 次 `BUSY` 与 0 次 `403` 序号死锁。 |
| **Phase 3**<br>工作台、审批、考勤、日程与 `X-LB-Capability` `[L3 E2EE]` 云盘热集/PR | **独立 Packages（5 个）**：<br>• L3：`LunarBreezeWorkspace`<br>• L3：`LunarBreezeApproval`<br>• L3：`LunarBreezeAttendance`<br>• L3：`LunarBreezeCalendar`<br>• L3：`LunarBreezeDrive` | 1. 工作台态势、公告通知与 `⌘K` 双路联邦搜索；<br>2. 16 层条件审批设计器、逐单批量审批、间距归 1 重编号加签、`maxHops=5` 判环委托与内存签批 PDF（`CGDataProvider`）；<br>3. `CoreLocation` 围栏打卡（含 `dayCutoffHour`）、分槽位补卡审核与周期展开排他锁日程；<br>4. **全 `[L3 E2EE]` 三层云盘**（全数据面 `X-LB-Capability` 流票据、桌面 `<= 2GiB/30min` 双向 `O_NOFOLLOW + statfs` 同加密卷热集检出、`SecureBuffer` 四类办公文档与 `zip/tar.gz` 三路合并［`.7z` `<= 4MiB` 流式读头判冲转整版 PR］、历史 Base/候选块拉取与手机端纯内存 PR 三模裁决、静态版本 `#fileKey` 分享）。 | ① 多人并发改 `.xlsx` / `.pptx` 无冲突 100% 静默合入，有冲突自动转 PR 且手机端拉取 Base/Candidate 秒批合入（`29B` 物理块 AAD 整版采纳 100% 零重传验签通过）；<br>② 软链指向外置 FAT32 U 盘检出 100% 被 `statfs` 拦截；关闭编辑器同步 `30min` 自动收拢销毁明文，退登/`401` 毫秒级 `unlink`。 |
| **Phase 4**<br>跨端原生多维表格、块级 Wiki、CRM `5-Pro` 与企业设置 | **独立 Packages（4 个）**：<br>• L3：`LunarBreezeBitable`<br>• L3：`LunarBreezeWiki`<br>• L3：`LunarBreezeCRM`<br>• L3：`LunarBreezeSettings` | 1. 冻结首列双向虚拟网格、14 字段含多选 `USER`、6 大视图、`18` 位 `HALF_UP` AST 预览 + `CellRecalcDeltaBatch` 增量消费与 Excel 互通；<br>2. `WikiBlock` 编辑器、`Int64` 乐观锁 + `WikiBlock.id` 块级合并、`releaseHeartbeat` 与 `WIKI_MEDIA` 实时 ACL 流票据；<br>3. CRM `DataScope` + `HMAC-SHA384` 脱敏防撞单；设置 `SecureKeyedBufferBatch`、密文冷备直存/导入与异机双签换锚。 | ① macOS `1440×900` 与 iOS `390×844` XCTest UI 零横向溢出、零裁切；<br>② 120Hz 滚动大表与长文档无主线程掉帧；<br>③ 跨部门调岗员工无法继续访问旧 `#fileKey` 新版文件与私有 `WIKI_MEDIA`。 |
| **Phase 5**<br>跨端壳仓 `LunarBreezeShells`（Win/Linux GUI + Android + 公开表单） | *(按需建第 5 顶层仓 `/Xcode/LunarBreezeShells`)* | 1. `DesktopShell`（Tauri v2 + Rust `aws-lc-rs` + `cosmic-text` + `BigInt` JSON + 消费 `CellRecalcDeltaBatch` + `.opus48kFallback510k`）：产出 Win 与 Linux 包（`LB-DMA-ERR-201/202/301..303` 双门禁）；<br>2. `AndroidShell`（Kotlin + JNI `aws-lc` + StrongBox + `FLAG_SECURE` + `LB-DMA-ERR-401` + 消费 `CellRecalcDeltaBatch` + `.opus48kFallback510k`）。 | ① 全 7 端扫码两阶段 ACK 配对实时互通 PQ-Hybrid 消息、语音转写、多维表与 `.lbvault` 文件；<br>② 关停 IOMMU 或关闭 BitLocker/LUKS 100% 触发精确错误码阻断；<br>③ 单设备吊销即时置位脏纪元写屏障并断流。 |

---

## 2. Xcode 客户端工程（`3B` 企业直发非沙盒公证）准入变更核对单

1. **`LunarBreezeWork.xcodeproj/project.xcproj` 构建设置**：
   - 全 Target 升级 `SWIFT_VERSION = "6.0"`；Phase 1~3 构建门禁聚焦 `macosx` + `iphoneos / iphonesimulator`；
   - macOS 企业直发设定 **`ENABLE_APP_SANDBOX[sdk=macosx*] = "NO"`**，保持 **`ENABLE_HARDENED_RUNTIME = "YES"`**（**严禁开启任何 DYLD 注入、关闭 Library Validation 或 JIT 豁免**），配合 Developer ID Application 签名、Apple Notarization 公证与嵌入式 Provisioning Profile 分发；
   - 按 SDK 条件绑定独立权限文件：**`CODE_SIGN_ENTITLEMENTS[sdk=macosx*] = "LunarBreezeWork/LunarBreezeWork-macOS.entitlements"`**、**`CODE_SIGN_ENTITLEMENTS[sdk=iphoneos*] = "LunarBreezeWork/LunarBreezeWork-iOS.entitlements"`**（及 `iphonesimulator*` / `xros*`），并在 `"kind": "folder"` `membership-exceptions.exclusions` 中排除全部 `*.entitlements` 防止打入普通资源包（`lbw` CLI 安装至 `/usr/local/bin/lbw` 时强制使用符号链接 `symlink` 指向 `Contents/Helpers/LunarBreezeCLI.app/Contents/MacOS/lbw` 以保留嵌入式 Profile）。
2. **双端拆分 `LunarBreezeWork-{macOS,iOS}.entitlements`**（严禁在同一文件混写互斥受限 APNs 键防 `amfid` `SIGKILL`）：
   - macOS 专属 `com.apple.developer.aps-environment`，iOS/visionOS 专属 `aps-environment`；
   - 双端共有：`com.apple.developer.icloud-container-identifiers = ["iCloud.<ORG_IDENTIFIER>.LunarBreezeWork"]`、`com.apple.developer.icloud-services = ["CloudKit"]`（不声明多余 `"CloudDocuments"`）
   - `com.apple.security.application-groups = ["group.<ORG_IDENTIFIER>.LunarBreezeWork"]`
   - `keychain-access-groups = ["$(AppIdentifierPrefix)<ORG_IDENTIFIER>.LunarBreezeWork"]`
   - `com.apple.developer.associated-domains = ["webcredentials:<最终企业域名>"]`
   - *(iOS 端自动受系统内核沙盒隔离；macOS 端关闭 `com.apple.security.app-sandbox` 以合法管理同加密卷 `~/LunarBreezeDrive/` 热集)*
3. **`LunarBreezeWork/Info.plist`**：
   - `CFBundleDisplayName = 月兔办公` 及相机、相册、定位、麦克风、本地离线语音识别权限说明；严禁添加 `NSAllowsArbitraryLoads`。

---

## 3. 客户端 v2 长远演进预留（Future Roadmap · 首版 v1 不开发）

1. **纯内存加密虚拟挂载盘（`FileProvider` / `FUSE`）**：在 v1 桌面按需常驻目录 `~/LunarBreezeDrive/` 稳定验证后，v2 可选升级为操作系统虚拟文件系统扩展，实现外部 Office 直读直写虚拟挂载点、合盖锁屏瞬间自动卸载零磁盘明文。
2. **`.lbvault` `Keyed-FastCDC` 变长内容定义块增量去重**：针对 `100MB+` 超大 `.pptx` / 归档包微调场景，v2 引入基于空间密钥盲化的变长分块增量上传与引用计数回收，将大文件二次同步上行流量压降至 MB 级差异块。
