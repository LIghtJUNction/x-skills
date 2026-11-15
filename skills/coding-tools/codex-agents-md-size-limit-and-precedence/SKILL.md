---
name: codex-agents-md-size-limit-and-precedence
description: Diagnose and configure OpenAI Codex AGENTS.md loading order, 32 KiB silent truncation (project_doc_max_bytes), AGENTS.override.md precedence, and fallback filenames.
category: coding-tools
quality_score: 85
source_urls:
  - https://x.com/MarcusLee0619/status/2121793559921594640
  - https://x.com/imocone/status/2121914778318721073
authors:
  - "@MarcusLee0619"
  - "@imocone"
date_collected: 2026-11-15
---

# Codex AGENTS.md 加载优先级、32 KiB 静默截断与调试验证

## 适用场景（When to Use）
- 使用 OpenAI Codex（或兼容 `AGENTS.md` 的代理）时，发现子目录或项目根目录中的规则似乎没有生效。
- 仓库存在多层嵌套 `AGENTS.md` 或全局 `~/.codex/AGENTS.md`，需要控制加载上限、临时覆盖规则或兼容团队已有文档文件名。

## 核心原理 / 背景（Core Concept）
根据 OpenAI Codex 官方文档，Codex 会在每次运行时动态重建指令链（无缓存需要清理），并跳过空文件。其加载顺序与截断机制如下：
1. 首先加载全局文件 `~/.codex/AGENTS.md`。
2. 随后从 Git 根目录逐级向下加载直到当前启动 Codex 的目录。
3. **每个目录最多加载一个文件**；越靠近当前工作目录的指令文件在 Prompt 中位置越靠后，因此优先级越高（覆盖上层规则）。
4. **32 KiB 静默截断**：当所有已加载指令文件的累计大小达到 `project_doc_max_bytes`（默认 `32 KiB`）时，Codex 会停止继续添加后续指令文件，且**不会报错提示**，导致深层或靠后的规则被静默丢弃。

## 实操步骤（Step-by-Step）
1. **保持指令精简，避免触及 32 KiB 上限**
   - 将全局 `~/.codex/AGENTS.md`、仓库根目录及各子目录的 `AGENTS.md` 控制在简洁的硬性规范内（如布局约束、兼容性检查、lint 要求），不要写成冗长文档。
2. **使用 `AGENTS.override.md` 做临时覆盖**
   - 若需在某个目录临时覆盖规则而不修改或删除原 `AGENTS.md`，可在同一目录下创建 `AGENTS.override.md`（同目录内 `AGENTS.override.md` 优先级高于 `AGENTS.md`）。
3. **调整大小上限与自定义备用文件名**
   - 编辑 `~/.codex/config.toml`，按需提高字节上限或注册团队现有的指南文件名：
     ```toml
     project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
     project_doc_max_bytes = 65536
     ```
4. **验证实际加载进上下文的指令**
   - 运行以下命令让 Codex 复述当前生效的全部指令，确认未发生截断或遗漏：
     ```bash
     codex --ask-for-approval never "Summarize the current instructions."
     ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **全局与嵌套文件共同计入上限**：`~/.codex/AGENTS.md`、仓库根目录 `AGENTS.md` 以及每一层子目录的指令文件都会累加计算进 `project_doc_max_bytes`。
- **同目录单文件限制**：每个文件夹只会加载一个指令文件；存在 `AGENTS.override.md` 时会覆盖同目录的 `AGENTS.md`。
- **跨工具复用**：根目录的 `AGENTS.md` 规范同时可被 Cursor、Gemini CLI、Copilot 等工具识别，但仍需以各自上下文预算为准。

## 验证方式（Verification）
- 执行 `codex --ask-for-approval never "Summarize the current instructions."`，检查输出摘要中是否完整包含预期目录层级的规则，尤其是最深层子目录的规则未被 32 KiB 上限截断。

## 参考来源（References）
- [@MarcusLee0619](https://x.com/MarcusLee0619/status/2121793559921594640)
- [@imocone](https://x.com/imocone/status/2121914778318721073)
