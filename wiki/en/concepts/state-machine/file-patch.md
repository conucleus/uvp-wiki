---
title: Stage File Writes
type: explanation
audience: 工程贡献者
status: verified
---

# Stage File Writes

A stage file write is an order-level file-map change: an order does not modify the Plan, it only writes the target stage's `{key, payload}` map. The chain stores opaque payloads; business bodies stay in object storage or participant-private storage. For static resource declarations see [File Resources](../core/file-resources.md).

## Data Structure and Entry Point

Stage file storage lives directly on `UVPStateMachine` (written via the `UVPSignalSubmission` linked library), with the read-only view `UVPStateMachine.getStageFile(planId, orderId, targetStageId, key)`.

The order-level entry point is `submitSignal`'s `files` and `fileWriterProof` fields:

```text
submitSignal(
  SignalSubmission {
    ...,
    targetStageId,
    files: StageFile[],          // StageFile { string key; bytes payload }
    fileWriterProof: bytes32[]   // capabilitiesRoot membership proof for cross-stage writes
  },
  signature
)
```

- `signalId == 0`: a pure file write with no business signal, submitted on its own (requires non-zero `targetStageId`, deduplicated by `(planId, orderId, submitter, idempotencyKey)`, reverting `DuplicateFileWriteKey` on replay).
- `signalId != 0`: the business signal is submitted first, then the file writes are applied in the same transaction (one business signal, one target stage).
- One call carries at most 16 file entries; a key is ≤128 bytes and a payload is ≤4096 bytes.

## Keys and Overwrite

```text
key -> payload
```

- `payload` is an opaque, bounded (≤4096 bytes) byte string; the engine does not parse it, stores no body, and never reaches application storage.
- Neither the chain nor static definitions define `fileType` or carry type/storage semantics: static `fileResources` are opaque non-empty valid JSON, and the on-chain runtime provides only the minimal `{key, payload}` primitive.
- Re-writing the same key overwrites it; each key has exactly one current payload, with no per-key version history and no operation state machine.
- Entries within one write apply one by one; any failure rolls the whole call back.

## Authorization

Cross-stage write authorization comes from the writer stage's `fileWriteTargets` allowlist (the writer stage declares which target stages it may write; the stage itself is implicitly writable and never self-referenced). The compiler compiles each `(writerStageId, targetStageId)` pair into a `UVP_FILE_WRITER_BINDING_V1` leaf folded into `capabilitiesRoot`, and on-chain callers carry `fileWriterProof` verified against `capabilitiesRoot` (`UVPStateMachine.verifyFileWriterBinding` / inline in `UVPSignalSubmission`).

The concrete submitter is resolved by assigned supplier account:

- signal + file: the submitter is the assigned supplier account of the source/stage owning the business signal; if `targetStageId` differs, a valid `fileWriterProof` must prove that writer stage is allowed to write the target stage.
- pure file write: the submitter is the assigned supplier account of the target stage, or of a writer stage proven via `attribution.stageId` + `fileWriterProof`.
- All SIDs must be `active`; both static and dynamic stages resolve through the same `accountOf(effective supplier)`.

## Events and Replay

- `StageFileWritten`: one event per key write, emitted by `UVPStateMachine`, carrying `key` / `payload` / `submitter`.

Indexers replay the file map in log order within the same transaction instead of deriving it; projections can be rebuilt from these events and the order facts.

## Relationship to Business Signals

- A pure file write is a first-class fact: it does not increment business signal counts, evaluate hooks, or run admission.
- File writes are not subject to the "target stage already has a signal" stage supplier patch timing gate.
- Terminal state is driven only by the local stage/order end; a file write only changes that stage's opaque payload.

## Code Entry Points

| Code | Meaning |
| --- | --- |
| `UVPStateMachine.sol` | Directly stores stage files and exposes `getStageFile`, `verifyFileWriterBinding`, and `StageFileWritten`. |
| `UVPSignalSubmission.sol` | `submitSignal`'s file-write body (`_applyFiles`), `signalId == 0` pure file-write deduplication, and `fileWriterProof` checks. |
| `protocol-bindings/src/` | `StageFile`, `fileWriterLeaf`, `fileWriterProof`, and `SignalSubmission` typed data / call builders. |
| `uvp-chain-services/service/src/` | `/chain/*` on-chain read-only projections. |

See [Stage Overlay](stage-overlay.md) for the overview, and [Stage Supplier Patch](executor-patch.md) for the other overlay kind.
