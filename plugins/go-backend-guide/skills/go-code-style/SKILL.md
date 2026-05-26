---
name: go-code-style
description: Use when writing, reviewing, or refactoring Go backend code — including Go language style (error handling, concurrency, interfaces, naming, initialization, performance, testing, linting), Go advanced topics (context propagation, defensive nil/panic safety, struct/interface design, idiomatic design patterns, errors.Is/As/Join, errgroup/singleflight), and Go DB access code (connection pools, batch operations, Repository layout, rows handling, N+1 prevention). Trigger for ANY Go coding task even if the user doesn't explicitly mention "style guide" or "规范". Also trigger for Chinese-language requests about Go 规范 / 风格 / 编码规范, context 传播 / 上下文 / 超时取消 / 链路追踪, nil panic / 防御编程 / 类型断言 / 数值溢出, 接口设计 / 嵌入 / 接收器, functional options / 优雅停机 / 重试熔断 / 设计模式, errors.Is / errors.As / 错误聚合 / slog, errgroup / singleflight / 并发原语 / sync.Pool, DAO / Repository / 数据库连接池 / rows 处理.
---

# Go 后端开发规范(Uber Go + 进阶)

本 skill 综合两类规范:**Uber Go Style Guide(中文版)** 与 **Go 进阶后端规范**(context / 安全 / 接口 / 设计模式 / 错误处理 / 并发原语 / Go 层 DB 代码)。凡写 Go 代码都应先来这里找规则,再动手写。

## 什么时候查阅本规范

只要任务涉及 Go 代码,都应走这里:

1. **写新代码前**,按"核心导航"表定位对应 reference,至少扫一遍目录。
2. **遇到决策时**(比如"要不要用指针接收器"、"context 怎么传"、"errors.Is 还是 errors.As"),去对应 reference 找明确答案,而不是凭感觉。
3. **Review 代码时**,把 reference 当 checklist 逐条比对,尤其是并发/context 相关代码(易错且排查成本高)。

## 核心导航

| 正在做什么                                                                    | 先看哪个文件                                                                 |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **[Go]** 设计接口、接收器、锁、切片/map 语义                                  | [`references/guiding-principles.md`](references/guiding-principles.md)       |
| **[Go]** 写错误处理 / 决定 panic 与否                                         | [`references/guiding-principles.md`](references/guiding-principles.md) Errors 段 |
| **[Go]** goroutine / 生命周期 / init                                          | [`references/guiding-principles.md`](references/guiding-principles.md) goroutine 段 |
| **[Go]** hot path 优化(容器容量、字符串转换、sync.Pool、逃逸、GOGC)         | [`references/performance.md`](references/performance.md)                     |
| **[Go]** 命名、import 排序、结构体嵌入、`var` vs `:=`、命名细则、常量分组      | [`references/conventions.md`](references/conventions.md)                     |
| **[Go]** 写测试(表驱动/子测试/setup/fuzzing)/ 有可选参数的公共 API           | [`references/patterns.md`](references/patterns.md)                           |
| **[Go]** 配置 golangci-lint / 选择 linter                                     | [`references/linting.md`](references/linting.md)                             |
| **[Go]** Context 传播 / 超时 / 取消 / context.Value 边界                      | [`references/context-propagation.md`](references/context-propagation.md)     |
| **[Go]** nil 安全 / slice 别名 / map 并发 / 类型断言 / 数值溢出 / defer 在循环 | [`references/safety.md`](references/safety.md)                               |
| **[Go]** 接口设计(消费方定义)/ 嵌入 vs 字段 / 接收器选择 / struct tag       | [`references/structs-interfaces.md`](references/structs-interfaces.md)       |
| **[Go]** Functional Options / 优雅停机 / 重试熔断限流 / 分层架构选型           | [`references/design-patterns.md`](references/design-patterns.md)             |
| **[Go]** errors.Is/As/Join / 自定义 error 类型 / slog 字段 / 用户面错误翻译    | [`references/error-handling.md`](references/error-handling.md)               |
| **[Go]** errgroup / singleflight / sync.Once-Pool / -race / time.After 陷阱   | [`references/concurrency.md`](references/concurrency.md)                     |
| **[Go]** 访问 DB 代码 / 连接池 / 批量 / Context / N+1 / rows / Repository     | [`references/sql-go-code.md`](references/sql-go-code.md)                     |

