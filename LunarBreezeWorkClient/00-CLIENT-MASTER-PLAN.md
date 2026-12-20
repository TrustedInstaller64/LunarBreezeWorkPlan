# LunarBreezeWork · 客户端产品重新设计总纲（Client Master Plan）

> **文档角色**：客户端全平台最高层架构总纲、客户端决策决议（Client ADR）与讨论看板。  
> **客户端规划目录**：`<PLAN_REPO_ROOT>/LunarBreezeWorkClient/`  
> **服务端规划目录**：`../LunarBreezeWorkServer/`（服务端 Hummingbird 2 + SQLKit、**43 表**零图谱 Schema、双机锚点 L4 网关、17 个单一职责 Server Packages 与机密计算部署已彻底分离至此）  
> **独立导出接口目录**：`../LunarBreezeWorkInterfaces/`（单独导出的全套 Package 接口与前后端通信契约副本）  
> **客户端代码工程位置**：`<WORKSPACE_ROOT>/LunarBreezeWork/`（**永久严禁存放任何文档，禁止污染工程文件夹**；规划期保持 **100% 只读零改动**）  
> **风格标杆**：对标 `<WORKSPACE_ROOT>/MathAtlas` 工程规范与 **Apple 官方教学级 Swift 模块化风格**

---

## 1. 客户端核心定位与五大架构铁律

1. **全平台 7 端客户端矩阵覆盖**：
   - **Apple 原生族（Xcode Multiplatform）**：macOS `27.0+`（企业直发非沙盒 `Hardened Runtime` + Developer ID 公证 + Provisioning Profile）/ iOS & iPadOS `27.2+`（Phase 1~3 构建门禁聚焦 `macOS + iOS/iPadOS + Linux`，源码保留 `#if canImport(UIKit)` 暂挂起 `visionOS` 专属空间 UI）+ 同核签名伴侣 **`macOS CLI (lbw)`**；
   - **跨平台桌面族**：**Windows GUI** + **Linux GUI**（`DesktopShell` · Tauri v2 + Rust `aws-lc-rs` 硬件加速，Linux 输出 `.deb` / `.rpm` / `.AppImage`）+ 同构 **`Linux CLI (lbw)`**（原生 Swift 6.4 编译，L1 四包通过 `#if canImport(SwiftData)` / `SQLite3` + `AsyncHTTPClient` 零 Apple 独占依赖编译）；
   - **移动跨平台族**：**Android** 原生壳（`AndroidShell` · JNI `aws-lc` + StrongBox，深度适配 Galaxy S26 Ultra `1440×3120` QHD+ 安全区与暗阶；多维表与 `DesktopShell` 统一消费服务端 `CellRecalcDeltaBatch` 权威增量回包）；
   - **免安装应急页**：仅限外部受控公开收集表单 `/form/:id`（Wasm SIMD `ML-KEM-1024` + `WebCrypto`，强制 `BigInt` 解析 `63-bit` HLC `Int64` 主键）。
2. **端侧后量子加密与应用独占保险箱（PQ-Hybrid & App-Bound Vault）**：端侧全量采用 **`X25519 + ML-KEM-1024 + HKDF-SHA384`** 与芯片硬件电路 **`AES-256-GCM`**；本地数据库记录、`.lbvault` 文件缓存与录音缓冲 100% 密文落盘，**仅经正版签名与本机硬件安全芯片（SEP / TPM 2.0 / StrongBox）鉴权的客户端可在内存中实时解密打开**。
3. **启动第 0 步「硬件反 DMA + 免提权 OS 全盘加密 FDE」双硬门禁 + 内存零明文常驻**：启动第 0 步（早于解封密钥、挂载数据库与联网）强制校验 **硬件 DMA 隔离（Apple DART 分级校验 / Win VT-d / Linux IOMMU）与免提权 OS 全盘加密（FileVault / BitLocker / LUKS）**，**未通过时直接按 `[LB-DMA-ERR-101/102/201/202/301/302/303/401]` 报错退出，绝不降级放行**；运行态采用非视口全密文常驻、`~Copyable SecureBuffer`（`Atomic<Int>` 读者计数 + `64B` Canary 掩码 Locked Slab Arena，禁 Swap/Dump）、`nonisolated Mutex` 托管 `16KB` 护盾页锁屏 **`< 5ms` 抢占式同步清零**；显示期分层渲染（独立临时会话与凭据卡 **100% 强制 `< 0.5ms` 光栅化即焚**，普通持久会话采用基于 `SecureBuffer` 无 `String` 堆驻留的 `CoreText` 防截屏表面 + `30s` 自清剪贴板）。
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
| **07** | `07-CLIENT-PACKAGE-INTERFACE-INDEX.md` | 本目录 `./packages/` 下全部 **20 个独立 Package 文件夹（78 份分模块接口契约 `.md` 文件）** 总导航地图 |

