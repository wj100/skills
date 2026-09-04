---
name: super-code-review-cn
description: 当用户请求审查代码变更、对比不同分支/版本的代码差异、PR review，或需要进行全面的代码分析时使用。支持对比分支、tag、commit 或同一分支的不同版本（如远程 vs 本地），生成变更摘要和多 agent 并行审查的详细中文报告。
argument-hint: <commit> 或 <source> <target> [prd-file]
---

# super-code-review-cn

通过并行 multi-agent 分析执行全面的代码审查，同时生成变更内容说明。此 skill 可对比分支、tag 或 commit 之间的代码变更，输出「变更摘要 + 影响范围分析 + 代码审查」的完整中文 Markdown 报告。

## 输入参数

| 参数 | 说明 |
|------|------|
| `<commit>` | 单个 commit SHA — 审查该 commit 本身引入的变更 |
| `<source>` | 基准分支、tag 或 commit SHA（旧状态） |
| `<target>` | 目标分支、tag 或 commit SHA（新状态/变更内容） |
| `[prd-file]` | 可选的需求文档路径（PRD/Plan），用于需求对照审查 |

**支持的对比模式：**
1. **单 Commit 审查**: `<SHA>`（自动展开为 `<SHA>^..<SHA>`，审查该 commit 本身引入的变更）
2. **分支对比**: `main feature-branch` 或 `main...feature-branch`
3. **Commit 对比**: `<SHA1> <SHA2>`
4. **多 Commit 审查**: `<SHA1> <SHA2> <SHA3> ...`（按 git 历史自动排序，source = 最早 commit 的父提交，target = 最晚 commit）
5. **Tag 对比**: `v1.0.0 v1.1.0`
6. **远程分支版本对比**: `origin/main origin/release-1.2`（同一仓库不同远程分支）
7. **同分支不同版本**: `origin/main@{1.week.ago} origin/main` 或 `HEAD~5 HEAD`
8. **带 PRD 上下文**: `main feature-branch ./docs/prd.md`

## 审查工作流程

### Phase 0: 解析、验证输入并收集 diff

直接由主 agent 执行（不需要 subagent）：

1. 解析用户输入的 source 和 target 参数

   **自然语言解析**：用户可能以非标准格式提供参数（如 "master 分支1aa60d11对比c4d254f9 codereview"）。解析时：
   - 提取所有可能的 git ref（分支名、commit SHA、tag 名）
   - 忽略装饰性文字（"分支"、"对比"、"vs"、"和"、"之间"、"codereview"、"review"、"审查"等非 ref 词汇）
   - 提取出的 ref 进入下方模式匹配和归一化流程

   - **单参数模式**（仅一个 SHA 或用户明确表示"审查某个 commit"）：
     1. 运行 `git rev-parse <SHA>` 验证存在
     2. 自动展开为 `source = <SHA>^1`，`target = <SHA>`
     3. 后续流程与两参数模式一致（此时 merge-base 必然等于 source，走线性路径）
   - **两参数模式**（`<source> <target>`）：常规分支/tag/commit 对比，**解析后必须执行 Ref 归一化**（见下方）
   - **多 commit 模式**（3 个以上 SHA 参数）：
     1. 对所有 SHA 运行 `git rev-parse` 验证存在
     2. 使用 `git log --format="%H %ad" --date=unix <SHA1> <SHA2> ...` 获取时间戳排序
     3. `source` = 最早 commit 的父提交（`git rev-parse <earliest>^1`）
     4. `target` = 最晚 commit
     5. 后续流程与两参数模式一致

   **Ref 归一化（两参数模式必须执行，确保 source 始终是"旧状态/基准"）：**

   从用户输入中提取出两个 ref 后，按以下优先级规则确定哪个是 source（基准）、哪个是 target（变更）：

   **规则 1 — 主干分支始终作为基准**：如果其中一个 ref 是 `master`、`main`、`develop`（或其 `origin/` 前缀形式），则该 ref **始终**作为 source。即使用户将主干写在第二位，也必须交换。原因：用户对比分支与主干时，意图几乎总是"以主干为基准，审查分支上的变更"。

   **规则 2 — 同分支两 commit 按时间序排列**：如果两个 ref 都是 commit SHA（非分支名），运行以下命令获取时间戳：
   ```bash
   git log --format="%ct" -1 <ref1>
   git log --format="%ct" -1 <ref2>
   ```
   时间戳较小（更早/更旧）的 commit 作为 source（基准），较新的作为 target。即使用户将较新 commit 写在前面，也必须交换。原因：代码审查是"审查从旧到新引入的变更"。

   **规则 3 — 用户显式顺序（兜底）**：如果以上规则均不适用（如两个都是 feature 分支名、或两个不同的 tag），保持用户提供的顺序（第一个参数为 source，第二个为 target）。

   > ⚠️ 归一化优先级：规则 1 > 规则 2 > 规则 3。交换发生时无需通知用户（这是符合直觉的正确行为）。
2. 运行 `git rev-parse <source>` 和 `git rev-parse <target>` 验证引用存在
3. 如提供 PRD 文件，读取并记录其内容
4. 确定对比模式（branch / commit / tag / remote）
5. **计算 merge-base**（关键步骤，防止混入无关变更）：
   ```bash
   MERGE_BASE=$(git merge-base <source> <target>)
   ```
   - `MERGE_BASE` 等于 `<source>` SHA → 无分叉，后续使用 `<source>..<target>`
   - `MERGE_BASE` 等于 `<target>` SHA → **target 是 source 的祖先**（target 已合并到 source），后续使用 `<source>..<target>`（不使用 merge-base，因为此时 diff 展示的是 source 相对于 target 的"覆盖/回退"变更）
   - `MERGE_BASE` 既不等于 `<source>` 也不等于 `<target>` → 有分叉，**后续所有 git diff/log 必须使用 `$MERGE_BASE` 作为基准**
   - 将 `$MERGE_BASE` 的 SHA 记录下来

   **5.5 Range 合理性检查**（防止非线性历史导致混入无关变更）：

   当 `MERGE_BASE` 既不等于 source 也不等于 target 时（有分叉），执行以下额外检查：

   1. 统计 range 内 commit 数量：`git log --oneline <source>..<target>` 和 `git log --oneline <target>..<source>`
   2. 用 `git show --stat <target>` 获取 target commit 本身改了多少文件
   3. 用 `git diff --stat <source> <target>` 获取 range diff 涉及多少文件
   4. **如果 target commit 本身变更文件数 远小于 range diff 文件数**（如 target 改 1-3 文件但 range 改 10+ 文件），说明 range diff 混入了大量非 target commit 的变更。此时：
      - 向用户提示："检测到 source 和 target 位于不同的合并路径上。source..target 的 diff 包含 N 个文件变更，但 target commit（`<message>`）本身仅修改了 M 个文件。
        - **(A) 仅审查 target commit 本身的变更**（推荐，等价于 `git show <target>`）
        - **(B) 审查两个版本之间的全量差异**（包含其他 commit 的变更）"
      - 等待用户选择后继续。如果用户选择 (A)，将 source 替换为 `<target>^1`，target 不变，重新计算 merge-base（此时必为线性关系）。

