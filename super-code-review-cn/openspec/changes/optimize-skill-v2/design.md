## Context

本仓库是一个基于 markdown 的 Claude Code skill，定义了一个多 agent 并行代码审查工作流。当前版本（v1）已可正常工作，但经过实际使用和对标行业工具分析，在 token 效率、bug 检测深度、报告可读性方面存在明显优化空间。

**当前架构**：Phase 0(diff 收集) → Phase 1(项目上下文) → Phase 2(8 parallel agents) → Phase 3(等待) → Phase 4(re-scoring) → Phase 5(报告)

**核心约束**：
- 这是 markdown skill 定义，无构建/测试系统，改 .md 文件即生效
- skill 运行时依赖 Claude Code 的 Task tool 启动 subagent
- subagent 只能通过 Read/Grep/Glob 工具获取信息
- 不能引入外部运行时依赖（npm package 等）


## Goals / Non-Goals

**Goals:**
- 减少 40-50% 的 Phase 2 token 消耗，同时保持或提升审查质量
- 让 bug-detector 具备框架级 bug pattern 识别能力（前端内存泄漏、后端阻塞、OWASP Top 10）
- 报告在前 30 秒内让读者了解核心风险和建议行动
- 利用 commit message 和 agent 间交叉验证提升检测准确率、降低 false positive

**Non-Goals:**

- 不改变 skill 的基本架构（仍是 5 Phase 顺序 + Phase 2 并行 agent 的模式）
- 不新增独立 agent（如 security-scanner）——安全检查增强嵌入现有 bug-detector
- 不改变现有输入参数格式（仍是 `<source> <target> [prd-file]`）
- 不做增量/缓存审查或历史 FP 学习（P2 长期优化项）

## Decisions

### Decision 1: Diff 按 Tier 拆分为多个文件 + diff-index 元数据

**选择**: Phase 0 生成 3 个 diff 文件 + 1 个 index 文件

```
.code-review-tmp/
├── diff-full.txt          → change-summarizer 专用 (Tier 1-5 全部)
├── diff-code-only.txt     → 其余 6 个审查 agent (仅 Tier 4-5)
├── diff-with-config.txt   → compliance-auditor 专用 (Tier 3-5)
├── diff-stat.txt          → ALL
├── diff-index.md          → ALL (元数据索引)
├── commits.md             → change-summarizer + logic-simulator
└── context.md             → ALL
```

**Why over alternatives:**
- Alternative A（每文件一个 diff 文件）：拆分粒度太细，agent 需要多次 Read 调用反而增加开销
- Alternative B（单一 diff 不变，让 agent 自己跳过）：agent 必须先读取完整 diff 才能判断哪些是自己需要的，无法节省 input token
- 选择的方案在文件数量和 token 节省间取得平衡

### Decision 2: 变更类型感知 → 动态 Agent 选择

**选择**: Phase 0 末尾根据 diff 特征判断 `CHANGE_TYPE`，Phase 2 据此选择 agent 子集

判断规则：
1. `test_only`: 测试文件变更占比 > 80% → 仅启动 change-summarizer + test-coverage-analyst
2. `config_only`: 仅 Tier 3 以下文件变更 → 仅启动 change-summarizer + compliance-auditor
3. `refactor`: diff 中 rename/move 为主(增删大致等量且文件路径变化) → 全量 agent 但 logic-simulator 降优先级
4. `security_related`: 涉及 Tier 4 文件 → 全量 agent + bug-detector 额外安全指令
5. `normal`: 默认 → 全量 agent（保持当前行为）

**Why**: 避免"测试补充提交启动 8 个 agent"的浪费。保守策略——只对明确无需的场景跳过 agent。

### Decision 3: Bug Pattern 知识库作为外部参考文件

**选择**: 新增 `references/bug-patterns.md`，bug-detector prompt 中引用此文件路径让 agent 自行 Read

**Why over alternatives:**
- Alternative A（嵌入 bug-detector.md 中）：文件会过长(200+行)，稀释核心审查指令
- Alternative B（拆分为多个 pattern 文件）：agent 需要多次 Read，增加 tool call 开销
- 选择的方案保持单一参考文件，agent 一次 Read 获取全部 patterns

### Decision 4: 报告新 section 的插入位置

**选择**: Executive Summary 放在审查元信息之前（报告最顶部），风险雷达放在变更概览之后，回归测试建议放在影响范围 section 末尾

**Why**: 遵循"信息密度递减"原则——最重要的决策信息最先呈现。测试工程师可在前 3 个 section 内获得全部行动指引。

### Decision 5: Phase 4 交叉验证方式

**选择**: 主 agent 在 re-scoring 时，对 confidence >= 80 的 issue 额外检查:
1. 是否有其他 agent 产出了指向同一文件/行的发现（多 agent 共识 → +10 confidence）
2. logic-simulator 是否模拟过该路径（已模拟且无问题 → -15 confidence）
3. impact-analyzer 显示该函数无外部调用方（仅内部使用 → -10 severity 降级但不改 confidence）

**Why**: 不引入新的 agent 或额外 phase，仅在现有 Phase 4 流程中增加交叉比对逻辑。

### Decision 6: Commit Message 收集范围

**选择**: 收集 `$MERGE_BASE..<target>` 范围内所有 commit 的 subject + body，写入 commits.md

**Why**: 只给 change-summarizer 和 logic-simulator 使用（前者用于理解意图，后者用于检测意图-实现矛盾）。不给所有 agent 以控制 token。

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| 变更类型判断错误（如误判 refactor 实际含 bugfix） | 保守策略：只有强信号才跳过 agent；`normal` 是默认 fallback |
| diff-index 生成逻辑复杂导致 Phase 0 变慢 | index 生成仅做字符串匹配（检查关键词），不做 AST 解析 |
| bug-patterns.md 过大导致 bug-detector 读取 token 浪费 | 控制在 150 行以内，按"最高频最危险"原则精选 patterns |
| 报告新增 section 导致报告过长 | Executive Summary 严格限制 5 行以内；风险雷达用表格不展开 |
| Phase 4 交叉验证增加主 agent 推理复杂度 | 仅对 confidence >= 80 的 issue 做交叉（数量通常 < 10） |
| _shared-rules.md 职责边界声明可能限制 agent 发现跨领域问题 | 声明为"主要负责"而非"禁止检查"，保留灵活性 |

## Open Questions

1. ~~impact-analyzer 的 LSP/Code Graph 集成方案~~ → ✅ 已实施：见 openspec/changes/hybrid-impact-analysis/
2. 变更类型中 `refactor` 的判断算法细节——是否需要检测 rename detection 还是简单用增删行数比判断？
3. 风险雷达 5 维评分中，每个维度的评分逻辑由谁负责——主 agent 根据各 agent 结果综合打分，还是各 agent 自行输出子维度分数？
