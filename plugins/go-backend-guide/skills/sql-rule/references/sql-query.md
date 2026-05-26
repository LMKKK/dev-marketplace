# SQL 规范:查询与索引优化

> 何时查阅:写 SELECT、WHERE、ORDER BY、JOIN、分页、聚合、判空逻辑时,或做索引设计/慢查询排查时。本文件包含读查询语义规范 + 索引优化。写操作见 [sql-write-tx.md](sql-write-tx.md)。

## 目录

### 查询规范

- [禁止 SELECT *](#禁止-select-)
- [必须要有 WHERE 条件](#必须要有-where-条件)
- [ORDER BY 必须走索引](#order-by-必须走索引)
- [禁止在 WHERE 中对字段做函数操作](#禁止在-where-中对字段做函数操作)
- [避免 OR(容易导致索引失效)](#避免-or容易导致索引失效)
- [IN 能避免则避免,必要时元素数量 ≤ 500](#in-能避免则避免必要时元素数量--500)
- [JOIN 规范](#join-规范)
- [COUNT(*) 是标准行数语法](#count-是标准行数语法不要用-count列-或-count常量-替代)
- [判断 NULL 必须用 IS NULL / IS NOT NULL](#判断-null-必须用-is-null--is-not-null)

### 索引与查询优化

- [联合索引必须遵循最左匹配](#联合索引必须遵循最左匹配)
- [禁止前导模糊查询](#禁止前导模糊查询)
- [深度分页必须使用游标分页](#深度分页必须使用游标分页)
- [低区分度字段禁止单列索引](#低区分度字段禁止单列索引)

---

## 禁止 SELECT \*

【强制】在表查询中,一律不要使用 `*` 作为查询的字段列表,需要哪些字段必须明确写明。即使使用 ORM 也必须指定要查询的字段(部分 ORM 若不指定字段则默认是 `*`)。

说明:

1)增加查询分析器解析成本。

2)增减字段容易与 Struct Field 配置不一致而导致 ORM 映射失败。

3)无用字段增加网络消耗,尤其是 text / blob / json 类型的字段。

4)无法命中覆盖索引,会退化为"二级索引 + 回表",性能显著下降。

错误示例:

```sql
-- 手写 SQL:查出全部列
SELECT * FROM user WHERE id = ?;
```

```go
// 使用 ORM 但未指定字段,默认查全部列
var u User
db.WithContext(ctx).Where("id = ?", id).First(&u)
```

正确示例:

```sql
-- 明确列出需要的字段
SELECT id, name, age FROM user WHERE id = ?;
```

```go
// ORM 显式 Select
var u User
db.WithContext(ctx).
    Select("id", "name", "age").
    Where("id = ?", id).
    First(&u)

// 或手写 SQL + sqlx,字段一览无余
db.GetContext(ctx, &u, "SELECT id, name, age FROM user WHERE id = ?", id)
```

## 必须要有 WHERE 条件

无 WHERE 的 SELECT 会扫描全表,在大表上可能导致查询超时、IO 打满,甚至把 DB 拖垮。即使是"查最新 N 条"的场景,也应通过索引字段 + 条件限定扫描范围,而不是仅靠 LIMIT 兜底。

错误示例:

```sql
-- 无 WHERE:全表扫描
SELECT id, name FROM user;

-- 看似有 LIMIT,实际在无序全表扫描中随机取 N 行,且行为不稳定
SELECT id, name FROM user LIMIT 100;
```

正确示例:

```sql
-- 业务过滤:命中索引
SELECT id, name FROM user WHERE status = ?;

-- 取"最新 N 条":让索引字段同时承担过滤和排序
SELECT id, name FROM user
WHERE created_at >= ?
ORDER BY created_at DESC
LIMIT 100;
```

## ORDER BY 必须走索引

MySQL 执行 ORDER BY 时,若排序字段无法利用索引,会退化为 `filesort`(内存排序,超过 `sort_buffer_size` 时还会落盘排序),大表上非常慢。应让排序字段和 WHERE 字段处于同一个联合索引中,且顺序一致。

错误示例:

```sql
-- 仅有 idx(status),ORDER BY created_at 无索引,触发 filesort
SELECT id, name FROM user
WHERE status = ?
ORDER BY created_at DESC;
```

正确示例:

```sql
-- 建联合索引 idx_status_created_at(status, created_at)
SELECT id, name FROM user
WHERE status = ?
ORDER BY created_at DESC;

-- EXPLAIN 预期:type=ref, Extra=Using index condition,无 Using filesort
```

## 禁止在 WHERE 中对字段做函数操作

对索引列做函数或算术运算会让优化器无法使用索引,必须保持索引列"裸"的形态。解法是把运算移到参数侧,或使用 MySQL 8.0+ 的函数索引 / 生成列。

错误示例:

```sql
-- 索引 idx(created_at) 失效
SELECT id FROM orders WHERE DATE(created_at) = '2026-01-01';

-- 对索引列做算术运算,索引失效
SELECT id FROM orders WHERE amount + 10 > 100;

-- 隐式类型转换本质也是函数调用:phone 是 varchar,传 int 触发 CAST
SELECT id FROM user WHERE phone = 13800000000;
```

正确示例:

```sql
-- 把函数运算转移到参数侧,索引列保持"裸"
SELECT id FROM orders
WHERE created_at >= '2026-01-01 00:00:00'
  AND created_at <  '2026-01-02 00:00:00';

-- 算术移到参数侧
SELECT id FROM orders WHERE amount > 90;

-- 类型匹配,避免隐式转换
SELECT id FROM user WHERE phone = '13800000000';
```

## 避免 OR(容易导致索引失效)

【推荐】避免在 WHERE 中使用 `OR`,用 `IN` 或 `UNION ALL` 替代。

说明:

1)**索引易失效**:`OR` 连接不同字段时,优化器往往直接放弃索引、退化为全表扫描。

2)**同字段 OR 不稳定**:新版 MySQL 能把同字段 OR 优化成 `index_merge`,但在统计信息不准或版本较旧时仍会失效;写成 `IN` 语义明确且稳定。

3)**可读性**:`IN (...)` 比一串 `OR` 更易读,维护时也不容易漏条件。

错误示例:

```sql
-- 同字段 OR,啰嗦且不如 IN 稳定
WHERE status = 1 OR status = 2

-- 不同字段 OR:索引典型失效场景,idx_status 和 idx_user_id 都可能用不上
WHERE status = 1 OR user_id = 100
```

正确示例:

```sql
-- 同字段:用 IN
WHERE status IN (1, 2)

-- 不同字段:用 UNION ALL,让两条件分别走各自索引
SELECT id FROM orders WHERE status  = 1
UNION ALL
SELECT id FROM orders WHERE user_id = 100;
```

## IN 能避免则避免,必要时元素数量 ≤ 500

【推荐】`IN (...)` 操作能避免则避免。若确实需要使用 IN,必须评估集合元素数量,**控制在 500 个以内**;超出时应分批查询或改写为 JOIN 关联临时表。

说明:

1)**优化器退化**:`IN` 元素过多时,MySQL 优化器可能放弃走索引,改为全表扫描;执行计划还可能随元素数量跳变,稳定性变差。

2)**SQL 体积与包大小**:IN 列表过长会让 SQL 本体迅速撑大,撞到 `max_allowed_packet` 边界,也会让 slow log / APM 工具拉不动、可读性崩坏。

3)**参数绑定开销**:驱动需要为每个元素生成占位符并绑定,超大 IN 的解析 + 绑定开销不容忽视。

4)**经常可以消除**:很多 IN 查询是"前端/上游传了一批 id 下来"的结果,改写为业务过滤条件或分页 + 范围查询后,IN 自然消失。

错误示例:

```go
// 1)上游传了 10000 个 id,直接一次性 IN
ids := getFromFrontend()  // len = 10000
query, args, _ := sqlx.In("SELECT id, name FROM user WHERE id IN (?)", ids)
```

```sql
-- 2)本可用条件过滤,却硬写成 IN 枚举
SELECT id FROM orders
WHERE status IN (1, 2, 3, 4);   -- 实际含义就是"未完成订单"
```

正确示例:

```go
// 1)分批,每批 ≤ 500
const batchSize = 500
for i := 0; i < len(ids); i += batchSize {
    end := i + batchSize
    if end > len(ids) { end = len(ids) }
    chunk := ids[i:end]
    query, args, _ := sqlx.In("SELECT id, name FROM user WHERE id IN (?)", chunk)
    query = db.Rebind(query)
    // ... 执行并合并结果
}
```

```sql
-- 2)改写为条件过滤,消除 IN
SELECT id FROM orders WHERE status < 5;
```

## JOIN 规范

多表 JOIN 的三条硬性约束:

1)**JOIN 表数量 ≤ 3**(强约束)。超出的复杂查询应拆为多次查询 + 应用层拼接,或下沉到数据仓库。

2)**关联字段必须走索引**。大表间无索引的 JOIN 会退化为嵌套循环全表扫描,是生产慢查询 / DB 雪崩的头号成因。

