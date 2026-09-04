## ADDED Requirements

### Requirement: Per-Tier Diff 文件生成
Phase 0 SHALL 根据文件 Tier 分级生成多个 diff 文件，供不同 agent 按需读取。

生成规则：
- `diff-full.txt`: 包含 Tier 1-5 所有文件的 diff（排除 Tier 0）
- `diff-code-only.txt`: 仅包含 Tier 4(安全敏感) + Tier 5(源代码) 文件的 diff
- `diff-with-config.txt`: 包含 Tier 3(配置) + Tier 4 + Tier 5 文件的 diff

Agent 与 diff 文件的映射：
- change-summarizer → diff-full.txt
- compliance-auditor → diff-with-config.txt
- bug-detector, error-handling-auditor, test-coverage-analyst, type-design-reviewer, logic-simulator, impact-analyzer → diff-code-only.txt

#### Scenario: 中等 diff 含配置文件和代码文件
- **WHEN** diff 包含 3 个 Tier 3 配置文件和 10 个 Tier 5 代码文件
- **THEN** diff-full.txt 包含全部 13 个文件的 diff；diff-code-only.txt 仅包含 10 个代码文件的 diff；diff-with-config.txt 包含全部 13 个文件的 diff

#### Scenario: diff 仅含代码文件
- **WHEN** diff 中所有文件均为 Tier 5
- **THEN** 三个 diff 文件内容相同（但仍须全部生成以保持 agent prompt 引用的一致性）

### Requirement: diff-index 元数据索引生成
Phase 0 SHALL 生成 `diff-index.md` 文件，包含每个变更文件的结构化元数据，供 agent 判断是否需要读取该文件的 diff。

元数据字段（每文件一行表格）：
- 文件路径
- Tier 等级 (0-5)
- 增加行数 / 删除行数
- has_type_definitions: 是否含 type/interface/class/enum 定义变更（通过关键词匹配 diff 内容）
- has_error_handling: 是否含 try/catch/throw/reject/Error 关键词
- has_async_code: 是否含 async/await/Promise/.then/.subscribe
- has_public_api_change: 是否含 export/public/module.exports 变更
- is_test_file: 文件路径匹配 test/spec/__tests__/__test__/*.test.* *.spec.* 模式

#### Scenario: agent 利用 index 跳过不相关文件
- **WHEN** type-design-reviewer 读取 diff-index.md 发现所有文件的 has_type_definitions = false
- **THEN** type-design-reviewer 直接输出"无类型变更需审查"，不读取 diff-code-only.txt

#### Scenario: error-handling-auditor 按需精读
- **WHEN** diff 包含 20 个文件但仅 5 个文件 has_error_handling = true
- **THEN** error-handling-auditor 仅需关注该 5 个文件的 diff 内容（在 diff-code-only.txt 中定位对应文件段）

### Requirement: 变更类型感知的动态 Agent 选择
Phase 0 末尾 SHALL 根据 diff 特征判断 CHANGE_TYPE，Phase 2 SHALL 根据 CHANGE_TYPE 选择启动的 agent 子集。

CHANGE_TYPE 判断规则（按优先级）：
1. `security_related`: 存在 Tier 4 文件变更
2. `test_only`: 测试文件(is_test_file)变更行数占总变更行数 > 80%
3. `config_only`: 所有变更文件均为 Tier 3 或以下
4. `normal`: 默认类型

Agent 选择矩阵：
- `security_related` → 全部 8 agent + bug-detector 额外安全审查指令
- `test_only` → change-summarizer + test-coverage-analyst (2 agents)
- `config_only` → change-summarizer + compliance-auditor (2 agents)
- `normal` → 全部 8 agent（保持当前行为）

注意: FAST_MODE（小 diff 快速通道）优先级高于 CHANGE_TYPE。即 FAST_MODE=true 时仍然只启动 3 个核心 agent。

#### Scenario: 纯测试提交
- **WHEN** diff 包含 5 个 test 文件(共 200 行变更)和 1 个源文件(10 行变更)，测试占比 95%
- **THEN** CHANGE_TYPE = test_only，仅启动 change-summarizer + test-coverage-analyst

#### Scenario: 含安全敏感文件
- **WHEN** diff 包含 .env.production 文件的变更
- **THEN** CHANGE_TYPE = security_related，启动全部 8 agent 且 bug-detector 接收额外安全审查指令

#### Scenario: FAST_MODE 优先
- **WHEN** diff 仅含 1 个测试文件且变更 15 行（满足 FAST_MODE 条件）
- **THEN** 即使 CHANGE_TYPE = test_only，仍使用 FAST_MODE 的 3 agent 规则
