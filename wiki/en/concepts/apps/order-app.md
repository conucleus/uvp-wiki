---
title: Order App
type: explanation
audience: 参与者、前端工程师
preread: order-app-vs-uvp-client.md
status: verified
---

# Order App

> Prerequisite reading: [Order App vs UVP Client](order-app-vs-uvp-client.md)
Order App is the human-facing order-fulfillment frontend pattern (maintained in standalone application repositories outside `uvp-eth`). Like `@uvp-eth/uvp-client`, it is a signal producer, but its default reader is human: participants open tasks, check wallet responsibility, prepare evidence fingerprints, confirm signatures, submit, and inspect proof.

It does not own order facts. Orders, signals, hooks, and proof come from replayable `UVPStateMachine` events; supplier SID-to-account bindings and status come from `UVPIdentityRegistry`. An Order App uses `@uvp-eth/uvp-client` (`/core` and `/chain-read`) to talk directly to contracts and `uvp-chain-services`' `/chain/*` projections, or layers application-side Product BFF DTOs and signal containers on top.

```text
Chain-read projections (/chain/*) or application Product API
  -> task inbox and readiness (live admission via Multicall3 signalAdmissionVerdict)
  -> evidence fingerprint
  -> prepare-submit typed data
  -> participant wallet signature
  -> submit
  -> proof display
```

## Typical module boundaries

Product frontend source lives in standalone application repositories (outside the `uvp-eth` monorepo) and typically separates these surfaces:

| Surface | Responsibility |
| --- | --- |
| Chain-read / API adapter | Reads order projections, live admissible signals, and proofs through `@uvp-eth/uvp-client/chain-read` and `/core`, or consumes application BFF DTOs. |
| Participant identity & wallet | Connects browser wallets (EIP-1193 / EIP-712 / EIP-1271) and checks whether the wallet matches the stage's assigned supplier account. |
| Onboarding / invites | Application-layer participant onboarding and role invitations. |
| Task room | Shows to-dos, readiness, blocked reasons, and submit actions. |
| Evidence | Generates or displays evidence fingerprints without putting business plaintext on chain. |
| Proof | Shows proof rows, submission status, and on-chain event provenance. |
| Notifications | Shows coordination reminders without changing on-chain state. |

## Split from UVP Client

Order App faces human participants while `@uvp-eth/uvp-client` provides the underlying pure-chain SDK shared by Order Apps, host frontends, and automation tools; see [Order App vs UVP Client](order-app-vs-uvp-client.md). Neither can bypass assigned-supplier submission authority, EIP-712 business signatures, first-writer-wins, and other protocol invariants — see [Common boundaries](order-app-vs-uvp-client.md#common-boundaries), with the invariant overview in [Protocol boundaries](../protocol-boundaries.md).

## Interface language boundary

Ordinary participant interfaces use only task language (todos, submit confirmation, credential fingerprints, proof); HookPlan, sourceId, ABI, calldata, and gas appear only in advanced or debug views — full statement in [Order App vs UVP Client](order-app-vs-uvp-client.md).

## Related pages

- [Order App vs UVP Client](order-app-vs-uvp-client.md)
- [Product DTO and User Surfaces](../product/README.md)
- [UVP Client](uvp-client.md)
- [Chain Services](../services/chain-services.md)
