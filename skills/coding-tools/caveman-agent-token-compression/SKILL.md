---
name: caveman-agent-token-compression
description: 使用 JuliusBrussee/caveman 压缩编码 Agent 的输入数据与输出风格并自动路由模型大小，大幅降低按量付费场景下的 Token 账单。
category: coding-tools
quality_score: 83
source_urls:
  - https://x.com/ReignSwords/status/2121887730904805586
authors:
  - "@ReignSwords"
date_collected: 2026-11-15
---

# 使用 JuliusBrussee/caveman 压缩编码 Agent Token 消耗

## 适用场景（When to Use）
- 长期重度使用 Claude Code、Codex、Gemini CLI 等按量付费（pay-per-token）的编码 Agent，账单压力较大。
- 会话中需要频繁喂入大体积日志、CSV、JSON 等脏数据，且希望在不更换底层工具与 API Key 的前提下压低单任务成本。

## 核心原理 / 背景（Core Concept）
`JuliusBrussee/caveman` 通过三层机制削减无效 Token 浪费（而非仅仅让模型“说短话”）：
1. **输出极简化（说得少）**：以极简“原始人”句式输出核心结论与代码修复（例如同一个 React `useMemo` 重渲染修复，常规回答 63 tokens，caveman 版仅 20 tokens）。
2. **输入预压缩（读得少）**：在将日志、CSV、JSON 喂给模型前先做压缩；项目 README 实测整个会话输入减少 33.2%，一份 2.8 万 token 的 CSV 可压缩至 314 tokens。
3. **自动模型路由（按难度选模型）**：简单任务路由给低成本小模型，复杂难题再调用大模型。项目在 85 道真实编程题上的测试结果显示：解题率从 44.3% 变为 43.7%（基本持平），单题成本从 $7.83 降至 $3.59（节省 54%）。

第三方复现与论文参考：Adobe 论文实测成本下降 1.4–2.4 倍，Elastic 复刻版响应 token 减少 63.6%，JetBrains 86 题 A/B 测试显示质量无明显下降。

## 实操步骤（Step-by-Step）
1. **完整安装**（自动接入本机已安装的 Claude Code、Codex、Gemini CLI，无需更换工具或 Key）：
   ```bash
   npx @caveman-ai/cli@latest
   ```
2. **仅试用精简说话风格**（不安装完整套件，仅作为全局 Skill 体验）：
   ```bash
   npx skills add JuliusBrussee/caveman -g
   ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **主要省钱来源并非“说话短”**：如果只是要求模型“简洁回答”，本身就能省下大部分输出 token；`caveman` 在该基线上对输出仅多省约 3%，真正的大头来自**输入数据压缩**与**自动模型路由**。
- **固定规则开销与计费模式限制**：规则提示词本身需要消耗约 1,160 个输入 token。对于按请求次数计费的订阅套餐（如 GitHub Copilot）或极短的偶发对话，无法带来账单收益。
- **HTML 压缩缺陷**：当前版本尚未提供 HTML 压缩器，实测处理 HTML 时 Token 消耗反而增加了 9.9%，涉及大量 HTML 输入的场景应避开或自行预处理。

## 验证方式（Verification）
- 在包含大体积 CSV/JSON/日志的常规排障或重构会话中，对比启用前后的输入/输出 token 用量与单任务费用。
- 核查任务通过率是否保持稳定，并确认未在纯 HTML 处理链路中误触发额外开销。

## 参考来源（References）
- 原帖：https://x.com/ReignSwords/status/2121887730904805586 （`@ReignSwords`）
