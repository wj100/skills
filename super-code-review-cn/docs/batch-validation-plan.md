# super-code-review-cn 分批验证计划

## 背景

基于 hmail-all 项目（企业邮件系统，Java/Maven）对 skill 进行端到端验证。上一轮（commit 5ff461b）用 8 个 commit 做了初步验证，评分 7.81/10。本轮目标是**系统性覆盖所有场景**，每批次独立会话，用 OpenSpec 流程管理。

## 验证维度

| 维度 | 覆盖内容 |
|------|----------|
| diff 规模 | 极小(≤10行) / 小(10-60行) / 中(60-300行) / 大(300-1000行) |
| 变更类型 | bugfix / feature / refactor / 配置变更 / 删除代码 / 跨模块需求 |
| Skill 机制 | FAST_MODE / 正常 7 agent / commit-to-commit / 系列 commit / 分支对比 |
| 代码特征 | 并发/volatile / 状态机 / NPE / SQL / 缓存 / IO / 异常处理 / 配置 |

## 分批计划

---

### Batch 1: 极小 diff — FAST_MODE 验证

**目标**: 验证 FAST_MODE（3 agent）在极小 diff 下的表现

| 项目 | 值 |
|------|-----|
| 场景 | 单行 bugfix，触发 FAST_MODE |
| Commit | `9ba62e98c` — bugfix:session中的accounts无法修改（1行变更） |
| Skill 参数 | `9ba62e98c^ 9ba62e98c` |
| 预期 | FAST_MODE=true，仅启动 change-summarizer + bug-detector + error-handling-auditor |
| 验证重点 | FAST_MODE 判断是否正确；3 agent 输出是否完整无遗漏；报告结构是否正常 |

**追加 commit**:
- `04747c9ae` — 修复反垃圾mtaInfo返回拼写错误（1行）— 纯 typo fix
- `7ceaa6ad3` — cacheKey调整为多线程可见（1行 volatile 修改）

> 3 个 commit 在同一会话中依次执行，比较 FAST_MODE 在不同极小 diff 下的表现

---

### Batch 2: 小 diff — 并发/线程安全场景

**目标**: 验证 bug-detector 对 Java 并发问题的检测能力

| 项目 | 值 |
|------|-----|
| 场景 | volatile/Atomic/并发修改 |
| Commit | `3ef5c00498` — fix(imap): 修复内存缓存4个Bug（12行，2 files） |
| Skill 参数 | `3ef5c00498^ 3ef5c00498` |
| 预期 | 正常模式，7 agent |
| 验证重点 | bug-detector 是否识别出缓存并发 bug；logic-simulator dry-run 是否覆盖竞态场景 |

**追加 commit**:
- `af7db4433` — 频率检测前保底检查senderAccount（15行）— 空指针防护
- `75c83455b` — 修复mailSummary对象无docId及volumeId的问题（1行）— NPE fix

---

### Batch 3: 中等 diff — 重构 + 测试覆盖

**目标**: 验证 refactor 类型变更的审查质量，test-coverage-analyst 的表现

| 项目 | 值 |
|------|-----|
| 场景 | 多文件重构 + 单元测试 |
| Commits | imap cache refactor 系列（4 commits）: `f8f34788cd` → `595652817a` → `faff0d8de4` → `262fe0f980` |
| Skill 参数 | `f8f34788cd 595652817a faff0d8de4 262fe0f980`（多 commit 模式） |
| 总规模 | ~170行，4+ files |
| 验证重点 | 多 commit 模式的 merge-base 计算；refactor 类型是否误报；test-coverage-analyst 是否正确评估测试覆盖 |

---

### Batch 4: 中等 diff — 状态机 + 异常分类

**目标**: 验证 logic-simulator 状态机模式和 error-handling-auditor

| 项目 | 值 |
|------|-----|
| 场景 | SMTP 协议状态机 + 错误分类修复 |
| Commit | `b834dff47` — fix: SmtpMailSender onClosed() INTERNAL_ERROR误分类 |
| Skill 参数 | `b834dff47^ b834dff47` |
| 规模 | 584行，7 files（含 spec 文档） |
| 验证重点 | logic-simulator 状态机分析是否完整；error-handling-auditor 是否识别静默失败；Tier 2 文档文件是否正确排除 |