---

## 3. 白版 Xcode 工程实测基线体检（只读采集，零修改）

已只读核验 `<WORKSPACE_ROOT>/LunarBreezeWork` 白版工程：

| 配置项 | 实测现状 | 客户端架构策略 |
| :--- | :--- | :--- |
| **工程格式与四顶层大仓包拓扑** | `project.xcproj`（Xcode `27.2` JSON 格式，`"kind": "folder"` 目录同步） | 薄壳主 Target（独立 `.git`，`SWIFT_VERSION = 6.0`，macOS `ENABLE_APP_SANDBOX = NO` + `Hardened Runtime`）挂载平级单一顶层 `.git` 组件仓 `../LunarBreezePackages/Shared/<3包>` 与 `../LunarBreezePackages/Client/<17包>`（**37 个独立 `Package.swift` 编译级无环 DAG，收敛为单一 `LunarBreezePackages` Git 仓，0 子 `.git` 嵌套**） |
| **Bundle ID / Team** | `<ORG_IDENTIFIER>.LunarBreezeWork` / `DEVELOPMENT_TEAM = <APPLE_TEAM_ID>` / `Automatic` | 结合嵌入式 Provisioning Profile 支持非沙盒 Data Protection Keychain、CloudKit、App Groups、Passkeys 与内嵌签名 `LunarBreezeCLI` Helper |
| **支持平台与版本** | `iphoneos`, `iphonesimulator`, `macosx`（源码保留 `#if canImport(UIKit)` 兼容 `xros`）<br>iOS `27.2` / macOS `27.0` | Phase 1~3 构建验收门禁锁定 `macOS 27.0 + iOS/iPadOS 27.2 + Linux Swift 6.4`；本机实测原生支持 `CryptoKit.MLKEM1024` 与 `SecureEnclave.MLKEM1024.PrivateKey` |
| **Swift 并发模型** | 工具链 Swift `6.4.2`、`SWIFT_VERSION = 6.0`、`SWIFT_APPROACHABLE_CONCURRENCY = YES`<br>`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`<br>`SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES` | 主 App 与 L2/L3 UI 包（13 个包）开启 `@MainActor` 默认隔离，**全部跨网 `Codable` DTO 100% 归口 `nonisolated` L0 `LunarBreezeModels`**；L0/L1 底座包（7 个包）保持 `nonisolated` / `actor` |
| **Entitlements / Info.plist 现状** | `Info.plist` 已配齐 `月兔办公` 与全部 5 项硬件权限文案及 `remote-notification`；Entitlements 待填具体 CloudKit 容器、`application-groups`、`keychain-access-groups` 与 `associated-domains` | 详见 `06-CLIENT-ROADMAP-AND-VERIFICATION.md` 第 2 节 Phase 1 准入单 |

---

## 4. 客户端核心架构决策记录（Client ADR）

