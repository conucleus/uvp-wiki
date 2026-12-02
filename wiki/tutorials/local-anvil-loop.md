---
title: Local Anvil 协议闭环
type: tutorial
audience: 工程贡献者
preread: ../how-to/quick-start.md
status: verified
---

# Local Anvil 协议闭环

> 前置阅读：[快速开始](../how-to/quick-start.md)
这个教程验证最小链上语义闭环：

```text
Zhixu -> HookPlan -> OnchainHookPlan -> commitPlan+finalizePlan / submitSignal(orderId=0)
  -> submitSignal/pokeTimer -> HookReady/HookStatusChanged
  -> hook-core chain replay oracle (replayChainEvents / compareChainEvents)
```

## 前置条件

- 已运行 `pnpm install`。
- Foundry 和 Anvil 可用。
- 每个 bootstrap 入口都需要显式部署私钥：导出 `UVP_ETH_DEPLOYER_PRIVATE_KEY`。本地闭环用一把有余额的本地 Anvil key 即可，但必须显式声明由哪把 key 部署；脚本不内置任何 Anvil 默认私钥，私钥只经环境变量（或 key file）传递，绝不走 argv。

## 只部署合约

在一个终端保持 Anvil 运行：

```bash
anvil --host 127.0.0.1 --port 8545 --chain-id 31337
```

在另一个终端执行：

```bash
pnpm deploy:local
```

该入口只接受 loopback RPC，部署 5 个核心冻结合约（`UVPStateMachine` 及链接库 `UVPPlanRegistration` / `UVPSignalSubmission`，以及 2 个冻结外部模块槽 `UVPStagePatchModule`、`UVPIdentityRegistry`）与独立外围合约（`UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor`），并写入地址清单。

## Happy Path Self Update

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh --self-update
```

脚本会：

1. 启动或连接本地 Anvil。
2. 构建 workspace 和全部合约包（`uvp-contracts`、`uvp-dock`、`uvp-periphery`）。
3. 部署 5 个核心冻结合约——`UVPStateMachine`（链接 `UVPPlanRegistration` 与 `UVPSignalSubmission`）、`UVPStagePatchModule`、`UVPIdentityRegistry`——冻结 2 个外部模块槽，并部署独立外围合约（`UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor`）。
4. 编译 UVP update Zhixu YAML，目标为 `platform.type=blockchain`、
   `platform.provider=eth`、`platform.network=base`。
5. 由 publisher 签名并发布当前 Plan。
6. 由出生阶段 assigned supplier account（须在 `UVPIdentityRegistry` 处于 `active`）签署 `UVPStateMachineSignalSubmission`，以空 `orderId` 创建 Order。
7. 提交链上 Signals。
8. 对 `HookReady`、`HookStatusChanged`、`TimerPoked` 做 replay oracle 校验。
9. `--self-update` 模式部署下一套 `UVPStateMachine` 与冻结模块并登记新部署记录，验证旧 Order 仍绑定原 Plan。

## Failure Branch

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh --failure
```

这个分支驱动 rollback/failure 语义，验证 negative 或失败路径的链事件和 reference
reducer 一致。

## 输出在哪里

常见输出：

- `logs/anvil-bootstrap/<run_id>/summary.json`
- `logs/anvil-bootstrap/<run_id>/events.json`
- `uvp-deploy/deploy/addresses/anvil.local.json`

这些是本地运行证据。不要把私钥或 RPC secret 放入输出，也不要把本地日志当成
协议事实源。

## 成功标准

成功时你应该看到：

- 合约已部署；
- plan published；
- plan/order 已注册；
- signal 已提交；
- hook 事件已发出；
- replay expected 和 observed 一致；
- mismatches 为 0。

如果 replay mismatch，先读 [排障](../how-to/troubleshooting.md) 中的
"链事件重放不一致"。

## 接着跑 Product 本地表面

协议闭环之后，可以接着把面向用户的本地表面跑起来。先启动当前本地链闭环：

```bash
uvp-deploy/qa/scripts/bootstrap-local-anvil.sh
```

它会部署当前合约和冻结模块，编译并发布 Plan，创建 Order，由出生阶段 assigned supplier account 提交场景 Signal，并核对链事件与回放结果。

随后配置 Chain Services 使用生成的地址清单与 Postgres（参见[运行服务和前端](../how-to/run-services-and-apps.md)）：

```bash
cd uvp-chain-services/service
UVP_ADDRESS_MANIFEST=../../uvp-deploy/deploy/addresses/anvil.local.json \
UVP_RPC_URL=http://127.0.0.1:8545 \
CHAIN_SERVICES_MIGRATIONS_AUTO_RUN=true \
./scripts/with-postgres.sh --env CHAIN_SERVICES_DATABASE_URL -- pnpm dev:api
```

面向用户的 Order App 与产品前端位于 `uvp-eth` 之外的独立应用仓，启动时将其链配置指向上述本地 RPC、地址清单中的合约地址以及本地 `chain-services` `/chain/*` 读面即可。

链读服务的 Order、Plan、Dock、Supplier 与身份投影全部来自链上事件；Store 供应商能力与匹配资料仍是链下数据。这条边界的正式表述见[协议边界](../concepts/protocol-boundaries.md)。
