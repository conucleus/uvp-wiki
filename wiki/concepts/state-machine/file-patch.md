---
title: 阶段文件写入
type: explanation
audience: 工程贡献者
status: verified
---

# 阶段文件写入

阶段文件写入是订单级的文件映射变更：某个订单不修改 Plan，只写目标 stage 的 `{key, payload}` 映射。链上保存 opaque payload，业务正文留在对象存储或参与方私有存储。静态资源声明见 [File Resources](../core/file-resources.md)。

## 数据结构与入口

阶段文件映射直接由 `UVPStateMachine` 存储（经 `UVPSignalSubmission` 链接库写入），对外只读视图为 `UVPStateMachine.getStageFile(planId, orderId, targetStageId, key)`。

订单级入口是 `submitSignal` 的 `files` 与 `fileWriterProof` 字段：

```text
submitSignal(
  SignalSubmission {
    ...,
    targetStageId,
    files: StageFile[],          // StageFile { string key; bytes payload }
    fileWriterProof: bytes32[]   // 跨阶段写时的 capabilitiesRoot 成员证明
  },
  signature
)
```

- `signalId == 0`：纯文件写入，不带业务信号，可单独提交（须指定非零 `targetStageId`，按 `(planId, orderId, submitter, idempotencyKey)` 去重，重复 revert `DuplicateFileWriteKey`）。
- `signalId != 0`：一笔交易内先提交业务信号，再在同一事务里应用文件写入（一个业务信号、一个目标阶段）。
- 单次最多 16 个文件项；key ≤128 字节、payload ≤4096 字节。

## 键值与覆盖

```text
key -> payload
```

- `payload` 是不透明、有界（≤4096 字节）的字节串；引擎不解析、不落正文、不触达应用存储。
- 链上与静态定义均不定义 `fileType`，也不携带类型/存储语义：静态 `fileResources` 为不透明非空合法 JSON，链上运行期只提供最小 `{key, payload}` 原语。
- 同 key 再写即覆盖；没有 `add` / `replace` / `remove` 状态机、没有 `baseHash` 滚动哈希、没有 `patchHash`、没有 handle 或 per-key 版本号。
- 一次写入内逐项生效；任一失败整笔回滚。

## 授权

跨阶段写入授权来自 writer 阶段的 `fileWriteTargets` allowlist（writer 阶段声明可写哪些目标阶段的文件；本阶段自身隐式可写，不自引用）。编译器把每对 `(writerStageId, targetStageId)` 编为 `UVP_FILE_WRITER_BINDING_V1` 叶并折叠进 `capabilitiesRoot`，链上调用携带 `fileWriterProof` 验证成员资格（`UVPStateMachine.verifyFileWriterBinding` / `UVPSignalSubmission` 内联验证）。

具体提交者认证按 assigned supplier account 解析：

- signal + file：submitter 是该业务 signal 所属 source/stage 的 assigned supplier account；若 `targetStageId` 与之不同，还须携有效 `fileWriterProof` 证明该 writer stage 被允许写入 target stage。
- 纯文件写入：submitter 是 target 阶段的 assigned supplier account，或通过 `attribution.stageId` + `fileWriterProof` 证明的 writer 阶段的 assigned supplier account。
- 所有 SID 必须 `active`；静态与 dynamic 阶段均按同一 `accountOf(effective supplier)` 解析。

## 事件与回放

- `StageFileWritten`：每次 key 写入一条，由 `UVPStateMachine` 发出，含 `key` / `payload` / `submitter`。

索引器按同一事务内日志序重放文件映射，不推导；投影可以从这些事件与订单事实重建。

## 与业务信号的关系

- 纯文件写入是一等事实：不增业务信号计数、不触发 hook、不跑 admission。
- 文件写入不受“目标 stage 是否已有信号”的 stage supplier patch 时序门约束。
- 终态只由本地阶段/订单结束驱动；文件写入只改变该 stage 的 opaque payload。

## 代码入口

| 代码 | 说明 |
| --- | --- |
| `UVPStateMachine.sol` | 直接存储阶段文件并提供 `getStageFile`、`verifyFileWriterBinding`、`StageFileWritten`。 |
| `UVPSignalSubmission.sol` | `submitSignal` 的 `files` 写入体（`_applyFiles`）、`signalId == 0` 纯文件写入去重与 `fileWriterProof` 校验。 |
| `protocol-bindings/src/` | `StageFile`、`fileWriterLeaf`、`fileWriterProof` 与 `SignalSubmission` typed data / call builder。 |
| `uvp-chain-services/service/src/` | `/chain/*` 链上只读投影。 |

相关总览见 [Stage Overlay](stage-overlay.md)，另一类 overlay 见 [Stage Supplier Patch](executor-patch.md)。
