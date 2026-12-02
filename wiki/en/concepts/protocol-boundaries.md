---
title: Protocol Boundaries
type: explanation
audience: 协议读者
preread: README.md
status: verified
---

# Protocol Boundaries

> Prerequisite reading: [Core Concepts](README.md)
This page is the single authoritative statement of UVP protocol boundaries. Everywhere else in this wiki, these boundaries are referenced with one sentence plus a link here, never restated in full. Protocol truth comes from code, `uvp-protocol/contracts/uvp-contracts/fixtures/`, chain events, and release records; if this page ever conflicts with the implementation, the implementation wins and this page gets fixed.

One doctrinal sentence frames all the boundaries below: the system promises correspondence, not truth — every record must correspond to some principal's actual expression; fraud committed with a stolen key is the holder's intent, and the system must not add a judgment layer on top of it; what the system must never do is author content itself, fake success, or substitute silent defaults.

## Source of Truth

Contracts and chain events are the only source of truth for plan, order, signal, hook, publication, and deployment cutover state. Backends, Store, Order App, uvp-client, and application adapters may consume, project, present, relay, or extend core state — they cannot rewrite it. See [Data Flow and Source of Truth](data-flow-and-truth.md).

## Rebuildability

Every off-chain store — indexer databases, Product BFF databases, Store workflow state — must be rebuildable from chain events starting at the configured deployment block. They may cache, accelerate, and enrich the experience, but they are never sources of truth and may not retain state that cannot be explained after a rebuild. Operational details: [Storage, Migration, and Runtime Profile](services/storage-runtime.md).

## Read-Model Boundary

Store metadata is a read model: supplier capabilities, tags, reputation, search ranking, recommendations, contact info, review status, notification status, Dock declarations and sandbox records, and operator audits are off-chain commercial and workflow data owned by Store or Product surfaces. Whether business actually progresses is always decided by registry/state-machine events (`PlanFinalized`, `OrderRegistered`, `SignalSubmitted`, `HookReady`). Canonical example: `approved_for_broadcast` only means Store is willing to take the next step; whether a Plan is usable depends on finalization in `UVPStateMachine`.

## Identity Boundary

There is exactly one source of on-chain execution identity: `UVPIdentityRegistry`. It records supplier capability/account bindings only — permanently binding a UUID SID 1:1 to one account (direct or EIP-712/EIP-1271 relayed self-registration) and constraining usability through registrar-gated `pending/active/suspended/revoked` status transitions; `UVPStateMachine` resolves the submitter of a stage fact only as `accountOf(effectiveSupplierId) + active`.

- `UVPIdentityRegistry` contains no subject namespace or `IdentityBinding`; offline disclosure commitments and attestation revocations live on the standalone peripheral contract `UVPComplianceAnchor` (including gasless EIP-712/EIP-1271 `commitDisclosureFor`), which never participates in `UVPStateMachine` submission-authority checks.
- `zhixu-registry` (in the standalone sibling repository `../zhixu-store`) is an off-chain data registration layer (`ZhixuRecord`); it mints no SID and grants no on-chain execution authority.

Neither off-chain profiles nor peripheral compliance anchors can grant state-machine submission authority: any new execution/authorization path bypassing `UVPIdentityRegistry`'s active SID check is rejected in review. See [Contracts and Registries](contracts-and-registries.md) and [Trust Domains](trust/domains.md).

## Authorization and Signatures

- Business signatures come only from authorized participants' wallets; a relayer may broadcast transactions and pay gas but never creates business signatures.
- Signal submission authority is the source stage's currently effective assigned supplier account (the SID must be active), signed as EIP-712 typed data.
- Each `(planId, orderId, sourceId, signalId)` accepts exactly one successful write (first-writer-wins); later duplicate external submissions are absorbed idempotently (no repeated advance), with the `SignalAlreadyExists` revert reserved for engine-internal write entry points. Details: [Signal](core/signal.md) and [EIP-712 and Relayer](trust/eip712-relayer.md).

## Plan Lifecycle

