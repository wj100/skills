# Token 预算估算

本文件供 SKILL.md Phase 0 步骤 7.5「Token 预算估算」引用，用于在不真正调用 tokenizer 的前提下，对本次审查的 diff token 占用做出快速估算，决定 `BUDGET_MODE` 取值。

## 估算公式

```
estimated_tokens ≈ Σ (file_changed_bytes × language_coefficient)
```

- `file_changed_bytes`: 来自 `git diff --numstat` 的 `+行字节 + -行字节`（仅 Tier 4-5 文件，Tier 0 已排除、Tier 1 不审查、Tier 2-3 由对应 agent 单独处理，体量小可忽略入预算）
- `language_coefficient`: 见下表，按文件扩展名查表，未命中按 `default=0.30` 处理

## 语言系数表

| 语言 | 扩展名 | 系数 (token/字节) | 备注 |
|------|--------|------------------|------|
| TypeScript | `.ts` `.tsx` | 0.28 | 标识符长 |
| JavaScript | `.js` `.jsx` `.mjs` `.cjs` | 0.28 | 同上 |
| Python | `.py` `.pyi` | 0.30 | 平均 |
| Java | `.java` | 0.35 | 注解、长类名 |
| Kotlin | `.kt` `.kts` | 0.33 | 同 Java，少注解 |
| Go | `.go` | 0.27 | 标识符短 |
| Rust | `.rs` | 0.32 | lifetime/泛型 |
| C | `.c` `.h` | 0.26 | 简洁 |
| C++ | `.cpp` `.cc` `.cxx` `.hpp` `.hh` | 0.30 | 含模板 |
| C# / .NET | `.cs` | 0.34 | 注解、长类名 |
| Swift | `.swift` | 0.31 | 标识符中等 |
| 默认 | 其余 Tier 4-5 | 0.30 | fallback |

> 系数来自经验观察：以 GPT-4 BPE / Claude tokenizer 在中等规模代码库上的实测平均值。如有显著偏差可在本文件直接调整，无需改 SKILL.md。

## 上下文上限

```
context_budget = model_context_limit × usage_ratio
```

- `model_context_limit`: 当前模型的最大上下文（如 200K / 262K / 1M）。主 agent 应根据已知模型 ID 取值；不确定时取 200K 作为保守默认
- `usage_ratio`: 默认 `0.60`。剩余 40% 留给：agent 自身回答（~15%）+ tool result 累积（~10%）+ system prompt + agent prompt（~10%）+ 缓冲（~5%）

## BUDGET_MODE 阈值

| BUDGET_MODE | 触发条件 | Phase 2 行为 |
|-------------|---------|-------------|
| `normal` | `estimated_tokens ≤ context_budget` | 现有方案：agent 直接 Read 单一 diff 文件 |
| `chunked` | `context_budget < estimated_tokens ≤ 1.5 × context_budget` | 按文件级贪心装箱生成多 chunk，agent 串行读 |
| `per-file` | `1.5 × context_budget < estimated_tokens ≤ 4 × context_budget` | 每个变更文件单独成 chunk |
| `abort-with-summary` | `estimated_tokens > 4 × context_budget` | 跳过 Phase 2 详细审查，仅生成基于 `--stat` + commit message 的概览报告 |

## 单 chunk 上限

```
single_chunk_byte_limit = context_budget / max_avg_coefficient ≈ context_budget / 0.35
```

默认值（基于 200K × 0.60 = 120K token 预算）：
- 单 chunk 上限 ≈ **40,000 字节** 等价 token（约 100K 字节原始 diff）

> 上限**仅约束装箱时的目标**，不切割单文件。如某文件单独 > 上限则单独成片并标注 `oversize=true`，agent 看到 oversize 时退化为"摘要审查"策略（详见 `chunking-algorithm.md`）。

## 输出格式（写入 `$TMP_DIR/diff-budget.md`）

```markdown
# Diff Budget Report

- **estimated_tokens**: 84,500
- **context_budget**: 120,000 (model=200K, ratio=0.60)
- **BUDGET_MODE**: chunked
- **single_chunk_byte_limit**: 40,000
- **chunk_count**: 3

## Per-language breakdown
| 语言 | 文件数 | 字节 | 估算 token |
|------|-------|------|-----------|
| Java | 12 | 180,234 | 63,082 |
| TypeScript | 5 | 76,512 | 21,423 |
| ...  | ...  | ...  | ...  |
```

## 调整建议

- 如发现某语言频繁误判（实际跑下来 token 远超估算），调高对应系数 0.02-0.05
- 如目标模型上下文很大（如 1M）且观察到长期低使用率，可调高 `usage_ratio` 至 0.70
- abort 阈值（4×）是为了避免无意义的"全 chunk per-file 还是放不下"循环，宁可早降级
