<!-- 本文件供 bug-detector agent 参考，审查时按需匹配变更代码中的模式 -->

## 前端内存泄漏 Patterns

**P-01: React useEffect 无 cleanup** | Critical
触发条件: useEffect 内注册定时器/事件/订阅，未返回 cleanup 函数，组件卸载后仍在运行。
❌ `useEffect(() => { setInterval(poll, 1000); }, [])`
✅ `useEffect(() => { const id = setInterval(poll, 1000); return () => clearInterval(id); }, [])`

**P-02: addEventListener 无 removeEventListener** | Important
触发条件: 组件内调用 addEventListener 但无对应 remove，组件重复挂载时事件处理器堆积。
❌ `useEffect(() => { window.addEventListener('resize', handler); }, [])`
✅ `useEffect(() => { window.addEventListener('resize', handler); return () => window.removeEventListener('resize', handler); }, [])`

**P-03: setInterval 无 clearInterval（依赖变化重建）** | Critical
触发条件: useEffect deps 含变化的值，每次 re-render 创建新 interval，旧的未清除，setState 在 unmount 后执行。
❌ `useEffect(() => { setInterval(() => setState(v + 1), 500); }, [v])`
✅ `useEffect(() => { const id = setInterval(() => setState(v => v + 1), 500); return () => clearInterval(id); }, [])`

**P-04: Vue watch 未持有 stop handle** | Minor
触发条件: 在 setup 外（如异步回调中）调用 watch()，返回的 stop handle 未调用，组件销毁后 watcher 仍活跃。
❌ `onMounted(async () => { await init(); watch(src, cb) })`
✅ `const stop = watch(src, cb); onUnmounted(() => stop())`

**P-05: Angular Observable 无 unsubscribe** | Important
触发条件: 组件 subscribe 未在 ngOnDestroy 解除，路由切换后回调仍触发，可对已销毁组件写状态。
❌ `this.svc.data$.subscribe(d => this.data = d)` (in ngOnInit, no cleanup)
✅ `this.sub = this.svc.data$.subscribe(d => this.data = d); ngOnDestroy() { this.sub.unsubscribe(); }`

## 后端阻塞 Patterns

**P-06: Node.js 同步文件 I/O in HTTP handler** | Critical
触发条件: Express/Koa handler 内调用 fs.readFileSync/writeFileSync，阻塞事件循环，高并发时全部卡死。
❌ `app.get('/cfg', (req, res) => res.json(JSON.parse(fs.readFileSync('cfg.json'))))`
✅ `app.get('/cfg', async (req, res) => res.json(JSON.parse(await fs.promises.readFile('cfg.json'))))`

**P-07: HTTP 外部请求无 timeout** | Important
触发条件: 调用第三方 API 未设置超时，下游服务不响应时请求永久挂起，连接池/线程池耗尽。
❌ `await axios.get(url)` / `fetch(url)` (no timeout)
✅ `await axios.get(url, { timeout: 5000 })` / `fetch(url, { signal: AbortSignal.timeout(5000) })`

**P-08: Java synchronized 块内执行 I/O** | Critical
触发条件: synchronized 持锁期间执行 DB 查询/网络调用，高并发下线程全部排队等锁，吞吐量崩溃。
❌ `synchronized(this) { result = db.query(sql); cache.put(key, result); }`
✅ `result = db.query(sql); synchronized(this) { cache.put(key, result); }` (I/O moved outside lock)

**P-09: Java Future.get() 无 timeout** | Important
触发条件: Future/CompletableFuture.get() 不传超时参数，任务卡死时调用线程永久阻塞，线程池耗尽。
❌ `String r = future.get();`
✅ `String r = future.get(5, TimeUnit.SECONDS);`

**P-10: Python async def 内调用阻塞 I/O** | Critical
触发条件: async 函数内使用 requests/time.sleep/open 等同步 API，阻塞整个事件循环。
❌ `async def fetch(url): return requests.get(url).json()`
✅ `async def fetch(url): async with aiohttp.ClientSession() as s: return await (await s.get(url)).json()`

