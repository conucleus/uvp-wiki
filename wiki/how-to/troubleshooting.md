---
title: 排障
type: how-to
audience: 工程贡献者
status: verified
---

# 排障

## `pnpm install` 或 workspace 命令失败

检查：

- Node.js 是否为 20+；
- pnpm 是否为 9.15.0；
- 是否从仓库根目录运行；
- 是否有未安装的 package filter target。

先跑：

```bash
pnpm check
pnpm test
```

再缩小到具体 package。

## ABI Fixture Drift

症状：

- `pnpm verify:protocol-freeze` 失败；
- event topic、selector、ABI hash 或 bytecode hash 不一致。

处理：

1. 确认这是有意的 public interface change。
2. 更新 fixture。
3. 检查 `protocol-bindings`、chain-services、uvp-client、deploy scripts。
4. 补测试和 release note。

不要为了让测试通过而静默改 fixture。

## 链事件重放不一致

症状：

- bootstrap summary 中 `mismatches > 0`；
- expected/observed event count 不一致；
- HookReady/HookStatusChanged 顺序或状态不一致。

检查：

- compiler output 是否改变 planHash；
- 当前 source 阶段 assigned supplier account 是否匹配；
- duplicate signal 是否被 first-writer-wins 处理；
- timer 是否到了 due time；
- negative condition 是否取消了 hook；
- `hook-core` replay oracle fixture 是否需要同步更新。

## Product API 返回空结果或 `detail_unavailable`

Product API 没有 demo 数据源：空投影返回空数组，缺失明细返回 `detail_unavailable`。不存在 `?fallback=demo` 参数和 `UVP_PRODUCT_DEMO_MODE` 键——空输出就是投影的真实内容。

检查：

- Chain Services 基址与 `/chain/*` 读面是否可达；
- indexer projection 是否滞后或需要重建（`rebuild:indexer`）；
- chain-services runtime profile 是否与你以为在跑的环境一致（存储键全环境必填，缺键启动即报错）；
- identity projection 是否缺失或 plan 已 revoked。

## Order App 看不到任务

检查：

- 钱包是否等于 source 阶段 assigned supplier account（`accountOf(supplierId)`）；
- `/product/me/tasks` 是否返回空；
- 当前 source 阶段的 assigned supplier 是否 active、`accountOf(supplierId)` 是否等于提交钱包；
- supplier SID 是否被 suspend/revoke；
- task 是否等待其他前置 signal；
- Product API URL 是否指向真实服务而不是 test/stub URL。

## Relayer 不广播

Relayer 是角色不是独立进程（广播由 submissions/stage-patches 广播装配件与 product BFF 承担，见 [Relayer](../concepts/services/relayer.md)）。先区分两种 fail-closed 行为：

- 非 local 环境，或 `UVP_STATE_MACHINE_RELAYER_BROADCAST_ENABLED=true` 而没有配置广播适配器：服务启动即抛出配置错误——不会半配置运行。
- local 且未配置广播适配器时，submit 返回 `broadcastStatus: "not_attempted"`：不占 nonce，audit 记录该次提交为 skipped。这是显式的 local dry-run 语义，不是静默成功。

检查：

- 当前环境是 local 还是非 local，适用上面哪一条行为；
- gas-payer private key env name；
- signer 是否等于 typed data 中的 submitter；
- submitter 是否等于 source 阶段 assigned supplier account（`accountOf(supplierId)`）；
- chain id 和 state-machine address 是否匹配；
- pending/retry queue 是否已有失败记录。

## Base Sepolia RPC 慢或 timeout

默认使用 `https://sepolia.base.org`。如果换 RPC，先用 non-spending preflight 验证
`eth_chainId`、chain id `84532` 和基本读取稳定性，再进入 broadcast rehearsal。

## 相关页面

- [日常开发](development.md)
- [发布与验证](release-checklist.md)
- [Base Sepolia 预发](base-sepolia-staging.md)
- [运行服务和前端](run-services-and-apps.md)
- [公共接口](../reference/public-interfaces.md)
