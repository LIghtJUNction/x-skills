---
name: deepscrape-llm-healed-selectors
description: 基于真实自建爬虫翻车复盘的网页抓取架构模式：使用 DeepScrape 一次性生成确定性 CSS 选择器并复用，仅在页面结构变更时调用 LLM 自愈，并通过 MCP 接入 Agent。
category: ai-agents
quality_score: 76
source_urls:
  - https://x.com/stretchcloud/status/2121908567762485341
  - https://x.com/chika_osita_/status/2121806442701201793
  - https://github.com/stretchcloud/deepscrape
authors:
  - "@stretchcloud"
  - "@chika_osita_"
date_collected: 2026-11-15
---

# DeepScrape：用“LLM 自愈的确定性 CSS 选择器”替代每次请求重读网页

## 适用场景（When to Use）
- 需要为 AI Agent（如 Claude、Cursor）或数据管道提供网页结构化抽取（Markdown、HTML、截图、表格、变更追踪），同时避免每抓取一次网页就消耗一次 LLM 推理成本。
- 评估自建网页抓取栈（替代 Firecrawl / Tavily）时，需要规避纯住宅代理 + 临时 FastAPI 爬虫在真实流量下崩溃的架构陷阱。

## 核心原理 / 背景（Core Concept）
### 自建爬虫的真实翻车教训
用 FastAPI + 住宅代理池拼凑自建抓取服务在干净页面上看似正常，但一旦面对真实互联网流量就会失效：
- Cloudflare JS 质询（Challenges）、Canvas 指纹识别与无头浏览器检测，即便走真实住宅 IP 依然会被拦截。
- 最终往往不得不在最难抓取的 20% 页面上按 Zyte 费率付费兜底，同时还要自己维护脆弱的代理池，变成“第二份全职工作”。

### DeepScrape 的核心模式：一次推理，确定性复用，变更时自愈
- **传统 LLM 抓取的问题**：每次拉取页面都让 LLM 重新阅读整页并提取数据，成本高、延迟高、输出不稳定。
- **DeepScrape 方案**：针对每种站点页面结构，仅调用一次 LLM 生成**确定性 CSS 选择器（Deterministic CSS Selector）**；后续所有请求直接复用该选择器提取数据，**只有当页面结构实际发生变化导致提取失败时，才再次唤醒 LLM 修复（Heal）选择器**。
- 将昂贵的推理成本从“按请求次数（per request）”降为“按站点结构变更次数（per site shape）”。

## 实操步骤（Step-by-Step）
1. **部署并接入 DeepScrape MCP Server**：
   - 获取开源项目 `stretchcloud/deepscrape`。
   - 将其作为 MCP Server 配置到 Claude 或 Cursor 等 Agent 客户端中，使 Agent 将目标站点作为结构化数据源直接查询。
2. **执行结构化抽取与变更追踪**：
   - 首次针对目标站点生成并缓存确定性 CSS 选择器。
   - 后续按需输出 Markdown、HTML、截图（Screenshots）、表格（Tables）或开启页面变更追踪（Change Tracking）。
3. **处理页面改版**：
   - 当目标站点 DOM 结构变更时，触发选择器自愈流程重新生成 CSS 选择器，无需人工重写解析脚本。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要低估反爬基础设施复杂度**：自建抓取并非错误决定，但底层网络与反指纹基础设施需要认真工程化，切忌用周末拼凑的 FastAPI + 代理池直接扛生产流量。
- **区分适用边界**：对于高度依赖动态交互或强反爬（Cloudflare JS / Canvas 指纹）的目标站点，仍需依赖成熟的反检测执行层，选择器缓存主要解决的是**解析层**的 LLM 重复调用开销。

## 验证方式（Verification）
- 对同一模板站点连续发起多次抓取请求，验证仅首次请求触发了 LLM 选择器生成，后续请求均走确定性 CSS 选择器直接返回结构化结果。
- 模拟目标页面 DOM 变更，验证系统能自动触发 LLM 自愈并恢复字段抽取。

## 参考来源（References）
- 原帖解析：[@stretchcloud](https://x.com/stretchcloud/status/2121908567762485341)
- 自建爬虫踩坑原文：[@chika_osita_](https://x.com/chika_osita_/status/2121806442701201793)
- 开源仓库：[stretchcloud/deepscrape](https://github.com/stretchcloud/deepscrape)