## 安全漏洞 Patterns (OWASP)

**P-11: SQL 注入（字符串拼接）** | Critical
触发条件: SQL 语句用 f-string 或 + 拼接插入用户输入，攻击者可修改查询逻辑或提取任意数据。
❌ `cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")`
✅ `cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))`

**P-12: XSS（dangerouslySetInnerHTML / v-html）** | Critical
触发条件: 用户输入未转义直接赋给 dangerouslySetInnerHTML.__html 或 v-html，执行任意脚本。
❌ `<div dangerouslySetInnerHTML={{ __html: userComment }} />`
✅ `<div>{userComment}</div>` (React auto-escapes) 或 `v-html="DOMPurify.sanitize(content)"`

**P-13: IDOR（无 ownership 校验）** | Critical
触发条件: 直接用请求参数 ID 查询资源，未验证当前用户是否拥有该资源，任意用户可读写他人数据。
❌ `Order.findById(req.params.id)` (no user ownership check)
✅ `Order.findOne({ _id: req.params.id, userId: req.user.id })`

**P-14: Mass Assignment（req.body 直传 ORM）** | Important
触发条件: 整个 req.body 不过滤传给 create/update，攻击者可覆写 role/isAdmin 等敏感字段。
❌ `User.create(req.body)`
✅ `User.create({ name: req.body.name, email: req.body.email })` (explicit allowlist)

**P-15: JWT Algorithm Confusion** | Critical
触发条件: verify 未指定 algorithms 白名单，攻击者可将 alg 改为 none 或把 RS256 降级为 HS256。
❌ `jwt.verify(token, publicKey)` (no algorithms restriction)
✅ `jwt.verify(token, publicKey, { algorithms: ['RS256'] })`

## 框架特有 Bug Patterns

**P-16: React useState 闭包陷阱** | Important
触发条件: 异步回调/setInterval 中引用 state 变量（非 setter），读取的是创建闭包时的旧快照。
❌ `setInterval(() => setCount(count + 1), 1000)` (count is always the initial value)
✅ `setInterval(() => setCount(c => c + 1), 1000)` (functional update avoids stale closure)

**P-17: Go goroutine 泄漏（channel 发送无接收）** | Critical
触发条件: goroutine 向 channel 发送结果，但接收方因 timeout/cancel 已退出，goroutine 永久挂起。
❌ `go func() { ch <- heavyCompute() }()` (reader may have returned on timeout)
✅ `go func() { select { case ch <- heavyCompute(): case <-ctx.Done(): } }()`

**P-18: Spring Bean 构造器循环依赖** | Important
触发条件: A 构造器注入 B，B 构造器注入 A，Spring 启动时抛出 BeanCurrentlyInCreationException。
❌ `@Autowired ServiceA(B b)` and `@Autowired ServiceB(A a)` (constructor injection cycle)
✅ `@Lazy @Autowired private B b;` 或将公共逻辑提取到 C 解耦，打破环形依赖

## C/C++ Patterns

**P-19: Buffer Overflow（strcpy / 未检查 size 的 memcpy）** | Critical
触发条件: 使用 strcpy / strcat / sprintf 复制不可信输入，或 memcpy 时 dest 大小小于 src，覆写相邻内存导致崩溃或可被利用。
❌ `char buf[64]; strcpy(buf, user_input);`
✅ `char buf[64]; strncpy(buf, user_input, sizeof(buf)-1); buf[sizeof(buf)-1] = '\0';` 或改用 `snprintf` / C++ `std::string`

**P-20: Use-After-Free（free 后继续使用指针）** | Critical
触发条件: 调用 free()/delete 后未将指针置 NULL，后续代码读取/写入该指针，触发未定义行为或可被利用提权。
❌ `free(ptr); if (cond) { ptr->field = 1; }`
✅ `free(ptr); ptr = NULL;` 或 C++ 用 `std::unique_ptr` / `std::shared_ptr` 自动管理生命周期