6. **文件分级过滤**（token 优化：跳过对代码审查无价值的文件）：

   先获取完整文件变更列表，按以下规则分级：

   **Tier 0 — 完全忽略**（binary/资产文件，不进入 diff）：
   扩展名匹配以下任一则排除：`.png` `.jpg` `.jpeg` `.gif` `.ico` `.webp` `.bmp` `.svg` `.woff` `.woff2` `.ttf` `.eot` `.otf` `.zip` `.tar` `.gz` `.rar` `.7z` `.jar` `.war` `.ear` `.class` `.pyc` `.pyo` `.o` `.so` `.dll` `.exe` `.wasm` `.mp3` `.mp4` `.wav` `.avi` `.mov` `.bin` `.dat` `.db` `.sqlite` `.pdf` `.docx` `.xlsx` `.pptx` `.map` `.js.map` `.css.map` `.DS_Store`

   **Tier 1 — 仅统计不审查**（出现在变更文件列表，但 diff 内容不送入 agent）：
   - Lock 文件：`package-lock.json` `yarn.lock` `pnpm-lock.yaml` `Gemfile.lock` `Pipfile.lock` `poetry.lock` `composer.lock` `Cargo.lock` `go.sum` `flake.lock`
   - Minified：`*.min.js` `*.min.css` `*.bundle.js` `*.chunk.js`
   - 自动生成：`*.generated.*` `*.auto.*` `*_pb.go` `*_pb2.py` `*.g.dart`
   - 在变更概览中标注"依赖锁定文件/压缩文件/生成文件更新"即可

   **Tier 2 — 文档文件按文件名判断**：
   - `README.md` `CHANGELOG.md` `CONTRIBUTING.md` `CODE_OF_CONDUCT.md` `HISTORY.md` `RELEASE_NOTES.md` `docs/**/*.md` `wiki/**/*.md` `*.txt` → 仅在 change-summarizer 摘要中提及"更新了文档"，不进入代码审查 agent
   - `LICENSE` `LICENSE.*` → 摘要中标注 ⚠️"许可证文件变更，需人工确认"
   - `CLAUDE.md` `AGENTS.md` → **保留审查但仅进入 `diff-with-config.txt`**（compliance-auditor 依赖此文件）。不进入 `diff-code-only.txt`（它们是项目规范文件，不是源代码，bug-detector/logic-simulator 等 agent 不需要审查）。FAST_MODE 判断时也**不计入代码文件统计**
   - 其余 `.md`（如 `src/` 下的 API spec）→ 保留给 change-summarizer

   **Tier 3 — 配置文件轻量审查**（仅进入 change-summarizer + compliance-auditor，不进入其余 agent）：
   - `*.json`（非 lock）、`*.yaml` `*.yml`、`*.toml` `*.ini` `*.cfg` `*.conf` `*.properties`
   - `*.xml`（Maven POM、Spring 配置、logback/log4j、web.xml 等配置文件）
   - `*.gradle` `*.gradle.kts`（Gradle 构建配置）
   - `Dockerfile` `docker-compose.*` `.dockerignore` `.gitignore` `.npmignore` `Makefile` `Justfile`

   **Tier 4 — 安全敏感文件强制审查**（无论扩展名都必须进入完整审查 + 报告中标注 🔐）：
   - `.env` `.env.*` `.env.local` `.env.production`
   - 文件名包含 `secret` `credential` `password` `token` `key`（不区分大小写）
   - `*.pem` `*.key` `*.crt` `*.cer` `*.p12` `*.jks` `*.keystore`
   - 在报告中标注 🔐"包含敏感配置/密钥文件变更"

   **Tier 5 — 完整审查**：所有编程语言源代码文件，保持完整 agent 流程。

   > Tier 4 优先级最高：即使文件扩展名匹配 Tier 0-3 的排除规则，只要文件名匹配 Tier 4 的安全敏感模式，仍强制纳入完整审查。

7. **收集 commit message**（供 change-summarizer 和 logic-simulator 使用）：
   ```bash
   git log --format="### %h - %s%nAuthor: %an%nDate: %ad%n%n%b%n---" \
     --date=short $MERGE_BASE..<target>
   ```
   - 输出写入 `$TMP_DIR/commits.md`
   - 仅供 change-summarizer（理解变更意图）和 logic-simulator（检测意图-实现矛盾）引用

8. **Token 预算估算**（决定后续 diff 处理策略，详见 `references/token-budget.md`）：

   基于 `git diff --numstat` 已收集的字节数（仅 Tier 4-5 文件），按语言系数表估算 token 占用：
   ```
   estimated_tokens ≈ Σ(file_changed_bytes × language_coefficient)
   ```
   与配置上限（`model_context_limit × 0.60`）比较，得出 `BUDGET_MODE`：

   | BUDGET_MODE | 触发条件 | Phase 2 行为 |
   |-------------|---------|-------------|
   | `normal` | estimated ≤ 上限 | 现有方案：agent 直接 Read 单一 diff 文件 |
   | `chunked` | 上限 < estimated ≤ 1.5× 上限 | 按文件级贪心装箱生成多 chunk |
   | `per-file` | 1.5× < estimated ≤ 4× 上限 | 每个变更文件单独成 chunk |
   | `abort-with-summary` | estimated > 4× 上限 | 跳过 Phase 2，仅概览报告 |

   写入 `$TMP_DIR/diff-budget.md`。

   > `BUDGET_MODE` 优先级最高：`abort-with-summary` 时直接跳到 Phase 5 生成最小报告（仅变更概览 + commit message 摘要 + impact 概览），不启动审查 agent。

9. **运行 diff 命令**（排除 Tier 0 文件）：
   ```bash
   git diff --stat $MERGE_BASE..<target>
   git diff --numstat $MERGE_BASE..<target>
   # 完整 diff 排除 Tier 0 binary/资产文件
   git diff $MERGE_BASE..<target> -- . \
     ':!*.png' ':!*.jpg' ':!*.jpeg' ':!*.gif' ':!*.ico' ':!*.webp' ':!*.bmp' ':!*.svg' \
     ':!*.woff' ':!*.woff2' ':!*.ttf' ':!*.eot' ':!*.otf' \
     ':!*.zip' ':!*.tar' ':!*.gz' ':!*.rar' ':!*.7z' ':!*.jar' ':!*.war' ':!*.ear' \
     ':!*.class' ':!*.pyc' ':!*.o' ':!*.so' ':!*.dll' ':!*.exe' ':!*.wasm' \
     ':!*.mp3' ':!*.mp4' ':!*.wav' ':!*.avi' ':!*.mov' \
     ':!*.bin' ':!*.dat' ':!*.db' ':!*.sqlite' ':!*.pdf' \
     ':!*.docx' ':!*.xlsx' ':!*.pptx' \
     ':!*.map' ':!*.js.map' ':!*.css.map' ':!*.DS_Store'
   ```
   - `--stat` 和 `--numstat` 仍然包含所有文件（用于变更概览统计）
   - 完整 diff 排除 Tier 0 后再保存（节省大量无效 binary diff token）

   **Diff 分片**（当 `BUDGET_MODE != normal` 时）：
   - 按 `references/chunking-algorithm.md` 将 Tier 4-5 文件 diff 按文件级贪心装箱，生成 `$TMP_DIR/diff-chunks/chunk-NNN.txt`
   - 单文件超 chunk 上限时单独成片并标注 `oversize=true`
   - **不切割单文件 diff**，保留 hunk 上下文完整
   - `BUDGET_MODE=normal` 时不生成 chunk 文件，仍使用单一 diff 文件

10. **将审查上下文保存到临时文件**（token 优化：按 Tier 分层，agent 按需读取）：

    **会话隔离**：使用当前进程 PID 防止不同会话并发审查同一项目时临时文件冲突：
    ```bash
    TMP_DIR=".code-review-tmp-$$"
    mkdir -p "$TMP_DIR"
    ```
    > `$$` 为当前 shell 的 PID。所有后续步骤和 Phase 1-5 中引用临时文件时，统一使用 `$TMP_DIR` 变量（而非硬编码 `.code-review-tmp`），确保同一会话内所有操作读写同一个隔离目录。

     生成以下文件（均在 `$TMP_DIR/` 下）：
    - `diff-full.txt` — 包含 Tier 1-5 所有文件的 diff（排除 Tier 0）→ 供 change-summarizer 使用（`BUDGET_MODE=per-file` 或 `abort-with-summary` 时不生成）
    - `diff-code-only.txt` — 仅包含 Tier 4(安全敏感) + Tier 5(源代码) 文件的 diff，**排除 `AGENTS.md`/`CLAUDE.md`** → 供代码审查 agent 使用（`BUDGET_MODE != normal` 时由 chunk 文件取代，但 `chunked` 模式仍保留供 change-summarizer 兜底）
    - `diff-with-config.txt` — 包含 Tier 3(配置) + Tier 4 + Tier 5 文件的 diff + `AGENTS.md`/`CLAUDE.md` → 供 compliance-auditor 使用
    - `diff-stat.txt` — diff 统计信息
    - `file-tiers.md` — 记录每个文件的 Tier 分级
    - `commits.md` — commit message（步骤 7 已生成）
    - `diff-budget.md` — token 预算估算（步骤 8 已生成）
    - `context.md` — **此时创建空骨架文件**（仅含占位符 `# 审查上下文`），后续阶段追加内容：
      - Phase 0 步骤 12-14 末尾追加 `CHANGE_TYPE`、`BUDGET_MODE`、`IMPACT_TOOL`、scope 概览
      - Phase 1 完成后追加项目架构、技术栈、CLAUDE.md/sub-package 规范摘要、PRD 摘要

    **EMBED_MODE 判断**（小 diff 直接嵌入优化）：

    当 Tier 4-5 diff 总行数 ≤ 150 行**且** `BUDGET_MODE=normal` 时，记录 `EMBED_MODE=true`：
    - Phase 2 中 agent prompt **直接嵌入 diff 内容**（而非通过文件路径让 agent Read）
    - 仍生成 `diff-index.md` 和 `diff-stat.txt`（Phase 4 验证需要）
    - 可跳过生成 `diff-code-only.txt` 和 `diff-full.txt`（因为 diff 已嵌入 prompt，agent 无需 Read）

    这样做的原因：对于小 diff，每个 agent 都要执行 1-2 次 Read 工具调用来读取 diff 文件，增加了 latency 和 token 开销。直接嵌入省去了工具调用的往返，且 150 行 diff 嵌入 prompt 的 token 开销可控（~3000 tokens）。

    **生成 `diff-new-lines-only.txt`**（辅助 agent 判断归属）：

    从完整 diff 中提取仅 `+` 前缀行（真正新增的代码），帮助 agent 快速区分"本次引入"与"已有上下文"：
    ```bash
    grep "^+" "$TMP_DIR/diff-code-only.txt" | grep -v "^+++" > "$TMP_DIR/diff-new-lines-only.txt"
    ```

    Agent prompt 中可引用此文件：
    > 判断 issue 是否为"本次引入"时，检查 issue 涉及的代码行是否出现在 `diff-new-lines-only.txt` 中。仅出现在 `diff-code-only.txt`（完整 diff 含 context）但不在 `diff-new-lines-only.txt` 中的行 = 已有代码，应标注 [已有问题]。

