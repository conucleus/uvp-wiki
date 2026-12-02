---
title: Indexer and Projections
type: reference
audience: 工程贡献者
status: verified
---

# Indexer and Projections

The indexer is the replay entry point of the rebuildable service layer. It reads core contract (`UVPStateMachine`, `UVPStagePatchModule`, `UVPIdentityRegistry`) and peripheral contract (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`) events from chain, normalizes logs into internal service events, and projects normalized relational Postgres views served via `/chain/*` generic reads.

It is responsible for replaying facts and building read models. The projection database lets upper-layer apps and clients quickly query orders, plans, stage files, Docks, and supplier status; after the database is wiped it must be rebuildable from the configured deployment block.

## Code Entry Points

| File | Responsibility |
| --- | --- |
| `src/indexer/viem-event-source.ts` | Reads contract logs from EVM RPC and preserves chain id, contract address, block, tx, and log index. |
| `src/indexer/events.ts` | Normalizes raw contract logs into `ChainEvent`, covering core state-machine, module, and peripheral contract events. |
| `src/indexer/service.ts` | Indexer runtime entry point, supporting normal sync and rebuild. |
| `src/indexer/replay.ts` | Unified event ordering and replay orchestration. |
| `src/indexer/projections/` | Per-object projection rebuild files (orders, signals, stage assignments, stage files, plans, Docks and `DockLink`s, supplier status, and compliance anchors). |
| `src/projection/plan-artifacts.ts` | Postgres store for immutable recorded `plan_artifacts` used for capability vocabulary enrichment; a missing artifact fails closed. |
| `src/storage/projection-store.ts` | Normalized relational Postgres projection store (Postgres-only). |

## Input Events

The indexer consumes core and peripheral on-chain event sources:

| Source | Representative events | Projection purpose |
| --- | --- | --- |
| `UVPStateMachine` & `UVPStagePatchModule` | `PlanCommitted`, `PlanFinalized`, `OrderRegistered`, `OrderTriggered`, `SignalSubmitted`, `HookStatusChanged`, `HookReady`, `TimerPoked`, `StageSupplierAssigned`, `StageSupplierPatchApplied`, `StageFileWritten`. | Rebuild plans, orders, stage supplier assignments, stage file maps, hook status, and event timelines. |
| `UVPIdentityRegistry` | `SupplierRegistered`, `SupplierRegistrarSet`, `SupplierStatusChanged`. | Rebuild supplier UUID SIDs, permanent bound accounts, and `pending/active/suspended/revoked` status projections (no subject namespace). |
| `UVPDockController` | `DockRegistered`, `DockLinkBound`, `DockOutputSubmitted`, `DockOutputDeferred`, `DockLinkReconciled`. | Rebuild static Dock templates, unidirectional `DockLink` bindings, and output emissions (live A/B windows are read directly from `UVPDockController.dockOutputWindow`). |
| `UVPStageTagAnchor` & `UVPComplianceAnchor` | `StageTagSet`, `DisclosureRootAnchored`, `DisclosureCommitted`, `AttestationRevoked`. | Rebuild stage KV tags, blinded disclosure commitments, and attestation revocations (`/chain/identity-state`). |

## Output Projections

| Projection | Consumers | Notes |
| --- | --- | --- |
| Order projection | `/chain/orders*` generic chain reads. | Must carry `chainId`, `stateMachineAddress`, and composite `(planId, orderId)`. |
| Plan projection | `/chain/plans*`, `admissions`, `triggers`. | Enriched with immutable recorded `plan_artifacts` for capability vocabulary. |
| Supplier & identity projection | `/chain/suppliers*`, `/chain/identity-state`. | Derived from `UVPIdentityRegistry` and `UVPComplianceAnchor`; revoked stays displayed as revoked. |
| Dock projection | `/chain/docks*`, `/chain/dock-links/:linkId`. | Static Docks and unidirectional `DockLink`s come from `UVPDockController` events; historical window times are neither on chain nor persisted. |
| Sync status | `/chain/sync-state`, `/readyz`, `/admin/diagnostics`. | Exposes finality/reorg/sync lag; syncing states stay pending. |

For DTO field definitions, see [Product DTO](../product/dto.md).

## Order ID Resolution

An `orderId` is only unique inside a single `(chainId, stateMachineAddress, planId)` context and can repeat across deployments or plans, so the projection key must include both contract and plan context. A service may accept a bare id when it is unique; if multiple candidates exist, the API should return ambiguous candidates.

Authoritative source: the composition of the projection key follows the implementation in `uvp-chain-services/service/src/indexer`.

```text
projection key = chainId + stateMachineAddress + planId + orderId
```

## Relation to Hook-Core Replay

`uvp-protocol/packages/hook-core/` provides the chain-event replay oracle (`replayChainEvents` / `compareChainEvents`; see [Event Replay](../state-machine/replay.md)) that proves state-machine semantics have not drifted. The Chain Services indexer builds pure read-only projections from real chain events. Both work after on-chain facts exist; the contract remains the source of runtime decisions.

## Boundaries

- Business completion comes from signal/proof, not from database state.
- Orders/tasks come from state-machine events, not from Store metadata.
- While reorg/finality is unconfirmed, states remain pending or syncing.
- Identity projections and Store review use separate fields.
- Preserve contract context; Product DTOs may simplify language, but proof fields must map back to chain events.
