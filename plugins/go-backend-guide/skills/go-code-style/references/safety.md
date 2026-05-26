# 防御性编程(Safety)

> 何时查阅:写涉及 nil 指针/接口/map/channel、slice append 别名、并发读写 map、数值类型转换、defer 在循环中、类型断言的代码时。这里规定"哪些写法运行时一定会 panic 或静默错数据,以及怎么躲开"。

Safety 关注程序员自己制造的 bug(nil panic、溢出、别名、错断言);Security 关注外部攻击者(注入、越权)。本文只管前者。

## 目录

- [核心原则](#核心原则)
- [Nil 安全](#nil-安全)
- [Slice 陷阱](#slice-陷阱)
- [Map 陷阱](#map-陷阱)
- [Channel 陷阱](#channel-陷阱)
- [类型断言:必须用 comma-ok](#类型断言必须用-comma-ok)
- [数值转换与溢出](#数值转换与溢出)
- [浮点比较与除零](#浮点比较与除零)
- [defer 在循环里 = 资源累积](#defer-在循环里--资源累积)
- [零值设计:让 `var x T` 直接可用](#零值设计让-var-x-t-直接可用)
- [防御性拷贝](#防御性拷贝)
- [反模式速查](#反模式速查)

---

## 核心原则

1. **类型断言一律 comma-ok** —— 裸断言一旦类型不对直接 panic,见 [guiding-principles.md#处理断言失败](guiding-principles.md#处理断言失败)
2. **typed nil 装进 interface ≠ nil** —— 这是 Go 最常踩的坑,详见下文
3. **写 nil map 一定 panic** —— 读 nil map 不会;读 nil slice 也不会(但索引会)
4. **`append` 可能复用底层数组** —— 修改一个 slice 可能静默改另一个
5. **并发读写普通 map = 直接 fatal error** —— 不是 panic 而是进程退出,无法 recover
6. **整数转窄类型默默截断** —— `int64` → `int32` 不会报错,会环绕
7. **浮点 == 比较不可靠** —— `0.1+0.2 != 0.3`
8. **`defer` 在 `for` 循环里堆到函数退出才执行** —— 资源会累积
9. **导出函数返回 slice/map 应当返回拷贝** —— 否则调用方能改你的内部状态

## Nil 安全

### typed nil 装进 interface 后 ≠ nil

interface 内部是 `(type, value)` 二元组。一个具体类型的 nil 指针赋值给 interface,得到的是 `(具体类型, nil)`,不是 `(nil, nil)`。比较 `iface == nil` 会得到 `false`。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func newError(failed bool) error {
  var e *MyError
  if failed {
    e = &MyError{Msg: "x"}
  }
  return e // 即使 e 是 nil 指针,返回的 interface 也不 == nil
}

if err := newError(false); err != nil {
  // 永远进这里
  log.Print(err.Error()) // 而且这里会 nil pointer panic
}
```

</td><td>

```go
func newError(failed bool) error {
  if !failed {
    return nil // 直接返回无类型 nil
  }
  return &MyError{Msg: "x"}
}
```

</td></tr>
</tbody></table>

判定原则:**返回 error / interface 类型时,判 nil 后再返回**。不要返回一个"恰好是 nil 的具体指针"。

### nil map / slice / channel 行为速查

| 类型 | 读 | 写 | `len()` | `range` |
|---|---|---|---|---|
| nil map | 返回零值,**不 panic** | **panic** | 0 | 0 次 |
| nil slice | 索引会 **panic**,`s[i]` 越界 | 同读 | 0 | 0 次 |
| nil channel | **永久阻塞** | **永久阻塞** | 0 | 永久阻塞 |

最容易踩的是 nil map 写入和 nil channel 阻塞。

```go
// Bad: 没初始化就写
type Cache struct {
  items map[string]int // 零值是 nil
}
c := Cache{}
c.items["x"] = 1 // panic: assignment to entry in nil map

// Good: 在构造器里初始化,或在写入前 lazy-init
type Cache struct {
  items map[string]int
}

func NewCache() *Cache {
  return &Cache{items: make(map[string]int)}
}

func (c *Cache) Set(k string, v int) {
  if c.items == nil {
    c.items = make(map[string]int)
  }
  c.items[k] = v
}
```

> 更优的做法是设计成"零值可用",见下文 [零值设计](#零值设计让-var-x-t-直接可用)。

## Slice 陷阱

### append 可能与原 slice 共享底层数组

`append` 在容量够用时**复用原数组**,两个 slice 静默共享内存,改一个会改另一个。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
a := make([]int, 3, 5)
b := append(a, 4)
b[0] = 99
// a[0] 也变成 99 了 —— 共享底层数组
```

</td><td>

```go
// 三索引切片表达式:强制隔离容量,避免共享
b := append(a[:len(a):len(a)], 4)
// 或显式拷贝
b := append([]int(nil), a...)
b = append(b, 4)
```

</td></tr>
</tbody></table>

### 子 slice 持有大数组的引用 → 内存无法释放

```go
// Bad: 即使只用了 small 的 10 个元素,GC 也回收不了 huge 的 1M 数据
func first10(huge []byte) []byte {
  return huge[:10]
}

// Good: 显式拷贝,切断对底层大数组的引用
func first10(huge []byte) []byte {
  out := make([]byte, 10)
  copy(out, huge)
  return out
  // 或 Go 1.21+: return slices.Clone(huge[:10])
}
```

什么时候必须切断? **长期持有 + 底层数组很大** 的场景:缓存、长生命周期的字段、跨请求传递。

### range 循环变量在 Go 1.22 之前是复用的

Go 1.22 改了语义,每次迭代变量是独立的。但跨版本兼容代码、并发写法仍然要警惕:

```go
// Go 1.21 及以前:闭包/goroutine 捕获的是同一个 v
for _, v := range items {
  go func() { process(v) }() // 都看到最后一个 v
}

// 兼容写法:在循环内显式 shadow
for _, v := range items {
  v := v
  go func() { process(v) }()
}
```

## Map 陷阱

### 并发读写普通 map = fatal error

普通 map 的并发读写**不会 panic**,会直接 `fatal error: concurrent map read and map write`,**无法 `recover`**,进程立即崩溃。

修法二选一:

| 场景 | 用 |
|---|---|
| 读多写少 | `sync.RWMutex` 包一层 |
| 读写都频繁、key 集合不固定 | `sync.Map` |
| 已知 key 集合不变 | 启动后只读,运行时不写 |

```go
// 读写都加锁
type SafeMap struct {
  mu   sync.RWMutex
  data map[string]int
}

func (m *SafeMap) Get(k string) (int, bool) {
  m.mu.RLock()
  defer m.mu.RUnlock()
  v, ok := m.data[k]
  return v, ok
}

func (m *SafeMap) Set(k string, v int) {
  m.mu.Lock()
  defer m.mu.Unlock()
  m.data[k] = v
}
```

更多并发原语见 [concurrency.md](concurrency.md)。

### map 迭代顺序是随机的

不要依赖迭代顺序写业务逻辑,要排序就显式 sort key。

## Channel 陷阱

### 向已关闭的 channel 发送 = panic

只有发送方应该关闭,且发送方关闭后绝不能再发。多发送方场景用 `sync.Once` 包一下 close。

```go
var once sync.Once
closeCh := func() { once.Do(func() { close(ch) }) }
```

### 从 nil channel 收发 = 永久阻塞

`select` 里写错变量名导致 channel 仍然是 nil 是常见 bug。要么显式 `if ch != nil` 守卫,要么把 `ch = nil` 当成"屏蔽这个 case"的工具(高级技巧,不熟不用)。

更多 channel 规则见 [guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的](guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的) 和 [concurrency.md](concurrency.md)。

## 类型断言:必须用 comma-ok

裸断言失败 panic,生产代码绝不允许。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
s := i.(string) // i 不是 string 时 panic
```

</td><td>

```go
s, ok := i.(string)
if !ok {
  return fmt.Errorf("expected string, got %T", i)
}
```

</td></tr>
</tbody></table>

`forcetypeassert` linter 会捕获裸断言,在 CI 强制开启。

需要分支处理多种类型时用 type switch:

```go
switch v := x.(type) {
case string:
  return v
case int:
  return strconv.Itoa(v)
case fmt.Stringer:
  return v.String()
default:
  return fmt.Sprintf("%v", v)
}
```

## 数值转换与溢出

### 窄类型转换静默环绕

```go
// Bad: 30 亿溢出 int32 = -1.29 亿,无任何提示
var v int64 = 3_000_000_000
i32 := int32(v) // -1294967296

// Good: 转换前先检查
if v > math.MaxInt32 || v < math.MinInt32 {
  return fmt.Errorf("value %d overflows int32", v)
}
i32 := int32(v)
```

外部输入(HTTP/JSON/DB)→ 内部窄类型,**永远先校验范围**。

### 整数除零 panic

```go
func avg(total, n int) (int, error) {
  if n == 0 {
    return 0, errors.New("divide by zero")
  }
  return total / n, nil
}
```

### unsafe / int → uint 的符号转换

`uint32(int32(-1))` = `4294967295`。需要用整数表达"不存在"时,优先用 `(int, bool)` 或 `*int`,不要靠 `-1` / `math.MaxInt` 当哨兵值。

## 浮点比较与除零

### `==` 不可靠

```go
0.1 + 0.2 == 0.3 // false

// Good: 用 epsilon 比较
const eps = 1e-9
math.Abs(a-b) < eps
```

### 浮点除零不 panic,得到 ±Inf 或 NaN

```go
math.IsNaN(0.0 / 0.0) // true
math.IsInf(1.0 / 0.0, 1) // true
```

金额/利率等需要精确十进制的场景,**用 `decimal.Decimal`(shopspring/decimal)或 DB 层 `DECIMAL`**,不要用 float。见 [sql-schema.md](sql-schema.md) 中 DECIMAL 字段规则。

## defer 在循环里 = 资源累积

`defer` 在**函数退出**时执行,不是循环退出。在 for 里 `defer Close()`,所有句柄会堆到函数返回才释放。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func processAll(paths []string) error {
  for _, p := range paths {
    f, err := os.Open(p)
    if err != nil { return err }
    defer f.Close() // 全部堆到 processAll 退出才执行
    process(f)
  }
  return nil
}
```

</td><td>

```go
func processAll(paths []string) error {
  for _, p := range paths {
    if err := processOne(p); err != nil { return err }
  }
  return nil
}

func processOne(p string) error {
  f, err := os.Open(p)
  if err != nil { return err }
  defer f.Close() // 每次 processOne 返回都执行
  return process(f)
}
```

</td></tr>
</tbody></table>

同样的坑:`for ... { ctx, cancel := context.WithTimeout(...); defer cancel() }` —— 见 [context-propagation.md#defer-cancel-必须紧跟其后](context-propagation.md#defer-cancel-必须紧跟其后)。

## 零值设计:让 `var x T` 直接可用

设计 struct 时让零值可用,可以省掉构造器、避免 nil map panic。

| 已经做到零值可用的类型 | 为什么有用 |
|---|---|
| `sync.Mutex` / `sync.RWMutex` | `var mu sync.Mutex` 直接 Lock |
| `bytes.Buffer` | `var buf bytes.Buffer` 直接 Write |
| `strings.Builder` | 同上 |
| `sync.WaitGroup` | `var wg sync.WaitGroup` 直接 Add |
| nil slice | append/range 都安全 |

自己写的 struct 也尽量这样设计:

```go
// Bad: 零值不可用,使用前必须 NewRegistry()
type Registry struct {
  items map[string]Item // nil map,写入 panic
}

// Good: lazy-init 守住零值
type Registry struct {
  mu    sync.Mutex
  items map[string]Item
}

func (r *Registry) Add(name string, item Item) {
  r.mu.Lock()
  defer r.mu.Unlock()
  if r.items == nil {
    r.items = make(map[string]Item)
  }
  r.items[name] = item
}
```

## 防御性拷贝

导出函数若返回 slice / map,**应返回拷贝**,否则调用方能直接改你的内部状态。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
type Config struct {
  Hosts []string
}

func (c *Config) GetHosts() []string {
  return c.Hosts // 调用方 hosts[0] = "evil" 会改 c
}
```

</td><td>

```go
type Config struct {
  hosts []string
}

func (c *Config) Hosts() []string {
  return slices.Clone(c.hosts) // Go 1.21+
}
```

</td></tr>
</tbody></table>

这与 [guiding-principles.md#在边界处拷贝-slices-和-maps](guiding-principles.md#在边界处拷贝-slices-和-maps) 是同一条规则的两面:**入参和返回值都要把外部的引用边界守好**。

什么时候**不需要**拷贝?

- 函数内部的临时 slice/map(没暴露给外部)
- 大对象 + 高频调用 + 已经有调用方约定"不许改"(注释里写清楚,并用 lint 强制)
- 真正只读的全局表(用 `var` 顶层声明)

## 反模式速查

| 反模式 | 后果 | 修法 |
|---|---|---|
| 裸类型断言 `x.(T)` | 类型不对直接 panic | 用 `v, ok := x.(T)` |
| 返回 typed nil 当作 error nil | 调用方 `err != nil` 永远成立 | 判 nil 后返回无类型 `nil` |
| 写 nil map | panic | 构造器初始化 / 方法里 lazy-init |
| 假设 `append` 总是新数组 | slice 别名静默改原数据 | 用三索引 `s[:n:n]` 或显式 clone |
| 子 slice 长期持有大数组 | 内存无法释放 | 显式 `slices.Clone` |
| 多 goroutine 读写普通 map | fatal error,进程退出 | RWMutex 或 sync.Map |
| 向已关闭 channel 发送 | panic | 只发送方关闭,多发送方用 sync.Once |
| nil channel 收发 | 永久阻塞 | 初始化后再使用 |
| `int64` 直接转 `int32` | 静默环绕 | 转前 check `math.MaxInt32` |
| 整数除零 | panic | 除前 check `n == 0` |
| float 用 `==` 比较 | 不可靠 | epsilon 比较;金额用 decimal |
| `for { defer Close() }` | 资源堆到函数返回 | 抽出函数,每次循环作用域结束 defer |
| 导出 struct 直接暴露内部 slice/map | 调用方能改内部 | 字段非导出,返回时 clone |
| 多个 `init()` 顺序假设 | 跨文件顺序按文件名字典序,脆弱 | 显式构造器,见 [guiding-principles.md#避免使用-init](guiding-principles.md#避免使用-init) |
| 零值不可用的 struct | 用户忘记 New 就 panic | 设计成零值可用,或私有 + 强制 New |

## 相关章节

- [guiding-principles.md#处理断言失败](guiding-principles.md#处理断言失败) —— 类型断言原则
- [guiding-principles.md#在边界处拷贝-slices-和-maps](guiding-principles.md#在边界处拷贝-slices-和-maps) —— 入参拷贝
- [concurrency.md](concurrency.md) —— 并发原语选型(map 加锁、原子值)
- [error-handling.md](error-handling.md) —— typed nil 在 error 上下文的具体表现
- [linting.md](linting.md) —— `forcetypeassert` / `nilerr` / `errcheck` 等会捕获大部分 safety 问题的 linter
