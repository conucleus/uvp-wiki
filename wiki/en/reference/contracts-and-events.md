---
title: Contracts and Events
type: reference
audience: 工程贡献者
status: verified
---

# Contracts and Events

Contract sources live in `uvp-protocol/contracts/uvp-contracts/` (core), `uvp-protocol/contracts/uvp-dock/` (peripheral Dock controller), and `uvp-protocol/contracts/uvp-periphery/` (peripheral anchors), with frozen ABI fixtures under each contract directory's `fixtures/`. ABI, event names, EIP-712 domains, and canonical hashes are public interfaces; changes must update fixtures and be reviewed by adapters.

## Contracts and Modules

### Core Contracts (5 Frozen Core Contracts)

| Contract | Responsibility |
| --- | --- |
| `UVPStateMachine` | Core state machine: plan commit/finalize, `submitSignal` birth/signals/stage files, hook evaluation, timers, direct plan metadata verification (`capabilitiesRoot`, `verifySignalCapability`, `verifyStageSelectorBinding`, `verifyFileWriterBinding`) and stage file storage (`getStageFile`, `StageFileWritten`), plus configuration and freezing of 2 external module slots. |
| `UVPPlanRegistration` | Linked library of `UVPStateMachine`: executes `commitPlan` / `finalizePlan` and all plan registration boundary checks, writing main-contract storage via DELEGATECALL. |
| `UVPSignalSubmission` | Linked library of `UVPStateMachine`: executes `submitSignal` (`orderId == 0` order birth, existing-order signal submission, stage file writes, and hook evaluation), writing main-contract storage via DELEGATECALL. |
| `UVPStagePatchModule` | One of the 2 frozen external module slots: per-order stage supplier patch (`applyStageSupplierPatch` / `applyStageSupplierPatchFor`, using `previousSupplierId == 0` for assign and non-zero for handoff), verifying selector bindings via `UVPStateMachine.verifyStageSelectorBinding`. |
| `UVPIdentityRegistry` | One of the 2 frozen external module slots and the single on-chain supplier identity boundary: supplier capability/account bindings only (UUID SID minting, permanent 1:1 account binding, direct or EIP-712/EIP-1271 relayed self-registration via `registerSupplier`/`registerSupplierFor`, and registrar-gated `pending/active/suspended/revoked` status transitions); contains no subject namespace or `IdentityBinding`. |

### Standalone Peripheral Contracts (Outside Core `freezeModules()`)

| Contract | Responsibility |
| --- | --- |
| `UVPDockController` | Standalone peripheral Dock controller (`uvp-protocol/contracts/uvp-dock/`): registers itself as a supplier (`controllerSupplierId`), stores static Dock templates (`registerDock`), manages unidirectional `DockLink` bindings (`bindLink`/`bindLinkPair`), and reconciles source-order windows into target-order signals through `UVPStateMachine.submitSignal` as an ordinary assigned supplier account (`reconcile`/`reconcileOutput`). |
| `UVPStageTagAnchor` | Standalone peripheral stage tag anchor (`uvp-protocol/contracts/uvp-periphery/`): stores opaque `(planId, orderId, stageId, key) -> bytes32` KV tags and reverse indexes, writable only by the stage's effective supplier account (`setTag`/`setTags`/`setTagsBySig`). |
| `UVPComplianceAnchor` | Standalone peripheral compliance anchor (`uvp-protocol/contracts/uvp-periphery/`): permissionlessly anchors blinded disclosure batch roots (`anchorDisclosureRoot`), records direct or gasless EIP-712/EIP-1271 relayed disclosure commitments (`commitDisclosure`/`commitDisclosureFor`), and records registrar-scoped attestation revocations (`revokeAttestation`) with no plaintext on chain. |

## Public Interface

`UVPStateMachine`'s public boundary includes:

- a no-argument constructor;
- external module slot configuration and one-time `freezeModules`: the 2 module slots (`stagePatchModule`, `identityRegistry`) accept only addresses with code, and addresses are permanently fixed after freezing;
- the publisher-signed five-field `PlanCommit` (`publisher`, `hooksHash`, `capabilitiesRoot`, `supplierBindingsRoot`, `deadline`) together with `CompactHook[]` and `StageSupplierBinding[]` submitted through `commitPlan`, which any relayer may forward; `finalizePlan(bytes32)` is permissionless;
- the single birth/signal/stage-file entry `submitSignal(SignalSubmission, signature)`: empty `orderId` + trigger signal births an order; a non-empty `orderId` submits a business signal or a pure file write (`signalId == 0`). The contract generates the order id at runtime (`_newOrderId`) and deduplicates by `(submitter, idempotencyKey)`; submission authority is the source stage's current effective assigned supplier account;
- module-only write-back entry `activateStageSupplierFromModule` (callable only by `stagePatchModule`);
- built-in metadata and file views: `capabilitiesRoot`, `hasCapabilityVocabulary`, `verifySignalCapability`, `verifyStageSelectorBinding`, `verifyFileWriterBinding`, `getStageFile`;
- query and progression entries: `pokeTimer`, `getHookStatus`, `hasSignal`/`getSignal`, `isSignalAdmissionSatisfied`, `signalAdmissionVerdict`, `isStageMaterialized`, `sourceSignalCount`, `lastSignalSubmitter`, `stageSignalState`, `effectiveStageSupplier`/`effectiveStageAccount`/`isEffectiveStageAccount`, `stageSupplierAssignment`, `planRuntimeHash`/`planIdFor`, `DOMAIN_SEPARATOR`;
- event topics, function selectors, ABI hashes, and bytecode hashes.

