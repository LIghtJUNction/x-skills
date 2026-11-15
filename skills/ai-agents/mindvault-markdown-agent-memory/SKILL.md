---
name: mindvault-markdown-agent-memory
description: File-first Markdown and Obsidian multi-agent second brain architecture using compiled truth plus append-only timelines without vector DB bloat.
category: ai-agents
quality_score: 76
source_urls:
  - https://x.com/wan_kit_tong/status/2121615939817103360
authors:
  - "@wan_kit_tong"
date_collected: 2026-11-15
---

# MindVault：基于纯 Markdown 与 Obsidian 的多 Agent 知识库架构

## 适用场景（When to Use）
- 需要为自主多 Agent 团队构建长期记忆与个人/团队“第二大脑”，但希望避免 Postgres、Docker 微服务、向量数据库与陈旧 Embedding 带来的运维复杂度。
- 需要保证人类对知识库的完全可控性与可审计性（纯文本、本地文件优先、零外部数据库锁定）。

## 核心原理 / 背景（Core Concept）
MindVault 结合了 `@karpathy` 的 LLM-Wiki（区分“编译后的当前事实”与“仅追加的时间线”）和 `@garrytan` 的 Gbrain（以本地 Markdown 文件作为单一事实来源 SSOT）两套思路，以 100% 纯 Markdown + Obsidian 替代重型 RAG/向量库：
1. **Compiled Truth + Append-Only Timelines**：当新事实出现时，笔记正文的当前结论会被干净地重写更新；而历史证据则严格追加在 `<!-- timeline -->` 标记之下，避免笔记变成补丁堆砌的“缝合怪”。
2. **Canonical Multi-Agent Fleet**：按职责划分角色（如 Chief of Staff、Intelligence、QC、Specialists），并对所有外部动作设置强制人工审批门（Human Approval Gate）。
3. **自动化自检（Self-Healing）**：每周由 SOP Agent 执行 A1–A9 健康检查，在不盲目篡改正文内容的前提下维护知识库一致性。
4. **隐私与解耦**：零遥测、零外部数据库锁定，将个人隐私身份信息与共享的 Agent 规则完全隔离。

## 实操步骤（Step-by-Step）
1. 克隆并查看开源仓库：
   ```bash
   git clone https://github.com/Jason-tyj/mindvault
   ```
2. 按仓库中的架构蓝图初始化本地 Obsidian / Markdown 目录作为 SSOT，并将私人身份配置与共享 Agent 规则目录分离。
3. 在笔记模板中区分当前结论区与 `<!-- timeline -->` 历史追加区，配置多 Agent 角色分工与外部操作的人工审批门。
4. 启用每周定时执行的 SOP Agent，运行 A1–A9 健康审计以清理或标记异常节点。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要把时间线和当前结论混写**：历史变更必须严格追加在 `<!-- timeline -->` 下方，当前结论应直接重写保持简洁，否则多 Agent 读写时上下文会迅速膨胀且自相矛盾。
- **外部动作必须保留审批门**：自主 Agent 车队在执行对外发送、发布或修改外部系统前，必须经过人类审批，防止错误认知扩散到外部世界。

## 验证方式（Verification）
- 更新一条事实记录后，检查目标 Markdown 文件当前结论是否已覆盖更新，且旧证据是否完整保留在 `<!-- timeline -->` 下方。
- 运行周度 A1–A9 健康检查，确认审计报告无未处理的结构错误且未误改正文内容。

## 参考来源（References）
- 原帖：[@wan_kit_tong](https://x.com/wan_kit_tong/status/2121615939817103360)
- GitHub 仓库：[Jason-tyj/mindvault](https://github.com/Jason-tyj/mindvault)
