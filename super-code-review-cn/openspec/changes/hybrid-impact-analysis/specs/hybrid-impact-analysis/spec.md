## ADDED Requirements

### Requirement: impact-analyzer 根据 IMPACT_TOOL 选择分析工具
`agents/impact-analyzer.md` SHALL 在分析开始前读取 `context.md` 中的 `IMPACT_TOOL` 字段，根据其值选择对应的影响分析工具。工具优先级：Code Graph MCP > LSP > Grep。

#### Scenario: IMPACT_TOOL=code-graph
- **WHEN** context.md 中 `IMPACT_TOOL=code-graph`
- **THEN** impact-analyzer 使用 code-review-graph MCP 工具执行影响分析

#### Scenario: IMPACT_TOOL=lsp
- **WHEN** context.md 中 `IMPACT_TOOL=lsp`
- **THEN** impact-analyzer 使用 `lsp_find_references` 执行影响分析

#### Scenario: IMPACT_TOOL=grep
- **WHEN** context.md 中 `IMPACT_TOOL=grep`
- **THEN** impact-analyzer 使用当前的 Grep/Glob 文本搜索方案（行为与升级前完全一致）

#### Scenario: context.md 中无 IMPACT_TOOL 字段
- **WHEN** context.md 中不存在 `IMPACT_TOOL` 字段（兼容旧版 skill）
- **THEN** impact-analyzer 默认使用 Grep 方案

### Requirement: Code Graph MCP 分析路径
当 `IMPACT_TOOL=code-graph` 时，impact-analyzer SHALL 使用 code-review-graph MCP 工具执行分析。

使用通用自然语言指令调用以下 MCP 工具（兼容 codemaker 的 `skill_mcp` 和 Claude Code 的直接工具调用）：

1. **Blast Radius 分析**（首选，一次获取完整影响图）：
   调用 code-review-graph MCP 的 `get_impact_radius_tool` 工具，参数：`changed_files`=变更文件路径列表、`max_depth`=3、`max_results`=50。
   返回值包含：`changed_nodes`（直接变更节点）、`impacted_nodes`（间接影响节点）、`impacted_files`（影响文件）、`edges`（连接关系）。

2. **精确调用链查询**（对关键变更符号补充查询）：
   调用 code-review-graph MCP 的 `query_graph_tool` 工具，参数：`pattern`="callers_of"、`target`=符号名称。
   获取精确的调用方列表（区分真实引用 vs 注释/字符串中的同名文本）。

3. **风险评分分析**（可选增强）：
   调用 code-review-graph MCP 的 `detect_changes_tool` 工具，参数：`changed_files`=变更文件路径列表、`max_depth`=3、`detail_level`="normal"。

#### Scenario: 使用 get_impact_radius_tool 获取 blast radius
- **WHEN** IMPACT_TOOL=code-graph
- **THEN** impact-analyzer 调用 `get_impact_radius_tool` 并解析返回的 `changed_nodes`、`impacted_nodes`、`impacted_files`、`edges`

#### Scenario: 对关键变更符号补充 callers_of 查询
- **WHEN** 变更符号涉及签名变更或破坏性变更
- **THEN** impact-analyzer 调用 `query_graph_tool(pattern="callers_of", target="符号名称")` 获取精确调用方列表

#### Scenario: get_impact_radius_tool 返回 changed_nodes 为空
- **WHEN** `get_impact_radius_tool` 返回的 `changed_nodes` 列表为空
- **THEN** 在输出中标注"⚠️ Code Graph 数据库可能未更新（changed_nodes 为空），已降级到 Grep 方案"，并使用 Grep 完成分析

### Requirement: LSP 分析路径
当 `IMPACT_TOOL=lsp` 时，impact-analyzer SHALL 对每个变更公共符号使用 `lsp_find_references` 查找引用。

分析流程：
1. 从 diff 中提取每个变更公共符号的文件路径、行号和字符偏移
2. 对每个符号调用 `lsp_find_references(filePath, line, character)`
3. 过滤结果：排除 diff 中已包含的文件、排除构建产物目录
4. 汇总所有引用位置，按文件分组

#### Scenario: lsp_find_references 返回引用
- **WHEN** 对变更符号调用 `lsp_find_references` 返回 ≥1 个引用位置
- **THEN** 将引用位置按文件分组，排除 diff 已包含文件和构建产物目录，纳入影响评估

#### Scenario: lsp_find_references 在 subagent 中调用失败
- **WHEN** impact-analyzer subagent 中 `lsp_find_references` 调用返回错误
- **THEN** 在输出中标注"⚠️ LSP 引用查找在 subagent 中不可用，已降级到 Grep 方案"，使用 Grep 完成分析

