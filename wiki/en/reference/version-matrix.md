---
title: Version and Semantics Matrix
type: reference
audience: 工程贡献者
status: verified
---

# Version and Semantics Matrix

All versions converge on one baseline: contract ABI fixtures `0.1`, EIP-712 domain version `1`, and artifact schemas `v1`. The authoritative values live in `uvp-deploy/deploy/compatibility/uvp-stack.v1.json`.

| Boundary | Current version | Meaning |
| --- | --- | --- |
| Rust core package | `0.1.0` | Canonical Hook evaluation core. |
| Zhixu analysis | `uvp.zhixuAnalysis.v1` | uvp-core analyze wire schema. |
| Protocol semantics | `uvp.semantic.v1` | Hook parsing, evaluation, and replay consistency boundary. |
| Cloud AST | `uvp.cloudAst.v1` | Cloud-side compiled AST wire schema. |
| HookPlan artifact | `uvp.hookPlan.v1` | Compiler internal/public artifact; birth lines derive from `sendSignals[].trigger`, and supplier bindings (default/candidate) plus dynamic markers enter the artifact. |
| OnchainHookPlan | `uvp.onchainHookPlan.v1` | EVM compiled artifact schema; `orderTriggerKind` is `none`/`trigger`, `triggers[]` enumerates birth lines, and `supplierBindings`/`supplierBindingsRoot` commit plan supplier bindings. |
| Cloud artifact | `uvp.cloudArtifact.v1` | Cloud-side compiled artifact schema. |
| Dock artifact | `uvp.dock.v1` | Static Dock document/compiled artifact schema (uvp-core analyzeDock; contains A validWhen AST/dependencies/atoms). |
| StateMachine ABI | `0.1` | Core on-chain state machine: signed Plan commit/finalize (five-field PlanCommit: publisher, hooksHash, capabilitiesRoot, supplierBindingsRoot, deadline, plus `StageSupplierBinding[]`), single `submitSignal` entry (order birth, existing-order business signals, and stage file writes; EIP-712 ECDSA/EIP-1271, `msg.sender` only a relayer), direct metadata verification (`capabilitiesRoot`, `verifySignalCapability`, `verifyStageSelectorBinding`, `verifyFileWriterBinding`) and stage file storage (`getStageFile`, `StageFileWritten`), dynamic stages (hook flag 32) with per-order supplierId assignment, assigned-supplier-account submission authority, and 2 frozen external module slots (`stagePatchModule`, `identityRegistry`). Events: `PlanCommitted` carries `supplierBindingsRoot`; `SignalSubmitted` carries `relayer`; `StageSupplierAssigned` carries supplierId/patchNonce; `StageFileWritten` records stage file writes. EIP-712 domain version `1`. |
| Plan registration library ABI | `0.1` | Linked library `UVPPlanRegistration` of `UVPStateMachine`: handles `commitPlan`/`finalizePlan`, validating `StageSupplierBinding[]`, `supplierBindingsRoot`, and `_validateInstructions`/`_registerPlanAdmission` instruction plans. |
| Signal submission library ABI | `0.1` | Linked library `UVPSignalSubmission` of `UVPStateMachine`: handles `submitSignal` (`orderId == 0` order birth, existing-order signal submission, stage file writes, and hook evaluation). |
| Stage patch module ABI | `0.1` | `applyStageSupplierPatch` / `applyStageSupplierPatchFor` (patch EIP-712 domain version `1`); payload is supplierId/previousSupplierId/patchNonce (`previousSupplierId == 0` assign, non-zero handoff, no mode/authorization fields), with candidate membership proved by a kind=1 leaf under `supplierBindingsRoot` and selector bindings verified via `UVPStateMachine.verifyStageSelectorBinding`. |
| IdentityRegistry ABI | `0.1` | The single on-chain supplier identity boundary: supplier capability/account bindings only (UUID SID minting, permanent 1:1 account binding, direct or EIP-712/EIP-1271 relayed self-registration via `registerSupplier`/`registerSupplierFor`, and registrar-gated `pending/active/suspended/revoked` status transitions); contains no subject namespace or `IdentityBinding`. |
| Dock controller ABI | `0.1` | Standalone peripheral `UVPDockController` (outside core `freezeModules()`): registers itself as a supplier, providing `registerDock`, `bindLink`/`bindLinkPair` (unidirectional `DockLink` with EIP-712/EIP-1271 consent), `reconcile`/`reconcileOutput`, and `dockOutputWindow`, submitting target-order signals through `UVPStateMachine.submitSignal` as an ordinary assigned supplier account. |
| Stage tag anchor ABI | `0.1` | Standalone peripheral `UVPStageTagAnchor`: stores opaque `(planId, orderId, stageId, key) -> bytes32` KV tags with reverse lookup indexes, writable only by the stage's effective supplier account (direct or EIP-712/EIP-1271 `setTagsBySig`). |
| Compliance anchor ABI | `0.1` | Standalone peripheral `UVPComplianceAnchor`: permissionlessly anchors blinded disclosure batch roots (`anchorDisclosureRoot`), records direct or gasless EIP-712/EIP-1271 relayed disclosure commitments (`commitDisclosure`/`commitDisclosureFor`), and records registrar-scoped attestation revocations (`revokeAttestation`) with no plaintext on chain. |
| Product submit domain | `1` | `UVPStateMachine` EIP-712 domain covering five-field `UVPStateMachinePlanCommit` and 12-field `UVPStateMachineSignalSubmission` (including `targetStageId`, `filesHash`, `fileWriterProofHash`, `attributionHash`). |
| Stage supplier patch domain | `1` | `UVPStagePatchModule` EIP-712 domain; primary type `UVPStagePatchModuleStageSupplierPatch` (selector and handoff previous-supplier signatures). |
| Identity registry domain | `1` | `UVPIdentityRegistry` EIP-712 domain; primary type `SupplierRegistration` (`account`, `deadline`, used for relayed `registerSupplierFor`). |
| Dock controller domain | `1` | `UVPDockController` EIP-712 domain; primary type `UVPDockControllerBindLink` (used for target-side consent in `bindLink`/`bindLinkPair`). |
| Stage tag anchor domain | `1` | `UVPStageTagAnchor` EIP-712 domain; primary type `UVPStageTagAnchorSetTags` (used for relayed `setTagsBySig`). |
| Compliance anchor domain | `1` | `UVPComplianceAnchor` EIP-712 domain; primary type `DisclosureCommitment` (used for gasless relayed `commitDisclosureFor`). |
| Deployment manifest | `uvp-eth.addresses.v1` | Deployment address manifest schema. |

