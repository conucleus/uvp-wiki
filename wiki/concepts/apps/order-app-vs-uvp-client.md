---
title: Order App 与 UVP Client
type: explanation
audience: 执行者、集成工程师
preread: ../core/executor.md
status: verified
---

# Order App 与 UVP Client

> 前置阅读：[Executor](../core/executor.md)

Order App 和 `@uvp-eth/uvp-client` 都是 signal producer 的入口，但用户与分层位置不同：Order App 是面向人工参与者的浏览器订单应用（维护在 `uvp-eth` 之外的独立应用仓）；`@uvp-eth/uvp-client` 是 `uvp-eth` 提供的浏览器安全纯链客户端 SDK，供 Order App、宿主前端与外部自动化工具复用。完整说明见 [UVP Client](uvp-client.md)。

## 执行入口

| 入口 | 适合谁 | 事实边界 |
| --- | --- | --- |
| Order App（外部应用仓浏览器前端） | 普通参与者：开单、任务处理、订单房间与证明回看。 | 经 `@uvp-eth/uvp-client`（`/core` 与 `/chain-read`）或应用 BFF 消费链上投影与钱包签名，不拥有订单状态。 |
| `@uvp-eth/uvp-client/core` | 宿主前端、Order App、执行者或适配器。 | 纯链合约读写、EIP-712 签名组装、Multicall3 `readOrderAdmissibleSignals`（调用 `UVPStateMachine.signalAdmissionVerdict`）与事件回放辅助；不读 env/localStorage，不持有私钥。 |
| `@uvp-eth/uvp-client/chain-read` | 需要查询 `/chain/*` 链投影的前端、脚本或 BFF。 | 只读访问 `uvp-chain-services` 的 `/chain/*` 通用链读端点；不改变链上状态。 |

Order App 是人的订单界面；`@uvp-eth/uvp-client` 是宿主集成、前端与自动化工具共享的纯链 SDK。两者最终都落回同一套链上授权与事件证明。

## Order App

Order App 面向人工参与者，只保留清晰的业务履约流程（位于独立应用仓）：

- 钱包连接与参与者身份核对；
- 计划载入/开单与订单房间读面；
- 任务待办、凭证指纹准备、钱包确认签名与证明回看。

普通用户界面不暴露 HookPlan、sourceId、signalId、ABI、calldata 或 gas 细节。其纯链读写、typed-data 组装与 `/chain/*` 读取能力来自 `@uvp-eth/uvp-client`（`/core` 与 `/chain-read`）。

## UVP Client

`uvp-client/package` 是浏览器安全的纯链客户端 SDK，仅暴露两个子路径入口（不提供 `uvp-client/node`、`browser`/`headless` 分拆入口或 CLI）：

| 入口 | 用途 |
| --- | --- |
| `@uvp-eth/uvp-client/core` | 链目标配置、核心与外围合约读写、signal 与阶段文件构造/签名/提交、validation、evidence hash，以及 Multicall3 `readOrderAdmissibleSignals`。 |
| `@uvp-eth/uvp-client/chain-read` | 面向 `uvp-chain-services` `/chain/*` 只读端点的类型安全 HTTP 客户端。 |

无论是人工前端还是企业脚本/受控自动化工具，都通过同一套纯链构建与读面接入，自行管理钱包接入或受控密钥边界，不各自复制 ABI、typed data 或 transport。

## 共同边界

本节为执行面边界的唯一权威陈述。

两者最终都不能绕过：

- assigned supplier account 发信权。
- EIP-712 business signature。
- payload hash。
- first-writer-wins signal 语义。
- chain event proof。
- `stage -> supplierId` 指派、`UVPIdentityRegistry.accountOf(supplierId)` 与 EIP-712 签名；stage supplier patch 另有 selector 授权面。

Order App 不拥有订单状态；uvp-client 不拥有订单状态、会话或私钥。
