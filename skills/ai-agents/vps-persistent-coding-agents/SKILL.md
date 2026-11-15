---
name: vps-persistent-coding-agents
description: 使用 $20/月 Linux VPS + Tailscale + Caddy + Orca 构建 24/7 持久化 AI 编码 Agent（Claude Code / Codex）开发环境，实现手机与桌面端无缝接力会话。
category: ai-agents
quality_score: 80
source_urls:
  - https://x.com/max_founder/status/2121920998932951320
authors:
  - "@max_founder"
date_collected: 2026-11-15
---

# 基于轻量 Linux VPS 的 24/7 持久化 AI Coding Agent 工作流

## 适用场景（When to Use）
- 希望 24 小时持续运行 Claude Code、Codex 等命令行编码 Agent，但不想购置 Mac mini 等本地常驻硬件。
- 需要在手机端随时发起任务，随后在桌面端无缝接管**同一个文件系统、同一套环境与同一个 Agent 会话**。

## 核心架构（Core Architecture）
用一台约 $20/月（4 vCPU / 8GB RAM）的云端 Linux VPS 替代本地常驻主机，刻意避免 Docker / Kubernetes 等重型编排，将状态与会话集中保存在服务端：

```text
[手机 / 桌面端] --(Tailscale 私有内网)--> [Linux VPS (4 vCPU, 8GB RAM)]
                                             ├── Caddy（应用内网路由）
                                             ├── 原生运行时（PHP / Node / MySQL / Redis）
                                             ├── Claude Code / Codex + Orca
                                             └── AGENTS.md / CLAUDE.md（项目规范）
```

## 实操要点（Implementation Steps）

1. **云主机选型与基础环境**
   - 选择约 $20/月、4 vCPU / 8GB RAM 的 Linux VPS，免去家庭断电、断网与硬件维护成本。
   - 在机器上直接原生运行项目依赖（如 PHP、Node、MySQL、Redis 等），保持持久化文件系统，避免容器层带来的额外复杂度。
2. **私有网络与内网路由**
   - 使用 **Tailscale** 建立个人设备（手机、笔记本、台式机）与 VPS 之间的私有加密连接，无需将开发服务暴露到公网，也无需配置端口转发。
   - 使用 **Caddy** 将不同开发项目的本地端口路由到清晰的内网域名/路径。
3. **跨端持久化 Agent 会话**
   - 在 VPS 上安装并运行 Claude Code、Codex 与 Orca。
   - 由于代码库、依赖、数据库和 Agent 会话都驻留在服务端，设备只是接入终端：可在手机端启动会话下达任务，离开笔记本后 Agent 仍持续执行，回到桌面端即可直接重连同一会话继续。
4. **打通自动化部署与可复现配置**
   - 将开发服务器上的 `git commit` & `git push` 直接接入自动化部署流水线（Idea → Agent → Code → Test → Commit → Production），无需再手动 SSH 到生产机执行部署命令。
   - 在代码仓库旁维护 `AGENTS.md` 和 `CLAUDE.md`，并配合轻量 CLI 标准化项目创建与环境配置，确保需要时可快速重建另一台开发机。

## 常见坑点与权衡（Pitfalls & Trade-offs）
- **去容器化的取舍**：放弃 Docker/K8s 换取了极简心智负担与直接调试能力，但多项目间若存在严格语言版本冲突，需配合版本管理器隔离。
- **自动化部署安全**：即使流程可直达生产，仍必须依赖自动化测试与检查门禁把关，避免未验证变更直接上线。

## 验证方式（Verification）
- 从手机端通过 Tailscale SSH 连入 VPS 启动 Claude Code/Codex 任务，断开后在桌面端重连同一会话，确认上下文与文件系统状态完全一致。

## 参考来源（References）
- 原帖：[@max_founder](https://x.com/max_founder/status/2121920998932951320)
