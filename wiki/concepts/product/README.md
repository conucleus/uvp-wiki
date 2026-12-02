---
title: Product DTO 与用户表面
type: meta
audience: 产品与前端工程师、协议读者
preread: ../protocol-boundaries.md
status: verified
---

# Product DTO 与用户表面

> 前置阅读：[协议边界（不变量总纲）](../protocol-boundaries.md)
Product DTO 与用户表面定义普通用户和产品前端看到的对象语言：订单、任务、证据、证明、参与方、信任状态和 signal container。它不承载事件重建、索引或 HTTP runtime；这些运行时能力属于 [Chain Services](../services/chain-services.md)。产品表面只关心链上 projection 如何被表达成 DTO，并被独立应用仓的 Order App、宿主前端（经 `@uvp-eth/uvp-client`）和应用仓 adapter 消费。

```text
chain events
  -> rebuildable Chain Services projection (/chain/*)
  -> application-side Product DTO
  -> Order App / host (@uvp-eth/uvp-client) / 应用仓 adapter
```

最重要的翻译是从 DSL stage 到 Product task：

```text
stage.receiveSignals
  -> compiled Hook
  -> emitReady=true
  -> HookReady
  -> ProductTaskDTO
  -> 用户或 executor 提交 Signal
  -> Product proof row
```

## 可运行界面

面向终端用户的 Order App、宿主前端与产品 BFF 维护在 `uvp-eth` 之外的独立应用仓中，底层复用 `uvp-eth` 提供的纯链 SDK `@uvp-eth/uvp-client`（`/core` 与 `/chain-read`）与 `uvp-chain-services` 只读投影。架构截图以各应用仓 README 为准，本页不内嵌图片。

## 协议语言与产品语言

| 协议语言 | 产品表面可以说成 |
| --- | --- |
| `OrderRegistered` | 订单已创建，等待参与方或任务推进。 |
| `StageSupplierAssigned` / `StageSupplierPatchApplied` | 某个 assigned supplier account 被允许提交该阶段动作。 |
| `HookReady` | 一个任务已经可处理。 |
| `SignalSubmitted` | 参与方已提交凭证指纹或确认动作。 |
| `HookStatusChanged` | 条件等待、就绪、取消或仍未满足。 |

普通用户主要看到订单、任务、参与方、证据和 proof。`sourceId`、`signalId`、`hookId`、gas、ABI 等协议字段可以放在高级证明视图中，服务可验证性。

## 用户表面

| 页面 | 作用 |
| --- | --- |
| [Product DTO](dto.md) | 面向普通用户的 order/task/proof/trust DTO，隐藏 hook 和 ABI 细节。 |
| [Signal Container](signal-container.md) | task、evidence、typed data、签名、submit、proof 的产品包装。 |
| [Order App 与客户端](apps.md) | 独立应用仓 Order App、`@uvp-eth/uvp-client` 和应用仓 adapter 如何消费同一套链上投影。 |
| [Product API 端点速查](../../reference/product-api-endpoints.md) | 当前链读 `/chain/*` 与运维路由、以及应用仓 Product API 分界。 |

## 边界

| 层 | 负责什么 |
| --- | --- |
| [Chain Services](../services/chain-services.md) | 纯 TS 只读链索引器：从链事件重建 Postgres 投影，提供 `/chain/*` 通用链读与健康/运维路由。 |
| Product DTO 与用户表面 | 约定普通用户和产品前端如何表达 order/task/proof/trust，以及 signal container 的数据合同（落地在外部应用仓）。 |
| [Order App](../apps/order-app.md) / [UVP Client](../apps/uvp-client.md) | `@uvp-eth/uvp-client` 提供 `/core`（含 Multicall3 `readOrderAdmissibleSignals`）与 `/chain-read`；应用前端注入钱包完成签名与证明展示。 |
| [Zhixu Store](../store/README.md) | 位于 `uvp-eth` 之外的独立姊妹仓（`../zhixu-store`），负责链下目录、资料与运营工作流，不拥有链上执行授权。 |

- Store 与 registry 记录、签名和 opaque refs 属于链下数据层，不能替代链上事件。
- 应用层 Product API 可以准备 typed data、协助广播、返回 proof；授权检查始终由合约执行。协议不变量的唯一总纲见[协议边界](../protocol-boundaries.md)。
- 如果 Product API 返回的状态无法追溯到 event provenance，就属于产品读模型或 workflow 状态，不是链上事实。
- 纯链客户端 SDK 入口为 `@uvp-eth/uvp-client/core` 与 `@uvp-eth/uvp-client/chain-read`；生产运行、密钥治理和 live operator runbook 由执行与运维页面承载。