11. **生成 diff-index.md**（元数据索引，供 agent 快速判断是否需要读取某文件的 diff）：

     对每个 Tier 4-5 的文件，通过关键词匹配 diff 内容生成元数据：

     | 文件路径 | Tier | scope | chunk_id | oversize | +行/-行 | changed_line_ranges | has_type_definitions | has_error_handling | has_async_code | has_public_api_change | has_concurrency_code | is_test_file |
     |---------|------|-------|----------|----------|---------|---------------------|---------------------|-------------------|---------------|----------------------|---------------------|-------------|

     关键词匹配规则：
     - `has_type_definitions`: diff 中含 `interface `、`type `、`class `、`enum `、`struct `、`trait ` 等定义关键词
     - `has_error_handling`: diff 中含 `try`、`catch`、`throw`、`reject`、`Error(`、`except`、`raise` 等
     - `has_async_code`: diff 中含 `async`、`await`、`Promise`、`.then(`、`.subscribe(`、`goroutine`、`go func`
     - `has_public_api_change`: diff 中含 `export`、`public `、`module.exports`、`pub fn`、`pub struct`
     - `has_concurrency_code`: diff 中含 `synchronized`、`volatile`、`Atomic`、`Lock`、`ReentrantLock`、`CountDownLatch`、`Semaphore`、`CyclicBarrier`、`CompletableFuture`、`@GuardedBy`、`@ThreadSafe`、`concurren`（匹配 concurrent/concurrency）
     - `is_test_file`: 文件路径匹配 `test/`、`spec/`、`__tests__/`、`__test__/`、`*.test.*`、`*.spec.*`、`*_test.*`
     - `changed_line_ranges`: 从 `git diff --unified=0` 的 hunk headers (`@@ ... +start,count @@`) 中提取该文件的**新增行范围**列表，格式为 `start1-end1,start2-end2,...`（如 `16-48,85-160,320-440`）。生成方式：
       ```bash
       git diff --unified=0 $MERGE_BASE..$TARGET -- <file> | \
         grep "^@@" | \
         perl -ne 'if (/\+(\d+)(?:,(\d+))?/) { $s=$1; $c=$2//1; printf "%d-%d,", $s, $s+$c-1 }' | \
         sed 's/,$//'
       ```
       此列供 agent 判断 issue 行号是否在「本次新增代码」范围内（归属判定），以及 Phase 4 归属验证使用。

     **新增列**：
     - `chunk_id`: `BUDGET_MODE=normal` 时填 `-`；chunked/per-file 时填对应的 chunk 编号（如 `chunk-001`）
     - `oversize`: 仅 chunked/per-file 模式下单文件超 chunk 上限时为 `true`，其余 `false`
     - `scope`: 按以下优先级判定每个 Tier 5 文件的执行上下文（供 bug-detector 等 scope-aware agent 直读）：
       1. **路径模式**（优先）：`routes/`、`handlers/`、`controllers/`、`api/`、`middleware/` → `request_handler`；`scripts/`、`migrations/`、`bootstrap.*`、`init.*`、`main.*` → `startup`；`jobs/`、`cron/`、`scheduler/`、`tasks/` → `scheduled`；`lib/`、`utils/`、`helpers/`、`common/`、`shared/` → `library`
       2. **is_test_file=true** → `test`
       3. **函数签名启发式**：diff 中新增函数签名含 `req`/`res`/`ctx`/`request`/`response` 参数 → `request_handler`
       4. 均未命中 → `unknown`（agent 按最严 request_handler 标准处理）

     写入 `$TMP_DIR/diff-index.md`

11.5. **同质性检测**（`UNIFORM_PATTERN`，用于减少同质变更的 agent 冗余）：

     对 Tier 4-5 文件的 diff 内容做简单去重检测：
     1. 对每个文件的 diff hunk，提取「变更模式签名」：移除文件名、行号、变量名差异后的代码模式骨架
        - 例如 `bb.flip(); byte[] buf = new byte[bb.remaining()]; bb.get(buf); return buf;` 在 6 个文件中出现 → 视为同一模式
     2. 如果 70%+ 的 Tier 5 文件共享同一变更模式 → 记录 `UNIFORM_PATTERN=true`
     3. 将结果追加写入 `$TMP_DIR/context.md`

     **实用判断简化**：不需要精确的文本相似度算法。主 agent 直接观察 diff 内容即可判断：如果所有文件的变更都是「相同的几行代码替换」或「同一个 API 调用模式的批量修改」，就标记 `UNIFORM_PATTERN=true`。

     当 `UNIFORM_PATTERN=true` 时，后续 Phase 2 的 agent prompt 构造发生变化：
     - 只在 prompt 中展示**一个代表性文件**的完整 diff + 说明"其余 N 个文件同理"
     - 减少 agent 读取无差异内容的 token 消耗

12. **小 diff 快速通道判断**：统计 Tier 4-5 中**编程语言源代码文件**的数量和行数（`CLAUDE.md`、`AGENTS.md` 已在 Tier 2，不参与此统计）。

     满足以下**任一条件**即记录 `FAST_MODE=true`，Phase 2 将仅启动 3 个核心 subagent（change-summarizer + bug-detector + error-handling-auditor）：
     1. 代码文件 ≤ 3 个**且**代码变更总行数 ≤ 60 行（原有规则）
     2. 代码变更总行数 ≤ 30 行（无论文件数 — 极小变更无需完整审查）
     3. `UNIFORM_PATTERN=true`**且**代码变更总行数 ≤ 80 行（同质性修复，见步骤 11.5）

     > FAST_MODE 移除 logic-simulator 的原因：小 diff 或同质修复的典型场景是 typo、单函数小修或批量机械性修复，dry-run 模拟性价比低，而 error-handling-auditor 是高频问题源（catch 块、silent failure），对小 diff 更高效。

     **并发感知例外**：如果 diff-index.md 中任意 Tier 5 文件的 `has_concurrency_code=true`，即使满足 FAST_MODE 条件，也额外启动 **logic-simulator**（变为 4 个 subagent）。并发竞态场景需要 dry-run 状态机模拟才能充分验证，logic-simulator 的投入在此场景下值得。

     **UNIFORM_PATTERN=true 时的额外优化**（减少 agent 冗余）：
     - type-design-reviewer 和 compliance-auditor **跳过**（对重复修改价值极低）
     - 即使未进入 FAST_MODE（如行数 > 80），也仅启动 5 个 agent（去掉上述两个）
     - logic-simulator 只对**一个代表性文件**做 dry-run，不逐文件重复模拟

13. **变更类型判断**（`CHANGE_TYPE`，用于 Phase 2 动态 agent 选择）：

    按以下优先级判断（命中第一条即停止）：
    1. `security_related`: 存在 Tier 4 安全敏感文件变更 → Phase 2 启动全部 agent + bug-detector 额外安全指令
    2. `test_only`: 测试文件(is_test_file)变更行数占总变更行数 > 80% → Phase 2 仅启动 change-summarizer + test-coverage-analyst
    3. `config_only`: 所有变更文件均为 Tier 3 或以下 → Phase 2 仅启动 change-summarizer + compliance-auditor
    4. `normal`: 默认 → Phase 2 启动全部 agent

    > 注意：`FAST_MODE` 优先级高于 `CHANGE_TYPE`。即 FAST_MODE=true 时仍按 FAST_MODE 规则（3 agent），不看 CHANGE_TYPE。但 `BUDGET_MODE=abort-with-summary` 优先级最高：此时跳过所有审查 agent，直接生成最小报告。
    >
    > 完整优先级链：`abort-with-summary` > `FAST_MODE` > `CHANGE_TYPE` > `BUDGET_MODE` 的 chunked/per-file 分支。

    将 `CHANGE_TYPE`、`BUDGET_MODE` 追加写入 `$TMP_DIR/context.md`。

