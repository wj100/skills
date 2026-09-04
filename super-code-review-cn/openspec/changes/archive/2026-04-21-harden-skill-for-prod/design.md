## Context

当前 super-code-review-cn skill 在多次未经验证的迭代后，呈现「设计上很完整、实战不稳定」的状态：

- **大 diff 上下文超限**：测试中出现 Phase 2 单 agent Read 单一 `diff-code-only.txt` 超出模型上下文上限的现象，且降级机制（"按文件拆分"）只在 Phase 0 文档中提及，下游 Phase 2 没有真正消费分片
- **误报降级文档化但难执行**：`_shared-rules.md` 的强制验证规则是文字约束，agent 在低端模型下经常"声称已验证"但其实没有调用任何工具
- **流程一致性退化**：impact-analyzer 已从 subagent 改为主 agent 直跑，但 evals.json 的多个断言仍按 8-agent 模型写

本次改动只在 skill 文档/规则层面做加固，**不引入新评估机制**（用户明确选择"纯文档/规则改进，不引入新评估"）。仍需修复 evals.json 中过期的断言以保持文档与流程一致。

## Goals / Non-Goals

**Goals:**
- 在大 diff 场景下，skill 必须能完成审查流程而不是中途崩溃；即使无法完整审查所有内容，也要降级输出可用的部分结果
- 通过把"声明性"约束改为"操作性"流程，把误报判断从"agent 自由心证"转为"明确步骤后下结论"
- 扩展 bug-patterns 的语言覆盖、修复 monorepo 与多语言 LSP 的判断盲区、对齐 evals 与 SKILL.md 的描述

**Non-Goals:**
- 不修改对外 CLI 参数和报告 section 顺序，不引入 breaking change
- 不引入新的 evaluation 机制、新的 benchmark、新的语言模型依赖
- 不重写 impact-analyzer 主 agent 直跑现状（这是 hybrid-impact-analysis 的产物，本次保留）
- 不为 bug-patterns.md 追求"全面"，只补 6 大主流语言中现有空白；剩余长尾语言交给 agent 通用知识

## Decisions

### D1: Token 预算用估算公式而非硬阈值

**决定**：Phase 0 用 `预算估算 ≈ Σ(numstat 字节 × 语言系数) / 4` 估算 token，与配置上限（默认 60% 模型上下文）对比，得出 `BUDGET_MODE ∈ {normal, chunked, per-file, abort-with-summary}`，写入 `diff-budget.md`。

**理由**：
- 之前的"10000 行"对 Java/Kotlin 等冗长语言会低估 2-3 倍
- 用 `git diff --numstat` 已收集的字节数做估算成本极低，且对二进制/超大单文件天然不敏感（已被 Tier 0/1 排除）
- 系数取经验值（如 ts/js=0.28 token/字节、java=0.35、py=0.30），允许后续调整
- 60% 留白用于 agent 自身回答 + tool result + system prompt

**Alternatives 考虑**：
- 真跑一次 tokenizer：成本高、跨模型不一致
- 单一行数阈值：当前方案，已证明不够鲁棒
- 让每个 agent 自己截断：无法保证整体可用性

### D2: Diff 分片按文件聚合，不切割单文件

**决定**：当 `BUDGET_MODE=chunked`，按文件大小贪心装箱生成 `diff-chunks/chunk-NNN.txt`，每片 ≤ 单 chunk 上限（默认 40K token 等价字节）；**单文件超上限时单独成片**且标注 `oversize=true`，不切割语义。`diff-index.md` 增加列 `chunk_id`。

**理由**：
- 切割单文件 diff 会破坏 hunk 上下文，agent 无法理解
- 文件级装箱保留语义、易合并 issue
- 极少数超大单文件（如 10000 行迁移）作为特殊片标注后由 agent 选择"摘要审查"而非完整模拟

**Alternatives 考虑**：
- 按 hunk 切：语义易丢
- 按行数等分：会跨文件碎片化

### D3: Phase 2 chunked 模式串行 + 合并

