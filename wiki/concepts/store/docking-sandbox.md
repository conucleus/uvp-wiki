---
title: Dock 声明与试配
type: explanation
audience: 凝结核成员、Dock 接入方
preread: README.md
status: verified
---

# Dock 声明与试配

> 前置阅读：[秩序商店（Store）](README.md)

跨秩序协作由独立外围 `kind: Dock` 静态文档声明；协议内核不包含 `supplierType: dock` 或内核态 `dock_link`，目标 Zhixu 对 Dock 零感知。Store 侧承载 Dock 声明的编辑、试配与审核材料组织，并展示链上事实的投影；Dock 模板是否注册、`DockLink` 是否绑定、output 是否发射，以独立外围控制器 `UVPDockController` 事件与对应读面为准（总纲见 [协议边界](../protocol-boundaries.md)）。

## Dock 声明

Dock 是与 `kind: Zhixu` 并列发布的独立外围文档，不在 `Zhixu.spec` 内，声明一条 A→B 的静态时间窗订阅：

```yaml
apiVersion: uvp/v0
kind: Dock
metadata:
  name: packing_service
spec:
  from:
    zhixu: zx-9c41f0d27a3e5b86c4d1af0b7e285c36   # A 秩序的内容派生 uid（zx-<32hex>）
    source: seller
  to:
    zhixu: zx-2f7a1c9b4e6d8053a1c2b3d4e5f60718   # B 秩序的内容派生 uid
    stage: packing                                # B 侧非出生阶段（对 Dock 零感知）
  signalMap:
    cmp: "seller::packing.str & ~seller::packing.cmp"
```

- `spec.from.zhixu` / `spec.from.source`：A 侧定义的内容派生 uid 与 A 侧 source；`signalMap` 表达式的 atoms 来自该 source 的 stage 已声明的 `sendSignals`。
- `spec.to.zhixu` / `spec.to.stage`：B 侧定义 uid 与目标阶段（不得为目标秩序出生阶段，按普通静态/候选/dynamic 阶段建模）；输出信号名已在 `sendSignals` 中声明。
- `spec.signalMap`：B 侧输出信号名 → A 侧 `validWhen` 表达式；header source 固定为 `spec.from.source`，按 Hook DSL 过滤档解析。

Dock 的编译产物为 `uvp.dock.v1`（由 `uvp-core analyzeDock` 生成）；链上由 `UVPDockController.dockIdFor(...)`（域 `"uvp.dock.id.v1"`）派生确定性 `dkid`。对接面完全由两侧 stage 的声明表达：A 侧事实面是 `from.source` 阶段 `sendSignals` 声明的信号，B 侧输出面是 `to.stage` 的 `sendSignals`。

## Store 侧承载什么

Store 侧组织的是试配记录、审核材料与链上事实投影，属于链下 workflow（边界见 [协议边界](../protocol-boundaries.md)「读模型边界」）：

- 编辑 Dock 声明草稿，并按 `kind: Dock` 的字段闭集校验：`from` / `to` 定义 uid 的内容派生身份、`from.source` 与 `to.stage` 存在性、`to.stage` 非出生阶段、`signalMap` 输出名属于 `to.stage.sendSignals`、表达式 atoms 属于 `from.source` 的 `sendSignals`。
- 试配检查 A/B 两侧 plan 的 capability 词表是否覆盖 `signalMap` 的 atoms 与 outputs（`UVPDockController.registerDock` 会直接调用 `UVPStateMachine.verifySignalCapability` 逐 atom / 逐 output 验证证明），以及目标 stage 的 `sendSignals.validWhen` 是否表达 B 窗口。
- 生成 operator review 材料与 proof checklist：声明原文、编译产物 `docHash` / `dkid`、capability 材料、两侧 Plan 身份。
- 展示链上事实投影：`DockRegistered`（静态登记）、`DockLinkBound`（单向 `DockLink` 绑定）、`DockLinkReconciled` / `DockOutputSubmitted` / `DockOutputDeferred`（推进与发射），以及 chain-services 的 `/chain/docks`、`/chain/docks/:dkid` 与 `/chain/dock-links/:linkId` 读面。A/B 窗口当前值直接读 `UVPDockController.dockOutputWindow` 的 live 值，窗口历史不在链上。

试配通过说明声明形状与材料齐备；协议事实仍由链上注册、目标阶段指派、`bindLink` 与 `reconcile` 产生。

## 正式路径

```text
发布独立 kind: Dock 文档
  -> 两侧 Plan 经 publisher 签名 commit 并 finalize（capabilitiesRoot 承诺 atoms 与 outputs）
  -> UVPDockController.registerDock（permissionless；经 UVPStateMachine.verifySignalCapability 逐 atom / 逐 output 验证）
  -> B 订单经出生通道创建（Dock 不建单）
  -> 将目标阶段指派给 UVPDockController（普通静态默认、候选或 dynamic 指派）
  -> 由具备 selector 绑定的 toConsentStageId 有效账户签署并执行 UVPDockController.bindLink / bindLinkPair
  -> UVPDockController.reconcile / reconcileOutput：求 A 窗口并检查目标阶段物化与 signalAdmissionVerdict，经 UVPStateMachine.submitSignal 逐 output first-win 发射
```

每目标阶段槽位至多绑定一条 `DockLink`（重复 revert `DockStageAlreadyLinked`），`linkId` 由 `keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))` 确定。`reconcile` permissionless，任何调用方都可在 A/B 窗口交集时推进发射，事件 `DockLinkReconciled` / `DockOutputSubmitted` 长期在链上。

## 试配记录建议结构

| 字段 | 说明 |
| --- | --- |
| from / to | A 侧与 B 侧定义 uid（`zx-<32hex>`）、`from.source`、`to.stage`。 |
| signalMap | B 输出信号 → A 侧表达式；编译产物中每个 output 的 AST / dependencies / atoms。 |
| 编译身份 | `uvp.dock.v1` 的 `docHash` 与 `UVPDockController.dockIdFor` 派生的 `dkid`。 |
| 目标 stage 声明 | 非出生阶段、`receiveSignals`、`sendSignals`（含 `validWhen`）与目标阶段指派/selector 绑定。 |
| capability checklist | A plan 的 atoms capability 材料、B plan 的 outputs capability 材料与 `toConsentStageId -> toStageId` 的 selector 证明。 |
| 链上事实 | `DockRegistered`、`DockLinkBound`、`DockLinkReconciled`、`DockOutputSubmitted` 与两侧订单 proof。 |
| review | operator note、风险、审批状态；不进入协议事实。 |

## 边界

- Dock 是外围 A→B 控制器规格：两侧秩序对等，目标 Zhixu 对 Dock 零感知，Dock 不创建订单、不改变订单号、不搬运事实。
- Store 只组织声明草稿、试配与审核材料，并展示链上事实投影；每条事实的 owner 见 [协议边界](../protocol-boundaries.md)。
- 正式关系看 `DockLinkBound` 与目标阶段指派；output 发射看 `DockOutputSubmitted`；B 订单推进看授权 signal / proof。
- Dock 声明与绑定的完整机制见 [Dock 与 Binding](../state-machine/docking.md)；外围协作见 [Dock 协作](../apps/zhixu-as-executor.md)。
