---
title: 模块地图
type: reference
audience: 工程贡献者
status: verified
---

# 模块地图

## 仓库边界

`uvp-eth` 是单一 monorepo，仅含一个 Git 子模块 `uvp-core/`；`zhixu-store`（`../zhixu-store`）、`uvp-wiki`（`../uvp-wiki`）以及垂直应用仓均位于 `uvp-eth` 之外的独立姊妹仓。

| 仓库 | 位置 | 负责什么 |
| --- | --- | --- |
| [uvp-core](https://github.com/conucleus/uvp-core) | `uvp-core/`（Git 子模块） | Rust 规范语义核心、golden corpus、CLI/FFI/N-API adapters。 |
| `uvp-eth` | 主仓根 | 协议合约（核心 + 外围）、compiler、hook-core、protocol-bindings、chain-read-contract、service-runtime、chain-services、uvp-client、deploy/qa/ops。 |
| [zhixu-store](https://github.com/conucleus/zhixu-store) | 独立姊妹仓 `../zhixu-store` | 链下秩序商店与数据登记层（独立于 `uvp-eth`，不参与链上执行授权）。 |
| [uvp-wiki](https://github.com/conucleus/uvp-wiki) | 独立姊妹仓 `../uvp-wiki` | 公开静态文档站。 |

## Workspace 模块

| 路径 | Package | 负责什么 | 不负责什么 |
| --- | --- | --- | --- |
| `uvp-core/crates/uvp-node` | `@conucleus/uvp-core-node` | Rust semantic core 的版本化 Node native artifact | 业务 API、DB、RPC |
| `uvp-protocol/packages/hook-core` | `@uvp-eth/hook-core` | 唯一 TS core adapter、版本断言与链事件重放 oracle（`replayChainEvents` / `compareChainEvents`） | 独立语义实现、DB、Solidity |
| `uvp-protocol/packages/compiler` | `@uvp-eth/compiler` | Zhixu compiler、OnchainHookPlan、commitPlan/finalizePlan 两步注册参数 | hook runtime execution |
| `uvp-protocol/packages/protocol-bindings` | `@uvp-eth/protocol-bindings` | 浏览器安全 ABI、EIP-712、Merkle proof、calldata builders、canonical JSON / evidence hashing | private keys、env、watcher、tx submit |
| `uvp-protocol/packages/chain-read-contract` | `@uvp-eth/chain-read-contract` | `/chain/*` 中立 wire DTO 与运行时解码唯一源 | 业务 DTO、DB/投影内部模型 |
| `packages/service-runtime` | `@uvp-eth/service-runtime` | Node 服务共享原语（address/hex、display、日志脱敏、JSON bigint、PG row），位于协议层之外 | 业务规则、协议语义 |
| `uvp-protocol/contracts/uvp-contracts` | Foundry project | 5 个冻结核心 Solidity 合约（`UVPStateMachine`、`UVPPlanRegistration`、`UVPSignalSubmission`、`UVPStagePatchModule`、`UVPIdentityRegistry`）、ABI fixture、contract tests | backend service code |
| `uvp-protocol/contracts/uvp-dock` | Foundry project | 独立外围 `UVPDockController` 合约、ABI fixture、Foundry tests | 核心状态机存储 |
| `uvp-protocol/contracts/uvp-periphery` | Foundry project | 独立外围锚点合约（`UVPStageTagAnchor`、`UVPComplianceAnchor`）、ABI fixture、Foundry tests | 核心状态机存储、垂直资金托管 |
| `uvp-chain-services/service` | `@uvp-eth/chain-services` | 纯 TS、零 Rust 链上只读 indexer、可重建关系型 Postgres 投影、`/chain/*` 通用链读 API（含 `/chain/suppliers`、`/chain/identity-state`）与运维端点；详见 [Chain Services](../concepts/services/chain-services.md) | 协议事实源、业务后端或 Store 耦合 |
| `uvp-client/package` | `@uvp-eth/uvp-client` | 浏览器安全纯链客户端 SDK：`/core`（含 Multicall3 `readOrderAdmissibleSignals`）与 `/chain-read` | Node 专有入口、特权后端事实 |
| `uvp-deploy/deploy` | `@uvp-eth/deploy` | release lane：deploy scripts、manifests、compatibility matrix、release records | 外部 deploy 仓库 |
| `uvp-deploy/qa` | `@uvp-eth/deploy-qa` | QA lane：local Anvil harness、chaos driver、wrapper checks | release records、protocol runtime |
| `uvp-deploy/ops/console-web` | `@uvp-eth/ops-console-web` | operator console prototype | protocol runtime |


## Workspace Packages

`pnpm-workspace.yaml` includes：

```text
uvp-core/crates/uvp-node
uvp-protocol/packages/*
packages/service-runtime
uvp-chain-services/service
uvp-client/package
uvp-deploy/deploy
uvp-deploy/qa
uvp-deploy/ops/*
```

## 重要文档源

- `AGENTS.md`：仓库边界、模块地图与验收标准。
- `uvp-chain.md`：链轨协议实现规范正本。
- `uvp-core/docs/zhixu-dsl-grammar.md` 与 `uvp-core/docs/cross-track-matrix.md`：单源共享 DSL 语法手册与双轨对照矩阵。
- `uvp-deploy/deploy/releases/`：release records。
- 各模块 `README.md`：局部运行命令和边界。