- **C-ADR-01（多设备统一后量子会话信封端侧处理 · *`myDeviceID` 寻址已由 `C-ADR-07` & `C-ADR-10` 升级替代*）**：客户端统一按 `(conversationID, epoch, 2B keyIndicator)` 解封 `1.65KB` 后量子信封，强校验成员子设备 `master_signature`（仅 `BOT_APPROVAL` 会话接受超管签发的 `SYSTEM_BOT_ONLY` 受限证书），杜绝服务端注入幽灵设备。
- **C-ADR-02（SwiftData 互斥双独立 `ModelContainer` + 24 词冷恢复）**：`PersonalChatBackup`（CloudKit `.private`）与 `CompanyRuntimeCache`（本地 `.none` 按 `<tenantHash>_<userId>.store` 分文件）全字段 `encryptedPayload` 密文化、零跨库 `@Relationship`；macOS 强制 `kSecUseDataProtectionKeychain`，配套 24 词助记词零知识冷备。
- **C-ADR-03（TLS 主备双 SPKI Pinning + 端侧 `.lbvault` 纯内存管线）**：内置当前线上 + 离线冷备双 SPKI 哈希防续期变砖；媒体预览走 `CGImage` / `lbvault://` `AVAssetResourceLoaderDelegate` 纯内存解密，磁盘零明文临时文件。
- **C-ADR-04（同核 Ollama 风 `lbw` CLI + 全端本地离线 STT）**：通过 App Group / `$XDG_RUNTIME_DIR` 实现 GUI+CLI 双活零 SQLite `BUSY` 冲突；语音转写硬禁用云端 ASR；下载须经显式确认后按四道护栏落盘 `~/Downloads`。
- **C-ADR-05（20 个单一职责独立文件夹 Package + 人工新建申请制）**：L0(3) + L1(4) + L2(1) + L3(12) = 20 个零缝合独立包，其中 L0 三包（`LunarBreezeCrypto` / `LunarBreezeModels` / `LunarBreezeEngines`）与服务端 100% 同源共享。
- **C-ADR-06（启动第 0 步强制硬件反 DMA 门禁 + 光栅化即焚）**：不支持硬件 DMA 隔离直接报 `LB-DMA-ERR-*` 阻断退出；运行态落实 `~Copyable SecureBuffer`、`< 0.5ms` 光栅化即焚、防截屏合成表面与 `< 5ms` 睡眠/失焦全清零。
- **C-ADR-07（纯 Swift 6 洁净室吸收 Session 抗元数据侧信道与多设备并发边界）**：在不引入任何 GPL-3.0 代码、不引入公链/三跳洋葱路由、绝不降级 `ML-KEM-1024` 的红线下，客户端模块化合入 ① **Sealed Sender 盲发件人 + 协同元数据（`@提及`/表态）全面内收 + 内层设备防伪签名 + ISO/IEC 7816-4 `256B` 分桶填充 + `recallPreimage` 零知识撤回**；② **扫码配对 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 双端视觉核验**；③ **`2B` 加密密钥指示符（`ki`）+ 4 槽位随机诱饵补齐洗牌**（隐藏真实设备数并跳过 `99.998%` 无关 `ML-KEM-1024` 解封装）；④ **1v1 纪元内对称链棘轮（逐条 PFS）+ `1 - u^N` 统计掩蔽周期轮换**；⑤ **群组 `EpochKey` 严禁合并（`409` 并发重生成 + `ReadOnlyGrace` 只读宽限擦除）**；⑥ **档位 A 双轨纪元授权盲槽推送（预留长远 B+A 混合接口）+ iOS `NotificationServiceExtension` 30s 密钥自愈**。
- **C-ADR-08（组件仓分类隔离、分层 `zstd` 压缩、广播级 `AAC-ELD 320kbps` 强制双中继与独立无痕临时聊天 · *原 39 独立 `.git` 条款已由 `C-ADR-12` 四顶层大仓收敛取代*）**：
  1. **三分类包目录与单一组件 Git 仓（见 `C-ADR-12`）**：全栈 37 个独立 `Package.swift` 统一归入单一顶层 Git 仓库 `<WORKSPACE_ROOT>/LunarBreezePackages/{Shared(3),Client(17),Server(17)}/`（子包内禁建嵌套 `.git`）；
  2. **分层锁页无损压缩**：普通单条短聊天零压缩；合并转发包（`FORWARD_BUNDLE`）与云盘白名单源文件（`.log/.csv/.json/.txt/.wav/.bmp` 等）采用锁页 `SecureBuffer` `zstd` 压缩后再填充加密；
  3. **广播级语音与默认强制中继**：实时通话全站默认强制锁定 `forcedRandomTwoRelay`（随机双选节点 + 硬禁直连 IP 暴露），主力采用 **`AAC-ELD 48kHz` 最高码率（单声道 `192kbps` / 立体声 `320kbps`，戴耳机 Hi-Fi 直通 + 弱网 `N+(N-1)` 冗余）**，异步语音条采用 **`AAC-LC 48kHz 256kbps`**；
  4. **对标 GPT/Gemini 的独立临时无痕聊天**：普通持久聊天 **100% 不启用阅后即焚**（零历史误删风险）；临时聊天作为独立会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）运行，硬禁入 CloudKit、全局搜索、合并转发、置顶、转待办与导出下载，点击「结束临时聊天」或闲置满 `24h` 服务端与全端立即整会话连根物理抹除、侧边栏零残留。
