---
name: prettier-yuku-ts-parser
description: Speed up TypeScript formatting and CI checks in Prettier 3.10+ using the official Zig-powered Yuku parser plugin (yuku-ts).
category: coding-tools
quality_score: 79
source_urls:
  - https://x.com/webtkdev/status/2121536113945067825
authors:
  - "@webtkdev"
date_collected: 2026-11-15
---

# 使用 Prettier Yuku Zig 解析器插件（`yuku-ts`）加速 TypeScript 格式化

## 适用场景（When to Use）
- 在 CI 流水线或 pre-commit hook 中运行 `prettier --check` 耗时较长，希望在不改变格式化输出的前提下提升 TypeScript 解析与检查速度。
- 项目已升级或可升级至 **Prettier 3.10+**，需要验证新的原生 Zig 解析器插件是否与现有代码库字节级一致。

## 核心原理 / 背景（Core Concept）
Prettier 3.10 新增了官方 **Yuku** 插件（底层为 Zig 编写的解析器），提供 `yuku` 与 `yuku-ts` 两个解析器，但**默认不随主包内置**，且官方发布说明未附带性能数据。

根据一线工程师在 8 核机器上对 `zod` 仓库（512 个 TypeScript 文件）的实测（Prettier `3.10.1`、Yuku 插件 `0.0.3`、关闭缓存取 5 次中位数）：
- `prettier --check`：默认解析器 `5.76s` vs `yuku-ts` `4.07s`（提速约 **1.4 倍**，单次节省约 `1.7s`）。
- 进程内解析 + 格式化（in-process parse + format）：`3.92s` vs `2.71s`。
- 输出一致性：**512/512 文件字节级完全一致（byte-identical）**，且双方均为 0 解析错误。

## 实操步骤（Step-by-Step）
1. **升级并安装插件**
   - 确保项目使用 Prettier `3.10.1` 或更高版本，并将 Prettier 官方 Yuku 插件安装为 `devDependency`。
2. **在 Prettier 配置中启用 `yuku-ts`**
   - 将 Yuku 插件加入 Prettier 配置的 `plugins` 列表。
   - 针对 `.ts`（TypeScript）文件，通过 `overrides` 或 CLI 参数将 `parser` 指定为 `yuku-ts`。
3. **在目标仓库做字节级一致性与耗时基准验证**
   - 先在关闭缓存的情况下对比默认解析器与 `--parser=yuku-ts` 的 `prettier --check` 耗时及差异文件数，确认无额外格式化 diff 后再合入 CI / pre-commit。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **未内置需显式安装**：Yuku 插件不随 Prettier 主包默认安装；若未配置插件直接运行 `--parser=yuku-ts` 会直接报错失败。
- **早期版本覆盖范围有限**：实测基于插件 `0.0.3` 版本且仅在单个纯 TS 仓库（`zod`）验证，**JavaScript 文件（`yuku` 解析器）尚未经过同等级实测**，建议仅先对 `.ts` 文件启用并保留回退配置。

## 验证方式（Verification）
- 确认插件真正生效：在未安装/未加载插件时执行 `prettier --parser=yuku-ts` 应报错；启用配置后执行 `prettier --check` 应正常通过且 0 解析错误。
- 对比开启 `yuku-ts` 前后格式化结果，确认目标仓库已有文件无任何非预期改动（byte-identical）。

## 参考来源（References）
- 原帖实测：[@webtkdev](https://x.com/webtkdev/status/2121536113945067825)