A Plan is committed via `commitPlan()` binding the publisher signature (the five PlanCommit fields: `publisher` / `hooksHash` / `capabilitiesRoot` / `supplierBindingsRoot` / `deadline`; signal capability, stage selector binding, and `fileWriteTargets`-derived file-writer binding leaves are all folded into `capabilitiesRoot`), then finalized via `finalizePlan()`; only finalized Plans can create Orders. Plan identity derives from publisher plus committed content (`planId = hash(publisher, runtimePlanHash)`, runtime hash domain `uvp.plan.runtime.v8`, three-tuple preimage `(hooksHash, capabilitiesRoot, supplierBindingsRoot)`). The 2 external module slots frozen at deployment (`stagePatchModule`, `identityRegistry`) cannot be swapped by the owner; upgrades require deploying a new StateMachine and cutting over explicitly via a new deployment manifest. See [Contracts and Registries](contracts-and-registries.md), [Canonical Hash](artifacts/canonical-hashes.md), and [Plan and Order Lifecycle](lifecycle.md).

## Order and Evidence Boundary

Once registered, an Order is an independent fact stream; the core protocol defines no terminal running/completed/cancelled states, and product-visible completion comes from authorized signals and proofs. Contracts, invoices, logistics documents, photos, OCR text, and other business materials never go on chain in plaintext — chains store only payloadHash, metadata URIs, opaque stage file `{key,payload}` entries, signatures, and events. A proof row should trace to tx, block, log, contract, chain id, event, and payload context. See [File Resources](core/file-resources.md) and [Evidence, Proof, and File Resource](services/evidence-proof.md).

## Product Surfaces and Service Boundaries

Product API may prepare typed data, verify signatures, call the relayer, and return proofs, but authorization checks always execute in the contract; Store review is platform workflow, not trust publication; Order App and uvp-client never expose HookPlan/sourceId/ABI/calldata/gas details and cannot bypass the assigned supplier account's submission authority. Role names are display-only; rights come from on-chain assigned-supplier state.

## Application Adapters

Funding, USDC, settlement custody, guarantee, payments, logistics, and enterprise-system adapters belong to application repositories: they run around the core state machine, consuming `UVPStateMachine`, `UVPIdentityRegistry` name resolution, Product DTO, or uvp-client interfaces — they must not turn funding, guarantee, payment, release, refund, or disputed-payout state into new core facts.

## Public Interface Discipline

ABI, event topics, EIP-712 typed-data domains, canonical hash domains, artifact schemas, Product DTOs, deployment manifests, HTTP API contracts, and release evidence are public interfaces. Any change must explicitly update fixtures, pass `pnpm verify:protocol-freeze`, and sync adapters/indexers/executors/deployment scripts. Event inventory: [Contracts and Events](../reference/contracts-and-events.md); interface map: [Public Interfaces](../reference/public-interfaces.md); change checklist: [Daily Development](../how-to/development.md).

## Runtime Environment Discipline

Every runtime configuration is an explicit declaration; there are no demo or mock modes behind any profile. The Product API has no demo data source — an empty projection returns an empty array or `detail_unavailable`, and no `?fallback=demo` parameter or `UVP_PRODUCT_DEMO_MODE` key exists; frontends have no demo mode either — Store access level comes only from environment/login session. The storage engine is PostgreSQL only: `CHAIN_SERVICES_DATABASE_URL` (which must be a `postgres://` DSN) is required in every environment, and a missing value fails at startup with an error naming the key; the driver switch and the SQLite/in-memory engines have been removed.

Staging/testnet profiles must fail closed: storage accepts only a Postgres DSN (there is no memory/SQLite to switch to), rejecting localhost RPC, permissive authorization, and Anvil default private keys; every bootstrap entry requires an explicit deployer private key (the `UVP_ETH_DEPLOYER_PRIVATE_KEY` environment variable, or a key file via `--private-key-file` / `UVP_ETH_DEPLOYER_PRIVATE_KEY_FILE`; keys never travel through argv, and a `--private-key` argument is explicitly rejected). Private keys, RPC secrets, JWT secrets, and object-storage credentials appear only redacted — never in the repository, logs, or docs. Execution details: [Storage, Migration, and Runtime Profile](services/storage-runtime.md) and [Troubleshooting](../how-to/troubleshooting.md).
