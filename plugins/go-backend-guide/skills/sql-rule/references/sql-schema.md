# SQL 规范:DB 设计

> 何时查阅:设计新表、增删字段、建索引、选字段类型、选字符集、做软删除方案时。本文件只讲 DDL 层面的"怎么设计表"。查询、写入、事务见 [sql-query.md](sql-query.md) / [sql-write-tx.md](sql-write-tx.md) / [sql-go-code.md](sql-go-code.md)。

## 总原则

简单 CRUD 用 ORM,复杂查询必须手写 SQL。

## 目录

- [禁止使用外键与级联](#禁止使用外键与级联)
- [禁止使用存储过程](#禁止使用存储过程)
- [表名、字段名必须使用小写字母或数字](#表名字段名必须使用小写字母或数字)
- [表名不使用复数名词](#表名不使用复数名词)
- [禁用 SQL 保留字](#禁用-sql-保留字)
- [布尔字段必须用 is_xxx 命名,类型为 unsigned tinyint](#布尔字段必须用-is_xxx-命名类型为-unsigned-tinyint)
- [索引命名必须使用统一前缀](#索引命名必须使用统一前缀)
- [小数类型必须使用 DECIMAL,禁止 FLOAT/DOUBLE](#小数类型必须使用-decimal禁止-floatdouble)
- [长度几乎固定的字符串必须用 CHAR](#长度几乎固定的字符串必须用-char)
- [VARCHAR 长度分级:> 1000 审视,> 5000 强制拆表](#varchar-长度分级-1000-审视-5000-强制拆表)
- [必须使用 InnoDB 存储引擎](#必须使用-innodb-存储引擎)
- [字符集必须使用 utf8mb4,显式指定 COLLATE](#字符集必须使用-utf8mb4显式指定-collate)
- [字段必须 NOT NULL 并给出 DEFAULT](#字段必须-not-null-并给出-default)
- [JSON 字段使用必须克制](#json-字段使用必须克制)
- [核心业务必须逻辑删除,唯一键必须包含 is_deleted](#核心业务必须逻辑删除唯一键必须包含-is_deleted)

---

## 禁止使用外键与级联

【强制】数据库层不得声明外键(FOREIGN KEY)和级联(ON UPDATE/DELETE CASCADE),所有外键语义必须在应用层维护。

说明:

1)外键和级联适用于单机低并发,不适合分布式 / 高并发集群。

2)级联更新是强阻塞,一次主表改动可能触发从表大量级联更新,在同一事务内串行执行,极易引发"更新风暴"。

3)外键在每次 insert/update 时都会做存在性校验,显著降低写入吞吐。

4)分库分表 / 多租户场景下外键基本无法维护。

错误示例:

```sql
CREATE TABLE score (
    id         BIGINT PRIMARY KEY,
    student_id BIGINT NOT NULL,
    score      INT,
    -- 禁止:DB 层外键 + 级联
    FOREIGN KEY (student_id) REFERENCES student(id)
        ON UPDATE CASCADE ON DELETE CASCADE
);
```

正确示例:

```sql
-- 只保留字段和索引,不声明外键
CREATE TABLE score (
    id         BIGINT PRIMARY KEY,
    student_id BIGINT NOT NULL,
    score      INT,
    KEY idx_student_id (student_id)
);
```

```go
// 外键语义由应用层显式维护
tx, _ := db.BeginTx(ctx, nil)
tx.ExecContext(ctx, "DELETE FROM score   WHERE student_id = ?", sid)
tx.ExecContext(ctx, "DELETE FROM student WHERE id = ?",         sid)
tx.Commit()
```

## 禁止使用存储过程

【强制】业务逻辑必须在应用层实现,不得使用存储过程(Stored Procedure)。

说明:

1)**难以调试**:没有主流的断点调试器,日志、单测、版本控制都很弱。

2)**不可移植**:MySQL / PostgreSQL / Oracle 的存储过程语法差异很大,迁移成本极高。

3)**难以扩展运维**:水平扩展、读写分离、分库分表场景下存储过程基本不可用。

4)**破坏分层**:业务逻辑散落到 DB 中,违反"DB 做存储、应用做逻辑"的原则。

错误示例:

```sql
-- 把转账逻辑写进 DB
DELIMITER $$
CREATE PROCEDURE transfer(IN from_id BIGINT, IN to_id BIGINT, IN amount DECIMAL(18,2))
BEGIN
    UPDATE account SET balance = balance - amount WHERE id = from_id;
    UPDATE account SET balance = balance + amount WHERE id = to_id;
END$$
DELIMITER ;
```

正确示例:

```go
// 业务逻辑在 Go 层实现,DB 只执行最基础的 UPDATE
func Transfer(ctx context.Context, db *sql.DB, fromID, toID int64, amount decimal.Decimal) (err error) {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil { return err }
    defer func() {
        if err != nil { _ = tx.Rollback() }
    }()

    if _, err = tx.ExecContext(ctx,
        "UPDATE account SET balance = balance - ? WHERE id = ?", amount, fromID); err != nil {
        return err
    }
    if _, err = tx.ExecContext(ctx,
        "UPDATE account SET balance = balance + ? WHERE id = ?", amount, toID); err != nil {
        return err
    }
    return tx.Commit()
}
```

## 表名、字段名必须使用小写字母或数字

【强制】表名、字段名必须使用小写字母或数字,禁止大写字母,禁止以数字开头,禁止两个下划线中间只有数字。

说明:MySQL 在 Windows 下不区分大小写,在 Linux 下默认区分大小写,混用大小写会导致跨平台移植问题。字段名一旦上线修改代价极大(无法预发布验证),命名应一次到位。

错误示例:

```sql
CREATE TABLE AliyunAdmin (...);                         -- 大写
ALTER TABLE config ADD COLUMN rdcConfig VARCHAR(64);    -- 驼峰
ALTER TABLE node   ADD COLUMN level_3_name VARCHAR(64); -- 下划线间仅数字
CREATE TABLE 2024_orders (...);                         -- 数字开头
```

正确示例:

```sql
CREATE TABLE aliyun_admin (...);
ALTER TABLE config ADD COLUMN rdc_config VARCHAR(64);
ALTER TABLE node   ADD COLUMN level3_name VARCHAR(64);
CREATE TABLE orders_2024 (...);
```

## 表名不使用复数名词

【强制】表名应仅表示实体内容,不表示实体数量;对应的 Go Struct 名称也使用单数。

错误示例:

```sql
CREATE TABLE articles  (...);
CREATE TABLE products  (...);
CREATE TABLE customers (...);
```

正确示例:

```sql
CREATE TABLE article  (...);
CREATE TABLE product  (...);
CREATE TABLE customer (...);
```

```go
// 对应 Struct 也是单数形式
type Article  struct { /* ... */ }
type Product  struct { /* ... */ }
type Customer struct { /* ... */ }
```

## 禁用 SQL 保留字

【强制】表名和字段名不得使用 MySQL 保留字,如 `desc`、`range`、`match`、`delayed`、`order`、`group`、`key`、`user` 等。完整列表见 MySQL 官方保留字文档。

说明:使用保留字会让每次引用都必须加反引号,容易漏写导致语法错误;跨数据库迁移时还可能和其他 DB 的保留字集合冲突。

错误示例:

```sql
-- desc 是保留字
CREATE TABLE goods (
    id   BIGINT PRIMARY KEY,
    desc VARCHAR(255)
);

SELECT id, desc FROM goods;   -- 语法错误,必须写成 `desc`
```

正确示例:

```sql
CREATE TABLE goods (
    id          BIGINT PRIMARY KEY,
    description VARCHAR(255)
);

SELECT id, description FROM goods;
```

## 布尔字段必须用 is_xxx 命名,类型为 unsigned tinyint

【强制】表达"是/否"概念的字段,必须使用 `is_xxx` 的命名,数据类型为 `TINYINT UNSIGNED`(1 表示是,0 表示否)。任何非负数字段都必须加 `UNSIGNED`。

说明:**必须在 Struct Tag 中显式指定 `db`(或对应 ORM)的列名**,不要依赖 ORM 的字段名自动转换 —— 不同 ORM / 版本对同一字段可能映射到 `is_deleted` 也可能是 `deleted`,**歧义即 bug**。

错误示例:

```sql
CREATE TABLE article (
    id      BIGINT UNSIGNED PRIMARY KEY,
    deleted TINYINT,            -- 语义不清,列名缺 is_ 前缀,且未加 UNSIGNED
    top     BOOLEAN               -- MySQL 无真 BOOLEAN,实际是 TINYINT(1),且未遵循 is_ 前缀
);
```

```go
// 1)Tag 里 db 列名与规范不一致(缺 is_)
type Article struct {
    ID        int64 `db:"id"`
    IsDeleted bool  `db:"deleted"`
}

// 2)没写 Struct Tag,依赖 ORM 按字段名自动转换,映射结果不确定
type Article struct {
    ID        int64
    IsDeleted bool    // 不同 ORM / 版本可能映射到 is_deleted 或 deleted
}
```

正确示例:

```sql
CREATE TABLE article (
    id         BIGINT UNSIGNED PRIMARY KEY,
    is_deleted TINYINT UNSIGNED NOT NULL DEFAULT 0,  -- 1 = 已删除
    is_top     TINYINT UNSIGNED NOT NULL DEFAULT 0
);
```

```go
// 关键是 tag 里的 db 列名与 DB 对齐;Struct 字段名 Deleted 或 IsDeleted 都不影响规则
type Article struct {
    ID        int64 `db:"id"`
    IsDeleted bool  `db:"is_deleted"`
    IsTop     bool  `db:"is_top"`
}
```

## 索引命名必须使用统一前缀

【强制】索引命名规则:

- 主键索引:`pk_字段名`(PRIMARY KEY)
- 唯一索引:`uk_字段名`(UNIQUE KEY)
- 普通索引:`idx_字段名`(KEY / INDEX)

前缀含义:`pk` = primary key,`uk` = unique key,`idx` = index。

说明:统一前缀可一眼看出索引类型,便于运维、慢查询排查和 SQL Review。联合索引使用 `idx_a_b_c` 的形式,按字段顺序拼接。

错误示例:

```sql
CREATE TABLE article (
    id         BIGINT UNSIGNED PRIMARY KEY,
    slug       VARCHAR(128),
    author_id  BIGINT UNSIGNED,
    created_at DATETIME,
    UNIQUE KEY article_slug (slug),                    -- 无前缀
    KEY        author_created (author_id, created_at)  -- 无前缀
);
```

正确示例:

```sql
CREATE TABLE article (
    id         BIGINT UNSIGNED PRIMARY KEY,           -- PK 由 MySQL 命名为 PRIMARY
    slug       VARCHAR(128),
    author_id  BIGINT UNSIGNED,
    created_at DATETIME,
    UNIQUE KEY uk_slug (slug),
    KEY        idx_author_id_created_at (author_id, created_at)
);
```

## 小数类型必须使用 DECIMAL,禁止 FLOAT/DOUBLE

【强制】存储小数必须使用 `DECIMAL(M, D)`,禁止使用 `FLOAT` 或 `DOUBLE`。

说明:`FLOAT` / `DOUBLE` 采用二进制浮点表示,对十进制小数存在精度损失,累加或等值比较可能得到错误结果(如 `0.1 + 0.2 != 0.3`)。金额、比率、税率等场景必须用 `DECIMAL`。如果数据范围超过 `DECIMAL` 上限(精度 65 位),应拆成整数部分和小数部分分开存储。

错误示例:

```sql
CREATE TABLE payment (
    id     BIGINT UNSIGNED PRIMARY KEY,
    amount DOUBLE              -- 金额用 DOUBLE,存在精度损失
);
```

```go
// Go 端用 float64 做金额比较,结果不确定
if payment.Amount == expected { /* 可能 false */ }
```

正确示例:

```sql
CREATE TABLE payment (
    id     BIGINT UNSIGNED PRIMARY KEY,
    amount DECIMAL(18, 2) NOT NULL   -- 16 位整数 + 2 位小数
);
```

```go
// Go 端使用 github.com/shopspring/decimal,精度无损
type Payment struct {
    ID     int64           `db:"id"`
    Amount decimal.Decimal `db:"amount"`
}
```

## 长度几乎固定的字符串必须用 CHAR

【强制】如果存储的字符串长度几乎相等,必须使用 `CHAR(N)` 定长类型。

说明:`CHAR` 定长存储,不记录长度信息,访问效率高于 `VARCHAR`,且不会因扩容产生行迁移。典型场景:手机号、身份证号、国家码、MD5 / SHA 哈希、UUID。

错误示例:

```sql
CREATE TABLE user (
    id    BIGINT UNSIGNED PRIMARY KEY,
    phone VARCHAR(20),       -- 手机号固定 11 位
    md5   VARCHAR(32)         -- MD5 固定 32 位
);
```

正确��例:

```sql
CREATE TABLE user (
    id    BIGINT UNSIGNED PRIMARY KEY,
    phone CHAR(11) NOT NULL,
    md5   CHAR(32) NOT NULL
);
```

## VARCHAR 长度分级:> 1000 审视,> 5000 强制拆表

【强制】`VARCHAR` 长度遵循分级管控:

- **长度 > 1000**:必须审视业务是否真需要这么长,常见于需求没卡边界导致字段设宽。
- **长度 > 5000**:强制改用 `TEXT`,并独立一张表,用主键与主表 1:1 关联。

说明:

1)MySQL **单行长度硬限 65535 字节**(InnoDB 还要更严,每行约 8KB 主行,超出会溢出到 off-page)。如果一张表有 10 个 `VARCHAR(5000)` + utf8mb4(最多 4 字节/字符),单行最大 10 × 5000 × 4 = 200000 字节 **远超 65535,直接建表失败**。

2)过长的 `VARCHAR` 会让主表单行变重,影响全表扫描速度、索引页命中率、buffer pool 利用率。

3)大文本拆到独立表,主表保持紧凑,常查字段更容易常驻内存。

错误示例:

```sql
-- 1)单行总长度严重超限,建表直接失败
CREATE TABLE form (
    id  BIGINT UNSIGNED PRIMARY KEY,
    f1  VARCHAR(5000), f2 VARCHAR(5000), f3 VARCHAR(5000), f4 VARCHAR(5000), f5 VARCHAR(5000),
    f6  VARCHAR(5000), f7 VARCHAR(5000), f8 VARCHAR(5000), f9 VARCHAR(5000), f10 VARCHAR(5000)
) DEFAULT CHARSET = utf8mb4;   -- Row size too large

-- 2)单字段超过 5000,应拆表
CREATE TABLE article (
    id      BIGINT UNSIGNED PRIMARY KEY,
    title   VARCHAR(256),
    content VARCHAR(20000)      -- 远超 5000,拖累主表
);
```

正确示例:

```sql
-- 主表字段短小紧凑
CREATE TABLE article (
    id         BIGINT UNSIGNED PRIMARY KEY,
    title      VARCHAR(256)    NOT NULL,
    author_id  BIGINT UNSIGNED NOT NULL,
    created_at DATETIME        NOT NULL,
    KEY idx_author_id (author_id)
);

-- 大文本独立表,主键与主表 1:1 关联
CREATE TABLE article_content (
    article_id BIGINT UNSIGNED PRIMARY KEY,
    content    TEXT NOT NULL
);
```

## 必须使用 InnoDB 存储引擎

【强制】所有表必须使用 `InnoDB` 存储引擎,禁止 `MyISAM` / `MEMORY` / `ARCHIVE`。

说明:

1)**事务支持**:InnoDB 支持 ACID 事务,MyISAM 不支持,无事务的表在业务一致性上没有底线。

2)**行锁 vs 表锁**:InnoDB 行锁粒度细,MyISAM 表锁会严重阻塞并发。

3)**崩溃恢复**:InnoDB 有 redo log,崩溃后数据不丢;MyISAM 一崩数据损坏需 `REPAIR TABLE`。

MySQL 8.0 默认就是 InnoDB,但旧环境迁移、dump/import 脚本、DDL 模板务必显式声明,避免意外使用其他引擎。

错误示例:

```sql
-- 未显式声明引擎(旧 MySQL 可能默认 MyISAM),或显式使用 MyISAM
CREATE TABLE log (
    id  BIGINT PRIMARY KEY,
    msg TEXT
) ENGINE = MyISAM;
```

正确示例:

```sql
CREATE TABLE log (
    id  BIGINT UNSIGNED PRIMARY KEY,
    msg TEXT
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

## 字符集必须使用 utf8mb4,显式指定 COLLATE

【强制】表和字段的字符集必须使用 `utf8mb4`,**禁止使用 MySQL 的 `utf8`**(MySQL 的 `utf8` 实际是 `utf8mb3`,最多 3 字节,不支持 Emoji 和部分生僻汉字)。COLLATE 应显式指定:MySQL 8.0+ 推荐 `utf8mb4_0900_ai_ci`,旧版本用 `utf8mb4_general_ci`。

说明:

1)**完整 Unicode 支持**:Emoji 😀、部分 CJK 扩展汉字需要 4 字节编码,`utf8mb3` 存不进去。

2)**索引长度按 4 字节算**:`utf8mb4` 下 `VARCHAR(255)` 最坏情况占 255 × 4 = 1020 字节,建索引时要留意 `innodb_large_prefix`。

3)**显式 COLLATE**:不同排序规则影响 `=` / `LIKE` / `ORDER BY` 的结果,默认值会随 MySQL 版本变化,显式指定可避免迁移"惊喜"。

错误示例:

```sql
CREATE TABLE user (
    id       BIGINT UNSIGNED PRIMARY KEY,
    nickname VARCHAR(64)
) ENGINE = InnoDB DEFAULT CHARSET = utf8;   -- utf8 = utf8mb3,Emoji 存不进去

-- 插入含 Emoji 的昵称会报 Incorrect string value
INSERT INTO user(id, nickname) VALUES (1, '小明😀');
```

正确示例:

```sql
CREATE TABLE user (
    id       BIGINT UNSIGNED PRIMARY KEY,
    nickname VARCHAR(64) NOT NULL DEFAULT ''
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4
  COLLATE         = utf8mb4_0900_ai_ci;
```

## 字段必须 NOT NULL 并给出 DEFAULT

【强制】除确有业务语义需要区分"无值"和"空值"外,所有字段一律声明 `NOT NULL` 并给出合适的 `DEFAULT`。

说明:

1)**简化查询**:NULL 参与 `COUNT` / `WHERE NOT IN` / 算术运算的结果都是陷阱(参见 [sql-query.md#countstar-是标准行数语法不要用-count列-或-count常量-替代](sql-query.md) 和 [sql-query.md#判断-null-必须用-is-null--is-not-null](sql-query.md))。

2)**索引与统计友好**:NULL 会使索引统计、空间计算变复杂,过多 NULL 列影响优化器选择。

3)**简化 Go 代码**:NOT NULL 字段直接 Scan 到 `string` / `int` 即可,可空字段需要 `sql.NullString` / `*string`,处理繁琐(参见 [sql-go-code.md#可空字段必须使用-sqlnullxxx-或指针类型](sql-go-code.md))。

推荐默认值:字符串 `''`、整数 `0`、时间 `CURRENT_TIMESTAMP` 或 `'1970-01-01 00:00:00'`、布尔 `0`。

错误示例:

```sql
CREATE TABLE user (
    id         BIGINT UNSIGNED PRIMARY KEY,
    nickname   VARCHAR(64),     -- 允许 NULL
    age        INT,              -- 允许 NULL
    created_at DATETIME          -- 允许 NULL
);
```

正确示例:

```sql
CREATE TABLE user (
    id         BIGINT UNSIGNED PRIMARY KEY,
    nickname   VARCHAR(64) NOT NULL DEFAULT '',
    age        INT         NOT NULL DEFAULT 0,
    created_at DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

```go
// 字段非空时 Go 端直接用基础类型 Scan,不需要 sql.NullString / 指针
type User struct {
    ID        int64     `db:"id"`
    Nickname  string    `db:"nickname"`
    Age       int       `db:"age"`
    CreatedAt time.Time `db:"created_at"`
}
```

## JSON 字段使用必须克制

【建议】JSON 字段适合**低频的扩展字段**,但必须遵守两条上限:

1)**单个 JSON 字段存储数据量 ≤ 2KB**,超过应抽出独立字段或独立表。

2)**禁止对 JSON 内部字段做频繁 WHERE 过滤**。如果某个内部字段需要频繁查询,应改为单独的列,或建立**虚拟生成列 + 二级索引**(MySQL 8.0+)。

说明:JSON 方便业务扩展,但把高频查询字段埋进 JSON 里,会让 DB 变成黑盒 —— 优化器无法利用索引,查询退化为"全表扫描 + 每行 JSON 解析",性能和排查都是灾难。

错误示例:

```sql
-- 高频字段埋在 JSON 里,且频繁做 WHERE 过滤
SELECT user_id
FROM user_profile
WHERE JSON_EXTRACT(profile, '$.city') = 'Shanghai';  -- 全表扫 + 每行解 JSON
```

正确示例:

```sql
-- 方案 1)高频过滤字段单独建列
CREATE TABLE user_profile (
    user_id BIGINT UNSIGNED PRIMARY KEY,
    city    VARCHAR(32) NOT NULL DEFAULT '',   -- 单列,可加索引
    ext     JSON,                                -- 仅存低频扩展字段
    KEY idx_city (city)
);

SELECT user_id FROM user_profile WHERE city = 'Shanghai';

-- 方案 2)MySQL 8.0+ 虚拟生成列 + 索引
ALTER TABLE user_profile
ADD COLUMN city_g VARCHAR(32)
    GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(ext, '$.city'))) STORED,
ADD KEY idx_city_g (city_g);
```

## 核心业务必须逻辑删除,唯一键必须包含 is_deleted

【强制】核心业务数据(订单、用户、资产、合同等)必须使用**逻辑删除**(`is_deleted` 或 `deleted_at`),禁止物理 `DELETE`。日志类、临时中间态数据可以物理删除。

说明:

1)**可追溯**:误删可恢复、审计留痕。

