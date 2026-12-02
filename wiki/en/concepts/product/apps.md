---
title: Store and Order App
type: meta
audience: 产品与前端工程师
preread: README.md
status: verified
---

# Store and Order App

> Prerequisite reading: [Product DTO and User Surfaces](README.md)
Order App and uvp-client consume the same on-chain facts from different runtime positions; `zhixu-registry` records self-descriptions and identity claims only. This page is an index; detailed boundaries live on their own pages.

| Surface | One-line positioning | See |
| --- | --- | --- |
| `zhixu-store` | Standalone sibling repository (`../zhixu-store`) outside `uvp-eth` carrying off-chain catalog, record registration, and operational workflow. | [Module Map](../../reference/module-map.md) |
| Order App | Participant-facing task frontend in external application repositories: to-dos, submission confirmation, evidence fingerprints, on-chain proof, readiness. | [Order App](../apps/order-app.md) |
| `@uvp-eth/uvp-client` | Browser-safe pure-chain client SDK exporting only two entrypoints: `/core` (contract reads/writes, EIP-712, Multicall3 `readOrderAdmissibleSignals`) and `/chain-read` (read-only `/chain/*` HTTP client). | [UVP Client](../apps/uvp-client.md), [Order App vs UVP Client](../apps/order-app-vs-uvp-client.md) |

The shared bottom line: none of these surfaces own order state — the authorized wallet's signature makes the business action. Registry records cannot replace `PlanRegistered`, `SignalSubmitted`, or the Identity Registry, and cannot generate business signatures on behalf of participants.

## Periphery adapters

Funding, guarantee, AI/MCP, and demo executors can live in application repositories. They consume `UVPStateMachine`, `UVPIdentityRegistry` supplier-name resolution, Product DTOs, or uvp-client instead of defining new core order truth.
