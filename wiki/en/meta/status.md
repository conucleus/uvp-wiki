---
title: Project Status
type: meta
audience: 全部读者
status: verified
---

# Project Status

This page describes only the current code baseline. For concrete versions, the [Version and Semantic Matrix](../reference/version-matrix.md) and the repository's executable checks are authoritative.

## Current Mainline

| Area | Current capability |
| --- | --- |
| Core / compiler | The shared Rust core (`uvp-core`) defines normative Hook semantics and shared `analyze`; the TS compiler emits deterministic `uvp.hookPlan.v1`, `uvp.onchainHookPlan.v1`, and `uvp.dock.v1` artifacts. |
| Contracts | 5 frozen core contracts: `UVPStateMachine` (linked with `UVPPlanRegistration` and `UVPSignalSubmission`, directly owning metadata verification and stage file storage) plus 2 frozen external module slots (`UVPStagePatchModule`, `UVPIdentityRegistry`); peripheral contracts (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`) compose outside the frozen core. |
| Identity Registry | `UVPIdentityRegistry` owns only the supplier identity boundary (UUID SID minting, permanent 1:1 account binding, `SupplierRegistration` EIP-712/EIP-1271 relayed self-registration, and registrar-gated `pending`/`active`/`suspended`/`revoked` status); compliance disclosures live on peripheral `UVPComplianceAnchor`. |
| Chain Services | Pure-TS, zero-Rust read-only chain indexer rebuilding normalized Postgres projections from contract events and serving `/chain/*` generic reads (including `/chain/suppliers`, `/chain/identity-state`, `/chain/docks*`, `/chain/dock-links/:linkId`) and ops routes, with no business write paths or Store coupling. |
| Store | Standalone sibling repository (`../zhixu-store`) outside `uvp-eth`, maintaining off-chain Zhixu presentation, supplier profiles, search matching, recommendations, contact data, and governance audit records. |
| uvp-client / external apps | `@uvp-eth/uvp-client` provides the browser-safe pure-chain SDK (`/core` including Multicall3 `readOrderAdmissibleSignals`, and `/chain-read`); user-facing Order App and vertical product frontends live in separate application repositories outside `uvp-eth`. |

## Current Boundaries

- Plans are published permissionlessly through `UVPStateMachine` (publisher-signed `commitPlan` + permissionless `finalizePlan`); Plan identity is determined jointly by the publisher and the committed content.
- Orders store only execution references, stage assignments, and stage file hashes — never business plaintext or escrow/custody state.
- Supplier capability, tags, reputation, matching, and recommendations are off-chain Store data.
- `UVPIdentityRegistry` only records each supplier's UUID SID, permanent 1:1 wallet binding, and status; business submission authority comes from Plan capabilities (`capabilitiesRoot`) together with the stage's assigned active supplier account.
- Chain events are replayable; Store names, contact details, search data, and workflow state need independent persistence and backups.
- Vertical business contracts (such as escrow/settlement adapters), product BFFs, and end-user UIs live in external application repositories outside `uvp-eth`.

## Verification Entries

```bash
pnpm check
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
pnpm no-spend:safety
pnpm -r --if-present --workspace-concurrency=1 run test
```

Contract tests run via `pnpm contracts:test` (covering `uvp-contracts`, `uvp-dock`, and `uvp-periphery`). Store and product applications live in separate repositories outside `uvp-eth`.