External module and peripheral contract public boundaries include:

- `UVPStagePatchModule`: `applyStageSupplierPatch` / `applyStageSupplierPatchFor` (candidate stages carry a kind=1 leaf proof under `supplierBindingsRoot`, and selector bindings are verified via `UVPStateMachine.verifyStageSelectorBinding`), `stageSupplierPatchDigest`, `DOMAIN_SEPARATOR`;
- `UVPIdentityRegistry`: `registerSupplier`, `registerSupplierFor`, `supplierRegistrationDigest`, `activateSupplier`, `suspendSupplier`, `revokeSupplier`, `setRegistrar`, `accountOf`, `statusOf`, `isActiveSupplier`, `supplierOf`;
- `UVPDockController`: `registerDock`, `bindLink`, `bindLinkPair`, `reconcile`, `reconcileOutput`, `getDock`, `dockOutputCount`, `getDockOutput`, `getLink`, `getStageLink`, `dockOutputWindow`, `bindLinkDigest`, `DOMAIN_SEPARATOR`;
- `UVPStageTagAnchor`: `setTag`, `setTags`, `setTagsBySig`, `getTag`, `getTags`, `getTagsForOrders`, `orderCountByTag`, `ordersByTag`, `nonceOf`, `stageTagDigest`, `DOMAIN_SEPARATOR`;
- `UVPComplianceAnchor`: `anchorDisclosureRoot`, `commitDisclosure`, `commitDisclosureFor`, `revokeAttestation`, `disclosureRootAnchoredAt`, `disclosureCommittedAt`, `attestationRevokedAt`, `nonces`, `disclosureCommitmentDigest`, `DOMAIN_SEPARATOR`.

## ABI and EIP-712 Domain Versions

The single mechanical reference for versions and frozen ABIs is the compatibility matrix `uvp-deploy/deploy/compatibility/uvp-stack.v1.json`; the authoritative implementation is the contract constants. Signers must build EIP-712 typed data for the deployed contract's domain version.

All frozen ABIs are `0.1`; all EIP-712 domains are `1` (one baseline).

| Boundary | Frozen ABI | EIP-712 domain and primary type |
| --- | --- | --- |
| `UVPStateMachine` / productSubmit | `0.1` | `UVPStateMachine` `1` (`UVPStateMachinePlanCommit` 5 fields, `UVPStateMachineSignalSubmission` 12 fields) |
| `UVPPlanRegistration` | `0.1` | Shared main domain `1` with `UVPStateMachine` |
| `UVPSignalSubmission` | `0.1` | Shared main domain `1` with `UVPStateMachine` |
| `UVPStagePatchModule` | `0.1` | `UVPStagePatchModule` `1` (`UVPStagePatchModuleStageSupplierPatch`) |
| `UVPIdentityRegistry` | `0.1` | `UVPIdentityRegistry` `1` (`SupplierRegistration`) |
| `UVPDockController` | `0.1` | `UVPDockController` `1` (`UVPDockControllerBindLink`) |
| `UVPStageTagAnchor` | `0.1` | `UVPStageTagAnchor` `1` (`UVPStageTagAnchorSetTags`) |
| `UVPComplianceAnchor` | `0.1` | `UVPComplianceAnchor` `1` (`DisclosureCommitment`) |

Order identity is the composite key `(planId, orderId)`: indexers, replay, chain-read DTOs, and adapters address it that way and never treat a bare `orderId` as a global key. Dock is not a birth channel; the only order-creation entry is `submitSignal(orderId=0)`.

## Peripheral Dock Controller and DockLink

