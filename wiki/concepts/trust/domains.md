---
title: Identity Registry：现实身份与链上地址
type: explanation
audience: 协议读者
status: verified
---

# Identity Registry：现实身份与链上地址

当前 Registry 明确是 **UVP Store 自己运营的身份准入域**。代码保留配置多个 Registry 地址的能力，为未来其他国家的合规主体或独立机构预留接口；首期只运行一个，也只对外宣传 Store 自己的 Registry。

`UVPIdentityRegistry` 是配置给 `UVPStateMachine` 的唯一链上供应商身份边界：仅记录供应商 capability/account 绑定（UUID SID 铸造、永久 1:1 `SID <-> account` 绑定、直连或 EIP-712/EIP-1271 代付自注册 `registerSupplier`/`registerSupplierFor`，以及 registrar 门控的 `pending/active/suspended/revoked` 状态机）。它不包含 subject 命名空间或 `IdentityBinding`，不认证 Plan，不声明供应商能力或信誉，也不做推荐。

```solidity
owner() -> address
transferOwnership(address newOwner)
setRegistrar(address registrar, bool allowed)
registerSupplier(address account) -> bytes32 supplierId
registerSupplierFor(address account, uint256 deadline, bytes signature) -> bytes32 supplierId
activateSupplier(bytes32 supplierId)
suspendSupplier(bytes32 supplierId)
revokeSupplier(bytes32 supplierId)
accountOf(bytes32 supplierId) -> address
supplierOf(address account) -> bytes32
statusOf(bytes32 supplierId) -> SupplierStatus
isActiveSupplier(bytes32 supplierId) -> bool
```

## 数据模型

| 字段 | 含义 |
| --- | --- |
| `registryAddress` | 发出供应商身份事件的 `UVPIdentityRegistry`；不同地址是不同身份域。 |
| `supplierId` (SID) | 铸造的 128 位 UUIDv4（存放在 `bytes32` 低 16 字节），与钱包账户永久 1:1 绑定。 |
| `account` | 唯一永久绑定的供应商钱包地址（不可轮换；换地址须注册新 SID）。 |
| `status` | registrar 门控的状态机：`Pending`（自注册初态）→ `Active` ↔ `Suspended` → `Revoked`（终态）。 |

## 暂停、撤销与外围合规锚点

- `suspendSupplier` / `revokeSupplier` 会立即使 `isActiveSupplier(supplierId)` 为假，从而阻止该 SID 的后续发信权与新指派；`Revoked` 为不可逆终态。二者都不会回滚已经发生的 Order、签名或链上事实。
- 线下披露承诺与凭证撤销由独立外围合约 `UVPComplianceAnchor` 承载（`anchorDisclosureRoot`、`commitDisclosure`、gasless EIP-712/EIP-1271 `commitDisclosureFor` 与 registrar 作用域的 `revokeAttestation`），不在链上存放明文，也不参与 `UVPStateMachine` 发信权校验。

## Store 的责任边界

名称、联系方式、能力标签、搜索与推荐特征、匹配记录、审核流程都属于链下 Store 数据，可以因 Store 而异，但不能伪装成 UVP 协议事实。`UVPIdentityRegistry` 只留下供应商 SID↔account 永久绑定与状态迁移事件；这一分层是协议不变量，见 [协议边界](../protocol-boundaries.md)。
