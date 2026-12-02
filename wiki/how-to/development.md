---
title: 日常开发
type: how-to
audience: 工程贡献者
preread: quick-start.md
status: verified
---

# 日常开发

> 前置阅读：[快速开始](quick-start.md)
## Workspace 命令

从仓库根目录运行：

```bash
pnpm check
pnpm test
pnpm build
```

协议 fixture 与版本真源：

```bash
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
```

## Package 命令

| Package | 常用命令 |
| --- | --- |
| `@uvp-eth/hook-core` | `pnpm --filter @uvp-eth/hook-core test` |
| `@uvp-eth/compiler` | `pnpm --filter @uvp-eth/compiler test` |
| `@uvp-eth/protocol-bindings` | `pnpm --filter @uvp-eth/protocol-bindings test` |
| `@uvp-eth/chain-read-contract` | `pnpm --filter @uvp-eth/chain-read-contract test` |
| `@uvp-eth/service-runtime` | `pnpm --filter @uvp-eth/service-runtime test` |
| `@uvp-eth/chain-services` | `pnpm --filter @uvp-eth/chain-services check` |
| `@uvp-eth/uvp-client` | `pnpm --filter @uvp-eth/uvp-client test` |
| `@uvp-eth/deploy` | `pnpm --filter @uvp-eth/deploy test` |

## 合约开发

```bash
pnpm contracts:build
pnpm contracts:test
```

单个合约目录（`uvp-contracts`、`uvp-dock` 或 `uvp-periphery`）内也可单独运行 `forge fmt` / `forge test`。

## 改变公共接口后的固定流程

改变 public interface（ABI、event topic、EIP-712 domain、canonical hash、DTO schema 等）后必须：

1. 按 [排障](troubleshooting.md) 中 "ABI Fixture Drift" 一节更新或重生成 fixture。
2. 跑 `pnpm verify:protocol-freeze` 与 `pnpm verify:version-truth`。
3. 检查 chain-services indexer、uvp-client、protocol-bindings、deploy scripts。
4. 在 release note 或 PRD trace 中说明 drift。

接口全景与各 owner 见[公共接口](../reference/public-interfaces.md)。

## 新功能放哪里

新功能属于哪个模块、各模块负责什么和不负责什么，见[模块地图](../reference/module-map.md)。判断口径：协议语义进 `uvp-protocol` 的 package 与 contracts，可重建链索引与 `/chain/*` 读面进 `uvp-chain-services`，浏览器安全纯链 SDK 进 `uvp-client`，部署/演练/运维进 `uvp-deploy`；Store（`../zhixu-store`）、Order App、垂直业务合约（如托管/结算）和产品前端留在 `uvp-eth` 之外的独立仓，不进本仓核心。

跨模块改动需同步各模块内已有的 AGENTS.md（并非所有模块都有），以及相关接口文档。
