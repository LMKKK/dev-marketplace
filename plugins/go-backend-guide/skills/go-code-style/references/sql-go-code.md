# SQL 规范:Go 代码层 + 批量与连接池

> 何时查阅:写 Go 访问 DB 的代码、配置连接池、处理 rows、写 Repository/DAO、排查 N+1 或连接泄漏时。纯 SQL 语义见 [sql-schema.md](sql-schema.md) / [sql-query.md](sql-query.md) / [sql-write-tx.md](sql-write-tx.md)。

## 目录

### 批量操作与连接池

- [批量插入代替循环插入](#批量插入代替循环插入)
- [批量操作必须限制单批数量](#批量操作必须限制单批数量)
- [连接池必须显式配置、基于容量模型、并接监控](#连接池必须显式配置基于容量模型并接监控)

### 代码层规范

- [DB 操作必须绑定带超时的 Context,且沿调用链透传](#db-操作必须绑定带超时的-context且沿调用链透传)
- [手写 sql 必须使用占位符(防注入)](#手写sql必须使用占位符防注入)
- [禁止 N+1 查询](#禁止-n1-查询)
- [rows 必须 defer Close 且检查 rows.Err()](#rows-必须-defer-close-且检查-rowserr)
- [rows.Next() 循环体内禁止耗时操作](#rowsnext-循环体内禁止耗时操作)
- [可空字段必须使用 sql.NullXxx 或指针类型](#可空字段必须使用-sqlnullxxx-或指针类型)
- [sql.ErrNoRows 必须显式处理](#sqlerrnorows-必须显式处理)
- [SQL 执行必须可观测](#sql-执行必须可观测日志必须含-sql--参数--耗时)
- [Repository 层必须隔离 SQL](#repository-层必须隔离-sql禁止在-service-层写-sql)
- [DAO/Repository 层禁止打印错误日志,必须包装后向上抛](#daorepository-层禁止打印错误日志必须包装后向上抛)

---

## 批量插入代替循环插入

循环单条插入会产生 N 次网络往返和 N 次 SQL 解析,性能随数据量线性恶化。应合并为一条 `INSERT ... VALUES (...), (...), ...`。

错误示例:

```go
for _, u := range users {
    db.ExecContext(ctx, "INSERT INTO user(name,age) VALUES(?,?)", u.Name, u.Age)
}
```

正确示例:

```go
placeholders := make([]string, 0, len(users))
args := make([]any, 0, len(users)*2)
for _, u := range users {
    placeholders = append(placeholders, "(?,?)")
    args = append(args, u.Name, u.Age)
}
sql := "INSERT INTO user(name,age) VALUES " + strings.Join(placeholders, ",")
db.ExecContext(ctx, sql, args...)
```

## 批量操作必须限制单批数量

单次过大的批量会撞上 `max_allowed_packet` 上限、锁表时间过长,也会让单次失败代价很高。建议单批控制在 **500 ~ 1000** 行以内,超出需分批。

错误示例:

```go
// 10 万行一次性 insert,极易失败或长时间锁表
sql := "INSERT INTO t(...) VALUES " + strings.Join(allPlaceholders, ",")
db.ExecContext(ctx, sql, allArgs...)
```

正确示例:

```go
const batchSize = 500
for i := 0; i < len(rows); i += batchSize {
    end := i + batchSize
    if end > len(rows) { end = len(rows) }
    if err := insertBatch(ctx, db, rows[i:end]); err != nil {
        return err
    }
}
```

## 连接池必须显式配置、基于容量模型、并接监控

【强制】以下 5 条缺一不可:

1)**必须显式设置池参数**。`database/sql` 默认值极不适合生产:

- `MaxOpenConns = 0` → 无上限,并发高时会瞬间把 DB 打爆
- `MaxIdleConns = 2` → 严重不足,每次突发都在新建/丢弃连接
- 无生命周期控制 → 连接被 LB / MySQL 单方面断开,下次使用报 `invalid connection`

  2)**`MaxOpenConns` 必须基于容量模型,不能拍脑袋**。推荐公式:

```text
MaxOpenConns ≈ DB max_connections × 70% / 服务实例数
```

示例:MySQL `max_connections = 1000`,服务实例 10 个 → `MaxOpenConns ≈ 70`,留 30% 余量给 DBA、运维脚本、其他业务。

3)**`ConnMaxLifetime` 必须小于 DB 的 `wait_timeout`**。否则服务端先关连接,客户端拿到已死的 FD,会报 `broken pipe` / `invalid connection`。MySQL `wait_timeout` 默认 8h,推荐 `ConnMaxLifetime = 30min ~ 1h`。

4)**必须设置 `ConnMaxIdleTime`**(Go 1.15+)。它用来清理"假活跃"的长时间空闲连接(如被中间件/NAT 悄悄切断但 DB 端还没到 `wait_timeout`)。推荐 5 ~ 15 分钟。

5)**`MaxIdleConns` 必须接近 `MaxOpenConns`**,推荐两者相等或 `MaxIdle ≈ MaxOpen × 70% ~ 100%`。差距过大时,突发流量过后连接池会立刻销毁"多出来"的连接,产生大量 `TIME_WAIT`;下一次突发又要重新 TCP 握手 + TLS + auth,放大建连开销、延迟毛刺明显。多余连接交给 `ConnMaxIdleTime` 统一回收即可,不要靠 `MaxIdleConns` 设小来压缩。

6)**连接池指标必须被监控:**必须监控 `db.Stats()`,指标暴露到 Prometheus / 日志,红线要接告警:

| 指标           | 含义           | 红线                                 |
| -------------- | -------------- | ------------------------------------ |
| `InUse`        | 使用中的连接数 | 持续贴近 `MaxOpenConns` → 池即将打爆 |
| `Idle`         | 空闲连接数     | 长期为 0 → `MaxIdleConns` 设小了     |
| `WaitCount`    | 累计等待次数   | **> 0 就说明已排队**,立刻关注        |
| `WaitDuration` | 累计等待时间   | 持续增长 → 池容量不够,需扩容         |

错误示例:

```go
// 1)完全使用默认值,生产必踩坑
db, _ := sql.Open("mysql", dsn)

// 2)拍脑袋数值,不考虑 DB 总连接数和实例数
db.SetMaxOpenConns(1000)   // 10 个实例直接把 DB max_connections 打满

// 3)ConnMaxLifetime 比 wait_timeout 还大,或干脆不设
db.SetConnMaxLifetime(24 * time.Hour)  // MySQL 8h 就会单方面关闭

// 4)没有监控,池打爆时完全"摸黑"
// —— 缺少 db.Stats() 上报
```

正确示例:

```go
db, _ := sql.Open("mysql", dsn)

// 容量模型:MySQL max_connections = 1000, 10 个实例 → 1000 × 0.7 / 10 = 70
db.SetMaxOpenConns(70)
db.SetMaxIdleConns(70)                   // 与 MaxOpen 相等,突发后避免频繁销毁+重建连接
db.SetConnMaxLifetime(30 * time.Minute)  // 小于 MySQL wait_timeout(默认 8h)
db.SetConnMaxIdleTime(10 * time.Minute)  // 清理"假活跃"的长空闲连接

// 池指标上报监控,接告警
go func() {
    for range time.Tick(15 * time.Second) {
        s := db.Stats()
        metrics.Gauge("db.in_use",        float64(s.InUse))
        metrics.Gauge("db.idle",          float64(s.Idle))
        metrics.Gauge("db.wait_count",    float64(s.WaitCount))
        metrics.Gauge("db.wait_duration", s.WaitDuration.Seconds())
    }
}()
```

---

## DB 操作必须绑定带超时的 Context,且沿调用链透传

【强制】访问数据库必须同时满足以下 4 条:

1)**所有 DB 调用必须使用带 Context 的 API**:`QueryContext` / `ExecContext` / ORM 的 `WithContext()`,禁止使用不带 Context 后缀的老接口。

2)**DAO / Repository 层不得自己创建 Context**,必须从上游参数接收,ctx 沿 `HTTP Handler → Service → Repository → DB` 链路完整透传。禁止在 DAO 层出现 `context.Background()` / `context.TODO()`,否则上游 cancel 和 deadline 会被"吞掉",超时控制全部失效。

3)**必须设置 deadline**,而不是仅"可取消"。推荐基线:

| 场景     | 建议超时                      |
| -------- | ----------------------------- |
| 普通查询 | 100 ~ 500 ms                  |
| 写操作   | 200 ms ~ 1 s                  |
| 后台任务 | 根据业务明确设置,绝不可无超时 |

4)**必须 `defer cancel()`**。`WithTimeout` / `WithCancel` 返回的 cancel 若不调用,子 ctx 持有的定时器和 goroutine 不会立即释放,积累多了会泄漏。

错误示例:

```go
// 1)使用不带 Context 的老 API,无法传递 cancel/超时
rows, err := db.Query("SELECT id FROM user WHERE status = ?", 1)

// 2)DAO 层偷偷新建 Background,上游 cancel / deadline 全部失效
func (r *UserRepo) GetUser(id int64) (*User, error) {
    ctx := context.Background()
    return r.queryOne(ctx, id)
}

// 3)WithCancel 没有超时,等同于没有 deadline
ctx, cancel := context.WithCancel(parentCtx)
defer cancel()
db.QueryContext(ctx, "SELECT ...")

// 4)漏写 defer cancel(),泄漏定时器
ctx, _ := context.WithTimeout(parentCtx, 300*time.Millisecond)
db.QueryContext(ctx, "SELECT ...")
```

正确示例:

```go
// service 层设定合适的超时(或沿用上游 deadline),一路透传到 DAO
func (s *UserService) GetUser(ctx context.Context, id int64) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 300*time.Millisecond)
    defer cancel()
    return s.repo.GetUser(ctx, id)
}

// DAO 层只接收 ctx,绝不创建
func (r *UserRepo) GetUser(ctx context.Context, id int64) (*User, error) {
    var u User
    err := r.db.QueryRowContext(ctx,
        "SELECT id, name FROM user WHERE id = ?", id,
    ).Scan(&u.ID, &u.Name)
    return &u, err
}

// ORM 场景:使用 WithContext 绑定 ctx
r.db.WithContext(ctx).Select("id", "name").Where("id = ?", id).First(&u)
```

## 手写sql必须使用占位符(防注入)

错误示例:

```go
sql = fmt.Sprintf("SELECT * FROM user WHERE id = %d", id)
sql = "select xx from user where name = " + name
```

正确示例:

```go
db.Query("SELECT id, name FROM user WHERE id = ?", id)
```

## 禁止 N+1 查询

N+1 查询指:先查出 N 条主记录(1 次 SQL),然后在循环中为每条主记录再查询一次关联数据(N 次 SQL),总共 N+1 次查询。常见于"列表页展示每行关联信息"的场景。

危害:

1)网络往返 N 次,接口延迟随数据量线性放大。

2)DB 连接占用时间变长,连接池更易打满。

3)对 DB 产生无意义的高 QPS,影响其他业务。

