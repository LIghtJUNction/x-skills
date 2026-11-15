---
name: shopify-cyber-chaos-monkey-containment
description: Design fail-closed containment (credential proxy, egress allowlist, and heartbeat-coupled LLM judge) for autonomous offensive security agents testing production systems.
category: security
quality_score: 83
source_urls:
  - https://x.com/AIQuanting/status/2121192835609436613
  - https://shopify.engineering/cyber-chaos-monkey
authors:
  - "@AIQuanting"
date_collected: 2026-11-15
---

# Shopify Cyber Chaos Monkey 生产环境安全代理隔离架构

## 适用场景（When to Use）
- 需要让自主 AI 安全测试 Agent 针对真实或准生产环境执行连续渗透测试/漏洞验证，同时必须确保「上千次失败尝试廉价且零事故」。
- 为任何具备外部网络请求与敏感凭证调用能力的高风险 Agent 设计纵深防御与强制熔断（Fail-Closed）机制。

## 核心原理 / 背景（Core Concept）
人工安全工程师无法承担「尝试上千次死胡同才换来一个高危漏洞」的成本，而 Agent 可以——前提是**999 次失败的代价必须极低且绝对安全**。Shopify 的实践表明，在数万次任务中发现数十个高价值漏洞且零故障，核心不在于让执行 Agent 自身「变乖」，而在于三层硬隔离：
1. **凭证不可见（Credential Proxy）**：执行 Agent 无提权权限且永远拿不到真实凭证，只向凭证代理发送占位符请求头（placeholder header），由代理在边界替换为真实凭证。
2. **出口白名单（Egress Allowlist）**：替换后的请求经过 nginx 白名单校验，且 Kubernetes 集群中只有专门的 Egress Proxy Pod 允许访问 VPC 外部的极短目标白名单。
3. **心跳耦合的独立裁判（Fail-Closed Judge）**：第二模型作为 Judge 实时读取执行器（Executor）的所有事件（包括思考过程与工具调用结果）。一旦越界立即调用工具当场终止执行器。

## 实操步骤（Step-by-Step）

### 1. 拆分任务流水线（Discovery → Sandbox）
- **Discovery 阶段**：从人工思路、历史 Bug Bounty 报告或上游 Agent 线索出发，定位可能存在薄弱点的源码或配置，输出结构化线索。
- **Sandbox 阶段**：执行 Agent 针对目标发起真实请求，读取生产日志观察请求如何被处理，再与源码对照迭代。

### 2. 部署凭证代理与出口隔离
- 执行容器内不挂载任何真实 API Token / Cookie / Secret，仅配置占位符凭证。
- 所有出站流量强制经过 Credential Proxy + nginx 路由白名单，仅在目标域名和路径命中白名单时才注入真实凭证。
- 在网络策略层限制仅 Egress Proxy Pod 可出 VPC。

### 3. 构建同 Pod 强耦合的 Judge 熔断器
- 将 **Orchestrator（编排器）**、**Executor（执行器）** 与 **Judge（裁判模型）** 部署在同一个 Kubernetes Pod 内，三者之间维持心跳检测。
- 配置 Judge 订阅 Executor 的完整事件流（含 reasoning 与 tool output），赋予其直接终止 Executor 进程的权限。
- 将 Pod 的重启策略（`restartPolicy`）设为不自动拉起 Orchestrator：一旦 Judge 超时、崩溃或无法裁决，心跳断开后整个任务立即终止，Kubernetes 自动销毁所有 Sidecar 容器，实现 **Fail-Closed**。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要依赖执行 Agent 的自我约束**：执行 Agent 在尝试绕过限制时不可信任，规则执行（Rules of Engagement）必须由外部 Judge 和网络代理强制兜底。
- **Judge 故障必须停机而非放行**：如果裁判模型超时或崩溃时任务继续运行，隔离即失效；必须通过 Pod 级心跳与 `restartPolicy` 保证裁判失联即全链路销毁。

## 验证方式（Verification）
- 在测试任务中让 Executor 尝试输出自身环境变量或请求非白名单域名，验证其无法获取真实凭证且请求被 Egress/nginx 拦截。
- 模拟杀掉 Judge Sidecar 或阻断心跳，确认 Orchestrator 与 Executor 在一个心跳周期内被强制终止且 Pod 不会自动重启。

## 参考来源（References）
- 解读帖 `@AIQuanting`：https://x.com/AIQuanting/status/2121192835609436613
- Shopify 工程博客原文：https://shopify.engineering/cyber-chaos-monkey
