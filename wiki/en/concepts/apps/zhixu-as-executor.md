---
title: Dock Collaboration
type: explanation
audience: 协议读者、集成工程师
preread: ../state-machine/docking.md
status: verified
---

# Dock Collaboration

> Prerequisite reading: [Dock and Binding](../state-machine/docking.md)

Cross-order collaboration runs through the dual-track peripheral controller spec `kind: Dock`: an independent `kind: Dock` document declares A→B emission conditions; the protocol core has neither `supplierType: dock` nor kernel `dock_link`, and the target Zhixu is Dock-unaware. On chain, the standalone peripheral `UVPDockController` self-registers as an ordinary supplier and, once assigned to the target stage of a B order and authorized via `bindLink` to form a unidirectional `DockLink`, reconciles A/B windows and submits B-side output signals through `UVPStateMachine.submitSignal` as an ordinary assigned supplier account. Side A keeps its own order, authorization, and lifecycle.

## Core Model

```text
Standalone peripheral Dock document:
  spec.from = content-derived uid of Zhixu A + source
  spec.to   = content-derived uid of Zhixu B + stage (non-birth stage, Dock-unaware)
  spec.signalMap: B output signal name -> A-side validWhen expression

B order runtime:
  1. assign UVPDockController to the target stage (ordinary static default, candidate, or dynamic assignment)
  2. effective account of a selector-bound toConsentStageId calls bindLink / bindLinkPair -> unidirectional DockLink
  3. reconcile / reconcileOutput: when the A window (A order facts) and B window (UVPStateMachine.signalAdmissionVerdict)
     are satisfied, UVPDockController submits into the B order via UVPStateMachine.submitSignal with submitter = address(controller)
  4. B-stage hooks consume those signals and continue the local flow

A order: emits facts as usual; its order id and lifecycle keep their original identity
```

Both orders are independent `UVPStateMachine` orders with the composite identity `(planId, orderId)`; every cross-plan reference carries `planId`. A Dock only maps facts to emission conditions; order creation comes from each order's own birth channel (see [Birth Signals and Order Entries](../core/trigger.md)).

## YAML Form

The B-side target stage is declared as an ordinary stage (static default, candidate, or dynamic omitting the `executor` block) with no `supplierType: dock`:

```yaml
- name: packing
  source: seller
  receiveSignals:
    START: "seller::packing.start"
  sendSignals: [{name: start}, {name: cmp}]
```

The standalone peripheral Dock document (`uvp.dock.v1`):

```yaml
apiVersion: uvp/v0
kind: Dock
metadata:
  name: packing_service
spec:
  from:
    zhixu: zx-9c41f0d27a3e5b86c4d1af0b7e285c36   # content-derived uid of side A
    source: seller
  to:
    zhixu: zx-2f7a1c9b4e6d8053a1c2b3d4e5f60718     # content-derived uid of side B
    stage: packing
  signalMap:
    cmp: "seller::washing.cmp"
```

| Field | Constraint |
| --- | --- |
| `spec.from.zhixu` / `.source` | content-derived uid of a published definition; the source is declared by one of its stages. |
| `spec.to.zhixu` / `.stage` | content-derived uid of a published definition; must not be a birth stage of the target Zhixu, and output signals are declared in `sendSignals`. |
| `spec.signalMap` | key is a B-side output signal name (∈ `to.stage.sendSignals`); value is an A-side Filter expression whose header source is `from.source` and whose atoms lie on declared signals of `from.source` stages. |

## Why This Design

- **Zero kernel coupling**: `UVPStateMachine` keeps single-order semantics and is Dock-unaware; `UVPDockController` deploys outside core `freezeModules()`.
- **A/B are peers with independent governance**: each side has its own plan, authorization, orders, and proofs; side B explicitly authorizes a unidirectional `DockLink` via `bindLink`.
- **Ordinary authority gates with no bypass**: the controller self-registers as an ordinary supplier (`controllerSupplierId`) and submits through regular `UVPStateMachine.submitSignal` and target `validWhen` admission.
- **Deterministic link identity**: `linkId = keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))`, with at most one link per target stage slot.

## Runtime Path

```text
A order fact submitted
  -> UVPDockController.reconcile / reconcileOutput (permissionless: evaluates A window)
  -> checks target stage materialization and UVPStateMachine.signalAdmissionVerdict == Ready
  -> satisfied outputs written into the B order via UVPStateMachine.submitSignal (first-win per output)
  -> B-stage hooks evaluate / later stages advance
  -> events land in uvp-chain-services /chain/docks and /chain/dock-links/:linkId projections
```

## Proof and Read Surfaces

| Question | Proof source |
| --- | --- |
| Is the Dock template registered? | `UVPDockController.DockRegistered` and `getDock(dkid)`. |
| Who takes the B stage? | `UVPStateMachine.effectiveStageAccount` (pointing to `UVPDockController`). |
| What is the `DockLink` identity? | `DockLinkBound`, `getLink(linkId)`, and `getStageLink(toPlanId, toOrderId, toStageId)`. |
| What are the current A/B windows? | `UVPDockController.dockOutputWindow(linkId, outputIndex)` live view (no persisted window history). |
| Was a B output emitted? | `DockOutputSubmitted` and `SignalSubmitted` on the B order. |
| How is it replayed? | `DockRegistered` + `DockLinkBound` + `DockOutputSubmitted` plus both orders' events. |

## Store Workflow

```text
choose the B order and target stage
  -> register or select the Dock template (obtaining dkid)
  -> assign UVPDockController to the target stage
  -> effective account of selector-bound toConsentStageId signs and calls bindLink / bindLinkPair
  -> call reconcile and monitor window / deferred / emitted read surfaces
  -> operator approval stays an off-chain workflow; formal facts come from chain events
```

Trial composition, review, and dock sessions are off-chain workflow material; formal runtime facts are Dock registration, executor selection, binding, and emission events.

## Boundaries

- A/B orders are independent with identity `(planId, orderId)`; cross-plan references carry `planId`, and the two sides are linked by the composite identity.
- A Dock establishes a binding on an existing B order and emits output signals; orders are created by their own order's birth channel.
- Terminal state is driven only by the local stage/order end; output signals express B facts mapped from the A window.
- Store records and chain facts divide as stated in [Protocol Boundaries](../protocol-boundaries.md): chain events are the fact source, and off-chain layers only project and hold workflow state.

For the executor-perspective binding details, see [Dock and Binding](../state-machine/docking.md).