**决定**：当存在多 chunk，每个审查 agent 在 prompt 中收到 `chunks=[chunk-001, chunk-002, ...]`，agent 按 chunk 逐个 Read + 输出 issue 列表，最后 agent 自身合并去重。主 agent 不为每 chunk 启动一个 subagent（避免 N×7 爆炸）。

**理由**：
- 每个 agent 内部串行读 chunk，token 总开销与读全量 diff 接近，但避免了"单次 Read 超上限"的硬故障
- 不在主 agent 层 fan-out × chunk，是为了控制并发度和最终合并复杂度
- 同一 agent 看完所有 chunk 后能给出连贯的去重 issue 列表

**Alternatives 考虑**：
- 每 chunk 一个 subagent 实例：N×7 个 task，主 agent 合并复杂度爆炸
- 主 agent 帮 agent 切片：把上下文压力转回主 agent

### D4: 强制验证规则改为决策树 + 工具步骤

**决定**：`_shared-rules.md` 5 条规则改写为「触发条件 → 必须执行的工具调用 → 通过/不通过条件 → 降级动作」四段式，并在每条规则末尾给出可粘贴的工具调用模板（Grep / Read / lsp_find_references）。

**理由**：
- 当前文字约束在低端模型下基本被忽略，agent 直接基于 diff 文本下结论
- 决策树形式让"是否已执行验证"可以被 Phase 4 的自检步骤检查（如规则 1 要求看到 Grep 调用记录）
- 工具调用模板降低了 agent 实操门槛

**Trade-off**：每个 issue 验证耗时增加，但只对 confidence ≥ 75 的 issue 触发，整体可控。

### D5: Scope 在 Phase 0 预标注

**决定**：`diff-index.md` 新增列 `scope ∈ {request_handler, startup, scheduled, library, test, unknown}`。判定基于：
- 路径模式（routes/handlers/controllers → request_handler；scripts/migrations/init/main.* → startup；jobs/cron/scheduler → scheduled；test/spec → test）
- 函数签名启发式（含 req/res/ctx 参数 → request_handler）
- 无法判断时 `unknown`，bug-detector 需在 issue 中标注"scope 未知，按最严标准"

**理由**：scope 判断比 bug 模式匹配更确定性，集中在 Phase 0 主 agent 处可避免每个 agent 重复推理且产生分歧；同时让 Phase 4 自检可以校验 scope 的一致性。

### D6: 主 agent 减压 — 验证只读 diff-index + 局部读

**决定**：Phase 4 的"控制流验证"不再让主 agent 重读 `diff-code-only.txt`，而是：
1. 从 issue 提取 file:line
2. 用 `Read filePath offset=line-30 limit=60` 读取局部源码（不是 diff，是当前 target 的真实文件）
3. 必要时 Grep 调用方
4. 据此判断验证是否通过

**理由**：主 agent 在 Phase 2/4/5 各阶段都需要持有大量上下文，重读全 diff 很容易把自己撑爆；定向局部 Read 单次 60 行远小于完整 diff。

### D7: Phase 4.5 自检质量门

**决定**：Phase 5 报告生成前插入 Phase 4.5，主 agent 跑一组自动检查：
- 每个 Critical/Important issue 是否有非空"修复建议"
- issue 之间标题或证据相似度高（同一 file 行号差 ≤ 阈值且文本重叠）→ 合并或剔除
- issue 引用的 file:line 是否在 diff 范围内（用 `diff-index.md` 的 hunk 范围校验）
- 强制验证规则要求执行的工具调用记录是否存在（如规则 1 要求 Grep，但 issue 来源 agent 的 transcript 中无 Grep 调用 → 降 confidence 25 分）

**Trade-off**：增加一道步骤会延长总时长，但整体噪声大幅下降。失败的检查只降级不阻塞。

### D8: FAST_MODE 调整 agent 集合

**决定**：FAST_MODE 从 `change-summarizer + bug-detector + logic-simulator` 改为 `change-summarizer + bug-detector + error-handling-auditor`。

