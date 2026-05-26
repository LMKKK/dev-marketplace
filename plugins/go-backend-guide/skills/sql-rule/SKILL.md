---
name: sql-rule
description: Use when writing, reviewing, or refactoring SQL code, database schema design, queries, indexes, transactions, or any DB-related logic. Covers schema design (naming, types, indexes, charset, soft delete), query optimization (SELECT, WHERE, JOIN, pagination, cursor), and write operations (UPDATE, DELETE, transactions). Trigger for ANY SQL/DB task even if the user doesn't explicitly mention "SQL规范" or "数据库规范". Also trigger for Chinese-language requests about SQL / 数据库 / 表设计 / schema / 索引 / 事务 / 连接池 / DAO / Repository / 查询优化 / 分页 / 游标 / 字段类型 / 字符集 / 逻辑删除 / 唯一索引 / 联合索引 / 游标分页 / 深分页 / IN 查询 / 批量插入 / 乐观锁 / 悲观锁.
---

# SQL 编码规范

本 skill 聚焦**SQL 具体写法**与**数据库设计规范**，涵盖表结构设计、查询优化、写操作与事务。Go 层 DB 代码（连接池、Repository 模式、Context 透传、rows 处理等）见 `go-code-style` skill 的 [`references/sql-go-code.md`](../../go-code-style/references/sql-go-code.md)。

## 什么时候查阅本规范

只要任务涉及 SQL 或数据库设计，都应走这里：

1. **设计新表或修改 schema 前**，先扫 `references/sql-schema.md`，确认命名、字段类型、索引策略。
2. **写查询或优化慢查询时**，去 `references/sql-query.md` 核对 SELECT/WHERE/JOIN/分页规则。
3. **写 UPDATE/DELETE 或事务时**，对照 `references/sql-write-tx.md` 检查 WHERE 条件和事务边界。
4. **Review 代码时**，把 reference 当 checklist，尤其是 UPDATE/DELETE 条件、索引使用、事务边界。

## 核心导航

| 正在做什么 | 先看哪个文件 |
| ---------- | ------------ |
| **设计表 / schema / 索引命名 / 字段类型 / 字符集 / 软删除** | [`references/sql-schema.md`](references/sql-schema.md) |
| **写 SELECT / WHERE / ORDER BY / JOIN / 索引优化 / 分页** | [`references/sql-query.md`](references/sql-query.md) |
| **写 UPDATE / DELETE / 事务** | [`references/sql-write-tx.md`](references/sql-write-tx.md) |

## 必须遵守的高频规则(速查)

下面是实际代码里出现频率最高、最容易踩坑的几条。完整解释、Bad/Good 对比、注意事项请看对应 reference。

1. **DB 层禁止外键 + 级联 + 存储过程** —— 外键语义和业务逻辑必须在应用层实现。见 sql-schema.md。
2. **表名/字段名小写 + 单数 + 不用保留字** —— `article` 不是 `articles` / `Article`;布尔字段用 `is_xxx` + `TINYINT UNSIGNED`。见 sql-schema.md。
3. **索引命名统一前缀** —— `pk_` / `uk_` / `idx_`;联合索引按字段顺序拼接 `idx_a_b_c`。见 sql-schema.md。
4. **小数必须 `DECIMAL`,禁 FLOAT/DOUBLE** —— 金额/比率/税率场景避免精度损失。见 sql-schema.md。
5. **字符集必须 `utf8mb4` + 显式 `COLLATE`** —— MySQL 的 `utf8` 实为 utf8mb3,存不下 Emoji 和部分生僻汉字。见 sql-schema.md。
6. **所有字段 `NOT NULL` + 合适 DEFAULT** —— NULL 参与 COUNT/算术/比较都是陷阱。见 sql-schema.md。
7. **核心业务必须逻辑删除,UK 必须包含 `is_deleted`** —— 否则重建同名数据会唯一冲突。见 sql-schema.md。
8. **禁止 `SELECT *`** —— 包括 ORM,显式 `Select()` 字段列表。见 sql-query.md。
9. **WHERE 必须有,且不得对索引列做函数/算术/隐式类型转换** —— 把运算移到参数侧。见 sql-query.md。
10. **JOIN 表 ≤ 3 且关联字段必须走索引,显式 `JOIN ... ON`** —— 不用逗号+WHERE 拼关联。见 sql-query.md。
11. **IN 元素 ≤ 500,深度分页用游标分页** —— `WHERE id > ? ORDER BY id LIMIT N`,不用 `LIMIT offset, size`。见 sql-query.md。
12. **UPDATE/DELETE 必须带 WHERE 且走索引** —— 否则会锁扫描路径上所有行,并发被打垮。见 sql-write-tx.md。
13. **事务短小、禁入 RPC/HTTP、必须 `defer rollback` 兜底** —— 查询和业务计算放事务外;defer 里根据 err 回滚。见 sql-write-tx.md。

## 工作流程提示

- **不确定时**:先 `grep` references(例如 `grep -n "is_deleted" references/sql-*.md`)找到规则再动手。
- **和其他 skill 的关系**:`go-code-style` 管 Go 层 DB 代码（连接池、Repository、Context 透传、rows 处理等），本 skill 管 SQL 具体写法与数据库设计，两者互补。写 DAO/Repository 时应同时参考两个 skill。

## References 索引

- [`references/sql-schema.md`](references/sql-schema.md) — DB 设计:禁外键/级联/存储过程、命名、布尔 `is_xxx`、索引前缀、DECIMAL、CHAR vs VARCHAR、InnoDB、utf8mb4、NOT NULL、JSON、逻辑删除
- [`references/sql-query.md`](references/sql-query.md) — 查询 + 索引优化:禁 `SELECT *`、必须 WHERE、ORDER BY 走索引、禁函数操作、避 OR、IN ≤ 500、JOIN 规则、COUNT(\*)、IS NULL、最左匹配、禁前导模糊、游标分页、低区分度字段不单列索引
- [`references/sql-write-tx.md`](references/sql-write-tx.md) — 写操作 + 事务:UPDATE/DELETE 必须 WHERE 且走索引、事务短小、禁内嵌 RPC/HTTP、defer rollback
