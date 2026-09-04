## Why

当前 skill 经过多轮未经验证的迭代，已积累三类系统性问题，影响生产可用性：

1. **大 diff 上下文超限风险高且无明确兜底**：Phase 0 仅以 10000 行作为单一阈值，对 token 密集语言（Java/Kotlin/C#）严重低估；"按文件拆分"只在文档中提及但 Phase 2 的 agent 仍 Read 单一 `diff-code-only.txt`；Phase 3 输出截断降级和 Phase 5 报告组装均无最终上限保护，主 agent 自身也承担 7 个 subagent 编排 + impact 分析 + Phase 4 验证的多重压力。
2. **误报抑制只在文档层面，缺乏可执行流程**：`_shared-rules.md` 的 5 条强制验证规则没有具体可执行的"先做什么后做什么"步骤；Scope-Aware 完全交给 agent 自行判断文件路径，多 agent 共识匹配半径硬编码 ±5 行在低端模型上不够稳定；缺少报告生成前的自检质量门。
3. **通用性、流程一致性缺陷**：bug-patterns.md 仅覆盖前端 React/Vue + 后端 Node/Java/Python/Go，C/C++/Rust/Kotlin/Swift/.NET 缺位；monorepo 中 sub-package 的 CLAUDE.md 不会被读取；LSP 探测取首个文件易误判；evals.json 多个用例的 agent 数量期望与当前 SKILL.md 不一致（impact-analyzer 已剥离为主 agent 直跑后未同步）；`context.md` 的写入时序在 Phase 0/1/2 间被多处描述但顺序不清。

核心目标是让 skill **通用、低误报、能在大 diff 下稳健完成**，本次提案围绕这三条主线，对工作流、agent 规则、参考资料做体系化加固，**不引入新的评估机制**，但同步修正 evals.json 中过期的断言以保持文档一致性。

## What Changes

### 1. 大 diff 鲁棒性

- **Token 预算化**：Phase 0 引入显式 token 预算估算（基于 `git diff --numstat` 的字节数 × 经验系数，区分代码语言），生成 `diff-budget.md` 元数据，决定后续策略（normal / chunked / per-file），取代单一的 10000 行阈值
- **Diff 分片机制**：当超出预算时，按文件分组生成 `diff-chunks/chunk-NNN.txt`（每片不超过预设上限），并在 `diff-index.md` 中记录文件→分片的映射；Phase 2 agent 改为按 chunk 迭代审查、合并结果
- **主 agent 减压**：将 Phase 4 控制流验证中"必须追踪调用链"的逐 issue 重读 diff 改为只读 `diff-index.md` + 必要时定向 `Read filePath:lines` 局部读，避免主 agent 重复加载完整 diff
- **报告输出截断保护**：Phase 5 在拼装报告前对每条 issue 描述/证据做软上限（如证据片段 ≤ 30 行、单 issue 总长 ≤ 80 行），并在 issue 总数 > 50 时启用"折叠 Low Confidence 组"模式；超大场景下报告生成前先写一个最小可读骨架到磁盘，再增量追加
- **截断恢复终止条件**：Phase 3 输出收集的三级降级链增加显式终止条件（如最多 2 次重试 + 1 次 session_id 续问），失败后改写为"Issues 摘要表+原始 task_id 引用"，避免无限恢复

### 2. 低误报与质量门

- **强制验证规则可执行化**：将 `_shared-rules.md` 的 5 条规则改写为 "决策树 + 操作步骤"格式，每条规则给出 agent 必须执行的工具调用顺序（如规则 1 要求显式调用 Grep/LSP 查找调用方再下结论）
- **Scope 预标注**：Phase 0 在 `diff-index.md` 中为每个 Tier 5 文件预标注 `scope`（request_handler / startup / scheduled / test / library / unknown），基于路径模式 + 函数签名启发式判断；bug-detector 直接读取 scope 而非自行猜测
- **共识匹配半径动态化**：Phase 4 多 agent 共识合并的 ±5 行硬编码改为按 issue 严重级别和文件长度动态计算（短文件放宽，长文件收紧），避免低端模型行号偏差导致同问题列两次
- **自检质量门 Phase 4.5**：Phase 4 后、Phase 5 前增加自检步骤，校验：每个 Critical 是否有具体修复建议、是否存在重复 issue（标题或证据高度相似）、issue 行号是否实际落在 diff 行范围内、引用文件路径是否真实存在；不通过则降级或剔除

