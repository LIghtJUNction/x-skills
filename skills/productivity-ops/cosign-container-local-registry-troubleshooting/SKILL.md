---
name: cosign-container-local-registry-troubleshooting
description: Troubleshoot running the official cosign container image against a local HTTP test registry (entrypoint, writable HOME, --user ownership, --network host, and cluster policy).
category: productivity-ops
quality_score: 82
source_urls:
  - https://x.com/Weichuang145683/status/2121925247654056263
authors:
  - "@Weichuang145683"
date_collected: 2026-11-15
---

# 官方 Cosign 容器镜像与本地测试仓库排障实录

## 适用场景（When to Use）
- 在本机或 WSL/Linux 隔离测试环境中，使用官方 `cosign` 容器镜像对本地测试镜像仓库（如映射端口的 `kind-registry`）执行签名与验签（`sign` / `verify`）时遇到命令报错、权限拒绝或 TLS/网络不通问题。
- 需要区分“宿主机容器内验签通过”与“集群策略（如 CoreDNS / credentials）实际拉取签名成功”之间的边界。

## 核心原理 / 背景（Core Concept）
作者基于 3.7 版本的隔离实验（**仅限本机 HTTP 隔离测试，严禁用于生产**），总结了在容器中跑通官方 `cosign` 镜像并对接本地测试仓库的 6 个高频卡点及集群侧延伸要求。

## 实操步骤（Step-by-Step）
1. **不要重复写命令名**：
   官方 `cosign` 镜像的 `ENTRYPOINT` 已经是 `cosign`，在 `docker run` 镜像名后直接传 `sign`、`verify` 或 `generate-key-pair` 等子命令即可，不要再写一遍 `cosign`。
2. **用 `--user` 对齐密钥文件属主**：
   生成密钥时会向挂载目录写文件，签名主要读取密钥；通过 `--user` 对齐宿主机当前用户 UID/GID，避免权限冲突（注意不要将某个固定用户号写死为通用方案）。
3. **挂载可写的 `HOME` 目录**：
   `cosign` 运行时需要写入 `/.sigstore`，默认无权限会报错。需显式设置可写的 `HOME`（例如 `-e HOME=/tmp` 或 `-e HOME=/workspace`）。
4. **注意本地 HTTP 端口与 HTTPS 默认行为**：
   当仓库容器端口 `5000` 映射到宿主机 `5001:5000` 时，直接访问 `kind-registry:5001` 会按 HTTPS 失败；改用 `localhost:5001` 可命中宿主机 HTTP 端口（注意这仅是本机测试绕行，不等于解决了 HTTPS 配置）。
5. **Linux/WSL 下使用 `--network host` 访问本机端口**：
   在 Linux/WSL 环境中，为了让容器内的 `cosign` 访问宿主机的 `localhost:5001`，需加上 `--network host`。
6. **本地交互确认与校验参数差异**：
   仅在本机实验时可使用 `COSIGN_YES=true` 跳过交互确认。
   - `cosign sign` 支持 `--insecure-skip-verify`；
   - `cosign verify` **不接受** `--insecure-skip-verify`（且该参数会弱化校验，非 HTTP 推荐方案）。
7. **打通集群策略侧访问**：
   宿主机命令行核对通过，不代表 Kubernetes 集群策略引擎能拉取到签名。若使用本机测试仓库，还需在集群侧配置 CoreDNS 主机条目，并开启 `credentials.allowInsecureRegistry` 才能访问到该本地仓库。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **严禁将 HTTP 测试配置带入生产**：`localhost` HTTP、`--network host`、`COSIGN_YES=true`、`--insecure-skip-verify` 及 `allowInsecureRegistry` 均仅用于本机隔离实验。
- **区分 `sign` 与 `verify` 的参数支持**：不要把 `sign` 的 `--insecure-skip-verify` 直接套用到 `verify` 命令上。

## 验证方式（Verification）
- 在容器内依次执行密钥生成、对本地测试仓库镜像执行 `sign` 与 `verify`，确认无 `/.sigstore` 权限错误与 HTTPS 握手失败；随后在集群侧部署受策略保护的测试 Pod，确认集群能通过 CoreDNS 正常拉取并验证签名。

## 参考来源（References）
- 原帖：[@Weichuang145683](https://x.com/Weichuang145683/status/2121925247654056263)