3)**必须使用显式 `JOIN ... ON` 语法**,不要用逗号 + WHERE 拼关联,否则容易漏条件变成笛卡尔积。

错误示例:

```sql
-- 1)4 表 JOIN,超出 ≤ 3 约束
SELECT o.id, u.name, p.title, c.name, s.name
FROM orders o
JOIN user u     ON u.id = o.user_id
JOIN product p  ON p.id = o.product_id
JOIN category c ON c.id = p.category_id
JOIN shop s     ON s.id = p.shop_id
WHERE o.status = 1;

-- 2)关联字段 mobile 无索引,嵌套循环全表扫描
SELECT o.id, u.name
FROM orders o JOIN user u ON u.mobile = o.mobile;

-- 3)逗号 + WHERE 拼关联,漏 ON 条件时会产生笛卡尔积
SELECT o.id, u.name FROM orders o, user u WHERE o.status = 1;
```

正确示例:

```sql
-- 表数量 ≤ 3,关联字段走索引(user.id 主键,orders.user_id 建二级索引),显式 JOIN ... ON
SELECT o.id, u.name, p.title
FROM orders o
INNER JOIN user u    ON u.id = o.user_id
INNER JOIN product p ON p.id = o.product_id
WHERE o.status = 1;

-- EXPLAIN 预期:每一步 type ∈ {eq_ref, ref},不应出现 ALL / index
```

