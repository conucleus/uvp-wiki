---
title: Order App
type: explanation
audience: 参与者、前端工程师
preread: order-app-vs-uvp-client.md
status: verified
---

# Order App

> 前置阅读：[Order App 与 UVP Client](order-app-vs-uvp-client.md)
Order App 是面向普通参与者的订单履约前端模式（维护在 `uvp-eth` 之外的独立应用仓中）。它和 `@uvp-eth/uvp-client` 一样是 signal producer，但默认读者是人：参与者打开任务、检查钱包责任、准备证据指纹、确认签名、提交并回看 proof。

它不拥有订单事实。订单、signal、hook 和 proof 来自 `UVPStateMachine` 可重放事件；供应商 SID↔账户映射与状态来自 `UVPIdentityRegistry`。Order App 通过 `@uvp-eth/uvp-client`（`/core` 与 `/chain-read`）直连合约及 `uvp-chain-services` `/chain/*` 投影，或叠加应用仓 Product BFF 的 DTO 与 signal container。

```text
链读投影（/chain/*）或应用 Product API
  -> task inbox and readiness（实时适格经 Multicall3 读取 signalAdmissionVerdict）
  -> evidence fingerprint
  -> prepare-submit typed data
  -> participant wallet signature
  -> submit
  -> proof display
```

## 典型模块职责

产品前端源码维护在独立应用仓（不在 `uvp-eth` monorepo 内），通常划分以下职责边界：

| 表面 | 职责说明 |
| --- | --- |
| 链读 / API 适配 | 通过 `@uvp-eth/uvp-client/chain-read` 与 `/core` 读取订单投影、实时适格信号与证明，或消费应用 BFF DTO。 |
| 参与者身份与钱包 | 连接浏览器钱包（EIP-1193 / EIP-712 / EIP-1271），核对当前钱包是否匹配阶段 assigned supplier account。 |
| Onboarding / 邀请入口 | 业务侧参与者加入与角色引导（属于应用层工作流）。 |
| 任务房间 | 展示待办、readiness、blocked reason 和提交动作。 |
| Evidence | 生成或展示证据指纹，不把业务明文写上链。 |
| Proof | 展示 proof rows、提交状态和链上事件来源。 |
| Notifications | 展示协作提醒，不改变链上状态。 |

## 和 UVP Client 的分工

Order App 面向人工参与者，`@uvp-eth/uvp-client` 提供底层纯链 SDK 供 Order App、宿主前端与外部自动化工具共享；对照矩阵见 [Order App 与 UVP Client](order-app-vs-uvp-client.md)。两者都不能绕过阶段 assigned supplier 发信权、EIP-712 业务签名、first-writer-wins 等协议不变量；唯一权威清单见同页[共同边界](order-app-vs-uvp-client.md#共同边界)，不变量总纲见[协议边界](../protocol-boundaries.md)。

## 界面语言边界

普通参与者界面只使用任务语言（待办、提交确认、凭证指纹、证明），HookPlan、sourceId、ABI、calldata、gas 只出现在高级或调试视图；完整表述见 [Order App 与 UVP Client](order-app-vs-uvp-client.md)。

## 相关页面

- [Order App 与 UVP Client](order-app-vs-uvp-client.md)
- [Product DTO 与用户表面](../product/README.md)
- [UVP Client](uvp-client.md)
- [Chain Services](../services/chain-services.md)
