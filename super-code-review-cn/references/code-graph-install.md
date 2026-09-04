# Code Graph MCP 安装指南

当 Phase 0 步骤 13 检测到 code-review-graph 不可用时，参考本文件执行安装。

## 推荐提示

向用户展示：

> 💡 **建议安装 code-review-graph** 以获得精确的影响范围分析（语义级引用查找、传递性依赖追踪、blast radius 计算），消除 Grep 文本搜索的误报。
> 参考: https://github.com/tirth8205/code-review-graph
> 是否授权自动安装？

## 自动安装步骤

用户接受后执行：

```bash
pip install code-review-graph
code-review-graph install --no-hooks --no-instructions --no-skills -y
code-review-graph build
```

**参数说明**：
- `--no-hooks` 不安装 git hooks
- `--no-instructions` 不修改 CLAUDE.md
- `--no-skills` 不安装 skill 文件
- `-y` 跳过确认

## 验证

安装完成后调用 `list_graph_stats_tool` 验证 MCP 服务可用：
- 验证通过 → `IMPACT_TOOL=code-graph`
- 安装失败 → 输出错误信息，告知用户参考 https://github.com/tirth8205/code-review-graph 手动安装，继续降级到 LSP/Grep

## 用户拒绝

不阻塞流程，继续探测 LSP 和 Grep。
