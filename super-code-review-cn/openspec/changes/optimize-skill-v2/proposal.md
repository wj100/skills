## Why

当前 skill 经过实际使用和对标行业工具(CodeRabbit、DeepSource)的分析，存在以下核心问题：

1. **Bug 检测盲区大** — 前端内存泄漏(86%仓库存在)、竞态条件(AI检测率仅5%)、性能反模式等高频生产 bug 无专门检测规则，bug-detector 仅做通用描述缺少可操作的 pattern 库
2. **Token 浪费严重** — 8个 agent 全部读取同一份完整 diff，不区分各自实际需要的内容子集；无变更类型感知导致"纯测试提交"也启动全部 agent
3. **报告产物缺少速览和行动指引** — 无 Executive Summary，无风险雷达，无回归测试建议，测试工程师需通读整份报告才能决策
4. **过程存在信息浪费** — 不利用 commit message(开发者意图的第一手来源)，agent 间完全孤立无交叉验证

## What Changes

### Token 优化
- Phase 0 生成 per-tier diff 文件（diff-code-only.txt / diff-with-config.txt），agent 按需读取而非全量读取
- Phase 0 生成 diff-index.md（每文件元数据：tier、行数、含类型/try-catch/async/测试标记），agent 据此决定是否跳过
- 新增变更类型感知逻辑（new_feature/bugfix/refactor/test_only/config_only），动态选择 agent 子集
- 综合节省预估 40-50% Phase 2 token 消耗

### Bug 检测增强
- 新增 `references/bug-patterns.md` 知识库：前端内存泄漏 patterns、后端阻塞 patterns、安全 OWASP patterns、框架特有 bug
- bug-detector 增加 Scope-Aware Detection 指令：同一代码在 request handler vs 启动脚本中严重级别不同
- bug-detector 增加安全审查深度：OWASP Top 10 细化 checklist

### 报告结构优化
- 新增 Executive Summary section（30秒速览：变更规模/核心变更/风险等级/关键发现/建议行动）
- 新增风险雷达评分（安全性/可靠性/复杂度/测试覆盖/影响范围 5维 1-10 分）
- 新增回归测试建议 section（必须测试 + 建议测试清单）

### 过程增强
- Phase 0 收集 commit message 写入 .code-review-tmp/commits.md
- Phase 4 升级为交叉验证：利用多 agent 共识提升 confidence、检查 logic-simulator 是否覆盖了 bug-detector 发现的路径
- Agent 职责边界声明：在 _shared-rules.md 明确哪些检查由谁负责，减少重叠产出

### 已实施
- impact-analyzer 的 Code Graph MCP / LSP / Grep 渐进式集成 — 见 openspec/changes/hybrid-impact-analysis/

## Capabilities

### New Capabilities
- `token-optimization`: diff 按 tier 拆分、diff-index 元数据生成、变更类型感知的动态 agent 选择
- `bug-pattern-library`: 可参考的 bug 模式知识库，覆盖前端/后端/安全/框架特有 bug patterns
- `report-enhancement`: Executive Summary、风险雷达、回归测试建议、Positive Feedback 等报告新 section
- `process-enhancement`: commit message 利用、Phase 4 交叉验证、agent 职责边界精确划分

### Modified Capabilities

## Impact

- **SKILL.md**: Phase 0 步骤新增(diff 拆分、index 生成、变更类型判断、commit 收集)；Phase 2 agent prompt 改为引用分层 diff 文件；Phase 4 re-scoring 逻辑升级
- **agents/*.md**: bug-detector 增加知识库引用和 scope-aware 指令；_shared-rules.md 新增职责边界声明
- **references/**: 新增 bug-patterns.md；report-template.md 新增 3 个 section
- **evals/evals.json**: 新增评估用例覆盖动态 agent 选择、token 优化、新报告 section
- **无 breaking change**: 所有优化向后兼容，现有使用方式不变
