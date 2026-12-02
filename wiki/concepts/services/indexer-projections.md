---
title: Indexer 与投影
type: reference
audience: 工程贡献者
status: verified
---

# Indexer 与投影

Indexer 是可重建服务层的重放入口。它从链读取核心合约（`UVPStateMachine`、`UVPStagePatchModule`、`UVPIdentityRegistry`）与外围合约（`UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor`）事件，把日志归一化成服务内部事件，再投影成规范化关系型 Postgres 视图供 `/chain/*` 通用链读查询。

它负责重放事实、建立读模型。投影数据库可以让上层应用与客户端快速查询订单、计划、阶段文件、Dock 与供应商状态；擦掉数据库后必须能从配置的 deployment block 重新建立。

## 代码入口

| 文件 | 职责 |
| --- | --- |
| `src/indexer/viem-event-source.ts` | 从 EVM RPC 读取合约日志，保留 chain id、contract address、block、tx、log index。 |
| `src/indexer/events.ts` | 把原始合约日志归一化成 `ChainEvent`，覆盖核心状态机、模块与外围合约事件。 |
| `src/indexer/service.ts` | indexer 运行入口，支持普通同步与重建。 |
| `src/indexer/replay.ts` | 统一事件顺序与重放编排。 |
| `src/indexer/projections/` | 按投影对象分文件重建投影（订单、信号、阶段指派、阶段文件、计划、Dock 与 `DockLink`、供应商状态与合规锚点等）。 |
| `src/projection/plan-artifacts.ts` | 不可变记录的 `plan_artifacts` Postgres store，用于能力词表补全；产物缺失 fail-closed。 |
| `src/storage/projection-store.ts` | 规范化关系型 Postgres projection store（PG-only）。 |

## 输入事件

Indexer 索引核心与外围两类链上来源：

| 来源 | 代表事件 | 投影用途 |
| --- | --- | --- |
| `UVPStateMachine` & `UVPStagePatchModule` | `PlanCommitted`、`PlanFinalized`、`OrderRegistered`、`OrderTriggered`、`SignalSubmitted`、`HookStatusChanged`、`HookReady`、`TimerPoked`、`StageSupplierAssigned`、`StageSupplierPatchApplied`、`StageFileWritten`。 | 重建计划、订单、阶段指派、阶段文件映射、hook 状态与事件时间线。 |
| `UVPIdentityRegistry` | `SupplierRegistered`、`SupplierRegistrarSet`、`SupplierStatusChanged`。 | 重建供应商 UUID SID、永久绑定账户与 `pending/active/suspended/revoked` 状态投影（不含 subject 命名空间）。 |
| `UVPDockController` | `DockRegistered`、`DockLinkBound`、`DockOutputSubmitted`、`DockOutputDeferred`、`DockLinkReconciled`。 | 重建静态 Dock 模板与单向 `DockLink` 绑定及输出发射投影（实时 A/B 窗口由链上 `dockOutputWindow` 视图直接读取）。 |
| `UVPStageTagAnchor` & `UVPComplianceAnchor` | `StageTagSet`、`DisclosureRootAnchored`、`DisclosureCommitted`、`AttestationRevoked`。 | 重建阶段 KV 标签、盲化披露承诺与凭证撤销投影（`/chain/identity-state`）。 |

## 输出投影

| 投影 | 消费方 | 注意事项 |
| --- | --- | --- |
| order projection | `/chain/orders*` 通用链读。 | 必须带 `chainId`、`stateMachineAddress` 与复合 `(planId, orderId)`。 |
| plan projection | `/chain/plans*`、`admissions`、`triggers`。 | 结合不可变记录的 `plan_artifacts` 补全能力词表。 |
| supplier & identity projection | `/chain/suppliers*`、`/chain/identity-state`。 | 来自 `UVPIdentityRegistry` 与 `UVPComplianceAnchor`；revoked 保持 revoked 展示。 |
| dock projection | `/chain/docks*`、`/chain/dock-links/:linkId`。 | 静态 Dock 与单向 `DockLink` 来自 `UVPDockController` 事件；历史窗口时间不上链也不持久化。 |
| sync status | `/chain/sync-state`、`/readyz`、`/admin/diagnostics`。 | 暴露 finality/reorg/sync lag，同步中状态保持 pending。 |

DTO 字段定义见 [Product DTO](../product/dto.md)。

## Order ID 解析

同一个 `orderId` 只在单一 `(chainId, stateMachineAddress, planId)` 上下文内唯一，跨部署/跨计划可重号。因此 projection key 需要包含 contract 与 plan context。服务可以在唯一时接受裸 id；如果出现多个 candidate，API 应返回 ambiguous candidates。

规范性来源：projection key 的组成以 `uvp-chain-services/service/src/indexer` 实现为准。

```text
projection key = chainId + stateMachineAddress + planId + orderId
```

## 与 hook-core replay 的关系

`uvp-protocol/packages/hook-core/` 提供链事件重放 oracle（`replayChainEvents` / `compareChainEvents`，详见[事件 Replay](../state-machine/replay.md)），用来证明状态机语义没有漂移。Chain Services indexer 用真实链事件建立纯只读投影。二者都在链上事实之后工作，合约仍是运行时判断来源。

## 边界

- 业务完成来自 signal/proof，不从数据库状态推断。
- order/task 来自 state-machine event，不从 Store metadata 生成。
- reorg/finality 未确认时状态保持 pending 或 syncing。
- identity projection 和 Store review 使用不同字段。
- 保留 contract context；Product DTO 可以简化语言，但 proof 字段必须能回到链事件。