解法:**批量 IN 查询** 或 **JOIN 一次查完**。批量 IN 的 id 数量应按 [sql-query.md#in-能避免则避免必要时元素数量--500](sql-query.md) 的约束分批(建议 ≤ 500)。

错误示例:

```go
// 1 次查出订单列表
orders, _ := queryOrders(ctx, db)

// 为每个订单再查一次用户 —— N 次,典型 N+1
for i := range orders {
    var u User
    db.GetContext(ctx, &u,
        "SELECT id, name FROM user WHERE id = ?", orders[i].UserID)
    orders[i].User = u
}
```

正确示例(方案一:批量 IN + 内存拼接):

```go
orders, _ := queryOrders(ctx, db)

// 1. 收集所有 userID 并去重
userIDs := make([]int64, 0, len(orders))
seen := make(map[int64]struct{}, len(orders))
for _, o := range orders {
    if _, ok := seen[o.UserID]; ok { continue }
    seen[o.UserID] = struct{}{}
    userIDs = append(userIDs, o.UserID)
}

// 2. 一次 IN 查完
query, args, _ := sqlx.In(
    "SELECT id, name FROM user WHERE id IN (?)", userIDs)
query = db.Rebind(query)

var users []User
if err := db.SelectContext(ctx, &users, query, args...); err != nil {
    return err
}

// 3. 内存拼接回 orders
userByID := make(map[int64]User, len(users))
for _, u := range users {
    userByID[u.ID] = u
}
for i := range orders {
    orders[i].User = userByID[orders[i].UserID]
}
```

正确示例(方案二:JOIN 一次查完):

```go
// 适合字段较少、结果结构固定的场景
const sqlStr = `
SELECT o.id, o.amount, u.id AS user_id, u.name AS user_name
FROM orders o
JOIN user u ON u.id = o.user_id
WHERE o.status = ?`

var rows []OrderWithUser
db.SelectContext(ctx, &rows, sqlStr, status)
```

## rows 必须 defer Close 且检查 rows.Err()

未关闭的 rows 会占用连接不释放,最终耗尽连接池。`rows.Next()` 返回 false 可能是遍历结束,也可能是遍历中出错,必须用 `rows.Err()` 区分。

错误示例:

```go
rows, _ := db.QueryContext(ctx, "SELECT id,name FROM user WHERE status = ?", 1)
for rows.Next() {
    var u User
    rows.Scan(&u.ID, &u.Name)
    users = append(users, u)
}
// 未 Close,未检查 Err
```

正确示例:

```go
rows, err := db.QueryContext(ctx, "SELECT id,name FROM user WHERE status = ?", 1)
if err != nil { return nil, err }
defer rows.Close()

for rows.Next() {
    var u User
    if err := rows.Scan(&u.ID, &u.Name); err != nil {
        return nil, err
    }
    users = append(users, u)
}
if err := rows.Err(); err != nil {
    return nil, err
}
```

## rows.Next() 循环体内禁止耗时操作

【强制】`rows.Next()` 循环体内不得进行耗时操作:RPC 调用、长 IO、复杂业务计算等。正确做法是**先把所有行 Scan 到切片(或 channel),关闭 `rows` 释放连接,再做后续处理**。

说明:

1)**占用连接**:`rows` 在 `Close()` 前会一直占用这个 DB 连接,循环体内做 RPC/IO 会让连接被长时间持有,**连接池迅速耗尽**。

