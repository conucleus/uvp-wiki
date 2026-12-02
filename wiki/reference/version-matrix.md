---
title: 版本与语义矩阵
type: reference
audience: 工程贡献者
status: verified
---

# 版本与语义矩阵

所有版本收敛到单一基线：合约 ABI 夹具 `0.1`、EIP-712 域版本 `1`、产物 schema `v1`。逐项权威值见 `uvp-deploy/deploy/compatibility/uvp-stack.v1.json`。

| 边界 | 当前版本 | 含义 |
| --- | --- | --- |
| Rust core package | `0.1.0` | Hook 规范求值核心。 |
| Zhixu analysis | `uvp.zhixuAnalysis.v1` | uvp-core analyze wire schema。 |
| 协议语义 | `uvp.semantic.v1` | Hook 解析、求值和 replay 一致性边界。 |
| Cloud AST | `uvp.cloudAst.v1` | 云侧编译 AST wire schema。 |
| HookPlan artifact | `uvp.hookPlan.v1` | 编译器内部/公共 artifact；出生线由 `sendSignals[].trigger` 派生，执行者绑定（default/candidate）与 dynamic 标记进产物。 |
| OnchainHookPlan | `uvp.onchainHookPlan.v1` | EVM 编译产物 schema；`orderTriggerKind` 闭集为 `none`/`trigger`，`triggers[]` 枚举出生线，`supplierBindings`/`supplierBindingsRoot` 承诺计划执行者绑定。 |
| Cloud artifact | `uvp.cloudArtifact.v1` | 云侧编译产物 schema。 |
| Dock artifact | `uvp.dock.v1` | 静态 Dock 文档/编译产物 schema（uvp-core analyzeDock 生成，含 A validWhen AST/dependencies/atoms）。 |
| StateMachine ABI | `0.1` | 链上核心状态机：signed Plan commit/finalize（五字段 PlanCommit：publisher、hooksHash、capabilitiesRoot、supplierBindingsRoot、deadline，含 `StageSupplierBinding[]`）、`submitSignal` 单一入口（订单出生、同单业务信号与阶段文件写入，EIP-712 ECDSA/EIP-1271，`msg.sender` 仅 relayer）、直接承载元数据校验（`capabilitiesRoot`、`verifySignalCapability`、`verifyStageSelectorBinding`、`verifyFileWriterBinding`）与阶段文件存储（`getStageFile`、`StageFileWritten`）、dynamic 阶段（hook flag 32）与逐单 supplierId 指派、assigned supplier account 发信权，冻结 2 个外部模块槽（`stagePatchModule`、`identityRegistry`）。事件面：`PlanCommitted` 携 `supplierBindingsRoot`，`SignalSubmitted` 携 `relayer`，`StageSupplierAssigned` 携 supplierId/patchNonce，`StageFileWritten` 记录阶段文件写入。EIP-712 domain version `1`。 |
| Plan registration library ABI | `0.1` | `UVPStateMachine` 链接库 `UVPPlanRegistration`：承载 `commitPlan`/`finalizePlan` 执行体，校验 `StageSupplierBinding[]`、`supplierBindingsRoot` 与 `_validateInstructions`/`_registerPlanAdmission` 指令计划。 |
| Signal submission library ABI | `0.1` | `UVPStateMachine` 链接库 `UVPSignalSubmission`：承载 `submitSignal` 执行体（`orderId == 0` 触发订单出生、既有订单信号提交、阶段文件写入与 hook 求值）。 |
| Stage patch module ABI | `0.1` | `applyStageSupplierPatch` / `applyStageSupplierPatchFor`（patch EIP-712 domain version `1`）；patch 载荷为 supplierId/previousSupplierId/patchNonce（`previousSupplierId == 0` assign、非零 handoff，无 mode/授权字段），候选关系用 `supplierBindingsRoot` 的 kind=1 candidate 叶证明，selector 绑定经 `UVPStateMachine.verifyStageSelectorBinding` 校验。 |
| IdentityRegistry ABI | `0.1` | 唯一链上供应商身份边界：仅承载 supplier capability/account 绑定（UUID SID 铸造、永久 1:1 account 绑定、直连或 EIP-712/EIP-1271 代付自注册 `registerSupplier`/`registerSupplierFor`，以及 registrar 门控的 `pending/active/suspended/revoked` 状态机）；不包含 subject 命名空间或 `IdentityBinding`。 |
| Dock controller ABI | `0.1` | 独立外围控制器 `UVPDockController`（不进入核心 `freezeModules()`）：自注册为供应商，提供 `registerDock`、`bindLink`/`bindLinkPair`（单向 `DockLink` 与 EIP-712/EIP-1271 授权）、`reconcile`/`reconcileOutput` 与 `dockOutputWindow` 视图，以常规 assigned supplier account 经 `UVPStateMachine.submitSignal` 提交 B 侧信号。 |
| Stage tag anchor ABI | `0.1` | 独立外围阶段标签锚点 `UVPStageTagAnchor`：按 `(planId, orderId, stageId, key) -> bytes32` 存储不透明 KV 标签与反向索引，仅限该阶段当前有效 supplier account 写入（直连或 EIP-712/EIP-1271 `setTagsBySig`）。 |
| Compliance anchor ABI | `0.1` | 独立外围合规锚点 `UVPComplianceAnchor`：无许可记录盲化披露批次根（`anchorDisclosureRoot`）、直连或 gasless EIP-712/EIP-1271 代付披露承诺（`commitDisclosure`/`commitDisclosureFor`）及按 registrar 作用域记录凭证撤销（`revokeAttestation`），不在链上存明文。 |
| Product submit domain | `1` | `UVPStateMachine` EIP-712 domain；覆盖五字段 `UVPStateMachinePlanCommit` 与 12 字段 `UVPStateMachineSignalSubmission`（含 `targetStageId`、`filesHash`、`fileWriterProofHash`、`attributionHash`）。 |
| Stage supplier patch domain | `1` | `UVPStagePatchModule` EIP-712 domain；primary type `UVPStagePatchModuleStageSupplierPatch`（selector 与 handoff 前任供应商签名）。 |
| Identity registry domain | `1` | `UVPIdentityRegistry` EIP-712 domain；primary type `SupplierRegistration`（`account`、`deadline`，用于 `registerSupplierFor` 代付自注册）。 |
| Dock controller domain | `1` | `UVPDockController` EIP-712 domain；primary type `UVPDockControllerBindLink`（用于 `bindLink`/`bindLinkPair` 目标侧授权签名）。 |
| Stage tag anchor domain | `1` | `UVPStageTagAnchor` EIP-712 domain；primary type `UVPStageTagAnchorSetTags`（用于 `setTagsBySig` 代付写入）。 |
| Compliance anchor domain | `1` | `UVPComplianceAnchor` EIP-712 domain；primary type `DisclosureCommitment`（用于 `commitDisclosureFor` gasless 代付披露承诺）。 |
| Deployment manifest | `uvp-eth.addresses.v1` | 部署地址清单 schema。 |

