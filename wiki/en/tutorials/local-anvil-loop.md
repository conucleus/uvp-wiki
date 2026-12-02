---
title: Local Anvil Protocol Loop
type: tutorial
audience: 工程贡献者
preread: ../how-to/quick-start.md
status: verified
---

# Local Anvil Protocol Loop

> Prerequisite reading: [Quick Start](../how-to/quick-start.md)
This tutorial verifies the smallest on-chain semantic loop:

```text
Zhixu -> HookPlan -> OnchainHookPlan -> commitPlan+finalizePlan / submitSignal(orderId=0)
  -> submitSignal/pokeTimer -> HookReady/HookStatusChanged
  -> hook-core chain replay oracle (replayChainEvents / compareChainEvents)
```

## Prerequisites

- `pnpm install` has already been run.
- Foundry and Anvil are available.
- An explicit deployer private key is required on every bootstrap entry — export `UVP_ETH_DEPLOYER_PRIVATE_KEY` (the key travels through the environment or a key file and never through argv; a `--private-key` argument is explicitly rejected). There is no built-in Anvil default key; even locally you declare which key deploys, and a funded local Anvil key is fine.

## Contract-only Deployment

Keep Anvil running in one terminal:

```bash
anvil --host 127.0.0.1 --port 8545 --chain-id 31337
```

Deploy from another terminal:

```bash
pnpm deploy:local
```

This entry accepts loopback RPCs only. It deploys the 5 frozen core contracts (`UVPStateMachine` with linked libraries `UVPPlanRegistration` and `UVPSignalSubmission`, plus the 2 frozen external module slots `UVPStagePatchModule` and `UVPIdentityRegistry`) and standalone peripheral contracts (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`), then writes the address manifest.

## Happy Path Self Update

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh --self-update
```

The script will:

1. Start or connect to local Anvil.
2. Build the workspace and all contract packages (`uvp-contracts`, `uvp-dock`, `uvp-periphery`).
3. Deploy the 5 frozen core contracts — `UVPStateMachine` (linked with `UVPPlanRegistration` and `UVPSignalSubmission`), `UVPStagePatchModule`, and `UVPIdentityRegistry` — freeze the 2 external module slots, and deploy the standalone peripheral contracts (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`).
4. Compile the UVP update Zhixu YAML, targeting `platform.type=blockchain`, `platform.provider=eth`, and `platform.network=base`.
5. Publish the current Plan with the publisher's signature.
6. Sign `UVPStateMachineSignalSubmission` from the birth stage's assigned active supplier account (registered as `active` in `UVPIdentityRegistry`) with empty `orderId` to birth an Order.
7. Submit on-chain Signals.
8. Run replay-oracle checks for `HookReady`, `HookStatusChanged`, and `TimerPoked`.
9. In `--self-update` mode, deploy the next `UVPStateMachine` and frozen modules, record the new deployment entry, and verify that the old Order remains bound to its original Plan.

## Failure Branch

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh --failure
```

This branch drives rollback/failure semantics and verifies that the negative or failure-path chain events match the reference reducer.

## Where Output Goes

Typical output:

- `logs/anvil-bootstrap/<run_id>/summary.json`
- `logs/anvil-bootstrap/<run_id>/events.json`
- `uvp-deploy/deploy/addresses/anvil.local.json`

These are local run evidence. Do not put private keys or RPC secrets into the output, and do not treat local logs as the protocol source of truth.

## Success Criteria

On success, you should see:

- contracts deployed;
- plan published;
- plan/order registered;
- signal submitted;
- hook events emitted;
- replay expected and observed values matching;
- mismatches equal to 0.

If there is a replay mismatch, first read the "Chain event replay mismatch" section in [Troubleshooting](../how-to/troubleshooting.md). A non-zero mismatch count skips deployment activation and exits non-zero; evidence artifacts are still written for inspection.

## Continue With the Product Local Surface

After the protocol loop, you can bring up the user-facing local surfaces. First run the current local chain loop:

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh
```

It deploys the current contracts and frozen modules, compiles and publishes the Plan, creates an Order from the birth stage's assigned supplier account, submits scenario signals, and cross-checks chain events against replay results.

Then configure Chain Services to use the generated address manifest and Postgres (see [Run Services and Frontends](../how-to/run-services-and-apps.md)):

```bash
cd uvp-chain-services/service
UVP_ADDRESS_MANIFEST=../../uvp-deploy/deploy/addresses/anvil.local.json \
UVP_RPC_URL=http://127.0.0.1:8545 \
CHAIN_SERVICES_MIGRATIONS_AUTO_RUN=true \
./scripts/with-postgres.sh --env CHAIN_SERVICES_DATABASE_URL -- pnpm dev:api
```

User-facing Order App and product frontends live in separate application repositories outside `uvp-eth`; point their chain configuration at this local RPC, the contract addresses in the manifest, and the local `chain-services` `/chain/*` read surface.

Chain-read projections for Orders, Plans, Docks, Suppliers, and identity state come entirely from on-chain events; Store supplier capabilities and matching profiles remain off-chain data. These boundaries are formally stated in [Protocol Boundaries](../concepts/protocol-boundaries.md).
