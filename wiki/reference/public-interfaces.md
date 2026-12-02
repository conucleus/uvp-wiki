---
title: 公共接口
type: reference
audience: 工程贡献者
status: verified
---

# 公共接口

`uvp-eth` 的公共接口包括 ABI、event、EIP-712、canonical hash、artifact schema、Product DTO、deployment manifest、HTTP API 和 release evidence。这些接口都会被其他模块或外部审计消费。

改这些内容时，应当按协议边界处理，并同步 fixture、消费者、参考文档和 release 口径。

## Protocol Bindings 的位置

`@uvp-eth/protocol-bindings` 是浏览器安全的协议绑定包。它提供核心与外围合约 ABI 常量、EIP-712 typed-data builders（`UVPStateMachine`、`UVPStagePatchModule`、`UVPIdentityRegistry`、`UVPDockController`、`UVPStageTagAnchor`、`UVPComplianceAnchor`）、calldata builders、地址/bytes32 校验、stage supplier patch helpers、外围 Dock 注册/绑定/reconcile builders，以及 capability 叶与 proof helpers（`signalCapabilityLeaf`、`selectorBindingLeaf`、`fileWriterLeaf`、`signalCapabilityProof`、`selectorBindingProof`、`fileWriterProof`、`capabilitiesRootOf`）。

它不读环境变量，不保存私钥，不提交交易，也不做业务授权判断。Order App、uvp-client、Chain Services 和 deploy scripts 可以复用它来避免各自手写 ABI、typed data 或 calldata。

## 接口地图

| 接口 | 主要 owner | 消费方 | 改动要求 |
| --- | --- | --- | --- |
| Solidity ABI / bytecode / function selector | `uvp-protocol/contracts/uvp-contracts` | protocol-bindings、chain-services、uvp-client、deploy scripts、release gates | 更新 fixture、bindings、contract tests、deploy/replay tests 和 release note。 |
| Event name / topic / indexed fields | contracts | indexer、`hook-core` replay oracle、链投影、proof verifier | 更新 replay oracle、projection tests、contracts/events reference。 |
| EIP-712 domain / typed data | contracts、protocol-bindings | 合约提交、relayer、`@uvp-eth/uvp-client/core`、wallet UI | 更新 digest helpers、signing tests、staging domain 检查；各合约域版本与 `uvp-stack.v1.json` 对齐。 |
| Canonical hash / artifact schema | compiler、hook-core | Plan publication、commitPlan/finalizePlan、release evidence | 更新 golden fixtures、canonical hash docs、compiler/hook-core tests。 |
| Chain-read / Product DTO | `@uvp-eth/chain-read-contract` / 应用仓 `app-contract` | chain-services、Order App、uvp-client | 更新 wire DTO 解码测试、route tests 与前端/API consumers。 |
| 链读与产品 API | `uvp-chain-services`（`/chain/*`）/ 外部应用仓 BFF（Product API） | Order App/宿主（经 `@uvp-eth/uvp-client`）、企业脚本/AI agent | 更新 API reference、route tests、E2E 与错误文案。 |
| Deployment manifest | uvp-deploy/deploy | chain-services、staging scripts、release records | 只提交 curated manifest/evidence；local generated address files 默认不提交。 |
| Release evidence schema | uvp-deploy/deploy | release owner、audit、release evidence pack 消费方 | 保持 no-secret、redacted、可审计；不要把 raw logs 或 object bytes 当作 release record。 |
| 链读与运维 HTTP 路由 | chain-services（`uvp-chain-services/service/src/api/routes/`） | Order App / 宿主 / 应用仓 backend 等链读消费方 | route 形状以 `@uvp-eth/chain-read-contract` wire DTO 为准；更新 route 契约测试与 wiki 参考页。 |
| CLI 与运行配置 | uvp-client、chain-services config、deploy scripts | executor、release owner、staging operator | 私钥只从显式 env 读取；staging/profile 配置必须 fail closed；更新 CLI reference 与 profile tests。 |

## Drift checklist

改公共接口时至少检查：

```text
contracts/tests
fixtures
protocol-bindings
compiler/hook-core replay
chain-services indexer/projection/routes
Product DTO tests
Order App / host / uvp-client consumers
deploy scripts and release gates
wiki reference pages
release record or PRD trace
```

## 非接口状态

- Store metadata 是平台 workflow 和材料状态，`UVPIdentityRegistry` 是链上供应商 SID↔account 永久绑定与状态记录；详见 [读模型边界](../concepts/protocol-boundaries.md#读模型边界)。
- Product BFF database 是可重建读模型，plan/order/signal/hook 的 source of truth 是链上事件；详见 [事实源](../concepts/protocol-boundaries.md#事实源)。
- Relayer 配置是广播配置，业务授权来自 order authorization 和签名；详见 [授权与签名](../concepts/protocol-boundaries.md#授权与签名)。
- 产品表面以链上投影为准：空投影返回空结果，没有 demo profile 可切换；操作辅助不改变协议事实。完整边界见 [协议边界](../concepts/protocol-boundaries.md)。
- Funding、USDC、资金托管、guarantee、settlement adapter 属于 adapter/periphery；详见 [外围适配](../concepts/protocol-boundaries.md#外围适配)。

## 相关参考

- [合约与事件](contracts-and-events.md)
- [Product API 端点速查](product-api-endpoints.md)
- [CLI 与配置](cli-and-config.md)
- [模块地图](module-map.md)
- [发布与验证](../how-to/release-checklist.md)
- 变更固定流程：[日常开发 § 改变公共接口后的固定流程](../how-to/development.md)
