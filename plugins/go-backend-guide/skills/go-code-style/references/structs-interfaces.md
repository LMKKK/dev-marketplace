# 结构体与接口设计

> 何时查阅:设计新类型、定义/实现 interface、决定指针 vs 值接收器、考虑要不要嵌入(embed)、写 struct field tag、用 type assertion 探测可选能力时。这里规定"接口该多大、谁来定义、什么时候返回 struct vs interface、什么时候用嵌入"。

## 目录

- [核心原则](#核心原则)
- [Interface 设计](#interface-设计)
- [Accept Interfaces, Return Structs](#accept-interfaces-return-structs)
- [不要过早抽接口](#不要过早抽接口)
- [指针接收器 vs 值接收器](#指针接收器-vs-值接收器)
- [结构体嵌入 vs 字段](#结构体嵌入-vs-字段)
- [编译期接口检查](#编译期接口检查)
- [类型断言的两种用法:强制与探测](#类型断言的两种用法强制与探测)
- [字段标签(struct tag)](#字段标签struct-tag)
- [noCopy:禁止拷贝的 struct](#nocopy禁止拷贝的-struct)
- [用泛型替代 `any`](#用泛型替代-any)
- [反模式速查](#反模式速查)

---

## 核心原则

1. **接口越小越通用** —— 1~3 个方法,组合大接口
2. **接口定义在消费方,不是实现方** —— 用接口的人决定契约
3. **返回 struct,接受 interface** —— 构造器返回具体类型,函数参数用接口
4. **不要过早抽接口** —— 单一实现先用具体类型,出现第二个实现或测试需求再抽
5. **接收器选择:含锁/大结构/需要修改 → 指针;基础类型/纯读 → 值** —— 同一类型所有方法保持一致
6. **嵌入是组合,不是继承** —— 嵌入泄漏内部 API,谨慎使用,公共类型尤其慎用
7. **每个新类型加一行编译期接口检查** —— `var _ Iface = (*T)(nil)`
8. **能用泛型就别用 `any`** —— `any` 只用在 JSON / reflection 等真正不知道类型的边界

## Interface 设计

### 接口要小

> "The bigger the interface, the weaker the abstraction." —— Go Proverb

接口方法数控制在 1~3 个。需要更大契约时**组合小接口**:

```go
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type Closer interface { Close() error }

// 组合,而不是写一个有三个方法的大接口
type ReadWriteCloser interface {
  Reader
  Writer
  Closer
}
```

接口命名:单方法接口用 `<动词>er`(`Reader` / `Writer` / `Stringer`)。多方法接口用业务名词。

### 接口定义在消费方

错的做法:实现方所在的包定义接口,消费方 import 实现方包只为拿接口。这样消费方反而依赖了实现细节。

正确做法:**消费方定义自己需要什么**,实现方暴露具体 struct。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// package email —— 实现方
type Sender interface {
  Send(to, body string) error
}

type Client struct{...}
func (c *Client) Send(to, body string) error {...}

// package notification —— 消费方
import "email"
type Service struct {
  sender email.Sender // 反向依赖
}
```

</td><td>

```go
// package email —— 实现方,只导出具体类型
type Client struct{...}
func (c *Client) Send(to, body string) error {...}

// package notification —— 消费方定义自己需要的契约
type Sender interface {
  Send(to, body string) error
}

type Service struct {
  sender Sender // 不 import email,可以注入任何 Sender
}
```

</td></tr>
</tbody></table>

好处:

- 消费方测试时可以 mock,不依赖具体实现
- 实现方可以演化(加新方法、改内部),不会无意中扩大消费方契约
- 没有循环依赖风险

## Accept Interfaces, Return Structs

构造器**返回具体类型**,函数参数**用接口**。

```go
// Good
func NewService(store UserStore) *Service { ... }

// Bad —— 构造器返回接口
func NewService(store UserStore) ServiceInterface { ... }
```

为什么返回 struct?

- 调用方拿到完整 API,需要时还能赋给接口变量
- 接口隐藏了具体类型,nil 判断、类型断言、反射都更复杂
- 演化时加新方法不会破坏调用方(接口加方法是 break change)

例外:工厂模式根据参数返回不同实现时(如 `NewStorage(driver string)` 可能返回 Redis / Memcached),返回接口是合理的。

## 不要过早抽接口

> "Don't design with interfaces, discover them."

一个具体类型只有一个实现,不要预先抽接口。直接用 struct 暴露方法就行。**等到第二个实现出现、或者测试需要 mock 才抽接口**。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
// 单实现,一开始就抽接口
type UserRepository interface {
  FindByID(ctx context.Context, id int64) (*User, error)
}

type userRepository struct { db *sql.DB }
func (r *userRepository) FindByID(...) (*User, error) {...}

func NewUserRepository(db *sql.DB) UserRepository {
  return &userRepository{db: db}
}
```

</td><td>

```go
// 直接具体类型,需要时再抽
type UserRepository struct { db *sql.DB }

func NewUserRepository(db *sql.DB) *UserRepository {
  return &UserRepository{db: db}
}

func (r *UserRepository) FindByID(...) (*User, error) {...}

// 当 service 需要 mock 时,在 service 包内定义需要的小接口:
// package userservice
// type userFinder interface { FindByID(ctx, id) (*User, error) }
```

</td></tr>
</tbody></table>

## 指针接收器 vs 值接收器

### 选择规则

| 用指针接收器 `(s *S)` | 用值接收器 `(s S)` |
|---|---|
| 方法要修改字段 | 方法只读 |
| struct 含 `sync.Mutex` 或类似不可拷贝字段 | 类型是基础类型(int、string)或小 struct |
| struct 较大(>~64 字节)避免拷贝 | 类型本身就是引用语义(map / chan / func) |
| 需要 nil 接收器作为有效值(罕见) | 拷贝语义更安全/更清晰 |

### 一致性

**同一类型的所有方法保持同种接收器**。混用会导致接口实现满足规则不直观、`go vet` 报警。

```go
// Bad: 混用
func (s S) Read() string { ... }  // 值
func (s *S) Write(...) { ... }    // 指针

// Good: 全部指针
func (s *S) Read() string { ... }
func (s *S) Write(...) { ... }
```

### 接收器与接口实现

- 值接收器方法:值和指针都能调用,值和指针都能满足接口
- 指针接收器方法:**只有指针能调用**,只有指针能满足接口

```go
type F interface { f() }
type T struct{}
func (t *T) f() {} // 指针接收器

var i F
i = &T{} // OK
i = T{}  // 编译错误:T 没有实现 F,只有 *T 实现了
```

## 结构体嵌入 vs 字段

### 嵌入 = 隐式委托方法

嵌入的内部类型,其方法和字段被"提升"到外部类型,可以直接访问:

```go
type Server struct {
  *slog.Logger // 嵌入指针
  addr string
}

s := &Server{Logger: slog.Default(), addr: ":8080"}
s.Info("starting", "addr", s.addr) // Info 提升自 *slog.Logger
```

但嵌入的代价:

- 外部 API 隐式包含内部所有导出方法
- 内部类型升级删方法 = 破坏外部契约
- 替换嵌入类型 = 破坏外部契约
- 未来重构外部类型时,这些"白送"的方法成了束缚

### 何时嵌入,何时用命名字段

| 场景 | 用嵌入 | 用命名字段 |
|---|---|---|
| 想暴露内部所有方法,外部"是一个"增强版内部 | ✓ | |
| 只想用内部部分方法,外部"持有"一个内部对象 | | ✓ |
| 在公共类型上 | 谨慎 —— 内部 API 全成公共 API | ✓(默认) |
| Mutex / WaitGroup | 见 [guiding-principles.md#零值-mutex-是有效的](guiding-principles.md#零值-mutex-是有效的) | ✓(必须) |
| 内部类型变化频繁 | | ✓ |

```go
// 嵌入合适:Server 就是要全套 http.Handler 行为
type Server struct {
  http.Handler
  addr string
}

// 命名字段合适:Server 只需用 store 但不暴露其方法
type Server struct {
  store *DataStore
  addr  string
}
```

### 嵌入冲突

嵌入两个有同名方法的类型,外部访问会**编译报错**(歧义)。需要外部显式定义方法消歧义。

更深入的规则见 [guiding-principles.md#避免在公共结构中嵌入类型](guiding-principles.md#避免在公共结构中嵌入类型) 和 [conventions.md#结构体中的嵌入](conventions.md#结构体中的嵌入)。

## 编译期接口检查

每个声称实现某接口的类型,在文件里加一行:

```go
var _ http.Handler = (*Server)(nil)
```

零运行成本。当 `Server` 不再满足 `http.Handler`(漏方法、签名变了)时**编译失败**,而不是运行时某个调用点 panic。

放在类型声明附近:

```go
type Server struct { ... }

var _ http.Handler = (*Server)(nil)

func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) { ... }
```

非指针类型用 `var _ Iface = T{}`(空 struct)或 `var _ Iface = (T)(nil)`(对 nil-able 类型)。

## 类型断言的两种用法:强制与探测

### 强制断言:必须是这个类型,不是就出错

```go
v, ok := x.(MyType)
if !ok {
  return fmt.Errorf("expected MyType, got %T", x)
}
// 用 v
```

详见 [safety.md#类型断言必须用-comma-ok](safety.md#类型断言必须用-comma-ok)。

### 探测断言:可选能力扩展

stdlib 大量使用这种模式 —— 接受最小接口,运行时探测是否还实现了额外能力:

```go
// http.ResponseWriter 是基础接口
// 但如果它还实现了 http.Flusher,就调用 Flush
func writeAndFlush(w http.ResponseWriter, data []byte) error {
  if _, err := w.Write(data); err != nil {
    return err
  }
  if f, ok := w.(http.Flusher); ok {
    f.Flush()
  }
  return nil
}
```

这种模式让你既能接受最小接口(扩大调用面),又能在能力允许时利用更多功能,而不需要在主接口里加可选方法。

## 字段标签(struct tag)

任何用于序列化(JSON/YAML/XML/SQL/protobuf)的导出字段,**必须**带对应 tag,见 [guiding-principles.md#在序列化结构中使用字段标记](guiding-principles.md#在序列化结构中使用字段标记)。

补充常用 directive:

| 写法 | 含义 |
|---|---|
| `json:"name"` | JSON 字段名 |
| `json:"name,omitempty"` | 零值时省略 |
| `json:"-"` | 永远不输出/不接受 |
| `json:",string"` | 数字/布尔编码为字符串(适配 JS bigint 精度问题) |
| `db:"column"` | sqlx 等库的列映射 |
| `validate:"required,email"` | go-playground/validator 校验规则 |
| `gorm:"column:xxx;index"` | gorm 列映射与索引 |

DB 字段建议同时给 `json` 和 `db`(或 gorm tag)。敏感字段 `json:"-"` 屏蔽,避免接口意外泄漏:

```go
type User struct {
  ID       int64  `json:"id"        db:"id"`
  Name     string `json:"name"      db:"name"`
  Password string `json:"-"         db:"password"`     // 永远不输出
  Email    string `json:"email,omitempty" db:"email"`
}
```

## noCopy:禁止拷贝的 struct

含 `sync.Mutex` / `sync.WaitGroup` / 内部指针 / channel 的 struct **拷贝后行为错乱**。stdlib 通过 `noCopy` 哨兵字段 + `go vet` 检查阻止意外拷贝:

```go
// noCopy 实现了 sync.Locker 接口的形状,但什么都不做
// go vet 会用它检测 "lock copied" 错误
type noCopy struct{}

func (*noCopy) Lock()   {}
func (*noCopy) Unlock() {}

type ConnPool struct {
  noCopy noCopy
  mu     sync.Mutex
  conns  []*Conn
}
```

之后 `func process(p ConnPool)`(值传递)会被 `go vet` 报警。

写法约定:含锁的 struct **永远只用指针传**:

```go
// Good
func process(p *ConnPool) { ... }

// Bad —— go vet 会报
func process(p ConnPool) { ... }
```

## 用泛型替代 `any`

Go 1.18+,**类型集合已知时一律用泛型**,不要 `any`/`interface{}`。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
func Contains(slice []any, target any) bool {
  for _, v := range slice {
    if v == target { return true }
  }
  return false
}
// 编译期不检查 slice 元素类型与 target 是否一致
```

</td><td>

```go
func Contains[T comparable](slice []T, target T) bool {
  for _, v := range slice {
    if v == target { return true }
  }
  return false
}
```

</td></tr>
</tbody></table>

`any` 仅用在:JSON 解码到未知结构、reflection、真正异质的容器(罕见)。

## 反模式速查

| 反模式 | 修法 |
|---|---|
| 5+ 方法的大接口 | 拆成 1~3 方法的小接口,需要时组合 |
| 在实现方包定义接口 | 接口挪到消费方包 |
| 构造器返回接口 | 返回具体 struct;调用方愿意可以再赋给 interface 变量 |
| 单实现就抽接口 | 先具体类型,出现第二实现/mock 需要再抽 |
| 同类型混用值/指针接收器 | 全部统一为指针(默认)或全部值 |
| 在公共类型嵌入第三方类型 | 改用命名字段 + 显式 delegate |
| 缺少 `var _ Iface = (*T)(nil)` | 加一行,失败时编译期暴露 |
| 裸类型断言 `x.(T)` | 用 `v, ok := x.(T)` |
| 序列化 struct 缺 tag | 所有导出字段都加 `json:"..."` 等 |
| 含 Mutex 的 struct 值传递 | 改成指针,加 `noCopy` 哨兵 + go vet |
| `func F(slice []any)` | 改成 `func F[T any](slice []T)` |
| `ToString()` 自创方法名 | 用 stdlib 标准 `String()`(`fmt.Stringer`) |
| 用嵌入只为"少写几个 delegate 方法" | 改成命名字段 + 手写 delegate |

## 相关章节

- [guiding-principles.md#指向-interface-的指针](guiding-principles.md#指向-interface-的指针) —— 永远不传 `*Interface`
- [guiding-principles.md#interface-合理性验证](guiding-principles.md#interface-合理性验证) —— 编译期接口检查的基础规则
- [guiding-principles.md#接收器-receiver-与接口](guiding-principles.md#接收器-receiver-与接口) —— 接收器与接口实现关系
- [guiding-principles.md#避免在公共结构中嵌入类型](guiding-principles.md#避免在公共结构中嵌入类型) —— 嵌入的代价
- [conventions.md#结构体中的嵌入](conventions.md#结构体中的嵌入) —— 嵌入的格式约定
- [safety.md](safety.md) —— typed nil 在 interface 上下文的陷阱、零值设计
- [design-patterns.md](design-patterns.md) —— 构造器(functional options)、工厂等模式
