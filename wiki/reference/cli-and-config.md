---
title: CLI 与配置
type: reference
audience: 工程贡献者
status: verified
---

# CLI 与配置

## Root Scripts

```bash
pnpm check
pnpm test
pnpm build
pnpm verify:protocol-freeze
pnpm verify:version-truth
pnpm verify:docs-hygiene
```

## uvp-client 入口

完整语义见 [UVP Client](../concepts/apps/uvp-client.md)。`@uvp-eth/uvp-client` 是浏览器安全的纯链客户端 SDK，仅暴露两个入口（不提供 `uvp-client/node` 或服务端专用入口）：

```ts
import { ... } from '@uvp-eth/uvp-client/core';
import { ... } from '@uvp-eth/uvp-client/chain-read';
```

- `core`：链上目标配置、合约读写封装、信号与阶段文件构造/签名/提交、外围合约交互，以及基于 Multicall3 批量读取 `UVPStateMachine.signalAdmissionVerdict` 的 `readOrderAdmissibleSignals`。
- `chain-read`：对接 `uvp-chain-services` `/chain/*` 通用链读端点的浏览器安全客户端与 wire DTO 解码。

## chain-services Storage

完整模块边界见 [Chain Services](../concepts/services/chain-services.md)。这里保留本地配置速查。

```text
CHAIN_SERVICES_DATABASE_URL=postgres://uvp:uvp@127.0.0.1:5432/uvp_chain_services
```

`CHAIN_SERVICES_DATABASE_URL` 全环境必填，本地与测试也不例外；缺失时启动即失败并报出键名。值必须是 `postgres://`（或 `postgresql://`）DSN：driver 开关 `CHAIN_SERVICES_DATABASE_DRIVER` 已删除，SQLite 与内存引擎已移除，没有隐式默认值。
