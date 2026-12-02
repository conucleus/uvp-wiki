---
title: Product API 端点速查
type: reference
audience: 工程贡献者
status: verified
---

# Product API 端点速查

`@uvp-eth/chain-services` 在本仓承担纯链上只读索引与运维面：把链事件投影成通用链读路由（`/chain/*`，含 `/chain/suppliers` 与 `/chain/identity-state`）与运维门，与 Store 及业务后端零耦合。Product 业务写路径（draft、invite、task action、evidence、submission 编排）与 Store Console 工作台端点由外部独立应用仓 backend 拥有；其 HTTP 路径、表与签名 key 以应用仓 API 契约为准。

> 待确认：外部应用仓 Product / Store 端点名不在 `uvp-eth` 核验范围；引用具体路径前以应用仓契约为准。

## 本仓链读与运维端点

```text
GET  /chain/orders
GET  /chain/orders/:orderId
GET  /chain/orders/:planId/:orderId
GET  /chain/plans
GET  /chain/plans/:planId
GET  /chain/plans/:planId/:planHash/admissions
GET  /chain/plans/:planId/:planHash/triggers
GET  /chain/docks
GET  /chain/docks/:dkid
GET  /chain/dock-links/:linkId
GET  /chain/suppliers
GET  /chain/suppliers/:sid
GET  /chain/suppliers/:sid/track-record
GET  /chain/identity-state
GET  /chain/sync-state
GET  /chain/snapshot
GET  /healthz
GET  /readyz
GET  /admin/diagnostics
GET  /admin/ops/status
GET  /admin/ops/summary
POST /admin/ops/projections/rebuild
POST /admin/ops/plan-artifacts
```

链读语义：

- `/chain/orders`、`/chain/orders/:orderId` 与 `/chain/orders/:planId/:orderId` 按复合 `(planId, orderId)` 作用域返回订单投影；单条读在无投影时返回 404，不退化成空。
- `/chain/plans`、`/chain/plans/:planId` 返回计划投影；`/chain/plans/:planId/:planHash/admissions` 与 `/triggers` 读不可变记录的 `plan_artifacts`（出生线由 `triggers[]` 枚举）。订单级实时适格信号（`admissible-signals`）不在链服务路由中计算，而是由 `@uvp-eth/uvp-client/core` 的 `readOrderAdmissibleSignals` 通过 Multicall3 直接读取链上 `UVPStateMachine.signalAdmissionVerdict`。
- `/chain/docks`、`/chain/docks/:dkid` 与 `/chain/dock-links/:linkId` 返回外围 `UVPDockController` 的静态 Dock 与单向 `DockLink` 投影；A/B 窗口的当前状态可结合链上 `UVPDockController.dockOutputWindow` 视图读取，不持久化窗口历史。
- `/chain/suppliers`、`/chain/suppliers/:sid`、`/chain/suppliers/:sid/track-record` 与 `/chain/identity-state` 返回 `UVPIdentityRegistry` 供应商注册/状态与 `UVPComplianceAnchor` 锚定/撤销的只读链上投影（不含 subject 命名空间或 `IdentityBinding`）。
- `/chain/sync-state`、`/chain/snapshot` 给同步状态与只读快照。
- 运维面：`/healthz`、`/readyz`、`/admin/diagnostics`、`/admin/ops/*`（含 `POST /admin/ops/plan-artifacts` 记录计划产物以补全能力词表）要求运维 admin 凭据。

## Product 业务端点（应用仓 backend 拥有）

```text
GET  /product/zhixus
GET  /product/zhixus/:zhixuId
GET  /product/orders
GET  /product/orders/:orderId
GET  /product/orders/:orderId/timeline
GET  /product/orders/:orderId/proof
GET  /product/tasks
GET  /product/tasks/:taskId
GET  /product/me
GET  /product/me/orders
GET  /product/me/tasks
GET  /product/me/tasks/:taskId
GET  /product/me/activity-feed
```

Plan 发布状态来自 `UVPStateMachine.PlanRegistered` 投影。任务来自 `HookReady`，执行钱包来自 `stage -> supplierId` 指派与 `UVPIdentityRegistry.accountOf(supplierId)`，且 SID 必须 active。角色名称只负责展示。

