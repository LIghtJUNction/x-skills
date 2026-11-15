---
name: github-actions-prompt-injection-npm-supply-chain
description: 安全复盘：针对 @openai/codex 仓库的 GitHub Actions 提示词注入如何串联沙箱逃逸与缓存投毒威胁官方 npm 包发布链路，及开发工具自动更新冷却期建议。
category: security
quality_score: 89
source_urls:
  - https://x.com/SaifuddinAmri__/status/2121835397454123386
  - https://depi.security/blog/20261111-backdooring-codex/
authors:
  - "@SaifuddinAmri__"
date_collected: 2026-11-15
---

# GitHub Actions 提示词注入威胁 npm 发布链路的攻击链与防御

## 适用场景（When to Use）
- 在开源或企业仓库的 GitHub Actions CI/CD 流水线中接入 AI Coding Agent 自动处理 Issue、PR 或代码审查。
- 管理高频下载的 CLI / npm / PyPI 开发工具的自动更新策略。

## 真实攻击链拆解（Attack Chain）
安全研究团队 Depi 在 OpenAI Codex 仓库中演示了一条完整的供应链攻击链（非内存破坏漏洞，起点仅仅是一段放在合适位置的文本）：
1. **GitHub Actions 提示词注入**：外部输入触发自动化工作流中的 Agent 读取恶意构造的文本指令。
2. **Agent 沙箱内代码执行**：被诱导的 Agent 在 CI 沙箱中执行攻击者指令。
3. **沙箱逃逸（Sandbox Escape）**：突破 CI/Agent 沙箱隔离边界。
4. **记忆与缓存投毒（Memory & Cache Poisoning）**：污染持久化状态或构建缓存，进而触及最终发布到官方 npm 包（`@openai/codex`）的制品链路。

*(注：OpenAI 已修复核心漏洞，普通用户无需额外打补丁。)*

## 防御与运维建议（Takeaways）
1. **CI 中的 Agent 严禁拥有发布凭证**：处理外部 PR/Issue 的 AI 工作流必须运行在无发布 Token、无持久化可写缓存的隔离环境中。
2. **为开发工具自动更新设置冷却期（Cooldown）**：更新要快，但**不要在发版第一秒全量自动更新**——为开发工具设置短暂的更新冷却期，让社区或安全监控有时间先捕获被投毒的版本。

## 参考来源（References）
- 技术报告：[Backdooring Codex (Depi Security)](https://depi.security/blog/20261111-backdooring-codex/)
- 原帖摘要：[@SaifuddinAmri__](https://x.com/SaifuddinAmri__/status/2121835397454123386)
