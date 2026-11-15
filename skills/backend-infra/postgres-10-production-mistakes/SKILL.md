---
name: postgres-10-production-mistakes
description: 生产环境最常见的 10 个 PostgreSQL 错误：SELECT *、单列索引误区、缺连接池、长事务阻塞 VACUUM、OFFSET 深分页、N+1、缺 pg_stat_statements 与盲目重试放大负载。
category: backend-infra
quality_score: 85
source_urls:
  - https://x.com/0xlelouch_/status/2121326081600795108
authors:
  - "@0xlelouch_"
date_collected: 2026-11-15
---

# PostgreSQL 生产环境最常见的 10 个工程错误

## 适用场景（When to Use）
- 线上 PostgreSQL 出现慢查询、连接数打满、表膨胀（Table Bloat）或高并发下级联超时时，用于系统性排查与预防。

## 10 项高频错误与对策（Mistakes & Fixes）
1. **热路径使用 `SELECT *`**：带来额外 I/O，使宽表无法走覆盖索引，字段增长时直接拖慢延迟。
2. **索引未匹配 `WHERE + ORDER BY`**：仅建单列索引往往不够，应按查询过滤与排序模式设计复合索引。
3. **迷信索引万能**：对布尔值/状态枚举等低选择性（Low-selectivity）列建普通索引效果极差，通常需要部分索引（Partial Index）或改写查询。
4. **缺少连接池**：应用直接打开 500 个连接会让 Postgres 把时间浪费在 fork 后端进程上；应引入 `pgbouncer`。
5. **长事务（`idle in transaction`）**：持续持有锁并阻止 `VACUUM` 清理死元组，导致表膨胀与查询逐步恶化。
6. **忽视 `VACUUM / AUTOVACUUM`**：死元组与索引膨胀持续累积，最终演变成线上性能雪崩事故。
7. **深分页滥用 `OFFSET`**：`OFFSET 100000` 会扫描并丢弃大量行；应改用键集分页（Keyset Pagination：`WHERE id > last_id ORDER BY id`）。
8. **N+1 查询**：测试环境无感，上线即打爆数据库；通过 `JOIN`、`IN` 批量查询或预加载消除。
9. **可观测性薄弱**：未开启 `pg_stat_statements`、未记录慢查询日志、未按接口追踪 p95 查询耗时。
10. **把重试当成免费操作**：在序列化失败或超时时盲目重试会成倍放大数据库负载；必须配合抖动（Jitter）、重试上限与幂等键（Idempotency Keys）。

## 参考来源（References）
- 原帖总结：[@0xlelouch_](https://x.com/0xlelouch_/status/2121326081600795108)
