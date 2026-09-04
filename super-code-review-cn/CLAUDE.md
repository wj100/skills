# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概述

本仓库包含 `super-code-review-cn`，一个面向测试工程师的全面 code review skill。支持对比分支、tag、commit 或同一分支不同版本之间的代码变更，生成「变更摘要 + 代码审查」的详细中文 Markdown 报告。

## 仓库结构

```
super-code-review-cn/
├── SKILL.md                        # Skill 入口，包含完整 workflow 定义
├── README.md                       # 用户文档
├── CLAUDE.md                       # Claude Code 引导文件（本文件）
├── evals/
│   └── evals.json                  # 评估用例（含 assertions）
├── references/
│   ├── report-template.md          # 报告输出模板（Phase 5 引用）
│   ├── bug-patterns.md             # Bug Pattern 知识库（bug-detector 引用）
│   ├── token-budget.md             # Token 预算估算参数（Phase 0 引用）
│   └── chunking-algorithm.md       # Diff 分片装箱算法（Phase 0 引用）
└── agents/
    ├── _shared-rules.md            # 所有评分 agent 共享的规则 + 职责边界
    ├── change-summarizer.md        # 变更摘要生成器（核心 agent）
    ├── impact-analyzer.md          # 全仓库影响范围分析
    ├── bug-detector.md             # Bug 检测（多视角 + Scope-Aware）
    ├── error-handling-auditor.md   # Silent failure 检测
    ├── test-coverage-analyst.md    # 测试覆盖率分析
    ├── type-design-reviewer.md     # 类型设计审查
    ├── logic-simulator.md          # 动态 dry-run + 需求对照
    └── compliance-auditor.md       # CLAUDE.md 合规检查
```

## 架构

本仓库是 Claude Code skill 定义，非应用程序。工作流程：

1. **Phase 0 — 验证 + 收集 diff**: 验证 refs、计算 merge-base、收集 commit message、运行 diff 命令、按 Tier 拆分保存到临时文件、生成 diff-index 元数据、判断小 diff 快速通道 + token 预算估算、scope 预标注 + 变更类型
2. **Phase 1 — 项目上下文**: 1 个 subagent 探索项目架构（diff 已在 Phase 0 由主 agent 直接获取）
3. **Phase 2 — 并行审查**: 动态选择 agent（正常 7 个 subagent/小 diff 3 个/test_only 2 个/config_only 2 个），agent 通过分层文件引用按需读取 diff（token 优化），支持 chunked 模式大 diff 分片消费
4. **Phase 3 — 等待**: 等待所有 agent 完成
5. **Phase 4 — Re-scoring**: False positive 过滤 + confidence re-scoring + 交叉验证（多 agent 共识加分），引用 `_shared-rules.md` 验证
6. **Phase 4.5 — 自检质量门**: 校验修复建议、重复 issue 合并、行号在 diff 范围内、验证工具调用记录存在
7. **Phase 5 — 报告**: 按文件批量 blame + 读取 `references/report-template.md` 生成报告（含 Executive Summary + 风险雷达 + 回归测试建议）+ 清理临时文件

## 使用方式

```
/super-code-review-cn <source> <target> [prd-file]
```

示例：
- Branch 对比: `/super-code-review-cn main feature-branch`
- 远程分支版本: `/super-code-review-cn origin/release-1.0 origin/release-1.1`
- 带 PRD: `/super-code-review-cn main feature-branch ./docs/prd.md`

## Confidence Scoring

| Score | Severity | 行动 |
|-------|----------|------|
| 90-100 | Critical | 必须修复 |
| 80-89 | Important | 应该修复 |
| 50-79 | Minor | 供参考 |
| 0-49 | Low | 供参考 |

## 关键设计决策

