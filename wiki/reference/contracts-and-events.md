---
title: 合约与事件
type: reference
audience: 工程贡献者
status: verified
---

# 合约与事件

合约源码位于 `uvp-protocol/contracts/uvp-contracts/`（核心）、`uvp-protocol/contracts/uvp-dock/`（外围 Dock 控制器）与 `uvp-protocol/contracts/uvp-periphery/`（外围锚点），冻结 ABI fixture 在对应合约目录 `fixtures/`。ABI、事件名、EIP-712 域与 canonical hash 都是 public interface；改动必须显式更新 fixture 并审查 adapter。

## 合约与模块

### 核心合约（5 个冻结核心）

| 合约 | 作用 |
| --- | --- |
| `UVPStateMachine` | 核心状态机：plan 提交/定稿、`submitSignal` 出生/信号/阶段文件写入、hook 求值、timer、直接承载 plan 元数据校验（`capabilitiesRoot`、`verifySignalCapability`、`verifyStageSelectorBinding`、`verifyFileWriterBinding`）与阶段文件存储（`getStageFile`、`StageFileWritten`），以及 2 个外部模块槽的配置与冻结。 |
| `UVPPlanRegistration` | `UVPStateMachine` 链接库：承载 `commitPlan` / `finalizePlan` 与全部计划注册边界校验，经 DELEGATECALL 写主合约存储。 |
| `UVPSignalSubmission` | `UVPStateMachine` 链接库：承载 `submitSignal` 执行体（`orderId == 0` 触发订单出生、既有订单信号提交、阶段文件写入与 hook 求值），经 DELEGATECALL 写主合约存储。 |
| `UVPStagePatchModule` | 冻结外部模块槽之一：订单级 stage supplier patch（`applyStageSupplierPatch` / `applyStageSupplierPatchFor`，以 `previousSupplierId == 0` 区分首次指派与非零交接），经 `UVPStateMachine.verifyStageSelectorBinding` 校验 selector 绑定。 |
| `UVPIdentityRegistry` | 冻结外部模块槽之一、唯一链上供应商身份边界：仅记录供应商 capability/account 绑定（UUID SID 铸造、永久 1:1 account 绑定、直连或 EIP-712/EIP-1271 代付自注册 `registerSupplier`/`registerSupplierFor`，以及 registrar 门控的 `pending/active/suspended/revoked` 状态机）；不包含 subject 命名空间或 `IdentityBinding`。 |

### 独立外围合约（不进入核心 `freezeModules()`）

| 合约 | 作用 |
| --- | --- |
| `UVPDockController` | 独立外围 Dock 控制器（`uvp-protocol/contracts/uvp-dock/`）：自注册为供应商（`controllerSupplierId`），存储静态 Dock 模板（`registerDock`），管理单向 `DockLink` 绑定（`bindLink`/`bindLinkPair`），并在源订单窗口与目标适格满足时以常规 assigned supplier account 经 `UVPStateMachine.submitSignal` 提交 B 侧信号（`reconcile`/`reconcileOutput`）。 |
| `UVPStageTagAnchor` | 独立外围阶段标签锚点（`uvp-protocol/contracts/uvp-periphery/`）：按 `(planId, orderId, stageId, key) -> bytes32` 存储不透明 KV 标签与反向索引，仅限该阶段当前有效 supplier account 写入（`setTag`/`setTags`/`setTagsBySig`）。 |
| `UVPComplianceAnchor` | 独立外围合规锚点（`uvp-protocol/contracts/uvp-periphery/`）：无许可锚定盲化披露批次根（`anchorDisclosureRoot`）、直连或 gasless EIP-712/EIP-1271 代付披露承诺（`commitDisclosure`/`commitDisclosureFor`）与按 registrar 作用域记录凭证撤销（`revokeAttestation`），不在链上存明文。 |

## Public Interface

`UVPStateMachine` public boundary 包括：

