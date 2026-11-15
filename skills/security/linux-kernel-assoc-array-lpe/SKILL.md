---
name: linux-kernel-assoc-array-lpe
description: KernelCTF 实战发现的 Linux 内核本地提权漏洞（assoc_array shortcut chain LPE）复现仓库与上游修复 Commit 参考。
category: security
quality_score: 85
source_urls:
  - https://x.com/Nadsec11/status/2121837783564349728
  - https://github.com/Rat5ak/assoc-array-shortcut-chain-lpe
  - https://github.com/torvalds/linux/commit/48691075b0adc590a6831390723e3603dfca76fc
authors:
  - "@Nadsec11"
date_collected: 2026-11-15
---

# Linux 内核 `assoc_array` Shortcut Chain 本地提权（LPE）分析与修复参考

## 适用场景（When to Use）
- Linux 内核安全研究、KernelCTF 漏洞分析或排查内核 `assoc_array` 子系统相关的内存破坏/本地提权补丁合入情况。

## 核心资料与溯源（Technical Artifacts）
作者在准备 KernelCTF 期间发现的 Linux 内核本地提权（LPE）漏洞（当时尚无 CVE 编号，但上游 Linus 分支已合入修复补丁）：
- **PoC 仓库**：[Rat5ak/assoc-array-shortcut-chain-lpe](https://github.com/Rat5ak/assoc-array-shortcut-chain-lpe)
- **上游修复 Commit**：[torvalds/linux@48691075](https://github.com/torvalds/linux/commit/48691075b0adc590a6831390723e3603dfca76fc)
- **演示视频**：[YouTube Demo](https://www.youtube.com/watch?v=RZuY0T6G_zE)

## 排查与防御建议（Verification）
- 维护自有 Linux 内核发行版或容器宿主机内核时，核对是否已包含 commit `48691075b0adc590a6831390723e3603dfca76fc`；仅在授权隔离测试环境（如 QEMU/KVM 沙箱）中运行 PoC 复现。

## 参考来源（References）
- 原帖披露：[@Nadsec11](https://x.com/Nadsec11/status/2121837783564349728)
