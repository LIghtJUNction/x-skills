---
name: vercel-ai-sdk-ssrf-guarded-fetch
description: Mitigate SSRF and DNS rebinding gaps introduced in @ai-sdk/provider-utils v5.0.80 by injecting createGuardedFetch() for Node.js, downloadBlob, and MCP OAuth.
category: security
quality_score: 85
source_urls:
  - https://x.com/sahilmsx404/status/2121888906367148173
authors:
  - "@sahilmsx404"
date_collected: 2026-11-15
---

# Vercel AI SDK `@ai-sdk/provider-utils` v5.0.80 SSRF / DNS Rebinding 防护加固

## 适用场景（When to Use）
- 项目锁文件（lockfile）升级到了 `@ai-sdk/provider-utils >= 5.0.80`（2026 年 11 月 12 日发布）。
- AI Agent 会抓取非预设的外部 URL（用户输入链接、工具输出 URL、文件下载 `downloadBlob`、或面向不可信认证服务器的 MCP OAuth 发现）。

## 核心原理 / 背景（Core Concept）
从 `@ai-sdk/provider-utils@5.0.80` 开始，默认的 `fetch` **不再在建立连接时检查主机名最终解析到的 IP 地址**。虽然它仍会拦截私网 IP 字面量、`localhost`、不安全协议（scheme）与不安全重定向，但以下攻击面现在可以绕过默认检查：
- 解析到内网地址的公网域名
- DNS Rebinding 攻击

如果 Agent 会请求外部不可信来源提供的 URL，这将直接构成 SSRF 漏洞。

## 实操步骤（Step-by-Step）
1. **检查锁文件版本**：核对 `package-lock.json` / `pnpm-lock.yaml` / `yarn.lock` 中 `@ai-sdk/provider-utils` 是否为 `5.0.80` 或更高版本。
2. **在 Node.js 中注入 `createGuardedFetch()`**：
   安装并使用可选包 `guarded-fetch` 提供的 `createGuardedFetch()`（或在网络层强制执行出口流量控制 Egress Rules）。
3. **覆盖关键调用入口**：
   - **`downloadBlob`**：新版已支持传入自定义 `fetch` transport，务必将 guarded fetch 注入文件下载路径。
   - **MCP OAuth 发现**：对不可信认证服务器执行 MCP OAuth discovery 时，通过 `transport.fetch` 传入 guarded fetch。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅靠字面量拦截不够**：不要误以为默认 `fetch` 拦截了 `127.0.0.1` 或 `localhost` 就安全；没有连接时的 DNS 解析校验，域名指向内网 IP 或 DNS rebinding 依然能打穿内网。
- **漏掉附属传输路径**：除了主模型/工具调用外，文件下载（`downloadBlob`）与 MCP OAuth 元数据发现（`transport.fetch`）同样会发起服务端出站请求，必须一并替换。

## 验证方式（Verification）
- 检查依赖树中 `@ai-sdk/provider-utils` 版本。
- 在测试环境使用指向内网保留地址（如 `127.0.0.1` / `169.254.169.254`）的测试域名发起 `downloadBlob` 与 MCP OAuth 发现请求，确认被 `createGuardedFetch()` 或网络出口策略阻断。

## 参考来源（References）
- 原帖：[@sahilmsx404](https://x.com/sahilmsx404/status/2121888906367148173)
- Release Notes：[@ai-sdk/provider-utils@5.0.80](https://github.com/vercel/ai/releases/tag/%40ai-sdk/provider-utils%405.0.80)