13.5. **Bug-Fix 模式检测**（条件加载规则，节省非 bugfix 场景的 token 开销）：

    检查 commit message（`$TMP_DIR/commits.md`）是否包含以下关键词（不区分大小写）：
    `fix`、`bugfix`、`修复`、`hotfix`、`patch`、`repair`、`resolve`

    - **命中** → 记录 `IS_BUGFIX=true`，追加写入 `$TMP_DIR/context.md`
    - **未命中** → 记录 `IS_BUGFIX=false`

    当 `IS_BUGFIX=true` 时，Phase 2 的 agent prompt 构造发生以下变化：
    1. 所有评分 agent 的 prompt 末尾追加「规则 7 注入提示」（约 40 tokens/agent）：
       ```
       ⚠️ 本次变更是 Bug 修复（IS_BUGFIX=true）。请特别关注「规则 7: 行为翻转影响」：
       修复后，之前因 bug 而总是失败/返回默认值的代码路径现在会首次成功执行。
       检查所有消费方是否能正确处理"正常结果"，而不是仅适应"失败时的默认值"。
       详见 _shared-rules.md 规则 7。
       ```
    2. bug-detector 额外激活「规则 7: 复活 Bug 检测」的完整规则文本（从 `_shared-rules.md` 读取）
    3. logic-simulator 额外激活「状态跃迁模拟」模式（详见 `agents/logic-simulator.md` 对应 section）
    4. impact-analyzer（主 agent 直接执行）额外执行「上游消费者类型安全检查」（见下方 Phase 2 影响范围分析增强）

    > 设计原理：规则 7 仅在 bugfix 时加载，避免对普通变更增加 ~3,000 tokens 的静态开销。非 bugfix 时整体仅增加 ~130 tokens（步骤 13.5 的判断逻辑本身）。

14. **Impact Analysis 工具探测 + 推荐安装**（渐进式精度提升）：

    主 agent 按以下优先级探测项目中可用的影响分析工具，记录到 `IMPACT_TOOL` 变量：

    **优先级 1 — Code Graph MCP（精确度最高，语义级分析）**：
    1. 使用 Glob 检查项目根目录是否存在 `.code-review-graph/` 目录
    2. 如存在，尝试调用 code-review-graph MCP 的 `list_graph_stats_tool` 验证 MCP 服务可用
    3. 验证通过 → 记录 `IMPACT_TOOL=code-graph`，跳到步骤末尾

    **如 Code Graph 不可用 → 推荐安装**：
    若检测不到 `.code-review-graph/` 目录或 MCP 服务不可用，向用户推荐安装。详细安装步骤和用户交互流程见 `references/code-graph-install.md`。用户拒绝或安装失败均不阻塞流程，静默降级到下一优先级。

    **优先级 2 — LSP 引用查找（零安装成本）**：
    1. 按扩展名统计 Tier 5 文件中各语言的文件数量，选取数量最多的语言中的任一文件作为 LSP 探测样本（而非简单取第一个文件，避免首文件恰好是不支持 LSP 的格式）
    2. 对该文件尝试 `lsp_find_references`（选取文件中任意一个导出符号的位置）
    3. 如果返回有效引用结果（≥1 个引用位置）→ 记录 `IMPACT_TOOL=lsp`
    4. **多语言项目补充探测**：如最多语言文件数 < 总 Tier 5 文件数的 60%，对第二多的语言也探测一次，任一成功即 `IMPACT_TOOL=lsp`

    **优先级 3 — Grep 文本搜索（兜底方案，始终可用）**：
    → 记录 `IMPACT_TOOL=grep`

    将 `IMPACT_TOOL` 追加写入 `$TMP_DIR/context.md`。

    > 注意：步骤 14 的任何探测失败或安装失败均不中断 Phase 0 流程，静默降级到下一优先级。用户拒绝安装也不中断流程。

15. **加载项目级 Known Patterns**（已确认 false positive 自动过滤）：

    按以下优先级路径检测项目是否存在 known-patterns 文件：
    1. `docs/review-known-patterns.md`
    2. `.code-review/known-patterns.md`
    3. `CLAUDE.md` 中 `## Code Review 业务上下文` 或 `## 已知业务约束` section

    - **文件存在** → 读取内容，写入 `$TMP_DIR/known-patterns.md`，追加 `KNOWN_PATTERNS=true` 到 `context.md`
    - **文件不存在** → 记录 `KNOWN_PATTERNS=false`，不阻塞流程

    > 此文件用于 Phase 4 自动降级匹配的 issue。格式要求见项目中的文件头说明。
    > Token 成本极低：典型 known-patterns 文件 10-30 条记录约 500-1500 tokens，仅主 agent 在 Phase 4 读取一次。

**如果验证失败**，立即报错并给出纠正建议，不继续后续步骤。

> **为什么不能用两点 diff `<source>..<target>`？**
> 当 target 分支中间合并过 source（如 `git merge master into feature`），两点 diff 会包含 source 在分叉点之后的所有独立提交。使用 `$MERGE_BASE..<target>` 等价于三点 diff `<source>...<target>`，只包含 target 分支自分叉点以来的变更。

### Phase 1: 收集项目上下文（1 个 subagent 或跳过）

**智能跳过判断**：如果主 agent 在 Phase 0 中已获得充分的项目上下文（以下任一条件满足），则跳过 Phase 1 subagent，直接将已有上下文写入 `context.md`：
- 项目的 `CLAUDE.md` 或 `AGENTS.md` 已作为系统指令自动加载（主 agent 可直接获取技术栈、模块结构、代码规范等信息）
- Phase 0 中已从 diff 的变更文件中解析出项目结构信息（如 diff 包含 `pom.xml` / `package.json` 的变更）

**否则**，使用 Task tool 启动 **1 个 subagent** 探索项目架构：

- 读取项目根目录的 `README.md`、`package.json`、`pom.xml`、`build.gradle`、`Cargo.toml`、`go.mod` 等构建配置文件，判断技术栈
- **Monorepo 沿路径向上查找**：对每个变更文件路径，从文件目录开始向根目录回溯，找到第一个含 `CLAUDE.md` / `AGENTS.md` / `package.json` / `pom.xml` / `Cargo.toml` / `go.mod` 的目录作为该文件的"所属模块"。同一模块仅收集一次规范信息
- 列出项目核心目录结构（`ls` 前两层）
- 返回：技术栈描述、项目结构概览、各模块 CLAUDE.md 规则摘要

收到结果后，将项目上下文**追加写入** `$TMP_DIR/context.md`（Phase 0 步骤 10 已创建空骨架）：
- 项目架构、技术栈描述
- `## 子模块规范`：每个识别到的 sub-package 单独一节，含根路径和规范摘要。单模块项目仅包含一条记录。sub-package 缺失 CLAUDE.md 时标注"继承自根"
- PRD 摘要（如提供）

### Phase 2: 启动并行审查 Agent

收到 Phase 1 结果后，使用 Task tool 同时启动审查 agent。

**subagent 数量取决于 Phase 0 的判断（优先级从高到低）：**
1. `BUDGET_MODE=abort-with-summary`（超大 diff）：跳过 Phase 2 审查 agent，仅运行 change-summarizer（基于 `--stat` + commit message）+ 主 agent 直跑 impact-analyzer 概览
2. `FAST_MODE=true`（小 diff）：仅启动 **3 个 subagent**（change-summarizer + bug-detector + error-handling-auditor）
3. `CHANGE_TYPE=test_only`：仅启动 **2 个 subagent**（change-summarizer + test-coverage-analyst）
4. `CHANGE_TYPE=config_only`：仅启动 **2 个 subagent**（change-summarizer + compliance-auditor）
5. `CHANGE_TYPE=security_related`：启动 **7 个 subagent** + bug-detector 接收额外安全审查指令（引用 `references/bug-patterns.md` 中的 OWASP patterns）
6. `CHANGE_TYPE=normal`（默认）：启动 **7 个 subagent**

> **impact-analyzer 不作为 subagent 启动**（见下方「影响范围分析 — 主 agent 直接执行」），改由主 agent 在 Phase 2 中直接调用 Code Graph MCP / LSP / Grep 工具完成。原因：impact-analyzer 需要调用 MCP 工具 + 读取多个大文件 + 生成分析，subagent prompt + 上下文经常超出模型 token 上限（实测 kimi-k2.5 的 262K 限制被突破），且主 agent 本身可直接访问这些工具。

**Subagent 模型选择建议**（非强制，主 agent 可根据实际可用模型灵活选择）：

| Agent | 建议 category/type | 理由 |
|-------|-------------------|------|
| logic-simulator | `deep` 或 `ultrabrain` | 需要深度推理能力做 dry-run 模拟 |
| bug-detector | `unspecified-high` 或 `ultrabrain` | 纯推理分析 diff 正确性，不需要 codebase 探索工具 |
| change-summarizer | `unspecified-low` 或 `explore` | 技术要求低，主要是阅读和总结 |
| type-design-reviewer | `quick` 或 `explore` | 无类型变更时 25 秒即退出，不需要强模型 |
| error-handling-auditor | `explore` | 标准检查模式 |
| test-coverage-analyst | `explore` | 标准检查模式 |
| compliance-auditor | `explore` | 规则匹配为主 |

