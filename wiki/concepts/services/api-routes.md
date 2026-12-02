---
title: API Routes
type: reference
audience: 工程贡献者
status: verified
---

# API Routes

`src/api/routes/` 是 Chain Services 的 HTTP route module 入口。路由按消费面分组：通用链读（订单/计划/Dock/供应商与身份状态）、诊断与运维（与 Store 及业务后端零耦合）。面向用户的路由文档见 [Product API 端点速查](../../reference/product-api-endpoints.md)。

## Route module 归属

以下清单以 `uvp-chain-services/service/src/api/routes.ts` 的路由注册为准。

| Route module | 归属 |
| --- | --- |
| `chain-read.ts` | `/chain/orders*`、`/chain/dock-links/:linkId`、`/chain/sync-state`、`/chain/snapshot`，以及 `/chain/plans/:planId/:planHash/admissions`、`/triggers` 读面（实时适格信号不在链服务计算，由客户端经 Multicall3 读取 `UVPStateMachine.signalAdmissionVerdict`）。 |
| `chain-plans-docks.ts` | `/chain/plans`、`/chain/plans/:planId`、`/chain/docks`、`/chain/docks/:dkid` 通用链读。 |
| `chain-suppliers.ts` | `/chain/suppliers`、`/chain/suppliers/:sid`、`/chain/suppliers/:sid/track-record` 与 `/chain/identity-state`（`UVPIdentityRegistry` 与 `UVPComplianceAnchor` 综合链上投影）。 |
| `diagnostics.ts` | `/healthz`、`/readyz`、`/admin/diagnostics` 健康与就绪诊断。 |
| `admin-ops.ts` | `/admin/ops/status`、`/admin/ops/summary`、`POST /admin/ops/projections/rebuild`、`POST /admin/ops/plan-artifacts` 运维路由。 |

## Route shell

| 文件 | 职责 |
| --- | --- |
| `src/api/server.ts` | HTTP server entrypoint。 |
| `src/api/routes.ts` | route registration。 |
| `src/api/route-context.ts` | stores、services 与 runtime config 注入。 |
| `src/api/route-module.ts` | route module interface。 |
| `src/api/diagnostics.ts` | readiness 和 redacted diagnostics helper。 |
| `src/security/admin-auth.ts`、`audit.ts` | ops admin 鉴权与 audit。 |

## 设计规则

- 新 route 必须属于通用只读链投影（`/chain/*`）、诊断或运维面；不引入业务行、钱包会话或 Store 工作流。
- 业务写路径（order 草稿/邀请/参与者、证据、治理、提交编排）由外部独立应用仓承担；本包不广播、不生成业务签名。
- 不存在 local E2E fixture-control route；testnet/production profile 对缺失显式配置 fail-closed，完整清单见 [Storage、Migration 与 Runtime Profile](storage-runtime.md)。
- 所有 public claim 都要能追溯到 event、hash、signature 或 DTO contract。
