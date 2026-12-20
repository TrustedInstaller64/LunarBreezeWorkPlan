# 05 · 客户端 20 个独立文件夹 Swift Packages 拓扑与 Apple 官方教学编码规范

> **定稿依据**：严格落实操作者要求——**「所有 Package 分开建立文件夹，Package 内各个模块功能分开写文件，定义明确接口规范」**，对标 `<WORKSPACE_ROOT>/MathAtlas` 工程规范与 Apple 官方教学级 Swift 风格；**新建任何 Package / Target 必须先向操作者申请并由操作者在 Xcode 手动创建**。  
> **逐包详细契约位置**：本目录下 [`./packages/<PackageName>/`](./07-CLIENT-PACKAGE-INTERFACE-INDEX.md)（共 **20 个独立文件夹 · 78 份分模块接口契约**）。

---

## 1. 20 个纯粹单一职责独立文件夹 Local Swift Packages 与「单一顶层 Git 组件大仓（`6A`）」原则

全栈 37 个独立 `Package.swift` 统一收敛存放于**单一顶层 Git 组件大仓** `<WORKSPACE_ROOT>/LunarBreezePackages/` 下（**仅在 `LunarBreezePackages/` 顶层保留唯一 `.git`，子包内严禁保留或新建嵌套 `.git`**，从而在 100% 保留 37 个 `Package.swift` 编译器级循环依赖拦截的同时，实现跨包重构单 Commit 原子提交，与本规划总仓、`LunarBreezeWork`、`LunarBreezeServer` 构成 **4(+1) 顶层 Git 大仓**）：
- **L0 跨端同源共享层（3 个独立 `Package.swift`）**：`<WORKSPACE_ROOT>/LunarBreezePackages/Shared/<PackageName>/`
- **客户端专属层 L1~L3（17 个独立 `Package.swift`）**：`<WORKSPACE_ROOT>/LunarBreezePackages/Client/<PackageName>/`
1. **彻底消除双拼缝合包**：`Auth`、`Org`、`Settings`、`Workspace`、`Messaging`、`Approval`、`Bitable`、`Wiki`、`Drive`、`Attendance`、`Calendar`、`CRM` 全部各自独立成包；
2. **跨端最小按需复用**：L0 三包（`Crypto` / `Models` / `Engines`）同时供全客户端与服务端 100% 同源复用；L1 四包通过 `#if canImport(SwiftData)` / `SQLite3` + `AsyncHTTPClient` 供 Apple GUI、macOS `lbw` 与 Linux `lbw` 同核复用；薄壳主工程装配全部 20 个包；
3. **编译期并发防火墙与 DTO 归口**：L0/L1（7 个底层包）保持默认 `nonisolated`（**全栈跨网 `Codable` DTO 100% 集中于 L0 `LunarBreezeModels`**）；L2/L3（13 个 UI 包）开启 `.defaultIsolation(MainActor.self)` 且零跨网 `Codable` 定义；
4. **SwiftData 严格闭环封装**：全部 `@Model` 集中封装在 `LunarBreezeStorage` 内，严禁跨包 `@Relationship`，严禁对外暴露 `ModelContext`，iOS NSE 硬禁挂载。

---

## 2. 20 个独立 Package 四层单向无环拓扑（DAG）

> **铁律**：上层只能依赖下层，同层严禁横向 `import`（12 个 L3 业务包之间 **0 横向依赖**，跨模块跳转统一发送 `LunarBreezeModels.AppRoute` 由薄壳主工程分发）。

