## 1. SKILL.md Phase 0: 新增步骤 13「Impact Analysis 工具探测 + 推荐安装」

- [x] 1.1 在 SKILL.md Phase 0 步骤 12（CHANGE_TYPE 判断，行 143 `> 注意：FAST_MODE 优先级高于...`）之后、`**如果验证失败**`（行 145）之前，插入步骤 13 的完整内容：检测 `.code-review-graph/` 目录 → 验证 MCP 可用 → 不可用则推荐安装 → 用户授权后自动安装（`pip install code-review-graph && code-review-graph install --no-hooks --no-instructions --no-skills -y && code-review-graph build`）→ 用户拒绝则 LSP 探测 → Grep 兜底 → 将 `IMPACT_TOOL` 写入 `context.md`
- [x] 1.2 在 SKILL.md Phase 0 步骤 9（临时文件列表）的 `context.md` 描述中，补充说明 context.md 还包含 `IMPACT_TOOL` 字段

## 2. agents/impact-analyzer.md: 重写为三级渐进式降级

- [x] 2.1 更新 frontmatter description：从"在整个仓库中搜索引用"改为"支持 Code Graph MCP / LSP / Grep 三级渐进式降级，精确识别 diff 之外可能受影响的代码"
- [x] 2.2 更新「输入获取」section：在项目上下文条目后增加"**关键：检查 `IMPACT_TOOL` 字段确定使用哪种分析工具**"
- [x] 2.3 新增「工具选择（渐进式降级）」section（插在「输入获取」和「分析步骤」之间），包含三个子 section：🥇 Code Graph MCP（code-review-graph MCP 工具调用，使用通用自然语言指令 + 降级规则）、🥈 LSP 引用查找（lsp_find_references 流程 + 降级规则）、🥉 Grep 文本搜索（保持当前搜索策略）。MCP 调用使用通用描述如"调用 code-review-graph MCP 的 get_impact_radius_tool 工具"而非硬编码 `skill_mcp`
- [x] 2.4 更新「分析步骤」section：新增步骤 1「确定分析工具」（读取 IMPACT_TOOL）；步骤 3（全仓库搜索引用）增加 Code Graph 模式的特殊处理（优先 blast radius 批量获取、depth ≤ 3 截断、关键符号补充 callers_of）和 LSP 模式的特殊处理（逐符号 lsp_find_references）
- [x] 2.5 更新「输出格式」section：在顶部新增「分析工具」标注行；新增「Blast Radius 概览」表格（仅 Code Graph 模式输出，4 列：直接变更节点数/间接影响节点数/影响文件数/最大传递深度）；在变更符号 section 新增「影响路径」行（仅 Code Graph 模式，显示 `symbolA` → `callerB` → `callerC (depth=N)`）

## 3. SKILL.md Phase 2: 更新 impact-analyzer 相关内容

- [x] 3.1 更新 Phase 2 agent 表格第 8 行：职责从"全仓库搜索变更符号的引用"改为"全仓库影响范围分析（Code Graph/LSP/Grep 渐进式降级）"；特殊要求从"**必须使用 Grep/Glob 工具**，不限于 diff"改为"根据 `IMPACT_TOOL` 使用最精确的可用工具"
- [x] 3.2 更新 Agent-Diff 文件映射表：将 impact-analyzer 从"其余 4 个 agent"中独立出来，新增行 `| impact-analyzer | diff-code-only.txt | code-review-graph MCP / LSP 工具（根据 IMPACT_TOOL） |`；"其余 4 个 agent"改为"其余 3 个 agent"
- [x] 3.3 更新 impact-analyzer 的特殊输入说明（行 233）：从"明确告知可以使用 Grep/Glob 工具搜索整个仓库"改为详细说明三种 IMPACT_TOOL 值对应的可用工具

## 4. references/report-template.md: 增强「变更影响范围」section

- [x] 4.1 在「变更影响范围」section 的 `> 由 impact-analyzer 生成` 之后、`### functionName` 之前，插入分析工具标注行 `> **分析工具**: {Code Graph MCP (code-review-graph) / LSP / Grep}`
- [x] 4.2 在分析工具标注之后、变更符号详情之前，插入 Blast Radius 概览表格（4 列：直接变更节点数/间接影响节点数/影响文件数/最大传递深度），标注"仅 Code Graph 模式输出，LSP/Grep 模式此表格不显示"

## 5. 配套文档更新

- [x] 5.1 修改 `openspec/changes/optimize-skill-v2/design.md`：行 12 核心约束中删除"impact-analyzer 的 LSP/Code Graph 集成暂不实施（用户自行调研）"；行 23 Non-Goals 中删除"不实施 impact-analyzer 的 LSP/Code Graph 集成（预留接口但不实现）"；行 107 Open Questions 中将"用户自行调研，本次不实施"改为"✅ 已实施：见 openspec/changes/hybrid-impact-analysis/"
- [x] 5.2 修改 `openspec/changes/optimize-skill-v2/proposal.md`：行 33-34 的"### 暂不实施（待用户调研）"section 改为"### 已实施"，内容改为"impact-analyzer 的 Code Graph MCP / LSP / Grep 渐进式集成 — 见 openspec/changes/hybrid-impact-analysis/"
- [x] 5.3 修改 `CLAUDE.md` 关键设计决策列表：新增条目"18. **Hybrid Impact Analysis** — impact-analyzer 支持 Code Graph MCP > LSP > Grep 三级渐进式降级，Phase 0 自动探测并推荐安装 code-review-graph，兼容 codemaker 和 Claude Code"
- [x] 5.4 修改 `README.md` agent 表格中 impact-analyzer 行：职责从"全仓库搜索变更方法/接口/字段的引用，评估影响范围"改为"全仓库影响范围分析，支持 Code Graph MCP/LSP/Grep 渐进式降级"；说明列补充"自动探测并推荐安装最优工具"
- [x] 5.5 修改 `README.md` 核心能力列表：新增 bullet "**渐进式影响分析**: Code Graph MCP > LSP > Grep 三级降级，自动探测并推荐安装 code-review-graph，Code Graph 模式支持传递性依赖和 blast radius 分析"
- [x] 5.6 修改 SKILL.md Phase 5 cleanup 列表（行 321）：确认无需新增清理项（IMPACT_TOOL 写在 context.md 中，已在清理范围内）
- [x] 5.7 修改 SKILL.md 故障处理表格：新增一行"Phase 0 工具探测/安装失败 | 降级到 LSP/Grep，不阻塞审查流程，输出错误信息和手动安装指引"
