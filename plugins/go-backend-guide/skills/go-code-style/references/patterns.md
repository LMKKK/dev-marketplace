# 编程模式

> 何时查阅:编写测试、设计有多个可选参数的构造函数/公共 API 时。

## 目录

- [表驱动测试](#表驱动测试)
- [测试断言:assert vs require](#测试断言assert-vs-require)
- [子测试与并行](#子测试与并行)
- [Setup / Teardown](#setup--teardown)
- [Fuzzing](#fuzzing)
- [功能选项](#功能选项)

---

## 表驱动测试

当测试逻辑是重复的时候，通过  [subtests] 使用 table 驱动的方式编写 case 代码看上去会更简洁。

[subtests]: https://go.dev/blog/subtests

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// func TestSplitHostPort(t *testing.T)

host, port, err := net.SplitHostPort("192.0.2.0:8000")
require.NoError(t, err)
assert.Equal(t, "192.0.2.0", host)
assert.Equal(t, "8000", port)

host, port, err = net.SplitHostPort("192.0.2.0:http")
require.NoError(t, err)
assert.Equal(t, "192.0.2.0", host)
assert.Equal(t, "http", port)

host, port, err = net.SplitHostPort(":8000")
require.NoError(t, err)
assert.Equal(t, "", host)
assert.Equal(t, "8000", port)

host, port, err = net.SplitHostPort("1:8")
require.NoError(t, err)
assert.Equal(t, "1", host)
assert.Equal(t, "8", port)
```

</td><td>

```go
// func TestSplitHostPort(t *testing.T)

tests := []struct{
  give     string
  wantHost string
  wantPort string
}{
  {
    give:     "192.0.2.0:8000",
    wantHost: "192.0.2.0",
    wantPort: "8000",
  },
  {
    give:     "192.0.2.0:http",
    wantHost: "192.0.2.0",
    wantPort: "http",
  },
  {
    give:     ":8000",
    wantHost: "",
    wantPort: "8000",
  },
  {
    give:     "1:8",
    wantHost: "1",
    wantPort: "8",
  },
}

for _, tt := range tests {
  t.Run(tt.give, func(t *testing.T) {
    host, port, err := net.SplitHostPort(tt.give)
    require.NoError(t, err)
    assert.Equal(t, tt.wantHost, host)
    assert.Equal(t, tt.wantPort, port)
  })
}
```

</td></tr>
</tbody></table>

很明显，使用 test table 的方式在代码逻辑扩展的时候，比如新增 test case，都会显得更加的清晰。

我们遵循这样的约定：将结构体切片称为`tests`。每个测试用例称为`tt`。此外，我们鼓励使用`give`和`want`前缀说明每个测试用例的输入和输出值。

```go
tests := []struct{
  give     string
  wantHost string
  wantPort string
}{
  // ...
}

for _, tt := range tests {
  // ...
}
```

并行测试，比如一些专门的循环（例如，生成 goroutine 或捕获引用作为循环体的一部分的那些循环）
必须注意在循环的范围内显式地分配循环变量，以确保它们保持预期的值。

```go
tests := []struct{
  give string
  // ...
}{
  // ...
}
for _, tt := range tests {
  tt := tt // for t.Parallel
  t.Run(tt.give, func(t *testing.T) {
    t.Parallel()
    // ...
  })
}
```

在上面的例子中，由于下面使用了`t.Parallel()`，我们必须声明一个作用域为循环迭代的`tt`变量。
如果我们不这样做，大多数或所有测试都会收到一个意外的`tt`值，或者一个在运行时发生变化的值。

> Go 1.22+ `for` 循环变量已改为每次迭代独立,可省略 `tt := tt`。但兼容老代码或显式表明意图时仍可保留。

## 测试断言:assert vs require

项目内使用 `github.com/stretchr/testify`。两个包,各有用途:

| 包 | 失败行为 | 何时用 |
|---|---|---|
| `require.*` | **立刻 `t.FailNow()`,后续代码不再执行** | 后续步骤依赖这个断言成立(拿到的 err 必须 nil 才能用返回值) |
| `assert.*` | **记录失败,继续执行** | 互相独立的多个断言,希望一次跑完看到所有失败 |

```go
import (
  "github.com/stretchr/testify/assert"
  "github.com/stretchr/testify/require"
)

func TestCreateUser(t *testing.T) {
  u, err := CreateUser(ctx, input)
  require.NoError(t, err)        // err 不为 nil 后续代码访问 u 会 panic,必须 require
  require.NotNil(t, u)

  assert.Equal(t, "Alice", u.Name) // 这几条相互独立,assert 都跑完
  assert.Equal(t, 30, u.Age)
  assert.True(t, u.Active)
}
```

**经验**:`err != nil` 用 `require.NoError`(后续都依赖);单纯的字段比较用 `assert.Equal`。

不要混用 `t.Fatal` / `t.Error` 自己写,统一 testify。

## 子测试与并行

`t.Run("name", func(t *testing.T){...})` 创建子测试,带来好处:

- 每个 case 独立失败,不会因为前面 case 失败而跳过
- 可以单独跑某个 case:`go test -run TestFoo/case_name`
- 失败信息带子测试名,定位快

并行规则:

```go
func TestParallelGroup(t *testing.T) {
  t.Parallel() // 整组与其他测试并行

  cases := []struct{ name string; ... }{...}
  for _, tc := range cases {
    tc := tc // Go 1.22 之前必须 shadow
    t.Run(tc.name, func(t *testing.T) {
      t.Parallel() // 子测试之间也并行
      // ...
    })
  }
}
```

要点:

- `t.Parallel()` 必须放在测试函数**开头**,不要中段
- 子测试内调用 `t.Parallel()`:同组的子测试会并行跑,但**和外层 parent 的非并行兄弟测试串行**
- 共享资源(DB / 全局变量)的子测试**不要并行**,会数据竞争

## Setup / Teardown

### `t.Cleanup`:推荐方式

`testing.T.Cleanup(fn)`(Go 1.14+)注册测试结束时回调,**比 `defer` 更适合测试**:

- 测试失败时也会执行
- 可以在 helper 里调用,跨函数保持清理逻辑
- 注册顺序的逆序执行(LIFO)

```go
func setupDB(t *testing.T) *sql.DB {
  t.Helper()
  db, err := sql.Open("sqlite3", ":memory:")
  require.NoError(t, err)
  t.Cleanup(func() { db.Close() })
  return db
}

func TestRepo(t *testing.T) {
  db := setupDB(t) // 测试结束自动 close
  // ...
}
```

### `TestMain`:全局 setup

整个测试包共享的 setup(启动测试容器、初始化 fixture)放 `TestMain`:

```go
func TestMain(m *testing.M) {
  // setup
  pool := startPostgresContainer()
  defer pool.Stop()

  code := m.Run()

  os.Exit(code)
}
```

**注意**:`TestMain` 里 `os.Exit` 会跳过 `defer`,要么手动 cleanup,要么把 cleanup 包在 helper 函数里 `defer + os.Exit`。

### 表驱动 + setup

每个 case 自带 setup/teardown:

```go
cases := []struct {
  name  string
  setup func(t *testing.T) *Server
  give  string
  want  string
}{
  {
    name: "with feature flag",
    setup: func(t *testing.T) *Server {
      s := NewServer()
      t.Cleanup(s.Close)
      s.EnableFeatureX()
      return s
    },
    give: "...", want: "...",
  },
}

for _, tc := range cases {
  t.Run(tc.name, func(t *testing.T) {
    s := tc.setup(t)
    got := s.Process(tc.give)
    assert.Equal(t, tc.want, got)
  })
}
```

`t.Helper()` 标记 helper 函数,失败时报告调用者位置而不是 helper 内部行号。所有共用的 setup 函数**都加 `t.Helper()`**。

## Fuzzing

Go 1.18+ 内置 fuzz testing,适合**输入是字节流且解析逻辑复杂**的场景(parser、解码器、URL 处理、SQL 转义)。

```go
func FuzzParseURL(f *testing.F) {
  // 种子语料
  f.Add("https://example.com/path?q=1")
  f.Add("")
  f.Add("not a url")

  f.Fuzz(func(t *testing.T, raw string) {
    u, err := ParseURL(raw)
    if err != nil {
      return // 解析失败 OK,只要不 panic
    }
    // 关键不变量:解析后再 String 应该等价
    if u.String() == "" {
      t.Errorf("non-empty url %q produced empty String()", raw)
    }
  })
}
```

跑:

```bash
go test -fuzz=FuzzParseURL -fuzztime=30s ./pkg
```

要点:

- 函数命名 `FuzzXxx`
- 种子用 `f.Add(...)` 加几个**典型输入**(包括边界 case:空、超长、特殊字符)
- fuzz body 关注**不变量**(不 panic、解析-序列化往返一致、长度上限),不是具体值比对
- 发现的 crash case 自动写入 `testdata/fuzz/<name>/`,后续作为单元测试自动跑
- CI 不要长时间跑 fuzz(几十 GB 语料库),开发期或定期 nightly 跑

## 功能选项

功能选项是一种模式，您可以在其中声明一个不透明 Option 类型，该类型在某些内部结构中记录信息。您接受这些选项的可变编号，并根据内部结构上的选项记录的全部信息采取行动。

将此模式用于您需要扩展的构造函数和其他公共 API 中的可选参数，尤其是在这些功能上已经具有三个或更多参数的情况下。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// package db

func Open(
  addr string,
  cache bool,
  logger *zap.Logger
) (*Connection, error) {
  // ...
}
```

</td><td>

```go
// package db

type Option interface {
  // ...
}

func WithCache(c bool) Option {
  // ...
}

func WithLogger(log *zap.Logger) Option {
  // ...
}

// Open creates a connection.
func Open(
  addr string,
  opts ...Option,
) (*Connection, error) {
  // ...
}
```

</td></tr>
<tr><td>

必须始终提供缓存和记录器参数，即使用户希望使用默认值。

```go
db.Open(addr, db.DefaultCache, zap.NewNop())
db.Open(addr, db.DefaultCache, log)
db.Open(addr, false /* cache */, zap.NewNop())
db.Open(addr, false /* cache */, log)
```

</td><td>

只有在需要时才提供选项。

```go
db.Open(addr)
db.Open(addr, db.WithLogger(log))
db.Open(addr, db.WithCache(false))
db.Open(
  addr,
  db.WithCache(false),
  db.WithLogger(log),
)
```

</td></tr>
</tbody></table>

我们建议实现此模式的方法是使用一个 `Option` 接口，该接口保存一个未导出的方法，在一个未导出的 `options` 结构上记录选项。

```go
type options struct {
  cache  bool
  logger *zap.Logger
}

type Option interface {
  apply(*options)
}

type cacheOption bool

func (c cacheOption) apply(opts *options) {
  opts.cache = bool(c)
}

func WithCache(c bool) Option {
  return cacheOption(c)
}

type loggerOption struct {
  Log *zap.Logger
}

func (l loggerOption) apply(opts *options) {
  opts.logger = l.Log
}

func WithLogger(log *zap.Logger) Option {
  return loggerOption{Log: log}
}

// Open creates a connection.
func Open(
  addr string,
  opts ...Option,
) (*Connection, error) {
  options := options{
    cache:  defaultCache,
    logger: zap.NewNop(),
  }

  for _, o := range opts {
    o.apply(&options)
  }

  // ...
}
```

注意：还有一种使用闭包实现这个模式的方法，但是我们相信上面的模式为作者提供了更多的灵活性，并且更容易对用户进行调试和测试。特别是，我们的这种方式允许在测试和模拟中比较选项，这在闭包实现中几乎是不可能的。此外，它还允许选项实现其他接口，包括 `fmt.Stringer`，允许用户读取选项的字符串表示形式。

还可以参考下面资料：

- [Self-referential functions and the design of options]
- [Functional options for friendly APIs]

  [Self-referential functions and the design of options]: https://commandcenter.blogspot.com/2014/01/self-referential-functions-and-design.html
  [Functional options for friendly APIs]: https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis
