---
title: Executor
type: explanation
audience: 协议读者
preread: ../README.md
status: verified
---

# Executor

> Prerequisite reading: [Core Concepts](../README.md)
Executor is the DSL role word: the subject that carries a stage, produces business actions, or submits signals for an order at runtime. It can be a person, an enterprise system, a supplier-deployed wallet, an adapter, an AI/MCP agent, or the peripheral `UVPDockController` assigned as an ordinary registered supplier. The chain stores no executor entity — only the `stage -> supplierId` assignment and the permanent `supplierId -> supplier account` binding.

Keep Executor separate from Supplier:

| Object | Problem it solves | Typical authority |
| --- | --- | --- |
| Supplier | The on-chain registered fulfillment entity and its off-chain Store capability profile. | `UVPIdentityRegistry` SID/account/status + off-chain Store metadata. |
| Executor | Who actually executes or submits signals for the current order and stage. | `stage -> supplierId` assignment + `UVPIdentityRegistry.accountOf(supplierId)` + EIP-712 signature. |

Supplier is the capability and identity-registration subject; executor is the runtime role. One SID binds exactly one supplier account and never rotates; to change addresses, register a new SID and explicitly migrate the zhixu/plan to it.

## Who Uses It

Nuclei declare static suppliers and `selectedStages` on stages; control stages choose the target stage's supplier at runtime through a stage supplier patch (including assigning a dynamic or candidate stage to the peripheral `UVPDockController`). Product/Store/uvp-client route tasks, present fulfillment instructions, and organize signed submissions based on the order's supplier assignment.

## What It Produces

Order creation writes the birth fact; stage supplier patches produce `StageSupplierPatchApplied` (the first-assignment path also emits `StageSupplierAssigned`). Submissions by the assigned supplier account become on-chain signals/proof.

## Where Authority Comes From

Who may submit a signal is decided only by the source stage's currently effective assigned supplier account and the EIP-712 signature; supplier capability profiles are only Store's off-chain judgment (see [Supplier](supplier.md)) and confer no submission right.

## How an Executor Gets Selected

```text
Supplier self-registers a SID in UVPIdentityRegistry and a registrar activates it
  -> Store maintains capability tags, contacts, fulfillment records, and chain projections
  -> Zhixu stage declares a static supplier, or omits executor (dynamic stage)
  -> PlanCommit commits default/candidate supplier bindings
  -> after the Order is created, the selector stage's assigned supplier account assigns the target stage's SID through a stage supplier patch
  -> that SID's supplier account submits the target stage's business signals
```

Store gives nuclei and operators a candidate network, contact capability, and proof material; the on-chain `stage -> supplierId` assignment, SID active status, and EIP-712 signature decide whether an order accepts a submitted signal.

## Static Supplier

The DSL `executor` field is the static default configuration in the plan. It expresses "which class of subject this stage expects to carry it".

```yaml
executor:
  supplierType: organization
  supplierID: 7c1d3f52-9a4b-4e68-8f20-3b5d7a9c1e40
```

A plain static supplier must carry a `supplierID` and enters the compiled artifact's supplier route, so Product API, Store, Order App, and uvp-client know who to approach for that stage, which fulfillment instructions to show, and which resources or evidence are needed. The route is off-chain routing metadata; whether a signal is submittable still depends on the assigned supplier account and signature. Birth stages are carried only by static plain suppliers, and their `stage -> SID` assignment is immutable for the order's lifetime — no per-order stage supplier patch applies.

## Dynamic Stage Supplier Patch

Some stages have their supplier chosen during the run by a control stage with a selector binding. The control stage must be authorized via `selectedStages` to choose the target stage.

```yaml
selectedStages:
  - complete
sendSignals:
  - name: select_supplier
```

At runtime events like these appear:

```text
StageSupplierPatchApplied(orderId, selectorStageId, targetStageId, planId, selector, supplierId, previousSupplierId, patchNonce, ...)
StageSupplierAssigned(planId, orderId, targetStageId, supplierId, patchNonce)
```

The stage supplier patch affects only this Order and never modifies the Plan. The patch timing gates are fixed by category: an `assign` with `previousSupplierId == 0` only before the target stage's first signal, and a non-zero `handoff` only after it starts (requiring the previous assigned supplier account's signature over the same digest); a candidate stage must hit the Plan-committed kind=1 leaf in `supplierBindingsRoot` (fixed stages always reject, dynamic stages need no proof, birth stages always reject). The patch only changes `stage -> supplierId`; it writes no authorization set, and existing Signal facts stay unchanged. For the contract check details see [Stage Overlay](../state-machine/stage-overlay.md).

## Peripheral Dock Controller as Executor

The protocol core contains neither `supplierType: dock` nor kernel `dock_link`; the target Zhixu is Dock-unaware:

- Standalone peripheral `UVPDockController` self-registers as an ordinary supplier in `UVPIdentityRegistry` (`controllerSupplierId`) at construction.
- The target stage is assigned to `UVPDockController` as an ordinary static default, candidate, or dynamic stage (`effectiveStageAccount == address(controller)`), and the effective account of a selector-bound `toConsentStageId` authorizes a unidirectional `DockLink` via `bindLink` / `bindLinkPair`.
- `reconcile` / `reconcileOutput` evaluates the A window and checks `UVPStateMachine.signalAdmissionVerdict`, submitting B-side signals through `UVPStateMachine.submitSignal` as an ordinary assigned supplier account, per-output first-win. See [Zhixu as Executor](../apps/zhixu-as-executor.md) and language-manual §7.

## Where UVP Client Fits

`@uvp-eth/uvp-client` is a browser-safe pure-chain client SDK; see [UVP Client](../apps/uvp-client.md). It exposes two entrypoints:

- `core`: on-chain read/write helpers, signal and stage-file build/sign/submit, peripheral contract helpers, and Multicall3 `readOrderAdmissibleSignals` (batch-reading `UVPStateMachine.signalAdmissionVerdict`).
- `chain-read`: browser-safe client for `uvp-chain-services` `/chain/*` generic read endpoints.

UVP Client creates no order authorization, custodies no default private key, and exposes no Node-only entrypoint.