- **Architecture boundary**: the `UVPStateMachine` core contains neither `supplierType: dock` nor kernel `dock_link`. `UVPDockController` is deployed outside the frozen core, self-registers as a supplier in `UVPIdentityRegistry` at construction (`controllerSupplierId`), and submits target-order signals as an ordinary assigned supplier account.
- **Registration (permissionless)**: `registerDock(fromPlanId, fromSourceId, toPlanId, toStageId, toSourceId, docHash, outputs[])`; each output carries the B-side signal, A-side window instruction plan (atoms + `SIGNAL` / `NOT` / `AND` / `OR` / `DELAY`), and per-atom/per-output capability proofs verified directly via `UVPStateMachine.verifySignalCapability` (`DockOutputCapabilityNotFound` / `DockAtomCapabilityNotFound`), and the target stage must not be a birth stage (`DockToStageIsBirthStage`).
- **Identity**: `dkid = dockIdFor(...)` (domain `"uvp.dock.id.v1"`); duplicate registration reverts `DockAlreadyRegistered`. Read views `getDock` / `dockOutputCount` / `getDockOutput` query by `dkid`.
- **Binding (`bindLink` / `bindLinkPair`)**: the target stage must first be assigned to `UVPDockController` (`effectiveStageAccount == address(controller)`), and the effective account of a `toConsentStageId` with a selector binding to `toStageId` authorizes a unidirectional `DockLink` directly or via an EIP-712/EIP-1271 signature (`UVPDockControllerBindLink`); `linkId = keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))`, with at most one `DockLink` per target stage slot (`DockStageAlreadyLinked`).
- **Window and emission (`reconcile` / `reconcileOutput`)**: permissionless progression; evaluates the A window at `block.timestamp`, then checks target stage materialization and `UVPStateMachine.signalAdmissionVerdict == Ready`; when ready, calls `UVPStateMachine.submitSignal` with `submitter = address(controller)` first-wins (emitting `DockOutputDeferred` when deferred). The read view `dockOutputWindow(linkId, outputIndex)` returns live `(active, srcSatisfied, srcDueAt, dstAdmissionReady, emitted)`; historical window times are not stored on chain.

## Stage File Map

- Stage file storage lives directly on `UVPStateMachine` (written via the `UVPSignalSubmission` linked library), with read view `UVPStateMachine.getStageFile(planId, orderId, targetStageId, key)`.
- The value is `StageFile{string key; bytes payload}`; key ≤128 bytes, payload ≤4096 bytes, at most 16 entries per call; the same key overwrites, and the engine never parses key/payload. Neither the chain nor static definitions define `fileType` or carry type/storage semantics.
- There is no `add` / `replace` / `remove` state machine, no `baseHash` rolling hash, no `patchHash`, no handle or per-key version; entries are written atomically in one transaction, and each key emits `StageFileWritten`.
- The entry is `submitSignal`'s `files: StageFile[]`; `signalId == 0` is a pure file write — it requires a non-zero `targetStageId`, deduplicates by `(planId, orderId, submitter, idempotencyKey)` (reverting `DuplicateFileWriteKey` on replay), and does not increment business signal counts, evaluate hooks, or run admission.
- Write authority: the target stage's current assigned supplier account, or a writer stage's current assigned supplier account declared in DSL `spec.stages[].fileWriteTargets` (compiled into `UVP_FILE_WRITER_BINDING_V1` leaves under `capabilitiesRoot` and verified via `fileWriterProof`); self is implicit.

## Stable Events

Indexers and replay tooling should treat these event names as public interfaces:

### Core Contract Events

```text
OwnershipTransferred              # UVPStateMachine / UVPIdentityRegistry
StateMachineModuleSet             # UVPStateMachine
StateMachineModulesFrozen         # UVPStateMachine
PlanCommitted                     # UVPStateMachine
PlanFinalized                     # UVPStateMachine
PlanRegistered                    # UVPStateMachine
PlanPublisherRecorded             # UVPStateMachine
OrderRelayerRecorded              # UVPStateMachine
OrderRegistered                   # UVPStateMachine
OrderMaterialized                 # UVPStateMachine
OrderTriggered                    # UVPStateMachine
SignalSubmitted                   # UVPStateMachine
StageFileWritten                  # UVPStateMachine
StageMaterialized                 # UVPStateMachine
StageSupplierAssigned             # UVPStateMachine
HookStatusChanged                 # UVPStateMachine
HookReady                         # UVPStateMachine
TimerPoked                        # UVPStateMachine
StageSupplierPatchApplied         # UVPStagePatchModule
SupplierRegistered                # UVPIdentityRegistry
SupplierRegistrarSet              # UVPIdentityRegistry
SupplierStatusChanged             # UVPIdentityRegistry
```

### Peripheral Contract Events

```text
DockRegistered                    # UVPDockController
DockLinkBound                     # UVPDockController
DockOutputDeferred                # UVPDockController
DockOutputSubmitted               # UVPDockController
DockLinkReconciled                # UVPDockController
StageTagSet                       # UVPStageTagAnchor
DisclosureRootAnchored            # UVPComplianceAnchor
DisclosureCommitted               # UVPComplianceAnchor
AttestationRevoked                # UVPComplianceAnchor
```

