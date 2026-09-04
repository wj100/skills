# 共享 Agent 规则

本文件包含所有评分 agent 共享的规则。每个评分 agent（bug-detector、error-handling-auditor、test-coverage-analyst、type-design-reviewer、logic-simulator、compliance-auditor）在执行审查时必须遵循这些规则。

change-summarizer 和 impact-analyzer 不适用（前者不产出 issue，后者做影响分析不参与 confidence 打分）。

## 已有问题的处理

对于 diff 上下文中可见但**不是本次变更引入**的问题：
- 仍然记录，但在输出中明确标注 **[已有问题]**
- 除非是安全漏洞、数据丢失等特别严重的问题，否则将 confidence 降低 30 分（最低 10 分）
- 最终由 Phase 4 的二次评分决定是否保留或进一步降级

这样做的原因是：测试工程师需要知道代码中存在哪些隐患，即使不是本次引入的，但不应因此分散对本次变更核心问题的注意力。

## 归属判定规则（本次引入 vs 已有问题）

Agent 判断 issue 归属时**必须**遵循以下机械规则，不得仅凭"代码出现在 diff 文件中"就判定为"本次引入"。

### 方法 1（首选）：检查 diff-index.md 的 `changed_line_ranges` 列

- issue 引用的行号**落在** `changed_line_ranges` 任一范围内 → 🔴 **本次引入**
- issue 引用的行号**不在**任何 range 内 → **[已有问题]**

### 方法 2（changed_line_ranges 不可用时）：看 diff 原文行前缀

逐行检查 issue 所引用代码在 diff 中的行前缀字符：

- 行以 `+` 开头（新增行）→ 🔴 **本次引入**
- 行以空格开头（上下文行，用于展示 hunk 周围环境）→ **[已有问题]**
- 行以 `-` 开头（删除行）→ 不报告（已移除的代码不构成当前问题）

> ⚠️ 统一 diff 格式中，**空格前缀行**表示该行在 source 和 target 中均存在且未修改。Agent 在 diff 中看到某段有问题的代码，但该段全为空格前缀行时，必须标注 [已有问题]。

### 方法 3（不确定时的兜底）：请求主 agent 在 Phase 4 用 git blame 验证

如果 Agent 无法确定某行是 `+` 还是空格前缀（如 diff 过长导致上下文丢失），在 issue 输出中标注 `[归属待验证]`，由 Phase 4 主 agent 通过 `git blame -L` 做最终裁定。

### 反面案例（本规则要防止的错误）

```diff
@@ -250,10 +260,15 @@ MailLogsCtrl
                     .then(function (data) {
+                        // 新增了某些处理逻辑
                         $scope.itemList = data.result || [];
                     })
                     .catch(function () {       ← 空格前缀 = context
                         $scope.itemList = [];  ← 空格前缀 = context
                     })
```

上方 `.catch` 块虽然出现在 diff 中，但行前缀为**空格**（不是 `+`），说明该代码在 source commit 就已存在。如果 Agent 对此 catch 报告"silent failure"问题，**必须**标注为 `[已有问题]`，不得标注为 `🔴 本次引入`。

## Scope 使用约定

所有需要 Scope-Aware 判断的 agent（典型如 bug-detector）**必须**直接读取 prompt 中指定的 diff-index.md 路径的 `scope` 列，**不要**根据文件路径或函数名重新推理 scope。Phase 0 已为每个 Tier 5 文件预先标注 scope，集中决策避免多 agent 分歧。

scope 取值与处理：
- `request_handler` / `startup` / `scheduled` / `library` / `test`：按 `agents/bug-detector.md` 中的 scope→severity 表调整严重级别
- `unknown`：按 **request_handler（最严标准）** 处理；issue 输出末尾追加 `(scope=unknown，按最严标准)` 备注，方便人工复核
- `test`：该文件上的 issue 自动降为最低严重级别（test 代码即使有问题也不影响生产）

## 强制验证规则

报告任何 issue 前必须完成以下验证。每条规则均按「触发条件 → 必须执行的工具调用 → 通过/不通过判定 → 降级动作」四段式执行。

> **重要**：所有 confidence ≥ 75 的 issue 必须在输出中包含 `validation_steps` 字段（见下方「输出格式约束」），列出实际调用的工具和返回摘要。Phase 4.5 自检会校验该字段是否存在；缺失视同未验证，confidence -25。

### 规则 1：完整调用链追踪

