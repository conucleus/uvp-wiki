---
title: Architecture
type: explanation
audience: 工程贡献者
status: verified
---

# Architecture

The UVP EVM track is layered by source of truth: Zhixu and the compiler produce registrable Plans, contracts and registries record protocol facts, Chain Services rebuild product views from events, and Store, Order App, and uvp-client consume those views and submit authorized actions.

```mermaid
flowchart TD
  Z["Zhixu draft"] --> HC["uvp-core semantics / hook-core adapter / compiler"]
  HC --> P["Plan artifact / plan hash"]
  Store --> IR["UVPIdentityRegistry"]
  P --> SM["UVPStateMachine"]
  IR --> EV["identity events"]
  SM --> EV["state-machine events"]
  EV --> CS["Chain Services replay / projection"]
  CS --> DTO["Product DTO / HTTP API"]
  DTO --> Store["Zhixu Store"]
  DTO --> OrderApp["Order App"]
  DTO --> Exec["uvp-client"]
  Store --> CS
  OrderApp --> CS
  Exec --> CS
```

## Actual Deployment Topology

The conceptual flow explains object relationships; at runtime, browsers, APIs, contracts, events, the indexer, and databases form this loop:

```mermaid
flowchart LR
  Browser["User browser"]
  OrderApp["Order App"]
  Store["Store Console"]
  Exec["uvp-client / enterprise script"]
  ProductAPI["Chain Services\nProduct API"]
  StoreAPI["Chain Services\nStore API"]
  Relayer["Relayer / RPC boundary"]
  Contracts["UVPStateMachine\nUVPIdentityRegistry"]
  Events["On-chain events"]
  Indexer["Indexer / replay worker"]
  DB["Postgres projection"]
  ObjectStore["Object storage\nmetadata URI / encrypted files"]

  Browser --> OrderApp
  Browser --> Store
  OrderApp --> ProductAPI
  Store --> StoreAPI
  Exec --> ProductAPI
  ProductAPI --> Relayer
  StoreAPI --> Relayer
  Relayer --> Contracts
  Contracts --> Events
  Events --> Indexer
  Indexer --> DB
  DB --> ProductAPI
  DB --> StoreAPI
  ProductAPI --> ObjectStore
  StoreAPI --> ObjectStore
```

Postgres, object storage, and APIs in this diagram are product runtime layers. They may cache, retrieve, display, and relay, but protocol facts remain contract events, signatures, hashes, URIs, and replayable event provenance. The flow of truth advances along "Zhixu -> Plan artifact -> PlanCommitted/PlanFinalized -> submitSignal birth and submission authority -> Signal/Hook/timer/stage supplier patch/dock binding events -> replayable projection"; databases, object storage, notification queues, Store drafts, operator audits, and submission status are all projections or workflow state and cannot replace `UVPStateMachine`, `UVPIdentityRegistry`, or chain events.

## Layered Boundaries

| Layer | Code entry | Responsible for | Not responsible for |
| --- | --- | --- | --- |
| Semantics and compilation | `uvp-protocol/packages/hook-core/`, `uvp-protocol/packages/compiler/` | Parsing Zhixu, evaluating Hook semantics, generating deterministic artifacts and hashes. | Registering orders, storing business evidence plaintext, signing for participants. |
| On-chain facts | `uvp-protocol/contracts/uvp-contracts/`, `uvp-dock/`, `uvp-periphery/` | Fact records for Plans, Orders, Signals, Hooks, supplier registration, and peripheral Dock/tag/compliance anchors. | Product display, Store workflows, private file storage. |
| Service layer (rebuildable) | `uvp-chain-services/service/`, `uvp-protocol/packages/chain-read-contract/` | Pure-TS, zero-Rust on-chain read-only indexer, normalized Postgres projections, `/chain/*` generic read API (including `/chain/suppliers`, `/chain/identity-state`), and ops endpoints. | Becoming the source of truth for plan/order/signal/trust, coupling to Store/business backends, or producing business signatures. |
| External product surfaces and Store | External application repos, standalone sibling `../zhixu-store` | Translating on-chain facts into orders, tasks, proof, and Store catalogs; `zhixu-store` lives outside `uvp-eth`. | Rewriting contract facts, bypassing assigned-supplier submission authority. |
| Public client | `uvp-client/package/` | Browser-safe pure-chain SDK: `/core` (including Multicall3 `readOrderAdmissibleSignals`) and `/chain-read`. | Node-only entrypoints, custodying default private keys, taking over signature responsibility from businesses. |
| Deployment and evidence | `uvp-deploy/` | Release `deploy/`: address manifests, release records, compatibility matrix, staging gates. QA `qa/`: Anvil/Base Sepolia rehearsal, chaos. | Redefining protocol semantics or hiding failure evidence. |

