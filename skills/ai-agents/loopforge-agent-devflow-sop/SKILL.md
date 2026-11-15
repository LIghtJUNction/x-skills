---
name: loopforge-agent-devflow-sop
description: 使用腾讯开源的多角色研发工作流编排器 LoopForge，将规划、实现、审查、测试拆分为不同 Agent 角色与确定性脚本门禁，并固化为可复用 SOP，解决单 Agent 写代码跳步与交付不稳定问题。
category: ai-agents
quality_score: 82
source_urls:
  - https://x.com/GreekFireX/status/2121751372727198113
authors:
  - "@GreekFireX"
date_collected: 2026-11-15
---

# LoopForge：多角色编程 Agent 交付纪律与 SOP 编排

## 适用场景（When to Use）
- 使用单一编程 Agent（如 Claude Code）修 Bug 或开发功能时，经常出现“这次写了测试、下次跳过测试”“自己审自己代码流于形式”“干到一半停住无人察觉”等交付不一致问题。
- 多人共享一套 Agent 工作流的研发团队需要留存“谁提的需求、哪个角色修改、谁签字审批、消耗多少 Token”的完整审计与 SOP 链路。

## 核心原理 / 背景（Core Concept）
LoopForge（腾讯开源）的设计原则是**不让单个 Agent 包圆全流程**，而是通过状态机式的研发流水线控制 AI 编码的交付纪律：
1. **角色拆分与异构模型路由**：将规划（Plan）、实现（Implement）、审查（Review）、测试（Test）拆分为独立角色；每个角色可分别挂载不同的 CLI 工具与模型（支持 CodeBuddy、Codex、Claude Code、OpenCode、Cursor CLI、Kimi Code 等 10 种）。
2. **确定性脚本卡点**：在 Agent 环节之间插入脚本步骤，强制运行 `build` 与 `test`，避免由模型口头宣称“构建通过”。
3. **人工审批与定点打回**：关键节点设置人工审批门禁；审批不通过时直接打回至指定步骤重做。
4. **SOP 固化与 Token 记账**：将跑通的流程保存为标准 SOP，后续需求按同一套 SOP 走完再开 PR，并记录各环节 Token 消耗。

## 实操步骤（Step-by-Step）

### 模式一：本地单机快速接入 Claude Code（无须独立部署服务端）
在项目根目录执行安装：
```bash
npx -y loopforge-cli@latest install claude
```
随后在 Claude Code 中直接通过斜杠命令启动标准研发流：
```text
/start-devflow "给登录接口加上失败次数限制"
```

### 模式二：团队自部署平台（需 Docker 与 Python 3）
1. 克隆仓库并启动服务（默认监听 `8090` 端口）：
```bash
git clone <LoopForge-repo-url>
cd LoopForge
./start.sh
```
2. 若国内拉取 `ghcr` 镜像较慢，按 README 指定镜像地址启动：
```bash
MIRROR=<mirror-url> ./start.sh
```
3. 打开终端打印的访问地址（默认 `http://<host>:8090`）。新账号自带演示项目（包含 1 个脚本步骤 + 1 道人工审批），**无需 API Key 即可点击 Run SOP 体验流程在审批节点暂停等待签字**。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **公网/云服务器部署安全加固**：
  - 默认配置会监听所有网卡，且登录页允许自助注册；同时沙箱直接使用了宿主机的 Docker socket，官方明确标注**仅适合受信任的团队内部使用**。
  - 若需部署到云服务器，务必先在 `.env` 中配置关闭自助注册并启用 HTTPS：
    ```env
    AGENTFLOW_ALLOW_SIGNUP=false
    ```
- **语言与辅助模型绑定限制**：当前聊天界面仅支持中文；需求澄清、通知摘要等辅助功能固定调用 CodeBuddy 模型，且相关模型费用需自行承担。
- **定位区分**：LoopForge 专注研发交付纪律（SOP、门禁、角色隔离与审计），并非通用对话式工作流平台（如 Dify）。建议个人开发者先用 Local 模式试用，确认 SOP 收益后再部署团队平台版。

## 验证方式（Verification）
- **平台版演练验证**：使用内置演示项目点击 `Run SOP`，确认流水线能自动执行前置脚本并在人工审批节点挂起，等待签字放行或打回。
- **本地 CLI 验证**：在 Claude Code 中触发 `/start-devflow` 后，观察流程是否按规划 → 实现 → 确定性测试/构建 → 审查的顺序推进并记录状态。

## 参考来源（References）
- X 原帖（@GreekFireX）：https://x.com/GreekFireX/status/2121751372727198113