## 必须遵守的高频规则(速查)

下面是实际代码里出现频率最高、最容易踩坑的几条。完整解释、Bad/Good 对比、注意事项请看对应 reference。

### Go 风格(Uber Go Style Guide)

1. **零值 `sync.Mutex` 是有效的** —— 用 `var mu sync.Mutex`,不要 `mu := new(sync.Mutex)`;mutex 作为结构体的非导出字段,不要嵌入。见 guiding-principles.md。
2. **不要在生产代码里 `panic`** —— 返回 `error` 让调用方决定。只在不可恢复和程序初始化时使用。见 guiding-principles.md。
3. **枚举从 1 开始**(有默认行为需求时除外) —— `iota + 1`,避免零值和有效值混淆。见 guiding-principles.md。
4. **时间用 `time.Time`/`time.Duration`** —— 不要用 `int` 传时长或时间戳;不得不跨边界时字段名带单位(如 `IntervalMillis`)。见 guiding-principles.md。
5. **错误包装用 `%w`,上下文文案不加"failed to"** —— 写 `fmt.Errorf("new store: %w", err)`。静态 → `errors.New`;动态 → `fmt.Errorf`;需匹配 → 顶级 `var` 或自定义类型;`Err` 前缀(导出)/`err` 前缀(未导出)/`Error` 后缀(自定义类型)。见 guiding-principles.md。
6. **Channel size 只能是 0 或 1** —— 其他容量必须经严格审查。见 guiding-principles.md。
7. **初始化切片/map 时预分配容量** —— `make([]T, 0, size)`、`make(map[K]V, hint)`,尤其在循环追加时。见 performance.md。
8. **初始化结构体用字段名** —— `User{FirstName: "John"}` 不是 `User{"John"}`;省略零值字段;零值结构体用 `var x T`;引用用 `&T{}` 不用 `new(T)`。见 conventions.md。
9. **`nil` 是一个有效的 slice** —— 不要返回 `[]int{}`,返回 `nil`;判空用 `len(s) == 0`。见 conventions.md。
10. **避免内置标识符作名字** —— 不用 `error`、`string`、`copy`、`new`、`len` 等作变量/参数/字段名。见 guiding-principles.md。
11. **类型断言用 comma-ok** —— `t, ok := i.(string)` 并检查 `ok`,不要裸 `t := i.(string)`(会 panic)。见 guiding-principles.md。
12. **`main()` 里最多调用一次 `os.Exit`/`log.Fatal`** —— 其他函数返回 error,main 里的 `run()` 集中处理退出。见 guiding-principles.md。
13. **goroutine 必须有可预期的停止方式** —— 不要"一劳永逸"地 `go func(){ for {...} }()`;用 `stop chan`/`done chan`/`WaitGroup` 控制生命周期;不要在 `init()` 里起 goroutine。见 guiding-principles.md。
14. **减少嵌套、早返回** —— 可以把赋值放进 if 初始化:`if err := f(); err != nil { ... }`。见 conventions.md。
15. **序列化结构体加字段标签** —— 所有 JSON/YAML 字段都要有 `` `json:"..."` `` 标签。见 guiding-principles.md。

### Go 进阶(Context / 安全 / 接口 / 设计模式 / 错误处理 / 并发原语 / Go 层 DB)