语义边界：依赖索引多对多、无阶段 owner，同一事实可被任意数量/阶段的 hook 观察；求值不以阶段物化为前提，Ready 在阶段物化时统一宣告（物化 flush 按本阶段 hook 注册序补发 Ready-but-unannounced hook）；`EMIT_READY` 是可物化能力位、不是求值门，trigger 只在出生交易求值。

`uvp-core analyze` 的 wire schema 为 `uvp.zhixuAnalysis.v1`：每个 stage 输出规范化 `triggers`（`<stage>.<signal>`）与 hook 解析结果，由 compiler/hook-core 消费；它不进入链上注册参数。链轨 TS 编译器只消费该结果做 lowering/装饰/壳层总装，不重复校验定义。

`supplierId: bytes32` 是供应商链上身份主键（定义面 `supplierID` 字符串是同一 UUID 的别名，编译期按标准 36 字符小写 UUID 解码到 bytes32 低位，不做 hash）；执行身份唯一来源是 `UVPIdentityRegistry`，只存供应商 SID↔account 永久 1:1 绑定与 `pending/active/suspended/revoked` 状态，无 tier/validity/descriptor 字段，亦无 subject 命名空间或 `IdentityBinding`。plan runtime hash 域为 `uvp.plan.runtime.v8`，preimage 为三元 `(hooksHash, capabilitiesRoot, supplierBindingsRoot)`（跨轨冻结承诺域，不是发布版本；signal capability、stage selector binding 与 `fileWriteTargets` 派生的 file-writer 绑定三类叶共同折叠进 `capabilitiesRoot`）；planId 由 `publisher + runtimePlanHash` 导出。订单身份始终是复合键 `(planId, orderId)`。`zhixu-registry` 是独立姊妹仓的链下数据登记层，不参与链上执行授权。Supplier capability、reputation、名称、标签、联系信息、搜索推荐和 workflow 状态由链下 Store 独立保存。Chain Services 的链上投影可重建。完整边界见 [协议边界](../concepts/protocol-boundaries.md)。
