# SQL 规范:写操作与事务

> 何时查阅:写 INSERT / UPDATE / DELETE、开事务、回滚兜底、评估锁范围时。读相关见 [sql-query.md](sql-query.md);批量写入 / 连接池 / Go 代码层见 [sql-go-code.md](sql-go-code.md)。

## 目录

### 写操作规范

- [UPDATE/DELETE 必须带 WHERE 条件](#updatedelete-必须带-where-条件)
- [UPDATE 必须走索引](#update-必须走索引)

### 事务规范

- [事务保持短小,禁止大事务](#事务保持短小禁止大事务)
- [事务内禁止 RPC/HTTP 等外部调用](#事务内禁止-rpchttp-等外部调用)
- [事务必须有 defer rollback 兜底](#事务必须有-defer-rollback-兜底)

---

## UPDATE/DELETE 必须带 WHERE 条件

漏写 WHERE 会导致全表更新/删除,这是生产环境最典型的"删库"事故。除了 WHERE 之外,还应配合:

1)MySQL 侧开启 `sql_safe_updates = ON`,禁止无 WHERE 或无 LIMIT 的 UPDATE/DELETE。

2)代码层对关键过滤字段做非空/非零值校验,避免在字符串拼接中被空值绕过。

错误示例:

```sql
-- 漏写 WHERE:全表 status 置 0
UPDATE user SET status = 0;

-- 同理,DELETE 全表
DELETE FROM user;
```

```go
// Go 端拼接条件:cond 为空字符串时,会退化成无 WHERE 的 UPDATE
db.ExecContext(ctx, "UPDATE user SET status = 0 "+cond)
```

正确示例:

```sql
-- WHERE 必须走索引字段(参考"UPDATE 必须走索引")
UPDATE user SET status = 0 WHERE id = ?;

DELETE FROM user WHERE id = ? AND created_at < ?;
```

```go
// Go 端:关键过滤字段必须校验 + 占位符
if id == 0 {
    return errors.New("id required")
}
db.ExecContext(ctx, "UPDATE user SET status = ? WHERE id = ?", 0, id)
```

## UPDATE 必须走索引

UPDATE 的 WHERE 若不走索引,InnoDB 会沿扫描路径对所有行加锁(行锁 + 间隙锁,极端情况接近表锁),造成并发写请求被整排阻塞;即便扫描本身很快,锁冲突也会把 QPS 打垮。选择条件字段时应追求**高选择性 + 命中索引**。

错误示例:

```sql
-- nickname 无索引:只更新 1 行,但锁扫描路径上的大量行
UPDATE user SET status = 0 WHERE nickname = ?;

-- status 是低基数枚举,索引选择性极差,锁范围接近全表
UPDATE user SET last_login_ip = ? WHERE status = ?;
```

正确示例:

```sql
-- 用主键/唯一索引定位,行锁最小化
UPDATE user SET status = 0 WHERE id = ?;

-- 低选择性条件需追加高选择性字段(如主键)缩小锁范围
UPDATE user SET last_login_ip = ?
WHERE id = ? AND status = ?;
```

上线前务必用 `EXPLAIN UPDATE ...` 或慢日志验证命中情况(MySQL 8.0+ 支持直接 EXPLAIN UPDATE)。

---

## 事务保持短小,禁止大事务

大事务会长时间持锁,阻塞其他写操作,增加死锁概率,并产生大量 undo log / binlog。事务应尽量只包含 DB 操作,查询准备和业务计算应放到事务之外。

错误示例:

```go
tx, _ := db.BeginTx(ctx, nil)
users, _ := queryAllUsers(tx)        // 大量查询在事务内
for _, u := range users {
    result := heavyCompute(u)         // 业务计算在事务内
    tx.ExecContext(ctx, "update ...", result)
}
tx.Commit()
```

正确示例:

```go
users, _ := queryAllUsers(ctx, db)    // 查询放事务外
updates := make([]Update, 0, len(users))
for _, u := range users {
    updates = append(updates, heavyCompute(u)) // 计算放事务外
}

tx, _ := db.BeginTx(ctx, nil)
for _, u := range updates {
    tx.ExecContext(ctx, "update ...", u)
}
tx.Commit()
```

## 事务内禁止 RPC/HTTP 等外部调用

外部调用耗时不可控,且可能 hang 住,会把事务时长从毫秒拉到秒级甚至更高,严重放大锁持有时间。

错误示例:

```go
tx, _ := db.BeginTx(ctx, nil)
tx.ExecContext(ctx, "update order set status=? where id=?", "paid", id)
resp, _ := httpClient.Post(notifyURL, ...)   // 禁止:事务内调外部
tx.ExecContext(ctx, "insert into notify_log ...", resp)
tx.Commit()
```

正确示例:

```go
// 先调用外部服务拿到结果
resp, err := httpClient.Post(notifyURL, ...)
if err != nil { return err }

// 再开启事务,只做 DB 操作
tx, _ := db.BeginTx(ctx, nil)
tx.ExecContext(ctx, "update order set status=? where id=?", "paid", id)
tx.ExecContext(ctx, "insert into notify_log ...", resp)
tx.Commit()
```

## 事务必须有 defer rollback 兜底

Go 中 panic 或提前 return 时极易忘记回滚,应统一用 defer 模式保证无论何种路径都能正确结束事务。

错误示例:

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil { return err }
if err := doStep1(tx); err != nil {
    return err   // 忘记 rollback,事务悬挂直到超时
}
if err := doStep2(tx); err != nil {
    return err   // 同上
}
return tx.Commit()
```

正确示例:

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil { return err }
defer func() {
    if err != nil {
        _ = tx.Rollback()
    }
}()

if err = doStep1(tx); err != nil { return err }
if err = doStep2(tx); err != nil { return err }
err = tx.Commit()
return err
```
