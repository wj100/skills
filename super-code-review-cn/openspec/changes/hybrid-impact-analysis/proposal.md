## Why

当前 impact-analyzer 仅使用 Grep 文本搜索查找变更符号的引用。`grep "functionName("` 会匹配注释、字符串、不同模块的同名函数，导致**误报率高且遗漏传递性依赖**（改了 A，B 调用 A，C 调用 B — Grep 找不到 C）。

外部调研发现 code-review-graph（12.1k stars，tree-sitter + SQLite code graph，28 MCP tools，专为 code review 设计）可提供精确的语义级调用链分析。同时 Claude Code / codemaker 环境内置 `lsp_find_references` 提供零安装成本的精确引用查找。三级渐进式降级（Code Graph MCP > LSP > Grep）可按项目条件自动获得最优精度。

## What Changes

### Phase 0 新增工具探测 + 推荐安装
- 在 SKILL.md Phase 0 步骤 12（CHANGE_TYPE 判断）之后新增步骤 13「Impact Analysis 工具探测」
- 探测流程：
  1. 检查 `.code-review-graph/` 目录是否存在 → 验证 MCP 服务可用 → `IMPACT_TOOL=code-graph`
  2. **如 Code Graph 不可用 → 强烈建议用户安装 code-review-graph**（说明精度提升和误报消除的收益）
  3. 用户接受 → 自动执行安装（`pip install code-review-graph && code-review-graph install --no-hooks --no-instructions --no-skills -y && code-review-graph build`）
  4. 用户拒绝 → LSP 探测 → Grep 兜底
- 将探测结果 `IMPACT_TOOL`（code-graph / lsp / grep）写入 `.code-review-tmp/context.md`
- 兼容 codemaker（opencode 魔改）和 Claude Code：`code-review-graph install` 原生支持 `--platform opencode` 和 `--platform claude-code`，自动写入对应配置文件（`.opencode.json` / `.mcp.json`）

### impact-analyzer agent 升级
- 重写 `agents/impact-analyzer.md`，新增三级工具选择逻辑
- Code Graph MCP 路径：调用 `get_impact_radius_tool`（blast radius，max_depth=3）+ `query_graph_tool(callers_of)`（精确调用链）+ `detect_changes_tool`（风险评分）
- LSP 路径：对每个变更公共符号调用 `lsp_find_references` 获取 workspace 级精确引用
- Grep 路径：保持当前行为不变作为兜底
- 每级均内置自动降级：MCP 调用失败 → Grep；LSP 调用失败 → Grep
- MCP 工具调用使用通用自然语言指令（兼容 codemaker 的 `skill_mcp` 和 Claude Code 的直接工具调用）

### Phase 2 prompt 构造更新
- 更新 agent 表格中 impact-analyzer 的职责描述和特殊要求
- 更新 Agent-Diff 映射表，将 impact-analyzer 从"其余 4 个 agent"中独立出来
- impact-analyzer 的 prompt 中传入 `IMPACT_TOOL`

### 报告模板增强
- 在 `references/report-template.md` 的「变更影响范围」section 增加「分析工具」标注和「Blast Radius 概览」子表格（仅 Code Graph 模式输出）

### 配套文档更新
- 更新 optimize-skill-v2 的 design.md（移除 Non-Goals 中的"不实施 LSP/Code Graph"条目）
- 更新 CLAUDE.md 关键设计决策列表
- 更新 README.md impact-analyzer 描述
- 更新 proposal.md "暂不实施"section

## Capabilities

### New Capabilities
- `tool-detection`: Phase 0 工具探测 + 推荐安装逻辑 — 检测 code-review-graph MCP 可用性，不可用时推荐用户安装，用户授权后自动安装，拒绝则降级到 LSP/Grep
- `hybrid-impact-analysis`: impact-analyzer 三级渐进式降级分析 — Code Graph MCP（blast radius + caller graph + risk scoring）、LSP（lsp_find_references）、Grep（当前方案），含自动降级和输出格式统一

### Modified Capabilities

## Impact

- **SKILL.md**: Phase 0 新增步骤 13（~40 行，含推荐安装交互）；Phase 2 更新 agent 表格和 prompt 构造（~15 行修改）
- **agents/impact-analyzer.md**: 主要重写（从 95 行扩展到约 180 行），新增三级工具选择和通用 MCP/LSP 调用指令
- **references/report-template.md**: 「变更影响范围」section 新增约 15 行（分析工具标注 + Blast Radius 表格）
- **openspec/changes/optimize-skill-v2/**: design.md 和 proposal.md 更新（标记 LSP/Code Graph 已实施）
- **CLAUDE.md**: 新增 1 条关键设计决策（~3 行）
- **README.md**: 更新 impact-analyzer 行描述（~2 行）
- **无 breaking change**: Grep 方案作为兜底始终可用，现有行为完全保留
- **跨平台兼容**: codemaker（`.opencode.json`）和 Claude Code（`.mcp.json`）均原生支持
