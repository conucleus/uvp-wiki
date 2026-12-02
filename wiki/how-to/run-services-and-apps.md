---
title: 运行服务和前端
type: how-to
audience: 工程贡献者
status: verified
---

# 运行服务和前端

## chain-services API

`@uvp-eth/chain-services` 是纯 TS、零 Rust 的只读链索引器与通用链读服务：负责从合约事件重建规范化关系型 Postgres 投影、暴露 `/chain/*` 通用链读（含 `/chain/suppliers`、`/chain/identity-state`、`/chain/docks*`、`/chain/dock-links/:linkId`）以及健康/运维路由（`/healthz`、`/readyz`、`/admin/diagnostics`、`/admin/ops/*`）。业务写路径（Product BFF、Store Console、submission 编排）由独立应用仓维护，`uvp-eth` 不耦合具体业务后端。

存储引擎只有 Postgres：部署、本地与测试跑同一个引擎，`CHAIN_SERVICES_DATABASE_URL`（必须是 `postgres://` DSN）全环境必填——缺失或不是 Postgres DSN 时服务拒绝启动。

本地运行（一次性 docker postgres，随机端口，DSN 注入 `CHAIN_SERVICES_DATABASE_URL` 后运行命令，退出即销毁容器）：

```bash
cd uvp-chain-services/service
CHAIN_SERVICES_MIGRATIONS_AUTO_RUN=true \
./scripts/with-postgres.sh --env CHAIN_SERVICES_DATABASE_URL -- pnpm dev:api
```

单元测试：`pnpm test` 自动经 `scripts/with-postgres.sh` 起 docker 库再跑 vitest；直接运行 `vitest` 时必须自带 `CHAIN_SERVICES_POSTGRES_TEST_URL` 指向可达的 Postgres。

重建索引与记录不可变计划产物（Postgres 就绪后）：

```bash
pnpm --filter @uvp-eth/chain-services rebuild:indexer
pnpm --filter @uvp-eth/chain-services plan-artifact:record -- \
  --file <plan-artifact.json> --chain-id <n> --plan-id <bytes32>
```

也可以通过管理写入口 `POST /admin/ops/plan-artifacts`（受 `CHAIN_SERVICES_ADMIN_TOKEN` 保护）写入不可变 `plan_artifacts` 用于能力词表补全。

广播与签名归外部应用后端的提交链路或前端经 `@uvp-eth/uvp-client/core` 发起的钱包直签：chain 进程只索引链事件、对外提供只读查询，不持私钥、不广播交易。所有 profile 都连接真实链与真实 Postgres，声明哪个 profile 就运行哪个 profile（背景见[协议边界](../concepts/protocol-boundaries.md)）。

## Store 工作台与 Order App

私有 Zhixu Store（`../zhixu-store`）、Store 工作台、Order App 与垂直应用后端均维护在 `uvp-eth` 之外的独立仓库中，不在 `uvp-eth` monorepo 内。各应用的启动方式与环境变量配置见对应仓库 README；应用前端通过 `@uvp-eth/uvp-client` 的纯链接口与链和 `uvp-chain-services` 交互。

## UVP Client

`@uvp-eth/uvp-client` 是浏览器安全的纯链客户端 SDK，仅暴露两个子路径入口（不提供 CLI、Node 专用入口或产品级封装）：

- `@uvp-eth/uvp-client/core`：面向核心与外围合约的纯链读写、EIP-712 签名组装、通过 Multicall3 批量调用 `UVPStateMachine.signalAdmissionVerdict` 的 `readOrderAdmissibleSignals` 以及事件回放辅助；
- `@uvp-eth/uvp-client/chain-read`：面向 `uvp-chain-services` `/chain/*` 只读端点的类型安全 HTTP 客户端。

校验客户端包构建与测试：

```bash
pnpm --filter @uvp-eth/uvp-client typecheck
pnpm --filter @uvp-eth/uvp-client test
```

参与者签名由宿主应用接入的钱包（EIP-1193 / EIP-712 / EIP-1271）或受控密钥环境完成（背景见[协议边界](../concepts/protocol-boundaries.md)）。

服务起不来或行为与预期不符时，先查[排障](troubleshooting.md)（含链读返回空结果、回放不一致、Relayer 不广播等常见症状）。
