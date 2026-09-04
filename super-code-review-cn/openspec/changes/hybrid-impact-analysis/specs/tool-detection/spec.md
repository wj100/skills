## ADDED Requirements

### Requirement: Phase 0 检测 code-review-graph MCP 可用性
SKILL.md Phase 0 在步骤 12（CHANGE_TYPE 判断）之后 SHALL 新增步骤 13，首先检测项目中是否已安装并可用 code-review-graph MCP 服务。

探测逻辑：
1. 使用 Glob 检查项目根目录是否存在 `.code-review-graph/` 目录
2. 如存在，尝试调用 code-review-graph MCP 的 `list_graph_stats_tool` 验证 MCP 服务可用
3. 验证通过 → 记录 `IMPACT_TOOL=code-graph`

#### Scenario: 项目已配置 code-review-graph 且 MCP 服务可用
- **WHEN** 项目根目录存在 `.code-review-graph/` 目录，且 `list_graph_stats_tool` 调用成功返回
- **THEN** `IMPACT_TOOL` 设为 `code-graph`，跳过推荐安装和 LSP 探测

#### Scenario: 存在图数据库目录但 MCP 服务不可用
- **WHEN** 项目根目录存在 `.code-review-graph/` 目录，但 MCP 工具调用失败（返回错误或工具不存在）
- **THEN** 视为 Code Graph 不可用，进入推荐安装流程

#### Scenario: 不存在图数据库目录
- **WHEN** 项目根目录不存在 `.code-review-graph/` 目录
- **THEN** 进入推荐安装流程

### Requirement: 推荐用户安装 code-review-graph
当 code-review-graph MCP 不可用时，主 agent SHALL 向用户强烈推荐安装 code-review-graph，说明精度提升收益。

推荐消息 MUST 包含：
- 当前使用 Grep 文本搜索的局限性（误报、无法追踪传递性依赖）
- 安装 code-review-graph 后的精度提升（语义级引用、blast radius、调用链分析）
- 安装过程是自动化的，用户只需授权
- 参考链接：https://github.com/tirth8205/code-review-graph

#### Scenario: 用户接受安装
- **WHEN** code-review-graph 不可用，主 agent 推荐安装，用户同意
- **THEN** 进入自动安装流程

#### Scenario: 用户拒绝安装
- **WHEN** code-review-graph 不可用，主 agent 推荐安装，用户拒绝
- **THEN** 跳过安装，进入 LSP 探测流程

### Requirement: 用户授权后自动安装 code-review-graph
用户授权安装后，主 agent SHALL 按以下顺序执行安装命令：

```bash
# Step 1: 安装 Python 包
pip install code-review-graph

# Step 2: 配置 MCP（自动检测平台，不修改 CLAUDE.md 等 skill 管理的文件）
code-review-graph install --no-hooks --no-instructions --no-skills -y

# Step 3: 构建项目代码图
code-review-graph build
```

安装约束：
- `--no-hooks --no-instructions --no-skills` 避免 code-review-graph 修改 CLAUDE.md / AGENTS.md（skill 自己管理这些文件）
- `-y` 跳过 code-review-graph 自身的交互确认
- 安装完成后重新尝试 MCP 探测验证安装成功

#### Scenario: 自动安装成功
- **WHEN** 用户授权安装，三步命令均成功执行
- **THEN** 重新调用 `list_graph_stats_tool` 验证 MCP 可用 → `IMPACT_TOOL` 设为 `code-graph`

#### Scenario: pip install 失败
- **WHEN** `pip install code-review-graph` 返回非零退出码（如 pip 不可用、网络问题）
- **THEN** 输出错误信息和手动安装指引（参考 https://github.com/tirth8205/code-review-graph ），然后降级到 LSP 探测

#### Scenario: code-review-graph install 失败
- **WHEN** `pip install` 成功但 `code-review-graph install` 失败
- **THEN** 输出错误信息，提示用户手动配置 MCP，然后降级到 LSP 探测

#### Scenario: code-review-graph build 失败
- **WHEN** `install` 成功但 `build` 失败（如项目过大、解析错误）
- **THEN** 输出错误信息和 `--skip-flows` / `--skip-postprocess` 选项建议，然后降级到 LSP 探测

### Requirement: Phase 0 LSP 探测
当 code-review-graph 不可用（用户拒绝安装或安装失败）时，步骤 13 SHALL 探测 LSP 引用查找能力。

探测逻辑：
1. 从变更文件列表中选取第一个 Tier 5（源代码）文件
2. 对该文件尝试 `lsp_find_references`（选取文件中第一个导出/公共符号的位置）
3. 如果返回有效引用结果（≥1 个引用位置）→ 记录 `IMPACT_TOOL=lsp`

#### Scenario: LSP 可用
- **WHEN** 对 Tier 5 代码文件的 `lsp_find_references` 调用返回 ≥1 个引用位置
- **THEN** `IMPACT_TOOL` 设为 `lsp`

#### Scenario: LSP 不可用
- **WHEN** `lsp_find_references` 调用失败（返回错误、空结果或无 Tier 5 文件可用于探测）
- **THEN** `IMPACT_TOOL` 设为 `grep`

### Requirement: Grep 兜底
当 code-review-graph 和 LSP 均不可用时，`IMPACT_TOOL` SHALL 默认设为 `grep`。

#### Scenario: 所有高精度工具不可用
- **WHEN** code-review-graph 不可用（用户拒绝或安装失败）且 LSP 探测失败
- **THEN** `IMPACT_TOOL` 设为 `grep`，impact-analyzer 使用当前的 Grep 文本搜索方案

### Requirement: 探测结果持久化
步骤 13 的探测结果 SHALL 写入 `.code-review-tmp/context.md`，供 Phase 2 的 impact-analyzer subagent 读取。

持久化字段：
- `IMPACT_TOOL`: `code-graph` / `lsp` / `grep`
- 如安装失败或用户拒绝，追加原因说明

#### Scenario: 探测结果写入 context.md
- **WHEN** 步骤 13 工具探测完成
- **THEN** `IMPACT_TOOL` 被追加到 `.code-review-tmp/context.md` 中

### Requirement: 探测不阻塞审查流程
步骤 13 的任何探测失败（Glob 错误、MCP 超时、LSP 异常、安装失败）SHALL NOT 中断 Phase 0 流程。所有异常情况 SHALL 降级到下一优先级，最终兜底到 Grep。

用户拒绝安装也 SHALL NOT 中断流程 — 仅跳过 Code Graph，继续 LSP 探测。

#### Scenario: MCP 探测超时
- **WHEN** MCP 工具调用超时
- **THEN** 视为 Code Graph 不可用，进入推荐安装流程（如尚未推荐）或降级到 LSP

#### Scenario: 用户拒绝安装后正常继续
- **WHEN** 用户拒绝安装 code-review-graph
- **THEN** Phase 0 正常继续，LSP 探测 → Grep 兜底，审查流程不中断
