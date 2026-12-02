---
title: Data Flow and Source of Truth
type: explanation
audience: 工程贡献者
status: verified
---

# Data Flow and Source of Truth

The key design of `uvp-eth` is that on-chain contracts and chain events are the source of truth; every other layer is a rebuildable view or an operational aid.

## Main Data Flow

The main data flow advances along "compiled artifacts -> Plan registration -> order birth and submission authority -> participants submit signals -> contract events -> indexer normalization -> projection rebuild -> Product DTO". For the full flow diagram, see [Architecture](architecture.md).

## Must Come from Chain

| State | Source |
| --- | --- |
| Whether a plan is registered | `PlanRegistered`. |
| Whether an order is registered | `OrderRegistered`. |
| Whether a signal was accepted | `SignalSubmitted`. |
| Whether a hook is waiting, ready, or cancelled | `HookStatusChanged` and `HookReady`. |
| Whether a timer was poked | `TimerPoked`. |
| Whether a Plan is usable | The publisher signature plus `PlanCommitted` / `PlanFinalized`. |
| Supplier SID, account binding, and active status | `UVPIdentityRegistry`'s `SupplierRegistered` / `SupplierStatusChanged` events; capability judgment remains with an off-chain Store. |
| Blinded disclosure commitments and attestation revocations | Peripheral `UVPComplianceAnchor`'s `DisclosureRootAnchored` / `DisclosureCommitted` / `AttestationRevoked` events. |
| Whether the stage supplier changed | Stage Patch Module's `StageSupplierPatchApplied` and the StateMachine's `StageSupplierAssigned`. |
| Whether the stage file map was updated | `UVPStateMachine`'s `StageFileWritten`. |
| Whether a Dock template is registered and a DockLink bound | Peripheral `UVPDockController`'s `DockRegistered` and `DockLinkBound`. |
| Whether Dock outputs were reconciled / emitted | `UVPDockController`'s `DockLinkReconciled`, `DockOutputSubmitted`, and `DockOutputDeferred`. |
| Whether stage tags were set | Peripheral `UVPStageTagAnchor`'s `StageTagSet`. |

## Cacheable but Must Be Rebuildable

| Data | Rule |
| --- | --- |
| `StateMachineOrderProjection` | Rebuilt from state-machine events. |
| `StateMachineTaskProjection` | Rebuilt from `HookReady`, assigned suppliers, stage supplier patches / stage file writes, and signal events. |
| Product proof rows | Generated from event provenance. |
| Supplier identity projection | Rebuilt from `UVPIdentityRegistry` and `UVPComplianceAnchor` events (`/chain/suppliers`, `/chain/identity-state`). |
| Stage patch and dock link projections | Rebuilt from the `StageSupplierPatchApplied`, `StageFileWritten`, `DockRegistered`, `DockLinkBound`, and `DockOutputSubmitted` event families. |
| Store catalog state | May merge metadata; Plan publication and supplier registration status must come from chain events. |

## Operational Aids Only

Relayer retry status, notification delivery status, and Store drafts are operational aids only. They cannot change Plan publication state, whether an Order exists, whether a Signal was accepted, or whether a Hook is ready. The same applies to governance ledger entries with `executionMode: "simulated"`: reconcile skips them, and staging-readiness treats them as unsatisfied.

## Reorg Handling

Indexer events carry a `removed` flag. `filterActiveChainEvents()` filters out logs removed by a reorg. Event primary keys use:

```text
chainId:contractAddress:blockNumber:transactionHash:logIndex
```

This key also enters Product proofs, telling users "which event on which chain this view came from".