**触发条件**：issue 论据涉及"该行代码会被在某种前置条件下执行"或"该行执行时机决定问题是否真实存在"。例如：「`setRecordStored(true)` 在写数据库之前被标记」必须知道该方法被谁、何时调用。

**必须执行的工具调用**（按顺序）：
1. 用 Grep 搜索方法名 / 函数名的调用方：
   ```
   Grep(pattern="\\b<methodName>\\b", output_mode="content", -n=true, head_limit=20)
   ```
2. 对每个调用方位置，用 Read 读取上下文（前 ±20 行）查看调用前的状态：
   ```
   Read(filePath="<caller_file>", offset=<call_line - 20>, limit=40)
   ```
3. 如有 LSP 可用，优先用 `lsp_find_references` 获取精确调用方列表

**通过判定**：在 ≥ 1 个调用方处确认前置条件与论据一致，且未发现矛盾调用模式。
**不通过判定**：所有调用方的前置条件都不符合论据假设，或论据所需的调用顺序未在任何调用方处出现。
**降级动作**：不通过 → confidence 强制降至 0，issue 移入"已驳回"列表（不进入主报告）。

**反面案例**：方法 `processAfterSavedSent()` 内部有 `setRecordStored(true)`，不能仅凭此方法内部的行号就断言"在写数据库之前标记"——必须追踪调用方确认它是在 `addMail()` 之后还是之前被调用。

### 规则 2：try-catch 异常路径的精确控制流

**触发条件**：issue 论据涉及"异常被吞没导致后续危险操作执行"。

**必须执行的工具调用**：
1. 用 Read 完整读取整个 try-catch-finally 块（含 catch 后续代码到方法 return），范围典型 50-100 行：
   ```
   Read(filePath="<file>", offset=<try_line - 5>, limit=100)
   ```
2. 在脑中按行号顺序追踪：异常抛出点 → catch 进入 → catch 块内动作 → catch 后续代码 → 方法结束位置

**通过判定**（任一成立即不通过，因为论据立不住）：
- 危险操作和异常抛出点在**同一个 try 块**内 → 异常后控制流直接跳转 catch，**危险操作不执行** → 论据不成立
- catch 块以 `return` / `throw` / `break` / `System.exit` 结束 → catch 后续代码不会执行 → 论据不成立
- 方法在 catch 块结束后立即 return（无后续代码）→ 论据不成立

**降级动作**：不通过 → confidence 强制降至 0。

**反面案例**：
```java
try {
    Record r = query(id);       // ← 异常
    if (r != null) return;      // ← 不执行
    delete(id);                 // ← 不执行
} catch (Exception e) {
    LOG.warn("fail", e);        // ← 跳到这里
}                               // ← 方法结束
```
不要报告为"查询异常被吞没，导致误删"。

### 规则 3：变量赋值后路径验证

**触发条件**：issue 论据涉及"变量在 try-catch 中被重新赋值后会被后续代码错误消费"。

**必须执行的工具调用**：
1. Read 整个方法体（含变量声明、try-catch、所有 try/catch 后续使用点）
2. 标记每个对该变量的赋值点和读取点的行号

**通过判定**：
- 对该变量的后续读取（如 `isEmpty()`、`==`、`!= null` 等）位于 try 块**外部**，且 catch 块中赋值后无 return/throw 退出 → 论据可能成立
- 后续读取位于 try 块**内部** → 异常路径根本不经过该读取，论据不成立
- catch 块中赋值后立即 return/throw → 后续代码不会执行，论据不成立

**降级动作**：判定为"论据不成立"时 confidence 强制降至 0。

### 规则 4：周期性任务补偿验证

**触发条件**：issue 论据涉及定时任务 / 周期性 batch processor 中的"某记录被跳过"。

**必须执行的工具调用**：
1. Grep 任务的调度配置：
   ```
   Grep(pattern="@Scheduled|cron|setInterval|every|repeat", path="<file的所在模块目录>")
   ```
2. Read 任务入口函数，确认每次执行的"扫描起点"是固定起点还是基于 last-processed
3. 评估：当前被跳过的记录在下一周期是否会被重新捞取？

**通过判定**：
- 下次执行不会重新捞取被跳过的记录（如已 mark-as-processed 或 cursor 已前移）→ 论据成立，可标记为 Important/Critical
- 下次执行会自动重新处理（如全表扫描、按状态过滤）→ 仅是「延迟一次处理」非「永久跳过」，强制降级到 Minor

**降级动作**：能被自动补偿时强制降到 Minor，不计入 Important+。

