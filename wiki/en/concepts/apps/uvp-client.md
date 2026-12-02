---
title: UVP Client
type: explanation
audience: Executors, integration engineers
preread: order-app-vs-uvp-client.md
status: verified
---

# UVP Client

> Prerequisite: [Order App vs UVP Client](order-app-vs-uvp-client.md)

`@uvp-eth/uvp-client` is a browser-safe pure-chain client SDK: one package, two public entrypoints (with no `uvp-client/node` or server-only entry). It only builds, signs, submits, and reads on-chain facts and generic `/chain/*` projections; it never owns order state, sessions, private keys, or a server process.

| Entry | Responsible for | Not responsible for |
| --- | --- | --- |
| `@uvp-eth/uvp-client/core` | chain target config, core and peripheral contract read/write helpers, signal and stage-file build/sign/submit, validation, evidence hashing, and Multicall3 `readOrderAdmissibleSignals` reading `UVPStateMachine.signalAdmissionVerdict` | browser/host policy, business backend, private-key custody |
| `@uvp-eth/uvp-client/chain-read` | browser-safe client and wire DTO decoders for `uvp-chain-services` `/chain/*` generic read endpoints | business DTOs, sessions, tx broadcast |

ABI, EIP-712 typed data, and canonical hashes are single-sourced in `@uvp-eth/protocol-bindings`; chain-read DTOs are single-sourced in `@uvp-eth/chain-read-contract`.

## Core Entry and Live Admissible Signals

Per-order live admissible signals are not computed by a `uvp-chain-services` route; instead `@uvp-eth/uvp-client/core`'s `readOrderAdmissibleSignals` batches on-chain `UVPStateMachine.signalAdmissionVerdict` calls via Multicall3:

```ts
import { readOrderAdmissibleSignals } from '@uvp-eth/uvp-client/core';
```

All EIP-712 signing material comes from the caller's wallet or host provider; the package reads no env vars or `localStorage` and custodies no private keys.

## Chain-Read Entry

```ts
import { ... } from '@uvp-eth/uvp-client/chain-read';
```

The host injects `baseUrl` and `fetch` to read `uvp-chain-services` endpoints (`/chain/orders*`, `/chain/plans*`, `/chain/docks*`, `/chain/dock-links/:linkId`, `/chain/suppliers*`, `/chain/identity-state`, `/chain/sync-state`, `/chain/snapshot`) with typed decoders.

## Boundaries

- No HTTP server, no database ownership, no business ruling.
- No submitter authorization table; authority comes from `UVPStateMachine`'s `stage -> supplierId` facts and `UVPIdentityRegistry.accountOf`.
- No `uvp-client/node` entry or default key custody; signing authority stays with the caller's wallet.
- Funding/guarantee/payment adapters live in external standalone application repositories.

See [Protocol boundaries](../protocol-boundaries.md) for invariants and [Order App vs UVP Client](order-app-vs-uvp-client.md) for the surface split.