**理由**：
- logic-simulator 的 dry-run 在 ≤ 60 行的小 diff 上性价比低（典型小 diff 是 typo / 单函数小修），但耗时是 bug-detector 的 1.5 倍
- error-handling-auditor 是高频问题源（catch 块、silent failure）且对小 diff 高效
- bug-detector 仍保留覆盖大多数典型问题

### D9: Monorepo 沿路径向上查找

**决定**：Phase 1 项目上下文探测改为：对每个变更文件路径，从文件目录开始向根目录回溯，找到第一个含 `CLAUDE.md` / `package.json` / `pom.xml` / `Cargo.toml` 的目录作为该文件的"所属模块"，同一模块只收集一次规范。`context.md` 增加"子模块规范"段。

**理由**：当前只读根目录，monorepo 中 sub-package 的本地约束被忽略，导致 compliance-auditor 误报或漏报。

### D10: evals.json 修正不引入新用例

**决定**：仅修改 id 11/13/14/15 的 assertions 中过期的 agent 数量描述（"启动全部 8 agent" → "启动全部 7 个 subagent + 主 agent 直跑 impact"）；其他用例保持。

**理由**：用户明确选择不引入新评估。修正过期描述是为了保持文档自洽，不属于"新增评估"。

## Risks / Trade-offs

- **R1: Token 估算不准** → 估算系数错误可能导致明明可以一次 Read 完的 diff 被误判为 chunked。**Mitigation**：保留 `BUDGET_MODE=normal` 作为默认，仅在估算 > 60% 上限时切到 chunked；首次切换时在报告中标注估算值，用户可观察是否合理。
- **R2: chunked 模式延长 Phase 2** → 单 agent 内部串行读多 chunk，时长 ≈ 全量 +20%。**Mitigation**：仅在 `BUDGET_MODE != normal` 时启用，对中小 diff 无影响。
- **R3: 决策树规则增加 agent 工作量** → 强制验证导致 confidence ≥ 75 的 issue 每个都要工具调用。**Mitigation**：仅对 confidence ≥ 75 触发，且工具调用是局部的（Grep + 单文件 Read）。
- **R4: Scope 启发式判错** → 路径模式可能在不规范项目中失效。**Mitigation**：判错时回退到 `unknown` 并按最严标准，至少不会产生 false negative。
- **R5: Phase 4.5 误删真实 issue** → 自检判定"重复"时可能合并掉本应保留的两个独立问题。**Mitigation**：合并时保留 confidence 较高的描述，且只合并标题相似度 > 0.8 + 行号差 ≤ 5 的；保守阈值。
- **R6: 文档体量膨胀** → SKILL.md 已 458 行，再加 token 预算/chunk/Phase 4.5 描述会逼近上限。**Mitigation**：把 token 预算估算细节、chunk 装箱算法等迁到 `references/` 单独文件，SKILL.md 主体保持流程级表述。

## Migration Plan

由于 skill 是无状态的 markdown 集合，"迁移"等同于按依赖顺序更新文件：

1. 先更新 `references/` 下新建/扩展的文件（不影响现有流程）
2. 再更新 `agents/_shared-rules.md` 和 `agents/bug-detector.md`（agent 单独可用）
3. 最后更新 `SKILL.md`（流程编排，依赖前两步的产物）
4. 同步修正 `evals/evals.json`、`README.md`、`CLAUDE.md`

回滚策略：openspec change 本身就是隔离的，未 archive 前对线上 skill 无影响；如发现问题可直接停止 apply。

## Open Questions

- **Q1**：token 系数的具体取值是否需要在 first-run 时打印估算值供用户校准？默认值取主流模型经验值即可，标注为可调
- **Q2**：Phase 4.5 自检失败的 issue 是降级（confidence -25）还是直接剔除？倾向降级（保留可见性，让人工决定）
- **Q3**：chunked 模式下是否需要"最重要的 chunk 优先审查"机制？暂不引入，按文件原始顺序处理；如确实有大 diff 高频出现可后续迭代
