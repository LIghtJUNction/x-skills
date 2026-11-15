---
name: distributed-scarce-inventory-booking
description: 分布式系统面试与实战高频坑点：为什么单纯数据库事务、先查后订、Redis SETNX 或支付幂等键无法防止“最后 1 张票”并发超卖，以及正确的状态机设计思路。
category: backend-infra
quality_score: 79
source_urls:
  - https://x.com/MansiCodez/status/2121597014949478550
authors:
  - "@MansiCodez"
date_collected: 2026-11-15
---

# 高并发稀缺库存（最后 1 张票）防超卖常见错误设计拆解

## 适用场景（When to Use）
- 设计演唱会抢票、机票选座、预约名额、限量优惠券等**高并发竞争稀缺资源**的预订与支付链路。

## 4 种常见但有缺陷的“半吊子方案”（Why Naive Designs Fail）
在系统设计面试与生产事故中，以下 4 种常见回答均无法彻底防止超卖或死锁：
1. **“直接套一层数据库事务”**：若两个并发请求在任一方写入锁之前都读取到“余票 = 1”，或支付成功但 DB 提交失败（及反向情况），仍会导致超卖或状态不一致。
2. **“先查可用性，再执行预订”**：典型的 Check-then-Act 竞态条件，两次检查都会在落库前通过。
3. **“用 Redis `SETNX` 锁座位”**：如果 Redis 宕机怎么办？如果抢到锁但支付失败未释放锁怎么办？如果锁超时过期后原客户端重试怎么办（锁已易主却继续扣款）？
4. **“只依赖支付网关的幂等键（Idempotency Key）”**：支付幂等只能防止**同一个用户**的重复请求扣两次钱，无法阻止**两个不同用户**同时竞争最后 1 个座位。

## 正确设计原则（Design Direction）
- 将“座位预留（Hold/Reserve with TTL + 唯一所有权状态机）”与“支付确认”解耦：通过数据库原子条件更新/唯一约束（`WHERE status = 'AVAILABLE'`）或带 Fencing Token 的租约机制确立唯一归属，再配合异步超时回收与支付回调幂等状态机完成最终确认。

## 参考来源（References）
- 原帖面试拆解：[@MansiCodez](https://x.com/MansiCodez/status/2121597014949478550)