- 无参 constructor；
- 外部模块槽配置与一次 `freezeModules`：2 个模块槽（`stagePatchModule`、`identityRegistry`）只接受有代码的地址，冻结后地址永久固定；
- publisher 签名的五字段 `PlanCommit`（`publisher`、`hooksHash`、`capabilitiesRoot`、`supplierBindingsRoot`、`deadline`）连同 `CompactHook[]` 与 `StageSupplierBinding[]` 经 `commitPlan` 提交，任意 relayer 可转交；`finalizePlan(bytes32)` 定稿 permissionless；
- 唯一出生/信号/阶段文件写入入口 `submitSignal(SignalSubmission, signature)`：空 `orderId` + trigger 信号建单；非空 `orderId` 提交业务信号或纯文件写入（`signalId == 0`）。订单号由合约 `_newOrderId` 运行期生成，按 `(submitter, idempotencyKey)` 去重；发信权是 source 阶段当前生效的 assigned supplier account；
- module-only 写回入口 `activateStageSupplierFromModule`（仅 `stagePatchModule` 可调用）；
- 内置元数据与文件视图：`capabilitiesRoot`、`hasCapabilityVocabulary`、`verifySignalCapability`、`verifyStageSelectorBinding`、`verifyFileWriterBinding`、`getStageFile`；
- 查询与推进入口：`pokeTimer`、`getHookStatus`、`hasSignal`/`getSignal`、`isSignalAdmissionSatisfied`、`signalAdmissionVerdict`、`isStageMaterialized`、`sourceSignalCount`、`lastSignalSubmitter`、`stageSignalState`、`effectiveStageSupplier`/`effectiveStageAccount`/`isEffectiveStageAccount`、`stageSupplierAssignment`、`planRuntimeHash`/`planIdFor`、`DOMAIN_SEPARATOR`；
- event topics、function selectors、ABI hash、bytecode hash。

外部模块与外围合约 public boundary 包括：

- `UVPStagePatchModule`：`applyStageSupplierPatch` / `applyStageSupplierPatchFor`（候选阶段携带目标 SID 在 `supplierBindingsRoot` 下的 kind=1 叶证明，selector 绑定经 `UVPStateMachine.verifyStageSelectorBinding` 校验）、`stageSupplierPatchDigest`、`DOMAIN_SEPARATOR`；
- `UVPIdentityRegistry`：`registerSupplier`、`registerSupplierFor`、`supplierRegistrationDigest`、`activateSupplier`、`suspendSupplier`、`revokeSupplier`、`setRegistrar`、`accountOf`、`statusOf`、`isActiveSupplier`、`supplierOf`；
- `UVPDockController`：`registerDock`、`bindLink`、`bindLinkPair`、`reconcile`、`reconcileOutput`、`getDock`、`dockOutputCount`、`getDockOutput`、`getLink`、`getStageLink`、`dockOutputWindow`、`bindLinkDigest`、`DOMAIN_SEPARATOR`；
- `UVPStageTagAnchor`：`setTag`、`setTags`、`setTagsBySig`、`getTag`、`getTags`、`getTagsForOrders`、`orderCountByTag`、`ordersByTag`、`nonceOf`、`stageTagDigest`、`DOMAIN_SEPARATOR`；
- `UVPComplianceAnchor`：`anchorDisclosureRoot`、`commitDisclosure`、`commitDisclosureFor`、`revokeAttestation`、`disclosureRootAnchoredAt`、`disclosureCommittedAt`、`attestationRevokedAt`、`nonces`、`disclosureCommitmentDigest`、`DOMAIN_SEPARATOR`。

## ABI 与 EIP-712 域版本

版本与冻结 ABI 的单一机械对照出处是兼容矩阵 `uvp-deploy/deploy/compatibility/uvp-stack.v1.json`；权威实现是合约常量本身。签名方必须按所部署合约的域版本构造 EIP-712 typed data。

全部冻结 ABI 统一 `0.1`、全部 EIP-712 域统一 `1`（单一基线）。

| 边界 | 冻结 ABI | EIP-712 域与 Primary Type |
| --- | --- | --- |
| `UVPStateMachine` / productSubmit | `0.1` | `UVPStateMachine` `1`（`UVPStateMachinePlanCommit` 5 字段、`UVPStateMachineSignalSubmission` 12 字段） |
| `UVPPlanRegistration` | `0.1` | 与 `UVPStateMachine` 共用主域 `1` |
| `UVPSignalSubmission` | `0.1` | 与 `UVPStateMachine` 共用主域 `1` |
| `UVPStagePatchModule` | `0.1` | `UVPStagePatchModule` `1`（`UVPStagePatchModuleStageSupplierPatch`） |
| `UVPIdentityRegistry` | `0.1` | `UVPIdentityRegistry` `1`（`SupplierRegistration`） |
| `UVPDockController` | `0.1` | `UVPDockController` `1`（`UVPDockControllerBindLink`） |
| `UVPStageTagAnchor` | `0.1` | `UVPStageTagAnchor` `1`（`UVPStageTagAnchorSetTags`） |
| `UVPComplianceAnchor` | `0.1` | `UVPComplianceAnchor` `1`（`DisclosureCommitment`） |

