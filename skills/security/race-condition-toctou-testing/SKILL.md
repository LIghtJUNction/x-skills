---
name: race-condition-toctou-testing
description: 并发竞态条件（Limit Overrun / TOCTOU）漏洞原理、HTTP/2 单包并发测试方法与原子事务防御要点，用于审计优惠券、礼品卡、OTP、余额扣减等“单次限制”接口。
category: security
quality_score: 79
source_urls:
  - https://x.com/Bug_Breakdown/status/2121893075425386533
authors:
  - "@Bug_Breakdown"
date_collected: 2026-11-15
---

# 并发竞态条件（TOCTOU / Limit Overrun）安全测试与防御

## 适用场景（When to Use）
- 审计或测试任何承诺“单次使用/限量/互斥”的业务接口：优惠券核销、礼品卡兑换、密码重置链接、2FA OTP 验证、邀请返利、资金转账或账户降级。

## 核心原理（Core Concept）
**TOCTOU（Time-of-Check to Time-of-Use）** 竞态发生在服务端“检查状态”（例如：`该优惠券是否已使用？`）与“更新最终状态”（例如：`标记为已使用并应用折扣`）之间存在微小时间窗口且缺乏原子锁。多个并发请求可在状态尚未落库前同时通过初始检查，从而突破单次限制。

## 测试与复现方法（Testing Steps）
切勿假设“一次性限制”在并发下天然有效：
1. 识别所有涉及状态校验后变更的敏感端点（资金、OTP、兑换码、配额）。
2. 使用 **Burp Suite Repeater（Send group in parallel）** 或 **Turbo Intruder** 扩展。
3. 通过 **HTTP/2 单包攻击（Single-packet attack）** 在同一毫秒向目标端点并发发送 10–20 个完全相同的请求。
4. 检查响应结果与数据库最终状态，确认是否出现多次成功（如同一张优惠券叠加多次、余额透支）。

## 防御原则（Remediation）
- 使用**原子数据库事务**与合适的隔离级别/行级锁（如 `SELECT ... FOR UPDATE` 或基于唯一约束/版本号的条件更新 `UPDATE ... WHERE used = false` 并校验受影响行数），避免在应用层做“先查后写”的非原子判断。

## 参考来源（References）
- 原帖解析：[@Bug_Breakdown](https://x.com/Bug_Breakdown/status/2121893075425386533)
