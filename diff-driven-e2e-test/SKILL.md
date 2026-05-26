---
name: diff-driven-e2e-test
description: |
  根据 git diff 代码变更 + 需求描述/测试用例，通过 kimi webbridge 在真实浏览器中自动执行端到端验证，输出结构化测试报告。
  项目无关，适用于任何前端项目（React / Vue / Angular / 原生 HTML）。
  触发词：验证改动、测试 commit、跑 diff、E2E 验证、检查影响范围、验证 feature 分支
  适用场景：
  - 功能开发完成后验证改动
  - 带需求/用例补充的精确验证
  - 回归验证、发布前影响检查
  核心能力：通用路由推导、页面就绪自动检测、kimi webbridge 浏览器操作+截图、console/网络异常收集、结构化测试报告
---

# diff-driven-e2e-test — Git Diff 驱动的浏览器 E2E 验证

> 项目无关，适用于 React / Vue / Angular / 原生 HTML 等任何前端项目。

## 触发条件

当用户提到“验证”、“测试”、“检查” + **“diff”、“改动”、“commit”、“feature”** 时，使用本 skill：

- “帮我验证 feature/xxx 对 dev 的改动”
- “测试这次 commit 的影响”
- “跑一下这次的 diff，看有没有问题”
- “根据需求文档验证改动”

## 输入

| 参数 | 必填 | 类型 | 说明 |
|------|------|------|------|
| `diff_range` | ✅ | string | git diff 范围，如 `dev..HEAD`、`HEAD~1`、分支名 |
| `spec` | ❌ | string / file | 需求描述：md 文件路径、纯文本、含图片的消息 |
| `test_cases` | ❌ | string / file | 测试用例：md 文件路径或纯文本 |

---

## 工作流

### Step 1: 收集上下文

**1.1 获取 git diff**

```bash
git diff <diff_range> --stat
git diff <diff_range>
```

从 diff 中提取：
- 改动的文件列表和路径
- 新增/删除/修改的组件、页面、API 调用
- 新增的路由配置或 URL 引用

**1.2 推导测试页面 URL（项目无关，通用策略）**

按以下优先级逐级尝试：

```
策略1: 路由配置文件
  搜索 diff 中含路由的配置文件（命名规律之一）：
  - router/index.{ts,js}、routes.{ts,js}、routeMap.{ts,js}
  - app-routing.module.ts（Angular）
  - pages/ 目录下的 index.{tsx,vue} 入口文件
  
  若 diff 中改了这类文件 → 直接从中提取改动涉及的路由路径

策略2: 路由跳转代码
  在 diff 中搜索常见的路由跳转模式：
  - React:  router.push(...)、navigate(...)、history.push(...)
           <Route path=...、<Link to=...
  - Vue:    router.push(...)、this.$router.push(...)
           <router-link to=...
  - Angular: router.navigate([...])、$state.go(...)
             ng-href=#/...、$location.path(...)

策略3: 文件路径反推
  按业界常见目录约定映射：
  - pages/xxx/index.tsx     → /xxx
  - views/xxx/index.vue     → /xxx
  - src/app/xxx/            → /xxx
  - app/scripts/controllers/xxx/ → 搜索项目中路由注册

策略4: API endpoint 逆推
  在 diff 中搜索 /api/、/xhr/、/graphql 等端点
  → 搜索项目中哪些页面文件引用了这些端点
  → 推导出页面 URL

策略5: 询问用户
  以上策略都失败时，请用户提供测试 URL
```

**1.3 理解需求（如有 `spec`）**

- 文件路径 → 用 Read 工具读取
- 纯文本 + 图片 → 直接理解

从需求中提取：功能描述、UI 交互步骤、预期行为。

**1.4 提取测试用例（如有 `test_cases`）**

- 按 QA 提供的现有格式原样解析
- 每个用例转化为一个测试场景，提取操作步骤和预期结果

### Step 2: 生成测试计划

**2.1 场景来源优先级**

1. **QA 测试用例** → 直接作为场景（最高优先级）
2. **需求描述** → AI 推导验证场景
3. **仅 diff** → AI 从代码变更推导影响范围

**2.2 场景格式**

```
场景 N (P0/P1/P2): <名称>
- URL: <页面 URL>
- 操作: <步骤描述>
- 预期: <应该看到什么>
```

**2.3 优先级**

| 优先级 | 标准 | 示例 |
|--------|------|------|
| P0 | 核心路径，必须通过 | 页面正常加载、核心功能可用 |
| P1 | 重要功能 | 弹窗交互、选择器、状态切换 |
| P2 | 边界/体验 | 异常输入、空状态、UI 细节 |

**2.4 展示计划**

将测试计划展示给用户。默认直接执行，若用户说“先确认”则等待确认后再执行。

### Step 3: 执行测试

**3.1 检查/安装 kimi webbridge**

```bash
~/.kimi-webbridge/bin/kimi-webbridge status
```

根据返回结果处理：

| 状态 | 动作 |
|------|------|
| 命令不存在 | 未安装。提示用户执行: `curl -fsSL https://cdn.kimi.com/webbridge/install.sh \| bash`，安装后重启浏览器再试 |
| `running: false` | Daemon 未运行。执行 `~/.kimi-webbridge/bin/kimi-webbridge start` |
| `running: true`, `extension_connected: false` | 扩展未连接。提示用户打开浏览器确认扩展已启用。安装: https://www.kimi.com/features/webbridge |
| 全部正常 | ✅ 就绪，继续执行 |

