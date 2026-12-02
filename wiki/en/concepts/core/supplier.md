---
title: Supplier
type: explanation
audience: 协议读者
preread: ../README.md
status: verified
---

# Supplier

> Prerequisite reading: [Core Concepts](../README.md)
A Supplier is a real-world or digital capability subject organized by Store and nuclei — an individual, company, customs broker, logistics provider, AI service, or enterprise system.

Store maintains the supplier's display name, contacts, capability tags, applicable roles and stages, private matching features, review and recommendation records off-chain (see [Zhixu Store](../store/README.md)). This data expresses Store's own business judgment, not UVP contract certification.

`UVPIdentityRegistry` is the single on-chain supplier identity boundary: it records supplier capability/account bindings only (UUID SID minting, permanent 1:1 account binding, direct or EIP-712/EIP-1271 relayed self-registration via `registerSupplier`/`registerSupplierFor`, and registrar-gated `pending/active/suspended/revoked` status transitions), with no subject namespace or `IdentityBinding`. Blinded disclosure commitments and attestation revocations live on the standalone peripheral contract `UVPComplianceAnchor`. For identity domains and trust layering see [Trust Domains](../trust/domains.md). Neither proves capability, reputation, fit, or fulfillment results.

## Who Uses It

Nuclei and Store organize supplier networks and maintain directory profiles; suppliers self-register SIDs while registrars activate, suspend, or revoke SID status; order participants use a supplier's capability subject through stage assignment.

## What It Produces

Supplier profiles enter the Store catalog and matching display; SID registration and status transitions produce `SupplierRegistered` / `SupplierStatusChanged` events; compliance disclosures and revocations produce peripheral `UVPComplianceAnchor` events (`DisclosureRootAnchored`, `DisclosureCommitted`, `AttestationRevoked`). The permanent supplier account of the assigned SID becomes the executor account in the order and submits signals.

## Where Authority Comes From

Catalog capability and recommendation are Store's off-chain judgments; the right to submit Signals comes from the source stage's currently effective assigned supplier account and the EIP-712 signature (see [Executor](executor.md)); contracts recognize only `UVPIdentityRegistry.accountOf(supplierId)`, the SID's `active` status, and the signature.

| Concept | Source |
| --- | --- |
| On-chain supplier registration and status | `UVPIdentityRegistry`'s `SupplierRegistered` / `SupplierStatusChanged`. |
| Blinded disclosures and attestation revocations | Peripheral `UVPComplianceAnchor`'s `DisclosureRootAnchored` / `DisclosureCommitted` / `AttestationRevoked`. |
| Capability and recommendation | Store metadata and Store's own model. |
| Right to submit signals | The source stage's assigned supplier account (`UVPIdentityRegistry.accountOf`, SID active) and the EIP-712 signature. |

Suspending or revoking a supplier SID immediately cancels that stage's submission authority, without rolling back Orders, signatures, or on-chain facts that already happened.

Supplier and Executor are always two concepts: Supplier is the on-chain SID registration and Store catalog object; Executor is the role word actually used for one Order action. On chain a SID and supplier account are permanently one-to-one and non-rotatable; a supplier never maps to several switchable accounts, and changing addresses requires registering a new SID and explicitly migrating the zhixu/plan.

When one Zhixu collaborates with another, cross-order bridging is carried by a standalone peripheral `kind: Dock` document and `UVPDockController`: the controller self-registers as an ordinary supplier and submits B-side signals once assigned to the target stage and authorized via `bindLink`, with no `supplierType: dock` in the protocol core. See [Executor](executor.md) and [Zhixu as Executor](../apps/zhixu-as-executor.md).