```mermaid
flowchart BT
    subgraph L0["L0 · 跨平台零 UI 共享核（3 包 · nonisolated · Client & Server 同源）"]
        P01["01. LunarBreezeCrypto"]
        P02["02. LunarBreezeModels"]
        P03["03. LunarBreezeEngines"]
        P02 --> P01
        P03 --> P02
    end

    subgraph L1["L1 · 客户端保险箱与无 UI 运行时（4 包 · nonisolated / actor）"]
        P04["04. LunarBreezeVault"]
        P05["05. LunarBreezeStorage"]
        P06["06. LunarBreezeNetworking"]
        P07["07. LunarBreezeMediaVoice"]
        P04 --> P01 & P02
        P05 --> P01 & P02 & P03 & P04
        P06 --> P01 & P02 & P04
        P07 --> P01 & P02 & P04
    end

    subgraph L2["L2 · Apple 原生视觉与安全渲染组件（1 包 · MainActor）"]
        P08["08. LunarBreezeDesignSystem"]
        P08 --> P01 & P02 & P07
    end

    subgraph L3["L3 · 12 个纯粹单一职责业务 Package（平级 0 横向依赖 · MainActor）"]
        P09["09. LunarBreezeAuth"]
        P10["10. LunarBreezeOrg"]
        P11["11. LunarBreezeSettings"]
        P12["12. LunarBreezeWorkspace"]
        P13["13. LunarBreezeMessaging"]
        P14["14. LunarBreezeApproval"]
        P15["15. LunarBreezeBitable"]
        P16["16. LunarBreezeWiki"]
        P17["17. LunarBreezeDrive"]
        P18["18. LunarBreezeAttendance"]
        P19["19. LunarBreezeCalendar"]
        P20["20. LunarBreezeCRM"]
        P09 & P10 & P11 & P12 & P13 & P14 & P15 & P16 & P17 & P18 & P19 & P20 --> P01 & P02 & P05 & P06 & P08
        P09 & P11 --> P04
        P13 & P16 & P17 --> P07
        P15 & P16 & P17 & P18 --> P03
    end

    App["LunarBreezeWork（薄壳主工程：第0步 DMA+FDE 双门禁 + 12 业务包路由装配）"] --> P09 & P10 & P11 & P12 & P13 & P14 & P15 & P16 & P17 & P18 & P19 & P20
    MCLI["LunarBreezeCLI（macOS/Linux 同核伴侣 lbw）"] --> P03 & P04 & P05 & P06 & P07
```

---

## 3. 20 个 Package 清单与 SwiftPM Manifest 统一规范

Xcode 向导（`File -> New -> Package...` -> `MultiPlatform`）统一配置：
- **Template**：**`Library`** | **Testing System**：**`Swift Testing`**
- **Where**：L0 三包位于 `<WORKSPACE_ROOT>/LunarBreezePackages/Shared/`；客户端 L1~L3 17 包位于 `<WORKSPACE_ROOT>/LunarBreezePackages/Client/`
- **Create Git repository on my Mac**：**❌ 不勾选（由 `LunarBreezePackages` 顶层唯一 `.git` 统一纳管，0 子 `.git` 嵌套）** | **Add to / Group**：**`LunarBreezeWork`**
- **Manifest 基线**：`// swift-tools-version: 6.4`、Apple 包 `platforms: [.macOS(.v27), .iOS(.v27)]`、全包开启 `.enableUpcomingFeature("MemberImportVisibility")`、L2/L3 13 个 UI 包开启 `.defaultIsolation(MainActor.self)`

