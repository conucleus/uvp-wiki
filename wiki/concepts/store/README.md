---
title: 秩序商店（已退役）
type: meta
audience: 协议读者
preread: ../protocol-bindings.md
status: retired
---

# 秩序商店（已退役）

Store/workbench 前端与链下商店服务位于独立姊妹仓 `../zhixu-store`（不在 `uvp-eth` 仓库内）；其中的 `@uvp-eth/zhixu-registry` 仅提供链下数据登记层：

- 只登记 `ZhixuRecord`（planId/planHash、descriptor、schemaHash、version、registeredBy 签名）；不做链上执行身份授权（链上供应商身份归 `UVPIdentityRegistry`，盲化合规锚定归外围 `UVPComplianceAnchor`）。
- permissionless 写入，无 allowlist、审核、推荐、排名、supplier workflow 或 KYC；
- 登记 ≠ 背书；不参与链上订单授权，订单授权仍由 `UVPStateMachine` 与 `UVPIdentityRegistry` 决定。

边界见 [模块地图](../../reference/module-map.md) 与 [协议边界](../protocol-boundaries.md)。