订单身份是复合键 `(planId, orderId)`：indexer、replay、链读 DTO 与 adapter 都按复合身份寻址，不把 bare `orderId` 当作全局主键。Dock 不是出生通道；订单创建只有 `submitSignal(orderId=0)` 一条入口。

## 外围 Dock 控制器与 DockLink

- **架构边界**：`UVPStateMachine` 核心不含 `supplierType: dock` 或内核态 `dock_link`。`UVPDockController` 部署在核心外部，构造时在 `UVPIdentityRegistry` 自注册为供应商（`controllerSupplierId`），以常规 assigned supplier account 向目标秩序提交信号。
- **注册（permissionless）**：`registerDock(fromPlanId, fromSourceId, toPlanId, toStageId, toSourceId, docHash, outputs[])`；每个 output 携带 B 侧信号、A 侧窗口指令计划（atoms + `SIGNAL` / `NOT` / `AND` / `OR` / `DELAY`）与逐 atom/逐 output capability proof，合约直接调用 `UVPStateMachine.verifySignalCapability` 校验（`DockOutputCapabilityNotFound` / `DockAtomCapabilityNotFound`），且目标阶段不得是出生阶段（`DockToStageIsBirthStage`）。
- **身份**：`dkid = dockIdFor(...)`（域 `"uvp.dock.id.v1"`）；重复注册 revert `DockAlreadyRegistered`。读面 `getDock` / `dockOutputCount` / `getDockOutput` 按 `dkid` 查询。
- **绑定（`bindLink` / `bindLinkPair`）**：目标阶段须先将执行者指派为 `UVPDockController`（`effectiveStageAccount == address(controller)`），再由与目标阶段存在 selector 绑定的 `toConsentStageId` 有效账户直连或以 EIP-712/EIP-1271 签名（`UVPDockControllerBindLink`）签署单向 `DockLink`；`linkId = keccak256(abi.encode("uvp.dock.link.v1", dkid, fromPlanId, fromOrderId, toPlanId, toOrderId, toStageId))`，每目标阶段槽位至多绑定一条 `DockLink`（`DockStageAlreadyLinked`）。
- **窗口与发射（`reconcile` / `reconcileOutput`）**：permissionless 推进；按 `block.timestamp` 求 A 窗口，再检查目标阶段已物化且 `UVPStateMachine.signalAdmissionVerdict` 为 `Ready`；满足时以 `submitter = address(controller)` 调用 `UVPStateMachine.submitSignal` first-win 发射（未就绪时发 `DockOutputDeferred`）。读面 `dockOutputWindow(linkId, outputIndex)` 返回当前 `(active, srcSatisfied, srcDueAt, dstAdmissionReady, emitted)`，历史窗口时间不上链。

## 阶段文件映射

- 阶段文件状态直接由 `UVPStateMachine` 持有（经 `UVPSignalSubmission` 链接库写入），对外只读视图为 `UVPStateMachine.getStageFile(planId, orderId, targetStageId, key)`。
- 键值是 `StageFile{string key; bytes payload}`；key ≤128 字节、payload ≤4096 字节、单次 ≤16 项；同 key 再写覆盖，引擎不解析 key/payload。链上与静态定义均不定义 `fileType`，也不携带类型/存储语义。
- 没有 `add` / `replace` / `remove` 状态机、没有 `baseHash` 滚动哈希、没有 `patchHash`、没有 handle 或 per-key 版本号；同一事务内逐项原子写入，事件逐 key 发 `StageFileWritten`。
- 入口是 `submitSignal` 的 `files: StageFile[]`；`signalId == 0` 为纯文件写入——需指定非零 `targetStageId` 且按 `(planId, orderId, submitter, idempotencyKey)` 去重（重复 revert `DuplicateFileWriteKey`），不增业务信号计数、不触发 hook、不跑 admission。
- 写权：target 阶段当前 assigned supplier account，或 writer 阶段当前 assigned supplier account（由 DSL `spec.stages[].fileWriteTargets` 编译为 `UVP_FILE_WRITER_BINDING_V1` 叶并折叠进 `capabilitiesRoot`，调用时携 `fileWriterProof` 由合约验证成员证明）；self 隐式。

## Stable Events

Indexer 和 replay tooling 应把这些 event name 当作 public interface：

### 核心合约事件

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

### 外围合约事件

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

订单级事件均携带复合 `(planId, orderId)` 身份；`DockRegistered` 携带完整 outputs、atoms 与 A 窗口程序。

## 事件自包含字段

事件参数自身即可重建发信权、per-stage 归属与外围状态，不依赖 view 调用：

