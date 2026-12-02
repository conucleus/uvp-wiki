---
title: Dock and Binding
type: explanation
audience: 工程贡献者
preread: ../core/trigger.md
status: verified
---

# Dock and Binding

> Prerequisite reading: [Birth Signals and Order Entries](../core/trigger.md)

A Dock is the dual-track peripheral controller spec for cross-order collaboration: an independent `kind: Dock` document declares which output signal of which stage of a target Zhixu (side B) emits when which fact condition holds on which source of another Zhixu (side A). The protocol core (`UVPStateMachine`) contains neither `supplierType: dock` nor kernel `dock_link`, and the target Zhixu is Dock-unaware; on chain, the standalone peripheral `UVPDockController` (`uvp-protocol/contracts/uvp-dock/`) consumes `uvp.dock.v1` and submits ordinary target-order signals as an ordinary registered supplier.

Both orders are independent `UVPStateMachine` orders with the composite identity `(planId, orderId)`. A Dock maps facts that already happened in the A order into emission conditions on the B order; order creation still comes from each order's own birth channel. The invariant overview is in [Protocol Boundaries](../protocol-boundaries.md).

## Peripheral Controller Objects

| Object | Meaning |
| --- | --- |
| Dock document | Standalone `kind: Dock` definition: `spec.from{zhixu,source}` / `spec.to{zhixu,stage}` / `spec.signalMap`, compiled by `uvp-core analyzeDock` into `uvp.dock.v1`. |
| `UVPDockController` | Peripheral controller deployed outside the frozen core: self-registers as a supplier in `UVPIdentityRegistry` (`controllerSupplierId`) at construction and does not enter `UVPStateMachine.freezeModules()`. |
| Target stage assignment | The target Zhixu's `to.stage` assigns `UVPDockController` as an ordinary static default, candidate, or dynamic stage (`effectiveStageAccount == address(controller)`), and must not be a birth stage. |
| `DockLink` | Unidirectional A→B runtime order binding established through `bindLink` / `bindLinkPair` with consent from a selector-bound `toConsentStageId` effective account; on-chain identity is `linkId`. |
| Output window | One row per B output signal: the A window (the A-side `validWhen` program) and the B window (the B-side `UVPStateMachine.signalAdmissionVerdict` admission). |

## Registration: Declaring Static Dock Templates

`UVPDockController` (ABI `0.1`) holds the static Dock template registry. `registerDock(fromPlanId, fromSourceId, toPlanId, toStageId, toSourceId, docHash, outputs[])` stores the source/target plans, `fromSourceId`, `toStageId`, `toSourceId`, `docHash`, and every output's window instruction program (atoms + `SIGNAL` / `NOT` / `AND` / `OR` / `DELAY`). Registration is permissionless; every output and atom proves membership directly through `UVPStateMachine.verifySignalCapability`, and the target stage must not be a birth stage (`DockToStageIsBirthStage`).

- Identity: `dkid = dockIdFor(...)` (domain `"uvp.dock.id.v1"`, covering source/target plans, source/stage, `docHash`, and outputs hash); duplicate registration reverts `DockAlreadyRegistered`.
- Read surface: `getDock(dkid)` / `dockOutputCount(dkid)` / `getDockOutput(dkid, outputIndex)`.
- Event: `DockRegistered` carries the full outputs, atoms, and A-window programs.
- On the cloud track, `uvp`'s built-in Dock module consumes the same `uvp.dock.v1` spec; see `uvp-core/docs/cross-track-matrix.md`.

## Binding: `bindLink` / `bindLinkPair`

Establishing a unidirectional binding between concrete A and B orders takes two steps:

1. Assign `toStageId` on the B order to `UVPDockController` (`stateMachine.effectiveStageAccount == address(controller)`), using regular `UVPStagePatchModule.applyStageSupplierPatch` if `toStageId` is a dynamic or candidate stage.
2. The effective account of a `toConsentStageId` with a selector binding to `toStageId` (verified via `UVPStateMachine.verifyStageSelectorBinding`) authorizes `bindLink(req, "")` directly or signs EIP-712/EIP-1271 typed data (domain `UVPDockController` `1`, primary type `UVPDockControllerBindLink`) for relayed `bindLink` or paired atomic `bindLinkPair`.

At most one `DockLink` may occupy a target stage slot (`DockStageAlreadyLinked`; self-loops revert `DockSelfLoop`). The on-chain `linkId` formula is:

```text
linkId = keccak256(abi.encode("uvp.dock.link.v1",
  dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))
```

A successful bind emits `DockLinkBound`, carrying `linkId`, `dkid`, both `(planId, orderId)` pairs, `toStageId`, `toConsentStageId`, and `toConsent`.

## Windows and Emission: `reconcile` / `reconcileOutput`

`reconcile(linkId, outputCapabilityProofs[])` and `reconcileOutput(linkId, outputIndex, capabilityProof)` are permissionless progression entries:

1. Skip if the B signal already exists on the target order (first-win);
2. Evaluate the A window over A-order facts at `block.timestamp` via `UVPDockEvaluator` (same evaluator semantics as hooks; `~` closes on fact arrival, `+T` delays the anchor);
3. Check target stage materialization and `UVPStateMachine.signalAdmissionVerdict == Ready` (emitting `DockOutputDeferred` if deferred);
4. When ready, call `UVPStateMachine.submitSignal(submission, "")` directly with `submitter = address(controller)` through the ordinary stage authority gate with no core bypass.

Events: `DockLinkReconciled(linkId, emittedCount)`, `DockOutputSubmitted(linkId, outputIndex, toOrderId, toPlanId, toSourceId, signalId, payloadHash, idempotencyKey)`, and `DockOutputDeferred`.

## Read Surface and Replay

- On-chain reads: `getLink(linkId)` and `getStageLink(toPlanId, toOrderId, toStageId)` report binding state; `dockOutputWindow(linkId, outputIndex)` returns live `(active, srcSatisfied, srcDueAt, dstAdmissionReady, emitted)`, and historical window times are not stored on chain.
- Chain-read service: `uvp-chain-services` serves read-only projections rebuilt from `UVPDockController` events via `GET /chain/docks`, `GET /chain/docks/:dkid`, and `GET /chain/dock-links/:linkId`.
- Replay: cross-order links and emission facts are fully rebuilt from `DockRegistered`, `DockLinkBound`, `DockOutputSubmitted`, and the two orders' events.

## Boundaries

- Both orders are independent: `(planId, orderId)` composite identity; cross-plan references always carry `planId`.
- Zero Dock primitives in the protocol core: target Zhixus do not declare `supplierType: dock`, the core state machine has no internal `dock_link` bypass, and the controller submits through ordinary `UVPStateMachine.submitSignal` and `validWhen` admission.
- The target `to.stage` must not be a birth stage; birth is carried only by birth signals ([Birth Signals and Order Entries](../core/trigger.md)).
- Store trial composition, review, and dock sessions are off-chain workflow material; formal facts are `UVPDockController` events and the events of both orders.
- Unknown, pending, reverted, and retryable states stay distinct in the rendered result.

For the collaboration narrative, see [Dock Collaboration](../apps/zhixu-as-executor.md).
