---
title: Day-to-Day Development
type: how-to
audience: 工程贡献者
preread: quick-start.md
status: verified
---

# Day-to-Day Development

> Prerequisite reading: [Quick Start](quick-start.md)
## Workspace Commands

Run from the repository root:

```bash
pnpm check
pnpm test
pnpm build
```

Protocol fixtures and version truth:

```bash
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
```

## Package Commands

| Package | Common command |
| --- | --- |
| `@uvp-eth/hook-core` | `pnpm --filter @uvp-eth/hook-core test` |
| `@uvp-eth/compiler` | `pnpm --filter @uvp-eth/compiler test` |
| `@uvp-eth/protocol-bindings` | `pnpm --filter @uvp-eth/protocol-bindings test` |
| `@uvp-eth/chain-read-contract` | `pnpm --filter @uvp-eth/chain-read-contract test` |
| `@uvp-eth/service-runtime` | `pnpm --filter @uvp-eth/service-runtime test` |
| `@uvp-eth/chain-services` | `pnpm --filter @uvp-eth/chain-services check` |
| `@uvp-eth/uvp-client` | `pnpm --filter @uvp-eth/uvp-client test` |
| `@uvp-eth/deploy` | `pnpm --filter @uvp-eth/deploy test` |

## Contract Development

```bash
pnpm contracts:build
pnpm contracts:test
```

You can also run `forge fmt` / `forge test` inside any single contract package (`uvp-contracts`, `uvp-dock`, or `uvp-periphery`).

## Fixed Flow After Changing a Public Interface

After changing a public interface (ABI, event topic, EIP-712 domain, canonical hash, DTO schema, etc.), you must:

1. Update or regenerate the fixture per the "ABI Fixture Drift" section in [Troubleshooting](troubleshooting.md).
2. Run `pnpm verify:protocol-freeze` and `pnpm verify:version-truth`.
3. Check the chain-services indexer, uvp-client, protocol-bindings, and deploy scripts.
4. Explain the drift in a release note or PRD trace.

For the full interface map and owners, see [Public Interfaces](../reference/public-interfaces.md).

## Where to Put New Features

Which module a new feature belongs to, and what each module is and is not responsible for, see the [Module Map](../reference/module-map.md). Judgment rule: protocol semantics go into `uvp-protocol` packages and contracts; rebuildable chain indexing and `/chain/*` reads go into `uvp-chain-services`; browser-safe pure-chain SDK code goes into `uvp-client`; deploy/qa/ops go into `uvp-deploy`; Store (`../zhixu-store`), Order App, vertical contracts (such as escrow/settlement), and product frontends stay in standalone repositories outside `uvp-eth`.

Cross-module changes must sync each module's existing AGENTS.md (not every module has one), plus the relevant interface docs.