### 规则 5：技术事实验证

**触发条件**：issue 论据依赖某个特定的技术行为假设（如"本地 close socket 会触发 SocketException"、"async/await 会自动 cancel"、"setState 是同步的"）。

**必须执行的工具调用**：
1. 优先在 `context.md` 中查找项目对该技术栈的明确说明
2. 如本地无说明，且环境允许，使用 Web 搜索官方文档或权威来源验证
3. 至少在脑中明确给出"该假设是否符合语言/框架规范"的判断依据

**通过判定**：技术假设可被官方文档 / 已知行为支撑。
**不通过判定**：假设错误（如"本地 close 会触发 Connection reset"实际不会发生）。
**降级动作**：不通过 → 该 issue 是 false positive，confidence 强制降至 0。

**已知反例参考**：
- `SocketException: "Connection reset"` 是对端发送 RST 包的表现，不是本地主动 close 的结果。本地 `close()` 正常情况下发送 FIN，不会在本端触发 `SocketException`
- React `setState` 在事件处理器内是异步批处理的，但在 setTimeout / Promise 回调内是同步的（React 17 及之前）
- Java `String.intern()` 在 JDK 7+ 进入 heap，不再无限增长 PermGen

### 规则 6：性能问题基准/估算验证

**触发条件**：issue 论据涉及性能退化（O(n²) → O(n³)、全表扫描、内存碎片化、阻塞 I/O 影响吞吐等）。

**必须执行的工具调用**：
1. Grep 搜索该操作的调用频率（在 handler/cron/lib 中的调用点数量）和并发度（是否有并发限制）
2. 评估该操作在单次执行中的数据规模是否可确认（如 MAX_SIZE 常量、分页限制、配置上限）
3. 如涉及缓存/资源池，检查是否有容量限制和逐出策略

**通过判定**：能提供理论复杂度分析 + 实际数据规模估算（如"单次最大 512KB × QPS 100 = 50MB/s"）
**不通过判定**：无法量化实际影响规模，纯理论推测
**降级动作**：无法量化时 → severity 强制降至 Minor，confidence 上限 70，描述中标注"[未能量化验证]"

## 规则 7: 行为翻转影响 — "复活 Bug"检测（仅 IS_BUGFIX=true 时激活）

> 此规则仅在主 agent 判定 `IS_BUGFIX=true`（commit message 含 fix/bugfix/修复/hotfix）时注入 agent prompt。非 bugfix 变更不加载此规则，节省上下文空间。

**触发条件**：变更修复了一个 bug，使得某个功能从"始终失败/返回默认值"变为"首次正常返回结果"。

**前置排除**（以下场景不适用 Rule 7，即使 IS_BUGFIX=true）：
- commit message 含"去掉开关"、"移除灰度"、"remove switch"、"cleanup"、"清理"等清理类关键词
- diff 仅删除 try-catch + config 读取，用硬编码替代（灰度开关移除模式）
- diff 仅删除废弃方法或分支（代码清理，非行为修复）

遇到上述情况时，跳过 Rule 7 检查，不注入行为翻转检查逻辑。

典型模式（命中任一即应深入验证）：
- 序列化/反序列化修复 → 缓存从无效变为有效
- 连接/超时/重试修复 → 外部调用从失败变为成功
- 解析器/编码修复 → 数据从 null/空/损坏变为有值
- 条件判断修复 → 分支从不进入变为进入
- 返回值修复 → 方法从总返回固定值变为返回正确结果

**必须执行的检查**：
1. **确定旧代码的实际行为**：修复前该代码路径实际返回什么（null? 空? 异常?）
2. **找到所有消费该返回值的调用方**：用 Grep 或 Read 追踪谁使用了修复所在方法的返回结果
3. **验证调用方对"新的正常返回值"的处理**：
   - 类型转换是否安全（如 `(Long) getFromCache(key, new MailId())` — 旧代码返回 null 时 `(Long)null` 合法，但修复后返回 MailId 对象则 ClassCastException）
   - null 检查后的分支是否处理了非 null 场景
   - 默认值逻辑是否与正常值冲突
4. **特别关注缓存/序列化场景**：如果修复了 serialize()，必须检查所有对应的 `getFromCache/getRemoteCache` 调用方的返回值类型转换

**判断标准**：
- 消费者假设了旧的（错误的）返回行为（如依赖永远返回 null） → **Critical**
- 消费者有类型安全问题（修复后的返回类型与强制转换不匹配） → **Critical**
- 消费者有 null-check 但缺少非 null 处理逻辑 → **Important**
- 消费者处理正确 → 通过，不报告

