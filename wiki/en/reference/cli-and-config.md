---
title: CLI and Configuration
type: reference
audience: Engineering contributors
status: verified
---

# CLI and Configuration

## Root Scripts

```bash
pnpm check
pnpm test
pnpm build
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
```

## uvp-client entries

See [UVP Client](../concepts/apps/uvp-client.md) for the full model. `@uvp-eth/uvp-client` is a browser-safe pure-chain client SDK exporting only two entrypoints (there is no `uvp-client/node` or server-only entry):

```ts
import { ... } from '@uvp-eth/uvp-client/core';
import { ... } from '@uvp-eth/uvp-client/chain-read';
```

- `core`: chain target configuration, contract read/write helpers, signal and stage-file build/sign/submit, peripheral contract helpers, and Multicall3 `readOrderAdmissibleSignals` reading on-chain `UVPStateMachine.signalAdmissionVerdict`.
- `chain-read`: browser-safe client and wire DTO decoding for `uvp-chain-services` `/chain/*` generic read endpoints.

## chain-services Storage

See [Chain Services](../concepts/services/chain-services.md) for module boundaries.

```text
CHAIN_SERVICES_DATABASE_URL=postgres://uvp:uvp@127.0.0.1:5432/uvp_chain_services
```

`CHAIN_SERVICES_DATABASE_URL` is required in every environment, including local and test; startup fails and names the missing key. The value must be a `postgres://` (or `postgresql://`) DSN: the `CHAIN_SERVICES_DATABASE_DRIVER` switch is gone, SQLite and in-memory engines are removed, and there is no implicit default.
