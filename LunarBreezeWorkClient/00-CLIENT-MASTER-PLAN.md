# LunarBreezeWork · 客户端产品重新设计总纲（Client Master Plan）

> **文档角色**：客户端全平台最高层架构总纲、客户端决策决议（Client ADR）与讨论看板。  
> **客户端规划目录**：`<PLAN_REPO_ROOT>/LunarBreezeWorkClient/`  
> **服务端规划目录**：`../LunarBreezeWorkServer/`（服务端 Hummingbird 2 + SQLKit、41 表零图谱 Schema、双机锚点 L4 网关、17 个单一职责 Server Packages 与机密计算部署已彻底分离至此）  
> **独立导出接口目录**：`../LunarBreezeWorkInterfaces/`（单独导出的全套 Package 接口与前后端通信契约副本）  
> **客户端代码工程位置**：`<WORKSPACE_ROOT>/LunarBreezeWork/`（**永久严禁存放任何文档，禁止污染工程文件夹**；规划期保持 **100% 只读零改动**）  
> **风格标杆**：对标 `<WORKSPACE_ROOT>/MathAtlas` 工程规范与 **Apple 官方教学级 Swift 模块化风格**

---

## 1. 客户端核心定位与五大架构铁律

1. **全平台 7 端客户端矩阵覆盖**：
   - **Apple 原生族（Xcode Multiplatform）**：macOS / iOS / iPadOS（含待拍板 visionOS）+ 同核签名伴侣 **`macOS CLI (lbw)`**；
   - **跨平台桌面族**：**Windows GUI** + **Linux GUI**（`DesktopShell` · Tauri v2 + Rust `aws-lc-rs` 硬件加速，Linux 输出 `.deb` / `.rpm` / `.AppImage`）+ 同构 **`Linux CLI (lbw)`**（原生 Swift 6 编译）；
   - **移动跨平台族**：**Android** 原生壳（`AndroidShell` · JNI `aws-lc` + StrongBox，深度适配 Galaxy S26 Ultra `1440×3120` QHD+ 安全区与暗阶）；
   - **免安装应急页**：仅限外部受控公开收集表单 `/form/:id`（Wasm SIMD `ML-KEM-1024` + `WebCrypto`）。
2. **端侧后量子加密与应用独占保险箱（PQ-Hybrid & App-Bound Vault）**：端侧全量采用 **`X25519 + ML-KEM-1024 + HKDF-SHA384`** 与芯片硬件电路 **`AES-256-GCM`**；本地数据库记录、`.lbvault` 文件缓存与录音缓冲 100% 密文落盘，**仅经正版签名与本机硬件安全芯片（SEP / TPM 2.0 / StrongBox）鉴权的客户端可在内存中实时解密打开**。
3. **启动第 0 步硬件反 DMA 强制阻断门禁 + 内存零明文常驻**：启动第 0 步（早于解封密钥、挂载数据库与联网）强制校验 **Apple DART / Intel VT-d / AMD-Vi / ARM SMMU**，**不支持或处于 `iommu=pt` 旁路时直接按 `LB-DMA-ERR-*` 报错退出，绝不降级放行**；运行态采用非视口全密文常驻、`~Copyable SecureBuffer`（`mlock` 禁 Swap/Dump）、OpenSSH `16KB` 护盾页、显示期 **`< 0.5ms` 光栅化即焚**、防回读窗口表面与合盖/锁屏 **`< 5ms` 全清零**。
4. **GUI 与 CLI 同核同权 + 全端本地离线语音转文字**：`lbw` 终端客户端采用 Ollama 风零框线流式 REPL，与 GUI 共享加密内核、钥匙串、CloudKit 密文聊天库（macOS）及全端 100% 离线 `LocalVoiceTranscriber`（严禁云端 ASR）；文件经显式指令确认后流式解密落盘至 `~/Downloads`。
5. **20 个纯粹单一职责独立文件夹 Local Swift Packages + 人工审批新建铁律**：彻底消除复合缝合包，所有客户端与共享核心模块各自建立独立 Package 文件夹，包内一功能一文件，跨包通过 `./packages/<PackageName>/` 显式接口契约通信；**凡需新建 Swift Package 或 Xcode Target，必须先向操作者申请，由操作者在 Xcode 中手动新建**。

---

## 2. 客户端规划专册导航索引（`00` ~ `07` + `packages/`）

