# 故障处理指南

当审查流程中出现异常时，按以下表格处理。**原则：任何单点故障都不应阻塞整个审查流程**。

| 故障场景 | 处理方式 |
|----------|----------|
| Phase 0 ref 验证失败 | 立即报错并给出纠正建议，不继续后续步骤 |
| Phase 0 CHANGE_TYPE 判断不确定 | 回退到 `normal`（启动全部 agent），报告中无需标注 |
| Phase 1 项目架构探索失败 | 主 agent 直接读取 `package.json`/`pom.xml` 做最小架构检测，报告中标注"⚠️ 项目架构探测不完整" |
| Phase 2 某个 subagent 超时或返回空 | 该 agent section 标注"⚠️ 此审查维度因 agent 异常未完成"，继续其余 agent，**不阻塞整个 review** |
| Phase 2 subagent Token 溢出 | 记录错误，尝试用更简短 prompt 重试一次（移除内联代码片段，改为文件路径引用）。如仍失败，标注"⚠️ 此审查维度因模型 token 限制未完成" |
| Phase 3 subagent 输出被截断 | 使用 `session_id` 继续对话，要求 agent 仅输出 issues 摘要列表。如仍截断，从已有部分提取可用信息 |
| Phase 2 影响分析 Code Graph 噪声过大 | 当 `changed_nodes > 50` 时自动降级为方法级分析（见 `agents/impact-analyzer.md` God Class 过滤逻辑） |
| Phase 2 影响分析 impacted_nodes 过多 | 当 `impacted_nodes > 100` 使用 `detail_level="minimal"`；> 300 仅保留 depth=1 直接影响者 |
| Phase 5 git blame 失败 | 回退到 `git log --pretty=format:"%an"` 获取文件级提交人，标注"行号级 blame 失败，使用文件级提交人" |
| diff 超大（>10000 行） | 仅收集 `--stat` 和按文件拆分的 diff，报告中标注"diff 过大，已按文件拆分审查" |
| 变更全部是 Tier 0-1 文件 | 跳过 Phase 2 审查，仅生成变更概览，报告中标注"本次变更不含代码文件，跳过代码审查" |
| Phase 0 工具探测/安装失败 | 降级到 LSP/Grep，不阻塞审查流程，输出错误信息和手动安装指引（参考 https://github.com/tirth8205/code-review-graph ） |
| Phase 0 token 预算估算超过模型上下文 | 按 `references/token-budget.md` 阈值切换 `BUDGET_MODE`：60%-150% → chunked；150%-400% → per-file；> 400% → abort-with-summary |
| BUDGET_MODE=abort-with-summary | 跳过 Phase 2 详细审查，仅运行 change-summarizer（基于 `--stat` + commit message）+ 主 agent 直跑的 impact-analyzer 概览，最终报告标注「⚠️ diff 过大，已降级为概览模式」 |
| Phase 3 输出截断 — 终止条件 | 最多 2 次 `background_output(full_session=true, message_limit=N)` 重拉 + 1 次 `session_id` 续问要求摘要；仍失败则停止重试，标注「⚠️ 输出收集失败，原始 task_id: [id]」并从已有部分提取最简 issue 列表，**不阻塞** Phase 4 |
| Phase 4.5 自检失败 | 一律「降级而非剔除」：缺修复建议→confidence -15；缺验证记录→confidence -25；行号超出 diff hunk 范围→标记可疑并 -25；标题相似 + 行号相邻→合并保留 confidence 更高者。所有降级动作记入报告末尾的「Phase 4.5 自检结果」段 |
