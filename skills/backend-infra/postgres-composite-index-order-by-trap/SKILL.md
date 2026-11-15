---
name: postgres-composite-index-order-by-trap
description: 真实 PostgreSQL 性能踩坑：为百万行评论表添加单列日期索引后，查询某用户最新 10 条评论反而慢了 10 倍（16.5ms → 241ms）；改用 (user_id, created_at DESC) 复合索引后降至 0.067ms。
category: backend-infra
quality_score: 91
source_urls:
  - https://x.com/mjovanovictech/status/2121506172343562349
  - https://milanjovanovic.tech/blog/when-postgres-picks-the-wrong-index
authors:
  - "@mjovanovictech"
date_collected: 2026-11-15
---

# PostgreSQL 单列日期索引导致 `ORDER BY + LIMIT` 慢 10 倍的排查与修复

## 适用场景（When to Use）
- 查询模式为 `WHERE user_id = ? ORDER BY created_at DESC LIMIT 10`，且在表上单独建了 `created_at` 索引。
- 发现加上索引后查询反而变慢，尤其是针对“很久没发帖/低频用户”的查询延迟飙升。

## 真实案例与根因（Case Study & Root Cause）
在一张 100 万条评论的表中，查询某个用户的最新 10 条评论：
- **加 `created_at` 单列索引前**：`16.5 ms`。
- **加 `created_at` 单列索引后**：**`241 ms`（慢了近 10 倍）**。

**原因**：测试数据中 `user 42` 的 1 万条评论全部是一年前的。PostgreSQL 优化器选择了匹配 `ORDER BY created_at DESC` 的日期索引，按时间从新到旧扫描，**必须跳过其他用户的 495,944 行最新评论**，才终于凑齐 `user 42` 的 10 条记录。如果测试时只用每天活跃发帖的用户测，极易漏掉这个性能退化。

## 修复方案（Fix）
创建匹配过滤条件与排序方向的复合索引：

```sql
CREATE INDEX idx_comments_user_created_desc
ON comments (user_id, created_at DESC);
```

- 该索引将 `user 42` 的评论聚集在一起，且内部已按 `created_at DESC` 排好序。
- PostgreSQL 只需定位到 `user 42` 的起始位置，顺序读取 10 条索引项即可立即停止。
- **实测耗时**：从 `241 ms` 降至 **`0.067 ms`**。

## 验证方式（Verification）
- 使用 `EXPLAIN (ANALYZE, BUFFERS)` 对比修复前后的执行计划，重点测试“历史长尾用户”而非只测“高频活跃用户”，确认不再出现大量 `Rows Removed by Filter`。

## 参考来源（References）
- 原帖：[@mjovanovictech](https://x.com/mjovanovictech/status/2121506172343562349)
- 完整执行计划与测试数据：[When Postgres Picks the Wrong Index](https://milanjovanovic.tech/blog/when-postgres-picks-the-wrong-index)