| 编号 | 文件名 | 核心涵盖内容 |
| :--- | :--- | :--- |
| **00** | `00-CLIENT-MASTER-PLAN.md` | 本文件：7 端矩阵、白版 Xcode 工程体检、客户端 ADR 决议与待拍板议题 |
| **01** | `01-CLIENT-CRYPTO-VAULT-AND-DMA-SPEC.md` | 端侧 PQ-Hybrid、安全芯片门禁、**启动第 0 步反 DMA 门禁（`LB-DMA-ERR-*`）**、内存密文常驻、光栅化即焚、端侧 `.lbvault` 与 24 词冷恢复 |
| **02** | `02-CLIENT-LOCAL-STORAGE-SPEC.md` | Apple `SwiftData` 互斥双容器全字段密文化、`mlock` 内存全文索引、Linux/Win/Android 本地密文 SQLite 与端侧 E2EE 契约 |
| **03** | `03-CLIENT-UIUX-AND-MULTIPLATFORM-SPEC.md` | Liquid Glass 审美铁律、DMA 阻断页、光栅化即焚气泡与防截屏表面、多维表/Wiki 深水区、`DesktopShell`（Win + Linux GUI）与 Android 壳 |
| **04** | `04-CLIENT-CLI-AND-VOICE-STT-SPEC.md` | 同核 Ollama 风终端客户端（`lbw` · macOS + Linux）、GUI+CLI 双活协调器、全端本地离线 STT 与 `~/Downloads` 四道落盘护栏 |
| **05** | `05-CLIENT-MODULAR-PACKAGES-AND-CODE-STYLE.md` | 20 个独立文件夹 Local Swift Packages 四层单向无环 DAG 拓扑、单功能单文件宪法、Xcode 向导统一参数、人工申请规程与 `MathAtlas` 编码规范 |
| **06** | `06-CLIENT-ROADMAP-AND-VERIFICATION.md` | 客户端五阶段里程碑、20 个 Package 分批申请表、白版 Xcode 准入变更清单与客户端专属红队验收门禁 |
| **07** | `07-CLIENT-PACKAGE-INTERFACE-INDEX.md` | 本目录 `./packages/` 下全部 **20 个独立 Package 文件夹（75 份分模块接口契约 `.md` 文件）** 总导航地图 |

---

## 3. 白版 Xcode 工程实测基线体检（只读采集，零修改）

已只读核验 `<WORKSPACE_ROOT>/LunarBreezeWork` 白版工程：

| 配置项 | 实测现状 | 客户端架构策略 |
| :--- | :--- | :--- |
| **工程格式与物理零嵌套包拓扑** | `project.xcproj`（Xcode `27.2` JSON 格式，`"kind": "folder"` 目录同步） | 薄壳主 Target（独立 `.git`）挂载平级非 Git 容器 `../LunarBreezePackages/Shared/<3包>` 与 `../LunarBreezePackages/Client/<17包>`（**37 个全栈包各自拥有独立 `.git`，物理 100% 零 Git 嵌套**） |
| **Bundle ID / Team** | `<ORG_IDENTIFIER>.LunarBreezeWork` / `DEVELOPMENT_TEAM = <APPLE_TEAM_ID>` / `Automatic` | 支持 CloudKit、Data Protection Keychain、App Groups 与内嵌签名 `LunarBreezeCLI` Helper |
| **支持平台与版本** | `iphoneos`, `iphonesimulator`, `macosx`, `xros`, `xrsimulator`<br>iOS `27.2` / macOS `27.0` / visionOS `27.2`（`TARGETED_DEVICE_FAMILY = "1,2,7"`） | 跨平台条件编译统一使用 `#if os(macOS)` 与 `#if canImport(UIKit)`；本机实测原生支持 `CryptoKit.MLKEM1024` 与 `SecureEnclave.MLKEM1024.PrivateKey` |
| **Swift 并发模型** | 工具链 Swift `6.4.2`、`SWIFT_APPROACHABLE_CONCURRENCY = YES`<br>`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`<br>`SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES` | 主 App 与 L2/L3 UI 包（13 个包）开启 `@MainActor` 默认隔离；L0/L1 底座包（7 个包）保持默认 `nonisolated` / 独立 `actor`，保障 120Hz 零卡顿 |
| **Entitlements / Info.plist 缺口** | 缺 `network.client`、具体 CloudKit 容器 ID、`application-groups`、`keychain-access-groups`、`downloads.read-write`、`associated-domains` 及硬件权限文案 | 详见 `06-CLIENT-ROADMAP-AND-VERIFICATION.md` 第 2 节准入单，规划期保持不动 |

---

## 4. 客户端核心架构决策记录（Client ADR）