- **C-ADR-09（全云盘统一 `[L3 E2EE]`、桌面按需常驻本地同步盘、端侧五类文件三路合并与冲突 PR 三模裁决 · OnlyOffice 保留备选不执行）**：
  1. **全云盘真端到端加密大一统**：`PERSONAL / DEPT / SHARED` 统一升级为服务端 100% 零明文的 `[L3 E2EE]`（采用 `SpaceEpochKey` 封装每文件独立 `FileKey` 的两级懒轮换，成员调岗/离职免重传存量历史大文件），全三层云盘文件名检索统一迁入端侧 `ProtectedMemorySearchIndex`；原 OnlyOffice 在线协同方案归档标注为 `Reserved Option`（不参与实际项目执行）；
  2. **桌面受管热集工作树 + 移动端纯内存裁决（已由 `C-ADR-11` `3B` 强化）**：桌面端（macOS / Win / Linux GUI & `lbw`）在第 0 步确认全盘加密开启后，仅将活跃编辑热集（`<= 2GiB`，外部软件关闭同步后 `30min` 自动收拢回纯密文）经 `O_NOFOLLOW + statfs` 同加密卷校验检出至 `~/LunarBreezeDrive/`（写 `.metadata_never_index`、滤 `~$*`/`.~lock.*`、退登/`401` 毫秒级 `unlink` + Windows 启动第 0 步句柄锁补删队列）；移动端（iOS / iPadOS / Android）不建常驻明文盘，专注 `lbvault://` 内存预览与红绿冲突卡片秒批 PR；
  3. **五类文件零损坏三路合并与冲突转管理人员 PR**：点「同步」（或 `lbw /sync`）时，全程基于 `borrowing SecureBuffer` 的四类文档核（`LunarBreezeEngines`：`md` 行块、`xlsx` 单元格与公式偏移保护、`docx` `paraId` 段落、`pptx` 单页级，OOXML 按变更 Part 增量流式合并）与流式压缩包核（`LunarBreezeStorage`：`.zip/.tar.gz` 锁页纯内存子路径无冲突重打包；`.7z` 因固实字典内存尖峰仅在 `<= 4MiB` 锁页缓冲流式读头判冲转整版 PR，零重型 `CLzmaSDK` 编码器攻击面）在无冲突时静默合入同一文件，有冲突时经防越权 `ReviewerPicker` 选定管理人员提交 PR（`PERSONAL` 盘硬限本人裁决），支持三模裁决。
