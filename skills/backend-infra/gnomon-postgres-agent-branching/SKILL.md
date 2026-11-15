---
name: gnomon-postgres-agent-branching
description: 开源 PostgreSQL 扩展 Gnomon（bitsinfra/gnomon）：让每个 AI Agent 在真实 Postgres 数据库的独立零拷贝分支上运行，通过 SQL 门禁审查变更并支持一键回滚。
category: backend-infra
quality_score: 87
source_urls:
  - https://x.com/thomas_rehmer/status/2121867124016644133
  - https://github.com/bitsinfra/gnomon
authors:
  - "@thomas_rehmer"
date_collected: 2026-11-15
---

# `Gnomon`：把 Git PR 与分支隔离带入 PostgreSQL 数据库行

## 适用场景（When to Use）
- 需要让 AI Agent 直接读写业务数据库（如客服退款、数据订正、自动化运维），但不能允许 Agent 直接在生产主库上执行不可逆的 `UPDATE`/`DELETE`。

## 核心机制（How It Works）
[bitsinfra/gnomon](https://github.com/bitsinfra/gnomon) 将“Pull Request”工作流引入 PostgreSQL 15–18（支持自建及 RDS、Aurora、Supabase）：
1. **瞬时零拷贝分支**：分支可读取 `main` 的全部数据，但仅保存 Agent 修改过的行，无论主库多大都能瞬间创建且不拷贝全量数据。
2. **数据库级硬隔离**：Agent 获得独立的数据库角色（Role），即使 Agent 被诱导在 SQL 中显式点名访问 `main` 或其他分支，Postgres 也会直接拒绝。
3. **副作用暂存与并发合并**：Agent 触发的外部调用（邮件、支付、Webhook）均暂存在分支中，直到合并通过才真正发出；计数类字段自动累加，JSON 按 Key 合并，真正冲突交由人工或查询裁决。
4. **SQL 门禁与一键回滚**：合并前展示每一行、每一个字段的修改前后对比，并运行 SQL 校验规则（例如“仅当所有检查通过且最多修改 20 行时才允许合并，否则转人工审批”）；支持通过一条命令锁定 Agent 并按最新顺序撤回已合并变更。
5. **可重放审计**：记录每次变更的 Agent、运行 ID、原因以及每次读取的时间点，重放可精确还原 Agent 当时读到的行。

## 参考来源（References）
- 项目仓库：[bitsinfra/gnomon](https://github.com/bitsinfra/gnomon)（含 TypeScript / Python SDK 与 MCP Server）
- 原帖解析：[@thomas_rehmer](https://x.com/thomas_rehmer/status/2121867124016644133)
