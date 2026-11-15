---
name: pgvector-multi-tenant-hnsw-turbopuffer
description: Diagnose multi-tenant pgvector shared-memory eviction and HNSW post-filtering slowdowns, and evaluate migrating vector search to turbopuffer.
category: backend-infra
quality_score: 85
source_urls:
  - https://x.com/mswnlz/status/2121290466675102016
authors:
  - "@mswnlz"
date_collected: 2026-11-15
---

# 多租户 `pgvector` 长尾延迟复盘与 `turbopuffer` 迁移实践

## 适用场景（When to Use）
- 在多租户 SaaS 中使用 Postgres `pgvector` 做向量检索，出现“大客户查询毫秒级响应，小客户反而最慢（数秒至数十秒）”的异常长尾延迟。
- 评估 HNSW 索引、二进制量化（Binary Quantization）与专用向量存储（如 `turbopuffer`）在多租户隔离与成本上的权衡。

## 核心原理 / 背景（Core Concept）
Modem 团队在生产环境中从 Postgres `pgvector` 迁移至 `turbopuffer`，暴露了三个典型生产级根因：
1. **共享内存驱逐（Shared Memory Eviction）导致“小租户最慢”**：
   大客户全天高频查询，其索引与数据页常驻内存；而低频小客户的数据页不断被挤出共享内存落盘，导致小客户每次检索都要走磁盘 I/O（单次最长等待 10 秒，整体中位数约 0.8 秒，p99 达 28 秒）。
2. **HNSW 后过滤陷阱（Post-filtering Collapse）**：
   加多租户条件过滤的“教科书方案”在 HNSW 上反而大幅恶化——HNSW 会**先全局找最近邻，再按租户过滤**。对于不足 500 个分组的小租户，中位延迟暴涨 **89 倍**（从 103 ms 恶化至 9.1 秒，最差 178 秒），且约 7% 的召回结果发生偏移。
3. **二进制量化只是止痛药**：
   启用 Binary Quantization 后，p90 从 7.6 秒降至 3.5 秒、p99 从 28.1 秒降至 6.3 秒，但 Postgres 数据库账单并未下降。

## 实操步骤（Step-by-Step）
1. **分租户统计延迟分位**：按租户数据量与请求频率拆解 p50 / p90 / p99，排查是否存在“小租户/冷租户延迟远高于大租户”的共享缓冲区淘汰现象。
2. **审计过滤查询执行路径**：确认带 `tenant_id` 等过滤条件的向量检索是否在 HNSW 阶段发生后过滤（Post-filtering）导致大量无效图遍历与召回漂移。
3. **评估量化或架构迁移**：
   - 若短期留在 `pgvector` 缓解内存压力，可测试 Binary Quantization 作为过渡手段。
   - 若多租户隔离与冷热数据落盘问题持续推高主库 CPU 与尾延迟，可将向量检索迁移至按命名空间隔离的专用向量引擎（如 `turbopuffer`）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要迷信单库 HNSW 解决多租户**：全局 HNSW 索引在混合冷热租户负载下既容易发生内存驱逐，又容易在过滤后丢召回。
- **关注主库连带负载**：`pgvector` 的大量缓存未命中不仅拖慢向量检索本身，还会持续抢占关系型主库的 CPU 与 Buffer Pool。

## 验证方式（Verification）
Modem 迁移至 `turbopuffer` 后的生产实测指标可作为对照基准：
- p90 延迟降至 **1.8 秒**（比暴力扫描低 76%），p99 降至 **4.1 秒**（下降 85%）。
- 迁移后 24 小时内生产主库 CPU 下降 **62%**，缓存未命中下降 **82%**，慢查询减少 **95%**，整体存储账单下降约 **10%**。

## 参考来源（References）
- 原帖：[@mswnlz](https://x.com/mswnlz/status/2121290466675102016)
- 原文复盘：[Modem: Moving from pgvector to turbopuffer](https://modem.ai/blog/pgvector-to-turbopuffer)
