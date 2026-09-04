## 1. References 层基础准备（无依赖，可优先做）

- [x] 1.1 在 `references/` 新建 `token-budget.md`：定义语言-字节-token 系数表（ts/js/py/java/kotlin/go/rust/c/cpp/csharp/swift 11 种）、估算公式、`BUDGET_MODE` 阈值（60% / 150% / 400%）、单 chunk 上限默认值（40K token 等价字节）
- [x] 1.2 在 `references/` 新建 `chunking-algorithm.md`：描述按文件贪心装箱算法、超大单文件处理（oversize 标记）、chunk_id 命名规则、`diff-chunks/chunk-NNN.txt` 文件命名约定
- [x] 1.3 扩展 `references/bug-patterns.md`：新增 C/C++ 段落（buffer overflow / UAF / 未初始化 ≥ 3 个）、Rust 段落（unwrap 滥用 / Mutex 跨 await / unsafe aliasing ≥ 3 个）、Kotlin 段落（!! 强解 / runBlocking / GlobalScope.launch ≥ 3 个）、Swift 段落（force unwrap / retain cycle / async 内同步 I/O ≥ 3 个）、.NET/C# 段落（async void / IDisposable / .Result 死锁 ≥ 3 个），保持现有 P-01~P-18 编号不变，新增按 P-19 起编号
- [x] 1.4 更新 `references/report-template.md`：在审查总结表后新增"Phase 4.5 自检结果"段落占位（合并 N、降级 M、可疑 K）；在"代码审查结果"section 加入"issue 总数 > 50 时 Low Confidence 组使用 `<details>` 折叠"的格式说明
- [x] 1.5 更新 `references/error-handling.md`：补充"Phase 3 截断恢复终止条件（最多 2 次重拉 + 1 次 session_id 续问）"、"Phase 4.5 自检失败的处理（降级而非剔除）"、"BUDGET_MODE=abort-with-summary 时跳过 Phase 2 的处理"

## 2. Agents 层规则与 scope 字段对接

- [x] 2.1 重写 `agents/_shared-rules.md` 的「强制验证规则」段：5 条规则均改为「触发条件 → 必须执行的工具调用（含可粘贴模板）→ 通过/不通过判定 → 降级动作」四段式；增加新段落「验证记录字段约定」要求 issue 输出包含 `validation_steps: [...]`
- [x] 2.2 在 `agents/_shared-rules.md` 增加「Scope 使用约定」段：说明所有 scope-aware 判断 SHALL 直接读取 `diff-index.md` 的 scope 列、unknown 时按 request_handler 最严标准、test 自动降为最低
- [x] 2.3 更新 `agents/bug-detector.md`：移除"如何判断 scope"启发式段落，改为"读取 diff-index.md 的 scope 列即可"；保留 scope→severity 调整表
- [x] 2.4 在 `agents/_shared-rules.md` 输出格式段补充：所有 issue 必填字段新增 `validation_steps`（confidence ≥ 75 时必填，列出实际调用的工具和返回摘要），用于 Phase 4.5 校验

## 3. SKILL.md Phase 0 改造（token 预算 + scope 预标注 + 分片）

