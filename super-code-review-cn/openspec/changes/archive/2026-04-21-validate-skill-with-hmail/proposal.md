## Why

`super-code-review-cn` skill 已经历多轮理论优化（token 预算化、agent 映射、交叉验证等），但从未在真实 Java 项目上验证过实际审查效果。需要挑选有代表性的 commit 进行端到端验证，发现漏报、误报、报告格式等问题，然后针对性优化。

## What Changes

- 从 hmail-all 项目最近 300 次 commit 中精选 8 个不同类型的 commit 作为测试用例
- 用 `super-code-review-cn` skill 对每个 commit 执行 code review
- 收集审查结果，按维度评估（漏报率、误报率、报告可读性、token 消耗）
- 根据评估结果优化 SKILL.md、agent 定义、references 文件

测试用例覆盖：
1. **极小 bug fix**（1行改动）— 测试小 diff 快速通道
2. **安全关键路径小 fix**（5行 NPE）— 测试 bug-detector 敏感度
3. **复杂并发 bug fix**（volatile + 熔断）— 测试并发问题检测
4. **大型 feature + 并发**（885行，条带锁+ByteBuf）— 测试 token 预算和大 diff 处理
5. **状态机重构 bug fix**（SMTP 断开分类）— 测试逻辑审查
6. **缓存 key 重构**（58行）— 测试重构影响分析
7. **跨模块大 feature**（15文件，565行）— 测试影响范围分析
8. **SQL 性能优化**（接口签名变更）— 测试性能审查

## Capabilities

### New Capabilities
- `skill-validation-framework`: 定义 skill 验证流程、评估维度、测试用例选择标准
- `validation-report`: 验证报告模板，记录每个测试用例的审查结果和评估

### Modified Capabilities
<!-- 无现有 spec 需要修改 -->

## Impact

- **SKILL.md**: 可能调整 Phase 2 agent 选择逻辑、Phase 4 re-scoring 权重
- **agents/*.md**: 可能优化 bug-detector、error-handling-auditor 等的检测规则
- **references/*.md**: 可能更新 bug-patterns 知识库、report-template 模板
- **evals/evals.json**: 可能新增验证用例