## COUNT(\*) 是标准行数语法,不要用 COUNT(列) 或 COUNT(常量) 替代

【强制】不要使用 `COUNT(列名)` 或 `COUNT(常量)`(如 `COUNT(1)`)来替代 `COUNT(*)`

`COUNT(*)` 是 SQL92 定义的标准统计行数语法,跟具体数据库实现无关,也跟字段是否为 NULL 无关。

说明:`COUNT(*)` 会统计所有行(包括值为 NULL 的列),而 `COUNT(列名)` 会跳过此列为 NULL 的行,语义和结果可能不同。

错误示例:

```sql
-- nickname 允许 NULL 时,两句结果不一致
SELECT COUNT(nickname) FROM user;   -- 漏掉 nickname IS NULL 的行
SELECT COUNT(1)        FROM user;   -- 结果虽等价于 COUNT(*),但不是标准语法
SELECT COUNT('x')      FROM user;   -- 同上
```

正确示例:

```sql
-- 统计总行数
SELECT COUNT(*) FROM user;

-- 确实需要"非 NULL 的 nickname 数量"时,才用 COUNT(列名),并在代码/注释中点明语义
SELECT COUNT(nickname) AS non_null_nickname_count FROM user;
```

## 判断 NULL 必须用 IS NULL / IS NOT NULL

【强制】使用 `IS NULL` / `IS NOT NULL`(或 `ISNULL()`)判断 NULL 值,禁止用 `=` / `<>` / `!=` 与 NULL 比较。

说明:NULL 与任何值的直接比较结果都是 NULL,而不是 true / false:

1)`NULL = NULL` 返回 NULL(不是 true)

2)`NULL <> NULL` 返回 NULL(不是 false)

3)`NULL <> 1` 返回 NULL(不是 true)

WHERE 只保留结果为 true 的行,返回 NULL 会被当成 false 过滤掉,导致"明明有 NULL 值却查不到"的隐蔽 bug。

错误示例:

```sql
-- 永远查不出结果
SELECT id FROM user WHERE nickname = NULL;
SELECT id FROM user WHERE nickname <> NULL;
```