### Requirement: Grep 分析路径保持不变
当 `IMPACT_TOOL=grep` 或任何高精度工具降级到 Grep 时，impact-analyzer SHALL 使用与升级前完全相同的 Grep/Glob 搜索逻辑。

搜索策略不变：
- 函数名：搜索 `functionName(`（带括号更精确）和 `functionName` 两种模式
- 类型/接口：搜索 `TypeName` 作为类型注解和 import 引用
- 符号名过于通用时跳过并标注

#### Scenario: Grep 模式行为与升级前一致
- **WHEN** IMPACT_TOOL=grep
- **THEN** impact-analyzer 的搜索行为、输出格式和排除规则与本次升级前完全一致

### Requirement: 自动降级机制
每级工具 SHALL 内置自动降级逻辑：MCP 工具调用失败（返回错误、超时、工具不存在）→ 降级到 Grep；LSP 调用失败 → 降级到 Grep。

降级时 MUST 在输出中标注降级原因。

#### Scenario: Code Graph MCP 调用失败自动降级
- **WHEN** MCP 工具调用返回错误或超时
- **THEN** 输出标注"⚠️ Code Graph MCP 调用失败，已降级到 Grep 方案"，使用 Grep 完成全部分析

#### Scenario: LSP 调用失败自动降级
- **WHEN** `lsp_find_references` 调用返回错误
- **THEN** 输出标注"⚠️ LSP 引用查找失败，已降级到 Grep 方案"，使用 Grep 完成全部分析

#### Scenario: 降级到 Grep 后完成完整分析
- **WHEN** 从 Code Graph 或 LSP 降级到 Grep
- **THEN** 使用 Grep 对所有变更公共符号执行完整搜索（不因降级而跳过任何符号）

### Requirement: 输出格式向后兼容
三种工具模式 SHALL 共享相同的基础输出格式（🚨/⚠️/ℹ️ 影响评估表格 + 影响总结）。Code Graph 模式额外输出 Blast Radius 概览表和影响路径链。

基础输出格式（所有模式）：
- 分析工具标注
- 每个变更符号的引用表格（文件 | 行号 | 引用方式 | 影响评估）
- 影响总结（🚨/⚠️/✅ 计数）

Code Graph 额外输出：
- Blast Radius 概览表（直接变更节点数 | 间接影响节点数 | 影响文件数 | 最大传递深度）
- 影响路径链（`symbolA` → `callerB` → `callerC`，标注 depth）

#### Scenario: Code Graph 模式输出包含 Blast Radius
- **WHEN** 使用 Code Graph MCP 完成分析
- **THEN** 输出包含 Blast Radius 概览表（4 列指标）和每个关键符号的影响路径链

#### Scenario: LSP/Grep 模式输出不含 Blast Radius
- **WHEN** 使用 LSP 或 Grep 完成分析
- **THEN** 输出不包含 Blast Radius 概览表和影响路径链（无传递性依赖数据）

#### Scenario: Phase 4 交叉验证消费兼容
- **WHEN** Phase 4 读取 impact-analyzer 输出判断"该函数/方法无外部调用方"
- **THEN** 三种模式的影响总结格式一致，Phase 4 的 🚨/⚠️ 计数逻辑无需修改

### Requirement: SKILL.md Phase 2 prompt 构造更新
Phase 2 中 impact-analyzer 的 prompt 构造 SHALL 传入 `IMPACT_TOOL` 值，并根据工具类型说明可用的工具。

- `code-graph`：prompt 中说明可使用 code-review-graph MCP 工具 + Grep/Glob 兜底
- `lsp`：prompt 中说明可使用 `lsp_find_references` + Grep/Glob 兜底
- `grep`：prompt 中说明可使用 Grep/Glob 工具（当前行为）

#### Scenario: impact-analyzer prompt 包含 IMPACT_TOOL 信息
- **WHEN** Phase 2 构造 impact-analyzer 的 subagent prompt
- **THEN** prompt 中包含从 context.md 读取的 `IMPACT_TOOL`，以及对应的工具使用说明

### Requirement: 报告模板增加分析工具标注
`references/report-template.md` 的「变更影响范围」section SHALL 在 impact-analyzer 输出的开头标注使用的分析工具，Code Graph 模式时额外显示 Blast Radius 概览表。

#### Scenario: 报告显示分析工具
- **WHEN** 报告生成时填充「变更影响范围」section
- **THEN** section 开头标注"分析工具: Code Graph MCP (code-review-graph) / LSP / Grep"

#### Scenario: 报告显示 Blast Radius（Code Graph 模式）
- **WHEN** impact-analyzer 使用 Code Graph MCP 完成分析
- **THEN** 报告中「变更影响范围」section 包含 Blast Radius 概览表