2)**避免孤儿单据**:被引用的主数据一旦物理删除,历史单据会变成找不到来源的孤儿。

3)**UK 必须包含 is_deleted**:如果唯一键不含 `is_deleted`,逻辑删除后再插入同名数据会唯一冲突。

错误示例:

```sql
CREATE TABLE user (
    id         BIGINT UNSIGNED PRIMARY KEY,
    email      VARCHAR(128) NOT NULL,
    is_deleted TINYINT UNSIGNED NOT NULL DEFAULT 0,
    UNIQUE KEY uk_email (email)           -- ❌ 未包含 is_deleted
);

-- 创建 → 软删 → 重新用同 email 注册,唯一冲突
INSERT INTO user(id, email) VALUES (1, 'a@x.com');
UPDATE user SET is_deleted = 1 WHERE id = 1;
INSERT INTO user(id, email) VALUES (2, 'a@x.com');   -- Duplicate entry
```

正确示例:

```sql
CREATE TABLE user (
    id         BIGINT UNSIGNED PRIMARY KEY,
    email      VARCHAR(128) NOT NULL,
    is_deleted TINYINT UNSIGNED NOT NULL DEFAULT 0,
    UNIQUE KEY uk_email_is_deleted (email, is_deleted)   -- ✅ 包含 is_deleted
);

-- 所有查询活跃数据的 SQL 都必须带 is_deleted = 0
SELECT id, email FROM user WHERE email = ? AND is_deleted = 0;
```

工程中还有一种更稳的做法:`is_deleted` 字段直接写入被删除行的 id(而不是固定 1),使 `uk(email, is_deleted)` 在多次软删/重建同 email 场景下始终保持唯一。
