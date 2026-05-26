# 性能

> 何时查阅:写高频路径代码(循环内、hot path、benchmark 明显偏慢)、容器初始化、字符串/字节转换时。非热点代码不必强求。

性能方面的特定准则只适用于高频场景。

## 目录

- [优先使用 strconv 而不是 fmt](#优先使用-strconv-而不是-fmt)
- [避免字符串到字节的转换](#避免字符串到字节的转换)
- [指定容器容量](#指定容器容量)
- [sync.Pool:复用临时对象](#syncpool复用临时对象)
- [栈逃逸基本判别](#栈逃逸基本判别)
- [GOGC / GOMEMLIMIT 调优](#gogc--gomemlimit-调优)

---

## 优先使用 strconv 而不是 fmt

将原语转换为字符串或从字符串转换时，`strconv`速度比`fmt`快。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
for i := 0; i < b.N; i++ {
  s := fmt.Sprint(rand.Int())
}
```

</td><td>

```go
for i := 0; i < b.N; i++ {
  s := strconv.Itoa(rand.Int())
}
```

</td></tr>
<tr><td>

```plain
BenchmarkFmtSprint-4    143 ns/op    2 allocs/op
```

</td><td>

```plain
BenchmarkStrconv-4    64.2 ns/op    1 allocs/op
```

</td></tr>
</tbody></table>

## 避免字符串到字节的转换

不要反复从固定字符串创建字节 slice。相反，请执行一次转换并捕获结果。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
for i := 0; i < b.N; i++ {
  w.Write([]byte("Hello world"))
}
```

</td><td>

```go
data := []byte("Hello world")
for i := 0; i < b.N; i++ {
  w.Write(data)
}
```

</tr>
<tr><td>

```plain
BenchmarkBad-4   50000000   22.2 ns/op
```

</td><td>

```plain
BenchmarkGood-4  500000000   3.25 ns/op
```

</td></tr>
</tbody></table>

## 指定容器容量

尽可能指定容器容量，以便为容器预先分配内存。这将在添加元素时最小化后续分配（通过复制和调整容器大小）。

### 指定 Map 容量提示

在尽可能的情况下，在使用 `make()` 初始化的时候提供容量信息

```go
make(map[T1]T2, hint)
```

向`make()`提供容量提示会在初始化时尝试调整 map 的大小，这将减少在将元素添加到 map 时为 map 重新分配内存。


注意，与 slices 不同。map 容量提示并不保证完全的、预先的分配，而是用于估计所需的 hashmap bucket 的数量。
因此，在将元素添加到 map 时，甚至在指定 map 容量时，仍可能发生分配。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
m := make(map[string]os.FileInfo)

files, _ := os.ReadDir("./files")
for _, f := range files {
    m[f.Name()] = f
}
```

</td><td>

```go

files, _ := os.ReadDir("./files")

m := make(map[string]os.FileInfo, len(files))
for _, f := range files {
    m[f.Name()] = f
}
```

</td></tr>
<tr><td>

`m` 是在没有大小提示的情况下创建的；在运行时可能会有更多分配。

</td><td>

`m` 是有大小提示创建的；在运行时可能会有更少的分配。

</td></tr>
</tbody></table>

### 指定切片容量


在尽可能的情况下，在使用`make()`初始化切片时提供容量信息，特别是在追加切片时。

```go
make([]T, length, capacity)
```

与 maps 不同，slice capacity 不是一个提示：编译器将为提供给`make()`的 slice 的容量分配足够的内存，
这意味着后续的`append()`操作将导致零分配（直到 slice 的长度与容量匹配，在此之后，任何 append 都可能调整大小以容纳其他元素）。

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
for n := 0; n < b.N; n++ {
  data := make([]int, 0)
  for k := 0; k < size; k++{
    data = append(data, k)
  }
}
```

</td><td>

```go
for n := 0; n < b.N; n++ {
  data := make([]int, 0, size)
  for k := 0; k < size; k++{
    data = append(data, k)
  }
}
```

</td></tr>
<tr><td>

```
BenchmarkBad-4    100000000    2.48s
```

</td><td>

```
BenchmarkGood-4   100000000    0.21s
```

</td></tr>
</tbody></table>

## sync.Pool:复用临时对象

热路径上反复 `new`/丢弃同类对象(`bytes.Buffer`、解码器、临时切片)时,`sync.Pool` 能显著降 GC 压力。**冷路径或小对象不要用** —— Pool 自身有同步开销。

```go
var bufPool = sync.Pool{
  New: func() any { return new(bytes.Buffer) },
}

func format(data Data) string {
  buf := bufPool.Get().(*bytes.Buffer)
  buf.Reset() // 必须 Reset:Get 拿到的可能是上次用过的对象
  defer bufPool.Put(buf)

  // 写入 buf...
  return buf.String()
}
```

要点:

- **必须 `Reset` 再用**,否则会带上次的状态
- **GC 会清空 Pool**,`Get` 不能假定一定有对象 —— 必须有 `New` 兜底
- **Put 进去的对象不能持有 buf 内部 slice 的引用**(否则 Get 复用时数据相互污染)
- **小对象(< ~100 字节)、低频调用不用** —— 锁开销可能比直接 new 还大
- **必须 benchmark 验证有效**,凭感觉用大概率拖慢

完整并发原语(`sync.Once`、`sync.Map`、`errgroup`、`singleflight`)见 [concurrency.md](concurrency.md)。

## 栈逃逸基本判别

Go 编译器决定每个变量分配在栈还是堆。**逃逸到堆 = 多一次 GC 压力**。Hot path 上消除不必要的逃逸能显著提升性能。

### 用 `-gcflags=-m` 看逃逸分析

```bash
go build -gcflags="-m -l" ./pkg
# -m 打印逃逸决策,-l 关闭内联(否则结果难读)
```

输出形如:

```
./foo.go:12:6: moved to heap: u
./foo.go:18:21: ... argument does not escape
./foo.go:25:9: &User{...} escapes to heap
```

### 常见逃逸原因

| 原因 | 修法 |
|---|---|
| 返回局部对象指针 | 改返回值类型(看接口设计需要) |
| 装入 interface(`any`、`error`) | 设计上不可避免;尽量减少接口边界穿越次数 |
| 闭包捕获大对象 | 显式传参替代闭包捕获 |
| `fmt.Sprintf` / `fmt.Println` 等接 `any` | hot path 用 `strconv` / `strings.Builder` 替代 |
| slice/map 容量不确定 | 预分配容量(见 [指定容器容量](#指定容器容量)) |
| 切片 `append` 触发扩容 | 同上,预先 `make([]T, 0, n)` |

### 不要为消除逃逸牺牲可读性

逃逸优化是 hot path 才考虑的事。**先 benchmark 定位瓶颈,再针对性优化**。普通业务代码逃逸到堆完全 OK,Go 的 GC 足够好。

## GOGC / GOMEMLIMIT 调优

两个最常调的运行时参数,**先理解再调,不要照搬**。

### `GOGC`

控制 GC 触发频率:堆比上次 GC 后增长 `GOGC%` 时触发下一次。

| 值 | 含义 | 何时用 |
|---|---|---|
| 100(默认) | 堆翻倍时 GC | 多数场景 |
| 200 | 堆增 2 倍时 GC | 内存富余、想降 GC 频率换吞吐 |
| 50 | 堆增 50% 就 GC | 内存紧张、容器内存小 |
| `off` | 关闭 GC | 短期 batch 任务、明确知道用量上限 |

设置方式:`GOGC=200 ./app`、`debug.SetGCPercent(200)` 或运行时 `runtime/debug` 调。

### `GOMEMLIMIT`(Go 1.19+)

软内存上限。GC 接近这个值时会更激进地触发,**避免容器 OOM**。

```
GOMEMLIMIT=1800MiB ./app
```

容器场景**必设**。值 = 容器 memory limit × 0.8 ~ 0.9(留 buffer 给非堆内存:goroutine 栈、栈外数据)。例如 K8s pod limit 2Gi,设 `GOMEMLIMIT=1800MiB`。

### 调参顺序

1. **先看 pprof 内存分配火焰图**,找到分配大户,从代码层面减少分配(预分配容量、`sync.Pool`、避免不必要的 string/[]byte 转换)
2. **再看 GC 频率**(`GODEBUG=gctrace=1`),如果 GC 时间占 CPU > 5%,说明分配速率高,代码层优化优先
3. **再考虑调 `GOGC`**:容器内存紧张降到 50,内存富余调到 200
4. **`GOMEMLIMIT` 容器场景必设**,避免 OOM

不要在没有 benchmark 数据的情况下盲调。

