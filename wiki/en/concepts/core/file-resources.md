---
title: File Resources
type: explanation
audience: 协议读者
preread: ../README.md
status: verified
---

# File Resources

> Prerequisite reading: [Core Concepts](../README.md)
`fileResources` are stage resource declarations. They describe which off-chain objects, protocol files, evidence templates, acceptance criteria, or resource manifests a stage needs to reference. On the DSL side they are static declarations; runtime writes to a stage's file map for one order are order-level facts stored directly on `UVPStateMachine`. On-chain facts come from authorized signals, opaque payloads, and events; file plaintext stays off-chain.

## Who Uses It

Nuclei declare `fileResources` on stages; Store/Product API use them to present protocol and evidence requirements; Order App and uvp-client translate them into upload and validation flows; operators and assigned suppliers use the same opaque payload model during order-level file writes.

## What It Produces

Static declarations enter the compiled artifact's stage route metadata, so read surfaces such as Product API and uvp-client can present protocol and evidence requirements; runtime writes set the target stage's file map to `StageFile{string key; bytes payload}`, with the same key overwritten, and produce `StageFileWritten` events. Whether business is complete still follows authorized signals and proof, not the files themselves.

## Where Authority Comes From

Whether resources satisfy requirements is finally decided by authorized signals and proof, not by the files themselves; only opaque `{key, payload}` and write events are stored on chain, and plaintext always stays off-chain.

## Static Declaration Boundary (Opaque JSON)

`fileResources` and `executor.selectableResource` share one opaque-JSON boundary across the shared core and compiler (see the canonical manual `uvp-core/docs/zhixu-dsl-grammar.md` §4.1):

- Keys in `fileResources.<key>` (and `executor.selectableResource.<key>`) must be non-empty without leading or trailing whitespace;
- Entry values may be **any non-empty valid JSON** (neither object shape nor a `fileType` field is required);
- `uvp-core` and the chain-track TS compiler preserve entries verbatim without reading, interpreting, validating application fields, dispatching on type, or hashing them; storage backends and payload shapes are decided entirely by the application layer.

## Resource Declaration Example

A stage can use `fileResources` to point to off-chain protocol files, evidence templates, or object-storage resources with application-defined payload fields:

```yaml
fileResources:
  stage_protocol:
    locator: "https://example.com/protocols/payment-settlement-v1.json"
  evidence_bucket:
    bucket: "evidence-bucket"
    region: "ap-guangzhou"
    objectKey: "protocols/payment-settlement-v1.json"
```

These keys and values are interpreted by the application: Store, Product API, uvp-client, or an adapter can display the protocol, compute hashes, surface evidence requirements, and check acceptance rules. There is no protocol-defined `fileType` field or built-in `local` / `http` / `txcloud` / `plain_text` closed set; contracts, invoices, logistics documents, photos, or reports should never go on chain in plaintext — use opaque payloads with content hashes or metadata URIs when a verifiable reference is needed.

## Stage File Map

The runtime file map is an order-level fact stored directly on `UVPStateMachine` (written via the `UVPSignalSubmission` linked library), with the read-only view `UVPStateMachine.getStageFile(planId, orderId, targetStageId, key)`. Each stage's map is:

```text
key -> payload
```

- `StageFile` is `{string key; bytes payload}`; a key is ≤128 bytes, a payload is ≤4096 bytes, and one call carries ≤16 entries.
- The engine does not parse key/payload, stores no body, and never touches application storage.
- Re-writing the same key overwrites it; each key has exactly one current payload, with no per-key version history and no operation state machine.
- A write is atomic as a whole: if any file entry fails, the whole call rolls back.

Write authority comes from the writer stage's `fileWriteTargets` allowlist (the writer stage declares which target stages it may write; the stage itself is implicitly writable and never self-referenced), compiled into `UVP_FILE_WRITER_BINDING_V1` leaves folded into `capabilitiesRoot`, and reuses the target/writer stages' currently assigned supplier accounts; see [Stage File Map](../state-machine/file-patch.md). File writes travel through `submitSignal`'s `files: StageFile[]`; a pure file write uses `signalId == 0` (requiring a non-zero `targetStageId` and deduplicated by `(planId, orderId, submitter, idempotencyKey)`), is not a business signal, does not increment business signal counts, does not evaluate hooks, does not run admission, and is not subject to the stage supplier patch "target stage already has a signal" timing gate.

## Store and Product Display Boundary

Store can organize resource declarations into:

- stage protocol, evidence requirement, acceptance criteria;
- manifest hash, metadata URI, content hash;
- whether resources are missing, expired, or need operator review.

Order App and uvp-client translate them into "what evidence to upload, what the hash is, where proof lives". Ordinary participant interfaces never show bucket secrets, storage credentials, presigned URLs, or internal object paths.

## Disallowed Uses

For contributor security rules see ../../meta/documentation-rules.md.

- Putting contract, invoice, logistics file, photo, or report plaintext on chain.
- Treating `fileResources` as meaning resource requirements are met; business completion follows signal/proof.
- Treating object-storage accessibility as more than an auxiliary condition; on-chain proof follows events and hashes.
- Confusing stage file writes with stage supplier patches: they are two independent order-level actions, each with its own authorization face.

## Related Pages

- [Stage File Map](../state-machine/file-patch.md)
- [Evidence, Proof, and File Resource](../services/evidence-proof.md)
- [Artifacts and Hashes](../artifacts-and-hashes.md)
- [Stage Overlay](../state-machine/stage-overlay.md)