16. **ctx 必须是函数第一个参数,变量名固定 `ctx`,且全程透传** —— 中间不得伪造 `context.Background()`;DAO/Repo 层禁 `context.TODO()`。见 context-propagation.md。
17. **`WithCancel`/`WithTimeout`/`WithDeadline` 后必须 `defer cancel()`** —— 丢弃 cancel 会导致 timer 资源泄漏;循环里用 timeout 必须把循环体抽成函数,否则 defer 堆积。见 context-propagation.md。
18. **每个外部调用(RPC/DB/HTTP)必须 `WithTimeout`** —— 不加超时 = 等被打挂。见 design-patterns.md / context-propagation.md。
19. **typed nil 装进 interface ≠ nil** —— 返回 `error` / interface 类型时,判 nil 后再返回,绝不返回"恰好是 nil 的具体指针"。见 safety.md。
20. **写 nil map 一定 panic;并发读写普通 map 直接 fatal error,无法 recover** —— 构造器初始化或 lazy-init;并发场景用 `RWMutex+map` 或 `sync.Map`。见 safety.md / concurrency.md。
21. **接口定义在消费方,构造器返回具体 struct,不过早抽接口** —— "Accept interfaces, return structs";单实现先用具体类型,出现第二实现或 mock 需要再抽接口。见 structs-interfaces.md。
22. **每个声称实现 interface 的类型加编译期检查** —— `var _ Iface = (*T)(nil)`,签名变了立刻编译失败,不是运行时 panic。见 structs-interfaces.md。
23. **Functional Options 替代 4+ 参数构造器,option 可返回 error 做校验** —— 不要 Java 风格 builder;参数 ≤ 3 不强求 options。见 design-patterns.md / patterns.md 功能选项段。
24. **错误判定用 `errors.Is`,取细节用 `errors.As`,聚合用 `errors.Join`** —— 禁用 `==` 比较 error,禁用类型断言取自定义 error;自定义 error 类型必须实现 `Unwrap`。见 error-handling.md。
25. **错误要么 log 要么 return,不能同时** —— 中间层只 wrap 上抛,顶层(handler/main)统一打日志;`context.Canceled` / `DeadlineExceeded` 用 `errors.Is` 判。见 error-handling.md。
26. **slog 错误日志固定字段:`err`(错误对象)、`trace_id`、业务关键字段(snake_case)** —— 错误 message 必须低基数,变量进字段不进 message。见 error-handling.md。
27. **多 goroutine 等待 + 错误收集用 `errgroup`,限制并发用 `errgroup.SetLimit(n)`** —— 不要 WaitGroup 收错,不要手写 worker pool。见 concurrency.md。
28. **缓存击穿用 `singleflight.Do`** —— 多 goroutine 同 key 并发时只让一个穿透到下游。见 concurrency.md。
29. **`sync.Pool` 用前必 `Reset`,只用于热路径大对象;`-race` CI 必开;`time.After` 不在循环里用** —— time.After 改 `time.NewTimer + Reset`。见 concurrency.md。
30. **优雅停机:`signal.NotifyContext` + `srv.Shutdown(独立 ctx)` + 倒序关闭其他资源** —— shutdown ctx 不能用主 ctx(已被 stop)。见 design-patterns.md。
31. **DB 调用必须 `Context + 超时 + defer cancel`,ctx 沿调用链透传** —— DAO 层禁 `context.Background()`/`context.TODO()`。见 sql-go-code.md。
32. **手写 SQL 必须用占位符(防注入)** —— 严禁 `fmt.Sprintf` 或字符串拼接。见 sql-go-code.md。
33. **禁止 N+1 查询** —— 用批量 IN 或 JOIN 一次查完;`rows.Next()` 循环体内禁 RPC / 耗时操作(会吃光连接池)。见 sql-go-code.md。
34. **`rows` 必须 `defer Close` 且检查 `rows.Err()`**;**可空字段用 `sql.NullXxx` 或指针**;**`sql.ErrNoRows` 必须显式判断为业务"未找到"**。见 sql-go-code.md。
35. **连接池必须显式配置 + 容量模型 + 监控** —— `MaxOpen ≈ DB max_connections × 70% / 实例数`;`MaxIdle ≈ MaxOpen`;`ConnMaxLifetime < wait_timeout`;`db.Stats()` 接告警。见 sql-go-code.md。
36. **Repository 层隔离 SQL,service 层禁写 SQL** —— SQL/ORM 调用收敛在 `/dao` 或 `/repo` 目录。见 sql-go-code.md。
37. **DAO/Repository 层不打错误日志,只用 `fmt.Errorf("Method arg=%v: %w", ..., err)` 包装上抛** —— 文案带方法名 + 关键参数(uid/did/id 等),用 `%w` 保留 error 链;日志由 service / handler 统一打印,避免同一错误多层重复。见 sql-go-code.md / error-handling.md。

## 工作流程提示

