## Context

本仓库是一个基于 markdown 的 Claude Code skill（super-code-review-cn），定义了多 agent 并行代码审查工作流。当前 impact-analyzer agent 使用 Grep 文本搜索查找变更符号的引用——通过 `grep "functionName("` 在全仓库搜索。

**当前痛点**：
- 文本匹配会命中注释、字符串字面量、不同模块的同名函数 → 高误报
- 无法发现传递性依赖（A→B→C，改了 A，Grep 只能找到 B，找不到 C）
- 符号名过于通用时只能跳过（如 `get`、`set`），无法利用作用域信息

**外部工具**：
- code-review-graph（12.1k stars）：tree-sitter AST → SQLite 图，28 MCP tools，专为 code review 设计
- 原生支持 11 个 AI 平台：`--platform opencode`（codemaker）和 `--platform claude-code`（Claude Code）均可用
- Claude Code / codemaker 环境内置 `lsp_find_references`：零安装成本的语义级引用查找

**核心约束**：
- 这是 markdown skill 定义，无构建系统，改 .md 文件即生效
- skill 运行时依赖 Claude Code / codemaker 的 Task tool 启动 subagent
- subagent 可访问 Read/Grep/Glob/LSP/MCP 工具（与主 agent 相同工具集）
- MCP 工具调用方式因平台而异（codemaker 用 `skill_mcp`，Claude Code 可能直接调用），skill 指令需使用通用自然语言
- impact-analyzer 不参与 confidence 打分（Phase 4），其输出用于影响范围评估和交叉验证

**跨平台兼容性验证**（已实测）：

| 方面 | codemaker (opencode) | Claude Code |
|------|---------------------|-------------|
| MCP 配置文件 | `.opencode.json` | `.mcp.json` |
| MCP 配置格式 | `{"mcpServers": {...}}` | `{"mcpServers": {...}}` |
| `code-review-graph install` | `--platform opencode` ✅ | `--platform claude-code` ✅ |
| LSP 工具 | `lsp_find_references` ✅ | `lsp_find_references` ✅ |

## Goals / Non-Goals

**Goals:**
- Code Graph MCP 不可用时，主动推荐用户安装 code-review-graph 并说明收益，用户授权后自动完成安装
- impact-analyzer 在项目有 code-review-graph 时，自动使用精确的图查询替代 Grep，消除文本匹配误报
- impact-analyzer 在用户拒绝安装且有 LSP 支持时，使用 `lsp_find_references` 获得语义级精度
- 无任何外部工具时，保持当前 Grep 行为不变（零回归）
- 三级之间自动降级，任何工具调用失败不阻塞审查流程
- 报告模板增加分析工具标注和 blast radius 概览，让读者了解分析精度
- 兼容 codemaker（opencode 魔改）和 Claude Code 两种运行环境

**Non-Goals:**
- 不改变 impact-analyzer 的输出消费方——Phase 4 交叉验证和 Phase 5 报告生成的逻辑不变
- 不改变 impact-analyzer 在 agent 选择矩阵中的启动条件
- 不为其他 agent 引入 MCP/LSP 工具使用（本次仅限 impact-analyzer）
- 不支持 codegraph / grafema / depwire 等其他 Code Graph 工具（仅支持 code-review-graph）

## Decisions

### Decision 1: 三级渐进式降级而非单一工具绑定

**选择**: Code Graph MCP > LSP > Grep，按可用性自动选择最优工具

**Why over alternatives:**
- Alternative A（仅支持 Code Graph MCP）：强依赖外部工具，用户拒绝安装时 impact-analyzer 退化为无用
- Alternative B（仅集成 LSP）：LSP 无传递性依赖分析，且部分语言/项目无 LSP 支持
- Alternative C（三者并行使用取交集）：增加 token 消耗和复杂度，收益不明显
- 选择的方案按精度递减提供最佳可用分析，同时保证任何环境都能工作

### Decision 2: Phase 0 主 agent 探测而非 impact-analyzer 自行探测

**选择**: 在 Phase 0 步骤 13 由主 agent 完成工具探测和用户交互，将结果写入 `context.md`，impact-analyzer 读取后选择工具

**Why over alternatives:**
- Alternative A（impact-analyzer 启动后自行探测）：subagent 无法与用户交互（无法推荐安装），且每次审查都重复探测浪费 token
- Alternative B（用户手动配置 IMPACT_TOOL）：增加使用门槛，与"零配置即可用"原则冲突
- 主 agent 探测一次 + 处理用户交互，结果共享给 subagent

### Decision 3: 推荐安装而非静默降级

**选择**: Code Graph 不可用时，主动向用户推荐安装 code-review-graph，说明精度提升收益，用户授权后自动安装；用户拒绝才降级