---

### Batch 5: 大型 feature — 跨模块变更

**目标**: 验证大 diff token 预算、chunked 模式、多模块追踪

| 项目 | 值 |
|------|-----|
| 场景 | 跨模块 feature（milter → delivery → persist） |
| Commit | `9dd820e39` — 需求实现v1：AI反垃圾网关返回AI识别和描述信息 |
| Skill 参数 | `9dd820e39^ 9dd820e39` |
| 规模 | 567行，15 files |
| 验证重点 | impact-analyzer 全仓库引用追踪；token 预算估算是否合理；chunked 模式是否正确触发；跨模块数据流追踪 |

---

### Batch 6: 中等 diff — 系列 commit（kafka pusher 演进）

**目标**: 验证多 commit 模式下，迭代开发过程的审查效果

| 项目 | 值 |
|------|-----|
| 场景 | 同一功能 5 次迭代提交 |
| Commits | `7e1091553` → `4801a28f7` → `0f66064e5` → `a0459929b` → `b48ac49e2` |
| Skill 参数 | `7e1091553 4801a28f7 0f66064e5 a0459929b b48ac49e2` |
| 总规模 | ~350行，4 files |
| 验证重点 | 多 commit 模式下的增量 diff 是否完整；change-summarizer 是否准确描述迭代过程；是否识别重复/回退模式 |

---

### Batch 7: 配置 + 安全敏感文件

**目标**: 验证 Tier 3 配置文件审查和 Tier 4 安全敏感文件检测

| 项目 | 值 |
|------|-----|
| 场景 | pom 依赖变更 + 配置调整 |
| Commits | `ef72f397a`（迁移pom依赖统一到parent下）+ `8a8920d34`（调整imap缓存配置默认值）+ `20cb02b69`（修改测试环境logback.xml） |
| Skill 参数 | `ef72f397a 8a8920d34 20cb02b69`（多 commit 模式） |
| 规模 | ~80行，5+ files |
| 验证重点 | Tier 3 配置文件是否只进 change-summarizer + compliance-auditor；.xml 配置变更的 Tier 分级是否正确 |

---

### Batch 8: 删除代码 + 清理

**目标**: 验证 skill 对纯删除、代码清理的审查表现

| 项目 | 值 |
|------|-----|
| 场景 | 日志删除 + 功能去除 + 冗余代码清理 |
| Commits | `8e6160f09`（删除debug日志）+ `3ebf6e4e9`（去除mailfrom阶段IP频控开关）+ `b404e910c`（去掉多余的重复判断代码） |
| Skill 参数 | `8e6160f09 3ebf6e4e9 b404e910c` |
| 规模 | ~50行删除为主 |
| 验证重点 | change-summarizer 是否正确描述"删除了什么"；bug-detector 是否对纯删除误报；impact-analyzer 是否追踪删除代码的引用方 |

---

### Batch 9: 分支对比 — feature 分支

**目标**: 验证分支级别对比（大量 diff，测试 BUDGET_MODE）

| 项目 | 值 |
|------|-----|
| 场景 | 完整 feature 分支对比 |
| 分支 | `remotes/origin/hmail_0420test_aiGateway_mailfromIpRateLimit` vs `master` |
| Skill 参数 | `master remotes/origin/hmail_0420test_aiGateway_mailfromIpRateLimit` |
| 规模 | 9行，2 files（极小分支，快速通道） |
| 验证重点 | 分支 merge-base 计算；FAST_MODE 触发；多 merge commit 场景下 diff 是否精确 |

> 如果此分支太小，可换用 `feature_20260325_alias` 本地分支（如有多 commit）

---

### Batch 10: 大型 diff — abort-with-summary 边界测试

**目标**: 验证超大 diff 的 token 预算策略