### 访问口径：timeline/proof 走参与者门，业务档案凭身份与归属

`GET /product/orders/:orderId/timeline` 与 `GET /product/orders/:orderId/proof` 虽是纯链上事实的投影，但事件载荷携带信号提交者钱包、签名细节等参与者数据——与订单详情同口径走参与者门（白皮书 §7：链上事件公开可回放指的是直接读链，不等于链下读端点匿名开放）：要求会话身份（钱包会话，或 local 开发的显式 dev 身份），且只有订单参与者（链上指派钱包、在任执行者、创建者或已接受参与的订单归属）可读；匿名请求返回 401，非参与者与"订单不存在"同响应（404），不泄露存在性。

业务档案端点同样要求会话身份（白皮书 §7.2 业务面最小可见）：`GET /product/submissions/:submissionId`、`GET /product/order-triggers/:triggerId` 要求钱包会话（或 local 开发的显式 dev 身份），会话钱包还须与档案归属比对；邀请预览 `POST /product/invites/:inviteId` 必须携带一次性 invite token（哈希比对，随请求体提交；会话钱包可选，仅用于金额可见范围判定），且响应只含最小字段集——联系方式脱敏、金额仅对创建者/已接受参与者可见。

## Product BFF（草稿、邀请与订单触发）

```text
POST /product/order-drafts
GET  /product/order-drafts/:draftId
PATCH /product/order-drafts/:draftId
POST /product/order-drafts/:draftId/prepare-trigger
POST /product/order-drafts/:draftId/trigger
GET  /product/order-triggers/:triggerId
GET  /product/orders/:draftId/participants
POST /product/orders/:draftId/invites
POST /product/invites/:inviteId
POST /product/invites/:inviteId/accept
POST /product/invites/:inviteId/reject
```

业务档案（order-triggers、邀请预览）按上节口径要求会话身份/invite token；`triggerId` 为不可枚举随机 id。草稿读取与参与者名单限创建者或已接受参与者。BFF 持久化 draft 与 workflow 状态；真正让订单存在的是 `UVPStateMachine` 的出生事件，真正推进任务的是 `SignalSubmitted`、`HookReady` 等链事件。

## Submission 与 Evidence

```text
POST /product/evidence
GET  /product/evidence/:evidenceId
GET  /product/evidence/:evidenceId/proof
POST /product/tasks/:taskId/prepare-submit
POST /product/tasks/:taskId/submit
GET  /product/submissions/:submissionId
```

`prepare-submit` 生成 EIP-712 typed data。`submit` 验证签名并交给 relayer；链上结果以 `SignalSubmitted` 为准。协议侧 signal 写入口是 `submitSignal`（submitter 必须是 assigned supplier account；空 signature 时 `msg.sender == submitter`，非空 signature 时 `msg.sender` 仅作 relayer）。

## Order Overlay（协议面）

stage supplier patch：`UVPStagePatchModule` 的 `StageSupplierPatch` typed data（域 `stageSupplierPatch` 1，以 `previousSupplierId` 区分 assign/handoff）→ `applyStageSupplierPatchFor`；signed 入口携带 `bindingProof` 与 `candidateProof`。

阶段文件写入：随 `submitSignal` 的 `files: StageFile[]` 提交（`signalId == 0` 为纯文件写入），由 `UVPStateMachine`（经 `UVPSignalSubmission` 链接库）直接落账并同 key 覆盖，发 `StageFileWritten`。

产品侧的 typed data 准备与提交编排由应用仓 backend 维护，端点名以应用仓 API 契约为准。

## Store Console

Store Console 同样位于应用仓，按能力（capability）授权：钱包先经 challenge/verify 建立会话，后续请求以会话凭证标识身份；`store.read` 是匿名可用的公开读能力，写操作各自要求对应的 `store.*` 能力（如 `store.draft.review`、`store.version.activate`、`store.supplier.review`、`store.listing.manage`）。

会话与身份：

```text
POST /store/auth/challenge
POST /store/auth/verify
POST /store/auth/logout
GET  /store/auth/session
GET  /store/auth/addresses
POST /store/auth/addresses/revoke
GET  /store/session
```

