## ADDED Requirements

### Requirement: Commit Message 收集
Phase 0 SHALL 收集 `$MERGE_BASE..<target>` 范围内所有 commit 的 message（subject + body），写入 `.code-review-tmp/commits.md`。

格式：
```
## Commits ($MERGE_BASE..<target>)

### <short-sha> - <subject>
Author: <author-name>
Date: <date>

<body if any>

---
```

使用范围：
- change-summarizer: 读取 commits.md 作为理解变更意图的辅助信息
- logic-simulator: 读取 commits.md 检测"意图-实现矛盾"（如 commit 说 "fix race condition" 但代码无并发控制）

其余 agent 不引用此文件（控制 token）。

#### Scenario: 多 commit 分支
- **WHEN** target 分支相对 merge-base 有 5 个 commit
- **THEN** commits.md 按时间顺序列出 5 个 commit 的完整信息

#### Scenario: 意图-实现矛盾检测
- **WHEN** commit message 包含 "fix memory leak" 但 diff 中无 cleanup/dispose/removeEventListener/unsubscribe 相关代码
- **THEN** logic-simulator 将此标记为可疑点并在模拟中重点关注

### Requirement: Phase 4 交叉验证
Phase 4 re-scoring 对 confidence >= 80 的 issue SHALL 执行交叉验证，利用多 agent 结果互相印证或否定。

交叉验证规则：
1. **多 Agent 共识加分**: 如果 2 个以上 agent 对同一文件的同一行号范围(±5行)报告了相关 issue → 对该 issue confidence +10（上限 100）
2. **Logic-simulator 覆盖降分**: 如果 logic-simulator 的 dry-run 模拟明确覆盖了该代码路径且未发现问题 → confidence -15
3. **Impact 影响力调整**: 如果 impact-analyzer 显示该函数/方法无外部调用方（仅文件内部使用）→ severity 降一级（Critical→Important, Important→Minor），confidence 不变

#### Scenario: 多 agent 共识
- **WHEN** bug-detector 在 `auth.ts:45` 报告"空指针风险"(confidence 85)，error-handling-auditor 在 `auth.ts:42-48` 报告"catch 块缺失"(confidence 80)
- **THEN** 两个 issue 的 confidence 各 +10，变为 95 和 90

#### Scenario: logic-simulator 否定
- **WHEN** bug-detector 报告 `parser.ts:30` 有边界条件 bug(confidence 82)，但 logic-simulator 的模拟结果显示该函数用相同输入执行正常
- **THEN** 该 issue confidence 降为 67(82-15)，从 Important 降级为 Minor

#### Scenario: 无外部调用方
- **WHEN** bug-detector 报告 `internal/helper.ts:15` 有 Critical issue，impact-analyzer 显示 `helper` 函数仅在同文件内被调用
- **THEN** severity 从 Critical 降为 Important，confidence 保持不变

### Requirement: Agent 职责边界声明
`_shared-rules.md` SHALL 新增"职责边界"section，明确各审查 agent 的主要职责和避免重复的规则。

声明原则：
- 使用"主要负责"而非"禁止检查"——保留灵活性
- 当同一问题被两个 agent 都发现时，Phase 4 通过交叉验证合并为一个 issue

边界划分：
- 安全漏洞(注入/XSS/权限) → bug-detector 主要负责
- 异常处理质量(empty catch/silent failure) → error-handling-auditor 主要负责
- 类型安全(类型设计/不变量) → type-design-reviewer 主要负责
- 测试缺口 → test-coverage-analyst 主要负责
- 运行时行为(边界条件/竞态) → logic-simulator 主要负责
- 项目规范合规 → compliance-auditor 主要负责

#### Scenario: 重叠发现的处理
- **WHEN** bug-detector 和 error-handling-auditor 都报告了同一个 empty catch block
- **THEN** Phase 4 交叉验证识别为同一问题，合并为一个 issue（保留 confidence 更高的描述），confidence 额外 +10

#### Scenario: 职责边界外的发现
- **WHEN** type-design-reviewer 在审查类型时顺便发现了一个明显的空指针 bug
- **THEN** 该 agent 仍然报告此 issue（职责边界不禁止跨界发现），Phase 4 正常评估