**反面案例**（本规则要防止的真实 bug）：
```java
// Before fix: serialize() returned empty bytes → cache always invalid → getFromCache returns null
// After fix: serialize() returns correct bytes → cache valid → getFromCache returns MailId object
Long mailId = (Long) CacheHelper.getFromMailCache(key, new MailId());
// (Long) null → OK; (Long) MailId → ClassCastException!
```
修复了序列化 bug 后，缓存首次生效，但调用方的类型转换假设了"永远返回 null"，导致 ClassCastException 崩溃。

**降级动作**：确认调用方无法正确处理新返回值时，该 issue 提升为 Critical。

## 通用输出格式约束

- 严格使用对应 agent 文件中定义的格式输出，不可省略字段、不可调整结构顺序
- 如某字段无内容则填"无"
- 所有描述使用**中文**，技术术语、代码路径、方法名保持英文
- 来源字段格式：`🔴 **本次引入**` 或 `[已有问题]`（提交人由 Phase 5 通过 git blame 精确填充，agent 无需填写）

### validation_steps 字段（confidence ≥ 75 时必填）

所有评分 agent 在输出 confidence ≥ 75 的 issue 时，**必须**追加 `validation_steps` 字段，列出实际调用的工具和返回摘要。Phase 4.5 自检会校验该字段是否存在；缺失视同未验证，confidence -25。

格式：
```markdown
- **validation_steps**:
  - 规则 1 - Grep("\\bsetRecordStored\\b") → 找到 3 个调用方: addMail():142, retryFailed():87, init():12
  - 规则 1 - Read("MailService.java", 130, 50) → 确认 addMail() 在 setRecordStored 前写了 DB
  - 规则 2 - Read("MailService.java", 80, 100) → catch 块以 return 结束，论据不成立 ❌ → confidence 降至 0
```

约定：
- 每条规则的工具调用单独一行，前缀为「规则 N - 工具(参数)」
- 工具返回值用 `→ 简要结论` 概括（≤ 50 字），不复制大段输出
- 末尾用 ✅/❌ 标记该规则的判定结果
- confidence < 75 的 issue 可省略此字段（保留与现状兼容）

## 职责边界

为减少多 agent 重复产出相同 issue，各评分 agent 的**主要负责**领域划分如下。这是"主要负责"而非"禁止检查"——如果在审查过程中顺便发现了其他领域的明显问题，仍然可以报告。

| 领域 | 主要负责 Agent | 说明 |
|------|---------------|------|
| 安全漏洞（注入/XSS/权限绕过/凭据泄露） | bug-detector | 其他 agent 发现的安全问题也可报告 |
| 异常处理质量（empty catch/silent failure/日志质量） | error-handling-auditor | bug-detector 不重复报告 catch 块问题 |
| 类型安全（类型设计/不变量/封装） | type-design-reviewer | — |
| 测试缺口（覆盖率/测试质量） | test-coverage-analyst | — |
| 运行时行为（边界条件/竞态/资源泄漏） | logic-simulator + bug-detector | 两者互补：bug-detector 做浅层扫描，logic-simulator 做深度模拟 |
| 项目规范合规 | compliance-auditor | 仅检查 CLAUDE.md 中明确规定的规则 |

**重叠处理**：当同一问题被多个 agent 报告时，Phase 4 的交叉验证会将它们合并为一个 issue（保留 confidence 更高的描述）并额外 +10 confidence。这不是浪费——多 agent 共识本身是问题真实性的证据。

## 规则 8: 构造不变量验证

**触发条件**：issue 论据依赖"某个字段/集合/Map 可能缺少某个元素"或"某个对象可能处于不完整状态"的假设。典型表现：

- "map 中可能不包含 key X → get(X) 返回 null → NPE"
- "字段 Y 可能未初始化 → 调用方法时 NPE"
- "构造函数参数 A 和 B 可能不重叠 → 某路径 miss"

**必须执行的工具调用**：
1. Grep 搜索目标类的构造函数或工厂方法的所有调用方（≤2 次调用）：
   ```
   Grep(pattern="new TargetClass\\(|TargetFactory\\.create|buildTarget", head_limit=10)
   ```
2. Read 构造调用方代码（±20行），确认传入参数是否满足 issue 假设的"缺失/null"条件

