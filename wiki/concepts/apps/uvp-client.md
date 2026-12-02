---
title: UVP Client
type: explanation
audience: 执行者、集成工程师
preread: order-app-vs-uvp-client.md
status: verified
---

# UVP Client

> 前置阅读：[Order App 与 UVP Client](order-app-vs-uvp-client.md)

`@uvp-eth/uvp-client` 是浏览器安全的纯链客户端 SDK：一个包，两个公开入口（不提供 `uvp-client/node` 或服务端专有入口）。它只负责构造、签名、提交与读取链上事实及 `/chain/*` 通用链读投影，不拥有订单状态、会话、私钥或服务进程。

| 入口 | 负责 | 不负责 |
| --- | --- | --- |
| `@uvp-eth/uvp-client/core` | 链上目标配置、核心与外围合约读写封装、signal 与阶段文件构造/签名/提交、validation、evidence hash，以及基于 Multicall3 批量读取 `UVPStateMachine.signalAdmissionVerdict` 的 `readOrderAdmissibleSignals` | 浏览器/宿主策略、业务后端、私钥托管 |
| `@uvp-eth/uvp-client/chain-read` | 对接 `uvp-chain-services` `/chain/*` 通用链读端点的浏览器安全客户端与 wire DTO 解码 | 业务 DTO、会话、交易广播 |

ABI、EIP-712 typed data 与 canonical hash 单源在 `@uvp-eth/protocol-bindings`；链读 DTO 单源在 `@uvp-eth/chain-read-contract`。

## Core 入口与实时适格读取

订单级实时适格信号（`admissible-signals`）不在 `uvp-chain-services` 路由中计算，而是由 `@uvp-eth/uvp-client/core` 的 `readOrderAdmissibleSignals` 经 Multicall3 直接批量读取链上 `UVPStateMachine.signalAdmissionVerdict`：

```ts
import { readOrderAdmissibleSignals } from '@uvp-eth/uvp-client/core';
```

所有 EIP-712 签名材料由调用方钱包或宿主 provider 提供；包内不读环境变量、不读 `localStorage`、不托管私钥。

## Chain-Read 入口

```ts
import { ... } from '@uvp-eth/uvp-client/chain-read';
```

宿主注入 `baseUrl` 与 `fetch`，以强类型解码访问 `uvp-chain-services` 的 `/chain/orders*`、`/chain/plans*`、`/chain/docks*`、`/chain/dock-links/:linkId`、`/chain/suppliers*`、`/chain/identity-state`、`/chain/sync-state` 与 `/chain/snapshot`。

## 边界

- 不起 HTTP server、不拥有数据库、不做业务裁决。
- 不创建提交者授权表；发信权来自 `UVPStateMachine` 的 `stage -> supplierId` 事实与 `UVPIdentityRegistry.accountOf`。
- 不暴露 `uvp-client/node` 或默认私钥托管；签名权始终留在调用方钱包。
- funding/guarantee/payment 适配留在独立应用仓。

协议不变量总纲见[协议边界](../protocol-boundaries.md)；与 Order App 的分工见 [Order App 与 UVP Client](order-app-vs-uvp-client.md)。
