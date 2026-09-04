## ADDED Requirements

### Requirement: bug-patterns.md 多语言扩展

`references/bug-patterns.md` SHALL 在现有前端/后端/安全/框架段落基础上，新增 C/C++、Rust、Kotlin、Swift、.NET/C# 段落，每语言至少 3 个高发 patterns。每个 pattern 必须包含：触发条件、错误示例、修复示例、严重级别。

#### Scenario: C/C++ patterns

- **WHEN** 阅读更新后的 bug-patterns.md C/C++ 段落
- **THEN** SHALL 至少包含 buffer overflow（如 strcpy、未检查 size 的 memcpy）、use-after-free（free 后继续使用指针）、未初始化变量使用三类 patterns

#### Scenario: Rust patterns

- **WHEN** 阅读 Rust 段落
- **THEN** SHALL 至少包含 unwrap/expect 在生产代码中的滥用、Mutex 跨 await 死锁、unsafe 块中违反 aliasing 规则三类

#### Scenario: Kotlin patterns

- **WHEN** 阅读 Kotlin 段落
- **THEN** SHALL 至少包含 `!!` 强解 null 在可空类型上、`runBlocking` 在协程作用域内调用、`GlobalScope.launch` 导致协程泄漏三类

#### Scenario: Swift patterns

- **WHEN** 阅读 Swift 段落
- **THEN** SHALL 至少包含 force unwrap (`!`)、闭包内强引用 self 导致 retain cycle、async 函数中调用同步 I/O 三类

#### Scenario: .NET/C# patterns

- **WHEN** 阅读 .NET/C# 段落
- **THEN** SHALL 至少包含 `async void` 用于非事件处理、IDisposable 未在 using 中、`.Result/.Wait()` 在 async 上下文中导致死锁三类

### Requirement: Monorepo 沿路径向上查找

Phase 1 项目上下文探测 SHALL 改为：对每个变更文件路径，从文件目录开始向根目录回溯，找到第一个含 `CLAUDE.md` / `AGENTS.md` / `package.json` / `pom.xml` / `Cargo.toml` / `go.mod` 的目录作为该文件的"所属模块"。同一模块仅收集一次规范信息，最终写入 `context.md` 的"子模块规范"段。

#### Scenario: 单模块项目兼容

- **WHEN** 所有变更文件向上回溯均落到同一根目录
- **THEN** 行为等同于现有方案，`context.md` 中"子模块规范"段仅包含一条记录

#### Scenario: Monorepo 多模块识别

- **WHEN** 变更文件分布在多个 sub-package（每个 sub-package 含独立的构建配置或 CLAUDE.md）
- **THEN** `context.md` 的"子模块规范"段 SHALL 为每个 sub-package 单独记录其根路径和规范摘要，compliance-auditor 在审查每个文件时使用其所属 sub-package 的规范

#### Scenario: Sub-package 缺失规范时回退

- **WHEN** 某 sub-package 没有自己的 CLAUDE.md 但根目录有
- **THEN** 该 sub-package 的规范 SHALL 回退使用根目录 CLAUDE.md，并在记录中标注"继承自根"

### Requirement: 多语言 LSP 探测策略

Phase 0 步骤 13 的 LSP 探测 SHALL 改为基于变更文件主导语言选择代表文件，而非取首个文件。

#### Scenario: 按主导语言选代表文件

- **WHEN** Phase 0 准备探测 LSP 可用性
- **THEN** 主 agent SHALL 先按扩展名统计 Tier 5 中各语言的文件数量，选取数量最多的语言中的任一文件作为 LSP 探测样本

#### Scenario: 多语言项目分别探测

- **WHEN** 变更文件涵盖 ≥ 2 种语言且无任何语言占主导（最多语言文件数 < 总数的 60%）
- **THEN** 主 agent SHALL 对前两个语言的代表文件分别探测 LSP，只要任一探测成功即标记 `IMPACT_TOOL=lsp`

### Requirement: 流程一致性修复 — context.md 写入时序

`.code-review-tmp/context.md` 的写入时序 SHALL 在 SKILL.md 中明确分阶段说明，避免前后描述冲突。

#### Scenario: 三阶段写入

- **WHEN** Phase 0 开始执行
- **THEN** SKILL.md SHALL 描述 context.md 的写入顺序为：
  1. Phase 0 步骤 9 创建空骨架文件（仅占位符）
  2. Phase 0 步骤 12-13 末尾追加 `CHANGE_TYPE`、`IMPACT_TOOL`、`BUDGET_MODE`、scope 概览
  3. Phase 1 完成后追加项目架构、技术栈、CLAUDE.md/sub-package 规范摘要、PRD 摘要

### Requirement: 流程一致性修复 — FAST_MODE agent 集合

FAST_MODE 启动的 3 个 subagent SHALL 调整为 `change-summarizer + bug-detector + error-handling-auditor`，移除 logic-simulator。

#### Scenario: FAST_MODE 命中时启动的 agent

- **WHEN** Phase 0 判定 `FAST_MODE=true`
- **THEN** Phase 2 SHALL 仅启动 change-summarizer、bug-detector、error-handling-auditor 三个 subagent

#### Scenario: 报告中 agent 数量

- **WHEN** FAST_MODE 模式下 Phase 5 生成报告元信息
- **THEN** "审查 Agent 数"字段 SHALL 显示为 4（含主 agent 直跑的 impact-analyzer）

### Requirement: 流程一致性修复 — evals.json 断言

`evals/evals.json` 中所有涉及 agent 数量的断言 SHALL 与"impact-analyzer 由主 agent 直跑、subagent 数为 7"的现状一致。

#### Scenario: id 11 配置变更用例

- **WHEN** 阅读 id=11 用例的 assertions
- **THEN** SHALL 不含"启动全部 8 agent"或类似过期描述，且 agent 数表述与 SKILL.md 一致

#### Scenario: id 13 test_only 用例

- **WHEN** 阅读 id=13 用例的 assertions
- **THEN** "审查 Agent 数显示为 N"中的 N SHALL 为 3（change-summarizer + test-coverage-analyst + 主 agent 直跑 impact）

#### Scenario: id 14 config_only 用例

- **WHEN** 阅读 id=14 用例的 assertions
- **THEN** "审查 Agent 数显示为 N"中的 N SHALL 为 3（change-summarizer + compliance-auditor + 主 agent 直跑 impact）

#### Scenario: id 15 security_related 用例

- **WHEN** 阅读 id=15 用例的 assertions
- **THEN** SHALL 描述为"启动全部 7 个 subagent + 主 agent 直跑 impact-analyzer"，而非"启动全部 8 agent"
