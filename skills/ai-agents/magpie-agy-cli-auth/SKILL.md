---
name: magpie-agy-cli-auth
description: 在 Magpie 中使用官方本机 agy CLI 驱动插件（@magpie-community/opencode-agy-cli-auth）调用 Gemini 4 Hydrogen，降低传统逆向反代带来的封号风控风险。
category: ai-agents
quality_score: 81
source_urls:
  - https://x.com/kazumi_aura/status/2121724980383846466
authors:
  - "@kazumi_aura"
date_collected: 2026-11-15
---

# Magpie 接入本机 agy CLI 安全运行 Gemini 4 Hydrogen

## 适用场景（When to Use）
- 在 Magpie 中运行 Gemini 4 Hydrogen 进行高频 Tool Calls 与 Subagents 编程工作流。
- 希望替代容易触发 Google 异常流量风控的第三方逆向直连反代方案。

## 核心原理 / 背景（Core Concept）
- **传统逆向反代的高风险**：Gemini 4 Hydrogen 作为专为 Agent 工作流优化的快模型，调用频次极高（高频 Tool Calls + Subagents）。第三方逆向反代通过模拟客户端直连 Google 接口，其 TLS 指纹、OAuth 凭据刷新模式与请求 Header 特征极易触发 Google 异常流量风控，导致账号被封。
- **本机官方 CLI 驱动（ACP 协议）**：使用社区插件 `Antigravity (local agy CLI)`，通过 **ACP（Agent Client Protocol）** 协议直接调度本机已安装并完成正常登录认证的 Google 官方 `agy` CLI。请求完全由官方客户端原生发出，TLS 握手、证书与客户端指纹均为合法原生特征，从而显著降低风控风险。

## 实操步骤（Step-by-Step）
1. 确保本机已安装并正常登录认证 Google 官方 `agy` CLI。
2. 在 Magpie 中安装 `agy` 认证插件（任选一种方式）：
   - **方式 A（图形界面）**：在 Magpie 插件市场中搜索 `agy` 并安装。
   - **方式 B（终端命令）**：
     ```bash
     magpie plugin add @magpie-community/opencode-agy-cli-auth
     ```
3. 在 Magpie 中选择通过该本机 CLI 插件路由 Gemini 4 Hydrogen 请求。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **风险仅是降低，绝非为零**：风控最终裁决权仍在 Google，异常调用行为依然可能触发封禁。
- **强制使用备用小号**：切勿使用绑定主力 GCP 或个人核心数据的 Google 主号运行高频 Agent 任务。
- **控制并发与频次**：虽然 Hydrogen 响应极快，但不要多号开满高并发狂刷，需保持合理的调用间隔。

## 验证方式（Verification）
- 插件安装后，在 Magpie 中发起单次工具调用任务，确认请求通过本机 `agy` CLI 正常响应且无认证或 TLS 报错。

## 参考来源（References）
- 原帖：[@kazumi_aura](https://x.com/kazumi_aura/status/2121724980383846466)
