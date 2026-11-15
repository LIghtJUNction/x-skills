---
name: agent-identity-oauth-dpop-mandates
description: Replace shared user credentials in AI agent stacks with OAuth Token Exchange (RFC 8693), DPoP sender-constrained tokens (RFC 9449), and structured mandates (RFC 9396 / Google AP2).
category: security
quality_score: 80
source_urls:
  - https://x.com/k4vi_c/status/2121696354040967513
authors:
  - "@k4vi_c"
date_collected: 2026-11-15
---

# AI Agent 独立身份、防盗令牌（DPoP）与授权委托（Mandates）架构

## 适用场景（When to Use）
- 正在构建或审计需要替用户调用第三方 API、预订或支付的 AI Agent 系统，避免直接向 Agent 暴露用户密码或长期有效的全权限 API Key。
- 需要向商户或下游服务证明“Agent X 正在代表用户 Y 执行操作”，并限制令牌窃取后的重放风险及单次操作权限/消费上限。

## 核心原理 / 背景（Core Concept）
2026 年 6 月一项针对 107 家企业的调研显示，69% 的企业在 Agent 技术栈中共享凭据，仅 32% 为每个 Agent 分配独立身份。安全架构应拆分为四层：**Identity（身份）**、**Mandate（授权范围）**、**Payment（支付）**、**Policy（执行前策略检查）**。其中 Identity 与 Mandate 层已有成熟或演进中的开放标准支撑：

1. **Identity（委托身份）**：通过 **OAuth 2.0 Token Exchange（RFC 8693）** 消除身份冒用。
2. **Sender-Constrained Token（防窃取绑定）**：通过 **DPoP（RFC 9449）** 将访问令牌绑定到 Agent 的私钥指纹，使纯 Bearer Token 即使泄露也无法被他人使用。
3. **Mandate（结构化权限凭据）**：通过 **Rich Authorization Requests（RFC 9396）** 或 **Google AP2 Mandates** 将预算上限、过期时间与用户确认记录写入结构化授权中。

## 实操步骤（Step-by-Step）
### 1. 使用 OAuth Token Exchange（RFC 8693）声明委托关系
Agent 不再直接持有用户主凭据，而是向授权服务器提交两个令牌：
- `subject_token`：被代表的用户身份（User Y）。
- `actor_token`：实际执行动作的 Agent 身份（Agent X）。

授权服务器校验后返回**窄作用域、短生命周期**的新 Access Token：
- 令牌内的 `act` claim 记录委托链并标识 Agent。
- 用户令牌上的 `may_act` claim 可预先白名单指定允许代为行事的 Agent。
- 下游服务据此可明确识别：`Agent X, acting for User Y, scope=book:economy`。

### 2. 使用 DPoP（RFC 9449）绑定令牌与私钥
1. Agent 本地生成非对称密钥对，私钥不出 Agent 边界。
2. 每次发起 HTTP 请求时，Agent 生成一个短效签名 Proof，包含：
   - HTTP 方法与目标 URL
   - 时间戳（timestamp）
   - 唯一随机 ID（防重放）
   - 当前使用的 Access Token 的哈希值
3. 服务端校验令牌绑定的公钥指纹（thumbprint）与 DPoP Proof 签名一致；若攻击者仅窃取 Access Token 而无私钥，请求将被拒绝。
4. 面向开放网页场景，可结合同类签名请求机制（如 IETF Web Bot Auth 草案、Visa Trusted Agent Protocol、Mastercard Agent Pay）供站点验证注册 Agent 身份。

### 3. 通过 Mandate 与 RAR（RFC 9396）约束操作与预算
- **Google AP2 三段式签名授权链**：
  - `Intent Mandate`：一次性签名意图约束（如“预订机票、连座、低于 $200”，附带限额与过期时间）。
  - `Cart Mandate`：锁定具体商品与最终价格。
  - `Payment Mandate`：向卡组织声明该笔交易由 Agent 发起。
- **OAuth Rich Authorization Requests（RFC 9396）**：
  - 针对 OAuth 无法在扁平 `scope` 字符串中表达金额上限与审批时间的缺口，使用 `authorization_details` 请求结构化权限（如 `max $200, economy only, expires Friday, user approved at 14:02`）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **标准重叠与尚未完全收敛**：各协议层目前尚未做到完全正交——例如 Mastercard 将 Agent 身份与消费范围打包在单一令牌中，x402 也在向支付层引入钱包身份。选型时需预留适配层以应对标准演进。
- **仅靠身份不足以防越权**：即使确认了 `act` 与 DPoP，若缺少 Mandate/RAR 的细粒度金额与时间边界，Agent 仍可能在合法身份下造成超额损失。

## 验证方式（Verification）
- 检查签发的 Access Token 解码内容，确认包含正确的 `act` claim、受限 `scope` 及短过期时间。
- 尝试将截获的 Access Token 从无对应私钥的客户端重放请求，确认服务端因缺少有效 DPoP Proof 或签名不匹配而返回拒绝（401/403）。
- 测试超出 `Intent Mandate` / `authorization_details` 金额或过期时间的请求，确认被策略层拦截。

## 参考来源（References）
- 原帖：[@k4vi_c](https://x.com/k4vi_c/status/2121696354040967513)