2)**相互阻塞**:业务高峰期所有请求都卡在 rows 循环里等 RPC,后续请求拿不到连接,表现为"DB 正常但服务报 too many connections / 超时"。

3)**排查陷阱**:这种慢在 DB 端完全看不到(SQL 本身很快),只在应用侧表现为"连接池耗尽"。

错误示例:

```go
rows, err := db.QueryContext(ctx, "SELECT id, user_id FROM orders WHERE status = ?", 1)
if err != nil { return err }
defer rows.Close()

for rows.Next() {
    var o Order
    _ = rows.Scan(&o.ID, &o.UserID)

    // ❌ 在循环体中调 RPC,DB 连接被长时间占用
    user, _ := userClient.GetUser(ctx, o.UserID)
    o.User = user
    orders = append(orders, o)
}
```

正确示例:

```go
// 1)先一次性 Scan 到切片,尽早关闭 rows 释放 DB 连接
rows, err := db.QueryContext(ctx, "SELECT id, user_id FROM orders WHERE status = ?", 1)
if err != nil { return err }

var orders []Order
for rows.Next() {
    var o Order
    if err := rows.Scan(&o.ID, &o.UserID); err != nil {
        rows.Close()
        return err
    }
    orders = append(orders, o)
}
rows.Close()
if err := rows.Err(); err != nil { return err }

// 2)rows 已释放,再做批量 RPC / 业务计算(同时消除 N+1)
userIDs := make([]int64, 0, len(orders))
for _, o := range orders {
    userIDs = append(userIDs, o.UserID)
}
users, _ := userClient.BatchGetUsers(ctx, userIDs)
// ... 内存拼接回 orders
```

