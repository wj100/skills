## ADDED Requirements

### Requirement: Token 预算估算

skill SHALL 在 Phase 0 中，基于 `git diff --numstat` 输出的字节数和文件扩展名映射的语言系数，估算本次审查 diff 占用的 token 数量，并与配置上限（默认为模型上下文的 60%）对比，写入 `.code-review-tmp/diff-budget.md`，得出 `BUDGET_MODE` 取值范围 `{normal, chunked, per-file, abort-with-summary}`。

#### Scenario: 中小 diff 命中 normal 模式

- **WHEN** 估算 token 数 ≤ 上下文上限的 60%
- **THEN** `BUDGET_MODE=normal`，Phase 2 行为保持现有方案不变（agent 直接 Read 单一 diff 文件）

#### Scenario: 大 diff 命中 chunked 模式

- **WHEN** 估算 token 数在上下文上限 60%-150% 之间
- **THEN** `BUDGET_MODE=chunked`，Phase 0 后续步骤生成 `diff-chunks/chunk-NNN.txt` 分片文件

#### Scenario: 超大 diff 命中 per-file 模式

- **WHEN** 估算 token 数在上下文上限 150%-400% 之间
- **THEN** `BUDGET_MODE=per-file`，每个变更文件单独成一个 chunk，agent 必须按文件迭代审查

#### Scenario: 不可处理的 diff 命中 abort-with-summary

- **WHEN** 估算 token 数 > 上下文上限的 400%
- **THEN** `BUDGET_MODE=abort-with-summary`，跳过 Phase 2 详细审查，仅生成包含变更概览、变更摘要（基于 `--stat` 和 commit message）的最小报告，并在报告中明确标注"diff 过大，已降级为概览模式"

#### Scenario: token 系数可配置

- **WHEN** SKILL.md 中定义了语言-字节-token 系数表
- **THEN** 该表 SHALL 作为可在 references/ 中调整的参数存在，至少覆盖 ts/js/py/java/kotlin/go/rust/c/cpp/csharp/swift 11 种主流语言

### Requirement: Diff 分片机制

当 `BUDGET_MODE=chunked` 或 `per-file` 时，Phase 0 SHALL 按文件级粒度生成分片 diff 文件，每个分片大小 ≤ 单 chunk 上限（默认 40K token 等价字节），且**不可切割单个文件的 diff**（保留 hunk 上下文完整）。`diff-index.md` SHALL 记录每个文件所属的 `chunk_id`。

#### Scenario: 文件级贪心装箱

- **WHEN** `BUDGET_MODE=chunked` 且存在多个变更文件
- **THEN** 按文件大小贪心装箱，每个 chunk 包含若干完整文件 diff，单文件不被切割

#### Scenario: 超大单文件单独成片并标注

- **WHEN** 某个变更文件的 diff 单独超过单 chunk 上限
- **THEN** 该文件单独成一个 chunk，并在 `diff-index.md` 对应行标注 `oversize=true`，agent 看到 `oversize=true` 时 SHALL 选择"摘要审查"策略而非完整 dry-run

#### Scenario: 索引追踪 chunk 归属

- **WHEN** 任意 chunk 模式下生成分片
- **THEN** `diff-index.md` SHALL 增加 `chunk_id` 列，每个 Tier 4-5 文件均有对应的 chunk_id 记录

### Requirement: Phase 2 chunked 迭代消费

当存在多个 chunk 时，每个审查 agent SHALL 在 prompt 中收到完整的 `chunks` 列表，并按 chunk 顺序逐个 Read + 输出 issue，最后在自身上下文内合并去重；主 agent SHALL NOT 为每个 chunk 启动独立的 subagent 实例（避免 N×agent 数的 task fan-out 爆炸）。

#### Scenario: 单 agent 串行读多 chunk

- **WHEN** `BUDGET_MODE` 为 chunked 或 per-file
- **THEN** 每个 agent 的 prompt 中明确列出所有 chunk 路径，agent 按列表顺序逐个 Read，并在最终输出中将跨 chunk 的相似 issue 合并为一条

#### Scenario: 主 agent 不按 chunk fan-out

- **WHEN** 存在 N 个 chunk 和 M 个审查 agent
- **THEN** 主 agent 启动的 task 总数仍为 M（每个 agent 一个 task），不是 N×M

### Requirement: 主 agent 减压

Phase 4 的控制流验证 SHALL NOT 由主 agent 重新读取完整 diff 文件，而是基于 issue 提取的 file:line 进行**定向局部 Read**（默认窗口 ≤ 60 行），必要时配合 Grep 工具搜索调用方。

#### Scenario: 验证只读局部源码

- **WHEN** Phase 4 主 agent 需要验证 confidence ≥ 75 的 issue
- **THEN** 主 agent SHALL 使用 `Read filePath offset=line-30 limit=60` 读取局部目标文件源码而非 Read 全量 `diff-code-only.txt`

#### Scenario: 调用链追踪用 Grep

- **WHEN** 验证规则要求追踪某符号的调用方
- **THEN** 主 agent SHALL 使用 Grep 工具按符号名搜索，**不要求**重新读取 diff

### Requirement: 报告输出截断保护

Phase 5 报告生成 SHALL 对每条 issue 描述/证据片段做软上限（单 issue 证据片段 ≤ 30 行、单 issue 总长 ≤ 80 行），且在 issue 总数 > 50 时启用"折叠 Low Confidence 组"模式（仅在报告中显示标题和文件位置，详细描述折叠为 collapsible block）。

#### Scenario: 单 issue 软上限

- **WHEN** 某个 issue 的证据片段超过 30 行
- **THEN** Phase 5 SHALL 截断到 30 行并标注"... (证据片段已截断，原始 N 行)"

#### Scenario: 大量 issue 折叠 Low Confidence

- **WHEN** Phase 4 输出的 issue 总数 > 50
- **THEN** Phase 5 SHALL 在 Low Confidence 组使用 markdown collapsible 块包裹详细描述，仅在外层显示"💬 Low: N 个低置信问题（点击展开）"

#### Scenario: 极端场景增量写入

- **WHEN** issue 总数 > 100 或 `BUDGET_MODE=per-file`
- **THEN** Phase 5 SHALL 先写入报告骨架（Executive Summary + 元信息 + 变更概览）到磁盘，再分组追加内容，避免一次性拼装超大字符串

### Requirement: Phase 3 截断恢复终止条件

Phase 3 收集 subagent 输出的截断恢复链 SHALL 有显式终止条件，避免无限重试。

#### Scenario: 重试上限

- **WHEN** subagent 输出被截断
- **THEN** 主 agent SHALL 最多尝试 2 次 `background_output(full_session=true, message_limit=N)` 重新拉取 + 1 次 `session_id` 续问，仍失败则停止

#### Scenario: 失败兜底为 issue 摘要表

- **WHEN** 上述重试链全部失败
- **THEN** 报告中对应 agent section SHALL 标注"⚠️ 输出收集失败，原始 task_id: [id]"，并尝试从已有部分输出（如 task summary）提取最简 issue 列表，**不阻塞**整个报告生成
