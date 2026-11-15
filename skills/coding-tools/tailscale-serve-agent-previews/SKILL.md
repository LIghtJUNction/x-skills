---
name: tailscale-serve-agent-previews
description: Configure coding agents (Claude Code, Codex) to expose local dev previews privately to your phone and other devices using Tailscale Serve instead of localhost URLs.
category: coding-tools
quality_score: 72
source_urls:
  - https://x.com/asrrrrrr217/status/2121874982968217814
authors:
  - "@asrrrrrr217"
date_collected: 2026-11-15
---

# 使用 Tailscale Serve 让编码 Agent 自动提供跨设备私有预览

## 适用场景（When to Use）
- 在开发机上使用 Claude Code 或 Codex 构建 Web 应用或本地服务时，需要在手机或同一账户下的其他设备上实时预览效果。
- 希望避免配置路由器端口转发（Port Forwarding），也不想为了临时预览而部署到公网。

## 核心原理 / 背景（Core Concept）
编码 Agent 默认启动本地开发服务器后，通常会直接返回 `http://localhost:<port>` 链接，这类链接无法在手机上直接访问。通过在项目指令文件（`CLAUDE.md` 或 `AGENTS.md`）中固化规则，要求 Agent 使用 `tailscale serve` 将本地端口映射为私有 Tailnet URL 并验证连通性，即可实现“本地开发、手机直连预览”的闭环，且仅对同一 Tailscale 账户下的设备可见。

## 实操步骤（Step-by-Step）

### 1. 准备 Tailscale 环境
1. 在开发电脑和手机上分别安装 Tailscale。
2. 在两台设备上登录同一个 Tailscale 账户。

### 2. 单次使用方式
在 Claude Code 或 Codex 中打开项目后，直接要求 Agent 启动应用并通过 `tailscale serve` 分享预览链接，随后在手机上打开返回的私有链接。

### 3. 固化为项目级 Agent 规则
在项目根目录的 `CLAUDE.md` 或 `AGENTS.md` 中添加如下指令，使 Agent 默认遵循该预览流程：

```markdown
Whenever you share a preview of something running on this computer, use a Tailscale URL instead of localhost. Publish it with Tailscale Serve, verify that the link works, then send it to me.
```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **账户一致性**：电脑与手机必须登录同一 Tailscale 账户（或处于同一授权 Tailnet 内），否则私有链接无法访问。
- **连通性自检**：在 `CLAUDE.md` / `AGENTS.md` 中保留“verify that the link works”要求，确保 Agent 在发送链接前已确认 `tailscale serve` 代理成功且目标服务正在监听。

## 验证方式（Verification）
1. 在 `CLAUDE.md` 或 `AGENTS.md` 中写入上述规则后，让 Agent 启动本地应用并提供预览。
2. 确认 Agent 返回的是 Tailscale 私有域名链接（而非 `localhost`）。
3. 在同一 Tailscale 账户的手机浏览器中打开该链接，确认页面可正常加载。

## 参考来源（References）
- [@asrrrrrr217 原帖](https://x.com/asrrrrrr217/status/2121874982968217814)