- **C-ADR-10（1v1 设备自生单向发送链、非对称单向增量 24 词冷备与双因子重绑 · *Supersedes C-ADR-01 `myDeviceID` 条款 & Upgrades C-ADR-02/07*）**：
  1. **每设备自生单向发送链（根除 `Chain Fork`）**：1v1 会话各授权设备在纪元首次发信前先发送禁撤回控制帧 `SEALED_SENDER_CHAIN_INIT`（`EpochKey` 加密 + 内层签名）广播 `32B SenderChainSeed` 与 `chainSalt`；后续消息外层携带动态盲化 `2B blindedChainID = Truncate16(HMAC-SHA384(EpochKey, "LB-CHAIN-ID" || chainSalt || ratchetChainIndex))`（外层不可跨消息聚类设备，接收端 `O(活跃设备 <= 16)` 确定性定位子链）；表态增量帧走免步进控制派生键；iOS NSE 仅执行只读 `peek` 解密预览，严禁推进持久化棘轮状态。
  2. **`ColdBackupHybridPublicKey (1600B)` 免助记词单向增量冷备**：24 词助记词确定性派生 `(MasterSigningKeyPair, ColdBackupHybridKeyPair, CloudKitBackupKey, PersonalDriveRootKey)`，初始化上传后立即擦除助记词与 `ColdBackupPriv`；各设备钥匙串与 `sys_user.cold_backup_kem_pub` 仅留只加密公钥 `ColdBackupHybridPublicKey`，在入新群或轮换云盘 `SpaceEpochKey` 时单向封装新纪元帧，凭 `WHERE key_backup_version = expected` 乐观锁 `CAS`（`409` 按帧头去重合并重试）静默追加至 `sys_user.encrypted_key_backup`。
  3. **双因子重绑与 `<= 8` 台设备上限**：全丢机恢复采用「管理员 `15min` 一次性恢复码 + 24 词 `MasterSigningPrivateKey` 挑战签名」双因子互锁重绑新 Passkey（无 24 词仅允许递增 `identity_generation` 触发全群身份变更黄牌重置）；单用户活跃设备硬上限锁死 **`8` 台（`K_max = 2`，`4` 或 `8` 洗牌槽位）**。
- **C-ADR-11（企业直发非沙盒公证、第 0 步反 DMA + 全盘加密双门禁、Slab 锁页池、抢占零化与渲染分层 · *Upgrades C-ADR-06/09*）**：
  1. **企业直发 `3B` 与双硬门禁**：macOS 设定 `ENABLE_APP_SANDBOX = NO` + 严格 `Hardened Runtime`（零 DYLD/Library Validation 豁免）+ Developer ID 公证 + 嵌入式 Provisioning Profile；第 0 步同时强验硬件反 DMA（Apple 分 `macOS` / `iOS真机静态DART` / `测试Target模拟器宏` 三级）与免提权 OS 全盘加密（FileVault / BitLocker `PKEY_Volume_BitLockerProtection` / LUKS），未开启直接报 `[LB-DMA-ERR-102/202/303]` 退出；桌面同步树锁定 `<= 2GiB / 30min` 同加密卷热集检出。
  2. **Slab 锁页池与 `< 5ms` 抢占零化**：`SecureBuffer` 引入 `Atomic<Int>` 活跃读者计数（归零才切 `PROT_NONE`，根除并发 `SIGSEGV`），`<= 256B` 小密钥集中于 `64B` Canary 掩码 **Locked Slab Arena**；`PrekeyShieldPage` 由 `nonisolated Mutex` 托管，锁屏/挂起绕过 Actor 邮箱 `< 5ms` 同步清零并递增零化世代号（流式写盘转正前必验世代号）；iOS NSE 硬禁挂载 SwiftData。
  3. **光栅化渲染分层定案**：独立临时无痕会话与高敏凭据卡片 **100% 强制 `< 0.5ms` 光栅化即焚**；普通持久办公会话采用**基于 `SecureBuffer` 无 `String` 堆驻留的 `CoreText` 视图 + 防截屏表面 + `30s` 自清剪贴板 + 锁屏 `< 5ms` 清零**（兼顾零明文堆与日常选词体验）。
