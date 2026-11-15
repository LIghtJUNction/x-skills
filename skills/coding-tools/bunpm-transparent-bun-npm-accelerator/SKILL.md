---
name: bunpm-transparent-bun-npm-accelerator
description: Accelerate npm, npx, yarn, and pnpm commands using Bun's engine via bunpm without changing CI/CD scripts or team workflows, with automatic fallback to native package managers.
category: coding-tools
quality_score: 76
source_urls:
  - https://x.com/_yv_3000_/status/2121849493700411426
  - https://github.com/yv3000/bunpmnpm
  - https://www.npmjs.com/package/bunpm-cli
authors:
  - "@_yv_3000_"
date_collected: 2026-11-15
---

# bunpm：无感加速 npm/yarn/pnpm 并自动回退原生工具

## 适用场景（When to Use）
- 团队或现有 CI/CD 流水线重度依赖 `npm install`、`npx`、`yarn add`、`pnpm`，短期内无法整体迁移到 `bun`，但希望获得 Bun 的依赖安装速度。
- 需要零运行时依赖、遇到不兼容命令时自动回退而不破坏构建的透明加速方案。

## 核心原理 / 背景（Core Concept）
`bunpm`（npm 包名 `bunpm-cli`）是一个纯 Node.js 内置模块实现的零运行时依赖 CLI 包装层：
- **可加速路径**：拦截常见的安装与执行命令，静默路由到 Bun 的 C++ 引擎执行。
- **安全回退路径**：对于不安全或 Bun 尚不支持的场景（如 `npm audit`、`publish`、`login` 或 Yarn PnP），立即回退到原生 `npm`/`yarn`/`pnpm` 执行，避免破坏既有行为。

作者在一个 500+ 依赖的 Next.js 仓库上的实测数据：
- 全新安装（Clean install）：`24.8s` → `1.1s`
- 缓存安装（Cached install）：`8.4s` → `0.3s`
- 添加单个包（Add package）：`4.2s` → `0.2s`

## 实操步骤（Step-by-Step）

### 1. 免安装快速体检
在现有项目目录下直接运行环境检查，确认兼容情况：
```bash
npx bunpm-cli doctor
```

### 2. 全局安装
根据团队使用的包管理器任选其一安装：
```bash
npm install -g bunpm-cli
# 或
pnpm add -g bunpm-cli
# 或
yarn global add bunpm-cli
```

### 3. 保持原有命令习惯使用
安装并接管后，日常开发与 CI 脚本无需修改命令，继续使用 `npm install`、`npx`、`yarn add`、`pnpm` 即可。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **发布与审计等敏感命令会回退**：`npm audit`、`npm publish`、`npm login` 以及 Yarn PnP 场景不会走 Bun 加速，会直接回退原生工具，属于预期行为。
- **CI 缓存与锁文件一致性**：在将其引入团队 CI 前，先用 `npx bunpm-cli doctor` 检查当前锁文件与环境，并在独立分支验证锁文件 diff 是否符合预期。

## 验证方式（Verification）
- 运行 `npx bunpm-cli doctor` 确认无报错。
- 在测试仓库分别对比启用前后的 `npm install` 耗时与 `git status`（确认锁文件未被意外破坏）。

## 参考来源（References）
- 原帖作者 `@_yv_3000_`：https://x.com/_yv_3000_/status/2121849493700411426
- GitHub 仓库：https://github.com/yv3000/bunpmnpm
- npm 包主页：https://www.npmjs.com/package/bunpm-cli
