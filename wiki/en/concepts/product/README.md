---
title: Product DTO and User Surfaces
type: meta
audience: 产品与前端工程师、协议读者
preread: ../protocol-boundaries.md
status: verified
---

# Product DTO and User Surfaces

> Prerequisite reading: [Protocol Boundaries](../protocol-boundaries.md)
Product DTOs and user surfaces define the object language that ordinary users and product frontends see: orders, tasks, evidence, proof, participants, trust status, and the signal container. They do not carry event replay, indexing, or HTTP runtime; those runtime capabilities belong to [Chain Services](../services/chain-services.md). Product surfaces only care how on-chain projections are expressed as DTOs and consumed by Order Apps, host frontends (via `@uvp-eth/uvp-client`), and application-repo adapters in external repositories.

```text
chain events
  -> rebuildable Chain Services projection (/chain/*)
  -> application-side Product DTO
  -> Order App / host (@uvp-eth/uvp-client) / application-repo adapter
```

The most important translation is from DSL stage to Product task:

```text
stage.receiveSignals
  -> compiled Hook
  -> emitReady=true
  -> HookReady
  -> ProductTaskDTO
  -> user or executor submits a Signal
  -> Product proof row
```

## Runnable surfaces

End-user Order Apps, host frontends, and product BFFs live in standalone application repositories outside `uvp-eth`, building on the pure-chain SDK `@uvp-eth/uvp-client` (`/core` and `/chain-read`) and `uvp-chain-services` read-only projections. Application repositories carry their own screenshots; this page embeds none.

## Protocol language and product language

| Protocol language | What a product surface may say |
| --- | --- |
| `OrderRegistered` | The order has been created and is waiting for participants or task progress. |
| `StageSupplierAssigned` / `StageSupplierPatchApplied` | An assigned supplier account is allowed to submit that stage's action. |
| `HookReady` | A task is now actionable. |
| `SignalSubmitted` | A participant submitted an evidence fingerprint or confirmation action. |
| `HookStatusChanged` | Waiting on a condition, ready, cancelled, or still unmet. |

Ordinary users mainly see orders, tasks, participants, evidence, and proof. Protocol fields such as `sourceId`, `signalId`, `hookId`, gas, and ABI can live in an advanced proof view in service of verifiability.

## User surfaces

| Page | Purpose |
| --- | --- |
| [Product DTO](dto.md) | Ordinary-user order/task/proof/trust DTOs that hide hook and ABI details. |
| [Signal Container](signal-container.md) | The product packaging for task, evidence, typed data, signature, submit, and proof. |
| [Order App and client](apps.md) | How external-repo Order Apps, `@uvp-eth/uvp-client`, and application-repo adapters consume the same on-chain projection. |
| [Product API Endpoints](../../reference/product-api-endpoints.md) | Current `/chain/*` and ops routes plus the application-repo Product API boundary. |

## Boundaries

| Layer | Responsibility |
| --- | --- |
| [Chain Services](../services/chain-services.md) | Pure-TS read-only chain indexer rebuilding Postgres projections from chain events and serving generic `/chain/*` reads plus health/ops routes. |
| Product DTO and user surfaces | Define how ordinary users and product frontends express order/task/proof/trust, and define the signal-container data contract (implemented in external application repositories). |
| [Order App](../apps/order-app.md) / [UVP Client](../apps/uvp-client.md) | `@uvp-eth/uvp-client` provides `/core` (including Multicall3 `readOrderAdmissibleSignals`) and `/chain-read`; application frontends inject wallets to sign and inspect proofs. |
| [Zhixu Store](../store/README.md) | Standalone sibling repository (`../zhixu-store`) outside `uvp-eth` handling off-chain catalog, profiles, and operational workflow; owns no on-chain execution authority. |

- Store and registry records, signatures, and opaque refs belong to off-chain data layers and never replace on-chain events.
- Application-layer Product APIs can prepare typed data, assist broadcasting, and return proof; authorization checks are always enforced by contracts. The single authoritative statement of protocol invariants is [Protocol boundaries](../protocol-boundaries.md).
- If a status returned by a Product API cannot be traced to event provenance, it is a product read model or workflow state, not a chain fact.
- Pure-chain client SDK entrypoints are `@uvp-eth/uvp-client/core` and `@uvp-eth/uvp-client/chain-read`; production runtime, key governance, and live operator runbooks are carried by execution and operations pages.
