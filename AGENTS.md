# AGENTS.md — x-skills 项目规范与工作流

本项目旨在通过 `xurl` 在整个 X（Twitter）平台检索高质量技术帖子、工程实战教程、**一手实践经验/故障复盘**与**优质开源项目**，经过严格筛选与提炼，构建结构化、分类清晰、可直接复用的技术技能库（`skills/`）。

---

## 一、进度跟踪与原始数据路径（重要：均不上传 GitHub）

本项目严格区分**可公开的提炼技能**与**本地原始/过程数据**。以下路径已在 `.gitignore` 中排除，**严禁取消忽略或提交到 GitHub**：

1. **进度跟踪文件**：`./PROGRESS.md`
   - 格式：Markdown（`.md`）文件，位于项目根目录。
   - 用途：记录每轮 `xurl` 搜索的查询语句（Query）、检索时间、候选帖子列表、质量评分、准入/淘汰结论、已生成或更新的 Skill 路径，以及下一轮待检索方向。
   - 上传策略：**不上传到 GitHub**（已在 `.gitignore` 中忽略）。

2. **原始数据目录**：`./raw/`
   - 格式：按日期或主题命名的原始 JSON / 文本文件（例如 `raw/2026-11-15_search_ai-agents.json`、`raw/post_<id>.json`）。
   - 用途：保存 `xurl search`、`xurl read` 等命令拉取的原始响应数据，作为溯源、核验与复查依据。
   - 上传策略：**不上传到 GitHub**（已在 `.gitignore` 中忽略）。

3. **公开交付目录**：`./skills/`
   - 仅将通过质量门槛、经过去重与结构化提炼的 `SKILL.md` 文件放入 `skills/<category>/<skill-slug>/SKILL.md`，随仓库提交。

---

## 二、准入门槛（Admission Thresholds）

任何 X 帖子/长文（Thread）在转化为 Skill 前，**必须同时满足以下全部 5 项硬性准入条件**，缺一不可：

1. **硬核技术价值（Actionable Engineering Value）**
   - 必须包含可落地的技术步骤、架构设计洞察、可复现的命令/配置、核心代码片段、或真实的压测/排障结论。
   - 拒绝纯新闻转发、产品发布通稿、空洞观点或营销文案。
2. **完整性与可复现性（Completeness & Reproducibility）**
   - 帖子本身（含 Thread 后续楼层）或其直接关联的一手资料（GitHub 仓库、Gist、官方文档、技术博客）必须提供足够上下文，使工程师无需猜测即可复现或应用。
3. **一手实践信号（First-Hand Human Signal）**
   - **优先且重点收录真实人类工程师的一手经验**：亲身构建工具、运行基准测试、排查线上故障、架构迁移复盘、真实生产踩坑与权衡取舍（Trade-off）。
   - 严格过滤 AI 批量生成的清单体、低信息量搬运号、洗稿聚合号与无真实上下文的泛泛而谈。
4. **时效性与通用性（Relevance & Utility）**
   - 所涉及的 API、工具链或方法论在当前仍具工程价值（除非明确标注为历史兼容性/迁移参考），且解决的是具有普遍意义的问题，而非单行拼写错误级别的琐碎技巧。
5. **去重与增量原则（No Trivial Duplicates）**
   - 若 `skills/` 中已存在同类主题的 Skill，不得重复新建；若新帖子补充了关键边界条件、更优方案或新版变化，应**合并更新**既有 Skill 并追加来源链接。

### 一票否决项（Auto-Reject）
满足以下任一特征直接淘汰，不计入评分：
- **引流/私信钓鱼贴**：如“评论区回复 XXX 我私信发你教程/提示词”，正文无实质内容。
- **无依据暴论/纯推广**：无代码、无仓库、无实验数据支撑的夸大宣传或软广。
- **信息残缺且无外链**：关键命令、参数或上下文缺失且无法从公开关联信息中补全。

---

## 三、质量评分标准（Quality Rubric）

通过准入门槛的候选内容按以下 **5 个维度（满分 100 分）** 评估，**总分 >= 70 分** 方可正式立项写入 `skills/`：