**bug-detector 职责边界**（避免与 impact-analyzer 重复导致耗时过长）：
- bug-detector **只分析 diff 本身的代码正确性**：逻辑错误、类型安全、边界条件、安全漏洞
- **不做** codebase-wide 搜索（如搜索消费方、检查其他同类未修复文件） — 这是主 agent impact-analyzer 的职责
- **不做** 项目结构探索（如读取 pom.xml、搜索配置文件） — 这些信息在 context.md 中已提供
- 在 bug-detector prompt 的 MUST NOT DO 中明确：`不要广泛搜索消费方或探索项目结构，影响范围分析由主 agent 负责。聚焦 diff 本身的代码正确性。但允许以下定点验证（≤2次工具调用）：(1) 验证构造函数/工厂方法的实际参数约束；(2) 验证接口方法的异常签名（受检/非受检）；(3) 确认某个 constant/enum 的实际定义。`

**Agent 输出格式约束**（减少思考过程噪音，加快 Phase 3 结果收集）：

每个 agent prompt 末尾追加以下约束（~50 tokens）：
```
**输出格式约束**：
- 直接输出审查结果，不要输出分析过程描述（如"让我检查..."、"我注意到..."）
- 仅输出结构化 Issue 列表 + 总结结论
- 每个 issue 必须包含 validation_steps 字段
- 无问题时直接输出"未发现问题"+ 一句话原因，不要展示无意义的检查步骤
```

**文件分级对 agent 的影响**（Phase 0 Tier 分级在此生效）：
- 每个 agent 的 prompt 中包含 `$TMP_DIR/diff-index.md` 路径，供 agent 判断哪些文件与自己相关
- **change-summarizer**: 读取 `diff-full.txt`，处理所有 Tier 2-5 文件，Tier 1 仅标注"锁定/生成文件更新"
- **compliance-auditor**: 读取 `diff-with-config.txt`，处理 Tier 3（配置）+ Tier 4（安全敏感）+ Tier 5（代码）
- **其余 5 个审查 subagent**: 读取 `diff-code-only.txt`，仅处理 Tier 4（安全敏感）+ Tier 5（源代码）文件的 diff（不含 `AGENTS.md`/`CLAUDE.md`）
- **impact-analyzer**: 由主 agent 直接执行（不作为 subagent），使用 Code Graph MCP / LSP / Grep 工具
- Tier 0 文件不在 diff 中（已被排除），无需任何 agent 处理

#### Token 优化：分层文件引用替代 prompt 嵌入

**每个 agent 的 prompt 构造方式**（关键 token 节省点）：

**当 `EMBED_MODE=true`（diff ≤ 150 行）时**：直接将 diff 内容嵌入每个 agent 的 prompt 中，省去 agent 的 Read 工具调用。prompt 结构：

```
你的任务是审查代码变更。

**完整 diff**：
[直接嵌入 diff 内容]

**项目上下文**：
[嵌入 context.md 内容或关键摘要]

**你的角色说明**（从下方内容获取）：
[此处嵌入对应 agent 的 .md 文件中的角色说明和审查要点，约 60-80 行]

**重要**：使用中文输出审查结果，技术术语、代码路径、方法名保持英文。
```

当 `UNIFORM_PATTERN=true` 时，进一步优化：只嵌入一个代表性文件的 diff + "其余 N 个文件变更模式相同（`文件列表`）"。

**当 `EMBED_MODE=false`（diff > 150 行或 BUDGET_MODE != normal）时**：不要将 diff 全文嵌入每个 agent 的 prompt。代替方案：

```
你的任务是审查代码变更。

**审查上下文文件**（请使用 Read 工具读取）：
- diff 元数据索引: `{project_root}/$TMP_DIR/diff-index.md`（先读此文件判断哪些文件与你相关）
- diff 内容: `{project_root}/$TMP_DIR/{对应的diff文件}`
- diff 统计: `{project_root}/$TMP_DIR/diff-stat.txt`
- 项目上下文: `{project_root}/$TMP_DIR/context.md`

**你的角色说明**（从下方内容获取）：
[此处嵌入对应 agent 的 .md 文件中的角色说明和审查要点，约 60-80 行]

**重要**：使用中文输出审查结果，技术术语、代码路径、方法名保持英文。
```

**Agent-Diff 文件映射**：
| Agent | 读取的 diff 文件 | 额外文件 |
|-------|-----------------|---------|
| change-summarizer | `diff-full.txt` | `commits.md` |
| compliance-auditor | `diff-with-config.txt` | — |
| bug-detector | `diff-code-only.txt` | `references/bug-patterns.md`（security_related 模式下） |
| logic-simulator | `diff-code-only.txt` | `commits.md` |
| 其余 3 个 agent | `diff-code-only.txt` | — |

这样做的原因：
1. 中等 diff 中 30% 可能是配置/文档文件，6 个代码审查 agent 不需要读取这些 → 节省 ~30% token
2. diff-index.md 让 agent 能快速跳过无关文件（如 type-design-reviewer 看到无类型定义 → 直接跳过）→ 额外节省 20-40%
3. 综合节省预估：相比全量单文件方案，Phase 2 token 消耗减少 40-50%

#### Chunked 模式 prompt 构造（`BUDGET_MODE != normal` 时）

当存在多个 chunk 时，每个审查 agent 的 prompt 中额外列出分片文件：

```
**审查上下文文件**（请使用 Read 工具读取）：
- diff 元数据索引: `{project_root}/$TMP_DIR/diff-index.md`（先读此文件，关注 chunk_id 列确定你需要读哪些 chunk）
- diff 分片: `{project_root}/$TMP_DIR/diff-chunks/chunk-001.txt`, `chunk-002.txt`, ...
- diff 统计: `{project_root}/$TMP_DIR/diff-stat.txt`
- 项目上下文: `{project_root}/$TMP_DIR/context.md`

**审查流程**：按 chunk 顺序逐个 Read，每个 chunk 内逐文件审查。全部 chunk 审查完毕后，合并跨 chunk 的相似 issue 去重，输出最终 issue 列表。
对 oversize=true 的 chunk，采用「摘要审查」策略（仅扫描签名、异常处理结构、敏感模式），跳过逐行 dry-run。
```

**关键约束**：主 agent **不为每个 chunk 启动独立的 subagent 实例**。task 总数始终为 agent 数（M），不是 chunk_count × M。每个 agent 内部串行读多 chunk，最终自行合并去重。

#### 7 个审查 Subagent

| # | Agent | 职责 | 特殊要求 |
|---|-------|------|----------|
| 1 | change-summarizer | 按功能模块分组描述变更内容 | 不产出 issue，不参与打分 |
| 2 | bug-detector | 识别 bug、逻辑错误和安全漏洞 | — |
| 3 | error-handling-auditor | 识别 silent failure 和不充分错误处理 | — |
| 4 | test-coverage-analyst | 识别关键测试缺口 | — |
| 5 | type-design-reviewer | 分析类型设计和 invariant 执行 | 无类型变更时快速跳过 |
| 6 | logic-simulator | dry-run 模拟 + 需求对照 | 如有 PRD，同时验证需求 |
| 7 | compliance-auditor | 验证 CLAUDE.md 和项目规范合规 | 无 CLAUDE.md 时快速跳过 |

每个 subagent 的详细指令从 `agents/` 目录对应的 `.md` 文件读取。评分 agent（#2-#7）共享 `agents/_shared-rules.md` 中的通用规则（已有问题处理、强制验证规则、输出格式约束）。

#### 影响范围分析 — 主 agent 直接执行（非 subagent）

**impact-analyzer 由主 agent 在 Phase 2 中直接执行**，与 subagent 并行进行。不委派为 subagent 的原因：
1. 需要调用 Code Graph MCP / LSP / Grep 等工具，主 agent 可直接访问
2. subagent prompt + 上下文 + 工具调用经常超出低端模型的 token 上限
3. 影响分析结果在 Phase 4 交叉验证中被主 agent 直接使用，无需序列化传递

**执行方式**：在启动 7 个 subagent 之后，主 agent 立即根据 `IMPACT_TOOL` 开始影响分析：

1. **`IMPACT_TOOL=code-graph`**:
   - 从 diff 中提取实际变更的公共符号（方法名、类名等），写入变量
   - 调用 `get_impact_radius_tool(changed_files=[...], max_depth=3)`
   - **Token 控制**：如返回 `impacted_nodes > 100`，使用 `detail_level="minimal"` 减少输出体积；如 > 300，仅保留 depth=1 的直接影响者
   - **God Class 过滤**（关键）：如返回的 `changed_nodes > 50`，说明变更文件是大型类，blast radius 数据噪声过大。此时改用 `query_graph_tool(pattern="callers_of", target="方法名")` 逐个查询**实际变更方法**的调用方，而非依赖文件级扫描
   - **God Class fallback 策略**：详见 `agents/impact-analyzer.md` 中的 God Class 过滤和降级规则
   - 对关键符号（签名变更、破坏性变更）补充 `query_graph_tool(pattern="callers_of")`
   - 评估每个引用的影响程度（🚨/⚠️/ℹ️）
   - 将结果暂存，待 Phase 4 使用

