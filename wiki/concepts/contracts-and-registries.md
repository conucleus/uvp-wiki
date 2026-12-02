---
title: Contracts 与 Registries
type: explanation
audience: 协议读者
status: verified
---

# Contracts 与 Registries

链上事实层由 5 个冻结核心合约（`UVPStateMachine`、链接库 `UVPPlanRegistration` 与 `UVPSignalSubmission`、以及 2 个冻结外部模块槽 `UVPStagePatchModule` 与 `UVPIdentityRegistry`）和独立外围合约（`UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor`）组成。Store 与 Chain Services 可以索引和解释这些事实，但不能改写它们。

## UVPStateMachine 与核心模块

- publisher 签名提交 Plan，任意 relayer 广播。
- publisher 签名承诺 PlanCommit 五字段：`publisher` / `hooksHash` / `capabilitiesRoot` / `supplierBindingsRoot` / `deadline`；`capabilitiesRoot` 统一折叠 signal capability、stage selector binding 与 `fileWriteTargets` 派生的 file-writer 绑定三类叶，`finalizePlan` 只落定稿。
- `UVPPlanRegistration` 承接 `commitPlan`/`finalizePlan`，`UVPSignalSubmission` 承接 `submitSignal`；`UVPStateMachine` 直接承载 plan 元数据校验（`capabilitiesRoot`、`verifySignalCapability`、`verifyStageSelectorBinding`、`verifyFileWriterBinding`）与阶段文件存储（`getStageFile`、`StageFileWritten`）。
- 只允许 finalized Plan 创建 Order。
- 发信权由 source 阶段 assigned supplier account 承载（计划 default → 订单级 stage supplier patch）；relayer 只广播，不生成业务签名。
- Signal、HookReady、stage supplier patch 与阶段文件写入都留下可重放事件。
- 2 个外部模块槽（`stagePatchModule`、`identityRegistry`）配置完成后由 `freezeModules()` 永久冻结地址。

## UVPIdentityRegistry

`UVPIdentityRegistry` 是配置给 `UVPStateMachine` 的唯一链上供应商身份边界：只记录供应商 capability/account 绑定（UUID SID 铸造、永久 1:1 account 绑定、直连或 EIP-712/EIP-1271 代付自注册 `registerSupplier`/`registerSupplierFor`，以及 registrar 门控的 `pending/active/suspended/revoked` 状态机）。它不包含 subject 命名空间或 `IdentityBinding`，不认证 Plan，也不记录 capability/reputation。每个 StateMachine 接线一个 `UVPIdentityRegistry` 模块槽。

## 独立外围合约（不进入核心 `freezeModules()`）

- `UVPDockController`（`uvp-protocol/contracts/uvp-dock/`）：自注册为供应商，承接静态 `kind: Dock` 注册、单向 `DockLink` 绑定与 A/B 窗口推进，以常规 assigned supplier account 经 `UVPStateMachine.submitSignal` 提交 B 侧信号。
- `UVPStageTagAnchor`（`uvp-protocol/contracts/uvp-periphery/`）：按 `(planId, orderId, stageId, key) -> bytes32` 存储阶段级不透明 KV 标签与反向索引，仅限该阶段当前有效 supplier account 写入。
- `UVPComplianceAnchor`（`uvp-protocol/contracts/uvp-periphery/`）：无许可锚定盲化披露批次根、直连或 gasless EIP-712/EIP-1271 代付披露承诺（`commitDisclosureFor`）与按 registrar 作用域记录凭证撤销，不在链上存明文。

## 中心化与去中心化

中心化存在于链下 Store 的审核、名称展示、目录、标签、推荐、合规运营和默认 deployment 清单选择。去中心化体现在：任何人可读取和重放事件、任何 relayer 可广播有效签名、用户可绕过 Store 直接使用钱包地址、冻结合约不能被 Store 后台静默改写。信任来自可验证签名和不可变记录，而不是声称“没有运营者”。这层信任边界的完整论述见 [协议边界](protocol-boundaries.md)。
