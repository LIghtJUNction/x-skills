---
name: chrome-modern-web-guidance-eval
description: 在前端项目中接入并实测 Chrome Modern Web Guidance 1.0，量化评估其对 Coding Agent 的通过率、未缓存 token 成本及 legacy-scan 扫描覆盖边界。
category: frontend-ui
quality_score: 93
source_urls:
  - https://x.com/dailingfei3/status/2121790339165917276
  - https://developer.chrome.com/blog/modern-web-guidance-v1
  - https://developer.chrome.com/docs/modern-web-guidance/modernization-workflow
  - https://github.com/GoogleChrome/modern-web-guidance-src/tree/gh-pages/public-evals
authors:
  - "@dailingfei3"
date_collected: 2026-11-15
---

# Chrome Modern Web Guidance 1.0 前端规范接入与实测评估

## 适用场景（When to Use）
- 团队使用 Claude Code、Codex CLI、Cursor 或 Antigravity 等 Coding Agent 开发前端页面，希望避免 Agent 写出过时的 JS/CSS hack 或漏掉无障碍、表单、键盘交互与现代浏览器原生 API。
- 需要评估 `modern-web-guidance` 的真实收益与 token 成本，或使用其 `legacy-scan` 扫描现有前端仓库中的特定反模式。

## 核心原理 / 背景（Core Concept）
Chrome 团队联合 Firefox、Edge 与 MDN 发布的 **Modern Web Guidance 1.0** 为 Coding Agent 提供了一套可查询的现代 Web 开发规范与 Baseline 浏览器兼容性数据。
- **官方评测与独立重算结果（2026-11-13 nightly 228 项任务、1,952 个检查项）**：
  - Claude Code + Opus 5.5：56% → 95%（1087/1952 → 1845/1952），未缓存 token 增加 **28%**。
  - Codex CLI + GPT-6.1 Sol：51% → 86%，未缓存 token 增加 **91%**（接近翻倍）。
  - Antigravity + Gemini 4 Argon：56% → 97%，未缓存 token 增加 **29%**。
- **评测偏差认知**：任务与评分由同一项目按指南出题，部分检查项专门断言是否使用了指南推荐的特定新 API（如 CSS Custom Highlight API 的 `::highlight()`、`CSS.highlights.set()`、`Range`），因此“56% → 95%”代表 Agent 对新 API 规范的遵循度提升，而非普通业务代码的平均收益。
- **`legacy-scan` 定位**：v1.0.0 仅覆盖约 20% 的指南（35 条规则 / 33 份指南），属于“高精度、窄范围”的特定模式扫描器，而非老旧前端代码的全量体检工具。

## 实操步骤（Step-by-Step）
1. **安装规范技能包**（在前端项目根目录执行，推荐使用官方 CLI 以支持后续自动更新）：
   ```bash
   npx modern-web-guidance@latest install
   ```
   （若此前装过预览版，执行 `npx modern-web-guidance@latest update`。）
2. **在 `AGENTS.md` 或 `CLAUDE.md` 中声明浏览器兼容基线**：
   - 明确写明目标基线（例如：“只使用 Baseline Widely available 的特性”），否则 Agent 无法判断可使用的 API 范围。
3. **扫描现有源码中的特定遗留反模式**：
   ```bash
   npx modern-web-guidance@latest legacy-scan src --json
   ```
4. **按需求检索具体指南**（无需调用 LLM 即可本地搜索）：
   ```bash
   npx modern-web-guidance@latest search "modal dialog"
   ```
5. **独立核对官方评测与 Token 成本**（下载 `public-evals` 中的 `evals.json` 后运行）：
   ```bash
   python3 - evals.json <<'EOF'
   import json, sys
   s = json.load(open(sys.argv[1]))['summary']
   print(s['unguidedPassRate'], '->', s['guidedPassRate'])
   u, g = s['unguidedTotalTokens'], s['guidedTotalTokens']
   print('token', round((g['total'] - g['cached']) / (u['total'] - u['cached']) - 1, 2))
   EOF
   ```

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Token 成本差异巨大**：在 Codex CLI 上启用该指南会导致未缓存 token 暴增约 **91%**，按量付费用户需先评估预算。
- **`legacy-scan` 盲区与已知漏报**：
  - 不检测 `keyCode`、`XMLHttpRequest`、`-webkit-box`、`padding-top` 比例 hack 以及 `core-js`/`whatwg-fetch`/`object-assign` 等 polyfill 依赖（实测 0 条发现）。
  - 对文档明确覆盖的 8 类模式（`max-height:9999px` 动画、密码框缺 `autocomplete`、重复 `prefers-color-scheme`、`textarea` 用 `scrollHeight` 自增高、`Enter` 提交未判断输入法组字、CDN 脚本缺 `integrity`、`:invalid` 加载即标红）实测检出 7 条，但在 `click` 事件中仅调用 `showPopover()` 的场景存在漏报。
- **插件路径更新限制**：多数 Agent 专用插件安装方式不支持自动更新，建议优先使用 Chrome CLI 路径并定期核对版本。

## 验证方式（Verification）
- 运行 `npx modern-web-guidance@latest legacy-scan src --json` 确认扫描器可输出结构化结果。
- 使用上述 Python 脚本对下载的 `evals.json` 复算通过率与未缓存 token 增幅，确认与预期成本匹配。

## 参考来源（References）
- 原帖实测：[@dailingfei3](https://x.com/dailingfei3/status/2121790339165917276)
- 官方文档：[Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance/modernization-workflow) | [Public Evals](https://github.com/GoogleChrome/modern-web-guidance-src/tree/gh-pages/public-evals)
