## 1. Token 优化：Per-Tier Diff 拆分 + Index 生成

- [ ] 1.1 修改 SKILL.md Phase 0 步骤 7：在生成 diff 后，增加按 Tier 拆分逻辑，生成 `diff-full.txt`、`diff-code-only.txt`、`diff-with-config.txt` 三个文件
- [ ] 1.2 修改 SKILL.md Phase 0：新增步骤"生成 diff-index.md"，定义元数据字段（文件路径/Tier/行数/has_type_definitions/has_error_handling/has_async_code/has_public_api_change/is_test_file）及关键词匹配规则
- [ ] 1.3 修改 SKILL.md Phase 2 的"Token 优化：文件引用替代 prompt 嵌入"section：更新 agent-diff 文件映射表（change-summarizer→diff-full.txt, compliance→diff-with-config.txt, 其余→diff-code-only.txt）
- [ ] 1.4 修改各 agent .md 文件的"输入获取"section：将 diff 文件引用从统一的 `diff.txt` 改为对应的分层 diff 文件，增加"先读 diff-index.md 判断是否有相关内容"的指令

## 2. Token 优化：变更类型感知的动态 Agent 选择

- [ ] 2.1 修改 SKILL.md Phase 0：在步骤 9（FAST_MODE 判断）之后新增步骤 10"CHANGE_TYPE 判断"，定义判断规则（security_related > test_only > config_only > normal）
- [ ] 2.2 修改 SKILL.md Phase 2 开头：新增 CHANGE_TYPE 对 agent 选择的影响矩阵（在 FAST_MODE 判断之后叠加），明确 FAST_MODE 优先级高于 CHANGE_TYPE
- [ ] 2.3 修改 SKILL.md Phase 2 的 agent 表格：增加"启动条件"列，标注每个 agent 在哪些 CHANGE_TYPE 下启动

## 3. Bug Pattern 知识库

- [ ] 3.1 创建 `references/bug-patterns.md`：编写前端内存泄漏 patterns（React/Vue/Angular 各 2-3 个，含反面+正面代码示例）
- [ ] 3.2 在 `references/bug-patterns.md` 中补充后端阻塞 patterns（Node.js/Java/Python 各 2-3 个，含 scope 判断规则）
- [ ] 3.3 在 `references/bug-patterns.md` 中补充 OWASP Top 10 安全 patterns（选取 A01-A04 + A07 共 5 项，每项 1-2 个具体检测模式）
- [ ] 3.4 控制 `references/bug-patterns.md` 总行数 ≤ 150 行，精简描述

## 4. Bug-detector Agent 增强

- [ ] 4.1 修改 `agents/bug-detector.md`：在"输入获取"section 新增 `references/bug-patterns.md` 文件路径引用
- [ ] 4.2 修改 `agents/bug-detector.md`：新增"视角 4: Scope-Aware 检测"section，定义 scope 分类（request_scope/startup_scope/scheduled_scope/test_scope）和对应的 severity 调整规则
- [ ] 4.3 修改 `agents/bug-detector.md`：在"视角 1: 浅层快速扫描"中新增安全漏洞细化 checklist（SQL注入/XSS/IDOR/Mass Assignment/JWT 验证），替代当前笼统的"安全漏洞"描述
- [ ] 4.4 在 SKILL.md Phase 2 中增加 security_related 模式下 bug-detector 额外指令的说明

## 5. 报告模板增强

- [ ] 5.1 修改 `references/report-template.md`：在审查元信息之前新增 `📋 审查速览` section（Executive Summary），定义固定字段和风险等级判断规则
- [ ] 5.2 修改 `references/report-template.md`：在变更概览之后新增 `🎯 风险评估` section（风险雷达表格），定义 5 维评分规则和来源
- [ ] 5.3 修改 `references/report-template.md`：在影响范围 section 之后新增 `🧪 建议回归测试范围` section，定义"必须测试"/"建议测试"的生成规则
- [ ] 5.4 修改 `references/report-template.md`：在审查总结之前新增 `✅ 值得肯定的实践` section（Positive Feedback），定义内容来源和数量限制
- [ ] 5.5 修改 SKILL.md Phase 5 的报告生成描述：说明新增 section 的数据来源（Executive Summary 由主 agent 综合，风险雷达由主 agent 根据各 agent 结果打分，回归测试由 Phase 4 结果+impact 结果生成）

## 6. 过程增强：Commit Message 收集

- [ ] 6.1 修改 SKILL.md Phase 0：在步骤 7（diff 命令）之前新增 commit message 收集命令 `git log --format="..." $MERGE_BASE..<target>`，输出写入 `.code-review-tmp/commits.md`
- [ ] 6.2 修改 `agents/change-summarizer.md` 的"输入获取"section：新增 commits.md 文件引用，说明"如有 commit message 可作为理解变更意图的辅助，但以 diff 实际内容为准"
- [ ] 6.3 修改 `agents/logic-simulator.md` 的"输入获取"section：新增 commits.md 文件引用，说明"检查 commit 声明的意图与实际代码是否一致"

## 7. 过程增强：Phase 4 交叉验证

- [ ] 7.1 修改 SKILL.md Phase 4：在"评估标准"之后新增"交叉验证规则"section，定义 3 条规则（多 agent 共识加分/logic-sim 覆盖降分/impact 影响力调整）
- [ ] 7.2 修改 SKILL.md Phase 4：新增"重叠 issue 合并"规则——当多个 agent 对同一位置报告相关 issue 时，合并为一个 issue 并提升 confidence

## 8. 过程增强：Agent 职责边界

- [ ] 8.1 修改 `agents/_shared-rules.md`：新增"## 职责边界"section，声明各 agent 的"主要负责"领域和重叠处理规则
- [ ] 8.2 确认 _shared-rules.md 中职责声明用"主要负责"措辞而非"禁止"，保留跨界发现的灵活性

## 9. 配套更新

- [ ] 9.1 修改 SKILL.md Phase 5 的临时文件清理列表：确认新增文件（diff-code-only.txt/diff-with-config.txt/diff-index.md/commits.md）都在清理范围内
- [ ] 9.2 修改 SKILL.md 故障处理表格：新增"CHANGE_TYPE 判断不确定时回退到 normal"的故障处理条目
- [ ] 9.3 修改 CLAUDE.md：更新仓库结构说明（新增 references/bug-patterns.md），更新"关键设计决策"列表（新增 token 优化、变更类型感知、交叉验证相关条目）
- [ ] 9.4 修改 evals/evals.json：新增评估用例覆盖 test_only/config_only/security_related 的动态 agent 选择行为
- [ ] 9.5 修改 README.md：更新工作流图、报告结构说明、agent 表格（反映新能力）