- **C-ADR-12（四顶层大仓收敛、L0 线性非拷贝容器与全量 `X-LB-Capability` 流协议 · *Supersedes C-ADR-08 39-Git 条款*）**：
  1. **四(+1)顶层大仓与 L0 DTO 归口**：保留 37 个独立 `Package.swift` 编译级无环 DAG，收敛为 4 个顶层 Git 大仓（`Plan/` 规划总仓［含 `00-WORKSPACE-AGENTS-SSOT.md` 字节一致追踪外层根级 `AGENTS.md`］、单一 `.git` `LunarBreezePackages`、`LunarBreezeWork`、`LunarBreezeServer`；Phase 4 跨端壳按需建第 5 仓 `LunarBreezeShells`）；**全栈跨网 `Codable` DTO 100% 归口 `nonisolated` L0 `LunarBreezeModels`**（彻底免疫 SE-0466 `@MainActor` `Codable` 隔离报错）；L0 `LunarBreezeCrypto` 统一提供 `CompressedSecurePayload` 与 `SecureKeyedBufferBatch<Key>`。
  2. **`X-LB-Capability` 统一流鉴权与 `29B` 物理块 AAD**：彻底删除 `BlindedUploadAuthenticator` 与 `X-LB-Blind-*`，全数据面统一使用 `X-LB-Capability` Header 短期票据（IM 附件在 E2EE 密文内嵌根密钥派生的持久 `objectProofHMAC`）；`.lbvault` `29B` 块 AAD 解耦逻辑 `fileVersion`（绑定 `storageBlobUUID(16B) || plainChunkLen(4B) || chunkIndex(8B) || flags(1B)`）并在加密头内嵌 `<= 32KB` `ChunkOffsetTable`。
  3. **免专利音频协商与构建门禁**：Apple 原生端采用系统硬件 `AAC-ELD 320kbps / AAC-LC 256kbps`，**Linux/Win/Android 及混编多人房间自动协商采用免专利内置 `.opus48kFallback510k`（零 `libfdk-aac` 专利风险）**；多维表轻端直接消费服务端 `CellRecalcDeltaBatch`；Phase 1~3 构建验收门禁锁定 `macOS 27.0 + iOS/iPadOS 27.2 + Linux Swift 6.4`。
- **C-ADR-13（双盲严格规划审查 18 项深水区加固：`.lbvault` Meta 独立 Nonce、`48B` 盐化抗量子撤回承诺、`.7z` 读头判冲、`SecureBuffer` `mprotect` 边界锁与全栈 DTO 读写闭环）**：
  1. **`.lbvault` 头部独立 HKDF 与 `SecureBuffer` 页转换锁**：`encodeHeader` 锁定 `39B LBVaultHeader || UInt32BE(metaCipherAndTagLen) || MetaCiphertext || 16B MetaTag`，以独立 `"LBVE-META-V1"` 派生 `(32B metaKey, 12B metaNonce)` + `55B` Meta AAD（防与 `chunkIndex=0` Nonce Reuse）；`SecureBuffer` 由 `Synchronization.Mutex` 串行化 `0<->1` `mprotect` 系统调用边界，`SecureBufferCGDataProvider` 仅暴露 `getBytesAtPosition`（`getBytePointer = nil`）。
  2. **完整 `48B` 盐化撤回承诺、1v1 掩码序号与纪元子链种子拉取**：`recallPreimage` 与完整 `48B` `recallCommitmentSHA384` 采用双层域分离盐化（`192-bit` 抗 Grover 量子原像强度）；1v1 外层 `ratchet_chain_index` 采用 `HMAC-SHA384` 异或掩码反设备聚类，新增 `fetchEpochChainInitSlices` 消除新设备分页漏种子帧死锁。
  3. **会话双钥自举、`WIKI_MEDIA`/PR 密钥传递与 `.7z` 零固实重压**：L0 新增 `IssuedSessionBootstrapDTO`、`/api/auth/pairing/ack` 移归轨道二、`AppRoute` 新增 `.messagingDirectWithUser(targetUserID:)`；补齐第 43 表 `pr_encrypted_meta_blob`、`WIKI_MEDIA` `wikiMediaFileKey32B` 会话回传、内部分享消费换票及 6 大业务域读写协议；压缩包合并移除全部明文磁盘 `URL` 入参，限定仅 `.zip/.tar.gz` 锁页纯内存重打包、`.7z` 仅流式读头判冲转整版 PR；6 个底层包预登记免 GPL C/SystemLibrary Target。
