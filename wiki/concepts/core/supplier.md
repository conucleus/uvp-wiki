---
title: Supplier
type: explanation
audience: 协议读者
preread: ../README.md
status: verified
---

# Supplier

> 前置阅读：[核心概念](../README.md)
Supplier 是 Store 和凝结核组织的现实或数字能力主体，可以是个人、公司、报关行、物流商、AI 服务或企业系统。

Store 在链下维护 supplier 的显示名称、联系方式、能力标签、适用角色与阶段、私有匹配特征、审核和推荐记录（见 [秩序商店](../store/README.md)）。这些数据表达 Store 自己的经营判断，不是 UVP 合约认证。

`UVPIdentityRegistry` 是唯一链上供应商身份边界：仅记录供应商 capability/account 绑定（UUID SID 铸造、永久 1:1 account 绑定、直连或 EIP-712/EIP-1271 代付自注册 `registerSupplier`/`registerSupplierFor`，以及 registrar 门控的 `pending/active/suspended/revoked` 状态机），不包含 subject 命名空间或 `IdentityBinding`。盲化披露承诺与凭证撤销由独立外围合约 `UVPComplianceAnchor` 承载。身份域与信任分层见 [Trust 域](../trust/domains.md)。两者都不证明能力、信誉、适配性或履约结果。

## 谁使用

凝结核和 Store 组织供应商网络并维护目录资料；供应商自注册 SID，registrar 负责激活、暂停或撤销 SID 状态；订单参与方通过阶段指派使用 supplier 的能力主体。

## 产生什么结果

supplier 资料进入 Store 目录和匹配展示；SID 注册与状态变化产生 `SupplierRegistered` / `SupplierStatusChanged` 事件；合规披露与撤销产生外围 `UVPComplianceAnchor` 事件（`DisclosureRootAnchored`、`DisclosureCommitted`、`AttestationRevoked`）。被指派 SID 的永久 supplier account 成为订单里的 executor 账户并提交 signal。

## 权威来自哪里

目录能力与推荐是 Store 链下判断；提交 Signal 的权利来自 source 阶段当前生效的 assigned supplier account 与 EIP-712 签名（见 [Executor](executor.md)），合约只认 `UVPIdentityRegistry.accountOf(supplierId)`、SID `active` 状态与签名。

| 概念 | 来源 |
| --- | --- |
| 供应商链上注册与状态 | `UVPIdentityRegistry` 的 `SupplierRegistered` / `SupplierStatusChanged`。 |
| 盲化披露与凭证撤销 | 外围 `UVPComplianceAnchor` 的 `DisclosureRootAnchored` / `DisclosureCommitted` / `AttestationRevoked`。 |
| 能力与推荐 | Store metadata 和 Store 自己的模型。 |
| 提交 Signal 的权利 | source 阶段 assigned supplier account（`UVPIdentityRegistry.accountOf`，SID active）与 EIP-712 签名。 |

suspend/revoke 供应商 SID 会立即取消该阶段发信权，但不会回滚已经发生的 Order、签名或链上事实。

Supplier 和 Executor 始终是两个概念：Supplier 是链上 SID 注册与 Store 目录对象；Executor 是某个 Order 动作实际使用的角色词。链上 SID 与 supplier account 永久一对一、不可轮换；一个 supplier 不会对应多个可切换账户，换地址必须注册新 SID 并显式迁移 zhixu/plan。

一条 Zhixu 需要与另一条 Zhixu 协作时，跨秩序桥接由独立外围 `kind: Dock` 文档与 `UVPDockController` 承载：控制器自注册为普通供应商并在目标阶段被指派与 `bindLink` 授权后提交 B 侧信号，协议内核不包含 `supplierType: dock`。详见 [Executor](executor.md) 与 [Zhixu 作为 Executor](../apps/zhixu-as-executor.md)。