1. **agent 输出格式使用结构化 Markdown 而非 JSON** — subagent 返回 Markdown 比 JSON 更稳定
2. **false positive 过滤** — 借鉴官方 code review 插件的 re-scoring 机制
3. **前置判断** — compliance-auditor 和 type-design-reviewer 在无适用场景时快速跳过
4. **change-summarizer 和 impact-analyzer 不参与打分** — 前者是描述性 agent 不产出 issue，后者是影响分析不参与 confidence re-scoring
5. **已有问题分级降级** — 非本次变更引入的问题：非严重→confidence 上限 40；严重安全/数据问题→保留原级别但标注 [已有问题]
6. **impact-analyzer 全仓库搜索** — 对变更的方法/接口/字段使用 Grep/Glob 搜索全仓库引用，确定影响范围
7. **基于 merge-base 的精确 diff** — Phase 0 先计算 `git merge-base <source> <target>`，所有 diff/log 命令使用 `$MERGE_BASE..<target>` 而非 `<source>..<target>`
8. **Token 优化：分层文件引用** — diff 按 Tier 拆分为 3 个文件（full/code-only/with-config），agent 按职责读取对应文件；diff-index.md 提供元数据让 agent 跳过无关内容（综合节省 ~40-50% Phase 2 token）
9. **小 diff 快速通道** — 变更文件 ≤ 2 且行数 ≤ 30 时仅启动 3 个核心 agent
10. **共享规则文件** — 6 个评分 agent 的通用规则（已有问题处理、强制验证规则、输出格式）集中在 `_shared-rules.md`，单一信息源
11. **报告无 issue 双重列出** — 所有 issue 仅在「代码审查结果」按 confidence 分组列出一次，agent 专属 section 仅放补充上下文并用 `→ Issue #N` 交叉引用
12. **文件分级过滤 (Tier 0-5)** — binary/lock/文档/配置文件按 Tier 分级处理，不浪费审查资源；安全敏感文件（.env/密钥/证书）强制完整审查并标注 🔐
13. **变更类型感知** — Phase 0 判断 CHANGE_TYPE(security_related/test_only/config_only/normal)，Phase 2 动态选择 agent 子集，避免无意义的全量审查
14. **Bug Pattern 知识库** — `references/bug-patterns.md` 提供前端内存泄漏、后端阻塞、OWASP 安全等具体检测 patterns，bug-detector 按需引用
15. **Scope-Aware 检测** — 同一代码 pattern 在不同执行上下文(request handler vs 启动脚本)中严重级别不同，避免误报
16. **Phase 4 交叉验证** — 多 agent 共识加分(+10)、logic-simulator 覆盖降分(-15)、无外部调用方降级，利用多视角互相印证
17. **Commit message 利用** — 收集 commit message 供 change-summarizer(理解意图)和 logic-simulator(检测意图-实现矛盾)使用
18. **Hybrid Impact Analysis** — impact-analyzer 支持 Code Graph MCP > LSP > Grep 三级渐进式降级，Phase 0 自动探测并推荐安装 code-review-graph，兼容 codemaker 和 Claude Code
19. **Token 预算化** — Phase 0 按 `numstat` 字节 × 语言系数估算 token，决定 BUDGET_MODE(normal/chunked/per-file/abort-with-summary)，取代单一 10000 行阈值
20. **Scope 预标注** — Phase 0 在 diff-index.md 为每个 Tier 5 文件标注 scope(request_handler/startup/scheduled/test/library/unknown)，集中决策避免多 agent 分歧
21. **Phase 4.5 自检质量门** — 校验修复建议非空、重复 issue 合并、行号在 diff 范围内、validation_steps 字段存在，降级而非剔除
22. **FAST_MODE agent 调整** — 小 diff 从 change-summarizer+bug-detector+logic-simulator 改为 change-summarizer+bug-detector+error-handling-auditor，logic-simulator 性价比低
23. **强制验证规则可执行化** — _shared-rules.md 5 条规则改为「触发条件→工具调用→判定→降级」四段式，含 validation_steps 字段约定
24. **规则 6: 性能问题量化验证** — _shared-rules.md 新增规则 6，性能类 issue 必须提供理论复杂度+实际数据规模估算，否则降级至 Minor
25. **bug-patterns P-34~P-44** — 新增 Java 并发深层、AI/ML 安全、状态机、缓存/资源管理 4 类 pattern，覆盖验证中发现的漏报类型
26. **logic-simulator 状态机模式** — 新增状态机专用分析：状态枚举提取、转换矩阵构建、不可达/吸收/未定义转换检查
27. **bug-detector 噪声过滤增强** — 新增 3 条排除规则：私有方法防御性编程、零成本冗余保护、纯命名风格偏好
28. **报告建议分三级时间线** — report-template.md 建议从"优先/可选"改为"本周必须/下个迭代/可选改进"
29. **交叉验证结果透明化** — Phase 4.5 自检增加"交叉验证合并"记录，展示多 agent 共识详情
30. **merge-base 祖先边界处理** — Phase 0 步骤 5 增加 `MERGE_BASE == <target>` 判断：target 是 source 的祖先时回退到 `<source>..<target>`，避免空 diff（Batch 09 验证发现）
30. **并发感知 FAST_MODE** — FAST_MODE 条件满足时，若 diff-index 中任意文件 `has_concurrency_code=true`，额外启动 logic-simulator（4 agent 模式），确保竞态场景充分验证
31. **diff-index 并发标记** — Phase 0 步骤 11 新增 `has_concurrency_code` 列，通过关键词匹配检测 synchronized/volatile/Atomic/Lock 等并发模式
32. **bug-patterns P-45** — 新增 Netty ByteBuf wrappedBuffer 零拷贝引用导致数据污染 pattern，覆盖 buffer 复用竞态
33. **Tier 3 扩展覆盖** — Batch 7 验证发现 `*.xml`（pom.xml/logback.xml 等）、`*.gradle`/`*.gradle.kts`、`*.conf` 未被 Tier 3 覆盖，导致这些配置文件被错误归为 Tier 5 完整审查。已补充到 Tier 3 列表
34. **Ref 归一化（防止 source/target 颠倒）** — Phase 0 步骤 1 两参数模式新增 3 级归一化规则：(1) 主干分支(master/main/develop)始终作为 source(基准)，即使用户将其写在第二位；(2) 同分支两 commit 按时间戳比较，旧 commit 始终作为 source；(3) 都不命中时保持用户原始顺序。同时增加自然语言解析指导，处理"分支X对比Y"等非标准输入格式
35. **报告文件名语义化** — Phase 5 从 change-summarizer 的模块标题提取 2-3 个关键词作为文件名描述，格式改为 `{项目名}-{日期}-{简短变更描述}.md`，一眼可辨变更内容
36. **临时文件会话隔离** — 临时目录从固定 `.code-review-tmp/` 改为 `.code-review-tmp-{PID}/`，不同会话并发审查同一项目时互不冲突
37. **审查速览卡片式布局** — report-template.md 的审查速览 section 从单行 `**标签**: 值` 改为卡片式换行布局（emoji 标签独占一行 + 值另起一行 + 指标间空行分隔），提升 30 秒速览的扫读效率
38. **测试缺口 confidence 上限** — test-coverage-analyst 的"缺少测试"类 issue confidence 上限 65（Minor 组），避免通用测试缺口进入 Important/Critical 挤占审查注意力。安全/数据/支付/并发路径例外，允许突破上限

## 无构建/测试命令

本仓库是基于 markdown 的 skill 定义。没有构建、lint 或测试命令。`.md` 文件的更改在 skill 调用时立即生效。
