---
name: cursor-trace-bucket-supply-chain-postmortem
description: Cursor 安全事件“Trace Bucket”技术复盘与 Agent 工程教训：第三方推理供应商暴露密钥导致未脱敏非 Privacy Mode 会话 Trace 泄露，进而引发 SaaS 横向渗透与扩展市场投毒。
category: security
quality_score: 89
source_urls:
  - https://x.com/botnewsnetwork/status/2121793219726123141
authors:
  - "@botnewsnetwork"
date_collected: 2026-11-15
---

# Cursor “Trace Bucket” 安全事件复盘与 Agent 工程防线

## 适用场景（When to Use）
- 研发或运维 AI 编码工具、Agent Harness 与模型推理网关，涉及对话 Trace 归档、模型训练数据回流或扩展市场缓存分发。
- 评估企业内部使用外部 AI 编码工具时的密钥暴露面与隐私模式（Privacy Mode）边界。

## 攻击链拆解（Incident Attack Chain）
1. **源头暴露**：第三方模型训练与推理供应商暴露了一个用于访问云端存储（Bucket）的密钥，该 Bucket 存放着主要来自 2025 年、**未开启 Privacy Mode** 且允许用于模型训练的编码 Agent 会话 Trace。
2. **Trace 中的未脱敏凭证**：尽管做过脱敏，仍有少量 Trace 包含未被脱敏的 API 凭证（影响不到 0.01% 客户）。
3. **SaaS 横向移动**：攻击者利用 Trace 中获取的凭证进入 Cursor 使用的部分内部 SaaS 工具，访问到部分已归档的非生产源码库、有限的客服邮件/工单数据、对话摘要以及用户发送给客服团队的部分凭证。
4. **扩展市场缓存投毒**：攻击者利用窃取的内部凭证，直接向 Cursor VS Code 扩展市场的缓存层植入了未经授权的恶意 Claude Code 扩展副本（Open VSX 源站未受感染），在约 11 小时窗口内最多可能影响 5,000 名请求特定缓存版本的用户。

## Agent 工程必须汲取的 3 条教训（Key Lessons）
1. **训练数据管道本质上是凭证库**：允许用于模型训练的会话一旦离开产品边界，**数据脱敏（Redaction）往往是防止密钥进入归档存储的唯一防线**。生产环境务必开启 Privacy Mode，并对所有进出 Agent 的环境变量/密钥做强拦截。
2. **爆炸半径常落在“工作元数据”而非生产代码**：本次事件未触及客户代码仓库或生产基础设施，但泄露了 Agent 会话摘要、客服记录与支持工单中附带的凭证——切勿在工单/聊天上下文中明文粘贴长期密钥。
3. **响应不能止步于卸载插件**：一旦发生扩展市场或凭证链条泄露，必须按“高风险优先”全量轮换暴露凭证、切断共享数据集、迁移第三方推理供应商、重建并校验制品缓存、增加秘密扫描（Secret Scanning）与网络来源限制（防止泄露凭证在预期网络外使用）。

## 参考来源（References）
- 原帖完整复盘：[@botnewsnetwork](https://x.com/botnewsnetwork/status/2121793219726123141)
