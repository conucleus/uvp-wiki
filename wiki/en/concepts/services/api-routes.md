---
title: API Routes
type: reference
audience: 工程贡献者
status: verified
---

# API Routes

`src/api/routes/` is the entry point for Chain Services HTTP route modules. Routes are grouped by consumption surface: generic chain reads (orders, plans, Docks, suppliers and identity state), diagnostics, and ops — with zero Store or business coupling. For user-facing route documentation, see [Product API Endpoints](../../reference/product-api-endpoints.md).

## Route Module Ownership

The authoritative source is route registration under `uvp-chain-services/service/src/api/routes.ts`.

| Route module | Ownership |
| --- | --- |
| `chain-read.ts` | `/chain/orders*`, `/chain/dock-links/:linkId`, `/chain/sync-state`, `/chain/snapshot`, and `/chain/plans/:planId/:planHash/admissions` and `/triggers` (live admissible signals are not computed here; clients read `UVPStateMachine.signalAdmissionVerdict` directly via Multicall3). |
| `chain-plans-docks.ts` | `/chain/plans`, `/chain/plans/:planId`, `/chain/docks`, and `/chain/docks/:dkid` generic chain reads. |
| `chain-suppliers.ts` | `/chain/suppliers`, `/chain/suppliers/:sid`, `/chain/suppliers/:sid/track-record`, and `/chain/identity-state` (consolidated `UVPIdentityRegistry` and `UVPComplianceAnchor` on-chain projections). |
| `diagnostics.ts` | `/healthz`, `/readyz`, and `/admin/diagnostics` health / readiness diagnostics. |
| `admin-ops.ts` | `/admin/ops/status`, `/admin/ops/summary`, `POST /admin/ops/projections/rebuild`, and `POST /admin/ops/plan-artifacts` ops routes. |

## Route Shell

| File | Responsibility |
| --- | --- |
| `src/api/server.ts` | HTTP server entry point. |
| `src/api/routes.ts` | Route registration. |
| `src/api/route-context.ts` | Stores, services, and runtime config injection. |
| `src/api/route-module.ts` | Route module interface. |
| `src/api/diagnostics.ts` | Readiness and redacted diagnostics helper. |
| `src/security/admin-auth.ts`, `audit.ts` | Ops admin authentication and audit. |

## Design Rules

- Every route must clearly belong to generic read-only chain projections (`/chain/*`), diagnostics, or ops; never expose business rows, wallet sessions, or Store workflows.
- Business write paths (order drafts/invites/participants, evidence, governance, submission orchestration) belong to external standalone application repositories; this package does not broadcast or create business signatures.
- There are no local E2E fixture-control routes; testnet/production profiles fail closed on missing explicit configuration — see [Storage, Migration, and Runtime Profile](storage-runtime.md) for the full checklist.
- Every public claim must be traceable to an event, hash, signature, or DTO contract.