- **C-ADR-14（16 路并行三阶工程与安全推演终审闭环：二进制偏移定长化、协议分名防遮蔽、轻量哈希配对 PoP、中文锁页 UTF-16 渲染与跨包可见性解耦）**：
  1. **二进制协议与跨栈零歧义**：`VaultMetaDescriptor` 采用定长 `totalChunks * 8B UInt64BE` 二进制序列化消除自指偏移死循环，数据块帧长统一为 `UInt32BE(chunkCipherAndTagLen)`（含 `16B Tag`），混合熵块按 `cipherLen < plainLen` 唯一推导 `perChunkCodec`，云盘分块免块内填充；`VaultLifecycleControlling` 显式分名 `withScopedUnshieldedVaultKey` / `withUnshieldedVaultKey` 根除 Swift 6.4 `CSRanking` 同名扩展遮蔽。
  2. **配对防偷拍 PoP、撤回种子跨 7 端移交与盲票捎带**：配对二维码收敛为 `~110B` 光通道哈希钉扎（`lbpair://v1?code=&th=`，兼容 CLI 终端打印）并将一次性配对公钥与长期设备公钥物理分离，`consume` 强验子设备 `senderSigningPrivateKey` Ed25519 PoP 签名防被动偷拍劫持；`KeychainItemKind` 新增 24 词派生的 `accountRecallMasterSeed` 随扫码归档跨 7 端移交；`SealedInnerMessageEnvelope` 捎带 `senderBlindPushTicket`，`CallSignalPayload` 补齐 `conversationID/mediaEpoch`，Linux `lbw` 预登记 Apache-2.0 `Cixheaacd` 解码 `AAC-LC`。
  3. **Darwin 中文零普通堆、双端 Entitlements 拆分与跨包编译闭环**：`CoreText` 排版改用锁页 UTF-16 + `CFStringCreateWithCharactersNoCopy(secureZeroizingCFAllocator)` 杜绝中文 UTF-8 静默退化普通 `malloc` 堆，`#elseif os(iOS) || os(visionOS)` 覆盖 Vision Pro，macOS 与 iOS 按 SDK 拆分互斥 APNs `.entitlements`；`ControlledFileExporting` 构造注入 `VaultLifecycleControlling` 解耦 `MemberImportVisibility` 并补齐 `exportBufferToDownloads`；桌面热集双向逐级 `O_NOFOLLOW` + `ftruncate(0)` 断硬链 + 墓碑自愈，以及 `CalendarEventDTO` / `AttendanceMonthlySummaryItemDTO` / `BitableFieldSchema` / `ConversationDTO` 全字段闭合。

---

## 5. 客户端架构议题拍板结清状态

1. **光栅化即焚默认档位（已由 `C-ADR-11` 拍板锁定）**：独立临时会话与高敏凭据卡片 **100% 强制 `< 0.5ms` 光栅化即焚**；普通持久会话采用基于 `SecureBuffer` 无 `String` 堆驻留的 `CoreText` 防截屏视图 + `30s` 自清剪贴板 + 锁屏 `< 5ms` 清零。
2. **Apple 最低部署版本与 `visionOS` 门禁（已由 `C-ADR-12` 拍板锁定）**：源码保留 `#if canImport(UIKit)` 跨端兼容宏，**Phase 1~3 编译与测试验收门禁聚焦 `macOS 27.0 + iOS/iPadOS 27.2 + Linux Swift 6.4`**（暂挂起 `visionOS` 专属空间 UI 包袱）。
3. **全栈物理 Git 拓扑与桌面同步沙盒（已由 `C-ADR-11` `3B` & `C-ADR-12` `6A` 拍板锁定）**：采用 `37` 个独立 `Package.swift` + `4(+1)` 顶层 Git 大仓；macOS 企业直发采用非沙盒 `Hardened Runtime` + Developer ID 公证 + 第 0 步反 DMA/FileVault 双硬门禁 + `<= 2GiB/30min` 同加密卷热集检出。