| 事件 | 自包含字段 | 用途 |
| --- | --- | --- |
| `PlanCommitted` | `hooksHash`、`capabilitiesRoot`、`supplierBindingsRoot` | 重建 plan 三元承诺面（signal capability、selector binding 与 file-writer 绑定均在 `capabilitiesRoot` 内）。 |
| `SignalSubmitted` | `factStageId`、`submitter`、`relayer` | 事实归属阶段、业务提交者与代付者；per-stage 归属与计数可重建。 |
| `OrderTriggered` | `triggerStageId`、`triggerHookId`、`sourceId`、`signalId`、`submitter` | 出生事实与出生线；订单号由交易内 `_newOrderId` 生成。 |
| `StageSupplierAssigned` | `supplierId`、`patchNonce` | stage→SID 首次指派/物化路径。 |
| `StageSupplierPatchApplied` | `selectorStageId`、`targetStageId`、`selector`、`supplierId`、`previousSupplierId`、`patchNonce` | 逐单 assign/handoff 的完整变更。 |
| `StageFileWritten` | `key`、`payload`、`submitter` | 逐 key 文件映射，索引器按日志序重放。 |
| `DockLinkBound` | `linkId`、`dkid`、`fromOrderId`、`fromPlanId`、`toPlanId`、`toOrderId`、`toStageId`、`toConsentStageId`、`toConsent` | 单向跨秩序 `DockLink` 绑定事实。 |
| `DockOutputSubmitted` | `linkId`、`outputIndex`、`toOrderId`、`toPlanId`、`toSourceId`、`signalId`、`payloadHash`、`idempotencyKey` | 逐 output 发射事实与 provenance。 |
| `StageTagSet` | `planId`、`orderId`、`stageId`、`key`、`value`、`operator` | 阶段级不透明 KV 标签变更。 |
| `DisclosureCommitted` | `committer`、`blindedReceiptHash`、`committedAt` | 盲化披露承诺（直连或 gasless `commitDisclosureFor`）。 |

`HookStatusChanged.previousStatus`（迁移前态）与 `StageMaterialized.triggerHookId/sourceId/signalId`（阶段物化出生触发）同样进入投影；治理事件 `OwnershipTransferred` 与 `StateMachineModulesFrozen` 进入 `contractGovernance` 投影，治理状态可全量重建。

## 具名错误面

- **Dock 控制器**：`DockAlreadyRegistered`、`DockOutputCapabilityNotFound`、`DockAtomCapabilityNotFound`、`DockToStageIsBirthStage`、`DockStageAlreadyLinked`、`DockStageNotAssignedToController`、`DockSelectorBindingNotFound`、`DockConsentAccountMissing`、`DockBindLinkPairMismatch`。
- **阶段文件写入**：`StageFilesEmpty`、`StageFilesTooMany`、`StageFileKeyEmpty`、`StageFileKeyTooLong`、`StageFilePayloadTooLarge`、`FileTargetStageUnknown`、`FileWriterUnauthorized`、`DuplicateFileWriteKey`、`ZeroFileTargetStageId`。
- **Stage Supplier Patch**：`StageSupplierNotCandidate`、`StageSupplierPatchForbiddenOnFixedStage`、`StageSupplierPatchForbiddenOnBirthStage`、`StageSupplierPatchNonceNotIncreasing`、`StageSupplierPatchPreviousSupplierMismatch`、`StageSelectorBindingNotFound`、`UnauthorizedStageSupplierPatchSelector`。
- **外围锚点**：`UVPStageTagAnchor`（`UnauthorizedStageAccount`、`InvalidStageTagNonce`、`ExpiredStageTagSignature`）；`UVPComplianceAnchor`（`RootAlreadyAnchored`、`CommitmentAlreadyRecorded`、`AttestationAlreadyRevoked`、`ExpiredDisclosureSignature`、`InvalidDisclosureSignature`）。

## Fixture Verification

从仓库根目录：

```bash
pnpm verify:protocol-freeze
```

从各合约目录：

```bash
pnpm contracts:build
pnpm contracts:test
```

操作步骤见 [排障](../how-to/troubleshooting.md)。

## Funding Boundary

当前核心与外围边界聚焦状态机、供应商身份注册表、外围 Dock 控制器、阶段标签锚点与合规锚点。funding、资金托管、custody、settlement、release、refund、争议赔付、ERC20 或 USDC 合约属于独立应用仓 adapter 工作；未来资金相关工作必须有独立的 authorization、event mapping、tests 和 PRD，并消费 `UVPStateMachine` signal。完整边界见 [协议边界：外围适配](../concepts/protocol-boundaries.md#外围适配)。
