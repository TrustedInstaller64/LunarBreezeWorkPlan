# `04-StructuredThreeWayMerge` · 纯内存四类办公文档零损坏三路合并与冲突提取契约

> **架构分层边界**：本契约隶属 `L0 LunarBreezeEngines`，**100% 纯内存纯函数实现（仅依赖 Swift 标准库与系统内置 `zlib` OOXML ZIP 解封，内部工作集硬上限 `< 20 MiB`，零第三方 C 库、零磁盘文件 I/O，不给 Linux 服务端增加任何外部依赖负担）**。压缩包（`.zip / .tar.gz` 锁页内存子路径重打包与 `.7z` `<= 4 MiB` 流式读头判冲转整版 PR）由客户端 L1 `LunarBreezeStorage` 承载。

## 对应未来源码文件（`Sources/LunarBreezeEngines/ThreeWayMerge/`）
- `TextDiff3Merger.swift` — `.md / .txt / .csv / .json` 行与段落块三路 Diff3 合并器
- `XLSXCellThreeWayMerger.swift` — `.xlsx` 多工作表 + 单元格坐标合并、`sharedStrings.xml` 重编排与整行/整列插入公式偏移检测器
- `DOCXParagraphThreeWayMerger.swift` — `.docx` 基于 `w14:paraId` 顶层段落与独立 `<w:tbl>` 表格节点的三路合并器
- `PPTXSlidePageThreeWayMerger.swift` — `.pptx` 基于 `ppt/slides/slideN.xml` 单页级增删改与 `presentation.xml` 页序三路合并器
- `StructuredDocumentMerger.swift` — 统一路由入口与 PR 红绿冲突项（`[DriveConflictItemDTO]`）合成器

## Swift 6 公开接口契约
```swift
public enum MergeTargetFormat: String, Codable, Sendable {
    case markdownOrPlainText
    case xlsxWorkbook
    case docxDocument
    case pptxPresentation
}

/// 非拷贝三路合并结果（全程零 CoW Data 堆副本，100% 通过亮屏 RAM Dump 零明文验收）。
public enum ThreeWayMergeOutcome: ~Copyable, Sendable {
    /// 三路修改位置完全正交无冲突：直接产出锁页 SecureBuffer 合并流，客户端无感加密升版。
    case cleanlyMerged(mergedBuffer: SecureBuffer, autoMergedSummary: String)
    /// 命中零损坏安全红线（同改同一单元格、Excel 增删行列公式偏移、PPT 同改同一页）：返回结构化冲突清单自动转 PR。
    case conflictsDetected(items: [DriveConflictItemDTO])
}

public enum DocumentMergeError: Error, Sendable, Equatable {
    case malformedOOXMLContainer(detail: String)
    case xmlEntityOrBombBlocked
    case memoryAllocationFailed
    case invalidCherryPickSelection(conflictID: String)
}

public protocol StructuredDocumentThreeWayMerging: Sendable {
    /// OOXML 容器按内部变更 XML Part 流式增量解包合并（未改动内嵌图片/媒体条目零解压直通拷贝，合并核内部额外锁页工作集增量 < 20 MiB）。
    func mergeThreeWay(
        format: MergeTargetFormat,
        baseBuffer: borrowing SecureBuffer,
        remoteMainBuffer: borrowing SecureBuffer,
        localModifiedBuffer: borrowing SecureBuffer
    ) throws(DocumentMergeError) -> ThreeWayMergeOutcome

    /// 管理人员在桌面端或手机端 PR 卡片上对全部 supportsInlinePick == true 的冲突项逐条勾选后，在锁页内存一键合成最终定稿字节流。
    func synthesizeResolvedDocument(
        format: MergeTargetFormat,
        baseBuffer: borrowing SecureBuffer,
        remoteMainBuffer: borrowing SecureBuffer,
        prCandidateBuffer: borrowing SecureBuffer,
        decisionsByConflictID: [String: Bool] // true = 采纳 PR 修改, false = 保留当前主版
    ) throws(DocumentMergeError) -> SecureBuffer
}
```

## 前置条件与安全不变量
1. **`.md` / 纯文本**：修改不同行或非紧邻段落块自动合并；同时修改同一行或紧邻边界重叠行必返回 `.conflictsDetected`（`supportsInlinePick = true`）。
2. **`.xlsx` 防算错账与跨 Part 索引一致性不变量**：修改不同 Sheet 或同 Sheet 不同坐标单元格自动合入；重建 `xl/sharedStrings.xml` 时**严格保留 Base 既有词条顺序为只追加前缀（Append-Only Prefix）**（保障未解压直通拷贝 Sheet 的 `t="s"` 下标 100% 不错位），并**主动剥离失效 `xl/calcChain.xml`、置 `<calcPr fullCalcOnLoad="1"/>`**；**凡两人同改同一单元格、任一方插入/删除整行整列导致公式引用坐标偏移、或并发修改同一图表/透视表/VBA 宏（`vbaProject.bin`）**，100% 返回 `.conflictsDetected` 转 PR。
3. **`.docx` 防样式错乱与新增关系重编号不变量**：修改不同 `w14:paraId` 顶层段落或不同独立表格自动合入（对后合入方新增的 `rId` 与 `word/media/*` 执行确定性重编号防撞号；缺失/重复 `w14:paraId` 保守降级转 PR）；同改同一段落、同一表格内单元格或并发修改 `styles.xml` / 页眉页脚母版必转 PR。
4. **`.pptx` 页级防跑版与 `slideN` 重编号不变量**：修改不同页幻灯片或各自新增幻灯片页自动对后合入方新增 `ppt/slides/slideN.xml`、`sldId` 与 `rId` 重编号并重排 `sldIdLst` 合入；**两人同时修改同一页幻灯片或 `slideMasters`** 时直接返回 `supportsInlinePick = false` 的页级冲突转 PR。
5. **流式 Part 增量合并与额外工作集 `< 20 MiB` 防炸弹不变量**：OOXML 解析禁用外部实体（XXE），仅解压 SHA-384 发生变化的 XML Part（未变更图片/媒体条目直接压缩态流式复制），单 XML Part 内存树上限硬锁定 `<= 16 MiB`（合并核内部额外锁页工作集增量 `< 20 MiB`，超大容器由上层同步器按内存配额阈值自动安全降级为模式 ② 整版 PR）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`baseBuffer / remoteMainBuffer / localModifiedBuffer` 及产出 `mergedBuffer` 全程驻留于 `SecureBuffer`，客户端完成 `.lbvault` 加密上传后立即执行 `zeroizeNow()`，普通 ARC 堆 0 字节文档明文。
- **离线单元测试注入边界**：`StructuredThreeWayMergeTests` 在 `SecureBuffer` 中构造含 50MB 内嵌媒体的 `.pptx / .xlsx / .docx / .md` 三元组夹具，断言 ① 正交修改合并耗时与内部额外锁页工作集增量 `< 20 MiB` 且未改 Sheet `sharedStrings` 索引零错位；② Excel 插入行偏移与 PPT 同页并发修改 100% 精准转入 `.conflictsDetected`。