**Why over alternatives:**
- Alternative A（静默降级到 LSP/Grep）：用户可能不知道存在更好的方案，永远使用低精度分析
- Alternative B（强制要求安装）：违反"无外部运行时依赖"原则，阻塞用户使用
- 推荐 + 授权的方式平衡了"引导最优体验"和"不阻塞使用"

**自动安装命令序列**（已验证可行）：
```bash
# 1. 安装 Python 包
pip install code-review-graph

# 2. 配置 MCP（自动检测平台，不修改 CLAUDE.md 等 skill 管理的文件）
code-review-graph install --no-hooks --no-instructions --no-skills -y
# → codemaker: 写入 .opencode.json
# → Claude Code: 写入 .mcp.json

# 3. 构建项目代码图
code-review-graph build
# → 生成 .code-review-graph/ 目录（含 SQLite 图数据库）
```

**关键 flag**: `--no-hooks --no-instructions --no-skills` 避免 code-review-graph 修改 CLAUDE.md / AGENTS.md — skill 自己管理这些文件。

### Decision 4: MCP 工具调用使用通用自然语言指令

**选择**: impact-analyzer.md 中用自然语言描述 MCP 工具调用（"调用 code-review-graph MCP 的 get_impact_radius_tool 工具"），而非硬编码特定调用 API

**Why over alternatives:**
- Alternative A（硬编码 `skill_mcp(mcp_name=..., tool_name=...)`）：仅适用于 codemaker，Claude Code 可能使用不同 API
- Alternative B（为每种平台写不同指令）：维护成本高，新平台需要持续更新
- 通用自然语言指令让 agent 根据其运行环境自动选择调用机制

### Decision 5: Blast Radius 深度限制为 3

**选择**: Code Graph 模式的传递性影响分析 `max_depth=3`，只追踪 3 层间接依赖

**Why**: 深度 > 3 的传递性影响噪音急剧增加，对回归测试决策的边际价值递减。depth=3 覆盖绝大多数有意义的影响链。

### Decision 6: 输出格式向后兼容

**选择**: 三种工具模式共享相同的影响评估格式（🚨/⚠️/ℹ️），Code Graph 模式额外输出 Blast Radius 概览表和影响路径链

**Why**: Phase 4 交叉验证和 Phase 5 报告生成依赖固定的 🚨/⚠️ 数量统计。新增内容为 additive（不影响现有消费方），Code Graph 的 Blast Radius 自然插入报告模板的影响范围 section。

### Decision 7: LSP 探测采用试探法而非配置文件检测

**选择**: 对变更文件列表中第一个 Tier 5 代码文件尝试 `lsp_find_references`，成功返回结果 → LSP 可用

**Why over alternatives:**
- Alternative A（检查 tsconfig.json / pyrightconfig.json 等配置文件是否存在）：配置文件存在不代表 LSP server 正在运行；且无法覆盖所有语言
- 试探法直接验证端到端可用性，一次调用即可确认

### Decision 8: 仅支持 code-review-graph，不支持其他 Code Graph 工具

**选择**: 本次仅支持 code-review-graph 一种 Code Graph MCP 服务

**Why over alternatives:**
- Alternative A（同时支持 codegraph / grafema / depwire）：每种工具的 MCP 接口差异大（工具名、参数格式、返回结构），维护成本过高
- code-review-graph 专为 code review 设计（`get_impact_radius_tool`、`detect_changes_tool`），与本 skill 需求最匹配
- 自动安装流程只需覆盖一种工具，用户体验更简洁

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| 用户拒绝安装 code-review-graph | 清晰说明精度提升收益；拒绝后无缝降级到 LSP/Grep，不阻塞审查 |
| `pip` 或 `uvx` 不可用导致安装失败 | 安装失败时输出具体错误信息和手动安装指引（参考 https://github.com/tirth8205/code-review-graph ），然后降级到 LSP/Grep |
| `code-review-graph build` 耗时长（大型仓库） | 安装时提示用户"首次构建可能需要几分钟"；后续审查使用增量更新 |
| 图数据库未更新（代码变更后未重新 build） | `get_impact_radius_tool` 返回 `changed_nodes` 为空时，标注"⚠️ 图数据库可能过期"并降级到 Grep |
| MCP 工具调用在 subagent 中不可用 | 降级逻辑确保 MCP 调用失败时无缝回退到 Grep；探测阶段由主 agent 执行 |
| LSP 在 subagent 中不可用 | Phase 0 的 LSP 探测由主 agent 执行确认可用；若 subagent 中仍失败，自动降级到 Grep |
| `code-review-graph install` 覆盖用户已有 MCP 配置 | `code-review-graph install` 是 merge 模式（只添加/更新 code-review-graph 条目，不删除已有配置） |
| 探测逻辑增加 Phase 0 耗时 | Glob 检查 < 1s；MCP/LSP 验证 < 5s；用户交互时间由用户控制；总增加可忽略 |