**P-21: 未初始化变量使用** | Important
触发条件: 局部变量声明后未赋初值即被读取（特别是结构体字段、栈数组），结果不可预测，调试时偶尔可工作生产时崩溃。
❌ `int x; if (cond) x = 1; printf("%d", x);` (else 分支读未初始化)
✅ `int x = 0;` 或 C++ `int x{};` / `MyStruct s{};` 默认零初始化

## Rust Patterns

**P-22: 生产代码中滥用 unwrap / expect** | Important
触发条件: 在 library 或 server 主流程中对 Result/Option 直接 unwrap，遇到错误情形 panic 整个进程，对外服务直接挂掉。
❌ `let user = db.get_user(id).unwrap();`
✅ `let user = db.get_user(id)?;` 或显式匹配 `match ... { Ok(v) => ..., Err(e) => ... }`，仅在 main / 单元测试 / 已证明不可能失败的场景使用 unwrap

**P-23: Mutex Guard 跨 await 边界（async 死锁）** | Critical
触发条件: 持有 std::sync::Mutex/RwLock 的 guard 期间执行 .await，async runtime 切换到同一线程的另一任务也想拿同一把锁，死锁；或同任务再次进入获取锁触发递归死锁。
❌ `let g = mutex.lock().unwrap(); fetch().await; g.update();`
✅ 缩短临界区：`{ let mut g = mutex.lock().unwrap(); g.prepare(); }; fetch().await;` 或改用 `tokio::sync::Mutex`（async-aware）

**P-24: Unsafe 块违反 Aliasing 规则** | Critical
触发条件: 在 unsafe 中通过 raw pointer 同时持有 &T 和 &mut T，或将 &mut 别名化两份，违反 Rust 借用规则导致编译器优化产生 UB。
❌ `let p = &mut x as *mut _; let r1 = &mut *p; let r2 = &mut *p; *r1 = 1; *r2 = 2;`
✅ 重新设计避免共享可变别名；如必须，使用 `UnsafeCell` 并严格保证运行时不重叠访问

## Kotlin Patterns

**P-25: `!!` 强解 null 在可空类型上** | Critical
触发条件: 对 `T?` 类型直接用 `!!`，运行时为 null 时抛 NPE 中断业务流程。常见于从 nullable API（如 findById、Map.get）取值后立即解。
❌ `val user = repository.findById(id)!!; user.process()`
✅ `val user = repository.findById(id) ?: throw NotFoundException("user $id"); user.process()` 或 `repository.findById(id)?.process()`

**P-26: 协程作用域内调用 runBlocking** | Critical
触发条件: 在 suspend 函数或 coroutine scope 内调用 runBlocking，阻塞当前协程线程，可能导致单线程 Dispatcher（如 Dispatchers.Main / 自定义 limited dispatcher）死锁。
❌ `suspend fun load() { runBlocking { httpClient.get(url) } }`
✅ `suspend fun load() = httpClient.get(url)` 或在已经是 suspend 上下文中直接 `await` / 调用其他 suspend 函数

**P-27: GlobalScope.launch 协程泄漏** | Important
触发条件: 在 ViewModel/Service/Activity 中用 GlobalScope.launch 启动协程，组件销毁后协程仍运行，写入已 destroy 的状态、消耗资源。
❌ `GlobalScope.launch { while (true) { poll() } }`
✅ `viewModelScope.launch { ... }` / `lifecycleScope.launch { ... }` / 自定义 `CoroutineScope(SupervisorJob())` 并在 cleanup 中 `cancel()`

## Swift Patterns

**P-28: Force Unwrap (`!`) 在生产代码** | Critical
触发条件: 对 Optional 直接 `!` 强解，nil 时触发 fatalError 整个进程崩溃。常见于 IBOutlet 之外的业务对象解包。
❌ `let user = users.first(where: { $0.id == id })!; print(user.name)`
✅ `guard let user = users.first(where: { $0.id == id }) else { return }` 或 `if let ... { } else { /* handle */ }`