2. **`IMPACT_TOOL=lsp`**:
   - 对每个变更公共符号调用 `lsp_find_references`
   - 排除 diff 中已包含的文件和构建产物目录
   - 汇总引用位置

3. **`IMPACT_TOOL=grep`**:
   - 对每个变更公共符号使用 Grep 工具搜索
   - 跳过过于通用的符号名（如 `get`、`set`）

影响分析的输出格式参考 `agents/impact-analyzer.md`。

#### 上游消费者类型安全检查（IS_BUGFIX=true 时额外执行）

当 `IS_BUGFIX=true` 且变更文件涉及以下模式时，主 agent 在影响分析中额外执行消费者兼容性验证：

**触发条件**（任一命中即执行）：
- 变更文件实现了缓存/序列化相关接口（如 `IRemoteCacheable`、`Serializable`、`serialize()`/`deserialize()` 方法对）
- 变更修复了导致方法"总是返回固定值"的 bug（如 serialize 总返回空字节、连接总失败等）
- diff 修复了异常处理导致的 silent failure（之前总走 catch → null/默认值，现在可能正常返回）

**检查步骤**（结构化检查清单，按顺序执行）：
1. **确定修复前的返回行为**：分析旧代码在 bug 存在时实际返回什么（null? 空? 异常?）
   - 从 diff 的 `-` 行推断旧代码路径的实际返回值
   - 记录：`旧行为 = [描述]`
2. **Grep 搜索所有消费方**：对修复所在方法名搜索调用方
   ```
   Grep(pattern="方法名|CacheHelper.*new 类名", include="*.java")
   ```
   - 记录：找到 N 个消费方，列出文件:行号
3. **逐个验证消费方类型安全**（对每个消费方逐一检查）：
   - [ ] 返回值类型转换：`(TargetType) result` 是否在修复后仍然安全？
   - [ ] null 检查逻辑：消费方是否只处理了 null 分支而缺少非 null 处理？
   - [ ] 后续操作：消费方是否对返回结果做了假设（如假设永远是 null → 依赖 DB fallback）？
   - 使用 `Read filePath offset=line-10 limit=20` 读取消费方上下文确认
4. **记录发现**：任何类型不安全或假设冲突作为 🚨 Critical issue 记入影响分析结果
5. **检查同类未修复点**：搜索是否有其他文件存在相同 bug 模式未被修复
   ```
   Grep(pattern="相同的有bug代码模式", include="*.java")
   ```

**输出格式**（追加到影响分析结果中）：
```markdown
### 上游消费者兼容性（Bug-Fix 行为翻转检查）

| 调用方 | 旧行为 | 新行为（修复后） | 兼容性 |
|--------|-------|----------------|--------|
| MailServiceImpl:2712 | (Long) null → OK | (Long) MailId → ClassCastException | ❌ 不兼容 |
| AuditServiceImpl:213 | (AuditRule) null → null | (AuditRule) AuditRule → OK | ✅ 兼容 |
```

> 此检查仅在 `IS_BUGFIX=true` 且触发条件命中时执行，非 bugfix 变更完全不触发（0 额外开销）。

### Phase 3: 等待所有 Agent 完成

- 依次收集每个 subagent 的审查结果
- **在所有 Agent 完成前，不要向用户输出任何中间结果**
- 暂存所有结果，待 Phase 4 统一处理

**输出收集优化**（防止输出截断，含显式终止条件）：
- **首选策略**：先使用 `background_output(task_id="...")` 获取 task result summary（不带 `full_session`），这通常包含 agent 的最终输出且 token 消耗最少
- **重试 1**：如首选截断或内容不完整，改用 `background_output(task_id="...", full_session=true, include_tool_results=false, include_thinking=false, message_limit=8)` 获取更多消息上下文（FAST_MODE 下 `message_limit=6`，正常模式下 `message_limit=8`）
- **重试 2**：如仍被截断，再次尝试 `background_output(full_session=true, message_limit=5)`（进一步减少消息数量）
- **最终重试**：使用 `session_id` 继续对话，要求 agent 仅输出 issues 摘要：`prompt="请仅输出你发现的 issues 列表，格式为：Issue N: 标题 | 文件:行号 | 置信度 | 严重级别 | 一句话描述。不需要代码片段和详细分析。"`
- **终止**：上述链全部失败（最多 2 次重拉 + 1 次 session_id 续问）后停止重试。报告中对应 agent section 标注"⚠️ 输出收集失败，原始 task_id: [id]"，并尝试从已有部分输出提取最简 issue 列表，**不阻塞** Phase 4

### Phase 4: False Positive 过滤 + 置信度二次评分

用独立视角验证每个问题的真实性，降低误报率。

**Phase 4 简化模式**（当 issue 总数 ≤ 8 时）：
- 跳过严格的表格格式输出，直接在内部完成评分
- 验证仍然执行（confidence >= 75 必须验证），但结果内联到 Phase 5 报告中
- 交叉验证仍然执行，但不单独输出中间表格
- 原因：少量 issue 时严格的中间格式增加流程开销但不增加质量

对 Phase 2 中 Agent 2-7 报告的所有 issue（change-summarizer 和 impact-analyzer 不参与打分），由主 agent 逐一进行二次评估。

**评估标准（0-100）：**
- **0**: 明显 false positive，经不起推敲
- **25**: 可能是问题，但也可能是误报，无法验证
- **50**: 是真实问题，但可能是 nitpick。相对整个变更不太重要
- **75**: 高度确信。double-checked 确认是真实问题
- **100**: 绝对确定。double-checked 确认，会频繁发生

**已存在问题的处理规则（非本次 diff 引入的问题）：**
- **已存在 + 非特别严重** → 强制降级到 Low Confidence 组，confidence 上限 40，标注 `[已有问题]`
- **已存在 + 特别严重**（安全漏洞、数据丢失、系统崩溃风险）→ 保留原级别，但标注 `[已有问题]`

**其他应被视为 False Positive 的情况：**
- 资深工程师不会指出的小问题
- Linter、typechecker 或 compiler 会捕获的问题
- CLAUDE.md 中未明确要求的通用代码质量问题
- 代码中已通过 lint ignore 注释明确豁免的问题
- 用户未修改的行上的问题（除非是"已存在 + 特别严重"）
- **匹配项目 Known Patterns 的问题**（见下方）

**Known Patterns 自动降级（`KNOWN_PATTERNS=true` 时执行）：**

读取 `$TMP_DIR/known-patterns.md`，对每个 issue 逐条匹配 FP 记录：

1. **匹配规则**：issue 的「代码模式/建议内容」与 FP 记录的「模式」字段语义相关，**且** issue 涉及的文件路径匹配 FP 记录的「影响文件」glob 模式
2. **匹配命中** → confidence 强制降至 **0**，标注 `[已确认 FP — 见 known-patterns FP-XXX]`
3. **匹配不确定** → 不降级，保留原始评分

> 设计原理：known-patterns 是项目团队明确确认的业务事实，优先级高于 agent 推理。匹配即降级，无需二次验证。但匹配必须满足"模式 + 文件范围"双重条件，避免过度过滤。

**控制流验证（Phase 4 必须执行，主 agent 减压策略）：**

对每个 confidence >= 75 的 issue，按 `agents/_shared-rules.md` 中的「强制验证规则」逐一验证。**主 agent 不重读完整 diff 文件**，而是：
1. 从 issue 提取 `file:line`
2. 使用 `Read filePath offset=line-30 limit=60` 读取局部目标文件源码（当前 target 的真实文件，不是 diff）
3. 必要时用 Grep 工具按符号名搜索调用方
4. 据此判断验证是否通过

**归属验证（Phase 4 最高优先级，在其他验证之前执行）：**

对每个标记为 `🔴 本次引入` 且 confidence >= 50 的 issue，主 agent **必须**验证归属正确性：

1. **快速预筛 — 查 diff-index.md 的 `changed_line_ranges` 列**：
   - 取 issue 引用的 `file:line`
   - 在 diff-index.md 中找到该文件的 `changed_line_ranges` 值（如 `16-48,85-160,320-440`）
   - 检查 issue 的 line 是否落在任一范围内
   - **不在范围内** → 直接标记为 `[已有问题]`（无需 blame，该行连 diff `+` 前缀都没有）
   - **在范围内且 confidence < 75** → 暂定为「本次引入」（低置信 issue 不值得额外 blame 验证）
   - **在范围内且 confidence ≥ 75** → **必须执行下方 git blame 做最终裁定**（防止 Revert-and-re-add 模式导致误归属）