Semantic boundary: the dependency index is many-to-many with no stage owner, so one fact can be observed by any number of hooks in any stage; evaluation does not depend on stage materialization, and Ready is announced when the stage materializes (materialization flush re-announces Ready-but-unannounced hooks in this stage's hook registration order); `EMIT_READY` is a materialization capability bit, not an evaluation gate, and triggers are evaluated only in the birth transaction.

`uvp-core analyze`'s wire schema is `uvp.zhixuAnalysis.v1`: each stage emits canonical `triggers` (`<stage>.<signal>`) and hook parse results, consumed by the compiler/hook-core; it does not enter on-chain registration parameters. The chain-track TS compiler only consumes that result for lowering/decoration/shell assembly and does not re-validate the definition.

`supplierId: bytes32` is the on-chain supplier identity primary key (the DSL `supplierID` string is an alias for the same UUID; the compiler decodes the standard 36-character lower-case UUID into the low 16 bytes of bytes32 and never hashes it). The only execution-identity source is `UVPIdentityRegistry`, which stores only the permanent 1:1 SID↔account binding plus `pending/active/suspended/revoked` status, with no tier/validity/descriptor fields and no subject namespace or `IdentityBinding`. The plan runtime hash domain is `uvp.plan.runtime.v8`, whose preimage is the three-tuple `(hooksHash, capabilitiesRoot, supplierBindingsRoot)` (a frozen cross-track commitment domain, not a release version; signal capability, stage selector binding, and `fileWriteTargets`-derived file-writer binding leaves are all folded into `capabilitiesRoot`); `planId` derives from `publisher + runtimePlanHash`. Order identity is always the composite key `(planId, orderId)`. `zhixu-registry` is an off-chain data registration layer in a standalone sibling repository and does not participate in on-chain execution authorization. Supplier capability, reputation, names, tags, contact details, search recommendations, and workflow state are stored independently by an off-chain Store. Chain Services projections are rebuildable. For the full boundary see [Protocol Boundaries](../concepts/protocol-boundaries.md).
