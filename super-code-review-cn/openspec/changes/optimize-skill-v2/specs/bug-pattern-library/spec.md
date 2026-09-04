## ADDED Requirements

### Requirement: 前端内存泄漏 Pattern 检测
bug-detector SHALL 参考 `references/bug-patterns.md` 中的前端内存泄漏 patterns，对 React/Vue/Angular 代码变更检查以下模式：

- React: useEffect 无 cleanup return、addEventListener 无对应 removeEventListener、setInterval/setTimeout 无 clear
- Vue: watch() 未捕获 stop handle、onMounted 中注册监听未在 onUnmounted 中移除
- Angular: .subscribe() 无 takeUntil/unsubscribe 配套

#### Scenario: React useEffect 缺少 cleanup
- **WHEN** diff 中新增 useEffect 包含 addEventListener 但无 return 函数调用 removeEventListener
- **THEN** bug-detector 报告一个 issue，类型为"内存泄漏-事件监听未清理"，confidence >= 75

#### Scenario: Vue watch 未捕获 stop handle
- **WHEN** diff 中新增 `watch(source, callback)` 调用但返回值未被变量接收，且同组件无 onUnmounted 中对应的 stop 调用
- **THEN** bug-detector 报告一个 issue，类型为"内存泄漏-watch 未清理"

### Requirement: 后端阻塞 Pattern 检测
bug-detector SHALL 检查 Node.js/Java/Python 后端代码中的阻塞/性能反模式：

- Node.js: request handler 中的 Sync 后缀 API 调用(readFileSync/writeFileSync/execSync 等)、无 timeout 的 HTTP 调用、JSON.parse 无 size limit、循环内串行 await
- Java: synchronized 块内的 I/O 操作、无 timeout 的 Future.get()、在 request scope 中的 Thread.sleep
- Python: 在 async handler 中调用阻塞 I/O（无 await 的 file/network 操作）

#### Scenario: Node.js handler 中的 readFileSync
- **WHEN** diff 在 Express/Koa/Fastify 的路由 handler 函数中新增 readFileSync 调用
- **THEN** bug-detector 报告 issue，类型为"性能-阻塞事件循环"，confidence >= 80

#### Scenario: 启动脚本中的 readFileSync（非问题）
- **WHEN** diff 在项目入口文件（如 index.ts/main.ts/app.ts）的顶层或 init 函数中使用 readFileSync
- **THEN** bug-detector 不报告此为 issue（启动时阻塞是可接受的）

### Requirement: OWASP Top 10 安全 Pattern 检测
bug-detector SHALL 对代码变更检查以下安全模式（基于 OWASP Top 10 2021 细化）：

- A01 Broken Access Control: 查询参数直接作为 WHERE 条件无 ownership check(IDOR)、缺少权限验证中间件
- A02 Cryptographic Failures: 硬编码密钥/盐值、使用 MD5/SHA1 做密码哈希、JWT 未验证 algorithm header
- A03 Injection: 字符串拼接 SQL/NoSQL query、未转义的 HTML 输出(dangerouslySetInnerHTML/v-html/{!! !!})、命令注入(exec/spawn 拼接用户输入)
- A04 Insecure Design: Mass Assignment(req.body 直接传入 ORM create/update)、缺少 rate limiting 的敏感接口
- A07 Auth Failures: 登录接口无 brute-force 防护、token 存储在 localStorage(XSS 可窃取)

#### Scenario: SQL 拼接注入
- **WHEN** diff 中新增 SQL 语句通过字符串拼接(+ 或 template literal)包含外部变量，且该变量未经过参数化绑定
- **THEN** bug-detector 报告 Critical issue，类型为"安全-SQL 注入"，confidence >= 90

#### Scenario: 参数化查询（非问题）
- **WHEN** diff 中新增 SQL 使用 `?` 占位符或 `$1/$2` 参数绑定
- **THEN** bug-detector 不报告 SQL 注入

### Requirement: Scope-Aware Severity 评估
bug-detector SHALL 对每个发现的 issue 评估其执行上下文（scope），同一代码 pattern 在不同 scope 中 SHALL 具有不同的严重级别。

Scope 分类：
- `request_scope`: API handler、middleware、WebSocket handler、GraphQL resolver
- `startup_scope`: 应用初始化、配置加载、migration 脚本
- `scheduled_scope`: 定时任务、cron job、batch processor
- `test_scope`: 测试文件中的代码

影响规则：
- 阻塞 I/O 在 request_scope → Critical；在 startup_scope → 不报告；在 scheduled_scope → Minor
- 未处理异常在 request_scope → Important；在 test_scope → 不报告

#### Scenario: 同一 pattern 不同 scope
- **WHEN** readFileSync 出现在 request handler 中
- **THEN** severity = Critical，confidence >= 85

#### Scenario: 同一 pattern 在启动代码中
- **WHEN** readFileSync 出现在 `main()`/`bootstrap()`/`init()` 函数中或文件顶层
- **THEN** 不作为 issue 报告

### Requirement: Bug Pattern 知识库文件
仓库 SHALL 包含 `references/bug-patterns.md` 文件，作为 bug-detector agent 的参考知识库。

文件内容要求：
- 按类别分组：前端内存泄漏、后端阻塞、安全漏洞、框架特有 bug
- 每个 pattern 包含：模式名称、触发条件、反面示例代码、正面示例代码、严重级别
- 总行数控制在 150 行以内

#### Scenario: bug-detector 引用知识库
- **WHEN** bug-detector agent 执行审查
- **THEN** agent prompt 包含 bug-patterns.md 的文件路径引用，agent 通过 Read 工具获取
