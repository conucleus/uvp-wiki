---
title: Zhixu Store (retired)
type: meta
audience: Protocol readers
preread: ../protocol-bindings.md
status: retired
---

# Zhixu Store (retired)

The Store workbench and off-chain registry live in the standalone sibling repository `../zhixu-store` (outside `uvp-eth`); its `@uvp-eth/zhixu-registry` package provides only an off-chain data registration layer:

- records `ZhixuRecord` (planId/planHash, descriptor, schemaHash, version, registeredBy signature); does not handle on-chain execution identity (supplier identity belongs to `UVPIdentityRegistry`, and blinded compliance anchoring belongs to peripheral `UVPComplianceAnchor`).
- permissionless writes; no allowlist, review, recommendation, ranking, supplier workflow, or KYC;
- registration is not endorsement; it never participates in on-chain order authorization, which stays with `UVPStateMachine` and `UVPIdentityRegistry`.

See the [module map](../../reference/module-map.md) and [protocol boundaries](../protocol-boundaries.md).
