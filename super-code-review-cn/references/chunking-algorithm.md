# Diff 分片算法

本文件供 SKILL.md Phase 0 步骤 8「运行 diff 命令」在 `BUDGET_MODE != normal` 时引用。核心原则：**按文件级粒度装箱，绝不切割单文件 diff**。

## 算法：按文件贪心装箱（First-Fit Decreasing）

```
INPUT: files = [(path, diff_bytes), ...]  # Tier 4-5 文件
       limit = single_chunk_byte_limit    # 来自 token-budget.md

1. 按 diff_bytes 从大到小排序
2. chunks = []
3. for (path, size) in files:
     if size > limit:
         # 超大单文件：单独成片
         chunks.append({ id: next_id(), files: [(path, size)], oversize: true })
     else:
         # 找到第一个能放下的 chunk
         placed = false
         for chunk in chunks where not chunk.oversize:
             if chunk.total + size <= limit:
                 chunk.files.append((path, size))
                 chunk.total += size
                 placed = true
                 break
         if not placed:
             chunks.append({ id: next_id(), files: [(path, size)], oversize: false })
4. return chunks
```

## chunk_id 命名规则

- 编号从 `001` 开始，三位零填充：`chunk-001`, `chunk-002`, ...
- 文件名：`$TMP_DIR/diff-chunks/chunk-NNN.txt`
- 写入顺序：每个 chunk 内按文件原始字典序排列；chunk 间按编号顺序

## chunk 文件内容格式

```
=== CHUNK chunk-001 (oversize=false, files=3, total_bytes=38421) ===

=== FILE: src/auth/login.ts ===
[git diff 输出对应文件部分]

=== FILE: src/auth/session.ts ===
[git diff 输出对应文件部分]

=== FILE: src/auth/token.ts ===
[git diff 输出对应文件部分]
```

每个 `=== FILE: ... ===` 开头的标记必须独占一行，便于 agent 在合并 issue 时区分文件来源。

## diff-index.md 中的 chunk_id 列

`diff-index.md` 表头新增 `chunk_id` 列，记录每个 Tier 4-5 文件所属的 chunk：

| 文件路径 | Tier | scope | chunk_id | oversize | +行/-行 | has_type_definitions | has_error_handling | has_async_code | has_public_api_change | is_test_file |
|---------|------|-------|----------|----------|---------|---------------------|-------------------|---------------|----------------------|-------------|
| src/auth/login.ts | 5 | request_handler | chunk-001 | false | 45/12 | false | true | true | false | false |
| src/migrations/001_init.sql | 5 | startup | chunk-002 | true | 3500/0 | true | false | false | false | false |

## Oversize 文件处理

`oversize=true` 的 chunk 仅含一个文件，该文件 diff 单独超过 `single_chunk_byte_limit`。常见场景：
- 大规模 SQL migration / schema 文件
- 自动生成或机器格式化重写整个文件
- 大文件初次提交

agent 处理 oversize chunk 时应采用「摘要审查」策略：
- **change-summarizer**: 仍可正常生成摘要（已有 `--stat` 数据）
- **bug-detector / error-handling-auditor**: 仅扫描函数签名、异常处理结构、敏感模式（如 SQL 注入），跳过逐行 dry-run
- **logic-simulator**: 跳过完整模拟，输出"⚠️ 文件超大已跳过详细模拟，仅基于签名审查"
- **type-design-reviewer**: 仅审查新增的类型定义结构，不深入实现
- **test-coverage-analyst / compliance-auditor**: 正常审查（不依赖逐行模拟）

## normal 模式下的兼容性

`BUDGET_MODE=normal` 时**不生成** chunk 文件，agent 仍按现有方式 Read 单一 `diff-code-only.txt` / `diff-with-config.txt` / `diff-full.txt`。`diff-index.md` 的 `chunk_id` 列填 `-`，`oversize` 列填 `false`，保持表结构稳定。

## chunked / per-file 模式下 diff 文件的存在性

| BUDGET_MODE | diff-full.txt | diff-code-only.txt | diff-with-config.txt | diff-chunks/ |
|-------------|---------------|--------------------|--------------------|--------------|
| normal | ✅ | ✅ | ✅ | ❌ |
| chunked | ✅(给 change-summarizer 兜底) | ❌（被 chunks 取代） | ❌（被 chunks 取代） | ✅ |
| per-file | ❌ | ❌ | ❌ | ✅（每文件一个 chunk） |
| abort-with-summary | ❌（仅 `--stat`） | ❌ | ❌ | ❌ |

> chunked 模式下 `diff-full.txt` 仍保留，因为 change-summarizer 通常能放下完整内容（其 prompt 简短、不需要做 dry-run），且 commit message + 完整 diff 配合能产出最高质量摘要。如果 chunked 模式下 `diff-full.txt` 也超过 `context_budget`，则 change-summarizer 也按 chunks 模式消费。

## chunk 数量上限保护

如果按上述算法生成的 chunk 数 > 20，主 agent 应：
1. 在报告中标注"⚠️ 变更涉及 N 个 chunk，已大幅缩减审查深度"
2. 自动升级 `BUDGET_MODE` 到 `per-file` 不再生效（因 per-file 会更碎），改为：仅对 `has_public_api_change=true` 或 `has_error_handling=true` 的文件保留完整 chunk，其他文件折叠为"概览审查"列表
