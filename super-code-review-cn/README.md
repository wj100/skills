# super-code-review-cn

**一条命令，完整中文代码审查报告** — 面向开发与测试工程师的 AI Code Review Skill。

对比任意两个 git 版本（分支 / tag / commit），通过 **8 个专业 Agent 并行审查 + 二次置信度评分 + 交叉验证**，自动产出一份包含「变更摘要 + 风险评估 + 多维度审查 + 回归测试建议」的 Markdown 报告。

```
/super-code-review-cn main feature-branch
       ↓  几分钟后
./docs/code-review-report/my-project-2026-05-11-用户认证与权限调整.md
```

---

## 安装（一次性）

本 skill 是一组 Markdown 定义文件，**没有运行时代码，无需 Python / Node 依赖**。安装 = 让 AI 工具能发现这些文件。

### Claude Code

```bash
# 方式 A：直接 clone 到 skills 目录
git clone <this-repo-url> ~/.claude/skills/super-code-review-cn

# 方式 B：已有本地仓库 → 建立 symlink（推荐，便于更新）
ln -s /path/to/super-code-review-cn ~/.claude/skills/super-code-review-cn
```

### OpenCode / Codemaker

同样放入各自的 skills 目录（如 `~/.config/codemaker/skills/` 或项目级 `.opencode/skills/`）。

### 验证安装

打开任意项目，在对话中输入：

```
/super-code-review-cn
```

若能看到斜杠命令提示或被识别，即安装成功。

---

## 前置条件

| 必需 | 说明 |
|------|------|
| **Git** | 所有 diff / log / blame 基于 git，必须在 git 仓库中使用 |
| **Claude Code 或兼容 Skill 机制的 AI 工具** | 提供 Task / Read / Grep 等工具调用能力 |

| 可选（提升质量） | 说明 |
|-----|------|
| **Code Graph MCP** | 将「影响范围分析」从文本 Grep 升级为语义级依赖追踪。首次运行若未安装，skill 会提示是否自动安装；拒绝也不阻塞流程 |
| **LSP**（AI 工具内置即可） | Code Graph 不可用时的次选 |
| **项目的 `CLAUDE.md` / `AGENTS.md`** | 声明业务约束 / 编码规范 → 大幅减少误报（见下方「减少误报」章节） |

---

## 推荐安装（提升质量 + 降低成本）

以下工具非必需，但能显著提升审查质量并减少 token 消耗。**建议在首次审查前安装**。

### 1. oh-my-claudecode（omo）— 简单任务用低价模型

