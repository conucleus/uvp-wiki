---
title: Dock 协作
type: explanation
audience: 协议读者、集成工程师
preread: ../state-machine/docking.md
status: verified
---

# Dock 协作

> 前置阅读：[Dock 与 Binding](../state-machine/docking.md)

跨秩序协作通过双轨共享的外围控制器规格 `kind: Dock` 实现：独立 `kind: Dock` 文档声明 A→B 发射条件，协议内核不含 `supplierType: dock` 或内核态 `dock_link`，目标 Zhixu 对 Dock 零感知；链上由独立外围控制器 `UVPDockController` 自注册为普通供应商，在 B 订单目标阶段被指派并经 `bindLink` 授权建立单向 `DockLink` 后，由 `reconcile` 在 A/B 窗口交集时以常规 assigned supplier account 经 `UVPStateMachine.submitSignal` 提交 B 侧输出信号。A 侧保持自己的订单、授权与生命周期。

## 核心模型

```text
独立外围 Dock 文档：
  spec.from = A 秩序的内容派生 uid + source
  spec.to   = B 秩序的内容派生 uid + stage（非出生阶段，对 Dock 零感知）
  spec.signalMap：B 输出信号名 -> A 侧 validWhen 表达式

B 订单运行期：
  1. 目标阶段指派给 UVPDockController（普通静态默认、候选或 dynamic 指派）
  2. 具备 selector 绑定的 toConsentStageId 有效账户调用 bindLink / bindLinkPair -> 单向 DockLink
  3. reconcile / reconcileOutput：A 窗口（A 订单事实）与 B 窗口（UVPStateMachine.signalAdmissionVerdict）满足时，
     UVPDockController 以 submitter = address(controller) 调用 UVPStateMachine.submitSignal 写入 B 订单
  4. B 阶段 hooks 消费这些信号，继续推进本地流程

A 订单：事实照常产生，订单号与生命周期保持原身份
```

两侧订单都是独立的 `UVPStateMachine` 订单，身份为复合键 `(planId, orderId)`；跨 plan 引用必须携带 `planId`。Dock 只做事实到发射条件的映射，订单创建由各自秩序的出生通道完成（见 [出生信号与订单入口](../core/trigger.md)）。

## YAML 形态

B 侧目标阶段按普通阶段（静态默认、候选或省略 `executor` 块的 dynamic 阶段）声明，不写 `supplierType: dock`：

```yaml
- name: packing
  source: seller
  receiveSignals:
    START: "seller::packing.start"
  sendSignals: [{name: start}, {name: cmp}]
```

独立外围 Dock 文档（`uvp.dock.v1`）：

```yaml
apiVersion: uvp/v0
kind: Dock
metadata:
  name: packing_service
spec:
  from:
    zhixu: zx-9c41f0d27a3e5b86c4d1af0b7e285c36   # A 侧定义的内容派生 uid
    source: seller
  to:
    zhixu: zx-2f7a1c9b4e6d8053a1c2b3d4e5f60718     # B 侧定义的内容派生 uid
    stage: packing
  signalMap:
    cmp: "seller::washing.cmp"
```

| 字段 | 约束 |
| --- | --- |
| `spec.from.zhixu` / `.source` | 已发布定义的内容派生 uid；source 由该定义的某个 stage 声明。 |
| `spec.to.zhixu` / `.stage` | 已发布定义的内容派生 uid；不得为目标秩序的出生阶段，输出信号由 `sendSignals` 声明。 |
| `spec.signalMap` | key 是 B 侧输出信号名（∈ `to.stage.sendSignals`）；value 是 A 侧 Filter 表达式，header source = `from.source`，atoms 落在 `from.source` 的阶段已声明信号上。 |

## 为什么这样设计

- **内核零耦合**：`UVPStateMachine` 核心保持单一订单语义，不感知 Dock；`UVPDockController` 部署在核心 `freezeModules()` 之外。
- **A/B 对等、独立治理**：两侧各自有 plan、授权、订单与证明；B 侧目标阶段经 `bindLink` 显式授权绑定单向 `DockLink`。
- **常规门禁无旁路**：控制器自注册为普通供应商（`controllerSupplierId`），发射时必须走常规 `UVPStateMachine.submitSignal` 与目标 `validWhen` 适格门。
- **确定性绑定身份**：`linkId = keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))`，每目标阶段槽位至多一条。

## 运行时路径

```text
A 订单事实提交
  -> UVPDockController.reconcile / reconcileOutput（permissionless：求 A 窗口）
  -> 校验目标阶段已物化且 UVPStateMachine.signalAdmissionVerdict == Ready
  -> 满足的 output 经 UVPStateMachine.submitSignal 写入 B 订单（逐 output first-win）
  -> B 阶段 hooks 求值 / 后续阶段推进
  -> 事件进入 uvp-chain-services 的 /chain/docks 与 /chain/dock-links/:linkId 投影
```

## 证明与读面

| 问题 | 证明来源 |
| --- | --- |
| Dock 模板是否已注册 | `UVPDockController.DockRegistered` 与 `getDock(dkid)`。 |
| 谁承接 B 阶段 | `UVPStateMachine.effectiveStageAccount`（指向 `UVPDockController`）。 |
| `DockLink` 身份是什么 | `DockLinkBound`、`getLink(linkId)` 与 `getStageLink(toPlanId, toOrderId, toStageId)`。 |
| A/B 窗口当前状态 | `UVPDockController.dockOutputWindow(linkId, outputIndex)` live 视图（无持久窗口历史）。 |
| B 输出是否发射 | `DockOutputSubmitted` 与 B 订单上的 `SignalSubmitted`。 |
| 如何回放 | `DockRegistered` + `DockLinkBound` + `DockOutputSubmitted` 与两侧订单事件重建。 |

## Store 工作流

```text
选择 B 订单与目标阶段
  -> 注册或选择 Dock 模板（得到 dkid）
  -> 将目标阶段指派为 UVPDockController
  -> 由具备 selector 绑定的 toConsentStageId 有效账户签署并执行 bindLink / bindLinkPair
  -> 调用 reconcile 并监控窗口 / deferred / emitted 读面
  -> operator 审批属于链下 workflow；正式事实看链事件
```

试拼、审核与 dock 会话是链下 workflow 材料；正式运行以 Dock 注册、执行者选择、binding 与发射事件为准。

## 边界

- A/B 订单独立，身份是 `(planId, orderId)`；跨 plan 引用带 `planId`，关联两侧一律使用复合身份。
- Dock 在既有 B 订单上建立 binding 并发射输出信号；订单由所属秩序的出生通道创建。
- 终态只由本地阶段/订单结束驱动；输出信号表达的是映射自 A 窗口的 B 事实。
- store 记录与链上事实分工见 [协议边界](../protocol-boundaries.md)：链上事件是事实源，链下只做投影与 workflow 状态。

执行者视角的绑定细节见 [Dock 与 Binding](../state-machine/docking.md)。
