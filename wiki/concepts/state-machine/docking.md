---
title: Dock 与 Binding
type: explanation
audience: 工程贡献者
preread: ../core/trigger.md
status: verified
---

# Dock 与 Binding

> 前置阅读：[出生信号与订单入口](../core/trigger.md)

Dock 是双轨共享的外围跨秩序协作规格：独立 `kind: Dock` 文档声明“目标秩序（B 侧）的哪个阶段的哪条输出信号，在源秩序（A 侧）的哪条 source 上满足什么事实条件时发射”。协议内核（`UVPStateMachine`）不包含 `supplierType: dock` 或内核态 `dock_link`，目标 Zhixu 对 Dock 零感知；链上由独立外围控制器 `UVPDockController`（`uvp-protocol/contracts/uvp-dock/`）消费 `uvp.dock.v1` 并作为普通注册供应商向目标订单提交常规信号。

两侧订单都是独立的 `UVPStateMachine` 订单，身份是复合键 `(planId, orderId)`；Dock 把 A 订单里已发生的事实映射成 B 订单的发射条件，订单创建仍由各自秩序的出生通道完成。协议不变量总纲见 [协议边界](../protocol-boundaries.md)。

## 外围控制器对象

| 对象 | 含义 |
| --- | --- |
| Dock 文档 | 独立 `kind: Dock` 定义：`spec.from{zhixu,source}` / `spec.to{zhixu,stage}` / `spec.signalMap`；由 `uvp-core analyzeDock` 编译为 `uvp.dock.v1`。 |
| `UVPDockController` | 部署在冻结核心之外的外围控制器合约：构造时向 `UVPIdentityRegistry` 自注册为供应商（`controllerSupplierId`），不进入 `UVPStateMachine.freezeModules()`。 |
| 目标阶段指派 | 目标秩序的 `to.stage` 按普通静态默认、候选或 dynamic 阶段将执行者指派为 `UVPDockController`（`effectiveStageAccount == address(controller)`），不得是出生阶段。 |
| `DockLink` | 通过 `bindLink` / `bindLinkPair` 建立的单向 A→B 订单绑定关系；由具备 selector 绑定的 `toConsentStageId` 有效账户授权，链上身份为 `linkId`。 |
| output 窗口 | 每个 B 输出信号一行：A 窗口（A 侧 `validWhen` 程序）+ B 窗口（B 侧 `UVPStateMachine.signalAdmissionVerdict` 适格）。 |

## 注册：声明静态 Dock 模板

`UVPDockController`（ABI `0.1`）持有静态 Dock 模板注册表。`registerDock(fromPlanId, fromSourceId, toPlanId, toStageId, toSourceId, docHash, outputs[])` 写入源/目标计划、`fromSourceId`、`toStageId`、`toSourceId`、`docHash` 与每个 output 的窗口指令计划（atoms + `SIGNAL` / `NOT` / `AND` / `OR` / `DELAY`）；注册 permissionless，每个 output 与 atom 均直接调用 `UVPStateMachine.verifySignalCapability` 验证成员证明，且目标阶段不得是出生阶段（`DockToStageIsBirthStage`）。

- 身份：`dkid = dockIdFor(...)`（域 `"uvp.dock.id.v1"`，覆盖源/目标计划、source/stage、`docHash` 与 outputs 哈希）；重复注册 revert `DockAlreadyRegistered`。
- 读面：`getDock(dkid)` / `dockOutputCount(dkid)` / `getDockOutput(dkid, outputIndex)`。
- 事件：`DockRegistered` 携带完整 outputs、atoms 与 A 窗口程序。
- 云轨由 `uvp` 内置 Dock 模块消费同一 `uvp.dock.v1` 规格；两轨对照见 `uvp-core/docs/cross-track-matrix.md`。

## 绑定：`bindLink` / `bindLinkPair`

在具体 A/B 订单上建立单向绑定分两步：

