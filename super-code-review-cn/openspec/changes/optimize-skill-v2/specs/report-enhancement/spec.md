## ADDED Requirements

### Requirement: Executive Summary Section
报告 SHALL 在审查元信息之前包含 Executive Summary section，使读者在 30 秒内了解核心风险和建议行动。

字段要求：
- 变更规模: 简述(N 文件, +X/-Y 行)
- 核心变更: 一句话描述本次变更的主要目的
- 风险等级: 低/中/高 + 一句话理由
- 关键发现: N 个 Critical + N 个 Important 的一句话总结
- 建议行动: 最重要的 1-2 个下一步行动

风险等级判断规则：
- 高风险: 存在 Critical issue 或涉及认证/支付/数据删除核心路径
- 中等风险: 存在 Important issue 或影响范围 > 5 个文件
- 低风险: 仅 Minor/Low issue 且影响范围局限

#### Scenario: 有 Critical issue 的报告
- **WHEN** Phase 4 产出 2 个 Critical issue 和 1 个 Important issue
- **THEN** Executive Summary 风险等级为"高风险"，关键发现提及 2 个 Critical 的简述，建议行动指向修复 Critical 后再合入

#### Scenario: 无 issue 的小变更
- **WHEN** Phase 4 无任何 issue 且 diff 为小 diff（FAST_MODE）
- **THEN** Executive Summary 风险等级为"低风险"，建议行动为"可直接合入"

### Requirement: 风险雷达评分
报告 SHALL 在变更概览之后包含风险雷达 section，从 5 个维度对变更进行 1-10 分评估。

5 个维度：
- 安全性: 是否存在安全相关 issue 或涉及安全敏感文件
- 可靠性: 是否存在 bug/逻辑错误类 issue
- 复杂度: 变更是否引入过高复杂度（函数过长、嵌套过深）
- 测试覆盖: 新增逻辑是否有对应测试
- 影响范围: 变更波及多少外部调用方

评分来源：
- 安全性 → bug-detector 安全类 issue 数量
- 可靠性 → bug-detector + logic-simulator issue 数量
- 复杂度 → 主 agent 根据 diff 特征判断（无 issue 则给 8-10）
- 测试覆盖 → test-coverage-analyst 的覆盖评估
- 影响范围 → impact-analyzer 的 🚨/⚠️ 数量

输出格式：表格形式（维度 | 评分 | 一句话说明）

#### Scenario: 安全相关变更
- **WHEN** bug-detector 发现 1 个安全类 Critical issue
- **THEN** 安全性维度评分 ≤ 5，说明中提及该 issue

#### Scenario: 全面通过
- **WHEN** 所有 agent 均无 issue 输出
- **THEN** 5 个维度评分均 ≥ 8

### Requirement: 回归测试建议 Section
报告 SHALL 在影响范围 section 之后包含回归测试建议 section，列出建议的测试范围。

内容结构：
- "必须测试"清单: 基于 Critical/Important issue + impact-analyzer 中 🚨 标记的影响点
- "建议测试"清单: 基于 Minor issue + impact-analyzer 中 ⚠️ 标记的影响点
- 每条建议包含: 测试场景描述 + 关联的 issue/影响分析编号

生成规则：
- 每个 Critical/Important issue → 生成 1-2 条必须测试项
- 每个 🚨 影响点 → 生成 1 条必须测试项（验证该调用方仍正常工作）
- 每个 ⚠️ 影响点 → 生成 1 条建议测试项

#### Scenario: 有影响范围问题
- **WHEN** impact-analyzer 发现 `processOrder` 签名变更影响了 3 个未修改的调用方
- **THEN** 回归测试建议中包含"必须测试: processOrder 的 3 个调用方（src/checkout.ts, src/admin.ts, src/batch.ts）是否正常工作"

#### Scenario: 无 issue 无影响
- **WHEN** 无 Critical/Important issue 且 impact-analyzer 无 🚨/⚠️ 标记
- **THEN** 回归测试建议 section 内容为"无特殊回归测试要求，建议按常规流程测试变更涉及的功能"

### Requirement: Positive Feedback Section
报告 SHALL 在审查总结之前包含 Positive Feedback section，列出变更中值得肯定的实践。

内容来源：
- agent 明确输出"无问题"时附带的正面评价（如 test-coverage-analyst 的"值得肯定的测试实践"）
- 变更中体现的良好实践（如：使用了参数化查询、实现了完整的错误处理链、新功能配套了测试）

输出规则：
- 至少列出 1 条（如实在没有，写"变更内容简洁明确"）
- 最多列出 5 条（避免过度赞美降低报告严肃性）

#### Scenario: 多个正面实践
- **WHEN** 变更新增功能并配套了完整测试、使用了 Zod 验证输入、错误处理使用了 Result 类型
- **THEN** Positive Feedback 列出这 3 项

#### Scenario: 最小变更
- **WHEN** 变更仅修复了一个 typo
- **THEN** Positive Feedback 写"变更内容简洁明确，修复精准"