## 可空字段必须使用 sql.NullXxx 或指针类型

字段在 DB 中可为 NULL 时,Scan 到普通 `string` / `int` 会返回 `converting NULL to string is unsupported` 之类的错误。

错误示例:

```go
var nickname string
row.Scan(&nickname) // nickname 字段允许 NULL 时会报错
```

正确示例:

```go
var nickname sql.NullString
if err := row.Scan(&nickname); err != nil { return err }
if nickname.Valid {
    fmt.Println(nickname.String)
}

// 或使用指针
var nickname2 *string
row.Scan(&nickname2)
```

## sql.ErrNoRows 必须显式处理

`QueryRow().Scan()` 查无数据时返回 `sql.ErrNoRows`,这通常属于业务语义(未找到),不应当作系统错误向上抛,应转换为业务错误或 nil 值。

错误示例:

```go
var u User
err := db.QueryRowContext(ctx, "SELECT id,name FROM user WHERE id = ?", id).
    Scan(&u.ID, &u.Name)
if err != nil {
    return nil, err  // ErrNoRows 也被当成系统错误返回了
}
```

正确示例:

```go
var u User
err := db.QueryRowContext(ctx, "SELECT id,name FROM user WHERE id = ?", id).
    Scan(&u.ID, &u.Name)
if err != nil {
    if errors.Is(err, sql.ErrNoRows) {
        return nil, ErrUserNotFound   // 业务语义:未找到
    }
    return nil, err                   // 其他才是真正的系统错误
}
return &u, nil
```