```go
// Go 端传 nil 也会被 driver 翻译成 = NULL,同样查不到
db.QueryContext(ctx, "SELECT id FROM user WHERE nickname = ?", nil)
```

正确示例:

```sql
SELECT id FROM user WHERE nickname IS NULL;
SELECT id FROM user WHERE nickname IS NOT NULL;

-- 或使用内置函数
SELECT id FROM user WHERE ISNULL(nickname);
```

---

## 联合索引必须遵循最左匹配

联合索引 `(a, b, c)` 只有 WHERE 条件从 `a` 开始才能命中。缺少最左列或跳过中间列都会导致索引失效或退化。

错误示例(索引 `idx_abc(a,b,c)`):

```sql
-- 未命中:缺少最左列 a
SELECT id, name FROM t WHERE b = 1 AND c = 2;

-- 部分命中:a 命中,c 无法用到索引
SELECT id, name FROM t WHERE a = 1 AND c = 2;
```

正确示例:

```sql
SELECT id, name FROM t WHERE a = 1 AND b = 2 AND c = 3;
SELECT id, name FROM t WHERE a = 1 AND b = 2;
SELECT id, name FROM t WHERE a = 1;
```

## 禁止前导模糊查询

`LIKE '%xxx'` 或 `LIKE '%xxx%'` 无法走 B+ 树索引,会退化为全表扫描。需要全文搜索场景应使用 Elasticsearch 等专门方案。

错误示例:

```sql
SELECT id, name FROM user WHERE name LIKE '%alice%';
```

正确示例:

```sql
-- 前缀匹配可走索引
SELECT id, name FROM user WHERE name LIKE 'alice%';

-- 全文搜索交由 ES/专门搜索引擎
```

## 深度分页必须使用游标分页

`LIMIT offset, size` 当 offset 很大时,DB 仍需扫描 offset + size 行再丢弃前 offset 行,代价与 offset 成正比。百万级 offset 会非常慢。

错误示例:

```sql
-- offset 越大越慢
SELECT id, name FROM t ORDER BY id LIMIT 1000000, 20;
```

正确示例:

```sql
-- 基于上一页末尾 id 的游标分页,复杂度 O(size)
SELECT id, name FROM t WHERE id > ? ORDER BY id LIMIT 20;
```

```go
// Go 侧保留上一页最后一条记录的 id 作为下一页入参
lastID := page[len(page)-1].ID
db.SelectContext(ctx, &next, "SELECT id,name FROM t WHERE id > ? ORDER BY id LIMIT ?", lastID, 20)
```

## 低区分度字段禁止单列索引

【强制】区分度(`cardinality / total_rows`)极低的字段(如性别、状态、是否删除等 2 ~ 5 个枚举值),不得单独建索引。若这些字段参与查询,应与高区分度字段建立**联合索引**,并放在非首列。

说明:

1)**索引基本无效**:2~5 种取值的字段选择性只有 20% ~ 50%,优化器往往直接选择全表扫描,索引形同虚设。

2)**拖慢写入**:每次 INSERT/UPDATE 都要维护索引 B+ 树,低区分度索引只是白白付出写入成本。

3)**正确姿势**:与主要过滤字段(如 `user_id`、`created_at`)组成联合索引,低区分度字段放后缀。

错误示例:

```sql
CREATE TABLE orders (
    id         BIGINT UNSIGNED PRIMARY KEY,
    user_id    BIGINT UNSIGNED  NOT NULL,
    status     TINYINT UNSIGNED NOT NULL,  -- 仅 0/1/2/3 四种状态
    created_at DATETIME         NOT NULL,
    KEY idx_status (status)                -- ❌ 单列低区分度索引
);
```

正确示例:

```sql
CREATE TABLE orders (
    id         BIGINT UNSIGNED PRIMARY KEY,
    user_id    BIGINT UNSIGNED  NOT NULL,
    status     TINYINT UNSIGNED NOT NULL,
    created_at DATETIME         NOT NULL,
    -- 高区分度字段做前缀,status 做后缀
    KEY idx_user_id_status    (user_id, status),
    KEY idx_created_at_status (created_at, status)
);

-- 这两种查询都能命中联合索引
SELECT id FROM orders WHERE user_id = ? AND status = 1;
SELECT id FROM orders WHERE created_at >= ? AND status = 1;
```