- [x] 3.1 在 SKILL.md Phase 0 的"文件分级过滤"步骤后插入新步骤"7.5 Token 预算估算"：基于 `git diff --numstat` 字节数 × 语言系数估算总 token，与配置上限比较得出 `BUDGET_MODE`，写入 `.code-review-tmp/diff-budget.md`，引用 `references/token-budget.md`
- [x] 3.2 修改 SKILL.md Phase 0 步骤 8 "运行 diff 命令"：当 `BUDGET_MODE=chunked` 或 `per-file` 时，按 `references/chunking-algorithm.md` 生成 `.code-review-tmp/diff-chunks/chunk-NNN.txt` 分片文件，单文件超上限时单独成片并标注 oversize
- [x] 3.3 修改 SKILL.md Phase 0 步骤 10 "生成 diff-index.md"：表头新增 `chunk_id` 列、`scope` 列；scope 判定按"路径模式 > 函数签名启发式 > unknown"，路径模式包含 routes/handlers/controllers/api → request_handler、scripts/migrations/init/main → startup、jobs/cron/scheduler → scheduled、test/spec → test
- [x] 3.4 修改 SKILL.md Phase 0 步骤 11 "FAST_MODE 判断"：移除对 logic-simulator 的引用；FAST_MODE 命中时启动的 agent 调整为 change-summarizer + bug-detector + error-handling-auditor
- [x] 3.5 修改 SKILL.md Phase 0 步骤 13 "LSP 探测"：先按扩展名统计 Tier 5 文件主导语言，选取主导语言任一文件作为探测样本；多语言项目（最多语言占比 < 60%）对前两种语言均探测一次

## 4. SKILL.md Phase 1 改造（Monorepo 上下文 + context.md 时序）

- [x] 4.1 重写 SKILL.md Phase 1 项目上下文段：探索流程改为"对每个变更文件路径向上回溯找最近的 CLAUDE.md/AGENTS.md/package.json/pom.xml/Cargo.toml/go.mod"，对每个识别到的 sub-package 单独记录规范摘要
- [x] 4.2 在 Phase 1 末尾追加约定：将 sub-package 规范写入 `context.md` 的"## 子模块规范"段，每个 sub-package 一节
- [x] 4.3 在 SKILL.md Phase 0 步骤 9 处明确 `context.md` 写入时序的 3 个阶段（创建空骨架 → Phase 0 末尾追加 IMPACT_TOOL/CHANGE_TYPE/BUDGET_MODE/scope 概览 → Phase 1 追加架构和子模块规范），消除当前文档中的隐性歧义

## 5. SKILL.md Phase 2 改造（chunked 迭代消费）

- [x] 5.1 在 SKILL.md Phase 2 "Token 优化：分层文件引用替代 prompt 嵌入"段后新增"chunked 模式 prompt 构造"段：`BUDGET_MODE != normal` 时，agent prompt 列出 `chunks=[chunk-001.txt, chunk-002.txt, ...]`，要求 agent 按顺序逐个 Read 并在最终输出中合并去重
- [x] 5.2 在 Phase 2 "Subagent 数量"段补充约定：主 agent SHALL NOT 为每个 chunk 启动独立 subagent 实例，task 总数始终为 agent 数（M），不是 N×M
- [x] 5.3 修改 Phase 2 影响范围分析段：`BUDGET_MODE=abort-with-summary` 时跳过完整 Phase 2，仅执行 change-summarizer（用 commit message + --stat）+ impact-analyzer 概览，并在最终报告标注降级

## 6. SKILL.md Phase 3 改造（截断恢复终止条件）

- [x] 6.1 修改 SKILL.md Phase 3 "输出收集优化"段：明确终止条件「最多 2 次 `background_output(full_session=true, message_limit=N)` 重拉 + 1 次 `session_id` 续问」，仍失败则停止重试
- [x] 6.2 在 Phase 3 末尾追加：失败兜底为"⚠️ 输出收集失败，原始 task_id: [id]"标注 + 从已有部分输出提取最简 issue 列表，**不阻塞** Phase 4

## 7. SKILL.md Phase 4 改造（主 agent 减压 + 共识半径动态化）

- [x] 7.1 重写 SKILL.md Phase 4 "控制流验证"段：禁止主 agent 重读完整 diff；改为定向局部 Read（`Read filePath offset=line-30 limit=60`）+ 必要时 Grep 调用方
- [x] 7.2 修改 Phase 4 "交叉验证 — 多 Agent 共识加分"规则 1：行号匹配半径改为动态计算（短文件 < 200 行 → ±10；长文件 > 1000 行 → ±3；其余 ±5；至少一方 Critical 时 +5）

## 8. SKILL.md Phase 4.5 新增（自检质量门）