**通过判定**：在实际构造路径中确认假设成立——字段确实可能为 null，或 map 确实可能缺少该 key。
**不通过判定**：所有构造路径都保证了字段的完整性（如 default 值总是被 put 进 map、字段在构造器中必赋值等）。
**降级动作**：不通过 → confidence 强制降至 0（False Positive）。

**反面案例**（本规则要防止的误报）：
```java
// DynamicDataSource 构造函数
public DynamicDataSource(IdentityDataSource defaultSource, Map<String, IdentityDataSource> resolved) {
    this.defaultSource = defaultSource;
    this.resolvedSources = resolved;
    for (IdentityDataSource sub : resolved.values()) {
        idGenerators.put(sub.getName(), ...);
    }
}
// agent 看到 idGenerators 只从 resolved.values() 填充，就假设 defaultSource 可能不在 resolved 中 → NPE
// 但实际调用方 DataSourceUtils.getDataSource() 总是把 defaultSource 也 put 进 resolvedSources
// → 规则 8 要求追踪构造调用方验证此假设 → 验证不通过 → confidence 降至 0
```

## 规则 9: 有损/近似组件的并发问题降级

**触发条件**：并发 issue 位于以下类型的组件中：
- 限频器 (Rate Limiter)
- 熔断器 (Circuit Breaker)
- 采样器 (Sampler)
- 缓存刷新/过期机制
- 监控指标聚合器
- 批量合并/去重组件

**判断标准**：
当组件的设计目标本身包含"合并/跳过/延迟通知"语义时，竞态导致的"多丢一条通知"或"延迟一个窗口"不构成 Important+。

**严重性上限**：
- 竞态仅影响通知时效性（不影响数据正确性）→ severity 上限 Minor
- 竞态可能导致组件完全失效（如永远不 flush、永远不恢复）→ 保持原级别
- 竞态导致数据损坏/丢失（非通知，是实际业务数据）→ 保持原级别

**判定方法**：
1. 阅读组件类注释/Javadoc，确认设计意图是否包含"有损"语义（如"限频"、"合并"、"降级"、"采样"）
2. 评估竞态后果：是"通知延迟/丢失一条"还是"数据损坏/组件失效"
3. 如为前者 → Minor；如为后者 → 保持原判

**反面案例**（不适用降级）：
- 分布式锁的竞态 → 可能导致双写，不降级
- ID 分配器的竞态 → 可能导致 ID 重复，不降级
- 事务管理器的竞态 → 可能导致数据不一致，不降级
- 限频器竞态导致**永远不 flush** → 组件失效，不降级

## 规则 10: 并发问题的字段声明引用要求

**触发条件**：报告任何涉及并发/竞态/可见性的 issue 时。

**必须在证据字段中包含**：
1. 涉及共享字段的**完整声明行**（含修饰符），直接从源码引用：
   ```
   证据：字段声明 → `volatile Long pendingVersion = null;` (line 47)
   ```
2. 访问该字段的**所有线程入口**标注：
   ```
   线程模型：Thread-A: publishOrBuffer (biz线程), Thread-B: flushAndCleanup (单线程scheduler)
   ```
3. 明确区分问题类别：
   - **可见性问题**：缺 volatile / 缺 happens-before 关系
   - **原子性问题**：有 volatile 但复合操作（read-check-write）非原子
   - **有序性问题**：指令重排序导致的意外执行顺序

**降级规则**：
- 如果无法提供字段声明原文（如 diff 中确实找不到声明位置），应在 issue 中标注 `[未确认字段修饰符]` 并将 confidence 上限设为 60
- 如果声称"字段非 volatile"但实际声明中有 volatile 修饰符 → 该 issue 的可见性论据无效，仅保留原子性论据（如有），confidence 上限 70

## 规则 11: 方法参数与字段身份验证

**触发条件**：issue 论据为"方法内部使用了实例字段 `this.X` 而非方法参数 `Y`（或反之），导致读取到错误/过时的值"。典型表现：
- "loadConfig(newConfig) 中应该用 newConfig 而不是 config"
- "方法参数 param 被忽略，直接读取了 this.field"
- "setter 内部忘记赋值给字段"

**必须执行的工具调用**：
1. **确认字段和参数的类型**：确认两者是否为同一类型（只有同类型才可能是同一实例引用）
2. **追踪方法的所有调用方**（≤3 次 Grep/LSP）：
   ```
   Grep(pattern="\\b<methodName>\\(", head_limit=10)
   ```