## Component Bus

| Layer | Code entry | Facts or interfaces |
| --- | --- | --- |
| DSL/Semantics | `uvp-core/` (Git submodule), `uvp-protocol/packages/hook-core/`, `uvp-protocol/packages/compiler/` | Hook expressions, HookPlan, OnchainHookPlan, planId/planHash, and chain-event replay oracle (`replayChainEvents` / `compareChainEvents`). |
| On-chain execution | `uvp-protocol/contracts/uvp-contracts/`, `uvp-dock/`, `uvp-periphery/` | ABI, events, EIP-712 domains, 5 frozen core contracts, and 3 standalone peripheral contracts. |
| Bindings | `uvp-protocol/packages/protocol-bindings/` | Browser-safe ABI, EIP-712 typed-data builders, Merkle proofs, canonical JSON / evidence hashing, calldata builders. |
| Service layer | `uvp-chain-services/service/`, `uvp-protocol/packages/chain-read-contract/`, `packages/service-runtime/` | Pure-TS read-only chain indexer, rebuildable Postgres projections, `/chain/*` generic reads, and ops endpoints. |
| External apps and Store | Standalone sibling `../zhixu-store` and external application repos | Zhixu Store registry layer, participant order/task UI, proof display, and vertical funding adapters. |
| Public client | `uvp-client/package/` | Browser-safe SDK (`/core`, `/chain-read`). |
| Deploy/evidence | `uvp-deploy/` | Deployment domain by lane: release `deploy/` (manifests/records/matrix), QA `qa/` (Anvil harness, chaos), ops `ops/` (console, runbooks). |

## Subpages

| Subpage | Description |
| --- | --- |
| [Data Flow and Source of Truth](data-flow-and-truth.md) | Which states must come from chain, and which are only rebuildable projections or operational aids. |
| [Plan and Order Lifecycle](lifecycle.md) | The full lifecycle from Zhixu compilation and Plan publication to order birth and projection. |
| [Compiler and Hook Core](compiler-and-hooks.md) | DSL parsing, Hook semantics, deterministic compiled artifacts, and the compile-time semantics that must hold. |
| [Contracts and Registries](contracts-and-registries.md) | The boundaries of the 5 frozen core contracts (StateMachine, linked libraries, module slots) and 3 standalone peripheral contracts. |
| [Product BFF](product-bff.md) | Order drafts, invites, participant confirmation, authorization building, and registration submission workflows. |
| [App Adapters and Deploy](periphery-and-deploy.md) | How application-repo adapters, demos, and deployment records operate around the core protocol. |

## Architecture Rules

- Contracts and chain events are the sole source of truth for plan, order, signal, hook, publication, and deployment cutover; see [Protocol Boundaries](protocol-boundaries.md#source-of-truth).
- Store, Product API, Order App, and uvp-client may only consume, project, display, relay, or submit authorized actions; see [Protocol Boundaries](protocol-boundaries.md#product-surfaces-and-service-boundaries).
- Indexers and durable databases must be rebuildable from events and cannot become a protocol source of truth; see [Protocol Boundaries](protocol-boundaries.md#rebuildability).
- Application-repo adapters may implement funding, guarantee, payment, and agent capabilities but must consume core interfaces; see [Protocol Boundaries](protocol-boundaries.md#application-adapters).
- Every cross-module change must check for drift in ABI, events, typed data, canonical hashes, DTOs, CLIs, and release evidence; see [Protocol Boundaries](protocol-boundaries.md#public-interface-discipline).

## Related Entries

- [Plan and Order Lifecycle](lifecycle.md): watch how the components chain together through one order.
- [Module Map](../reference/module-map.md): workspace directories, responsibilities, and forbidden responsibilities.
- [Public Interfaces](../reference/public-interfaces.md): drift checks for ABI, events, EIP-712, hashes, DTOs, and release evidence.
- [Contracts and Events](../reference/contracts-and-events.md): on-chain interfaces and event reference.
