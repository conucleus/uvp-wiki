---
title: Supplier Directory, Capability, and Contact
type: reference
audience: Store operator、supplier 接入方
preread: README.md
status: verified
---

# Supplier Directory, Capability, and Contact

> Prerequisite reading: [Zhixu Store](README.md)
The Supplier Directory is the Store's off-chain workbench: it maintains the supplier directory, names, contact details, capability tags, matching features, and fulfillment proof. `UVPIdentityRegistry` holds only permanent 1:1 supplier UUID SID-to-wallet bindings and `pending/active/suspended/revoked` status transitions (blinded compliance disclosures live on peripheral `UVPComplianceAnchor`), and cannot certify capability on the Store's behalf — see [../protocol-boundaries.md](../protocol-boundaries.md).

## Three classes of identity and tag sources

| Tag layer | Maintained by | Meaning | Authority boundary |
| --- | --- | --- | --- |
| Nucleus internal tags | Nucleus / order organizers | A supplier fits a stage, role slot, or resource/evidence type. | Capability judgment belongs to the Nucleus; submission authority arises from the Order's `stage -> supplierId` assignment. |
| Store platform tags | Store operators | Catalog classification, search, industry, risk, operational visibility. | The Store carries its own interpretation and operating responsibility. |
| On-chain supplier registration & compliance anchor | `UVPIdentityRegistry` (self-registration + registrar status gating) and peripheral `UVPComplianceAnchor` | Permanent UUID SID↔account binding, active status, and blinded disclosure/revocation records. | Contains no capability judgment and compliance anchors alone confer no order permissions. |

Supplier "tagging" happens in layers. Store platform tags, Nucleus internal tags, external compliance material, and order authorization are displayed separately.

## Supplier information layers and the Capability Passport

The capability passport shows identity, capability profile, servable stages, and proof first, then contacts and notification settings. This table is both the definition of the supplier information layers and the passport block structure:

| Layer / block | Content | Authority |
| --- | --- | --- |
| Identity | Display name, UUID SID, permanent bound wallet, organization notes, metadata URI; `UVPIdentityRegistry` status and `UVPComplianceAnchor` disclosure/revocation proof rows. | Store metadata + `/chain/suppliers` and `/chain/identity-state` projections. |
| Nucleus fit / usage | Servable Zhixu, stages, role slots, resource/evidence types; which Nuclei organized this supplier into which Zhixu. | Nucleus organization semantics. |
| Capability | Catalog tags such as logistics, customs, inspection, pricing, quality review, document verification; servable stages, supported Product task intents, selector eligibility. | Store metadata + audit. |
| Contact / Operations | Contacts, notification channels, SLAs, available regions and hours, escalation paths, operational notes. | Store metadata; never on-chain plaintext. |
| Participation / Runtime | Recent orders, open tasks, historical proof, failure/timeout history, active supplier assignments. | `UVPStateMachine` / `/chain/suppliers/:sid/track-record` projection. |
| Dock | The peripheral `kind: Dock` declarations it participates in (`dkid`), `signalMap` output faces, trial-pairing records. | Store workflow + peripheral `UVPDockController.DockRegistered` projection. |

## Supplier organization path

```text
Nucleus defines supplier requirements
  -> Store records supplier profile / contact / platform tags
  -> Supplier self-registers a SID directly or via EIP-712/EIP-1271 relay (registerSupplier / registerSupplierFor)
  -> Store verifies materials offline and a registrar activates the SID (activateSupplier)
  -> indexed SupplierRegistered / SupplierStatusChanged
  -> stage supplier patch assigns supplierId after order registration
  -> fulfillment proof feeds back into the supplier passport
```

Each step has a different authority: the Nucleus organizes internal candidates, the Store maintains the platform catalog and audit, and `UVPIdentityRegistry` maintains supplier SID/account/status; whether a signal may be submitted for the current Order is decided by `UVPStateMachine` authorization.

## Store admin display rules

- The Nucleus decides how a supplier enters its internal workflow.
- `UVPIdentityRegistry` only decides the SID, its permanent bound wallet, and its `pending/active/suspended/revoked` status.
- Platform capability tags serve cataloging, search, and matching; the Store owns their interpretation and maintenance.
- Contact or successful notification is operational workflow; business completion looks at on-chain signals/proof ([../protocol-boundaries.md](../protocol-boundaries.md)).
- Supplier profiles serve as capability material; current-order submission rights look at `stage -> supplierId` and the SID active status.

## As a Dock peer

A Zhixu enters cross-order collaboration in either of two roles: as the B side having a non-birth target stage opened as an A-side fact-driven output face by an independent peripheral `kind: Dock` document (the target Zhixu is Dock-unaware with no `supplierType: dock`), or as the A side referenced by `spec.from.zhixu` / `spec.from.source`, providing the fact source. The Store shows the peer Zhixu by definition uid (`zx-<32hex>`), its versioned Plan, the `signalMap` output faces of the related Dock declarations, and on-chain facts: `DockRegistered`, `DockLinkBound`, `DockLinkReconciled`, `DockOutputSubmitted`, and both orders' signals / proof. B-order progress follows its own authorized signals / proof. For the onboarding flow and field details see [Dock Collaboration](../apps/zhixu-as-executor.md).
