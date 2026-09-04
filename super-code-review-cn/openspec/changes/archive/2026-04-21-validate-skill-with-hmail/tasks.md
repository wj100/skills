## 1. 准备测试用例

- [x] 1.1 记录 8 个选定 commit 的元数据（commit_id, diff_stats, expected_findings）
- [x] 1.2 验证每个 commit 在 hmail-all 中可正常 `git diff`
- [x] 1.3 为每个 commit 编写预期发现清单（已知 bug / 已知 pattern）

## 2. 执行 Code Review 验证

- [x] 2.1 执行 Test Case 1: `d73464f64` — 极小 bug fix（1行 IMAP COPY modifyFolderTime）
- [x] 2.2 执行 Test Case 2: `7a28c9297` — 安全关键 NPE 修复（5行 POP3 authenticate）
- [x] 2.3 执行 Test Case 3: `d2ace555e` — 复杂并发 bug fix（volatile + 熔断 JDK17）
- [x] 2.4 执行 Test Case 4: `50992b1dc` — 大型 feature + 并发（885行 IMAP 内存缓存）
- [x] 2.5 执行 Test Case 5: `b834dff47` — 状态机重构 bug fix（SMTP onClosed 分类）
- [x] 2.6 执行 Test Case 6: `faff0d8de` — 缓存 key 重构（58行 volumeId:docId）
- [x] 2.7 执行 Test Case 7: `9dd820e39` — 跨模块大 feature（15文件 反垃圾网关 AI）
- [x] 2.8 执行 Test Case 8: `f52a4712f` — SQL 性能优化（接口签名变更 + 分区裁剪）

## 3. 评估审查结果

- [x] 3.1 汇总每个 test case 的漏报和误报
- [x] 3.2 计算整体漏报率和误报率
- [x] 3.3 评估报告可读性和完整性
- [x] 3.4 检查 agent 覆盖度（该触发的 agent 是否都触发）
- [x] 3.5 生成评估报告和优化建议清单

## 4. 优化 Skill 定义

- [x] 4.1 P0 优化：修复关键漏报（安全/数据丢失 bug 未检出）
- [x] 4.2 P1 优化：改进报告格式/可读性
- [x] 4.3 P2 优化：减少误报 pattern
- [x] 4.4 P3 优化：token 使用效率改进

## 5. 归档

- [x] 5.1 归档验证结果和优化变更
