---
title: Quick Start
type: how-to
audience: 工程贡献者
status: verified
---

# Quick Start

Prerequisites: Node.js 20+, pnpm 9.15.0; Solidity checks additionally need Foundry. The following commands run from the repository root.

```bash
pnpm install
pnpm check
pnpm test
pnpm build
pnpm verify:protocol-freeze
```

These commands cover typecheck/test/build for the TypeScript packages plus drift checks for the current protocol ABI/hash fixtures and EIP-712 domain. They spend no gas and need no private keys; all exit codes being 0 means verification passed.

## Local Contract Checks

Prerequisite: Foundry is installed. Run from the repository root (covers `uvp-contracts`, `uvp-dock`, and `uvp-periphery`):

```bash
pnpm contracts:build
pnpm contracts:test
```

Success criterion: build and test both pass. If the contract ABI, bytecode, event topics, selectors, or the EIP-712 public boundary change, the fixtures must be updated explicitly, and the related adapters, indexers, executors, and deployment scripts must be synced.

## Run the Local Protocol Loop

Prerequisites: Anvil is available and an explicit deployer private key is exported (`UVP_ETH_DEPLOYER_PRIVATE_KEY`; a throwaway local key is fine). The full local loop (deploy contracts, compile Zhixu, register plan/order, submit signals, hook events, and replay verification) is covered in [Local Anvil Protocol Loop](../tutorials/local-anvil-loop.md).

Success criterion: every item in that tutorial's "Success Criteria" section passes, with replay mismatch equal to 0.

## Common Root Scripts

| Command | Purpose |
| --- | --- |
| `pnpm check` | Typecheck all packages. |
| `pnpm test` | Test all packages. |
| `pnpm build` | Build all packages. |
| `pnpm contracts:test` | Run Foundry tests across `uvp-contracts`, `uvp-dock`, and `uvp-periphery`. |
| `pnpm verify:protocol-freeze` | Build the Rust core and contracts, then verify the 5 frozen core ABI/hash fixtures (`UVPStateMachine`, `UVPPlanRegistration`, `UVPSignalSubmission`, `UVPStagePatchModule`, `UVPIdentityRegistry`), the 3 peripheral contracts (`UVPDockController`, `UVPStageTagAnchor`, `UVPComplianceAnchor`, all ABI `0.1`), all 6 EIP-712 domains (all version `1`), and the `uvp-stack.v1.json` compatibility matrix. |
| `pnpm verify:version-truth` | Verify that release records and wiki version pages agree with `uvp-stack.v1.json`. |
| `pnpm no-spend:safety` | Run the deploy package's no-spend checks plus environment-file validation; spends no gas. |

Verification: the corresponding command exits with code 0.

## Where to Read the Implementation

Prerequisite: `pnpm install` completed. For each module's path, responsibility, and boundary see the [Module Map](../reference/module-map.md).