**3.2 导航到目标页面**

```bash
curl -s -X POST http://127.0.0.1:10086/command   -H "Content-Type: application/json"   -d "{"action":"navigate","args":{"url":"<URL>","newTab":true},"session":"diff-e2e-test"}"
```

如果用户没指定域名，默认 `http://localhost:3000`，或从项目 `package.json` 的 `scripts.start` 推导。

**3.3 页面就绪检测（项目无关，通用策略）**

页面就绪检测 = 确保页面 JS 执行完、API 返回完、DOM 渲染完，避免对白屏/loading 态截图。

按以下顺序逐级尝试，任一成功即为就绪：

```
策略1（通用首选）: 快照对比
  连续 2 次 snapshot，间隔 1 秒，DOM 结构完全一致 → 渲染稳定，就绪
  实现:
    1. snapshot → 记下 DOM 树
    2. sleep 1
    3. snapshot → 与上次对比
    4. 一致 → 就绪；不一致 → 回到步骤 2（最多重试 8 次）

策略2（等 loading 消失）: 关键词检测
  snapshot 中检测不到以下常见 loading 标记：
  - role="progressbar"（通用 loading 语义角色）
  - "loading"、"加载中"、"加载中..." 等文本
  - spinner、loading-spinner 等命名
  则视为就绪

策略3（等关键内容出现）: 从测试场景的“预期结果”中提取关键文本
  在 snapshot 中搜索到该文本 → 就绪

策略4（兜底）: 
  等待 8 秒后直接继续，截图并提示“页面可能未完全加载”
```

全部超时则截图当前状态并警告。

**3.4 注入错误收集**

```bash
# 注入 console 错误捕获
curl -s -X POST http://127.0.0.1:10086/command   -d "{"action":"evaluate","args":{"code":"window.__testErrors = []; window.addEventListener(\"error\",function(e){window.__testErrors.push({msg:e.message,source:e.filename,line:e.lineno,col:e.colno})})"},"session":"diff-e2e-test"}"

# 启动网络监控
curl -s -X POST http://127.0.0.1:10086/command   -d "{"action":"network","args":{"cmd":"start"},"session":"diff-e2e-test"}"
```

**3.5 逐场景执行**

对每个场景：

```
1. snapshot → 用 @e ref 或 CSS selector 定位操作元素
2. 截图（操作前）
3. 执行操作（click / fill / evaluate）
4. sleep 1 → snapshot → 检查预期结果是否出现
5. 截图（操作后）
```

**重要规则：**
- 优先用 snapshot 的 `@e` ref 定位元素
- 用 evaluate 做 JS 验证（DOM 检查、文本匹配）
- 每步操作前后截图，保存到 `/tmp/e2e-test/<场景ID>-step<N>.png`
- **默认不点击“确定/保存”等提交按钮**，除非测试用例明确要求

截图脚本（避免 base64 污染上下文）：
```bash
bash <kimi-webbridge-skill-dir>/scripts/screenshot.sh -s diff-e2e-test -o /tmp/e2e-test/<filename>.png
```

先用 `find ~/.opencode/skills -name screenshot.sh -path "*/kimi-webbridge/*"` 定位脚本路径。

**3.6 收集异常**

```bash
# console 错误
curl -s -X POST http://127.0.0.1:10086/command   -d "{"action":"evaluate","args":{"code":"JSON.stringify(window.__testErrors || [])"},"session":"diff-e2e-test"}"

# 网络异常（status >= 400）
curl -s -X POST http://127.0.0.1:10086/command   -d "{"action":"network","args":{"cmd":"list"},"session":"diff-e2e-test"}"
```

**3.7 关闭会话**

```bash
curl -s -X POST http://127.0.0.1:10086/command   -d "{"action":"close_session","session":"diff-e2e-test"}"
```

### Step 4: 输出报告

Markdown 格式，包含四块内容：

```markdown
# 测试报告 — <功能名称或 diff 摘要>

## 变更摘要
- diff 范围：<diff_range>
- 改动文件：N 个（<文件列表>）
- 测试页面：<URL>

## 测试结果

| # | 优先级 | 场景 | 状态 | 截图 |
|---|--------|------|------|------|
| 1 | P0 | <场景描述> | ✅ / ❌ / ⚠️ | <截图路径> |

## Console 异常

| 来源 | 内容 |
|------|------|

## 网络异常

| 状态码 | URL | 说明 |
|--------|-----|------|
```

**状态符号：** `✅` 通过、`❌` 失败、`⚠️` 部分通过或需人工确认

---

## 约束

| 约束 | 说明 |
|------|------|
| 不执行写操作 | 默认不点提交按钮，除非用例明确要求 |
| 非破坏性 | 不删除已创建的数据 |
| 单窗口 | 同一时间只操作一个 tab |
| 项目无关 | 不依赖任何项目特定框架/类名/路径 |
| 中文输出 | 报告、场景描述全部用中文 |
| 截图用脚本 | 始终用 screenshot.sh 脚本，避免 base64 污染上下文 |

## 退出条件

报告输出后，本 skill 结束。禁止修改代码、创建 issue、或继续执行任何后续动作。