## SQL 执行必须可观测,日志必须含 SQL + 参数 + 耗时

【强制】所有 SQL 执行必须有可观测信息,日志(或 trace span)至少包含三要素:

- 实际执行的 SQL 语句
- 绑定的参数值(生产环境对敏感字段脱敏)
- 执行耗时

使用 ORM 的应用尤其要注意:ORM 生成的 SQL 不透明,没有 logger 配合时,线上慢查询、锁等待、数据异常的根因几乎无从定位。

说明:

1)慢 SQL 应超过阈值(如 200ms)单独打 WARN 级别日志,便于接告警。

2)参数日志中的密码、身份证、手机号、token 等敏感字段必须脱敏。

3)有条件应接入 OpenTelemetry,让 SQL span 与业务调用链打通,方便跨服务追踪。

## Repository 层必须隔离 SQL,禁止在 service 层写 SQL

【强制】SQL 只能出现在 Repository / DAO 层,service 层只调用 Repository 提供的方法,不得直接拼写或执行 SQL。

推荐目录结构:

```text
/dao        (或 /repo)
  user_repo.go       -- SQL、ORM 调用全部收敛在这里
  order_repo.go
/service
  user_service.go    -- 业务逻辑,只调用 *_repo 暴露的方法
  order_service.go
```

说明:

1)**可替换性**:DB 层可以从 MySQL 切到 TiDB、或加一层缓存,只需要改 repo,不影响 service。

2)**可测试性**:service 层通过 mock repo 接口即可做单元测试,不必启真实 DB。

3)**SQL 可审计**:所有 SQL 集中在 dao 目录,做 SQL Review、索引评估、性能回归都有明确范围。

4)**防止跨层耦合**:一旦 service 层直接写 SQL,业务逻辑和存储实现会缠在一起,后续重构代价极大。

## DAO/Repository 层禁止打印错误日志,必须包装后向上抛

【强制】DAO/Repository 层遇到 error **不得**调用 `log.Warn` / `log.Error` / `logger.Errorf` 等打印日志,而是用 `fmt.Errorf` 包装原始 error 后 `return` 给上层。日志由 service / handler 统一打印,避免同一错误被多层重复打印,也避免 DAO 层日志缺少业务上下文。

包装格式硬性要求:

- 必须以**当前方法名**开头(便于 grep 错误链时快速定位栈层)
- 必须带上**定位问题所需的关键参数**:`uid` / `did` / 资源 ID / `pageSize` / `offset` / 关键 where 条件等。"关键"指出错时排查会需要的输入,不是把所有参数都堆上去。
- 必须用 `%w` 而非 `%v` 包装,保留 error 链,让上层能用 `errors.Is(err, sql.ErrNoRows)` 等做语义判断
- 上下文文案不加"failed to"前缀(参见 [guiding-principles.md Errors 段](guiding-principles.md#错误包装))

<table>
<thead><tr><th>Bad — DAO 层打日志 + 裸返回 err</th><th>Good — DAO 层包装后向上抛</th></tr></thead>
<tbody>
<tr><td>

```go
// ❌ Bad
func (r *UserRepo) GetByUID(ctx context.Context, uid int64) (*User, error) {
    var u User
    err := r.db.GetContext(ctx, &u,
        "SELECT id, name FROM user WHERE uid = ? AND is_deleted = 0", uid)
    if err != nil {
        // ❌ DAO 里打日志:service 层再打一遍,日志重复;
        //    err 被裸返回,上层只剩字符串可看,丢失错误链
        log.Errorf("query user failed, uid=%d, err=%v", uid, err)
        return nil, err
    }
    return &u, nil
}

// ❌ Bad
func (r *UserRepo) ListByDID(ctx context.Context,
    did string, pageSize, offset int) ([]User, error) {
    rows, err := r.db.QueryContext(ctx, sqlListUser, did, pageSize, offset)
    if err != nil {
        log.Warn("list user err: ", err)  // ❌ 没方法名、没参数、没 %w
        return nil, err                    // ❌ 裸返回,出错只剩 "EOF" 这类无定位信息的串
    }
    ...
}
```

</td><td>

```go
// ✅ Good
func (r *UserRepo) GetByUID(ctx context.Context, uid int64) (*User, error) {
    var u User
    err := r.db.GetContext(ctx, &u,
        "SELECT id, name FROM user WHERE uid = ? AND is_deleted = 0", uid)
    if err != nil {
        // ✅ 方法名 + 关键参数 + %w 保留 error 链;不打日志
        return nil, fmt.Errorf("GetByUID uid=%d: %w", uid, err)
    }
    return &u, nil
}

// ✅ Good
func (r *UserRepo) ListByDID(ctx context.Context,
    did string, pageSize, offset int) ([]User, error) {
    rows, err := r.db.QueryContext(ctx, sqlListUser, did, pageSize, offset)
    if err != nil {
        return nil, fmt.Errorf(
            "ListByDID did=%s pageSize=%d offset=%d: %w",
            did, pageSize, offset, err)
    }
    ...
}
```

</td></tr>
<tr><td>

```plain
# ❌ Bad:每一层各打一条,日志爆炸,且裸返回 err 后只剩字符串
ERROR query user failed, uid=10086, err=sql: no rows in result set
ERROR get user profile failed, uid=10086
ERROR /api/profile 500
```

</td><td>

```plain
# ✅ Good:DAO 只回传错误链,日志在 handler 层一次打印
ERROR /api/profile uid=10086 err="GetProfile uid=10086: GetByUID uid=10086: sql: no rows in result set"
```

</td></tr>
</tbody></table>

例外:

1)**`sql.ErrNoRows` 是否包装由业务语义决定**——若 DAO 层把"未找到"翻译为业务错误(如返回自定义 `ErrUserNotFound`),应直接返回该业务错误,不必再用 `fmt.Errorf` 嵌套包装(否则上层 `errors.Is` 判断会失效;参见 [sql.ErrNoRows 必须显式处理](#sqlerrnorows-必须显式处理))。

2)**慢 SQL / metrics 不算"错误日志"**——SQL 可观测性要求的耗时记录、metrics 上报仍然在 DAO 层做(参见 [SQL 执行必须可观测](#sql-执行必须可观测日志必须含-sql--参数--耗时)),只是不要在 DAO 层把已经准备 return 的 error 再打一遍 ERROR 级日志。

3)**panic / recover 类不可恢复异常**可以在 DAO 边界打日志后再 panic,这种属于框架级保护,不属于本规则约束的"业务 error"。