- [x] 8.1 在 Phase 4 之后、Phase 5 之前插入完整 "Phase 4.5: 自检质量门"段，按 `specs/false-positive-suppression/spec.md` 中的 5 个 scenario 列出每项检查规则、降级幅度（confidence -15 / -25 / 合并 / 标记可疑）
- [x] 8.2 在 Phase 4.5 末尾约定：自检结果以简短 footer 段附在主报告末尾，格式 `Phase 4.5 自检：合并 N 条、降级 M 条、标记可疑 K 条`

## 9. SKILL.md Phase 5 改造（输出截断保护）

- [x] 9.1 在 SKILL.md Phase 5 Step 2 报告生成段插入"输出软上限"规则：单 issue 证据 ≤ 30 行（超出时截断并标注）、单 issue 总长 ≤ 80 行
- [x] 9.2 在 Phase 5 报告生成段插入"大量 issue 折叠"规则：issue 总数 > 50 时 Low Confidence 组使用 markdown `<details>` 折叠详情
- [x] 9.3 在 Phase 5 报告生成段插入"增量写入"规则：issue 总数 > 100 或 `BUDGET_MODE=per-file` 时先写骨架（Executive Summary + 元信息 + 变更概览）到目标文件，再分组追加内容

## 10. SKILL.md "核心原则"与 README 同步

- [x] 10.1 在 SKILL.md 末尾"核心原则"列表新增 3 条：「Token 预算化（按字节估算决定 normal/chunked/per-file/abort-with-summary）」「Scope 预标注（Phase 0 集中判定避免 agent 分歧）」「自检质量门（Phase 4.5 校验修复建议、重复、行号、验证记录）」
- [x] 10.2 同步更新 `README.md` 的"工作流程"段（新增 Phase 4.5 + chunked 模式说明）和"核心原则"段（同 10.1）
- [x] 10.3 同步更新 `CLAUDE.md` 的"架构"段（标注 Phase 4.5 和 chunked 模式新增）

## 11. evals.json 断言修正（不引入新用例）

- [x] 11.1 修正 `evals/evals.json` id=11 的 assertions：将"type-design-reviewer 快速跳过"等表述与 SKILL.md 现状对齐，删除任何"启动全部 8 agent"措辞
- [x] 11.2 修正 id=13 (test_only) 的 assertions："仅启动 change-summarizer + test-coverage-analyst" 保留；"报告中审查 Agent 数显示为 N"中的 N 改为 3（含主 agent 直跑 impact）
- [x] 11.3 修正 id=14 (config_only) 的 assertions：N 改为 3（含主 agent 直跑 impact）
- [x] 11.4 修正 id=15 (security_related) 的 assertions：将"启动全部 8 agent"改为"启动全部 7 个 subagent + 主 agent 直跑 impact-analyzer"
- [x] 11.5 检查 id=9 (FAST_MODE) 的 assertions 与第 3.4 任务一致："仅启动 change-summarizer + bug-detector + logic-simulator"改为"仅启动 change-summarizer + bug-detector + error-handling-auditor"，"报告中审查 Agent 数显示为 3"改为 4（含主 agent 直跑 impact）

## 12. 一致性收尾验证

- [x] 12.1 全文检查 SKILL.md，确认所有 "8 agent" / "8 个 subagent" 措辞已与 "7 subagent + 主 agent 直跑 impact" 模型对齐
- [x] 12.2 全文检查 SKILL.md，确认 BUDGET_MODE 与 FAST_MODE 与 CHANGE_TYPE 三者优先级表述清晰且一致（建议优先级：abort-with-summary > FAST_MODE > CHANGE_TYPE > BUDGET_MODE 内的 chunked/per-file 分支）
- [x] 12.3 跑一次 `openspec validate harden-skill-for-prod` 确认无 schema 错误
- [x] 12.4 跑一次 `openspec validate --strict` 全量验证保证仓库内 spec 一致性
