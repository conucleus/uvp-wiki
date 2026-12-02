---
title: State Machine
type: meta
audience: 协议读者
preread: ../lifecycle.md
status: verified
---

# State Machine

> Prerequisite reading: [Plan and Order Lifecycle](../lifecycle.md)
The state machine is UVP's core on-chain execution layer and event source: `UVPStateMachine.sol` receives signals submitted by assigned supplier accounts, finds the affected hooks through the Plan's dependency index, evaluates them with a stack machine, and then emits `HookStatusChanged`, `HookReady`, or timer-related events. The ETH runtime authority is the deployed contract; this group of pages explains its runtime semantics.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `UVPStateMachine` | Core state machine (linked with `UVPPlanRegistration` and `UVPSignalSubmission`): signature-based plan commit/finalize, order birth, signal records and stage file storage, direct `capabilitiesRoot` verification, hook evaluation, `HookReady` and `StageFileWritten` emission, and freezing 2 external module slots (`stagePatchModule`, `identityRegistry`). |
| `UVPStagePatchModule` | One of the 2 frozen external module slots: per-order stage supplier patch (assign / handoff). |
| `UVPIdentityRegistry` | One of the 2 frozen external module slots and the sole on-chain supplier identity boundary: UUID SID minting, permanent 1:1 account binding, and `pending/active/suspended/revoked` status transitions (no subject namespace). |
| Peripheral contracts | `UVPDockController` (cross-order `DockLink` and reconciliation), `UVPStageTagAnchor` (stage KV tags), and `UVPComplianceAnchor` (blinded disclosure commitments and revocations), deployed outside core `freezeModules()`. |
| `@uvp-eth/hook-core` | TS core adapter and chain-event replay oracle (`replayChainEvents` / `compareChainEvents`) used to keep projections aligned with contract semantics. |
| Rebuildable service layer / chain-services replay | Pure-TS, zero-Rust read-only indexer rebuilding `/chain/*` normalized Postgres projections from chain events. |

For contract-level details of core and peripheral contracts, see [Contracts and Registries](../contracts-and-registries.md).

## Pages in This Section

| Subpage | Description |
| --- | --- |
| [Hook Evaluation](evaluation.md) | How compact hook instructions are evaluated, and the dedup and authority checks in `submitSignal()`. |
| [Timers and Status](timers-and-status.md) | Hook status, `dueAt`, `pokeTimer()`, and one-time `HookReady`. |
| [Stage Overlay: Supplier Patch and Stage File Writes](stage-overlay.md) | How stage supplier patches and stage file writes overlay a plan at order level (index page). |
| [Stage Supplier Patch](executor-patch.md) | Order-level supplier selection and handoff. |
| [Stage File Writes](file-patch.md) | Order-level `StageFile{key,payload}` writes, overwrites, events, and replay. |
| [Dock and Binding](docking.md) | How standalone peripheral `UVPDockController` registers static Docks, authorizes unidirectional `DockLink`s, and emits B-side signals through `submitSignal` when A/B windows intersect. |
| [Event Replay](replay.md) | How the reference reducer recomputes state from chain events and validates contract output. |

Quick references: the two-step `commitPlan()` / `finalizePlan()` registration is covered in [Lifecycle](../lifecycle.md) and [On-chain Registration Parameters](../artifacts/solidity-registration.md); the birth entry and assigned-supplier submission authority are covered in [Birth Signals and Order Entries](../core/trigger.md) and [EIP-712 and Relayer](../trust/eip712-relayer.md).
