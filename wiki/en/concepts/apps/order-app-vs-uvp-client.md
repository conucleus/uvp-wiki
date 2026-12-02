---
title: Order App vs UVP Client
type: explanation
audience: Executors, integration engineers
preread: ../core/executor.md
status: verified
---

# Order App vs UVP Client

> Prerequisite: [Executor](../core/executor.md)

Order App and `@uvp-eth/uvp-client` are both signal-producer entry points, but they differ in audience and layer: Order App is the human-facing browser application (maintained in a standalone application repository outside `uvp-eth`), while `@uvp-eth/uvp-client` is the browser-safe pure-chain client SDK in `uvp-eth` shared by Order Apps, host frontends, and automation tools. See [UVP Client](uvp-client.md) for details.

## Execution entries

| Entry | For | Fact boundary |
| --- | --- | --- |
| Order App (external application-repo browser frontend) | Ordinary participants: order creation, tasks, order room, and proof inspection. | Consumes chain projections and wallet signing via `@uvp-eth/uvp-client` (`/core` and `/chain-read`) or an application BFF; owns no order state. |
| `@uvp-eth/uvp-client/core` | Host frontends, Order Apps, executors, and adapters. | Pure-chain contract reads/writes, EIP-712 typed-data preparation, Multicall3 `readOrderAdmissibleSignals` (over `UVPStateMachine.signalAdmissionVerdict`), and event-replay helpers; reads no env/localStorage and holds no private keys. |
| `@uvp-eth/uvp-client/chain-read` | Frontends, scripts, or BFFs reading `/chain/*` projections. | Read-only client for `uvp-chain-services`' generic `/chain/*` endpoints; changes no on-chain state. |

Order App is the human order surface; `@uvp-eth/uvp-client` is the shared pure-chain SDK for host integration, frontends, and automation tools. Both end at the same on-chain authorization and event proofs.

## Order App

Order App serves human participants with a focused fulfillment flow (maintained in external application repositories):

- wallet connection and participant identity check;
- plan loading / order birth and the order-room read view;
- task to-dos, evidence fingerprint preparation, wallet signature confirmation, and proof inspection.

The UI never exposes HookPlan, sourceId, signalId, ABI, calldata, or gas. Its pure-chain reads/writes, typed-data builders, and `/chain/*` reads come from `@uvp-eth/uvp-client` (`/core` and `/chain-read`).

## UVP Client

`uvp-client/package` is the browser-safe pure-chain client SDK with only two subpath entry points (no `uvp-client/node`, no `/browser` or `/headless` split, and no CLI):

| Entry | Use |
| --- | --- |
| `@uvp-eth/uvp-client/core` | chain target config, core and peripheral contract reads/writes, signal and stage-file build/sign/submit, validation, evidence hashing, and Multicall3 `readOrderAdmissibleSignals`. |
| `@uvp-eth/uvp-client/chain-read` | typed HTTP client for `uvp-chain-services`' `/chain/*` read-only endpoints. |

Human frontends, enterprise scripts, and supervised automation tools all share this same pure-chain construction and read layer while managing wallet providers or controlled signer boundaries on their own, instead of duplicating ABI, typed data, or transport logic.

## Common boundaries

This section is the single authoritative statement for the execution surface.

Neither entry can bypass:

- assigned-supplier submission authority;
- EIP-712 business signatures;
- payload hashes;
- first-writer-wins signal semantics;
- chain event proofs;
- `stage -> supplierId` assignment, `UVPIdentityRegistry.accountOf(supplierId)`, and EIP-712 signatures; stage supplier patches have their own selector authorization surface.

Order App owns no order state; uvp-client owns no order state, session, or private key.
