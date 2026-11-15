---
name: qwen-code-terminal-agent
description: 安装、配置并安全加固开源终端编程 Agent Qwen Code（v0.27.4，Apache-2.0），涵盖模型鉴权、Auto Mode 风险控制与守护进程鉴权防护。
category: coding-tools
quality_score: 76
source_urls:
  - https://x.com/miluan1995/status/2121887953706209666
  - https://github.com/QwenLM/qwen-code
  - https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4
  - https://qwenlm.github.io/qwen-code-docs/zh/users/configuration/auth/
authors:
  - "@miluan1995"
date_collected: 2026-11-15
---

# Qwen Code 开源终端编程 Agent 部署与安全配置

## 适用场景（When to Use）
- 需要在终端中运行开源 AI 编程 Agent（Apache-2.0 协议），作为 Claude Code 等闭源工具的开源替代或补充。
- 需要通过 Managed Web Terminal 临时授权访问本地目录、集成飞书/企业微信群通知 webhook，或需要更细粒度的高危操作人工确认机制。

## 核心原理 / 背景（Core Concept）
`QwenLM/qwen-code`（v0.27.4，30K+ Stars）是通义千问官方开源的终端编程智能体（另有独立的 `Qwen Code 1.0 Preview` 分支）。v0.27.4 重点增强了：
- **Managed Agent & Web Terminal**：支持通过临时授权使用浏览器用户的本地目录（不持久化凭证与路径），并通过短期票据做 WebSocket 认证，仅在连接时保持运行时活动。
- **Auto Mode 风险授权**：对破坏性、丢弃内容、共享历史或批量操作强制要求明确授权；复核分类器超时、避免对 HTTP(S) URL 做文件系统查找，并在开启 Full Access（`yolo`）模式时用破坏性警示色标出。
- **IM 集成**：新增只发送、不接收的飞书自定义机器人与企业微信群 webhook，支持长回复按序分段送达。

## 实操步骤（Step-by-Step）
1. **安装 Qwen Code**（任选其一）：
   - **独立安装脚本（Linux / macOS）**（建议先审查脚本内容再执行）：
     ```bash
     curl -fsSL https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen-standalone.sh | bash
     ```
   - **npm 全局安装**（需 **Node.js 22+**）：
     ```bash
     npm install -g @qwen-code/qwen-code@latest
     ```
   - **Homebrew（macOS）**：
     ```bash
     brew install qwen-code
     ```
2. **初始化与模型认证**：
   - 安装后重启终端，进入目标项目目录执行 `qwen`。
   - 按提示或输入 `/auth` 配置接入点（支持 `chat.qwen.ai` Plus/Pro 订阅、QwenCloud Token Plan / API Key、阿里云 ModelStudio，以及 DeepSeek、Grok、MiniMax、Kimi、OpenRouter 或自定义本地/代理接口）。
   - **注意**：需手动选择中国区或国际平台，界面语言不会自动切换接入点。
3. **密钥与守护进程安全配置**：
   - 将敏感 API Key 存入不被 Git 提交的 `.env` 文件，避免明文写入 `settings.json`。
   - 若在共享或不信任的机器上启动 Web/守护进程服务（`qwen serve`），必须设置鉴权：
     ```bash
     export QWEN_SERVER_TOKEN="<your-strong-token>"
     qwen serve --require-auth
     ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **守护进程默认无鉴权风险**：`qwen serve`（目前仍标为实验性）默认监听 `127.0.0.1:4170` 且**不要求 bearer token**，这意味着本机任何能连上该端口的进程均可调用完整 API（包括执行代码），共享环境务必启用 `QWEN_SERVER_TOKEN` + `--require-auth`。
- **`settings.json` 明文风险**：直接写入 `settings.json` 的密钥为明文存储，切勿误提交到版本库。
- **开源不等于免费推理**：软件本身开源免费，但模型调用额度与费用仍按所选模型供应商方案单独计费。

## 验证方式（Verification）
- 执行 `qwen --version` 确认版本为 `0.27.4` 或更高，在测试仓库运行 `/auth` 完成模型连通性检查。
- 若启用 `qwen serve --require-auth`，验证未携带 `QWEN_SERVER_TOKEN` 的本地请求返回未授权错误。

## 参考来源（References）
- 原帖核查：[@miluan1995](https://x.com/miluan1995/status/2121887953706209666)
- 官方仓库：[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) | [v0.27.4 Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4) | [认证文档](https://qwenlm.github.io/qwen-code-docs/zh/users/configuration/auth/)
