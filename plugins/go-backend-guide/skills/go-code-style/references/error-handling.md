# 错误处理进阶

> 何时查阅:用 `errors.Is` / `errors.As` / `errors.Join` 做错误判定与聚合、设计自定义 error 类型、决定 sentinel 错误 vs 行为型错误、用 slog 记录错误时。**包装格式与命名**(`%w`、`Err` 前缀、不加"failed to")在 [guiding-principles.md#errors](guiding-principles.md#errors),本文不重复。

## 目录

- [核心原则](#核心原则)
- [errors.Is:判定错误身份](#errorsis判定错误身份)
- [errors.As:取出错误细节](#errorsas取出错误细节)
- [errors.Join:聚合多个独立错误](#errorsjoin聚合多个独立错误)
- [自定义 error 类型模板](#自定义-error-类型模板)
- [Sentinel 错误 vs 行为型错误](#sentinel-错误-vs-行为型错误)
- [一次处理:log 和 return 二选一](#一次处理log-和-return-二选一)
- [slog 记录错误的字段约定](#slog-记录错误的字段约定)
- [用户面错误 vs 内部错误](#用户面错误-vs-内部错误)
- [低基数错误消息](#低基数错误消息)
- [反模式速查](#反模式速查)

---

## 核心原则

1. **比较错误身份用 `errors.Is`,不用 `==`** —— `==` 不穿透 `%w` 包装链
2. **取出错误细节用 `errors.As`,不用类型断言** —— 同上
3. **聚合多个独立错误用 `errors.Join`(Go 1.20+)** —— 不要拼字符串
4. **错误要么 log 要么 return,不能同时** —— 否则上层日志重复刷屏
5. **错误 message 必须低基数** —— 不要把可变值(uid、path)拼进消息字符串,放结构化字段
6. **跨边界(返回给用户、返回给上游 RPC)前要"翻译"** —— 内部 error 链不能直接暴露
7. **`context.Canceled` / `context.DeadlineExceeded` 用 `errors.Is` 判**,不要看 `err.Error() == "context canceled"`

## errors.Is:判定错误身份

`errors.Is(err, target)` 沿着 `%w` 包装链一路找,有任何一层 `==` target 就返回 true。

```go
var ErrUserNotFound = errors.New("user not found")

// repo 层
func (r *UserRepo) FindByID(ctx context.Context, id int64) (*User, error) {
  row := r.db.QueryRowContext(ctx, "SELECT ...")
  var u User
  if err := row.Scan(...); err != nil {
    if errors.Is(err, sql.ErrNoRows) {
      return nil, ErrUserNotFound
    }
    return nil, fmt.Errorf("FindByID id=%d: %w", id, err)
  }
  return &u, nil
}

// service 层
func (s *Service) Greet(ctx context.Context, id int64) (string, error) {
  u, err := s.repo.FindByID(ctx, id)
  if err != nil {
    if errors.Is(err, ErrUserNotFound) {
      return "Guest", nil // 业务降级
    }
    return "", fmt.Errorf("Greet id=%d: %w", id, err)
  }
  return "Hi " + u.Name, nil
}
```

`errors.Is` 适合判 sentinel(预定义的 `var ErrXxx`)。

`context.Canceled` / `context.DeadlineExceeded` 也是 sentinel,固定写法:

```go
if errors.Is(err, context.Canceled) {
  // 用户取消了,不算异常,通常静默 return
  return nil
}
if errors.Is(err, context.DeadlineExceeded) {
  // 超时,统计/告警
}
```

### 让自定义 error 类型也能被 Is 命中

实现 `Is(target error) bool` 方法可以自定义匹配逻辑:

```go
type ValidationError struct {
  Field string
  Msg   string
}

func (e *ValidationError) Error() string { return e.Field + ": " + e.Msg }

// 让所有 ValidationError 都能被 errors.Is(err, &ValidationError{}) 命中
func (e *ValidationError) Is(target error) bool {
  _, ok := target.(*ValidationError)
  return ok
}
```

## errors.As:取出错误细节

需要从错误链里**取出特定类型**(读字段)时用 `errors.As`。

```go
type NotFoundError struct {
  Resource string
  ID       int64
}

func (e *NotFoundError) Error() string {
  return fmt.Sprintf("%s %d not found", e.Resource, e.ID)
}

// 调用方:取出字段做不同处理
var nfe *NotFoundError
if errors.As(err, &nfe) {
  metrics.NotFoundCounter.WithLabelValues(nfe.Resource).Inc()
  http.Error(w, nfe.Error(), http.StatusNotFound)
  return
}
```

注意:

- target 必须是**指针**(`var nfe *NotFoundError; errors.As(err, &nfe)`),且**指向的类型本身实现 error**
- 命中后 `nfe` 被赋值,可以读字段
- `errors.As` 也穿透 `%w` 链

## errors.Join:聚合多个独立错误

Go 1.20+,把多个错误合成一个:

```go
func ValidateUser(u User) error {
  var errs []error
  if u.Name == "" {
    errs = append(errs, errors.New("name required"))
  }
  if u.Age < 0 {
    errs = append(errs, errors.New("age must be >= 0"))
  }
  if !strings.Contains(u.Email, "@") {
    errs = append(errs, errors.New("invalid email"))
  }
  return errors.Join(errs...) // nil 输入 → nil 输出
}
```

聚合后的错误:

- `Error()` 返回每行一个错误的拼接
- `errors.Is` / `errors.As` **会逐个检查**,只要有任意一个子错误命中就返回 true
- 适合**校验**、**并行任务结果合并**

不适合的场景:错误有依赖关系(后一步因前一步失败而跳过) —— 这种应该返回**第一个**错误,不要 Join。

> 旧代码可能用 `hashicorp/go-multierror` / `uber-go/multierr`,新代码统一用标准库 `errors.Join`。

## 自定义 error 类型模板

什么时候定义自定义 error 类型? **错误需要携带额外字段**(资源 ID、重试时长、底层 cause),并且**调用方需要读这些字段做判断**。

模板:

```go
// 后缀 Error,导出表示是公共 API 一部分
type DBError struct {
  Op    string // 操作名: "FindByID" / "Update"
  Table string
  Args  any
  Err   error // 原始错误,支持 errors.Unwrap
}

func (e *DBError) Error() string {
  return fmt.Sprintf("db %s on %s: %v", e.Op, e.Table, e.Err)
}

// 实现 Unwrap,errors.Is/As 才能穿透
func (e *DBError) Unwrap() error { return e.Err }
```

调用:

```go
return nil, &DBError{Op: "FindByID", Table: "users", Args: id, Err: err}
```

调用方:

```go
var dberr *DBError
if errors.As(err, &dberr) {
  log.Error("db failure", "op", dberr.Op, "table", dberr.Table)
}
if errors.Is(err, sql.ErrNoRows) { // 穿透 Unwrap 命中底层
  return ErrNotFound
}
```

**指针 vs 值类型**: 自定义 error 99% 都用**指针**(`*DBError`)。原因:

- 字段可变,值类型拷贝代价大
- 比较时按地址比,避免误判
- 实现 `Unwrap` 等方法用指针接收器,符合接收器一致性

## Sentinel 错误 vs 行为型错误

| 类型 | 用法 | 适合 |
|---|---|---|
| **Sentinel** `var ErrXxx = errors.New(...)` | `errors.Is(err, ErrXxx)` | 全局唯一的"分类",调用方只需要知道"是不是这个错" |
| **自定义类型** `type XxxError struct{...}` | `errors.As(err, &xerr)` | 错误带数据(资源 id、上下文),调用方需要读字段 |
| **行为型** 实现某个方法 | 类型断言 / `errors.As` 拿出方法 | 跨包错误家族(如 `interface{ Timeout() bool }` / `interface{ Temporary() bool }`) |

行为型示例:

```go
// net 包就是这种风格
type timeoutErr interface { Timeout() bool }

func isTimeout(err error) bool {
  var te timeoutErr
  return errors.As(err, &te) && te.Timeout()
}
```

**优先级建议**:

1. 内部模块间通信:sentinel 最简单,扛得住时优先用
2. 需要带数据(id、原因码、可重试标志):自定义类型
3. 跨包/跨服务标准化:行为型(参考 stdlib `net.Error`)

## 一次处理:log 和 return 二选一

`错误打日志后又 return` 是反模式 —— 上层调用方可能也会打日志,同一个错误在日志里出现 N 次,告警噪音、grep 痛苦。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
u, err := getUser(id)
if err != nil {
  log.Error("get user failed", "id", id, "err", err)
  return nil, err
}
```

</td><td>

```go
u, err := getUser(id)
if err != nil {
  return nil, fmt.Errorf("get user id=%d: %w", id, err)
}
```

</td></tr>
</tbody></table>

**只在最终处理点打日志**:HTTP handler、main / 顶层 RPC handler、消费 goroutine。中间层只 wrap 上抛,不 log。

DAO/Repository 层硬性规则,见 [sql-go-code.md](sql-go-code.md):**禁止打日志,必须 `fmt.Errorf("Method arg=%v: %w", ..., err)` 包装上抛**。

合理的"log 不 return":错误是非关键路径,记录后**不影响主流程**:

```go
if err := metrics.Publish(name, val); err != nil {
  // metrics 失败不能让用户请求失败
  log.Warn("publish metric failed", "name", name, "err", err)
}
```

## slog 记录错误的字段约定

Go 1.21+ 标准库 `log/slog` 是结构化日志的官方推荐。固定字段约定:

```go
import "log/slog"

slog.Error("create order failed",
  "err", err,             // 错误对象本身,固定 key 名 "err"
  "uid", uid,             // 关键业务字段
  "order_id", oid,
  "trace_id", traceID,
)
```

约定:

- **错误对象 key 用 `"err"`**,不要 `"error"` / `"reason"` / `"cause"`,统一才能告警/聚合
- **业务字段用 snake_case**:`user_id`、`order_id`、`trace_id`(便于跨语言/跨服务统一)
- **错误 message 简短描述操作**:"create order failed"、"db query failed",不要把 uid 拼进字符串
- **trace_id 必出现**:从 ctx 里取(见 [context-propagation.md#跨服务传播-trace-id](context-propagation.md#跨服务传播-trace-id))

为什么不能把变量拼进 message? 见下文 [低基数错误消息](#低基数错误消息)。

### slog level 选择

| Level | 何时用 |
|---|---|
| `Debug` | 开发期辅助,生产关闭 |
| `Info` | 关键状态变化(服务启动、配置加载、用户登录) |
| `Warn` | 自动降级了的异常(熔断打开、缓存 miss 重新加载) |
| `Error` | 真正的错误,需要人工关注 |

频繁的可恢复错误(请求 4xx)用 `Info` 级足够,不必 `Error`。

## 用户面错误 vs 内部错误

**绝对不要把内部 error 链原样返回给用户**。两个原因:

1. 暴露实现细节(数据库表名、内部服务名、堆栈)= 安全漏洞
2. 错误链对用户没意义,只会困惑

模板:

```go
// HTTP handler 顶层错误处理
func (h *Handler) GetUser(w http.ResponseWriter, r *http.Request) {
  u, err := h.svc.GetUser(r.Context(), parseID(r))
  if err != nil {
    h.handleErr(w, r, err)
    return
  }
  json.NewEncoder(w).Encode(u)
}

func (h *Handler) handleErr(w http.ResponseWriter, r *http.Request, err error) {
  // 用 trace_id 关联日志和用户响应
  traceID, _ := TraceIDFrom(r.Context())

  // 判分类,翻译成 HTTP 状态 + 用户友好消息
  switch {
  case errors.Is(err, ErrUserNotFound):
    http.Error(w, "user not found", http.StatusNotFound)
  case errors.Is(err, ErrPermissionDenied):
    http.Error(w, "forbidden", http.StatusForbidden)
  case errors.Is(err, context.DeadlineExceeded):
    http.Error(w, "timeout, please retry", http.StatusGatewayTimeout)
  default:
    // 完整错误链记日志,但用户只看到通用消息 + trace_id
    slog.Error("request failed", "err", err, "trace_id", traceID,
      "path", r.URL.Path, "method", r.Method)
    http.Error(w, fmt.Sprintf("internal error (trace_id=%s)", traceID),
      http.StatusInternalServerError)
  }
}
```

## 低基数错误消息

错误聚合工具(Sentry、Datadog Errors、Loki)按 `Error()` 返回的字符串分组。如果 message 里拼了变量(uid、path、line number),每条日志都是新的 group,聚合就废了。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// 每个不同 path 都会被聚合工具当成"新错误",
// 警报和趋势图都会乱
return fmt.Errorf("file %q not found at line %d", path, line)
```

</td><td>

```go
// message 固定,变量进结构化字段
return &FileNotFoundError{Path: path, Line: line}

// 或临时方案:错误 message 固定,日志再带字段
err := errors.New("file not found")
slog.Error("file not found", "err", err, "path", path, "line", line)
```

</td></tr>
</tbody></table>

实践:**错误 message 不超过 5~10 个固定单词**,所有变量数据放:

- 自定义 error 类型的字段
- slog 结构化字段
- `errors.Is` 用的 sentinel

## 反模式速查

| 反模式 | 后果 | 修法 |
|---|---|---|
| `if err == ErrXxx` | 包装链下找不到 | 用 `errors.Is(err, ErrXxx)` |
| `if e, ok := err.(*MyErr); ok` | 包装链下找不到 | 用 `errors.As(err, &e)` |
| `log + return` | 上层重复打日志 | 只 wrap return,顶层统一打 |
| 错误 message 拼变量 | 聚合工具失效 | 变量进字段(自定义类型 / slog) |
| 把内部错误链 `err.Error()` 返给用户 | 信息泄漏 | 顶层翻译,用户只见类别 + trace_id |
| 自定义 error 不实现 `Unwrap` | `errors.Is/As` 穿不透 | 加 `func (e *X) Unwrap() error` |
| 用 `errors.New(fmt.Sprintf(...))` | 没有底层 err 链 | 用 `fmt.Errorf("...: %w", err)` |
| 多个错误拼字符串 | 失去 Is/As 能力 | 用 `errors.Join(errs...)` |
| sentinel 用 `var ErrX = fmt.Errorf("...: %w", base)` | 创建时已包装,sentinel 失去原子性 | sentinel 必须 `errors.New` |
| Wrap 文案"failed to ..." | 多层叠加噪音 | 简短动词 + 关键参数,见 [guiding-principles.md#错误包装](guiding-principles.md#错误包装) |
| panic 表达业务错 | 跨 goroutine 崩 | 返回 error,见 [guiding-principles.md#不要使用-panic](guiding-principles.md#不要使用-panic) |

## 相关章节

- [guiding-principles.md#errors](guiding-principles.md#errors) —— 错误类型选择、`%w` 包装格式、Err/err/Error 命名
- [sql-go-code.md](sql-go-code.md) —— DAO/Repository 层错误包装规则
- [context-propagation.md](context-propagation.md) —— `context.Canceled` / `DeadlineExceeded` 怎么判
- [safety.md#typed-nil-装进-interface-后--nil](safety.md#typed-nil-装进-interface-后--nil) —— 返回 typed nil error 的坑
- [linting.md](linting.md) —— `errcheck` / `errorlint` / `wrapcheck` 等会捕获大部分错误处理问题