**P-29: 闭包内强引用 self 导致 Retain Cycle** | Critical
触发条件: 在被对象自身持有的闭包（如 completion handler、Combine sink、@escaping 闭包存到属性）中直接引用 self，循环引用导致对象永不释放。
❌ `apiClient.fetch { result in self.process(result) }` (when closure is stored on self)
✅ `apiClient.fetch { [weak self] result in self?.process(result) }` 或 `[unowned self]`（确认生命周期一致时）

**P-30: async 函数中调用同步阻塞 I/O** | Critical
触发条件: Swift Concurrency 的 async 函数内调用 Data(contentsOf:) / FileManager 同步 API / DispatchSemaphore.wait()，阻塞底层协作线程池，可耗尽 cooperative thread pool 导致全局停顿。
❌ `func load() async -> Data { Data(contentsOf: url)! }`
✅ `func load() async throws -> Data { (try await URLSession.shared.data(from: url)).0 }` 或包到 `Task.detached`/`withCheckedContinuation` 隔离

## .NET / C# Patterns

**P-31: async void（非事件处理器）** | Critical
触发条件: 将业务方法声明为 `async void` 而非 `async Task`，调用方无法 await、异常无法被 catch、未观察的异常使进程崩溃（CLR 默认）。
❌ `public async void SaveOrder(Order o) { await _db.SaveAsync(o); }`
✅ `public async Task SaveOrderAsync(Order o) { await _db.SaveAsync(o); }`，仅事件处理器（event handler）可 async void

**P-32: IDisposable 未在 using 中** | Important
触发条件: 创建实现 IDisposable 的对象（DbConnection / FileStream / HttpClient 实例 / CancellationTokenSource）后未通过 using 释放，连接池耗尽、文件锁、内存泄漏。
❌ `var conn = new SqlConnection(cs); conn.Open(); var rd = conn.ExecuteReader(...);`
✅ `using var conn = new SqlConnection(cs); conn.Open(); ...` 或 `using (var conn = ...) { ... }`（旧语法）

**P-33: `.Result` / `.Wait()` 在 async 上下文中导致死锁** | Critical
触发条件: 在 ASP.NET（含 .NET Framework）/ UI 线程的 async 方法中对 Task 调用 .Result 或 .Wait()，原 SynchronizationContext 等待 await 续体回到原线程时已被同步阻塞 → 死锁。
❌ `public ActionResult Index() { var data = FetchAsync().Result; return View(data); }`
✅ 全程 async：`public async Task<ActionResult> Index() { var data = await FetchAsync(); return View(data); }`；如必须同步等异步，用 `.GetAwaiter().GetResult()` + `ConfigureAwait(false)` 链路

## Java 并发深层 Patterns

**P-34: volatile + 复合操作伪线程安全** | Important
触发条件: volatile 变量与 AtomicXxx 在同一方法中混用，且存在"先读 volatile → 计算 → 写 Atomic"的非原子复合操作。
风险: volatile 保证可见性但不保证原子性，复合操作在多线程下可能产生竞态（如 resetFailCount 中 check-then-act）。
验证: Grep 搜索方法名内的 volatile 字段读写，确认是否存在 synchronized 或 lock 包裹整个复合操作。

**P-35: AtomicBoolean.get() + set() 非原子幂等保护** | Important
触发条件: 使用 `if (flag.get()) return;` + 后续 `flag.set(true)` 作为幂等保护，但 get 和 set 之间存在竞态窗口。
风险: 两个线程同时通过 get() 检查，都进入临界区。
验证: 确认是否使用 `compareAndSet(false, true)` 替代 get()+set() 组合。

**P-36: 异常类型层次导致的误捕获** | Minor
触发条件: 新增自定义异常继承自通用基类（如 IOException），上层 catch 基类时会意外捕获新异常。
风险: 自定义异常的语义被通用处理器吞没，无法路由到正确的处理分支。
验证: Grep 搜索 `catch (父类异常)` 的位置，确认新异常类型是否在 instanceof 判断之前被优先匹配。

## AI/ML Feature 安全 Patterns

