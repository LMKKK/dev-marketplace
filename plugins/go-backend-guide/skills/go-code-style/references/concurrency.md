# 并发原语选型

> 何时查阅:写并发代码时纠结用 channel 还是 mutex、需要等多个 goroutine、防缓存击穿、做 worker pool、用 sync.Once / Pool、跑 race 检测时。**goroutine 生命周期管理**(可控停止、不要在 init 里起、WaitGroup 用法)在 [guiding-principles.md#不要一劳永逸地使用-goroutine](guiding-principles.md#不要一劳永逸地使用-goroutine),本文不重复。

## 目录

- [核心原则](#核心原则)
- [选 channel 还是 mutex 还是 atomic](#选-channel-还是-mutex-还是-atomic)
- [WaitGroup vs errgroup](#waitgroup-vs-errgroup)
- [errgroup:带错误传播 + ctx 取消的 WaitGroup](#errgroup带错误传播--ctx-取消的-waitgroup)
- [errgroup.SetLimit:用作 worker pool](#errgroupsetlimit用作-worker-pool)
- [singleflight:防缓存击穿](#singleflight防缓存击穿)
- [sync.Once / OnceFunc / OnceValue](#synconce--oncefunc--oncevalue)
- [sync.Pool:复用临时对象](#syncpool复用临时对象)
- [sync.Cond:罕见,慎用](#synccond罕见慎用)
- [time.After 在循环里 = 内存泄漏](#timeafter-在循环里--内存泄漏)
- [`-race` 检测](#-race-检测)
- [Channel 速查](#channel-速查)
- [并发反模式速查](#并发反模式速查)

---

## 核心原则

1. **每个 goroutine 必须有可预期的退出路径** —— 见 [guiding-principles.md#不要一劳永逸地使用-goroutine](guiding-principles.md#不要一劳永逸地使用-goroutine)
2. **优先 channel 传所有权,mutex 保护就地状态** —— 通过通信共享内存,不通过共享内存通信
3. **多 goroutine 等待 + 错误收集 → `errgroup`,不是 WaitGroup** —— WaitGroup 不收错
4. **限制并发用 `errgroup.SetLimit(n)`** —— 不要手写 worker pool
5. **缓存击穿用 `singleflight`** —— 不要锁整个 map
6. **`-race` 必须在 CI 跑** —— `go test -race ./...`
7. **`sync.Map` 只在读多写少 + key 不固定时用**,普通场景 `RWMutex + map` 更直观
8. **`sync.Pool` 用前必先 `Reset`** —— 否则会带上次的状态

## 选 channel 还是 mutex 还是 atomic

| 场景 | 选 |
|---|---|
| 把数据/任务从一个 goroutine 交给另一个 | channel |
| 协调 goroutine 生命周期(开始/停止/等待) | channel + ctx |
| 保护 struct 几个字段不被并发改写 | `sync.Mutex` 或 `sync.RWMutex` |
| 简单计数器 / 标志位 | `atomic.Int64` / `atomic.Bool` |
| 读多写少的 map,key 不固定 | `sync.Map` |
| 读写都频繁的 map,key 固定 | `RWMutex + map` |
| 缓存"只算一次"的结果 | `sync.Once` 或 `singleflight` |

更详细的 atomic 类型化用法见 [guiding-principles.md#使用-syncatomic-的类型化原子值](guiding-principles.md#使用-syncatomic-的类型化原子值)。

`sync.Map` 看起来很方便但**性能不一定比 RWMutex 好**:它对"key 集合频繁变化、key 几乎只写一次"优化,普通读写场景反而慢。**先用 RWMutex,benchmark 证明慢再换 sync.Map**。

## WaitGroup vs errgroup

| 需求 | 用 |
|---|---|
| 等多个 goroutine 完成,不收错误 | `sync.WaitGroup` |
| 等多个 goroutine + 收第一个错误 | `errgroup.Group` |
| 等多个 + 第一个错误时取消其他 | `errgroup.WithContext` |
| 限制并发数 | `errgroup.SetLimit(n)` |

> 经验:90% 的"起多个 goroutine 等结果"场景,**直接用 errgroup**,不要 WaitGroup。

## errgroup:带错误传播 + ctx 取消的 WaitGroup

```go
import "golang.org/x/sync/errgroup"

func fetchAll(ctx context.Context, ids []int64) ([]*Item, error) {
  g, ctx := errgroup.WithContext(ctx)
  items := make([]*Item, len(ids)) // 索引固定,不需要锁

  for i, id := range ids {
    i, id := i, id // Go 1.22 之前必须 shadow
    g.Go(func() error {
      it, err := fetch(ctx, id)
      if err != nil {
        return fmt.Errorf("fetch id=%d: %w", id, err)
      }
      items[i] = it
      return nil
    })
  }

  if err := g.Wait(); err != nil {
    return nil, err
  }
  return items, nil
}
```

要点:

- `errgroup.WithContext(parent)` 返回一个 ctx,**任何一个 goroutine 返回非 nil error 时这个 ctx 自动 cancel**,其他 goroutine 收到信号能立刻退出
- `g.Wait()` 等所有 goroutine 完成,返回**第一个**错误(其他错误丢弃)
- 写 `items[i]` 索引互不重叠 → 不需要锁。如果是 append 到 slice 必须加锁或用 channel
- Go 1.22+ 不需要 `i, id := i, id` 这一行了

需要收集**所有**错误时,自己用 channel 收 + `errors.Join`:

```go
g, ctx := errgroup.WithContext(ctx)
errCh := make(chan error, len(ids))
for _, id := range ids {
  id := id
  g.Go(func() error {
    if err := fetch(ctx, id); err != nil {
      errCh <- err
    }
    return nil // 不让 errgroup 因为错误取消
  })
}
g.Wait()
close(errCh)
var allErrs []error
for e := range errCh { allErrs = append(allErrs, e) }
return errors.Join(allErrs...)
```

## errgroup.SetLimit:用作 worker pool

需要并发但要限制并发数(防止打爆下游)时:

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(10) // 同时最多 10 个 goroutine 在跑

for _, id := range ids {
  id := id
  g.Go(func() error {
    return process(ctx, id)
  })
}
return g.Wait()
```

`g.Go` 会在 limit 满时阻塞,直到有 slot 空出。这套写法替代 99% 的手写 worker pool 场景。

不要再写这种代码:

```go
// Bad: 手写 worker pool 容易写错(漏关 channel、goroutine 泄漏、错误吞掉)
sem := make(chan struct{}, 10)
for _, id := range ids {
  sem <- struct{}{}
  go func(id int64) {
    defer func() { <-sem }()
    process(id)
  }(id)
}
```

## singleflight:防缓存击穿

多 goroutine 同时打同一个 key,只让第一个真正执行,其他等结果共享:

```go
import "golang.org/x/sync/singleflight"

type UserService struct {
  cache *cache.Cache
  repo  *UserRepo
  sf    singleflight.Group
}

func (s *UserService) GetUser(ctx context.Context, id int64) (*User, error) {
  key := strconv.FormatInt(id, 10)

  // 1. 先查缓存
  if u, ok := s.cache.Get(key); ok {
    return u.(*User), nil
  }

  // 2. 缓存 miss,但同 key 并发时只让一个去查 DB
  v, err, _ := s.sf.Do(key, func() (any, error) {
    u, err := s.repo.FindByID(ctx, id)
    if err != nil { return nil, err }
    s.cache.Set(key, u)
    return u, nil
  })
  if err != nil { return nil, err }
  return v.(*User), nil
}
```

适用场景:

- 缓存击穿(热 key 过期瞬间被打爆)
- 重计算开销大的查询
- 远端 RPC 同请求合并

不适用:写操作(每次都要执行,合并会丢调用)、需要每次返回独立副本时。

## sync.Once / OnceFunc / OnceValue

`sync.Once` 保证某段代码只执行一次,常用于 lazy init:

```go
type DB struct {
  once sync.Once
  conn *sql.DB
  err  error
}

func (d *DB) connect() (*sql.DB, error) {
  d.once.Do(func() {
    d.conn, d.err = sql.Open("postgres", connStr)
  })
  return d.conn, d.err
}
```

Go 1.21+ 简写:

```go
var loadConfig = sync.OnceValue(func() *Config {
  // 第一次调用时执行,结果缓存,后续调用直接返回
  return loadFromFile()
})

cfg := loadConfig() // 只 load 一次
```

`OnceFunc(func())` —— 只跑一次,无返回。
`OnceValue(func() T)` —— 只跑一次,返回 T。
`OnceValues(func() (T, error))` —— 只跑一次,返回 T+error。

包级**只读**全局推荐用 `OnceValue` 替代 `init()` —— 显式可测、按需初始化、和测试隔离。

## sync.Pool:复用临时对象

reduce GC pressure,**热路径上反复创建/丢弃同类对象**时用。典型对象:`bytes.Buffer`、`*bufio.Writer`、解码器。

```go
var bufPool = sync.Pool{
  New: func() any { return new(bytes.Buffer) },
}

func format(data Data) string {
  buf := bufPool.Get().(*bytes.Buffer)
  buf.Reset() // 必须 Reset,Pool 拿到的可能是上次用过的对象
  defer bufPool.Put(buf)

  // 写 buf...
  return buf.String() // 注意:返回的字符串不能引用 buf 内部数据
}
```

要点:

- **必须 Reset**,否则会带上次的内容
- **不能依赖 Pool 一定有对象** —— GC 会清空 Pool,`Get` 不存在时调用 `New`
- **Put 进去的对象不能持有 buf 的内部 slice**,因为 Get 出来后 buf 会被复用
- **小对象/低频路径不用** —— Pool 本身有同步开销,小对象直接 new 反而快
- benchmark 证明有效再用,凭感觉用 sync.Pool 反而拖慢

## sync.Cond:罕见,慎用

99% 的"等条件满足"场景用 channel 就行,Cond 适合**多消费者**等同一个条件、且需要 broadcast 唤醒的场景(队列、连接池内部)。容易死锁,**没有充分理由不要用**。

## time.After 在循环里 = 内存泄漏

`time.After(d)` 创建一个 timer,timer 直到触发才能 GC。**循环里反复调用,timer 累积到内存爆炸**。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
for {
  select {
  case msg := <-ch:
    handle(msg)
  case <-time.After(time.Second):
    return // 每次循环创建一个 timer,触发前都不释放
  }
}
```

</td><td>

```go
t := time.NewTimer(time.Second)
defer t.Stop()
for {
  if !t.Stop() { <-t.C } // 重置前先抽干
  t.Reset(time.Second)

  select {
  case msg := <-ch:
    handle(msg)
  case <-t.C:
    return
  }
}
```

</td></tr>
</tbody></table>

> Go 1.23+ 修了 timer GC 行为,但生产代码兼容旧版本仍按 NewTimer + Reset 写最稳。

需要纯延时(不在循环里)时 `time.After` 仍可用:

```go
select {
case <-ctx.Done():
  return ctx.Err()
case <-time.After(d):
}
```

## `-race` 检测

race 检测器是**最高优先级的 CI 步骤**:

```bash
go test -race ./...
```

要点:

- **CI 必须开**,不开等于裸奔
- 检测到 race 一定要修,不能 `// nolint`
- 本地开发跑长测试时也开,提前发现
- benchmark 不开 race(性能数据会失真)

`-race` 的限制:**只能发现实际跑到的 race**,代码路径没覆盖到的不报。所以需要用单元/集成测试覆盖关键路径。

`goleak`(`go.uber.org/goleak`)在 test 里检查 goroutine 泄漏,补充 race:

```go
func TestMain(m *testing.M) {
  goleak.VerifyTestMain(m)
}
```

## Channel 速查

详细 channel 原则在 [guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的](guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的)。补充:

| 操作 | 行为 |
|---|---|
| 向 nil channel 发送/接收 | **永久阻塞**(常用作"屏蔽 select case") |
| 关闭 nil channel | **panic** |
| 重复 close | **panic** |
| 向已 close 的 channel 发送 | **panic** |
| 从已 close 的 channel 接收 | 立刻拿到零值 + `ok = false` |
| 多个 goroutine 同时 close | **panic**(`sync.Once` 包一下) |

约定:

- **只有 sender 关闭 channel** —— receiver 不关
- **多 sender 时**:用 `sync.Once`,或换设计(close 一个外层 done channel,所有 sender 见到 done 就停 send)
- **明确方向**:函数签名用 `chan<- T`(只发送)/`<-chan T`(只接收),编译期防错用

## 并发反模式速查

| 反模式 | 修法 |
|---|---|
| `go func(){...}()` 没有退出机制 | 加 ctx / done channel |
| WaitGroup 用于收错 | 改 errgroup |
| 手写 worker pool 用 channel + sem | `errgroup.SetLimit(n)` |
| 缓存 miss 全员打 DB | `singleflight.Do` |
| `for { case <-time.After(d): }` | `time.NewTimer` + `Reset` |
| select 缺 `<-ctx.Done()` | 加上,否则 ctx cancel 后 goroutine 不退 |
| 同一类型混用 RWMutex 和 sync.Map | 项目内统一,benchmark 决定 |
| `sync.Pool.Get` 不 Reset | 加 Reset |
| 多 sender 重复 close channel | sender 之间用 done channel,只一处 close,或用 `sync.Once` |
| `wg.Add(1)` 在 goroutine 内部 | Add 必须在 `go` 之前 |
| 锁内做 I/O / 慢操作 | 缩小临界区,锁内只更新内存状态 |
| RWMutex 持 RLock 中升级 Lock | 死锁,放掉 RLock 再拿 Lock |
| `init()` 起 goroutine | 改用 NewWorker + Shutdown,见 [guiding-principles.md#不要在-init-使用-goroutines](guiding-principles.md#不要在-init-使用-goroutines) |
| CI 不跑 `-race` | 必开 |

## 相关章节

- [guiding-principles.md#不要一劳永逸地使用-goroutine](guiding-principles.md#不要一劳永逸地使用-goroutine) —— goroutine 生命周期(必读)
- [guiding-principles.md#使用-syncatomic-的类型化原子值](guiding-principles.md#使用-syncatomic-的类型化原子值) —— atomic 类型化值
- [guiding-principles.md#零值-mutex-是有效的](guiding-principles.md#零值-mutex-是有效的) —— Mutex 怎么用
- [guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的](guiding-principles.md#channel-的-size-要么是-1要么是无缓冲的) —— channel size 选择
- [context-propagation.md](context-propagation.md) —— ctx 怎么贯穿到 goroutine
- [safety.md#map-陷阱](safety.md#map-陷阱) —— 普通 map 并发 fatal error
- [design-patterns.md#优雅停机graceful-shutdown](design-patterns.md#优雅停机graceful-shutdown) —— 进程停机时如何安全地停所有 goroutine
- [linting.md](linting.md) —— `staticcheck` / `govet` 抓的并发问题