2. **git blame 权威裁定**（confidence ≥ 75 的 issue 必须执行，无论 changed_line_ranges 结果如何）：
   ```bash
   git blame -L <line>,<line> $TARGET -- <file> --porcelain | grep "^[0-9a-f]\{40\}" | head -1
   ```
   取返回的 commit SHA，然后：
   ```bash
   git merge-base --is-ancestor <blame_commit> $MERGE_BASE && echo "BEFORE_RANGE" || echo "IN_RANGE"
   ```
   - 输出 `BEFORE_RANGE`（blame commit 是 MERGE_BASE 的祖先）→ 该行在 review range 之前就存在 → 标记为 `[已有问题]`
   - 输出 `IN_RANGE`（blame commit 不是 MERGE_BASE 的祖先）→ 该行确实由 range 内 commit 引入 → 确认为「本次引入」

   > ⚠️ **为什么 changed_line_ranges 不够？** 当 review range 内存在 Revert commit（如 `[AI] 代码修改` + `Revert "[AI] 代码修改"`）时，git diff 算法会将「始终存在的代码」标记为 `+` 行（因中间被删后又恢复），导致 changed_line_ranges 包含该行号，但 blame 能正确追溯到原始引入 commit（早于 MERGE_BASE）。

3. **归属验证不通过时的处理**：
   - 将「已有/本次」列改为 `[已有问题]`，追加 `(Phase 4 归属验证纠正)`
   - confidence 降至 min(当前值, 40)
   - 如果该 issue 原本为 Critical/Important 且问题确实严重（安全/数据丢失），保留在报告中但标注 [已有问题]
   - 如果该 issue 为一般性问题 → 降入 💬 Low Confidence 组

> 设计原理：Agent 读取大 diff 时容易混淆归属，尤其遇到 Revert-and-re-add 模式时（中间 commit 修改后又 revert，diff 显示旧代码为 `+` 行）。`changed_line_ranges` 作为快速预筛（排除明显不在 diff 中的行），`git blame` 作为高置信 issue 的权威裁定（成本极低，单次 < 100ms），两者配合覆盖所有归属误判场景。

**NPE/字段缺失类 issue 额外验证**：
当 issue 论据为"某 Map/集合可能不包含某 key"或"某字段可能为 null"时，除了读取目标文件，还必须验证该对象的**实际构造路径**：
1. Grep 搜索 `new ClassName(` 或对应工厂方法
2. Read 构造调用方确认传入参数的约束
3. 如所有构造路径都保证了完整性 → confidence 降至 0

**catch 范围扩大类 issue 额外验证**：
当 issue 论据为"catch 从精确类型扩大到 Exception 会掩盖根因"时，必须确认：
1. catch 块内是否 re-throw 并保留原始异常为 cause（如 `new XxxException(msg, e)`）
2. 如果保留了 cause → 异常链完整透传，不存在信息丢失，confidence 上限 40
3. 如果 catch 后仅 log 或 return 默认值 → 才属于真正的"掩盖"

不通过则强制降分至 0。

**交叉验证（Phase 4 额外执行）：**

对 confidence >= 80 的 issue，利用多 agent 结果互相印证或否定：

1. **多 Agent 共识加分**：如果 2 个以上 agent 对同一文件的同一行号范围报告了相关 issue → 对该 issue confidence +10（上限 100）。同时将重叠 issue 合并为一个（保留 confidence 更高的描述）。
   - **行号匹配半径动态计算**：文件总行数 < 200 → ±10 行；> 1000 → ±3 行；其余 ±5 行；至少一方为 Critical 时额外 +5 行（避免漏合并真正的同一 Critical 问题）
   - **共识加分的前置条件**（不满足则不加分，仅合并取最高 confidence）：
     - agent 通过**不同分析视角**得出相同结论（如 bug-detector 从类型安全角度 + logic-simulator 从状态机模拟角度）
     - 不同 agent 给出了**不同的触发路径/场景**
     - **不适用**共识加分的情况：所有 agent 描述的是同一个底层现象（如都说"字段读写非原子"），不同 agent 的描述可以 100% 互相推导（A 是 B 的子集或重新表述），或所有 agent 的 validation_steps 使用了相同工具调用和相同推理链 → 视为同源重复，仅取最高 confidence，不 +10
2. **Logic-simulator 覆盖降分**：如果 logic-simulator 的 dry-run 模拟明确覆盖了该代码路径且未发现问题 → confidence -15
3. **Impact 影响力调整**：如果 impact-analyzer 显示该函数/方法无外部调用方（仅文件内部使用）→ severity 降一级（Critical→Important, Important→Minor），confidence 不变

**过滤规则**：
- 最终得分 < 50 → 💬 Low Confidence 组
- 得分 50-79 → ℹ️ Minor 组
- 得分 80-89 → ⚠️ Important 组
- 得分 90-100 → 🚨 Critical 组

**Phase 4 输出模板**（主 agent 按此表格逐一填写，确保一致性）：

```markdown
## Phase 4 二次评分结果

| # | Issue 标题 | 来源 Agent | 文件:行号 | 原始置信度 | 已有/本次 | 交叉验证调整 | 最终得分 | 分组 |
|---|-----------|-----------|----------|----------|----------|------------|---------|------|
| 1 | [标题] | [agent名] | [file:line] | [0-100] | 本次引入 | 共识+10 / 模拟覆盖-15 / 无调用方降级 / 无 | [0-100] | 🚨/⚠️/ℹ️/💬 |
| 2 | ... | ... | ... | ... | ... | ... | ... | ... |

**验证记录**（confidence >= 75 的 issue 必填）：
- Issue #N: [验证步骤] → [通过/不通过，不通过则降至 0]
```

### Phase 4.5: 自检质量门

Phase 4 完成后、Phase 5 报告生成前，主 agent 执行以下自检。所有自检失败的 issue **不阻塞流程**，按规则降级或合并。

**检查项：**

1. **Critical/Important 必须有修复建议**：如果"修复建议"字段为空或仅含通用文本（如"需要修复"）→ confidence -15
2. **重复 issue 合并**：两条 issue 标题相似度 > 0.8 且 file:line 在动态匹配半径内（使用 Phase 4 同一计算规则）→ 合并为一条，保留 confidence 较高者的描述，confidence 取两者最大值
3. **行号超出 diff 范围**：issue 引用的 file:line 不在 `diff-index.md` 记录的任何 hunk 行号范围内 → 标记"⚠️ 行号可疑"，confidence -25
4. **验证工具调用记录缺失**：confidence ≥ 75 的 issue 来源 agent 输出中找不到 `validation_steps` 字段 → confidence -25，并在报告中标注"未通过验证检查"

**自检结果输出**：作为简短 footer 段落附在主报告末尾（见 `references/report-template.md` 的 Phase 4.5 段）：
```
Phase 4.5 自检：合并 N 条、降级 M 条、标记可疑 K 条
```

### Phase 5: 精确提交人标注 + 生成并保存报告

#### Step 1: 按文件批量 blame 获取精确提交人

对 Phase 4 中所有来源为「本次引入」的 issue，**按文件分组**执行 `git blame`（避免逐 issue 执行的低效率）：

```bash
# 对每个包含 issue 的文件只执行一次 blame
git blame -L <start1>,<end1> -L <start2>,<end2> <target> -- <file> --porcelain
```

- 将同一文件内多个 issue 的行号范围合并到一次 blame 调用
- 从 blame 输出中提取 `author` 字段，按 issue 行号匹配提交人
- 如果行号范围内有**多个不同 author**，全部列出并去重
- 如果 issue 未标注具体行号，回退为 `git log --pretty=format:"%an" --follow $MERGE_BASE..<target> -- <file>`
- **只对「本次引入」的 issue 执行 blame**，「已有问题」不需要

**归属校验兜底**（Phase 5 最终安全网）：

对每个执行 blame 的 issue，在获取 author name 的同时**顺带验证归属**：

1. 从 blame 输出中提取 commit SHA（porcelain 格式第一行即为 40 位 SHA）
2. 执行归属检查：
   ```bash
   git merge-base --is-ancestor <blame_SHA> $MERGE_BASE
   ```
3. 如果为 `true`（blame commit 在 range 之前）且 issue 当前仍标记为「本次引入」：
   - **立即纠正**为 `[已有问题]`，confidence 降至 min(当前值, 40)
   - 在报告 issue 的描述末尾追加：`⚠️ Phase 5 归属校验纠正：git blame 显示该代码由 commit <short_sha> 引入，早于本次 review range`
   - 重新评估该 issue 的分组（大概率降入 💬 Low Confidence）