Order-scoped events carry the composite `(planId, orderId)` identity; `DockRegistered` carries the full outputs, atoms, and A-window program.

## Self-contained Event Fields

Event parameters alone can rebuild submission authority, per-stage attribution, and peripheral state without view calls:

| Event | Self-contained fields | Use |
| --- | --- | --- |
| `PlanCommitted` | `hooksHash`, `capabilitiesRoot`, `supplierBindingsRoot` | Rebuild the three-tuple plan commitment surface (signal capability, selector binding, and file-writer binding leaves all live inside `capabilitiesRoot`). |
| `SignalSubmitted` | `factStageId`, `submitter`, `relayer` | Fact-owning stage, business submitter, and payer; per-stage attribution and counts are rebuildable. |
| `OrderTriggered` | `triggerStageId`, `triggerHookId`, `sourceId`, `signalId`, `submitter` | Birth fact and line; the order id is generated by `_newOrderId` in the transaction. |
| `StageSupplierAssigned` | `supplierId`, `patchNonce` | First stage→SID assignment/materialization path. |
| `StageSupplierPatchApplied` | `selectorStageId`, `targetStageId`, `selector`, `supplierId`, `previousSupplierId`, `patchNonce` | Full per-order assign/handoff change. |
| `StageFileWritten` | `key`, `payload`, `submitter` | Per-key file map; indexers replay in log order. |
| `DockLinkBound` | `linkId`, `dkid`, `fromOrderId`, `fromPlanId`, `toPlanId`, `toOrderId`, `toStageId`, `toConsentStageId`, `toConsent` | Unidirectional cross-order `DockLink` binding fact. |
| `DockOutputSubmitted` | `linkId`, `outputIndex`, `toOrderId`, `toPlanId`, `toSourceId`, `signalId`, `payloadHash`, `idempotencyKey` | Per-output emission fact and provenance. |
| `StageTagSet` | `planId`, `orderId`, `stageId`, `key`, `value`, `operator` | Stage-scoped opaque KV tag change. |
| `DisclosureCommitted` | `committer`, `blindedReceiptHash`, `committedAt` | Blinded disclosure commitment (direct or gasless `commitDisclosureFor`). |

`HookStatusChanged.previousStatus` and `StageMaterialized.triggerHookId/sourceId/signalId` also enter projections; governance events `OwnershipTransferred` and `StateMachineModulesFrozen` enter the `contractGovernance` projection, so governance state is fully rebuildable.

## Named Error Surface

- **Dock controller**: `DockAlreadyRegistered`, `DockOutputCapabilityNotFound`, `DockAtomCapabilityNotFound`, `DockToStageIsBirthStage`, `DockStageAlreadyLinked`, `DockStageNotAssignedToController`, `DockSelectorBindingNotFound`, `DockConsentAccountMissing`, `DockBindLinkPairMismatch`.
- **Stage file writes**: `StageFilesEmpty`, `StageFilesTooMany`, `StageFileKeyEmpty`, `StageFileKeyTooLong`, `StageFilePayloadTooLarge`, `FileTargetStageUnknown`, `FileWriterUnauthorized`, `DuplicateFileWriteKey`, `ZeroFileTargetStageId`.
- **Stage supplier patch**: `StageSupplierNotCandidate`, `StageSupplierPatchForbiddenOnFixedStage`, `StageSupplierPatchForbiddenOnBirthStage`, `StageSupplierPatchNonceNotIncreasing`, `StageSupplierPatchPreviousSupplierMismatch`, `StageSelectorBindingNotFound`, `UnauthorizedStageSupplierPatchSelector`.
- **Peripheral anchors**: `UVPStageTagAnchor` (`UnauthorizedStageAccount`, `InvalidStageTagNonce`, `ExpiredStageTagSignature`); `UVPComplianceAnchor` (`RootAlreadyAnchored`, `CommitmentAlreadyRecorded`, `AttestationAlreadyRevoked`, `ExpiredDisclosureSignature`, `InvalidDisclosureSignature`).

## Fixture Verification

From the repository root:

```bash
pnpm verify:protocol-freeze
```

Build and test all contract suites:

```bash
pnpm contracts:build
pnpm contracts:test
```

Operational steps are in [Troubleshooting](../how-to/troubleshooting.md).

## Funding Boundary

The current core and peripheral boundary focuses on the state machine, supplier identity registry, peripheral Dock controller, stage tag anchor, and compliance anchor. Funding, escrow custody, settlement, release, refund, disputed payouts, ERC20, or USDC contracts belong to external application-repository adapters; future funding work must have independent authorization, event mapping, tests, and a PRD, and must consume `UVPStateMachine` signals. For the full boundary see [Protocol Boundaries: Peripheral Adapters](../concepts/protocol-boundaries.md#peripheral-adapters).
