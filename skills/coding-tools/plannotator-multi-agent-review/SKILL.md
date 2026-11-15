---
name: plannotator-multi-agent-review
description: 使用开源工具 backnotprop/plannotator 在本地浏览器中对多 Coding Agent 产出的 Plan、Spec 与代码 Diff 进行划线批注并结构化回传。
category: coding-tools
quality_score: 79
source_urls:
  - https://x.com/zg0820/status/2121768119949832582
authors:
  - "@zg0820"
date_collected: 2026-11-15
---

# Plannotator：多 Coding Agent 计划与代码本地可视化批注工具

## 适用场景（When to Use）
- 同时并行运行多个 Coding Agent（如 3 个以上）时，逐个在终端里翻看多份 Plan、Spec 与 Diff 效率极低。
- 希望在本地浏览器中直接对文档（Plan、Spec、Markdown、HTML）或代码变更划线批注，并将**带精确位置信息的结构化评论**直接回传给 Agent 修改，而非在聊天框里用自然语言描述“第几段不对”。

## 核心原理 / 背景（Core Concept）
`backnotprop/plannotator` 解决的是人机协同中“人类如何高效审阅（Review）”这一层：
1. **结构化精准定位**：在本地浏览器审阅面中直接划线批注，工具会将**附带具体行/段位置的结构化评论**通过 plugin/hook/command 回传给对应 Agent，无需 Agent 反推用户指的是哪一句。
2. **完全本地运行**：所有文档与审查过程均在本地机器完成，文档不出本地环境，不占用原终端交互界面。
3. **多 Agent Inbox 聚合**：内置 **Inbox** 将多个并行 Agent 产出的决策、原型与变体集中收拢到同一界面，减少来回切换窗口的心智开销。

## 实操步骤（Step-by-Step）
1. **接入对应 Agent**：
   - 从 GitHub 获取 `backnotprop/plannotator`，通过 `plugin`、`hook` 或 `command` 方式接入正在使用的 Coding Agent。
   - 当前支持列表包括：Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness、Pi，以及个人助手 Hermes、OpenClaw。
2. **审阅 Plan / Spec / 文档**：
   - Agent 生成 Plan、Spec、Markdown 或 HTML 产物后，在本地浏览器打开 Plannotator 审阅面（或多 Agent 聚合的 Inbox）。
   - 直接在页面上划线添加批注，提交后结构化意见自动回传给 Agent 驱动其修订。
3. **审阅本地改动与远端 PR**：
   - 在代码审查视图中同时支持本地改动与远端 PR 批注，兼容 Git、GitButler、jj、Perforce、GitHub 与 GitLab。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **额外维护成本与 Hook 兼容性**：引入 Plannotator 意味着在 Agent 之上多维护一层浏览器端与插件层；由于接入深度绑定各家 Agent 的 hook 机制，**当上游 Agent 版本升级时，hook 偶尔可能出现中断**，需跟进插件更新。

## 验证方式（Verification）
- 在多 Agent 并行场景下，确认各 Agent 的 Plan 与 Diff 能正常汇入 Plannotator Inbox，且在浏览器中划线提交批注后，目标 Agent 能准确接收定位信息并完成对应修改。

## 参考来源（References）
- 原帖作者：`@zg0820` — https://x.com/zg0820/status/2121768119949832582
- 开源项目：`backnotprop/plannotator`
