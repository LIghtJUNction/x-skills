---
name: llm-deterministic-scaffolding-pattern
description: 核心 Agent 架构经验：不要让 LLM 直接充当“真值裁判”去判断 Bug 或解析数据，而应让 LLM 只负责编写与修复脚手架（Harness/CSS Selector），由确定性工具（符号执行/静态分析/DOM 选择器）执行最终验证。
category: ai-agents
quality_score: 88
source_urls:
  - https://x.com/stretchcloud/status/2121717559258988660
  - https://github.com/stretchcloud/deepscrape
authors:
  - "@stretchcloud"
date_collected: 2026-11-15
---

# 确定性验证脚手架模式：别让 LLM 当裁判，让它写 Harness

## 适用场景（When to Use）
- 构建自动化代码审计、漏洞挖掘或网页数据抓取 Agent 时，发现让模型直接通读全文并“判断结果是否成立”会导致幻觉与误报在下游层层放大。

## 核心原理与实证对比（Core Insight & Evidence）
让 LLM 判断“某个 Bug 是否真实存在”是错误的分工；**让 LLM 只负责编写/修复脚手架（Scaffolding），把“真值判定”交给确定性工具**，能带来数量级的可靠性提升：

1. **Python 符号执行（Agent + CrossHair）**：开发者很少手写符号执行所需的断言与数据库 Mock。让编码 Agent 代写这些枯燥脚手架后，CrossHair 的函数覆盖率从 `4.5%` 跃升至 `81%`，在 11 个开源 Web 应用（116 万行代码）中发现 **1,050 个可复现 Bug**（其中 221 个被纯 LLM 代码审查完全漏掉）。
2. **C/C++ 内存安全（SAILOR）**：将静态分析 + 符号执行与“仅负责编写和修复 Test Harness 的 LLM”结合，在 10 个真实项目中确认了 **379 个漏洞**；而给完全自治的编码 Agent 同样代码库且不限轮次，仅确认了 12 个。若移除 SAILOR 中的 Harness 修复循环，其产出直接跌至 0。
3. **网页抓取实践（DeepScrape）**：模型不再每次重读页面去“理解数据含义”，而是**一次性生成 CSS Selector**，后续所有页面由选择器确定性提取；只有当网页结构真正发生变化时，才重新唤醒 LLM 修复选择器。

## 落地原则（Design Rule）
- 将工作流拆分为：`LLM 生成/修复确定性脚手架 → 确定性引擎执行与判定 → 仅在结构/编译失败时回调 LLM 修复脚手架`。

## 参考来源（References）
- 实践项目：[stretchcloud/deepscrape](https://github.com/stretchcloud/deepscrape)
- 原帖总结：[@stretchcloud](https://x.com/stretchcloud/status/2121717559258988660)