[oh-my-claudecode](https://github.com/gpt-proxy/oh-my-claudecode) 是 Claude Code 的插件管理器，支持将简单 agent 任务路由到低价模型（如 Haiku / Sonnet），仅复杂推理任务保留高端模型。

**为什么需要**：本 skill 的 7 个 agent 职责差异大 — logic-simulator 需要深度推理，而 change-summarizer、compliance-auditor 等主要是阅读和规则匹配。用低价模型跑简单 agent，**单次审查成本可降低 40-60%**，质量几乎无差别。

**安装**：

```bash
# 安装 oh-my-claudecode
npm install -g oh-my-claudecode
# 或
pnpm add -g oh-my-claudecode

# 初始化配置（自动写入 ~/.claude.json）
omo init
```

**配置模型路由**（在 `~/.claude.json` 或项目 `.claude/settings.json` 中）：

```jsonc
{
  "omo": {
    "modelRouting": {
      // 复杂推理 → 高端模型
      "deep": "claude-opus-4-7",
      // 普通分析 → 中端模型
      "unspecified-high": "claude-sonnet-4-6",
      // 简单任务 → 低价模型
      "explore": "claude-haiku-4-5-20251001",
      "quick": "claude-haiku-4-5-20251001",
      "unspecified-low": "claude-haiku-4-5-20251001"
    }
  }
}
```

**本 skill 的 agent 模型建议**（SKILL.md 中已定义，omo 自动识别）：

| Agent | 建议模型级别 | 说明 |
|-------|------------|------|
| logic-simulator | `deep`（高端） | 需要深度推理做 dry-run 模拟 |
| bug-detector | `unspecified-high`（中端） | 纯推理分析 diff 正确性 |
| change-summarizer | `unspecified-low`（低价） | 技术要求低，主要是阅读和总结 |
| type-design-reviewer | `quick`（低价） | 无类型变更时 25 秒即退出 |
| error-handling-auditor | `explore`（低价） | 标准检查模式 |
| test-coverage-analyst | `explore`（低价） | 标准检查模式 |
| compliance-auditor | `explore`（低价） | 规则匹配为主 |

### 2. Code Graph MCP — 语义级影响范围分析

Code Graph 将「影响范围分析」从文本 Grep 升级为**语义级依赖追踪**。未安装时自动降级到 LSP → Grep，但精度差距明显。

**安装 + 项目初始化**（在被审查的项目中执行）：

```bash
# 安装 Code Graph
pip install code-review-graph

# 初始化（写入 MCP 配置到 ~/.claude.json）
code-review-graph install --no-hooks --no-instructions --no-skills -y

# 在被审查项目中构建代码图（每个项目只需执行一次）
cd /path/to/your-project
code-review-graph build
```

**效果对比**：

| 能力 | Grep（兜底） | LSP | Code Graph |
|------|-------------|-----|------------|
| 文本搜索引用 | ✅ | ✅ | ✅ |
| 精确定义跳转 | ❌ | ✅ | ✅ |
| 传递性依赖（A→B→C） | ❌ | 需逐级查询 | ✅ 一键深度分析 |
| 影响 blast radius | ❌ | ⚠️ 近似 | ✅ 精确 |
| 无需扫描全仓库 | ❌ | ❌ | ✅ |

> 安装后无需额外配置。skill 的 Phase 0 会自动检测 `.code-review-graph/` 目录并启用。

### 3. LSP — 精确符号分析 + 减少 token 消耗

LSP（Language Server Protocol）让 AI 工具获得 **IDE 级别的代码理解能力**：精确跳转定义、查找引用、类型推断。Code Graph 不可用时，LSP 是第二优先级的影响分析工具。

**为什么能减少 token**：没有 LSP 时，agent 只能用 Grep 全文搜索符号引用，返回大量噪声结果需要逐条筛选；有 LSP 时，`findReferences` 直接返回精确引用位置，**减少 50-70% 的无效文件读取**。

**按语言安装**：

| 语言 | LSP Server | 安装方式 |
|------|-----------|---------|
| **Java** | jdtls | VS Code / JetBrains 内置；或 `brew install jdtls` |
| **TypeScript / JavaScript** | typescript-language-server | `npm i -g typescript-language-server typescript` |
| **Python** | pylsp 或 pyright | `pip install python-lsp-server` 或 `npm i -g pyright` |
| **Go** | gopls | `go install golang.org/x/tools/gopls@latest` |
| **Rust** | rust-analyzer | `rustup component add rust-analyzer` |
| **Kotlin** | kotlin-language-server | `brew install kotlin-language-server` |
| **C / C++** | clangd | `brew install llvm`（macOS）/ `apt install clangd`（Linux） |
| **Swift** | sourcekit-lsp | Xcode 内置 |

**Claude Code 中启用**：LSP 通常由 AI 工具自动检测。确保语言 server 已安装并在 `$PATH` 中，Claude Code 会在需要时自动启动。

> 提示：即使不使用本 skill，LSP 对日常编码（跳转定义、查找引用）也很有价值。建议至少为项目主语言安装对应的 LSP。

---

## 快速开始

### 1. 在任意 git 仓库中调用

```bash
/super-code-review-cn <source> <target> [prd-file]
```

**最常见的 3 种用法：**

```bash
# 审查 feature 分支相对 main 的所有变更
/super-code-review-cn main feature-branch

# 审查两个 tag 之间的版本差异
/super-code-review-cn v1.0.0 v1.1.0

# 带 PRD 对照需求实现完整性
/super-code-review-cn main feature-branch ./docs/prd.md
```

### 2. 等待审查完成

- **小变更**（≤ 3 文件 ≤ 60 行）：1–3 分钟，FAST_MODE 自动启用（3 agent）
- **中等变更**（几百行）：3–5 分钟
- **大型变更**：5–10+ 分钟，自动分片处理

过程中会实时显示各 Agent 进度，**完成前不会输出中间结果**。

### 3. 查看报告

报告自动保存并打印到终端：

```
./docs/code-review-report/{项目名}-{YYYY-MM-DD}-{简短变更描述}.md
```

> 文件已存在时会自动追加数字，**绝不覆盖历史报告**。

---

## 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `<source>` | ✅ | 基准版本（旧状态）— 分支 / tag / commit SHA |
| `<target>` | ✅ | 目标版本（新状态，你想审查的变更所在） |
| `[prd-file]` | ❌ | PRD / Plan 文档路径，触发「需求对照审查」 |

### 支持的 7 种对比模式

| # | 模式 | 示例 |
|---|------|------|
| 1 | 分支对比 | `main feature-branch` |
| 2 | Commit 对比 | `abc123 def456` |
| 3 | **多 Commit 审查** | `abc123 def456 ghi789 jkl012`（自动按时间排序，取首尾范围） |
| 4 | Tag 对比 | `v1.0.0 v1.1.0` |
| 5 | 远程分支对比 | `origin/release-1.0 origin/release-1.1` |
| 6 | 同分支不同版本 | `HEAD~10 HEAD` 或 `origin/main@{1.week.ago} origin/main` |
| 7 | 带 PRD | `main feature-branch ./docs/prd.md` |

> 💡 对于多 Commit 模式（3+ SHA），skill 自动运行 `git rev-parse` 验证 + `git log` 时间戳排序，取最早 commit 的父提交作为 source、最晚 commit 作为 target。

---

## 报告长什么样

报告严格遵循 13 个 section 的固定模板（`references/report-template.md`）。

### 📋 审查速览（30 秒了解全貌）

开篇 Executive Summary：

```
- 变更规模: 12 文件 / +340 -85 行
- 风险等级: 🟡 中
- 关键发现: 2 Critical · 5 Important · 8 Minor
- 建议行动: 修复 2 条阻塞性问题后可合并
```

### 🎯 五维风险雷达

| 维度 | 评分 | 说明 |
|------|------|------|
| 安全性 | 7/10 | 无敏感数据泄漏，缺少 SQL 参数绑定 1 处 |
| 可靠性 | 6/10 | 发现 2 处空指针隐患 |
| 复杂度 | 8/10 | 新增函数圈复杂度合理 |
| 测试覆盖 | 5/10 | 异常分支缺测试 |
| 影响范围 | 7/10 | 3 个外部调用方需回归 |

### 🔍 代码审查结果（按置信度 4 级分组）

| 标记 | 置信度 | 含义 | 建议行动 |
|------|--------|------|----------|
| 🚨 Critical | 90–100 | 高度确信的严重问题 | **必须修复** |
| ⚠️ Important | 80–89 | 确信度较高的重要问题 | 应当修复 |
| ℹ️ Minor | 50–79 | 真实但影响较小 | 供参考 |
| 💬 Low | 0–49 | 低置信度，可能误报 | 仅供参考（> 50 条时自动折叠） |

**每条 issue 包含**：
- 📍 文件位置 + 精确行号
- 🎯 问题描述 + 具体证据（代码片段）
- 🔧 修复建议（附代码示例）
- 👤 提交人（`git blame -L` 精确到行）
- 🏷️ 来源 Agent + 置信度 + 严重级别

**示例：**

```markdown
#### Issue #3 🚨 Critical (confidence: 92)
**文件**: src/auth/session.java:147-152
**类型**: SQL 注入
**来源**: bug-detector + logic-simulator（交叉验证 +10）
**提交人**: @张三 (commit abc123d)

**问题**: user_id 直接拼接到 SQL 字符串，未做参数绑定。

**证据**:
    String sql = "SELECT * FROM users WHERE id=" + userId;

**修复建议**:
    String sql = "SELECT * FROM users WHERE id=?";
    stmt.setLong(1, userId);
```

### 🧪 回归测试建议

自动生成两类测试场景：

- **必须测试** — 覆盖所有 Critical / Important issue
- **建议测试** — 覆盖 Minor issue 和受影响的外部调用方

### 其他 section

- 📝 **变更内容说明** — 按功能模块分组的自然语言描述
- 🎯 **需求对照**（有 PRD 时）— 逐项验证 ✅ / ⚠️ / ❌
- 🔗 **影响范围分析** — 全仓库搜索变更符号的引用（含 blast radius）
- ✅ **值得肯定的实践** — 变更中体现的良好工程
- 📅 **建议（三级时间线）** — 本周必须 / 下个迭代 / 可选改进

---

## 8 个审查 Agent（并行执行）

| Agent | 职责 | 代表能力 |
|-------|------|---------|
| **change-summarizer** | 按功能模块生成变更摘要 | 结合 commit message 理解意图，PRD 需求对照 |
| **impact-analyzer** | 定位影响范围 | 三级降级：Code Graph MCP → LSP → Grep |
| **bug-detector** | Bug / 逻辑错误 / 安全漏洞 | 内置 **45+ Bug Pattern**（P-01~P-45），Scope-Aware 严重级别 |
| **error-handling-auditor** | 错误处理缺陷 | empty catch、silent failure、宽泛 catch、无日志 fallback |
| **test-coverage-analyst** | 测试缺口 | 1–10 关键性评分，4 维覆盖评估（happy/error/boundary/async） |
| **type-design-reviewer** | 类型设计 | 4 维评分：封装性 / 不变量表达 / 实用性 / 执行 |
| **logic-simulator** | 运行时 dry-run | 状态机转换矩阵、边界值模拟、意图-实现矛盾检测 |
| **compliance-auditor** | CLAUDE.md 合规 | 仅检查 CLAUDE.md 明确规定的规则，绝不标记主观偏好 |

> 📘 **Bug Pattern 覆盖**：React / Vue / Node.js / Java / Python / Go / C / C++ / Rust / Kotlin / Swift / .NET，含前端内存泄漏、后端阻塞、OWASP Top 10、Java 并发、AI/ML 安全、状态机、缓存与资源管理。

---

## 智能裁剪（自动降低成本）

Skill 根据变更特征自动选择策略，**小变更快速过、大变更不爆预算**。

### Agent 数量动态调整

| 变更特征 | Agent 数 | 启动的 Agent |
|----------|--------|------------|
| 小 diff（≤ 3 文件 ≤ 60 行） | **3** | change-summarizer + bug-detector + error-handling-auditor |
| 小 diff + 并发代码 | **4** | 上述 3 + logic-simulator（竞态场景强化） |
| 纯测试变更（> 80% 测试文件） | **2** | change-summarizer + test-coverage-analyst |
| 纯配置变更（全为 Tier 3 及以下） | **2** | change-summarizer + compliance-auditor |
| 安全敏感变更（.env / key 等） | **7 + 强化指令** | 全量 + OWASP 安全专项 |
| 正常变更 | **7** | 全量审查 |

### Token 预算 4 档自动切换

| 模式 | 触发条件 | 策略 |
|------|---------|------|
| `normal` | 估算 ≤ 预算 | 直接审查 |
| `chunked` | 预算 < 估算 ≤ 1.5×预算 | 按文件分片串行消费 |
| `per-file` | 1.5× < 估算 ≤ 4×预算 | 每文件独立 chunk |
| `abort-with-summary` | > 4×预算 | 跳过完整审查，仅生成基于 `git --stat` + commit message 的概览 |

### 文件分级过滤（Tier 0-5）

| Tier | 范围 | 处理 |
|------|------|------|
| 0 | 二进制 / 资产（png/jar/font/zip 等 40+ 扩展名） | **完全跳过** |
| 1 | lock / minified / 自动生成 | 仅统计不审查 |
| 2 | 文档（README/CHANGELOG/docs/） | 仅在摘要提及 |
| 3 | 配置（json/yaml/xml/Dockerfile/gradle） | 仅 change-summarizer + compliance-auditor |
| 4 | 🔐 **安全敏感**（.env / secret / key / 证书） | 强制完整审查 + 报告标注 🔐 |
| 5 | 编程语言源码 | 完整审查 |

> Tier 4 优先级最高：文件名匹配 `secret/credential/password/token/key` 或 `.env*` / `*.pem` 等，即使扩展名在 Tier 0-3，仍强制完整审查。

---

## 减少误报：用 CLAUDE.md 沉淀业务上下文

AI 不了解你的业务约束时会产生误报。在项目根目录或子模块的 `CLAUDE.md` 中声明业务事实，**永久消除**对应误报：

```markdown
## Code Review 业务上下文

### 已知业务约束（审查时不应视为问题）
- dashiLogin.js 不存在 YM 域名邮场景，fAjaxLogin 对 entry.ym.163.com 的跨域请求不应标记为问题
- 生产环境 Nginx 强制 HTTPS 跳转，fSetEntry 中 location.protocol 动态取值不构成安全降级
- prelogin 接口保证返回 data 字段不为 null，无需前端空值防护
```

**写作要点：**
- ✅ 只写**确定的业务事实**，不写主观偏好（主观偏好会被 compliance-auditor 直接忽略）
- ✅ 具体到文件名 / 函数名 / 场景，避免过于宽泛
- ✅ Monorepo 中每个子模块可单独写 `CLAUDE.md`，skill 会沿路径向上回溯查找

---

## 减少误报：用 Known Patterns 沉淀审查经验

当 AI 报告的 issue 被确认为 false positive 时，**不要每次手动驳回** — 将其记录为 known pattern，后续审查自动跳过。

### 创建文件

在项目中创建 `docs/review-known-patterns.md`（或 `.code-review/known-patterns.md`）：

```markdown
# Review Known Patterns

## False Positives

### FP-001: gAtt["downloadUrl"] 总是包含 `?` 查询参数

| 字段 | 值 |
|------|-----|
| **模式** | 建议对 `indexOf("?")` 返回 -1 做防御性检查 |
| **确认原因** | 服务端总是生成带 `?sid=xxx` 的 URL，项目级合约 |
| **影响文件** | `develop/resource/day4replace/js/product/fj/*.js` |
| **确认日期** | 2026-05-27 |
| **原始 Issue** | webmail-js6-2026-05-27-xxx.md Issue #1 |
```

### 工作原理

1. **Phase 0 步骤 15**：自动检测项目中是否存在 known-patterns 文件
2. **Phase 4**：对每个 issue，匹配 FP 记录的「模式 + 影响文件」双重条件
3. **命中即降级**：confidence → 0，标注 `[已确认 FP]`，不浪费审查人时间

### 与 CLAUDE.md 的区别

| 维度 | CLAUDE.md | known-patterns |
|------|-----------|---------------|
| **职责** | 声明编码规范和业务约束 | 记录审查中的已知误报 |
| **写入时机** | 项目初期 / 架构决策时 | 每次 review 后追加 |
| **匹配粒度** | 通用规则（全项目生效） | 精确到具体文件 + 代码模式 |
| **Token 成本** | 每次会话加载 | 仅 Phase 4 读取一次（~500-1500 tokens） |

> 💡 **经验法则**：业务约束放 CLAUDE.md，审查误报放 known-patterns。两者互补，CLAUDE.md 防止误报产生，known-patterns 处理已产生的误报。

---

## 高信号低噪声的实现细节

### Phase 4：二次评分 + 交叉验证

- 🔸 **多 Agent 共识加分**：2+ agent 报告同位置 issue → confidence **+10**，自动合并
- 🔹 **logic-simulator 覆盖降分**：dry-run 覆盖但未发现问题 → confidence **-15**
- 🔸 **无外部调用方降级**：impact-analyzer 显示无引用 → severity 降一级
- 🔹 **已有问题降级**：非本次变更引入的一般问题 → confidence 上限 **40**；严重安全 / 数据问题保留原级别但标注 `[已有问题]`

### Phase 4.5：自检质量门

4 项自检，**降级而非剔除**：

| 检查项 | 失败动作 |
|--------|---------|
| Critical / Important 必须有修复建议 | confidence -15 |
| 重复 issue 合并 | 取最高 confidence |
| 行号超出 diff 范围 | 标 "⚠️ 行号可疑"，confidence -25 |
| 验证工具调用记录缺失 | confidence -25，标注 "未通过验证检查" |

### 7 条强制验证规则（`_shared-rules.md`）

对 confidence ≥ 75 的 issue，必须通过：完整调用链追踪 / try-catch 精确控制流 / 变量赋值路径验证 / 周期性任务补偿验证 / 技术事实验证 / 性能问题基准估算 / **行为翻转影响检测**（仅 bugfix 时激活）。不通过直接降至 0。

---

## 完整工作流

```
Phase 0  解析验证 + 收集 diff
         ├─ git rev-parse 验证 refs
         ├─ git merge-base 计算基准点（防止混入无关变更）
         ├─ Tier 0-5 文件分级过滤
         ├─ Token 预算估算 → 决定 BUDGET_MODE
         ├─ 变更类型判断 → 决定启动哪些 Agent
         └─ diff-index.md 元数据索引 + scope 预标注
              ↓
Phase 1  项目上下文探索（技术栈 / 子模块规范 / PRD 摘要，可快速跳过）
              ↓
Phase 2  并行审查（0-7 个 subagent + 主 agent 执行 impact-analyzer）
              ↓
Phase 3  等待所有 Agent 完成（含 3 级输出收集降级保护）
              ↓
Phase 4  置信度二次评分 + 多 Agent 交叉验证 + 已有问题降级
              ↓
Phase 4.5 自检质量门（修复建议校验 / 重复合并 / 行号范围 / 验证记录）
              ↓
Phase 5  按文件批量 git blame → 按模板生成报告 → 清理临时文件
```

中间产物保存在 `.code-review-tmp-{PID}/`（执行结束自动清理），不同会话互不干扰。

---

## FAQ

### Q: 一次审查大概需要多久？

| 规模 | 预估时间 |
|------|---------|
| 小 diff（几十行） | 1–3 分钟 |
| 中等变更（几百行） | 3–5 分钟 |
| 大型变更（几千行） | 5–15 分钟，自动分片 |
| 超大变更（> 10K 行） | 视预算模式，最坏情况仅生成概览 |

### Q: 报告里有误报怎么办？

三种方式（从临时到永久）：
1. **临时**：在对话中告诉 AI "issue #X 是误报，原因是..." 让 AI 更新报告
2. **半永久**：在项目 `docs/review-known-patterns.md` 中记录已确认的 FP（见「减少误报：用 Known Patterns 沉淀审查经验」章节）— **推荐**，后续审查自动跳过
3. **永久**：在项目 `CLAUDE.md` 中添加业务约束声明，从源头防止误报产生

### Q: 可以审查 monorepo 吗？

可以。skill 会沿每个变更文件的路径向上回溯，找到第一个含 `CLAUDE.md` / `AGENTS.md` / `package.json` / `pom.xml` 的目录作为所属模块，按模块分别收集规范。

### Q: 支持 PR Review 场景吗？

支持。典型用法：

```bash
# 本地 checkout PR 分支后
/super-code-review-cn origin/main HEAD
```

或直接对比远程分支：

```bash
/super-code-review-cn origin/main origin/feature-branch
```

### Q: 报告内容被截断怎么办？

Phase 3 内置 3 级输出收集降级：
1. `background_output` task result
2. `full_session=true` 取完整 session（逐步减少 message_limit）
3. `session_id` 续问，要求输出仅 issue 摘要

全部失败时会在报告中标注 "⚠️ 输出收集失败"，不阻塞其他 Agent 的输出。

### Q: 如何只做"快速 sanity check"？

保证变更 ≤ 3 文件且 ≤ 60 行，skill 会自动走 FAST_MODE（仅 3 agent，1–3 分钟完成）。

### Q: Code Graph MCP 必须装吗？

**不是必须**。未安装时自动降级到 LSP（零配置）或 Grep（兜底），不影响主流程。但安装后影响范围分析精度会明显提升（消除文本搜索误报、支持传递性依赖）。

安装命令：

```bash
pip install code-review-graph
code-review-graph install --no-hooks --no-instructions --no-skills -y
code-review-graph build
```

---

## 文件结构

```
super-code-review-cn/
├── SKILL.md                        # Skill 入口，完整工作流定义（560 行）
├── README.md                       # 本文件
├── CLAUDE.md                       # 项目引导（给 Claude 读的）
├── evals/
│   └── evals.json                  # 评估用例
├── references/
│   ├── report-template.md          # 13 section 报告模板
│   ├── bug-patterns.md             # 45+ Bug Pattern 知识库
│   ├── token-budget.md             # Token 预算公式 + 语言系数表
│   ├── chunking-algorithm.md       # 大 diff 分片装箱算法
│   ├── code-graph-install.md       # Code Graph MCP 安装指南
│   └── error-handling.md           # 22 条故障处理规则
└── agents/
    ├── _shared-rules.md            # 6 条强制验证规则 + 共享约定
    ├── change-summarizer.md        # 变更摘要生成器
    ├── impact-analyzer.md          # 影响范围分析
    ├── bug-detector.md             # Bug / 安全漏洞检测
    ├── error-handling-auditor.md   # 错误处理审查
    ├── test-coverage-analyst.md    # 测试覆盖分析
    ├── type-design-reviewer.md     # 类型设计审查
    ├── logic-simulator.md          # 动态 dry-run + 状态机分析
    └── compliance-auditor.md       # CLAUDE.md 合规检查
```

---

## 设计原则

1. **先摘要后审查** — 先理解"改了什么"，再看"有什么问题"
2. **高信号低噪声** — 二次评分 + 交叉验证 + 自检质量门
3. **全量保留** — 所有 issue 记录，低分标注低置信度，不丢弃
4. **项目架构感知** — 先理解技术栈和规范再审查
5. **已有问题降级** — 非本次变更引入的问题自动降级
6. **30 秒速览** — Executive Summary 开头，无需通读全文
7. **Token 预算化** — 自动估算并选择最优处理模式，避免超限
8. **任何单点故障不阻塞流程** — 降级策略而非中断，产出标注 ⚠️ 而非报错

---

*并行 multi-agent 审查 + 置信度二次评分 + 交叉验证 — 让 AI Code Review 真正可用。*