目录、订单与运营读：

```text
GET  /store/search
GET  /store/audit
GET  /store/runtime/summary
GET  /store/zhixus
GET  /store/zhixus/:zhixuId
GET  /store/zhixus/:zhixuId/orders
GET  /store/orders/:orderId/candidates
GET  /store/orders/:orderId/observation
GET  /store/orders/:orderId/replay
GET  /store/orders/:orderId/audit-summary
GET  /store/closure/dry-run
```

Zhixu 草稿、Product Schema 与版本：

```text
POST /store/zhixu-drafts/import
GET  /store/zhixu-drafts/:draftId
POST /store/zhixu-drafts/:draftId/compile-preview
POST /store/zhixu-drafts/:draftId/submit-review
GET  /store/zhixu-drafts/:draftId/product-schema
PUT  /store/zhixu-drafts/:draftId/product-schema
POST /store/zhixu-drafts/:draftId/product-schema/validate
GET  /store/product-schemas/:planId/:planHash
GET  /store/zhixu-series/:seriesId/versions
POST /store/zhixu-series/:seriesId/versions/:versionId/activate
POST /store/zhixu-series/:seriesId/versions/:versionId/deprecate
```

供应商目录：

```text
GET  /store/suppliers
POST /store/suppliers
GET  /store/suppliers/:supplierId
GET  /store/suppliers/:supplierId/audits
POST /store/suppliers/:supplierId/review
POST /store/suppliers/:supplierId/request-identity-registration
POST /store/suppliers/:supplierId/request-identity-revocation
POST /store/suppliers/:supplierId/notification-profile
POST /store/suppliers/:supplierId/notification-profile/prepare
```

Dock 工作台（Store 链下 workflow）：

Dock 试拼会话、validate 与 draft map 属 Store 链下材料；应用仓维护其端点与存储。链上事实以外围 `UVPDockController` 的 `DockRegistered`、`DockLinkBound`、`DockOutputSubmitted`、`DockOutputDeferred`、`DockLinkReconciled` 与两侧订单事件为准。

Listing 与页面装饰：

```text
POST /store/listings/import
GET  /store/listings
GET  /store/listings/:listingId
GET  /store/listings/:listingId/anchor-verification
POST /store/listings/:listingId/review
POST /store/listings/:listingId/delist
POST /store/listings/:listingId/relist
GET  /store/decoration/:planId
PUT  /store/decoration/:planId
GET  /store/decoration/:planId/versions/:version
POST /store/decoration/:planId/versions/:version/restore
GET  /store/publishers/:publisherId/delegations
POST /store/publishers/delegations
POST /store/publishers/delegations/:delegationId/revoke
```

入驻申请：

```text
POST /store/join-applications
GET  /store/join-applications
GET  /store/join-applications/:applicationId
POST /store/join-applications/:applicationId/review-start
POST /store/join-applications/:applicationId/approve
POST /store/join-applications/:applicationId/reject
POST /store/join-applications/:applicationId/revoke
```

Draft、Dock 试拼会话、listing、装饰、供应商名称、能力标签、匹配资料与审核记录属于 Store 的链下事实。`UVPIdentityRegistry` 投影只提供供应商 UUID SID、永久绑定钱包账户与 `pending/active/suspended/revoked` 状态的公开链上记录。

## Readiness

本仓运维就绪走 `GET /readyz` 与 `GET /admin/diagnostics`；staging readiness 摘要（部署、索引、存储、角色输入与样本参与方钱包）属应用仓/运维面，要求治理 admin 凭据。

## 相关页面

- 链读 DTO 与字段：[Chain Services](../concepts/services/chain-services.md)
- DTO 字段与状态映射：[Product DTO](../concepts/product/dto.md)
- 本地启动 API 与前端：[运行服务和前端](../how-to/run-services-and-apps.md)
- 服务语义与边界：[Product API（概念）](../concepts/services/product-api.md)
- 提交链路（typed data → 签名 → relayer）：[Signal](../concepts/core/signal.md) 与 [EIP-712 与 Relayer](../concepts/trust/eip712-relayer.md)