| # | 独立文件夹名称 | 层级 | 默认并发隔离 | 首次申请/实施阶段 | 直接本地包依赖 |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 01 | `LunarBreezeCrypto` | L0 | `nonisolated` | 第 01~03 阶段 | 无（Linux 条件依赖 `swift-crypto`） |
| 02 | `LunarBreezeModels` | L0 | `nonisolated` | 第 04~05 阶段 | `Crypto` |
| 03 | `LunarBreezeEngines` | L0 | `nonisolated` | 第 06~07 阶段 | `Crypto`, `Models` |
| 04 | `LunarBreezeVault` | L1 | `nonisolated` | 第 14~15 阶段 | `Crypto`, `Models` |
| 05 | `LunarBreezeStorage` | L1 | `nonisolated` | 第 16~17 阶段 | `Crypto`, `Models`, `Engines`, `Vault` |
| 06 | `LunarBreezeNetworking` | L1 | `nonisolated` | 第 18 阶段 | `Crypto`, `Models`, `Vault`（Linux 条件依赖 `AsyncHTTPClient`） |
| 07 | `LunarBreezeMediaVoice` | L1 | `nonisolated` | 第 19 阶段 | `Crypto`, `Models`, `Vault` |
| 08 | `LunarBreezeDesignSystem` | L2 | `MainActor` | 第 20~21 阶段 | `Crypto`, `Models`, `MediaVoice` |
| 09 | `LunarBreezeAuth` | L3 | `MainActor` | 第 23 阶段 | `Crypto`, `Models`, `Vault`, `Storage`, `Networking`, `DesignSystem` |
| 10 | `LunarBreezeOrg` | L3 | `MainActor` | 第 25 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `DesignSystem` |
| 11 | `LunarBreezeSettings` | L3 | `MainActor` | 第 27 阶段 | `Crypto`, `Models`, `Vault`, `Storage`, `Networking`, `DesignSystem` |
| 12 | `LunarBreezeWorkspace` | L3 | `MainActor` | 第 48 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `DesignSystem` |
| 13 | `LunarBreezeMessaging` | L3 | `MainActor` | 第 29~30 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `MediaVoice`, `DesignSystem` |
| 14 | `LunarBreezeApproval` | L3 | `MainActor` | 第 44 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `DesignSystem` |
| 15 | `LunarBreezeBitable` | L3 | `MainActor` | 第 42 阶段 | `Crypto`, `Models`, `Engines`, `Storage`, `Networking`, `DesignSystem` |
| 16 | `LunarBreezeWiki` | L3 | `MainActor` | 第 36 阶段 | `Crypto`, `Models`, `Engines`, `Storage`, `Networking`, `MediaVoice`, `DesignSystem` |
| 17 | `LunarBreezeDrive` | L3 | `MainActor` | 第 33~34 阶段 | `Crypto`, `Models`, `Engines`, `Storage`, `Networking`, `MediaVoice`, `DesignSystem` |
| 18 | `LunarBreezeAttendance` | L3 | `MainActor` | 第 38 阶段 | `Crypto`, `Models`, `Engines`, `Storage`, `Networking`, `DesignSystem` |
| 19 | `LunarBreezeCalendar` | L3 | `MainActor` | 第 40 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `DesignSystem` |
| 20 | `LunarBreezeCRM` | L3 | `MainActor` | 第 46 阶段 | `Crypto`, `Models`, `Storage`, `Networking`, `DesignSystem` |

---

## 4. 人工审批新建规程与 Apple 官方教学编码宪法（对标 `MathAtlas`）

1. **新建申请三步铁律**：AI 严禁擅自在 `Xcode/LunarBreezeWork` 新建包或 Target -> 必先提交《新建 Package 申请单》 -> 操作者在 Xcode 手动新建 -> AI 只读核验后按契约分文件填码。
2. **包内子目录与一功能一文件**：L0/L1 设 `PublicInterfaces/` + 功能子文件夹；L3 统一设 `Public/`、`Stores/`、`Views/`、`Components/`；纯 ASCII 文件名与主类型 1:1 对应，单文件目标 `<= 300` 行（硬预警 `350` 行），非契约类型一律 `internal` / `private`。
3. **DocC 与状态流规范**：`// MARK: -` 标准段落；`public` 接口必写 `///` DocC 说明前置条件、清零责任与不变量；统一 `@MainActor @Observable final class` + `.environment(...)`，View 层严禁直触文件 I/O、网络或密码原语，全视图附内存数据 `#Preview`。
4. **测试隔离与原子提交**：自动化测试 100% 运行于独立 `/private/tmp/LunarBreezeTests/<uuid>/`、独立 `UserDefaults` suite、内存 Mock Keychain 与注入式 `EncryptedTransporting`；所有落盘遵循「`.part` 验签 -> 原子替换 -> 成功后才发布内存状态」；`./run_tests.sh` 硬校验退出码与非零用例数；全部维护与验收文档统一存放于规划工作区，**严禁污染 Xcode 工程文件夹**。
