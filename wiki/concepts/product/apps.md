---
title: Store 与 Order App
type: meta
audience: 产品与前端工程师
preread: README.md
status: verified
---

# Store 与 Order App

> 前置阅读：[Product DTO 与用户表面](README.md)
Order App 与 uvp-client 站在不同用户位置消费同一套链上事实；`zhixu-registry` 只登记自述与身份声明。本页是索引；各表面的详细边界见对应页面。

| 表面 | 一句话定位 | 详见 |
| --- | --- | --- |
| `zhixu-store` | 位于 `uvp-eth` 之外的独立姊妹仓（`../zhixu-store`），承载链下目录、资料登记与运营工作流。 | [模块地图](../../reference/module-map.md) |
| Order App | 外部应用仓中面向普通参与者的任务前端：待办、提交确认、证据指纹、链上证明、readiness。 | [Order App](../apps/order-app.md) |
| `@uvp-eth/uvp-client` | 浏览器安全的纯链客户端 SDK，仅暴露两个入口：`/core`（合约读写、EIP-712、Multicall3 `readOrderAdmissibleSignals`）与 `/chain-read`（`/chain/*` 只读 HTTP 客户端）。 | [UVP Client](../apps/uvp-client.md)、[Order App 与 UVP Client](../apps/order-app-vs-uvp-client.md) |

共同底线：不拥有订单状态，授权钱包签名才是业务动作。registry 记录不能替代 `PlanRegistered`、`SignalSubmitted` 或 Identity Registry，也不能替参与方生成业务签名。

## Periphery Adapter

资金、担保、AI/MCP、demo executor 可以放在应用仓。它们消费 `UVPStateMachine`、`UVPIdentityRegistry` 的 supplier 名称解析、Product DTO 或 `@uvp-eth/uvp-client`，而不是定义新的核心订单真相。