| 项目 | 值 |
|------|-----|
| 场景 | 超大分支 diff，触发 abort-with-summary 或 per-file 模式 |
| 分支 | `remotes/origin/feature/test_refactoring_20251225` vs `master` |
| Skill 参数 | `master remotes/origin/feature/test_refactoring_20251225` |
| 规模 | 158,164行（应触发 abort-with-summary） |
| 验证重点 | BUDGET_MODE 是否正确判定为 abort-with-summary；最小报告是否生成；不启动审查 agent 是否正确 |

---

## 会话拆分策略

**上下文窗口风险分析**：10 个子 agent 串行执行，每个返回 5K-15K token，总计 85K-213K token。在 200K 上下文模型上存在明确溢出风险。

**应对方案**：拆为 4 个独立会话 + 子 agent 只返回摘要

### 会话分组

| 会话 | 批次 | 预估 token | 说明 |
|------|------|-----------|------|
| 会话 1 | Batch 1-3 | 40K-60K | 极小 + 小 + 中等 diff |
| 会话 2 | Batch 4-6 | 60K-100K | 状态机 + 大型 feature + 系列 commit |
| 会话 3 | Batch 7-9 | 30K-50K | 配置 + 删除 + 分支对比 |
| 会话 4 | Batch 10 | 20K-30K | 超大 diff 边界（abort-with-summary） |

### 子 agent 输出控制

子 agent **必须将完整审查报告写入文件**（`docs/code-review-reports/batch-NN-*.md`），只向主 agent 返回摘要：

```
返回格式（不超过 500 字）：
- 评分: X.X/10（5 维度加权）
- 机制验证: FAST_MODE/Tier/BUDGET_MODE 是否正确触发
- Top 3 有效发现: 标题 + confidence
- Top 2 漏报: 应发现但未发现的
- Top 1 误报: 不该报的
- 优化建议: 需要修改的 skill 文件 + 修改点
- OpenSpec 变更目录: openspec/changes/YYYY-MM-DD-batch-NN-xxx/
```

### 跨会话状态传递

通过文件系统传递，不依赖上下文：

| 文件 | 用途 |
|------|------|
| `docs/code-review-reports/batch-NN-*.md` | 每批次的完整审查报告 |
| `docs/code-review-reports/progress.md` | 进度跟踪（已完成/进行中/待开始） |
| `docs/code-review-reports/scores.md` | 所有批次的评分汇总表 |
| `openspec/changes/` | OpenSpec 变更记录 |

## 每批次子 agent 执行流程

每个子 agent 遵循以下完整流程（在主 agent 的一个 Agent 调用中完成）：

```
1. /opsx:propose → 创建变更提案
   - 名称格式: batch-NN-<简短描述>
   - 描述验证目标和 commit 信息
   - 自动生成 design.md / spec.md / tasks.md

2. 在 hmail-all 目录执行 skill
   - cd /Users/linhengwei/Documents/code/aicode/hmail-all
   - 执行 /super-code-review-cn <source> <target>
   - 完整走完 Phase 0-5

3. 分析审查报告质量
   - 评估 5 个维度（有效信号率、准确率、漏报率、报告质量、机制正确性）
   - 将完整报告写入 docs/code-review-reports/batch-NN-<name>.md

4. 根据分析结果优化 skill 文件
   - 修改 agents/ 或 references/ 下的文件
   - 记录优化内容到 OpenSpec 变更

5. /opsx:archive → 归档变更

6. 返回摘要给主 agent（≤500 字）
```

## 评估维度与评分标准

每个批次按以下维度评估（10 分制）：

| 维度 | 权重 | 说明 |
|------|------|------|
| 有效信号率 | 30% | 发现的问题中有多少是真实有效的 |
| Critical/Important 准确率 | 25% | 高级别 issue 的准确程度 |
| 漏报率 | 20% | 应发现但未发现的问题数量 |
| 报告质量 | 15% | 结构清晰度、建议可操作性、风险雷达准确性 |
| 机制正确性 | 10% | FAST_MODE/Tier 分级/BUDGET_MODE 等机制是否正确触发 |

**目标**: 综合评分 ≥ 8.5/10

## 执行顺序

> 建议从 Batch 1 开始，按顺序执行。每批次完成后根据发现调整后续批次的重点。同一会话内的批次串行执行（前一个子 agent 完成后再启动下一个）。
