---
name: revolut-quorum-degradation-postmortem
description: 复盘 Revolut 11 小时停服事故：当 5 节点数据库协调组静默降级为 4 节点且监控只查存活不查冗余余量时，单可用区掉电即可击穿 Quorum 并因复制延迟阻塞安全故障转移。
category: backend-infra
quality_score: 75
source_urls:
  - https://x.com/thecybersecguru/status/2121677629485195467
authors:
  - "@thecybersecguru"
date_collected: 2026-11-15
---

# Revolut 11 小时停服复盘：静默冗余退化与 Quorum 击穿

## 适用场景（When to Use）
- 设计或运维基于 PostgreSQL / Patroni、分布式共识协调组（如 5 节点组）的多可用区高可用数据库架构。
- 审查生产监控告警体系，避免“账面上有高可用冗余，实际上容错余量早已耗尽却无人知晓”的盲区。

## 核心原理 / 背景（Core Concept）
在 10 月 20 日的 11 小时大规模停服事故中（影响银行卡支付、ATM 取现、余额查询与转账，直到 17:15 UTC 才完全恢复），Google Cloud 伦敦机房因地下电缆故障断电且备用发电机未能启动，暴露了 Revolut 系统早已存在的隐患：
1. **静默冗余退化（5 → 4 节点）**：Revolut 部分 5 成员数据库协调组在事故前数周就因服务器替换失败而一直以 **4 成员**降级运行，但监控系统从未发出告警。
2. **Quorum 算术击穿（4 → 2/3）**：5 节点组本可容忍 2 节点故障（仍剩 3 票达成法定人数）；降级为 4 节点后，其 3 票 Quorum 仅能容忍 1 节点故障。当一个可用区（AZ）整体掉电时，部分组仅剩 2 票，直接丧失 Quorum。
3. **复制延迟与一致性两难**：由于存在复制延迟（replication lag），PostgreSQL / Patroni 拒绝自动提升从库（replica）为新主库——因为强行提升将面临丢失已确认事务（acknowledged transactions）与破坏数据一致性的风险。即便云基础设施恢复供电，业务服务仍耗时数小时才完成安全恢复。

## 实操步骤（Step-by-Step）
1. **将监控指标从“是否存活（Is it up）”升级为“距离宕机还有多远（Failure tolerance margin）”**：
   - 为所有共识组/协调组配置**成员数量低于预期配置值（如 5 节点组 < 5）**的即时告警，而非仅在服务不可用时告警。
   - 对“服务器替换失败 / 节点长期处于待补齐状态”设置升级告警与 SLA 追踪。
2. **定期审计复制延迟与提升策略**：
   - 明确记录并演练当 Quorum 丢失且存在 replication lag 时，Patroni / PostgreSQL 拒绝自动 failover 的恢复手册（优先保一致性还是允许人工介入）。
3. **验证单可用区（AZ）完全失联时的真实容错能力**：
   - 核查跨 AZ 的节点分布与当前在线健康节点数，确保任意单个 AZ 掉电后剩余节点数仍严格 `>= quorum`（例如 5 节点组需 3 票，不可在 4 节点残缺状态下长期运行）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **“绿色监控”的虚假安全感**：只检查服务端口或 API 可用性的健康检查，无法发现“N-1 容错已经归零”的亚健康状态。
- **异步复制延迟放大故障恢复时间（MTTR）**：在金融/账务类强一致性场景中，底层基础设施恢复后，PostgreSQL 仍需处理一致性校验与安全追平，停服时间远超云厂商断电时间。

## 验证方式（Verification）
- 在监控面板中检查数据库协调组（Patroni / DCS）当前活跃成员数告警规则，确认任意 1 节点离线或替换失败超过阈值即触发预警。
- 定期通过混沌工程或故障演练验证：在当前实际拓扑下模拟单 AZ 离线，系统是否仍满足 Quorum 且能按预期完成安全切换。

## 参考来源（References）
- 原帖：https://x.com/thecybersecguru/status/2121677629485195467 （`@thecybersecguru`）
