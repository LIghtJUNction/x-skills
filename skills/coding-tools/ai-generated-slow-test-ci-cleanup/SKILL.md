---
name: ai-generated-slow-test-ci-cleanup
description: 真实排障经验：清理 AI 生成的无效慢测试（grep 源码充当测试、循环内冷启动 node/git init、未关闭版本检查请求阻塞 server.close 3.47s），将单测从 39s 压至 8.8s。
category: coding-tools
quality_score: 87
source_urls:
  - https://x.com/t20000622yy/status/2121894954050163153
  - https://github.com/tt-a1i/test-value
authors:
  - "@t20000622yy"
date_collected: 2026-11-15
---

# 清理 AI 生成的“废测试”与慢测试：本地单测与 CI 提速实战

## 适用场景（When to Use）
- 团队大量使用 AI 编码后，测试套件越来越臃肿：改两行代码本地要等半分钟，推上 CI 动辄跑全量半小时。

## 真实排查出的 3 类典型“AI 慢/废测试”
1. **拿 `grep` 源码充当测试**：只检查文件里有没有某个字符串，不验证真实运行行为，属于毫无价值的废断言。
2. **循环内串行冷启动重型进程**：测试几条参数校验规则，却在循环里串行冷启动几十次 `node` 与 `git init`。
3. **未清理挂载期后台请求阻塞进程退出**：一个工作区测试起服务仅耗时 `13ms`、关库 `2ms`，但 `server.close()` 却卡住 **`3.47 秒`**——排查发现是组件挂载时顺手发了一个检查新版本的外部请求且未在 teardown 时中止/关闭。

## 优化与治理结果（Actions & Results）
- 清理废测试与无关外部请求，并将快慢测试拆池（Test Pool）并行执行：
  - 本机单元测试：`39s → 8.8s`
  - Web 测试：`200s → 68s`
  - CI 避免无意义全量重跑。
- 作者已将这套排查与治理方法沉淀为开源 Skill：[tt-a1i/test-value](https://github.com/tt-a1i/test-value)。

## 验证方式（Verification）
- 使用测试框架的 `--reporter=verbose` 或耗时统计找出单测 Top 10 慢用例，重点检查 `afterEach` / `server.close()` 是否存在未关闭的定时器或网络请求句柄。

## 参考来源（References）
- 开源工具：[tt-a1i/test-value](https://github.com/tt-a1i/test-value)
- 原帖排障分享：[@t20000622yy](https://x.com/t20000622yy/status/2121894954050163153)
