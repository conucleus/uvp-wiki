---
title: 履约状态、Proof 与 Trust 校验
type: reference
audience: Store operator、indexer/proof 维护者
preread: README.md
status: verified
---

# 履约状态、Proof 与 Trust 校验

> 前置阅读：[秩序商店（Store）](README.md)
Store 的履约视图把订单、任务、供应商参与、证据 hash 和链上 proof 组织给 operator 看。它是围绕链事件重建的视图，事实来源是 registry/state-machine events。

<!-- StageSupplierPatchApplied 经 module patch 路径发出；ABI/事件版本以当前冻结 fixture 为准。 -->

## 视图来源

| 视图 | 来源 |
| --- | --- |
| 订单是否注册 | `OrderRegistered` projection。 |
| 任务是否 ready | `HookReady` 和 hook status projection。 |
| Signal 是否提交 | `SignalSubmitted` proof row。 |
| Supplier 是否 active | `StageSupplierPatchApplied` / `StageSupplierAssigned` projection 与 `UVPIdentityRegistry.statusOf`。 |
| Evidence 绑定 | Product evidence metadata、content hash、metadata hash、payload hash。 |
| Supplier 历史参与 | order/task projection + supplier metadata/identity projection。 |
| Plan 与供应商身份 | `UVPStateMachine` Plan finalization + `UVPIdentityRegistry` supplier 投影与外围 `UVPComplianceAnchor` 投影。 |
| Dock 注册与 `DockLink` | 外围 `UVPDockController` 的 `DockRegistered`、`DockLinkBound`、`DockLinkReconciled` / `DockOutputSubmitted` 投影；当前 A/B 窗口直接读 `UVPDockController.dockOutputWindow`。 |

## Store 应展示什么

- timeline、proof rows、tx hash、block、event、state-machine address；
- supplier participation、open task、recent order count；
- revoked plan/supplier 的 historical proof；
- indexer syncing/rebuild 状态；
- evidence hash 和 metadata URI，不展示业务文件明文。
- receive hook、ready time、assigned supplier、blocked reason；
- 外围 Dock 阶段的 `DockLink` 与发射 proof chain（`DockRegistered` → `DockLinkBound` → `DockOutputSubmitted`），当目标阶段由 `UVPDockController` 承接时。

## Proof 卡片最低字段

> 本表是 UI 最低要求，具体以 [Product DTO](../product/dto.md) 为准。

| 字段 | 说明 |
| --- | --- |
| event | `OrderRegistered`、`SignalSubmitted`、`HookReady`、`SupplierRegistered`、`DisclosureCommitted` 等。 |
| contract | `UVPStateMachine`、`UVPStagePatchModule`、`UVPIdentityRegistry` 或外围合约地址。 |
| deployment | deployment id / chain id / release evidence reference。 |
| tx/block/log | tx hash、block number、log index。 |
| subject | orderId、planId、supplierId (SID)、stageId、hookId。 |
| payload | payload hash、metadata hash、manifest hash，不含明文。 |
| projection | Product task/order row 由哪个 event replay 得出。 |

## 展示边界

- proof row 缺失要结合 indexer 同步高度解释。
- notification delivered 是联系状态；signal submitted 看 `SignalSubmitted`。
- Store note 或 operator review 是运营记录；业务完成看 signal/proof（contact 不等于履约，见 [../protocol-boundaries.md](../protocol-boundaries.md)）。
- local DB row 是可重建读模型，读模型与权威来源的对应关系见 [README.md](README.md)。
- 订单上的外围 Dock 输出以 `DockOutputSubmitted` 与 `linkId` 表达；B 订单推进看该订单的授权 signal / proof；A/B 窗口当前值看 `UVPDockController.dockOutputWindow`（窗口历史不在链上）。
