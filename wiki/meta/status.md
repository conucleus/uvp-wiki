---
title: 项目状态
type: meta
audience: 全部读者
status: verified
---

# 项目状态

本页只描述当前代码基线。具体版本以[版本与语义矩阵](../reference/version-matrix.md)及仓库内的可执行校验为准。

## 当前主干

| 区域 | 当前能力 |
| --- | --- |
| Core / compiler | 共享 Rust 核心（`uvp-core`）定义 Hook 规范语义与共享 `analyze`；TS 编译器生成确定性的 `uvp.hookPlan.v1`、`uvp.onchainHookPlan.v1` 与 `uvp.dock.v1`。 |
| Contracts | 5 个核心冻结合约：`UVPStateMachine`（链接 `UVPPlanRegistration` 与 `UVPSignalSubmission` 库，直接承担计划元数据校验与 stage 文件存储）及 2 个冻结外部模块槽（`UVPStagePatchModule`、`UVPIdentityRegistry`）；外围由 `UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor` 独立组合。 |
| Identity Registry | `UVPIdentityRegistry` 只承载供应商身份边界（UUID SID 铸造、永久 1:1 账户绑定、`SupplierRegistration` EIP-712/EIP-1271 代理自注册，以及 registrar 控制的 `pending`/`active`/`suspended`/`revoked` 状态）；合规主体披露由外围 `UVPComplianceAnchor` 承载。 |
| Chain Services | 纯 TS、零 Rust 的只读链索引器，从合约事件重建规范化 Postgres 投影并对外提供 `/chain/*` 通用链读（含 `/chain/suppliers`、`/chain/identity-state`、`/chain/docks*`、`/chain/dock-links/:linkId`）与运维路由，不承载业务写路径或 Store 状态。 |
| Store | 位于 `uvp-eth` 之外的独立姊妹仓（`../zhixu-store`），维护 Zhixu 展示、供应商资料、搜索匹配、推荐、联系与治理审计等链下 Store 数据。 |
| uvp-client / 外部应用 | `@uvp-eth/uvp-client` 提供浏览器安全的纯链 SDK（`/core` 含 Multicall3 `readOrderAdmissibleSignals`，以及 `/chain-read`）；面向用户的 Order App 与垂直产品前端维护在 `uvp-eth` 之外的独立应用仓。 |

## 当前边界

- Plan 由 `UVPStateMachine` 无许可发布（发布者签 `commitPlan` + 任意方 `finalizePlan`），Plan 身份由发布者与提交内容共同确定。
- Order 只保存执行所需的引用、阶段指派与阶段文件哈希，不承载业务明文或资金托管逻辑。
- Supplier 能力、标签、声誉、匹配和推荐属于链下 Store 数据。
- `UVPIdentityRegistry` 只记录供应商 UUID SID 与钱包地址的永久 1:1 绑定及状态；业务提交权由 Plan 能力（`capabilitiesRoot`）与阶段指派的 active supplier 账户共同决定。
- 链上事件可重放；Store 的名称、联系信息、搜索数据和工作流状态需要独立持久化与备份。
- 垂直业务合约（如托管/结算适配器）、产品 BFF 与终端 UI 位于 `uvp-eth` 之外的独立应用仓。

## 验证入口

```bash
pnpm check
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
pnpm no-spend:safety
pnpm -r --if-present --workspace-concurrency=1 run test
```

合约测试通过 `pnpm contracts:test` 运行（覆盖 `uvp-contracts`、`uvp-dock`、`uvp-periphery`）。Store 与产品应用均位于 `uvp-eth` 之外的独立仓。
