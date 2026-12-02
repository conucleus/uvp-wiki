---
title: Contracts and Registries
type: explanation
audience: 协议读者
status: verified
---

# Contracts and Registries

The on-chain fact layer consists of 5 frozen core contracts (`UVPStateMachine`, linked libraries `UVPPlanRegistration` and `UVPSignalSubmission`, and 2 frozen external module slots `UVPStagePatchModule` and `UVPIdentityRegistry`) plus standalone peripheral contracts (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`). Store and Chain Services may index and interpret these facts, but they cannot rewrite them.

## UVPStateMachine and Core Modules

- The publisher signs to commit a Plan; any relayer broadcasts.
- The publisher's signature commits the five PlanCommit fields: `publisher` / `hooksHash` / `capabilitiesRoot` / `supplierBindingsRoot` / `deadline`; `capabilitiesRoot` folds signal capability, stage selector binding, and `fileWriteTargets`-derived file-writer binding leaves, and `finalizePlan` only finalizes.
- `UVPPlanRegistration` handles `commitPlan`/`finalizePlan`, and `UVPSignalSubmission` handles `submitSignal`; `UVPStateMachine` directly carries plan metadata verification (`capabilitiesRoot`, `verifySignalCapability`, `verifyStageSelectorBinding`, `verifyFileWriterBinding`) and stage file storage (`getStageFile`, `StageFileWritten`).
- Only finalized Plans are allowed to create Orders.
- Submission authority is carried by the source stage's assigned supplier account (plan default -> per-order stage supplier patch); a relayer only broadcasts and never creates business signatures.
- Signal, HookReady, stage supplier patch, and stage file writes all leave replayable events.
- Once configured, the 2 external module slots (`stagePatchModule`, `identityRegistry`) are permanently frozen via `freezeModules()`.

## UVPIdentityRegistry

`UVPIdentityRegistry` is the single on-chain supplier identity boundary wired to `UVPStateMachine`: it records supplier capability/account bindings only (UUID SID minting, permanent 1:1 account binding, direct or EIP-712/EIP-1271 relayed self-registration via `registerSupplier`/`registerSupplierFor`, and registrar-gated `pending/active/suspended/revoked` status transitions). It contains no subject namespace or `IdentityBinding`, does not certify Plans, and does not record capability/reputation. Each StateMachine wires one `UVPIdentityRegistry` module slot.

## Standalone Peripheral Contracts (Outside Core `freezeModules()`)

- `UVPDockController` (`uvp-protocol/contracts/uvp-dock/`): self-registers as a supplier, handles static `kind: Dock` registration, unidirectional `DockLink` binding, and A/B window reconciliation, submitting target-order signals via `UVPStateMachine.submitSignal` as an ordinary assigned supplier account.
- `UVPStageTagAnchor` (`uvp-protocol/contracts/uvp-periphery/`): stores stage-scoped opaque KV tags `(planId, orderId, stageId, key) -> bytes32` with reverse lookup indexes, writable only by the stage's effective supplier account.
- `UVPComplianceAnchor` (`uvp-protocol/contracts/uvp-periphery/`): permissionlessly anchors blinded disclosure batch roots, records direct or gasless EIP-712/EIP-1271 relayed disclosure commitments (`commitDisclosureFor`), and records registrar-scoped attestation revocations with no plaintext on chain.

## Centralization and Decentralization

Centralization lives in off-chain Store review, name display, cataloging, tagging, recommendations, compliance operations, and default deployment-manifest selection. Decentralization shows in: anyone can read and replay events, any relayer can broadcast valid signatures, users can bypass Store with bare wallet addresses, and frozen contracts cannot be silently rewritten by a Store backend. Trust comes from verifiable signatures and immutable records, not from claims that "there is no operator". For the full discussion of this trust boundary, see [Protocol Boundaries](protocol-boundaries.md).