### 3. 通用性与一致性

- **bug-patterns.md 扩展**：补充 C/C++（buffer overflow、UAF）、Rust（unwrap/Mutex 死锁）、Kotlin（!! 强解 null、coroutine 泄漏）、Swift（force unwrap、retain cycle）、.NET/C#（async void、IDisposable）的最常见 patterns，每语言至少 3 个
- **Monorepo 感知**：Phase 1 项目上下文探测改为"沿变更文件路径向上查找最近的 CLAUDE.md / package.json / pom.xml"，每个变更子模块独立记录其规范，写入 `context.md` 的"子模块规范"段
- **多语言 LSP 探测**：Phase 0 步骤 13 LSP 探测改为按变更文件主导语言选择代表性文件（如 Tier 5 中按扩展名统计出现最多的语言），而非取首个文件
- **流程一致性修复**：
    - 修正 `evals.json` 中 id 11/13/14/15 的 agent 数量断言（与剥离后的"7 subagent + 主 agent 直跑 impact"模型对齐）
    - 明确 `context.md` 的写入顺序：Phase 0 创建空骨架 → Phase 0 末尾追加 IMPACT_TOOL/CHANGE_TYPE/scope summary → Phase 1 追加项目架构与 CLAUDE.md 摘要
    - FAST_MODE 的 3-agent 集合从 `change-summarizer + bug-detector + logic-simulator` 调整为 `change-summarizer + bug-detector + error-handling-auditor`（移除最贵的 logic-simulator，保留两个最高频问题源 agent；小 diff 用 dry-run 性价比低）

### 不变更

- 报告输出格式与 section 顺序保持向后兼容（仅新增"自检"页脚和折叠选项）
- 对外 CLI 参数（`<source> <target> [prd-file]`）不变
- impact-analyzer 由主 agent 直跑的现状保持

## Capabilities

### New Capabilities

- `large-diff-resilience`: token 预算估算、diff 分片机制、主 agent 减压策略、报告输出截断保护、Phase 3 截断恢复终止条件
- `false-positive-suppression`: 强制验证规则的可执行化（决策树+工具步骤）、Scope 预标注、Phase 4.5 自检质量门、共识匹配半径动态化
- `language-and-monorepo-coverage`: bug-patterns.md 多语言扩展、Monorepo 上下文沿路径向上查找、多语言 LSP 探测策略

### Modified Capabilities

（本仓库 `openspec/specs/` 当前无任何已存在的 spec，所有能力均以 New Capabilities 形式新建。流程相关变更（FAST_MODE 3-agent 调整、context.md 写入时序、evals.json 断言修正）均归入上述 3 个 capability 的相应 spec 中描述。）

## Impact

- **SKILL.md**：Phase 0 新增 token 预算估算 + scope 预标注 + chunked 模式分支；Phase 1 新增 monorepo 沿路径查找；Phase 2 新增 chunked 迭代消费；Phase 3 新增显式终止条件；Phase 4 共识半径动态化；新增 Phase 4.5 自检；Phase 5 新增报告截断保护和最小骨架增量写入；FAST_MODE agent 集合调整
- **agents/_shared-rules.md**：5 条强制验证规则改写为决策树 + 工具调用步骤格式
- **agents/bug-detector.md**：scope 字段从 `diff-index.md` 直读而非自行判断；scope→severity 表保留
- **references/bug-patterns.md**：新增 C/C++/Rust/Kotlin/Swift/.NET 段落（每段 3+ patterns）
- **references/report-template.md**：新增"自检结果"小节占位、新增超大 issue 数量时的折叠样式说明
- **references/error-handling.md**：补充 Phase 3 终止条件、Phase 4.5 自检失败的处理
- **evals/evals.json**：修正 id 11/13/14/15 的 agent 数量断言，使其与"7 subagent + 主 agent 直跑 impact"现状一致；不新增评估用例
- **无 breaking change**：所有改动向后兼容，现有 CLI 和报告结构稳定
