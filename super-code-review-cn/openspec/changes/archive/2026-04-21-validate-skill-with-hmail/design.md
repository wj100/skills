## Context

`super-code-review-cn` 是一个面向测试工程师的 Claude Code skill，通过 5 个 Phase（验证+收集→项目上下文→并行审查→Re-scoring→报告）生成代码审查报告。经过多轮理论优化（token 预算化、agent 动态选择、交叉验证、Scope 预标注等），但缺少真实 Java 项目验证。

hmail-all 是一个企业邮件系统（Java/Maven 多模块），包含 SMTP/IMAP/POP3 协议实现、反垃圾、RPC 容灾等模块，代码量充足、commit 类型多样，适合作为验证目标。

## Goals / Non-Goals

**Goals:**
- 选取 8 个不同类型的 commit 覆盖：极小 fix、并发 bug、大型 feature、跨模块变更、重构、性能优化
- 对每个 commit 执行完整的 skill workflow，收集审查报告
- 按维度量化评估：漏报率、误报率、报告可读性、agent 覆盖度、token 消耗
- 根据评估结果优化 skill 定义文件

**Non-Goals:**
- 不重构 skill 整体架构
- 不修改 hmail-all 项目代码
- 不做性能 benchmark（仅评估审查质量）

## Decisions

### D1: 测试用例选择策略

**选择**: 从 300 条 commit 中按 6 个维度挑选 8 个
- 变更大小（1行 ~ 885行）
- 变更类型（bugfix/feature/refactor/perf）
- 复杂度（简单/中等/复杂）
- 是否含并发/安全问题
- 涉及模块数（1~15个文件）
- commit 质量（有明确 message + 关联测试）

**备选**: 随机抽取 → 放弃，无法保证覆盖面

### D2: 执行方式

**选择**: 在 hmail-all 目录下使用 `git diff <parent>..<commit>` 方式执行 skill，模拟单 commit review
- 每个 commit 用 `<commit>^..<commit>` 作为 source/target
- 手动触发 skill 的 Phase 0-5 流程

**备选**: 分支对比 → 放弃，单 commit 更精确可控

### D3: 评估维度

| 维度 | 评估方法 | 达标标准 |
|------|----------|----------|
| 漏报率 | 已知 bug 是否被检测到 | ≥ 70% 检出 |
| 误报率 | 标记的问题是否合理 | ≤ 30% 误报 |
| 报告完整性 | 是否包含摘要+issue+建议 | 全部包含 |
| Agent 覆盖 | 该触发的 agent 是否都触发 | ≥ 80% |
| Token 效率 | Phase 2 token 消耗是否合理 | 预算内完成 |

### D4: 优化策略

按严重程度排序优化：
1. P0: 漏报关键 bug（安全/数据丢失）
2. P1: 报告格式/可读性问题
3. P2: 误报过多的 pattern
4. P3: token 优化

## Risks / Trade-offs

| 风险 | 缓解 |
|------|------|
| 单次执行 LLM 输出不稳定 | 每个 commit 只执行一次，记录原始结果 |
| hmail-all 项目结构特殊 | Phase 1 项目上下文阶段应能自适应 |
| 部分优化可能与通用性冲突 | 优先通用优化，hmail 特有的记录为参考 |
