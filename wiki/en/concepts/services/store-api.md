---
title: Store Console, Supplier, and Governance API
type: explanation
audience: Store operator 与工程贡献者
status: verified
---

# Store Console, Supplier, and Governance API

The Store APIs are the workbench surfaces used by the nucleus, Store operators, reviewers, and governance admins. They organize Zhixu drafts, supplier profiles, Dock declarations and trial-pairing records, review material, publication workflows, identity requests, and audit trails. They are platform workflow of the application side; protocol facts still come from registry and state-machine events, and identity resolution comes from the Identity Registry projection.

## Ownership

| Surface | Owner |
| --- | --- |
| Store workbench and Supplier directory | Application side (Store BFF and workflow storage) |
| Dock declaration editing and trial-pairing records | Application side; compile validation and artifact identity follow uvp-core `analyzeDock` / `uvp.dock.v1` |
| Governance review and supplier status / compliance anchoring | The application side organizes material and initiates requests; supplier SID and status are expressed by `UVPIdentityRegistry` events, and disclosure commitments by peripheral `UVPComplianceAnchor` events |
| Chain projections and chain reads | chain-services: `src/indexer/`, `src/projection/`, `src/api/routes/chain-read.ts`, `src/api/routes/chain-plans-docks.ts`, `src/api/routes/chain-suppliers.ts` (`/chain/suppliers*`, `/chain/identity-state`) |

## Store Console

Store Console serves the nucleus workbench:

- Zhixu search, catalog, and detail.
- Draft import, compile preview, submit review, request publication.
- Version, runtime, active recommendation, chain publication projection.
- Dock declaration drafts and trial-pairing records for trial-assembling peer Zhixu, adapters, and `signalMap` output faces.
- Audit trail recording platform workflow actions.

These states are platform workflow and material organization. Identity bindings are expressed by `UVPIdentityRegistry` events; capability, recommendation, and matching remain off-chain Store judgments.

## Supplier Directory

The Supplier API organizes materials for the real-world fulfillment network:

- Supplier subject, wallet, display name.
- Capability tags, role/stage availability.
- Contact profile, owner, SLA, operational notes.
- Participation history, open tasks, proof links.
- Review, publication request, revocation request.

Store admins can maintain the platform directory and review materials. Participation rules inside a Zhixu are decided by the nucleus; submission authority is checked by the contract from on-chain assigned-supplier state; the application side only prepares typed data.

## Governance Workflow

The Governance API manages platform review, identity binding register/revoke requests, tx intents, and audit. It can organize material and initiate Registry operations; the recorded result is expressed by `UVPIdentityRegistry` events and projections.

For governance process and permission details, see [Operator Permissions, Governance, and Audit](../store/governance-audit.md); for the trust-domain boundary of identity registration, see [Identity Registry: Real-World Identity and On-Chain Addresses](../trust/domains.md).

```text
Store review material
  -> governance request
  -> Store or external institution/admin action
  -> UVPIdentityRegistry binding event (identity only)
  -> indexer identity projection
```

## Boundaries

- Store review is platform workflow; trust publication is determined by registry events.
- Store tag/search ranking is catalog and operational semantics; fairness judgments rely on nucleus material and Store or external-institution material review.
- Contact/notification success is contact state; fulfillment completion is determined by signal/proof.
- Dock declarations and trial-pairing records are off-chain material; the formal relation is read from peripheral `UVPDockController`'s `DockRegistered`, `DockLinkBound`, and `DockOutputSubmitted`.
- The Store audit trail records platform activity; on-chain proof is displayed separately.