**P-37: AI 生成内容 sanitize 不充分** | Important
触发条件: 对 AI/LLM 生成的文本仅做简单字符过滤（如去 \n），未处理 \r、\t、\0、Unicode 特殊字符、零宽字符等。
风险: 恶意 prompt 注入或输出在下游系统（日志、数据库、前端）中被错误解释。
验证: 检查 sanitize 函数是否覆盖了 `\r\n\t\0` 和 Unicode 控制字符 `[\p{C}]`，而不仅仅是 `\n`。

**P-38: AI 字段在跨模块链路中丢失** | Important
触发条件: 新增的 AI 标记/分类字段在本地可用，但在 RPC 序列化/持久化/日志链路中未被传递。
风险: AI 决策无法审计、无法回溯。
验证: Grep 搜索该字段在所有 RPC proto/DTO/日志格式中的定义，确认端到端链路完整。

**P-39: AI 字段 null 安全 — 默认值与真实值冲突** | Critical
触发条件: 从外部系统（AI 网关）解析的字段使用原始类型（int 而非 Integer），默认值 0 可能与真实业务值冲突。
风险: 0 恰好匹配了某个真实引擎类型，导致老版本网关返回的数据被误判。
验证: 检查字段类型是否使用包装类或特殊值（如 -1）表示"未设置"。

## 状态机专用 Patterns

**P-40: 状态机 DATA 阶段后重试导致数据错乱** | Critical
触发条件: SMTP 等流式协议在 DATA 传输阶段后仍然 tryNextTransport 重试。
风险: DATA 后数据流已被对端部分消费，重试导致重复投递或数据截断。
验证: 检查 onClosed() 中的状态判断是否在 DATA 前后分别处理重试策略。

**P-41: SSLException 未被远端断开检测覆盖** | Important
触发条件: isRemoteDisconnect 方法仅检查 SocketException/ClosedChannelException，未覆盖 SSLException（STARTTLS 后远端 FIN 的表现）。
风险: TLS 连接上的远端断开被归类为 INTERNAL_ERROR 而非 REMOTE_DISCONNECT。
验证: 确认 isRemoteDisconnect 是否包含 `cause instanceof SSLException`。

## 缓存/资源管理 Patterns

**P-42: LRU 逐出与活跃引用的生命周期冲突** | Critical
触发条件: LRU 缓存使用零拷贝（retained slice/共享 buffer）返回数据，但逐出时直接释放底层资源。
风险: 活跃的 slice/stream 在底层 buffer 被释放后抛出 IllegalReferenceCountException 或读到垃圾数据。
验证: 确认逐出时是否检查引用计数 > 1，或是否使用延迟逐出策略。

**P-43: tryLock 异常路径未保证 unLock** | Critical
触发条件: 条带锁 tryLock 成功后，后续操作（如网络 I/O）可能抛异常，但未在 finally 中 unLock。
风险: 该条带锁永久被占用，映射到同一条带的所有后续请求阻塞。
验证: Grep 搜索 tryLock 调用，确认每个成功路径都有 try-finally 包裹 unLock。

**P-44: SQL 分区查询兜底退化全表扫描** | Important
触发条件: 为分区裁剪添加了时间条件，但兜底查询（时间参数为 null）退化为无分区裁剪的全表扫描。
风险: 优化目标与兜底路径矛盾，异常场景下性能反而更差。
验证: 确认 null 参数时 SQL 是省略条件（全表扫描）还是使用 IS NULL 条件（空分区）。

**P-45: Netty ByteBuf wrappedBuffer 零拷贝引用导致数据污染** | Critical
触发条件: 循环中调用 `Unpooled.wrappedBuffer(byte[])` 将 buffer 添加到 CompositeByteBuf，但 buffer 在下次循环中被覆盖。
风险: `wrappedBuffer(byte[])` 是零拷贝引用（非复制），CompositeByteBuf 的分量直接指向原始数组。循环覆盖 buffer 时，之前添加的所有分量数据同时被篡改，导致数据损坏。
验证: 确认 wrappedBuffer 调用前是否对 buffer 做了 arraycopy 复制，或使用 `copiedBuffer` 替代。
