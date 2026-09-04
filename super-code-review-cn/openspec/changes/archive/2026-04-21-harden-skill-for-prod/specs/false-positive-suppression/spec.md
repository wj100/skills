## ADDED Requirements

### Requirement: 强制验证规则可执行化

`agents/_shared-rules.md` 中的 5 条强制验证规则 SHALL 改写为「触发条件 → 必须执行的工具调用 → 通过/不通过条件 → 降级动作」四段式格式，并为每条规则提供可粘贴的工具调用模板。

#### Scenario: 规则结构标准化

- **WHEN** 某个评分 agent 准备报告 confidence ≥ 75 的 issue
- **THEN** 该 agent SHALL 按对应规则给出的工具调用顺序（Grep / Read / lsp_find_references 等）实际执行验证，并在 issue 输出中包含"验证记录"字段（哪些工具被调用、返回了什么）

#### Scenario: 验证不通过的降级

- **WHEN** 验证步骤执行后判定 issue 论据不成立
- **THEN** 该 issue confidence SHALL 强制降至 0，并被 Phase 4 自动归入"已驳回"列表（不进入主报告）

#### Scenario: 工具不可用时的处理

- **WHEN** 验证所需工具（如 lsp）在当前环境不可用
- **THEN** agent SHALL 退化为 Grep 等可用工具的等价验证步骤，**不可**直接跳过验证

### Requirement: Scope 在 Phase 0 预标注

`.code-review-tmp/diff-index.md` SHALL 为每个 Tier 5 文件新增 `scope` 列，取值范围 `{request_handler, startup, scheduled, library, test, unknown}`。判定优先级：路径模式 > 函数签名启发式 > 默认 unknown。bug-detector 等需 scope-aware 判断的 agent SHALL 直接读取此字段，**不可**自行重新猜测。

#### Scenario: 路径模式判定

- **WHEN** 文件路径匹配 `routes/`、`handlers/`、`controllers/`、`api/` 等
- **THEN** scope SHALL 标记为 `request_handler`

#### Scenario: 启动脚本判定

- **WHEN** 文件路径匹配 `scripts/`、`migrations/`、`bootstrap.*`、`init.*`、`main.*`
- **THEN** scope SHALL 标记为 `startup`

#### Scenario: 测试文件判定

- **WHEN** 文件已通过 `is_test_file=true` 判定
- **THEN** scope SHALL 标记为 `test`，且任何 agent 对该文件报告的 issue 自动降为最低严重级别

#### Scenario: 无法判断时使用 unknown 并按最严标准

- **WHEN** 路径和签名启发式均不命中
- **THEN** scope SHALL 标记为 `unknown`，bug-detector 在该文件上的 severity 调整 SHALL 按 `request_handler`（最严）执行，并在 issue 中标注"scope 未确定"

### Requirement: 共识匹配半径动态化

Phase 4 多 agent 共识合并的行号匹配半径 SHALL 不再固定为 ±5 行，而是基于 issue 严重级别和文件长度动态计算。

#### Scenario: 短文件放宽

- **WHEN** issue 所在文件总行数 < 200
- **THEN** 匹配半径 SHALL 设为 ±10 行

#### Scenario: 长文件收紧

- **WHEN** issue 所在文件总行数 > 1000
- **THEN** 匹配半径 SHALL 设为 ±3 行

#### Scenario: Critical 严重级别放宽

- **WHEN** 待合并的两个 issue 至少一方为 Critical 严重级别
- **THEN** 在上述基础上额外 +5 行（避免漏合并真正的同一 Critical 问题）

### Requirement: Phase 4.5 自检质量门

Phase 4 完成后、Phase 5 报告生成前，SHALL 插入 Phase 4.5 自检步骤。所有自检失败的 issue 不阻塞流程，但按规则降级或剔除。

#### Scenario: Critical 必须有修复建议

- **WHEN** 某个 Critical 或 Important issue 的"修复建议"字段为空或仅包含通用文本（如"需要修复"）
- **THEN** Phase 4.5 SHALL 将其 confidence 降低 15 分，并在自检报告中记录

#### Scenario: 重复 issue 合并

- **WHEN** 两条 issue 标题相似度 > 0.8 且 file:line 在动态匹配半径内
- **THEN** Phase 4.5 SHALL 合并为一条，保留 confidence 较高的描述，confidence 取两者最大值

#### Scenario: 行号超出 diff 范围则降级

- **WHEN** issue 引用的 file:line 不在 `diff-index.md` 记录的任何 hunk 范围内
- **THEN** Phase 4.5 SHALL 将该 issue 标记为"行号可疑"，confidence 降低 25 分

#### Scenario: 验证工具调用记录缺失

- **WHEN** 某 confidence ≥ 75 的 issue 来源 agent 的 transcript 中找不到对应规则要求的工具调用记录
- **THEN** Phase 4.5 SHALL 将该 issue confidence 降低 25 分，并在最终报告中标注"未通过验证检查"

#### Scenario: 自检报告输出

- **WHEN** Phase 4.5 完成
- **THEN** 自检结果 SHALL 作为简短 footer 段落附在主报告末尾（"Phase 4.5 自检：合并 N 条、降级 M 条、标记可疑 K 条"），方便读者了解过滤情况
