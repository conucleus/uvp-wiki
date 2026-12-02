---
title: 状态机
type: meta
audience: 协议读者
preread: ../lifecycle.md
status: verified
---

# 状态机

> 前置阅读：[Plan 与订单生命周期](../lifecycle.md)
状态机是 UVP 的核心链上执行层与事件源：`UVPStateMachine.sol` 接收 assigned supplier account 提交的 signal，按 Plan 的依赖索引找到受影响 hook，执行 stack machine 求值，然后发出 `HookStatusChanged`、`HookReady` 或 timer 相关事件；ETH runtime authority 是部署的合约，本组页面解释其运行时语义。

## 组件职责

| 组件 | 职责 |
| --- | --- |
| `UVPStateMachine` | 核心状态机（链接 `UVPPlanRegistration` 与 `UVPSignalSubmission` 库）：签名提交并冻结 Plan、注册 Order、保存 signal records 与阶段文件、直接校验 `capabilitiesRoot`、求值 hooks、发出 `HookReady` 与 `StageFileWritten`、冻结 2 个外部模块槽（`stagePatchModule`、`identityRegistry`）。 |
| `UVPStagePatchModule` | 冻结外部模块槽之一：处理订单级 stage supplier patch（assign / handoff）。 |
| `UVPIdentityRegistry` | 冻结外部模块槽之一、唯一链上供应商身份边界：UUID SID 铸造、永久 1:1 account 绑定与 `pending/active/suspended/revoked` 状态机（不含 subject 命名空间）。 |
| 外围合约 | `UVPDockController`（跨秩序 `DockLink` 与推进）、`UVPStageTagAnchor`（阶段 KV 标签）、`UVPComplianceAnchor`（盲化披露承诺与撤销），部署在核心 `freezeModules()` 之外。 |
| `@uvp-eth/hook-core` | TS core adapter 与链事件重放 oracle（`replayChainEvents` / `compareChainEvents`），用来防止服务投影偏离合约语义。 |
| 可重建服务层 / chain-services replay | 纯 TS、零 Rust 只读索引器，从链事件重建 `/chain/*` 规范化 Postgres 投影。 |

组件与外围合约细节另见 [Contracts 与 Registries](../contracts-and-registries.md)。

## 本篇子项

| 子页 | 说明 |
| --- | --- |
| [Hook 求值](evaluation.md) | compact hook instruction 如何求值，`submitSignal()` 的去重与授权检查。 |
| [计时器与状态](timers-and-status.md) | hook 状态、`dueAt`、`pokeTimer()` 和一次性 `HookReady`。 |
| [Stage Overlay：Supplier Patch 与阶段文件写入](stage-overlay.md) | stage supplier patch 与阶段文件写入如何在订单级覆盖计划（索引页）。 |
| [Stage Supplier Patch](executor-patch.md) | 订单级 supplier 选择与交接。 |
| [阶段文件写入](file-patch.md) | 订单级 `StageFile{key,payload}` 写入、覆盖、事件与回放。 |
| [Dock 与 Binding](docking.md) | 独立外围 `UVPDockController` 如何注册静态 Dock、授权建立单向 `DockLink` 并在 A/B 窗口交集时通过 `submitSignal` 发射 B 侧信号。 |
| [事件 Replay](replay.md) | reference reducer 如何用链事件复算状态并校验合约输出。 |

原速查条目去向：`commitPlan()` / `finalizePlan()` 两步注册见[生命周期](../lifecycle.md)与[链上注册参数](../artifacts/solidity-registration.md)；出生入口与 assigned supplier 发信权见 [出生信号与订单入口](../core/trigger.md) 与 [EIP-712 与 Relayer](../trust/eip712-relayer.md)。
