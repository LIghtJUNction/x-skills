---
name: copilotkit-openbot-self-hosted-workspace
description: 部署并配置 CopilotKit 开源的 OpenBot（v1.0.3）自托管 AI 工作区，掌握网关策略拦截、审计与多组件授权/安全边界。
category: ai-agents
quality_score: 74
source_urls:
  - https://x.com/miluan1995/status/2121932263378014212
  - https://github.com/CopilotKit/OpenBot
  - https://github.com/CopilotKit/OpenBot/releases/tag/v1.0.3
authors:
  - "@miluan1995"
date_collected: 2026-11-15
---

# CopilotKit OpenBot 自托管 AI 工作区部署与安全配置

## 适用场景（When to Use）
- 需要为 AI Agent 提供独立的浏览器、文件系统与工具执行环境，并要求所有高危动作（如改文件、对外发送）先经过网关策略校验并记录审计日志。
- 希望在个人电脑（macOS / Windows）或自托管服务器（Docker / WSL2 / Kubernetes）上搭建可接入 OpenAI、Claude、Gemini 或 OpenAI 兼容本地模型及 AG-UI Agent 的工作区。

## 核心原理 / 背景（Core Concept）
`CopilotKit/OpenBot`（MIT 许可，v1.0.3）是一个开源自托管 Agent 应用模板，由三部分组成：
1. **前端与后端**：负责工作区交互、工具调用与网关策略拦截/审计。
2. **CopilotKit Intelligence（独立授权组件）**：负责持久对话与记忆等功能；**若未配置 Intelligence 地址与密钥，后端服务器会拒绝启动**。

## 实操步骤（Step-by-Step）
1. **选择部署方式**：
   - **个人桌面免终端版**：从 Release 页或官网下载公证后的 macOS（Apple Silicon / Intel）`.dmg` 或 Windows x64 签名安装包（个人项目免费，内置本地 Intelligence 许可流程）。
   - **从源码启动（需 Docker、Bun 1.4+、CopilotKit 账号与模型密钥；Windows 需在 WSL 2 Ubuntu 中运行）**：
     ```bash
     cp .env.example .env
     # 在 .env 中填入本地或托管的 Intelligence 地址/密钥及模型 API Key
     bash scripts/start.sh
     ```
     启动后访问 `http://localhost:3010`（应用端口 3010，API 端口 3001）。
   - **免克隆 Docker 镜像模式**：使用官方镜像运行（应用与 API 均暴露在 3001 端口）。
2. **生产与多人访问安全加固**（开放给他人访问前必做）：
   - 删除示例配置中的 `OPENBOT_SINGLE_USER=true`（该项开启时所有访问者均为管理员）。
   - 配置正式登录认证（Google、Microsoft 或 Okta）。
   - 替换示例中的公开 `KEY_ENCRYPTION_KEY`（生产环境使用默认开发密钥会被拒绝启动）。
3. **关闭遥测（可选）**：
   - 桌面版安装结束时取消勾选诊断用量数据，或在服务端通过 `DO_NOT_TRACK` / `COPILOTKIT_TELEMETRY_DISABLED` 环境变量全局禁用。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Linux 桌面包缺失**：v1.0.3 仅提供 macOS 与 Windows x64 桌面包，Linux 需使用 Docker、源码启动或 Kubernetes 部署。
- **许可有效期与联网要求**：个人本地 Intelligence 许可有效期为 30 天（账号正常时可用官方 CLI 续期），且官方将其定位为“面向配备 Docker Desktop 的 macOS 预览，非生产安装”；初次下载、登录与续期均需联网。
- **Helm 文档版本滞后**：README 中的 Helm 示例链接可能仍指向旧版 chart，建议核对对应 Release 资产中的 chart 包。
- **仍需自备模型密钥**：开源模板不包含免费云端推理额度。

## 验证方式（Verification）
- 检查 `scripts/start.sh` 及 `docker-compose.yml`（默认数据库等端口绑定在 `127.0.0.1`）后启动服务，确认应用可访问且无 Intelligence 缺失报错。
- 若用于多人环境，验证未登录请求被拦截且 `OPENBOT_SINGLE_USER` 未启用。

## 参考来源（References）
- 原帖核查：[@miluan1995](https://x.com/miluan1995/status/2121932263378014212)
- 开源仓库：[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | [v1.0.3 Release](https://github.com/CopilotKit/OpenBot/releases/tag/v1.0.3)
