# Context 传播

> 何时查阅:函数签名涉及 `context.Context`、需要决定 cancel/timeout/deadline、考虑用 `context.Value` 传东西、做链路追踪 (trace-id) 时。这里规定"ctx 怎么传、什么时候 cancel、能不能塞业务参数"。

## 目录

- [核心原则](#核心原则)
- [函数签名约定](#函数签名约定)
- [Context 的来源:Background vs TODO vs r.Context()](#context-的来源background-vs-todo-vs-rcontext)
- [传播:全程透传同一个 ctx](#传播全程透传同一个-ctx)
- [WithCancel / WithTimeout / WithDeadline 选哪个](#withcancel--withtimeout--withdeadline-选哪个)
- [`defer cancel()` 必须紧跟其后](#defer-cancel-必须紧跟其后)
- [context.Value 使用边界](#contextvalue-使用边界)
- [跨服务传播 trace-id](#跨服务传播-trace-id)
- [需要"父 ctx 取消但本任务继续"时:WithoutCancel](#需要父-ctx-取消但本任务继续时withoutcancel)
- [反模式](#反模式)
- [速查表](#速查表)

---

## 核心原则

1. **ctx 必须是函数第一个参数** —— `func Foo(ctx context.Context, ...) error`
2. **同一个请求生命周期内,ctx 必须从入口一路透传到出口** —— HTTP handler → service → repo → db / 下游 RPC,中间任何一层不得伪造一个新 `context.Background()`
3. **`WithCancel` / `WithTimeout` / `WithDeadline` 之后必须 `defer cancel()`** —— 否则 timer 资源泄漏
4. **不要把 ctx 当成业务参数容器** —— `context.Value` 仅用于请求作用域元数据(trace-id、登录用户、租户),不传 db handle / config / 业务对象
5. **不要把 ctx 存到 struct 字段里** —— ctx 是请求级,struct 是进程级,二者生命周期不一样
6. **ctx 不要传 nil** —— 真不知道传什么用 `context.TODO()`
7. **DAO / Repository 层禁止 `context.Background()` 或 `context.TODO()` 兜底** —— 见 [sql-go-code.md#调用必须带-context-超时-defer-cancel](sql-go-code.md)

## 函数签名约定

ctx 必须是第一个参数,变量名固定为 `ctx`,类型 `context.Context`。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func GetUser(id int64, ctx context.Context) (*User, error)
func GetUser(c context.Context, id int64) (*User, error)
func GetUser(id int64) (*User, error) // 内部偷偷 ctx := context.Background()
```

</td><td>

```go
func GetUser(ctx context.Context, id int64) (*User, error)
```

</td></tr>
</tbody></table>

例外:实现某些第三方接口(如 `http.Handler.ServeHTTP`)签名固定,无法把 ctx 放第一,这时从 `r.Context()` 拿,在函数体最开始取出 ctx。

## Context 的来源:Background vs TODO vs r.Context()

| 场景 | 用什么 |
|---|---|
| 程序入口(`main`、`init`、test setup) | `context.Background()` |
| HTTP handler 内部 | `r.Context()`(net/http 已经为你建好了请求级 ctx) |
| 函数内部需要 ctx 但调用方暂时给不了 | `context.TODO()` —— 显式标记"待补",方便日后 grep |
| 业务代码中间(service / repo / dao) | **必须从函数参数 ctx 来,不得新建** |

`context.Background()` 和 `context.TODO()` 在运行时行为完全相同(都返回 `emptyCtx`),区别在语义:Background 表达"这就是顶层",TODO 表达"我现在没 ctx,但应该有"。

## 传播:全程透传同一个 ctx

最关键的一条:整个请求路径上,**同一个 ctx 一路传到底**。这样上游一旦 cancel,下游所有正在进行的工作(数据库查询、HTTP 调用、子 goroutine)会立刻收到信号自行退出。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func (s *OrderService) Create(ctx context.Context, o Order) error {
  // 上游 ctx 被丢弃,这一步 cancel 不动了
  return s.db.ExecContext(context.Background(),
    "INSERT INTO orders ...", o.ID)
}
```

</td><td>

```go
func (s *OrderService) Create(ctx context.Context, o Order) error {
  return s.db.ExecContext(ctx,
    "INSERT INTO orders ...", o.ID)
}
```

</td></tr>
</tbody></table>

只有在"父 ctx 已经取消但本任务必须继续"的场景才能换 ctx,见 [WithoutCancel](#需要父-ctx-取消但本任务继续时withoutcancel)。

## WithCancel / WithTimeout / WithDeadline 选哪个

| 需求 | 用 |
|---|---|
| 手动 cancel(用户点了"取消"按钮、监控触发熔断) | `WithCancel(parent)` |
| 限定相对时长(下游调用 ≤ 500ms) | `WithTimeout(parent, d)` |
| 限定绝对时刻(本批任务 17:00 必须结束) | `WithDeadline(parent, t)` |
| 派生只读副本(只想监听父 ctx 的取消) | 直接用 parent,**不要**派生新 ctx |

> 经验值:RPC / DB 调用一律加 `WithTimeout`。**不加超时 = 等被打挂**。具体超时值参考服务 SLA,通常 100ms ~ 5s。

```go
// RPC 调用必须给超时
func (c *Client) FetchProfile(ctx context.Context, uid int64) (*Profile, error) {
  ctx, cancel := context.WithTimeout(ctx, 500*time.Millisecond)
  defer cancel()
  return c.rpc.GetProfile(ctx, uid)
}
```

## `defer cancel()` 必须紧跟其后

`WithCancel` / `WithTimeout` / `WithDeadline` 都返回 `(ctx, cancel)`,**`cancel` 必须 `defer` 调用**。即使 ctx 因为 timeout 自然失效了,调用 `cancel` 也是必要的:它会立刻释放 ctx 内部的 timer / goroutine,否则要等到 timeout 触发才回收。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
ctx, _ := context.WithTimeout(parent, time.Second)
// ↑ cancel 被丢弃,timer 资源泄漏到 timeout 才释放
doWork(ctx)
```

</td><td>

```go
ctx, cancel := context.WithTimeout(parent, time.Second)
defer cancel()
doWork(ctx)
```

</td></tr>
</tbody></table>

`go vet` 的 `lostcancel` 检查会报丢弃 cancel 的代码,见 [linting.md](linting.md)。

## context.Value 使用边界

`context.Value` 解决的是**跨函数边界传请求级元数据**的问题,不是替代函数参数。

**该用 context.Value 的**:

- trace-id / span-id / request-id
- 当前登录用户身份(uid、租户 id)
- 客户端 IP / User-Agent(用于审计/日志)
- 请求级 deadline 之外的请求级 metadata(如 i18n 语言)

**不该用 context.Value 的**:

- 业务参数(订单 id、商品 id):必须走函数参数
- DB handle / Logger 等基础设施:走依赖注入(struct 字段或构造器参数)
- 配置 / feature flag:走 config 对象
- 任何 service 层之间的强类型契约

### key 必须是未导出的自定义类型

避免用 `string` 当 key,会跨包冲突。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
ctx = context.WithValue(ctx, "uid", 42)
uid := ctx.Value("uid").(int) // 任何包写同名字符串都会污染
```

</td><td>

```go
package auth

type ctxKey int

const (
  uidKey ctxKey = iota + 1
)

func WithUID(ctx context.Context, uid int64) context.Context {
  return context.WithValue(ctx, uidKey, uid)
}

func UIDFrom(ctx context.Context) (int64, bool) {
  uid, ok := ctx.Value(uidKey).(int64)
  return uid, ok
}
```

</td></tr>
</tbody></table>

### 暴露 getter / setter,而不是裸 key

包外不应该看到 `uidKey` 本身,只能通过 `WithUID` / `UIDFrom` 操作。这样:

- 类型在 setter / getter 里就锁定了,调用方不会传错类型
- 内部存储格式可以演化(改 struct、加字段)而不破坏调用方
- grep 一下 `auth.WithUID` 就知道谁在写 uid

## 跨服务传播 trace-id

服务 A → 服务 B 之间,context 本身**不会自动跨进程**。trace-id 必须人工放进 HTTP header / gRPC metadata,接收端再放回 ctx。

```go
// 客户端:把 ctx 里的 trace-id 写进 HTTP header
func injectTraceID(ctx context.Context, req *http.Request) {
  if id, ok := TraceIDFrom(ctx); ok {
    req.Header.Set("X-Trace-ID", id)
  }
}

// 服务端中间件:从 header 读出 trace-id 放进 ctx
func TraceMiddleware(next http.Handler) http.Handler {
  return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    id := r.Header.Get("X-Trace-ID")
    if id == "" {
      id = newTraceID()
    }
    ctx := WithTraceID(r.Context(), id)
    next.ServeHTTP(w, r.WithContext(ctx))
  })
}
```

OpenTelemetry / 公司内部 trace SDK 通常自带 propagator,直接用,不要手写。

## 需要"父 ctx 取消但本任务继续"时:WithoutCancel

Go 1.21+ 提供 `context.WithoutCancel(parent)`:返回一个新 ctx,**保留 parent 的 Value,但不继承 cancel/deadline**。

典型用例:HTTP handler 已经返回响应,但要起一个后台 goroutine 写审计日志/异步任务。这时不能继续用 `r.Context()`(handler 一返回就被 cancel),也不能裸 `context.Background()`(丢失了 trace-id 等 Value)。

```go
func (h *Handler) Submit(w http.ResponseWriter, r *http.Request) {
  // 主流程:必须遵守 r.Context() 的 deadline
  if err := h.svc.Save(r.Context(), data); err != nil {
    http.Error(w, err.Error(), 500)
    return
  }
  w.WriteHeader(200)

  // 异步审计:r.Context() 一返回就 done,改用 WithoutCancel
  bg := context.WithoutCancel(r.Context())
  go h.audit.Log(bg, data) // trace-id 还在,但不会被 handler 退出 cancel
}
```

> 起后台 goroutine 还要遵守 [guiding-principles.md#不要一劳永逸地使用-goroutine](guiding-principles.md#不要一劳永逸地使用-goroutine):必须有可控的 stop 信号,不能裸 `go func(){...}()`。

## 反模式

| 反模式 | 后果 / 修法 |
|---|---|
| ctx 存到 struct 字段 | ctx 是请求级、struct 是进程级,生命周期错配。改用方法参数传 ctx |
| service 内部硬编码 `context.Background()` | 调用方 cancel 失效,DB/RPC 阻塞到自然 timeout。从函数参数透传 ctx |
| 丢弃 cancel:`ctx, _ := context.WithTimeout(...)` | timer 资源泄漏。永远 `defer cancel()` |
| 用 `context.Value` 传 db handle / 配置 | 失去类型检查,调用方拿到的是 `any`。改用依赖注入 |
| 用 `string` 字面量当 Value 的 key | 跨包冲突。用未导出的自定义类型作 key |
| 在循环里 `WithTimeout` 但只 `defer` 一次 | 所有 cancel 堆到函数退出才执行。把循环体抽成函数,每次循环各自 `defer cancel()` |
| 丢失父 ctx 的 Value(trace-id) | 起后台任务时直接 `context.Background()`。Go 1.21+ 用 `WithoutCancel` |
| nil ctx | `panic` 或下游 panic。改用 `context.TODO()` |

```go
// Bad: 循环内 defer 堆积
for _, id := range ids {
  ctx, cancel := context.WithTimeout(parent, time.Second)
  defer cancel() // 全部堆到函数返回时才调用
  fetch(ctx, id)
}

// Good: 抽成函数,每次循环作用域结束自动 cancel
for _, id := range ids {
  if err := fetchOne(parent, id); err != nil { return err }
}
func fetchOne(parent context.Context, id int64) error {
  ctx, cancel := context.WithTimeout(parent, time.Second)
  defer cancel()
  return fetch(ctx, id)
}
```

## 速查表

| 决策点 | 默认答案 |
|---|---|
| 函数要不要加 ctx 参数 | 凡是 I/O、可能阻塞、可能耗时的,都加 |
| ctx 放第几个参数 | 第一个 |
| RPC / DB / HTTP 调用要不要包 timeout | 要,且 `defer cancel()` |
| 上游已有 ctx,中间能不能换成 Background | 不能,除非用 `WithoutCancel` 派生 |
| 业务参数能不能塞 context.Value | 不能,走函数参数 |
| trace-id / uid 能不能塞 context.Value | 可以,但 key 用未导出类型,封装 With/From 函数 |
| 跨服务调用 ctx 自动传吗 | 不会,要手动写进 header,服务端用中间件读出来 |

## 相关章节

- [guiding-principles.md#不要一劳永逸地使用-goroutine](guiding-principles.md#不要一劳永逸地使用-goroutine) —— goroutine 生命周期与 ctx 配合
- [concurrency.md](concurrency.md) —— `errgroup.WithContext` 等并发原语怎么用 ctx
- [sql-go-code.md](sql-go-code.md) —— DB 调用必须 ctx + 超时 + defer cancel
- [error-handling.md](error-handling.md) —— `context.Canceled` / `context.DeadlineExceeded` 用 `errors.Is` 判
