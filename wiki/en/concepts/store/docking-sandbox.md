---
title: Dock Declaration and Trial Pairing
type: explanation
audience: 凝结核成员、Dock 接入方
preread: README.md
status: verified
---

# Dock Declaration and Trial Pairing

> Prerequisite reading: [Zhixu Store](README.md)

Cross-order collaboration is declared by a standalone peripheral `kind: Dock` document; the protocol core contains neither `supplierType: dock` nor kernel `dock_link`, and the target Zhixu is Dock-unaware. The Store side organizes Dock declaration editing, trial pairing, and review material, and displays projections of on-chain facts. Whether a Dock template is registered, whether a `DockLink` is bound, and whether an output has been emitted follow the standalone peripheral `UVPDockController` events and read views (see [Protocol Boundaries](../protocol-boundaries.md) for the overall boundary).

## The Dock declaration

A Dock is an independent peripheral document published alongside `kind: Zhixu`, not inside `Zhixu.spec`; it declares a static A→B time-window subscription:

```yaml
apiVersion: uvp/v0
kind: Dock
metadata:
  name: packing_service
spec:
  from:
    zhixu: zx-9c41f0d27a3e5b86c4d1af0b7e285c36   # A-side content-derived uid (zx-<32hex>)
    source: seller
  to:
    zhixu: zx-2f7a1c9b4e6d8053a1c2b3d4e5f60718   # B-side content-derived uid
    stage: packing                                # B-side non-birth stage (Dock-unaware)
  signalMap:
    cmp: "seller::packing.str & ~seller::packing.cmp"
```

- `spec.from.zhixu` / `spec.from.source`: the A-side definition's content-derived uid and its source; the `signalMap` expression atoms come from signals declared by that source stage's `sendSignals`.
- `spec.to.zhixu` / `spec.to.stage`: the B-side definition uid and target stage (must not be a birth stage of the target Zhixu, modeled as an ordinary static, candidate, or dynamic stage); its output signal names are declared in `sendSignals`.
- `spec.signalMap`: B-side output signal name → A-side `validWhen` expression; the header source is fixed to `spec.from.source` and parsed with the Hook DSL filter profile.

The compiled artifact is `uvp.dock.v1` (produced by `uvp-core analyzeDock`); on chain, `UVPDockController.dockIdFor(...)` (domain `"uvp.dock.id.v1"`) derives the deterministic `dkid`. The interface is expressed entirely by the two stages' declarations: the A-side fact face is the signals declared by `sendSignals` on the `from.source` stage, and the B-side output face is `to.stage`'s `sendSignals`.

## What the Store side organizes

The Store side organizes trial-pairing records, review material, and projections of on-chain facts; this is off-chain workflow (see the read-model boundary in [Protocol Boundaries](../protocol-boundaries.md)):

- Edit Dock declaration drafts and validate them against the `kind: Dock` field closure: content-derived identity of the `from` / `to` definition uids, existence of `from.source` and `to.stage`, non-birth check on `to.stage`, `signalMap` output names belonging to `to.stage.sendSignals`, and expression atoms belonging to the `from.source` stage's `sendSignals`.
- Trial pairing checks whether the A/B plans' capability vocabularies cover the `signalMap` atoms and outputs (`UVPDockController.registerDock` verifies every atom and output directly via `UVPStateMachine.verifySignalCapability`), and whether the target stage's `sendSignals.validWhen` expresses the B window.
- Generate operator review material and a proof checklist: the declaration text, the compiled `docHash` / `dkid`, capability material, and both plans' identities.
- Display on-chain fact projections: `DockRegistered` (static registration), `DockLinkBound` (unidirectional `DockLink` binding), and `DockLinkReconciled` / `DockOutputSubmitted` / `DockOutputDeferred` (reconciliation and emission), plus chain-services `/chain/docks`, `/chain/docks/:dkid`, and `/chain/dock-links/:linkId` read faces. Current A/B window values come live from `UVPDockController.dockOutputWindow`; window history is not on chain.

Passing trial pairing means the declaration shape and material are complete; protocol facts are still produced by on-chain registration, target-stage assignment, `bindLink`, and `reconcile`.

## Formal path

```text
Publish standalone kind: Dock document
  -> both plans are publisher-signed, committed, and finalized (capabilitiesRoot commits atoms and outputs)
  -> UVPDockController.registerDock (permissionless; verified per atom / per output via UVPStateMachine.verifySignalCapability)
  -> the B order is created through a birth channel (Dock does not create orders)
  -> assign UVPDockController to the target stage (ordinary static default, candidate, or dynamic assignment)
  -> effective account of selector-bound toConsentStageId signs and calls UVPDockController.bindLink / bindLinkPair
  -> UVPDockController.reconcile / reconcileOutput evaluates the A window and checks target stage materialization and signalAdmissionVerdict, emitting via UVPStateMachine.submitSignal per output first-win
```

At most one `DockLink` may bind per target stage slot (duplicates revert `DockStageAlreadyLinked`), with `linkId = keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))`. `reconcile` is permissionless: any caller can advance emission when the A/B windows intersect, and `DockLinkReconciled` / `DockOutputSubmitted` events stay on chain.

## Suggested trial-pairing record

| Field | Description |
| --- | --- |
| from / to | A-side and B-side definition uids (`zx-<32hex>`), `from.source`, `to.stage`. |
| signalMap | B output signal → A-side expression; the compiled per-output AST / dependencies / atoms. |
| Compile identity | The `uvp.dock.v1` `docHash` and `dkid` derived by `UVPDockController.dockIdFor`. |
| Target stage declaration | Non-birth stage, `receiveSignals`, `sendSignals` (including `validWhen`), and target-stage assignment / selector binding. |
| Capability checklist | A-plan atom capability material, B-plan output capability material, and `toConsentStageId -> toStageId` selector proof. |
| On-chain facts | `DockRegistered`, `DockLinkBound`, `DockLinkReconciled`, `DockOutputSubmitted`, and both orders' proof. |
| review | Operator notes, risks, approval status; does not enter protocol facts. |

## Boundaries

- A Dock is a peripheral A→B controller spec: the two orders are peers, the target Zhixu is Dock-unaware, and a Dock creates no order, changes no order id, and moves no facts.
- The Store only organizes declaration drafts, trial pairing, and review material, and displays on-chain fact projections; each fact's owner is defined by [Protocol Boundaries](../protocol-boundaries.md).
- The formal relation is read from `DockLinkBound` and the target-stage assignment; output emission from `DockOutputSubmitted`; B-order progress from authorized signals / proof.
- For the full declaration and binding mechanism see [Dock and Binding](../state-machine/docking.md); for peripheral collaboration see [Dock Collaboration](../apps/zhixu-as-executor.md).
