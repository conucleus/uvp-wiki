---
title: Identity Registry: Real-World Identity and On-Chain Addresses
type: explanation
audience: 协议读者
status: verified
---

# Identity Registry: Real-World Identity and On-Chain Addresses

The current Registry is explicitly the **identity-admission domain operated by UVP Store itself**. The code keeps the ability to configure multiple Registry addresses, reserving the interface for future compliance entities in other jurisdictions or independent institutions; for the first phase only one runs, and only the Store's own Registry is presented externally.

`UVPIdentityRegistry` is the single on-chain supplier identity boundary wired to `UVPStateMachine`: it records supplier capability/account bindings only (UUID SID minting, permanent 1:1 `SID <-> account` binding, direct or EIP-712/EIP-1271 relayed self-registration via `registerSupplier`/`registerSupplierFor`, and registrar-gated `pending/active/suspended/revoked` status transitions). It contains no subject namespace or `IdentityBinding`, does not certify Plans, does not claim supplier capability or reputation, and makes no recommendations.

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

## Data Model

| Field | Meaning |
| --- | --- |
| `registryAddress` | The `UVPIdentityRegistry` emitting supplier identity events; different addresses are different identity domains. |
| `supplierId` (SID) | Minted 128-bit UUIDv4 (stored in the low 16 bytes of `bytes32`), permanently bound 1:1 to a wallet account. |
| `account` | The sole permanently bound supplier wallet address (non-rotatable; changing addresses requires registering a new SID). |
| `status` | Registrar-gated state machine: `Pending` (initial self-registration) → `Active` ↔ `Suspended` → `Revoked` (terminal). |

## Suspension, Revocation, and Peripheral Compliance Anchoring

- `suspendSupplier` / `revokeSupplier` immediately makes `isActiveSupplier(supplierId)` false, blocking subsequent submission authority and new assignments for that SID; `Revoked` is terminal and irreversible. Neither rolls back existing Orders, historical signatures, or on-chain facts.
- Offline disclosure commitments and attestation revocations are handled by the standalone peripheral contract `UVPComplianceAnchor` (`anchorDisclosureRoot`, `commitDisclosure`, gasless EIP-712/EIP-1271 `commitDisclosureFor`, and registrar-scoped `revokeAttestation`), storing no plaintext on chain and never participating in `UVPStateMachine` submission-authority checks.

## The Store's Responsibility Boundary

Names, contact details, capability tags, search and recommendation features, matching records, and review processes are all off-chain Store data. They may vary from Store to Store but must not masquerade as UVP protocol facts. `UVPIdentityRegistry` leaves only permanent supplier SID↔account bindings and status transition events. This layering is a protocol invariant; see [Protocol Boundaries](../protocol-boundaries.md).