- **C-ADR-01（多设备统一后量子会话信封端侧处理）**：客户端统一按 `(conversationID, epoch, myDeviceID)` 解封 `1.65KB` 后量子信封，强校验成员子设备 `master_signature`，杜绝服务端注入幽灵设备。
- **C-ADR-02（SwiftData 互斥双独立 `ModelContainer` + 24 词冷恢复）**：`PersonalChatBackup`（CloudKit `.private`）与 `CompanyRuntimeCache`（本地 `.none` 按 `<tenantHash>_<userId>.store` 分文件）全字段 `encryptedPayload` 密文化、零跨库 `@Relationship`；macOS 强制 `kSecUseDataProtectionKeychain`，配套 24 词助记词零知识冷备。
- **C-ADR-03（TLS 主备双 SPKI Pinning + 端侧 `.lbvault` 纯内存管线）**：内置当前线上 + 离线冷备双 SPKI 哈希防续期变砖；媒体预览走 `CGImage` / `lbvault://` `AVAssetResourceLoaderDelegate` 纯内存解密，磁盘零明文临时文件。
- **C-ADR-04（同核 Ollama 风 `lbw` CLI + 全端本地离线 STT）**：通过 App Group / `$XDG_RUNTIME_DIR` 实现 GUI+CLI 双活零 SQLite `BUSY` 冲突；语音转写硬禁用云端 ASR；下载须经显式确认后按四道护栏落盘 `~/Downloads`。
- **C-ADR-05（20 个单一职责独立文件夹 Package + 人工新建申请制）**：L0(3) + L1(4) + L2(1) + L3(12) = 20 个零缝合独立包，其中 L0 三包（`LunarBreezeCrypto` / `LunarBreezeModels` / `LunarBreezeEngines`）与服务端 100% 同源共享。
- **C-ADR-06（启动第 0 步强制硬件反 DMA 门禁 + 光栅化即焚）**：不支持硬件 DMA 隔离直接报 `LB-DMA-ERR-*` 阻断退出；运行态落实 `~Copyable SecureBuffer`、`< 0.5ms` 光栅化即焚、防截屏合成表面与 `< 5ms` 睡眠/失焦全清零。
- **C-ADR-07（纯 Swift 6 洁净室吸收 Session 抗元数据侧信道与多设备并发边界）**：在不引入任何 GPL-3.0 代码、不引入公链/三跳洋葱路由、绝不降级 `ML-KEM-1024` 的红线下，客户端模块化合入 ① **Sealed Sender 盲发件人 + 协同元数据（`@提及`/表态）全面内收 + 内层设备防伪签名 + ISO/IEC 7816-4 `256B` 分桶填充 + `recallPreimage` 零知识撤回**；② **扫码配对 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 双端视觉核验**；③ **`2B` 加密密钥指示符（`ki`）+ 4 槽位随机诱饵补齐洗牌**（隐藏真实设备数并跳过 `99.998%` 无关 `ML-KEM-1024` 解封装）；④ **1v1 纪元内对称链棘轮（逐条 PFS）+ `1 - u^N` 统计掩蔽周期轮换**；⑤ **群组 `EpochKey` 严禁合并（`409` 并发重生成 + `ReadOnlyGrace` 只读宽限擦除）**；⑥ **档位 A 双轨纪元授权盲槽推送（预留长远 B+A 混合接口）+ iOS `NotificationServiceExtension` 30s 密钥自愈**。
- **C-ADR-08（39 独立 Git 物理零嵌套三目录、分层 `zstd` 压缩、广播级 `AAC-ELD 320kbps` 强制双中继与独立无痕临时聊天）**：
  1. **一包一独立 Git 零嵌套拓扑**：所有独立 Git 的 Package 统一归入普通非 Git 分类文件夹 `<WORKSPACE_ROOT>/LunarBreezePackages/{Shared(3),Client(17),Server(17)}/`（新建包必勾选 `Create Git repository on my Mac`），与 `LunarBreezeWork`、`LunarBreezeServer` 两个薄壳 `.xcodeproj` 仓构成 39 个互不嵌套的独立 `.git` 仓；
  2. **分层锁页无损压缩**：普通单条短聊天零压缩；合并转发包（`FORWARD_BUNDLE`）与云盘白名单源文件（`.log/.csv/.json/.txt/.wav/.bmp` 等）采用锁页 `SecureBuffer` `zstd` 压缩后再填充加密；
  3. **广播级语音与默认强制中继**：实时通话全站默认强制锁定 `forcedRandomTwoRelay`（随机双选节点 + 硬禁直连 IP 暴露），主力采用 **`AAC-ELD 48kHz` 最高码率（单声道 `192kbps` / 立体声 `320kbps`，戴耳机 Hi-Fi 直通 + 弱网 `N+(N-1)` 冗余）**，异步语音条采用 **`AAC-LC 48kHz 256kbps`**；
  4. **对标 GPT/Gemini 的独立临时无痕聊天**：普通持久聊天 **100% 不启用阅后即焚**（零历史误删风险）；临时聊天作为独立会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）运行，硬禁入 CloudKit、全局搜索、合并转发、置顶、转待办与导出下载，点击「结束临时聊天」或闲置满 `24h` 服务端与全端立即整会话连根物理抹除、侧边栏零残留。

---

## 5. 客户端待拍板议题

1. **光栅化即焚默认档位**：`CoreText` / `cosmic-text` `< 0.5ms` 光栅化即焚（复制走 30s 自动清空剪贴板按钮）是**全站所有聊天会话默认开启**，还是**普通持久会话支持划词 + 独立临时会话强制开启**？
2. **Apple 最低部署版本与 `visionOS` 取舍**：保持白版 `iOS/visionOS 27.2 + macOS 27.0` 还是裁剪 `visionOS (xros)`？
*(注：原第 3 题「客户端与服务端物理仓组织」已在 `C-ADR-08` 中拍板锁定为平级三目录零嵌套拓扑。)*
