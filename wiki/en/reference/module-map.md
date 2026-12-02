---
title: Module Map
type: reference
audience: 工程贡献者
status: verified
---

# Module Map

## Repository Boundaries

`uvp-eth` is a single monorepo with only one Git submodule (`uvp-core/`). `zhixu-store` (`../zhixu-store`), `uvp-wiki` (`../uvp-wiki`), and vertical application repositories live outside `uvp-eth` as standalone sibling repositories.

| Repository | Location | Responsibility |
| --- | --- | --- |
| [uvp-core](https://github.com/conucleus/uvp-core) | `uvp-core/` (Git submodule) | Rust canonical semantics core, golden corpus, CLI/FFI/N-API adapters. |
| `uvp-eth` | Monorepo root | Protocol contracts (core + periphery), compiler, hook-core, protocol-bindings, chain-read-contract, service-runtime, chain-services, uvp-client, deploy/qa/ops. |
| [zhixu-store](https://github.com/conucleus/zhixu-store) | Standalone sibling `../zhixu-store` | Off-chain Zhixu Store and registry data layer (independent of `uvp-eth`; does not participate in on-chain execution authority). |
| [uvp-wiki](https://github.com/conucleus/uvp-wiki) | Standalone sibling `../uvp-wiki` | Public static documentation site. |

## Workspace Modules

| Path | Package | Responsibility | Not responsible for |
| --- | --- | --- | --- |
| `uvp-core/crates/uvp-node` | `@conucleus/uvp-core-node` | Versioned Node native artifact of the Rust semantic core | Application API, DB, RPC |
| `uvp-protocol/packages/hook-core` | `@uvp-eth/hook-core` | The only TS core adapter, version assertions, and chain-event replay oracle (`replayChainEvents` / `compareChainEvents`) | Independent semantics, DB, Solidity |
| `uvp-protocol/packages/compiler` | `@uvp-eth/compiler` | Zhixu compiler, OnchainHookPlan, commitPlan/finalizePlan registration parameters | Hook runtime execution |
| `uvp-protocol/packages/protocol-bindings` | `@uvp-eth/protocol-bindings` | Browser-safe ABI, EIP-712, Merkle proofs, calldata builders, canonical JSON / evidence hashing | Private keys, env, watcher, tx submit |
| `uvp-protocol/packages/chain-read-contract` | `@uvp-eth/chain-read-contract` | Single source for neutral `/chain/*` wire DTOs and runtime decoders | Business DTOs, DB/projection internal models |
| `packages/service-runtime` | `@uvp-eth/service-runtime` | Shared Node service primitives (address/hex, display, log redaction, JSON bigint, PG row), outside the protocol layer | Business rules, protocol semantics |
| `uvp-protocol/contracts/uvp-contracts` | Foundry project | 5 frozen core Solidity contracts (`UVPStateMachine`, `UVPPlanRegistration`, `UVPSignalSubmission`, `UVPStagePatchModule`, `UVPIdentityRegistry`), ABI fixtures, contract tests | Backend service code |
| `uvp-protocol/contracts/uvp-dock` | Foundry project | Standalone peripheral `UVPDockController`, ABI fixtures, Foundry tests | Core state-machine storage |
| `uvp-protocol/contracts/uvp-periphery` | Foundry project | Standalone peripheral anchor contracts (`UVPStageTagAnchor`, `UVPComplianceAnchor`), ABI fixtures, Foundry tests | Core state-machine storage, vertical escrow |
| `uvp-chain-services/service` | `@uvp-eth/chain-services` | Pure-TS, zero-Rust on-chain read-only indexer, rebuildable relational Postgres projection, `/chain/*` generic read API (including `/chain/suppliers`, `/chain/identity-state`), and ops endpoints; see [Chain Services](../concepts/services/chain-services.md) | Protocol fact source, business backend, or Store coupling |
| `uvp-client/package` | `@uvp-eth/uvp-client` | Browser-safe pure-chain client SDK: `/core` (including Multicall3 `readOrderAdmissibleSignals`) and `/chain-read` | Node-only entrypoints, privileged backend truth |
| `uvp-deploy/deploy` | `@uvp-eth/deploy` | Release lane: deploy scripts, manifests, compatibility matrix, release records | External deploy repo |
| `uvp-deploy/qa` | `@uvp-eth/deploy-qa` | QA lane: local Anvil harness, chaos driver, wrapper checks | Release records, protocol runtime |
| `uvp-deploy/ops/console-web` | `@uvp-eth/ops-console-web` | Operator console prototype | Protocol runtime |

## Workspace Packages

`pnpm-workspace.yaml` includes:

```text
uvp-core/crates/uvp-node
uvp-protocol/packages/*
packages/service-runtime
uvp-chain-services/service
uvp-client/package
uvp-deploy/deploy
uvp-deploy/qa
uvp-deploy/ops/*
```

## Important Documentation Sources

- `AGENTS.md`: repository boundaries, module map, and acceptance bar.
- `uvp-chain.md`: canonical chain-track protocol implementation spec.
- `uvp-core/docs/zhixu-dsl-grammar.md` and `uvp-core/docs/cross-track-matrix.md`: single-source shared DSL grammar manual and two-track matrix.
- `uvp-deploy/deploy/releases/`: release records.
- Each module's `README.md`: local run commands and boundaries.
