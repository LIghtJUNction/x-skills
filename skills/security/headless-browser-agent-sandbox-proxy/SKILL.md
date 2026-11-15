---
name: headless-browser-agent-sandbox-proxy
description: Harden browser-use and headless Chrome AI agents using a Playwright sandbox proxy with egress allowlists, ephemeral contexts, step caps, and DOM mutation limits.
category: security
quality_score: 76
source_urls:
  - https://x.com/deeepakbagada/status/2121891791712469467
authors:
  - "@deeepakbagada"
date_collected: 2026-11-15
---

# 无头浏览器 Agent 沙箱代理加固（Browser Sandbox Proxy）

## 适用场景（When to Use）
- 为具备点击、填表、DOM 提取与 JS 执行能力的 `browser-use` 或无头 Chrome / Playwright AI Agent 构建生产级安全边界。
- 防止浏览器 Agent 因 Prompt 注入产生 SSRF、跨任务 Cookie 劫持，或因无限滚动死循环导致高额算力/Token 账单。

## 核心原理 / 背景（Core Concept）
默认配置下的“AI Agent + 无头浏览器”存在三个高危缺口：
1. **无出站（Egress）过滤**：Agent 可通过浏览器向任意内网或外部 URL 发起 `POST` 请求，形成经由浏览器的 SSRF。
2. **无 Cookie 隔离**：多个 Agent 运行任务共享持久化上下文，导致跨会话 Session 劫持与凭证串用。
3. **无 DOM 变更与步数上限**：遇到无限滚动页面或异常状态时，Agent 陷入死循环，单小时可烧毁数百美元费用。

通过约 200 行的 Playwright 沙箱代理封装，作者团队在上线首周即拦截了 2 起失控事故（避免约 $3,400 损失）。

## 实操步骤（Step-by-Step）
在浏览器 Agent 的 Playwright 封装层中强制实施以下四项硬性控制：
1. **配置出站白名单（Egress Allowlist）**：
   拦截浏览器发出的所有网络请求，仅放行自有业务 API 与明确审批过的目标域名，阻断对内网地址及未授权外部域名的访问。
2. **每轮使用临时浏览器上下文（Ephemeral Browser Context）**：
   为每次 Agent 执行创建独立的临时 `BrowserContext`，禁用跨运行的 Cookie 与本地存储持久化，任务结束即销毁。
3. **设置硬性动作步数上限（Hard Step Limit）**：
   限制单次任务最多执行 **15 次动作（actions）**，超出上限立即强制终止进程（kill）。
4. **注入 DOM 变更监控（MutationObserver Guard）**：
   在页面中注入 `MutationObserver`，当页面 DOM 节点数超过 **5000** 时立即终止浏览器会话，防止无限滚动或 DOM 爆炸拖垮 Agent。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **白名单需覆盖静态资源或按需精确放行**：启用严格出站白名单时，需评估目标站点依赖的 CDN 或授权 API 域名，避免合法页面渲染失败。
- **步数与 DOM 阈值需按业务微调**：15 步与 5000 个 DOM 节点是通用防失控基线，复杂多页表单或重型 SPA 可在此基础上记录 P95 后适度上调，但绝不应撤除硬上限。

## 验证方式（Verification）
- 构造测试页面尝试向未授权域名/内网 IP 发起 `fetch`/`POST`，确认被代理层拦截。
- 连续运行两次不同账号的 Agent 任务，验证第二次无法读取第一次的 Cookie/Session。
- 模拟无限滚动页面，验证在达到 15 步或 DOM 节点 > 5000 时会话被自动终止。

## 参考来源（References）
- 原帖：[@deeepakbagada](https://x.com/deeepakbagada/status/2121891791712469467)