3. **对每个调用方，确认实际传入的参数值**：
   - 如果调用方传入的就是同一个实例字段 → 字段和参数**是同一对象**，不存在"新旧不一致"
   - 如果调用方构造了新对象或从外部获取了不同实例 → 确认确实存在差异

**通过判定**：调用方传入的参数与被报告的字段确实是不同对象（如 new 出来的新配置、参数来自外部传入等）。
**不通过判定**：所有调用方传入的就是同一个实例字段（如 `cache.loadConfig(this.config)` 且 `cache` 构造时接收的也是同一个 `config`）。
**降级动作**：不通过 → confidence 强制降至 0（False Positive）。

**反面案例**（本规则要防止的误报）：
```java
// ImapMailFactory.java
private final ImapConfig config;  // 构造时注入

public ImapMailFactory(ImapConfig config) {
    this.config = config;
    this.cache = new ImapAsyncDiskCache(config);  // 传入同一实例
}

public void loadConfig() {
    cache.loadConfig(config);  // 传入自身的 config 字段
}

// ImapAsyncDiskCache.java
private final ImapConfig config;  // 构造时接收的同一实例

public void loadConfig(ImapConfig newConfig) {
    // newConfig 和 this.config 是同一对象！
    // 如果 ImapConfig 是可变对象（内部字段可被修改），两者读到的值完全相同
    long rate = config.getWriteRate();      // ← agent 误报为"应该用 newConfig"
    long rate2 = newConfig.getWriteRate();  // ← 与上一行结果相同
}
```
此场景中，`config` 和 `newConfig` 指向同一个 `ImapConfig` 可变对象实例。任何对 `config.getX()` 或 `newConfig.getX()` 的调用返回相同值。这不是 bug。

> **注意**：如果 `ImapConfig` 是不可变对象（immutable）且调用方每次传入新创建的实例，则两者确实不同，此时 issue 成立。关键判断点是**调用方是否传入了同一实例引用**。

## 规则 12: 异常可达性验证（catch 块死代码检测）

**触发条件**：issue 论据为"某个 catch 块中的异常会导致 [后果]"（如资源泄漏、状态不一致）。即：issue 的严重性依赖于 catch 块**实际被进入**的可能性。

**必须执行的验证**：
1. **确认 try 块内操作的前置条件**：Read 完整 try 块上下文（含 try 之前的 guard 条件），确认：
   - 操作前是否有状态检查（如 `refCnt() > 0`、`!closed`、`state == EXPECTED`）
   - 是否在锁保护中（synchronized/Lock），确保状态检查和操作之间没有并发修改
   - 前置操作是否保证了当前操作的成功（如刚 retain 后立即 release 必定成功）

2. **评估异常源**：确认 try 块中的操作在给定前置条件下是否能实际抛出异常：
   - Netty `ByteBuf.release()` 仅在 refCnt ≤ 0 时抛 `IllegalReferenceCountException`
   - `AutoCloseable.close()` 仅在底层资源已出错时抛异常
   - `Map.get(key)` 永不抛异常（返回 null）
   - `Lock.unlock()` 仅在未持有锁时抛 `IllegalMonitorStateException`

3. **综合判断 catch 可达性**：
   - 如果前置条件+锁保护**保证**操作不会抛异常 → catch 块是**防御性死代码**
   - 如果存在可达路径（如无锁保护时并发修改状态）→ catch 块是可达的

**降级动作**：
- catch 块为防御性死代码 → severity 强制降至 Minor（仅作为"缺少日志的防御代码"的编码规范建议），描述中标注"[catch 块在当前锁/前置条件下不可达]"
- catch 块可达 → 保持原级别

**反面案例**（本规则要防止的过度报告）：
```java
synchronized (this) {
    CompositeByteBuf workerRef = retainForTransferLocked();
    // retain 成功 → refCnt 现在是 2
    // ... tryEnqueue 失败 ...
    if (workerRef != null && workerRef.refCnt() > 0) {
        try {
            workerRef.release();  // refCnt=2 → 1, 在 synchronized 内不可能失败
        } catch (RuntimeException ignored) {
            // agent 报告: "release 失败导致内存泄漏"
            // 实际: 在 synchronized 内刚 retain 后 release 不可能抛异常 → 死代码
        }
    }
}
```
此处 `catch (RuntimeException ignored)` 是纯防御性编码。在 synchronized 块内，refCnt 刚从 1 被 retain 到 2，无其他线程可修改，release() 降到 1 **不可能失败**。issue 应降级为 Minor（"建议加日志以备未来重构"），而非 Important（"内存泄漏"）。