- **写代码前**:若任务明显落在某个主题(如"加个后台任务"→ goroutine 生命周期 / concurrency;"context 怎么传"→ context-propagation),直接读对应 reference 的那一段,比现查规则更高效。
- **不确定时**:先 `grep` references(例如 `grep -n "errgroup" references/concurrency.md`)找到规则再动手。
- **本 skill 内部交叉**:Go 风格(`guiding-principles.md` / `conventions.md` / `patterns.md` / `performance.md` / `linting.md`)讲基础规则;Go 进阶(`context-propagation.md` / `safety.md` / `structs-interfaces.md` / `design-patterns.md` / `error-handling.md` / `concurrency.md` / `sql-go-code.md`)讲后端服务实战常见问题。各 reference 互相用相对路径锚点链接,从一处入口能跳到相关章节。
- **和其他 skill 的关系**:`modern-go-guidelines:use-modern-go` 管 Go 版本新语法,`cc-skills-golang:*` 管通用 Go 生态用法(英文,粒度更细),本 skill 管本项目规范 + Uber 风格 + Go 后端进阶,应同时参考。SQL 具体写法与数据库设计见同 plugin 的 `sql-rule` skill。

## References 索引

### Go 风格(Uber Go Style Guide 中文版)

- [`references/guiding-principles.md`](references/guiding-principles.md) — 指导原则 21 条:接口/接收器/锁/切片/defer/channel/枚举/time/errors/panic/atomic/全局变量/嵌入/内置名/init/切片容量/main 退出/字段标签/goroutine 生命周期
- [`references/performance.md`](references/performance.md) — 性能:strconv vs fmt、字符串→字节、指定容器容量、sync.Pool、栈逃逸、GOGC/GOMEMLIMIT 调优
- [`references/conventions.md`](references/conventions.md) — 规范:行长度、一致性、声明分组、import、命名、嵌入、nil slice、裸参数、结构体/Map 初始化、Printf 命名、命名细则(函数/方法/测试/mock)、常量分组、错误变量命名扩展
- [`references/patterns.md`](references/patterns.md) — 编程模式:表驱动测试、testify assert/require、子测试与并行、setup/teardown(t.Cleanup)、fuzzing、功能选项(functional options)
- [`references/linting.md`](references/linting.md) — Linting:errcheck/goimports/golint/govet/staticcheck + golangci-lint

### Go 进阶(后端服务常见主题)

- [`references/context-propagation.md`](references/context-propagation.md) — Context:函数签名约定、Background vs TODO vs r.Context()、全程透传、WithCancel/Timeout/Deadline 选择、defer cancel、Value 边界、跨服务 trace-id、WithoutCancel
- [`references/safety.md`](references/safety.md) — 防御性编程:typed nil 装进 interface 陷阱、nil map/slice/channel 行为表、append 别名、并发 map fatal error、类型断言 comma-ok、整数溢出/浮点比较、defer 在循环、零值设计、防御性拷贝
- [`references/structs-interfaces.md`](references/structs-interfaces.md) — 结构体与接口:小接口组合、消费方定义接口、accept interfaces return structs、不过早抽接口、指针 vs 值接收器、嵌入 vs 命名字段、编译期接口检查、struct tag、noCopy、用泛型替代 any
- [`references/design-patterns.md`](references/design-patterns.md) — 设计模式:Functional Options(可返 error)、构造器命名(New/Open/Build/Must)、defer Close 紧贴 Open、优雅停机模板、超时/重试/熔断/限流、singleflight 防击穿、分层架构(Clean/Hexagonal/DDD)选型、何时不要用模式
- [`references/error-handling.md`](references/error-handling.md) — 错误处理进阶:errors.Is/As/Join、自定义 error 类型模板、sentinel vs 行为型、log/return 二选一、slog 字段约定(err/trace_id/snake_case)、用户面错误翻译、低基数 message
- [`references/concurrency.md`](references/concurrency.md) — 并发原语选型:channel vs mutex vs atomic、errgroup、SetLimit 替代手写 worker pool、singleflight、sync.Once/OnceFunc/OnceValue、sync.Pool 用法、time.After 内存泄漏、-race 与 goleak
- [`references/sql-go-code.md`](references/sql-go-code.md) — Go 层 DB 代码 + 批量 + 连接池:批量插入、单批 ≤ 500-1000、连接池容量模型+监控、Context 透传+超时+defer cancel、占位符防注入、禁 N+1、rows 规范、sql.NullXxx、ErrNoRows、SQL 可观测、Repository 隔离、DAO 错误包装上抛(禁打日志)

原文参考:
- Uber Go Style Guide: <https://github.com/uber-go/guide/blob/master/style.md>(Apache 2.0)
- 中文翻译: <https://github.com/xxjwxc/uber_go_guide_cn>
- Go 进阶素材参考: <https://github.com/samber/cc-skills-golang>(MIT)