1. 目标阶段 `toStageId` 在 B 订单上指派给 `UVPDockController`（`stateMachine.effectiveStageAccount == address(controller)`）；若 `toStageId` 是 dynamic 或候选阶段，经常规 `UVPStagePatchModule.applyStageSupplierPatch` 完成指派。
2. 与 `toStageId` 存在 selector 绑定（由 `UVPStateMachine.verifyStageSelectorBinding` 校验）的 `toConsentStageId` 有效账户直连调用 `bindLink(req, "")` 或签署 EIP-712/EIP-1271（域 `UVPDockController` `1`，primary type `UVPDockControllerBindLink`）由任意中继调用 `bindLink` / `bindLinkPair`（双向成对原子绑定）。

每目标阶段槽位至多绑定一条 `DockLink`（重复绑定 revert `DockStageAlreadyLinked`，自环 revert `DockSelfLoop`）。链上 `linkId` 公式：

```text
linkId = keccak256(abi.encode("uvp.dock.link.v1",
  dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))
```

绑定成功后发出 `DockLinkBound`，携带 `linkId`、`dkid`、两侧 `(planId, orderId)`、`toStageId`、`toConsentStageId` 与 `toConsent`。

## 窗口与发射：`reconcile` / `reconcileOutput`

`reconcile(linkId, outputCapabilityProofs[])` 与 `reconcileOutput(linkId, outputIndex, capabilityProof)` 是 permissionless 的推进入口：

1. 若目标订单上该 B 信号已存在则跳过（first-win）；
2. 用 `UVPDockEvaluator` 在 A 订单事实上按 `block.timestamp` 求 A 窗口（与 hook 同一求值器；`~` 在事实到达时关闭、`+T` 延迟锚点）；
3. 检查目标阶段已物化且 `UVPStateMachine.signalAdmissionVerdict` 为 `Ready`（未就绪时发 `DockOutputDeferred`）；
4. 满足时以 `submitter = address(controller)` 直接调用 `UVPStateMachine.submitSignal(submission, "")` 写入 B 订单（常规阶段鉴权门、无核心旁路）。

事件：`DockLinkReconciled(linkId, emittedCount)`、`DockOutputSubmitted(linkId, outputIndex, toOrderId, toPlanId, toSourceId, signalId, payloadHash, idempotencyKey)` 与 `DockOutputDeferred`。

## 读面与回放

- 链上读面：`getLink(linkId)`、`getStageLink(toPlanId, toOrderId, toStageId)` 报告绑定关系；`dockOutputWindow(linkId, outputIndex)` 返回当前 `(active, srcSatisfied, srcDueAt, dstAdmissionReady, emitted)`，历史窗口时间不上链。
- 链读服务：`uvp-chain-services` 通过 `GET /chain/docks`、`GET /chain/docks/:dkid` 与 `GET /chain/dock-links/:linkId` 提供从 `UVPDockController` 事件重建的只读投影。
- 回放：跨秩序关联与发射事实由 `DockRegistered`、`DockLinkBound`、`DockOutputSubmitted` 及两侧订单事件完全重建。

## 边界

- 两侧订单独立：`(planId, orderId)` 复合身份，跨 plan 引用必须携带 `planId`。
- 协议内核零 Dock 原语：目标秩序不声明 `supplierType: dock`，核心状态机无内部 `dock_link` 旁路，控制器必须通过常规 `UVPStateMachine.submitSignal` 与 `validWhen` 适格门。
- 目标侧 `to.stage` 不得是出生阶段；出生只由出生信号承载（[出生信号与订单入口](../core/trigger.md)）。
- Store 的试拼、审核与 dock 会话属于链下 workflow 材料；正式事实看 `UVPDockController` 事件与两侧订单事件。
- 未知、pending、reverted、retryable 状态分别表达为不同结果。

执行者视角的协作叙事见 [Dock 协作](../apps/zhixu-as-executor.md)。
