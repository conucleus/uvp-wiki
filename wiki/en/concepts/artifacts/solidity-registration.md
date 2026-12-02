---
title: On-chain Registration Parameters
type: reference
audience: 工程贡献者
status: verified
---

# On-chain Registration Parameters

`OnchainHookPlanArtifact` (`uvp.onchainHookPlan.v1`) is not yet the final transaction parameter set. The compiler compacts it into structures such as `CompactHook` that form the `commitPlan()` payload; off-chain, signal capability, stage selector binding, and `fileWriteTargets`-derived file-writer binding leaves fold into the single Merkle-tree `capabilitiesRoot`, while supplier default/candidate bindings fold into `supplierBindingsRoot`. The publisher commits both at commit time, and `finalizePlan(bytes32)` only finalizes. Table size is decoupled from registration gas cost, with no entry cap.

The on-chain runtime commitment is `planHash` (domain `uvp.plan.runtime.v8`), whose preimage is the three-tuple `(hooksHash, capabilitiesRoot, supplierBindingsRoot)`. The artifact's derived `triggers[]` read surface enumerates every order-trigger hook's birth fact and does not enter the planHash commitment.

## PlanCommit and Registration Entries

The publisher signs a five-field PlanCommit via EIP-712:

```text
publisher, hooksHash, capabilitiesRoot, supplierBindingsRoot, deadline
```

Any relayer calls `commitPlan` with the signature, the full hooks, and the `StageSupplierBinding[]`; any caller calls `finalizePlan(planId)` to finalize. `commitPlan` (executed by the `UVPPlanRegistration` linked library) recomputes `hooksHash` and `supplierBindingsRoot`, and validates the instruction plan, dynamic markers, and candidate/default bindings. Birth submission authority belongs to the birth stage's currently effective assigned supplier account.

## CompactHook

The on-chain hook keeps only the information needed at runtime:

```solidity
struct CompactHook {
    bytes32 hookId;
    bytes32 stageId;
    bytes32 hookName;
    uint8 flags; // ORDER_TRIGGER_MINT=1, EMIT_READY=4, ADMISSION=8, DYNAMIC_EXECUTOR=32
    Instruction[] instructions;
    bytes32[] dependencyKeys;
}
```

The full flag set is `1 = ORDER_TRIGGER_MINT` (frozen ABI name for birth hooks), `4 = EMIT_READY`, `8 = HOOK_FLAG_ADMISSION`, `32 = HOOK_FLAG_DYNAMIC_EXECUTOR` (no dock-specific flag bit). Human-readable labels, raw expressions, and AST debug information are not written to contract storage; they remain in the artifact and audit materials.

- Each `sendSignals[].trigger: true` birth signal synthesizes one order-trigger hook: a single `SIGNAL` instruction, flags 1 and 4, `orderTriggerKind=trigger`.
- `validWhen` compiles into standalone admission entries (kind `admission`, flag 8) committed through hooksHash.
- A dynamic stage's receive hook carries flag 32, changing neither `orderTriggerKind` nor birth semantics.
- A plan may register several order-trigger hooks; the submission side resolves the birth hook by `(planId, sourceId, signalId)`, and the read surface enumerates birth lines explicitly with `triggers[].hookId` + `triggerStageId`.

## Instructions and Dependency Index

The compact instruction opcodes are `SIGNAL` / `NOT` / `AND` / `OR` / `DELAY`; `DELAY` is re-evaluated on the state machine's explicit `pokeTimer` keeper action. The compiler organizes each hook's dependencies into:

```text
signalKey -> [hookId]
```

When the contract registers the plan, it writes this into `Plan.dependencyIndex`. When a signal is submitted, the contract evaluates only the hooks affected by that `signalKey`. The deduplicated dependency-key count is ≤1024 per plan (over-limit registration reverts `TooManyDependencies`), and a single dependency key may attach at most 16 hooks (`TooManyHooksPerDependencyKey`).

## Selector Binding and File Writer

Selector binding describes whether one stage may patch a target stage:

```text
selectorStageIdentifier -> targetStageIdentifier
```

On chain, `selectorStageId = keccak256(selectorStageIdentifier)` and `targetStageId = keccak256(targetStageIdentifier)`. Selector binding mixes into `capabilitiesRoot`, and stage supplier patches verify membership directly on `UVPStateMachine.verifyStageSelectorBinding` by recomputing the leaf from the fields and carrying a proof.

`stages[].fileWriteTargets` likewise compiles into `UVP_FILE_WRITER_BINDING_V1` leaves (`(writerStageId, targetStageId)`) mixed into `capabilitiesRoot`; cross-stage file writes in `submitSignal` carry `fileWriterProof` verified via `UVPStateMachine.verifyFileWriterBinding` (and inline in `UVPSignalSubmission`), with authority following the writer stage's current assigned supplier account. Leaf formulas and tree rules live in [Canonical Hash](canonical-hashes.md).

## Supplier Route

A supplier route (a stage's static supplier and fileResources) is off-chain routing metadata: the compiler keeps it in the artifact for upper-layer apps and uvp-client scheduling, and routeId/routeHash do not enter the on-chain runtime `planHash`. A dynamic stage has no plan-level supplier route/binding; the selector assigns its supplierId before the first signal.

## ABI Fixture

Public ABI and freeze checks are maintained in the contract packages. The current frozen set is uniformly `0.1` (5 core contracts: `state-machine`, `plan-registration`, `signal-submission`, `stage-patch`, `identity-registry`; 3 peripheral contracts: `dock-controller`, `stage-tag-anchor`, `compliance-anchor`); EIP-712 domain versions follow the compatibility matrix and are all `1` (`productSubmit`, `stageSupplierPatch`, `identityRegistry`, `dockController`, `stageTagAnchor`, `complianceAnchor`). Verification command:

```bash
pnpm verify:protocol-freeze
```

Changes to ABI, bytecode, selectors, event topics, typed-data fields, canonical hashes, or artifact schemas should be captured in release notes and migration decisions. CompactHook, event, selector, and EIP-712 fields are pinned by the state-machine fixture, the module fixtures, and `pnpm verify:protocol-freeze`. A change must update bindings, indexers, executor, and bootstrap together; updating one fixture in isolation is not an accepted migration.

## Related Pages

- [Compiler Input](compiler-input.md)
- [Canonical Hash](canonical-hashes.md)
- [Contracts and Events](../../reference/contracts-and-events.md)
- [Release and Verification](../../how-to/release-checklist.md)
