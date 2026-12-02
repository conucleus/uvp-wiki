---
title: Run Services and Frontends
type: how-to
audience: 工程贡献者
status: verified
---

# Run Services and Frontends

## chain-services API

`@uvp-eth/chain-services` is a pure-TS, zero-Rust read-only chain indexer and generic read service: it rebuilds normalized relational Postgres projections from contract events and exposes `/chain/*` generic reads (including `/chain/suppliers`, `/chain/identity-state`, `/chain/docks*`, and `/chain/dock-links/:linkId`) plus health/ops routes (`/healthz`, `/readyz`, `/admin/diagnostics`, `/admin/ops/*`). Business write paths (Product BFF, Store Console, submission orchestration) live in external application repositories outside `uvp-eth`.

Postgres is the only storage engine: deployment, local runs, and tests use the same engine, and `CHAIN_SERVICES_DATABASE_URL` (which must be a `postgres://` DSN) is required in every environment — the service refuses to start when it is missing or not a Postgres DSN.

Local run (a disposable docker postgres on a random port; the DSN is injected into `CHAIN_SERVICES_DATABASE_URL` and the container is destroyed on exit):

```bash
cd uvp-chain-services/service
CHAIN_SERVICES_MIGRATIONS_AUTO_RUN=true \
./scripts/with-postgres.sh --env CHAIN_SERVICES_DATABASE_URL -- pnpm dev:api
```

Unit tests: `pnpm test` provisions the docker database automatically through `scripts/with-postgres.sh` before running vitest; when invoking `vitest` directly, export `CHAIN_SERVICES_POSTGRES_TEST_URL` pointing at a reachable Postgres first.

Rebuild projections and record immutable plan artifacts (with Postgres ready):

```bash
pnpm --filter @uvp-eth/chain-services rebuild:indexer
pnpm --filter @uvp-eth/chain-services plan-artifact:record -- \
  --file <plan-artifact.json> --chain-id <n> --plan-id <bytes32>
```

Immutable `plan_artifacts` for capability-vocabulary enrichment can also be recorded through the admin write endpoint `POST /admin/ops/plan-artifacts` (protected by `CHAIN_SERVICES_ADMIN_TOKEN`).

Broadcast and signing belong to external application backends' submission paths or direct wallet signing via `@uvp-eth/uvp-client/core`: the chain process only indexes chain events and serves read-only queries; it holds no private keys and broadcasts no transactions. Every profile connects to a real chain and a real Postgres, and the profile you declare is exactly what runs (background in [Protocol Boundaries](../concepts/protocol-boundaries.md)).

## Store Workbench and Order App

The private Zhixu Store (`../zhixu-store`), Store workbench, Order App, and vertical application backends live in standalone repositories outside the `uvp-eth` monorepo. See each application repository's README for startup and environment configuration; application frontends interact with on-chain contracts and `uvp-chain-services` through `@uvp-eth/uvp-client`.

## UVP Client

`@uvp-eth/uvp-client` is a browser-safe pure-chain client SDK that exposes only two subpath entry points (no CLI, Node-specific wrapper, or product-layer surface):

- `@uvp-eth/uvp-client/core`: pure-chain reads/writes for core and peripheral contracts, EIP-712 typed-data preparation, `readOrderAdmissibleSignals` (batching `UVPStateMachine.signalAdmissionVerdict` over Multicall3), and event-replay helpers;
- `@uvp-eth/uvp-client/chain-read`: typed HTTP client for `uvp-chain-services`' `/chain/*` read-only endpoints.

Verify the client package build and tests:

```bash
pnpm --filter @uvp-eth/uvp-client typecheck
pnpm --filter @uvp-eth/uvp-client test
```

Participant signatures are produced by the host application's connected wallet (EIP-1193 / EIP-712 / EIP-1271) or a controlled signer environment (background in [Protocol Boundaries](../concepts/protocol-boundaries.md)).

If a service fails to start or behaves unexpectedly, start with [Troubleshooting](troubleshooting.md) (common symptoms include empty chain-read results, replay mismatches, and Relayer not broadcasting).