> 此步骤是 Phase 4 归属验证的兜底措施。正常情况下 Phase 4 已完成所有归属验证，Phase 5 不应再发现归属错误。如果频繁触发，说明 Phase 4 的归属验证步骤执行不充分，需检查原因。

#### Step 2: 报告生成

读取 `references/report-template.md` 获取报告模板，严格按模板填充。

**COMPACT_REPORT 模式**（小变更精简报告，减少空 section 噪音）：

当同时满足以下条件时，启用 `COMPACT_REPORT=true`：
- Phase 4 最终 issue 总数 < 5
- 无 Critical issue
- `FAST_MODE=true` 或 `UNIFORM_PATTERN=true`

COMPACT_REPORT 模式下的报告裁剪规则：
- **移除空 section**：「需求对照」（无 PRD 时）、「Blast Radius 概览」（非 code-graph 模式时）直接不输出标题
- **合并「审查速览」和「审查总结」**：Executive Summary 末尾直接附上 issue 计数表格，不重复
- **「补充分析」section 简化**：无模拟追踪表时不输出 logic-simulator 小节；无覆盖率矩阵时不输出 test-coverage 小节
- **「变更概览」和「变更内容说明」合并**：文件列表后直接跟变更描述，不分两个 section

非 COMPACT_REPORT 模式时，仍严格按 13 section 模板输出（保持大变更报告的完整性和结构化）。

**新增 section 的数据来源**：
- 「📋 审查速览」→ 主 agent 综合 Phase 4 结果生成，采用卡片式换行布局（每个指标标签独占一行，值另起一行，emoji 图标辅助扫读）。数据来源：变更规模从 diff-stat 取，风险等级根据 Critical/Important 数量判断，关键发现汇总 Phase 4 各分组计数
- 「🎯 风险评估」→ 主 agent 根据各 agent 结果打分（安全性←bug-detector安全issue, 可靠性←bug+logic issue, 复杂度←diff特征, 测试覆盖←test-coverage, 影响范围←impact 🚨/⚠️ 数量）
- 「🧪 回归测试建议」→ 从 Phase 4 Critical/Important issue + impact-analyzer 的 🚨/⚠️ 影响点自动生成
- 「✅ 值得肯定的实践」→ 从各 agent "无问题"结论中提取正面评价 + 主 agent 识别的良好实践

**补充分析 section 的填写规则**（避免 issue 双重列出）：
- 「代码审查结果」section 按 confidence 分组列出**所有** issue（这是 issue 的唯一完整列表）
- 「补充分析」section（逻辑模拟、测试覆盖、合规检查）只放**补充上下文**（模拟追踪表、覆盖率矩阵等），用 `→ Issue #N` 交叉引用回主列表，不重复列出 issue

**保存和输出步骤：**
1. 按模板汇编所有审查结果

   **输出软上限**（防止报告本身超大）：
   - 单 issue 证据片段 ≤ 30 行（超出时截断并标注"... (证据片段已截断，原始 N 行)"）
   - 单 issue 总长 ≤ 80 行

   **大量 issue 折叠**（issue 总数 > 50 时）：
   - Low Confidence 组使用 markdown `<details>` 折叠详情，外层仅显示"💬 Low: N 个低置信问题（点击展开）"

   **增量写入**（issue 总数 > 100 或 `BUDGET_MODE=per-file` 时）：
   - 先写入报告骨架（Executive Summary + 元信息 + 变更概览）到目标文件
   - 再分组追加内容（变更摘要 → 影响范围 → 代码审查结果 → 补充分析 → 总结）
   - 避免一次性拼装超大字符串

2. **生成简短变更描述**（用于报告文件名）：
   - 从 change-summarizer 的变更模块标题（"模块一: XXX"、"模块二: YYY"）中提取关键词
   - 提取规则：取前 2-3 个模块名称，用短横线拼接，每个名称压缩为 2-4 字中文关键词（如"用户认证"→"认证"、"邮件通知"→"邮件通知"）
   - 仅有一个模块时直接使用其压缩关键词
   - 过滤掉无意义词汇（"其他"、"杂项"、"依赖更新"等不作为主关键词，除非是唯一模块）
   - 最终长度控制在 30 字以内
   - 示例：模块有"用户登录"、"权限管理"、"API接口" → 文件名片段 `认证与权限接口调整`
   - 特殊情况：如 `BUDGET_MODE=abort-with-summary` 无法生成模块标题，从 diff-stat 的文件路径中推断（取变更行数最多的前 2-3 个文件的公共目录或功能名）
3. **保存报告到文件**: `{PROJECT_ROOT}/docs/code-review-report/{project-name}-{YYYY-MM-DD}-{简短变更描述}.md`
   - `{PROJECT_ROOT}` = `git rev-parse --show-toplevel` 获取的仓库绝对路径
   - `{project-name}` = 当前仓库目录名
   - `{YYYY-MM-DD}` = 今天的日期
   - `{简短变更描述}` = 上一步提取的关键词（如"认证与权限接口调整"）
   - 文件名中不使用空格和特殊字符（仅中文、字母、数字、短横线）
   - **必须使用绝对路径**保存和输出，不要使用相对路径 `./`
4. 打印完整报告到终端，并在末尾以绝对路径显示报告保存位置：
   ```
   审查完成 ✅

   报告已保存到 /absolute/path/to/project/docs/code-review-report/{project-name}-{YYYY-MM-DD}-{简短变更描述}.md
   ```
5. 如文件已存在则在文件名末尾加数字，禁止覆盖已有报告
6. **清理临时文件**: `rm -rf "$TMP_DIR"`（包含 diff-full.txt, diff-code-only.txt, diff-with-config.txt, diff-stat.txt, diff-index.md, file-tiers.md, context.md, commits.md, diff-budget.md, diff-chunks/）

---

## 故障处理

出现异常时参考 `references/error-handling.md`。**核心原则**：任何单点故障都不阻塞整个审查流程——标注异常后继续。

---

## 核心原则

1. **先摘要后审查**：变更说明是报告最核心的部分，让读者先理解"改了什么"再看"有什么问题"
2. **影响范围可见**：搜索整个仓库，找出 diff 之外可能被波及的代码
3. **高信号低噪声**：通过 Phase 4 的二次评分 + 交叉验证过滤误报，提高问题可信度
4. **已有问题降级**：非本次变更引入的问题，除非特别严重，否则降级处理
5. **视觉区分度**：通过 🚨⚠️ℹ️💬 emoji 标记让不同严重级别一目了然
6. **输出稳定性**：严格按固定模板生成报告，同样输入产出结构一致的输出
7. **全量保留**：所有 issue 均保留在报告中，低分问题标注为参考，不丢弃
8. **需求对照**：如提供 PRD，对照验证实现完整性
9. **项目架构感知**：先理解项目技术栈和规范再审查，减少不适用的检查
10. **中文输出**：报告和描述用中文，技术术语、代码路径、方法名保持英文
11. **Token 预算化**：按字节估算 token 占用，决定 normal / chunked / per-file / abort-with-summary 模式，避免上下文超限
12. **文件分级过滤**：按 Tier 0-5 分级处理变更文件，binary/lock/文档/配置文件不浪费审查 agent 资源，安全敏感文件强制审查
13. **Scope 预标注**：Phase 0 集中判定每个文件的执行上下文（request_handler/startup/scheduled/test/library/unknown），避免多 agent 分歧
14. **交叉验证**：Phase 4 利用多 agent 共识加分、logic-simulator 覆盖降分，行号匹配半径按文件长度动态计算
15. **自检质量门**：Phase 4.5 校验修复建议非空、重复 issue 合并、行号在 diff 范围内、验证工具调用记录存在
16. **30 秒速览**：报告以 Executive Summary 开头，读者无需通读全文即可获得风险等级和行动建议
17. **同质变更加速**：检测批量机械性修复（UNIFORM_PATTERN），减少冗余 agent 和重复模拟，对代表性文件审查一次即可
18. **小 diff 直达**：小变更（EMBED_MODE）直接嵌入 diff 到 agent prompt，省去文件读取往返，降低 latency
19. **职责隔离**：每个 agent 只做自己的事 — bug-detector 分析 diff 正确性，impact-analyzer 搜索消费方，互不越界避免重复工作和耗时膨胀
20. **Known Patterns 沉淀**：项目级 `docs/review-known-patterns.md` 记录已确认的 false positive，Phase 4 自动匹配降级，避免相同误报反复出现

## 使用示例

```
/super-code-review-cn 86a06f63                          # 审查单个 commit
/super-code-review-cn main feature-branch               # 分支对比
/super-code-review-cn abc123 def456                     # 两个 commit 之间
/super-code-review-cn origin/release-1.0 origin/release-1.1  # 远程分支对比
/super-code-review-cn HEAD~10 HEAD                      # 最近 10 个 commit
/super-code-review-cn main feature-branch ./docs/prd.md # 带 PRD 需求文档
```