| 维度 | 权重 | 评分细则 |
| :--- | :---: | :--- |
| **可操作性与可复现性** | 30 分 | 步骤清晰、命令/代码/配置精确、明确前置条件与验证方式（24+ 为佳） |
| **技术深度与洞察** | 25 分 | 解释了底层原理（Why）、边界条件、Trade-off 或常见坑点（Gotchas） |
| **来源可信度与社区验证** | 20 分 | 一手作者、附带源码/PR/实测数据、评论区有高质量技术讨论或勘误 |
| **结构清晰度** | 15 分 | 问题定义明确，从问题 → 方案 → 实现 → 验证逻辑连贯 |
| **独特性与信噪比** | 10 分 | 解决真实痛点，而非官方文档首页即可轻易查到的基础用法 |

- **90–100 分**：典范级实战 Skill，优先精选并完善示例与注意事项。
- **70–89 分**：合格准入，提炼核心步骤、命令与避坑指南后入库。
- **< 70 分**：不入库，在 `PROGRESS.md` 中记录淘汰原因。

---

## 四、分类体系（Category Taxonomy）

所有 Skill 统一存放在 `skills/<category>/<skill-slug>/SKILL.md`。当前定义以下一级分类（仅在现有分类明显无法覆盖时才新增）：

| 分类目录 | 涵盖范围 |
| :--- | :--- |
| `ai-agents` | AI Agents、LLM 工作流、MCP、Prompt 工程、RAG、评测（Evals）、本地模型推理与微调 |
| `coding-tools` | CLI 工具、IDE/编辑器工作流、Git 高级技巧、终端效率、代码搜索与调试工具 |
| `frontend-ui` | React/Next.js、CSS 现代特性、WebGPU/Canvas、动画、性能优化与设计系统 |
| `backend-infra` | 分布式系统、数据库调优、Docker/容器、Kubernetes、Linux 内核/网络、高并发架构 |
| `security` | 应用安全、认证鉴权、沙箱隔离、漏洞分析与逆向工程、供应链安全 |
| `productivity-ops` | CI/CD、DevOps 自动化脚本、可观测性（Logging/Tracing/Metrics）、故障排查 SOP |

---

## 五、SKILL.md 编写规范

每个 Skill 目录至少包含一个 `SKILL.md`，采用标准 YAML Frontmatter + 结构化正文：

```markdown
---
name: <skill-slug>
description: <一句话说明该技能解决什么问题以及何时使用>
category: <一级分类名>
quality_score: <0-100>
source_urls:
  - https://x.com/<user>/status/<id>
authors:
  - "@<handle>"
date_collected: YYYY-MM-DD
---

# <技能标题>

## 适用场景（When to Use）
...

## 核心原理 / 背景（Core Concept）
...

## 实操步骤（Step-by-Step）
...

## 常见坑点与注意事项（Pitfalls & Gotchas）
...

## 验证方式（Verification）
...

## 参考来源（References）
...
```

编写原则：
- **忠实于一手事实**：所有命令、参数、版本号、性能数据必须来自已查看的帖子原文或可信关联文档，禁止脑补未验证的细节。
- **去噪提炼**：去除 X 帖子的情绪化表达与废话，保留可执行的工程干货。
- **保留溯源**：在 `source_urls` 和 `References` 中准确标注原帖链接与作者。

---

## 六、标准执行工作流（xurl Search & Curation）

1. **检索（Search）**：使用 `xurl search "<query>" -n <count>` 检索技术教程、实战经验与优质开源项目；对于长文帖（Note Tweet），务必使用 `/2/tweets?ids=...&tweet.fields=note_tweet,public_metrics,entities,created_at,author_id&expansions=author_id` 拉取完整 `note_tweet.text` 与展开后的 `expanded_url`。
2. **落盘原始数据（Archive Raw）**：将 `xurl` 返回的原始 JSON 结果保存到 `raw/` 目录（不上传 GitHub）。
3. **筛选与评分（Filter & Score）**：依据“准入门槛”和“质量评分标准”对候选帖子打分，淘汰低质与重复内容。
4. **构建/更新技能（Build Skills）**：为通过 >= 70 分的帖子创建或更新 `skills/<category>/<skill-slug>/SKILL.md`。
5. **更新进度（Track Progress）**：将本轮查询词、评估结果、入库 Skill 与待办事项追加记录到根目录 `PROGRESS.md`（不上传 GitHub）。
