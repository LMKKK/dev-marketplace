# 设计模式

> 何时查阅:设计公共 API、写构造器、加韧性策略(超时/重试/熔断)、做优雅停机、纠结分层架构(Clean / Hexagonal / DDD)时。这里规定"哪些 Go 习惯模式真有用、哪些是过度设计"。

Go 不是 Java,大量 GoF 模式在 Go 里要么不需要(工厂工厂)、要么有更轻的写法。下面只列在 Go 后端代码里**反复证明有用**的几种。

## 目录

- [核心原则](#核心原则)
- [Functional Options:可扩展构造器](#functional-options可扩展构造器)
- [构造器命名:New / Open / Build](#构造器命名new--open--build)
- [Must 构造器:用在初始化期](#must-构造器用在初始化期)
- [资源生命周期与 `defer Close()`](#资源生命周期与-defer-close)
- [优雅停机(Graceful Shutdown)](#优雅停机graceful-shutdown)
- [韧性模式:超时、重试、熔断、限流](#韧性模式超时重试熔断限流)
- [分层架构:什么时候用 Clean / Hexagonal / DDD](#分层架构什么时候用-clean--hexagonal--ddd)
- [何时不要用模式](#何时不要用模式)

---

## 核心原则

1. **构造器超过 3 个参数 → 改 functional options**
2. **避免 `init()`** —— 显式构造,见 [guiding-principles.md#避免使用-init](guiding-principles.md#避免使用-init)
3. **`defer Close()` 紧跟在 Open/Acquire 之后** —— 不要等 50 行后再写
4. **每个外部调用都加超时** —— RPC / DB / HTTP / 文件 IO
5. **限制一切**:goroutine 数、连接池大小、队列深度、缓冲区 —— 无界 = 等着 OOM
6. **重试必须可被 ctx 取消** —— 否则用户取消请求,后台还在重试
7. **架构服从规模** —— 微项目用扁平包,中项目用 service/repo 分层,大项目再上 Clean/Hexagonal

## Functional Options:可扩展构造器

构造器参数超过 3 个、或后续可能加可选项时,**用 functional options**。

完整模式见 [patterns.md#功能选项](patterns.md#功能选项)。这里补充几条实践:

### option 应当能返回错误

复杂的校验放进 option 里,失败立即在构造期间暴露,而不是延后到运行时。

```go
type Option func(*server) error

func WithTLS(certPath, keyPath string) Option {
  return func(s *server) error {
    cert, err := tls.LoadX509KeyPair(certPath, keyPath)
    if err != nil {
      return fmt.Errorf("load tls: %w", err)
    }
    s.tlsCert = &cert
    return nil
  }
}

func New(opts ...Option) (*Server, error) {
  s := &server{ /* defaults */ }
  for _, opt := range opts {
    if err := opt(s); err != nil {
      return nil, err
    }
  }
  return &Server{server: s}, nil
}
```

### option 优先于 Builder

Go 不需要 Java/C# 风格的 builder。functional options 更短、更灵活、也更易测试。仅当你**需要在 build 步骤之间做强校验**(状态机式构造)时才考虑 builder。

### option 内部存储:接口 vs 闭包

[patterns.md#功能选项](patterns.md#功能选项) 推荐接口形式(每个 option 一个 type 实现 `apply`)。优势:

- option 可比较(测试里能 assert)
- option 能实现 `fmt.Stringer` 用于打印配置
- 易于用反射列出所有 option

简单场景(option 不多、不需要 introspection)用闭包形式更简洁:

```go
type Option func(*Server)

func WithPort(p int) Option {
  return func(s *Server) { s.port = p }
}
```

两种都能用,**项目内统一一种风格**。

## 构造器命名:New / Open / Build

| 名字 | 用于 |
|---|---|
| `NewXxx` | 通用构造器,多数情况下用这个 |
| `OpenXxx` | 涉及资源打开,需要后续 `Close()`(`os.Open` / `sql.Open`) |
| `BuildXxx` | 复杂多步骤构造(builder 模式) |
| `MustXxx` | 失败 panic 的构造器,见下文 |

返回值:**指针 + error**,见 [structs-interfaces.md#accept-interfaces-return-structs](structs-interfaces.md#accept-interfaces-return-structs):

```go
func NewService(deps Deps, opts ...Option) (*Service, error) { ... }
```

不返回 nil 指针搭配非 nil error(避免 [safety.md#typed-nil-装进-interface-后--nil](safety.md#typed-nil-装进-interface-后--nil) 的坑)。

## Must 构造器:用在初始化期

`MustXxx` 表示"失败就 panic"。**只在两种场景用**:

1. **包级变量初始化**:程序起不来还不如 panic
2. **测试 setup**:出错就让测试 fail

```go
// 包级初始化:正则编译失败说明代码写错了,直接 panic 合理
var emailRegex = regexp.MustCompile(`^[^@]+@[^@]+\.[^@]+$`)

// HTML 模板同理
var indexTpl = template.Must(template.ParseFiles("index.html"))
```

业务运行期严禁用 `MustXxx`,见 [guiding-principles.md#不要使用-panic](guiding-principles.md#不要使用-panic)。

## 资源生命周期与 `defer Close()`

资源拿到后**立刻** `defer Close()`,不要等到函数中段。

```go
// Good
f, err := os.Open(path)
if err != nil { return err }
defer f.Close() // 紧贴 Open

rows, err := db.QueryContext(ctx, query)
if err != nil { return err }
defer rows.Close() // 紧贴 Query
```

这样后续代码任何 return / 任何 err 路径,资源都会释放。**循环里的 defer 见 [safety.md#defer-在循环里--资源累积](safety.md#defer-在循环里--资源累积)**。

`Close` 错误处理:多数情况下读资源(文件、rows)的 Close 错误可以忽略,defer 直接 `f.Close()` 即可。**写资源**(写文件、写 socket、commit 事务)的 Close 错误必须检查,因为它可能代表数据没真正落盘:

```go
func writeFile(path string, data []byte) (err error) {
  f, err := os.Create(path)
  if err != nil { return err }
  defer func() {
    if cerr := f.Close(); cerr != nil && err == nil {
      err = cerr // 命名返回值;Close 错误覆盖到 err
    }
  }()
  _, err = f.Write(data)
  return
}
```

事务的 `Rollback` 兜底也是同模式,见 [sql-write-tx.md](sql-write-tx.md)。

## 优雅停机(Graceful Shutdown)

服务进程收到 `SIGTERM` / `SIGINT` 时:停止接收新请求 → 等正在处理的请求完成 → 关闭外部连接 → 退出。

模板:

```go
func main() {
  if err := run(); err != nil {
    log.Fatal(err)
  }
}

func run() error {
  ctx, stop := signal.NotifyContext(context.Background(),
    os.Interrupt, syscall.SIGTERM)
  defer stop()

  srv := &http.Server{
    Addr:    ":8080",
    Handler: newHandler(),
  }

  // 启动监听
  errCh := make(chan error, 1)
  go func() {
    if err := srv.ListenAndServe(); err != nil &&
      !errors.Is(err, http.ErrServerClosed) {
      errCh <- err
    }
    close(errCh)
  }()

  select {
  case err := <-errCh:
    return err
  case <-ctx.Done():
    // 收到信号,开始 graceful shutdown
  }

  // 给 30 秒处理 in-flight 请求
  shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
  defer cancel()

  return srv.Shutdown(shutdownCtx)
}
```

要点:

- `signal.NotifyContext` 自动把信号转成 ctx 取消
- shutdown 用**独立的 ctx**(不带原 ctx 的 deadline),否则父 ctx 已经被 stop,shutdown 会瞬间超时
- shutdown 超时值合理:不能太短(请求来不及完成),也不能太长(K8s 默认 grace period 30s,超时会 SIGKILL)
- 同时还要关 DB 连接池、消息队列消费者、kafka producer 等所有持有外部资源的对象

```go
// 多资源关闭,串联起来:
defer db.Close()
defer cache.Close()
defer producer.Close()
return srv.Shutdown(shutdownCtx)
```

资源较多时,封装成 `Closer` 列表统一管理:

```go
type Closer interface { Close() error }

type Group struct { closers []Closer }
func (g *Group) Add(c Closer) { g.closers = append(g.closers, c) }
func (g *Group) Close() error {
  var errs []error
  for i := len(g.closers) - 1; i >= 0; i-- { // 倒序关闭,后开先关
    if err := g.closers[i].Close(); err != nil { errs = append(errs, err) }
  }
  return errors.Join(errs...)
}
```

## 韧性模式:超时、重试、熔断、限流

### 超时:每个外部调用必加

详见 [context-propagation.md#withcancel--withtimeout--withdeadline-选哪个](context-propagation.md#withcancel--withtimeout--withdeadline-选哪个)。

### 重试:必须可取消、必须有上限、必须 backoff

```go
func retry(ctx context.Context, max int, base time.Duration, op func(ctx context.Context) error) error {
  var err error
  for i := 0; i < max; i++ {
    err = op(ctx)
    if err == nil {
      return nil
    }
    if !isRetryable(err) {
      return err // 不可重试的错(4xx、业务错)立刻退出
    }
    // 指数退避 + 抖动
    delay := base * (1 << i)
    delay += time.Duration(rand.Int63n(int64(delay) / 4))

    select {
    case <-ctx.Done():
      return ctx.Err()
    case <-time.After(delay):
    }
  }
  return fmt.Errorf("retry exhausted: %w", err)
}
```

要点:

- **必须 select on `ctx.Done()`**,否则 ctx 取消后还在傻等
- **指数退避 + jitter**(随机抖动),否则上游恢复瞬间所有 client 同步重试 = 二次踩踏
- **区分可重试 vs 不可重试**:网络错/5xx 重试,4xx/业务错不重试
- **上限**:次数、总耗时、总并发都要限。生产环境用 `cenkalti/backoff` / `avast/retry-go` 等成熟库,不要手写

### 熔断:连续失败时快速失败,不再打下游

下游已经挂了,继续重试只会加剧雪崩。熔断器在错误率超阈值时直接拒绝请求,定期"试探"探活。**用现成库**:`sony/gobreaker` / `mercari/go-circuitbreaker`,不要自己写。

判定标准:外部依赖明确有"不可恢复"故障特征(批量超时、连续 5xx)时上熔断。内部 RPC 普通慢调用上重试 + 限流就够。

### 限流:保护自己也保护下游

入口限流(QPS / 并发数 / 令牌桶)用 `golang.org/x/time/rate`:

```go
limiter := rate.NewLimiter(100, 50) // 100 req/s, burst 50

func handler(w http.ResponseWriter, r *http.Request) {
  if !limiter.Allow() {
    http.Error(w, "rate limited", http.StatusTooManyRequests)
    return
  }
  // ...
}
```

下游依赖限流用 worker pool 或 `errgroup.SetLimit(n)`,见 [concurrency.md](concurrency.md)。

### `singleflight`:相同 key 的并发请求只打一次下游

缓存击穿场景必备:

```go
var sf singleflight.Group

func (s *Service) GetUser(ctx context.Context, id int64) (*User, error) {
  v, err, _ := sf.Do(strconv.FormatInt(id, 10), func() (any, error) {
    return s.repo.FindByID(ctx, id)
  })
  if err != nil { return nil, err }
  return v.(*User), nil
}
```

详见 [concurrency.md](concurrency.md)。

## 分层架构:什么时候用 Clean / Hexagonal / DDD

不是所有项目都需要复杂分层。先按规模选:

| 项目规模 | 推荐架构 |
|---|---|
| 单文件脚本 / CLI 小工具 | 扁平,一个 `main.go` + 几个工具函数 |
| 中型微服务(5~20 个 endpoint) | 简单 3 层:`handler` → `service` → `repo`(`/dao`) |
| 多领域、多团队、长生命周期项目 | Clean Architecture / Hexagonal |
| 复杂业务规则、多 bounded context | DDD + Clean/Hexagonal |

### 简单 3 层

```
cmd/api/main.go
internal/
  handler/   # HTTP / gRPC 解析、路由、参数校验
  service/   # 业务逻辑、跨 repo 编排、事务边界
  repo/      # SQL/ORM、外部 API 调用
  model/     # 共享 struct
```

90% 的中型 Go 后端项目这层就够了。规则:

- handler 不 import repo,只 import service
- service 不 import handler,不 import HTTP 库
- repo 不 import service
- 所有跨层都用接口(消费方定义,见 [structs-interfaces.md#接口定义在消费方](structs-interfaces.md#接口定义在消费方))

### Clean Architecture / Hexagonal

适用:多种 inbound(HTTP + gRPC + Kafka 消费者)、多种 outbound(MySQL + Redis + 第三方 API),且核心业务规则希望和这些"端口"隔离。

核心原则:依赖只能向内指向 domain,domain 不依赖任何外部技术。具体怎么落盘到包结构,有很多变体,**项目内统一一种**就行,不要混。

### DDD

适用:业务复杂度本身就高(订单、库存、定价、合规相互纠缠),需要 ubiquitous language、aggregate、bounded context 来管理复杂度。**轻业务的 CRUD 服务上 DDD 是过度设计**。

### 共通原则,无论哪种架构

- **domain / service 层不 import 框架**(gin / echo / gorm 不出现在业务代码里)
- **fail fast**:边界(handler / RPC 入口)做严格校验,内部信任
- **用类型表达不可表示状态**:`type UserID int64`、`type Money struct { Amount decimal.Decimal; Currency string }`,而不是裸 `int64` / `float64`
- **12-factor**:配置走环境变量、无状态进程、日志写 stdout

## 何时不要用模式

| 模式 | 不要用的场景 |
|---|---|
| Functional options | 参数固定且 ≤ 3 个 |
| Builder | functional options 已经够用 |
| 工厂(Factory) | 单一实现 —— 直接 `New` 就行 |
| 抽象工厂 | Go 几乎从不需要 |
| Singleton | 用包级变量 + sync.Once 实现"只初始化一次",但避免可变全局,见 [guiding-principles.md#避免可变全局变量](guiding-principles.md#避免可变全局变量) |
| 复杂分层 | 小项目,2 个文件就能搞定的事不要分 5 层 |
| 自写熔断/重试 | 用 `gobreaker` / `cenkalti/backoff` |
| 自写连接池 | DB 走 `database/sql`、HTTP 走 stdlib `http.Client`,自带池 |

## 相关章节

- [patterns.md#功能选项](patterns.md#功能选项) —— functional options 完整代码
- [patterns.md#表驱动测试](patterns.md#表驱动测试) —— 测试模式
- [context-propagation.md](context-propagation.md) —— 超时与取消
- [concurrency.md](concurrency.md) —— errgroup、singleflight、worker pool
- [error-handling.md](error-handling.md) —— 重试时的错误判定(`errors.Is(err, context.Canceled)` 等)
- [structs-interfaces.md](structs-interfaces.md) —— 构造器返回 struct、消费方定义接口
- [guiding-principles.md#避免使用-init](guiding-principles.md#避免使用-init) —— 用显式构造器替代 init()
