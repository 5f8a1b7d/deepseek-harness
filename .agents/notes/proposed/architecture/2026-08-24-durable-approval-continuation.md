# Agent Note: Durable approval and tool-operation continuation

Status: proposed

English | [中文](2026-08-24-durable-approval-continuation.zh.md)

## Problem

An approval request can remain answerable while its Agent process is alive, but the awaiting JavaScript continuation does not survive a process restart. The durable `approval/asked` and `approval/decided` events audit a decision; they do not encode enough tool-execution state to reconstruct the suspended call.

Current cold-session repair deliberately closes every open turn. A tool call with no recorded `tool/call` becomes `TOOL_NOT_STARTED`; a recorded call with no result becomes `TOOL_OUTCOME_UNKNOWN`. The tool scheduler records `tool/call` before preparation and approval, so a crash while merely waiting for approval is presently indistinguishable from a crash after an external side effect may have begun. Replaying an approval request alone would either leave no continuation to receive its answer or risk executing a mutation twice.

Cold approval recovery therefore cannot be a transport-only feature. It requires a durable operation state machine shared by approval, tool dispatch, session repair, and the Agent loop. The design must resume only work known not to have crossed a side-effect boundary and must preserve the current fail-safe behavior for every ambiguous outcome.

## Proposal

Introduce durable tool-operation continuation as an opt-in core capability. A recoverable tool call records and flushes explicit phase transitions under one stable operation identity before crossing each execution boundary. Session recovery classifies these facts before generic interrupted-turn repair runs, then either reconstructs a safe continuation or emits the existing interrupted outcome.

The durable record is semantic state, not a serialized Promise, callback, or client wire frame. The live approval request remains a projection of the record. A resumed client receives the same approval identity and answers idempotently; the Agent reconstructs the tool invocation from the durable assistant message and tool facts.

Implementation should remain split into independently reviewable changes. The already separate cancellation, duplex approval transport, persistence-aware SDK resume, and authenticated approval-identity changes are prerequisites. After this proposal is accepted, durable continuation should land in three further changes: the operation facts and recovery vocabulary; Agent-loop continuation and side-effect fencing; then recovered SDK approval delivery plus crash conformance tests.

### Durable operation phases

For a recoverable call, persist one operation identity derived from the session and model `callId`, or an equivalent opaque `OperationId`, and advance it monotonically through these semantic phases:

- `approval-pending`: the approval audit request is durable, no decision exists, and dispatch is forbidden.
- `approved`: an allow decision is durable, but tool execution has not been dispatched.
- `dispatched`: ownership may have crossed into the tool or an external system; absence of a result no longer proves that retry is safe.
- `result-committed`: the canonical tool result or mutation receipt is durable and must be replayed rather than recomputed.
- `cancelled`: cancellation won before dispatch, so no later approval response may start work.
- `outcome-unknown`: dispatch occurred but no idempotent receipt or result can establish the outcome.

The existing assistant tool-call block remains the planned invocation. A transition is flushed before the corresponding approval publication, dispatch, or result publication. Duplicate writes of the same transition are idempotent; conflicting or regressive transitions fail closed.

The `dispatched` boundary is conservative. A tool may expose a narrower durable provider receipt contract, keyed by the stable operation identity, that can prove an already-completed effect or safely deduplicate a retry. Without that contract, recovery after `dispatched` produces `TOOL_OUTCOME_UNKNOWN` and never invokes the tool again automatically.

### Recovery policy

Cold load runs operation recovery before `interruptedTurnClosers()` repairs the tail:

- `approval-pending` re-publishes an answerable approval projection with the original approval id. The first durable decision wins; duplicate identical responses return the existing decision, while a conflicting response is rejected.
- `approved` reconstructs the invocation and may dispatch it once, after rechecking cancellation and the tool's recoverability contract.
- `dispatched` queries an idempotency receipt only when the tool declares that capability. A found receipt is committed as the result. A missing or unsupported receipt becomes `outcome-unknown` without retry.
- `result-committed` reuses the durable result and never executes the operation again.
- `cancelled` withdraws any live projection and closes the call without dispatch.

Non-recoverable tools and old logs retain the present interrupted-turn repair behavior. Session repair must not import approval-specific policy: a core operation-recovery seam classifies an open tool call, while the approval plugin contributes the approval facts and projections that use it.

### Cancellation ordering

Cancellation durably claims an `approval-pending` or `approved` operation before withdrawing its live request. Once `cancelled` commits, no approval answer, Agent resume, queued prompt, or child task may move the operation to `dispatched`. If dispatch already committed, cancellation propagates to the running tool but does not assert that an external effect was undone.

The cancellation API reaches quiescence only after recovered and live continuations can no longer start new work. This preserves the distinction between stopping local execution and proving rollback of an external mutation.

### Client and SDK contract

The existing server-to-client approval request carries the stable approval id. A recovered projection additionally identifies itself as recovered, without minting a replacement id. Responses remain correlated by request id at the transport layer and by approval id at the semantic layer.

Reconnect may replay a pending projection, and process restart may reconstruct it, so clients must tolerate duplicate delivery. They do not persist or replay raw server-request frames as authority. A response is acknowledged only after its decision is durable; disconnect before acknowledgement is safely retried with the same approval id.

### Delivery sequence

The intended code series is seven reviewable changes plus this proposal:

1. Quiescent mid-turn session cancellation.
2. Duplex server-to-client SDK approval requests.
3. Persistence-aware SDK session resume on first access.
4. Service-issued, authenticated approval dispatch identities.
5. Durable tool-operation phases and the recovery classification seam.
6. Agent-loop continuation, cancellation fencing, and idempotency-receipt integration.
7. Recovered SDK approval projection, idempotent answering, and end-to-end crash conformance.

The first four changes are safe prerequisites and do not claim cold approval recovery. Changes 5–7 begin only after maintainers accept the state-machine direction, because they alter core session and tool semantics.

## Alternatives considered

**Persist and replay server-to-client approval frames.** Rejected because a wire frame is not an executable continuation. It can re-display a dead question while the original Promise and tool invocation no longer exist.

**Replay the user prompt or rerun the model after restart.** Rejected because the model can choose different tools or arguments and can duplicate already-completed work. It does not preserve the original call identity or exactly-once boundary.

**Retry every tool call that lacks a durable result.** Rejected because a crash after an external mutation but before result persistence makes the outcome ambiguous. Automatic retry would turn an availability feature into a data-corruption mechanism.

**Serialize the JavaScript continuation.** Rejected because closures, plugin state, streams, and external resources do not form a stable portable representation across versions or processes.

**Treat `approval/asked` and `approval/decided` as the complete recovery log.** Rejected because those events establish user intent, not whether execution was dispatched or whether its effect committed.

**Implement recovery only in the StudyBuddy bridge.** This remains a viable product-shell fallback when StudyBuddy owns a complete operation-receipt state machine, but it leaves the generic DSH SDK and Agent semantics incomplete and cannot honestly qualify DSH itself for cold approval recovery.

**Move every Agent turn into a general workflow engine.** Rejected for this proposal because it would replace substantially more of the Agent loop than the required continuation boundary. A narrow durable operation seam preserves existing session and plugin architecture.

## Acceptance criteria

- JSONL and SQLite persistence both recover the same stable operation and approval identities without duplicating `approval/asked` or a tool result.
- Crash tests cover: before approval publication; after `approval-pending` is durable but before delivery; after the decision is durable but before dispatch; after dispatch intent but before tool entry; after an external effect but before result commit; and after result commit but before turn completion.
- A pending or approved pre-dispatch operation resumes without a second model call and dispatches at most once.
- A post-dispatch operation is never retried automatically unless a declared idempotency/receipt contract proves that retry or result recovery is safe.
- Duplicate identical approval answers are idempotent, conflicting answers fail closed, and a recovered request retains the original approval id.
- Cancellation races with approval response, cold resume, dispatch, child work, and process shutdown; once cancellation commits before dispatch, no new model request or side effect starts.
- Generic interrupted-turn repair remains the fallback for legacy logs, non-recoverable tools, corrupt facts, unknown versions, and ambiguous outcomes.
- Recovery produces a provider-valid transcript with exactly one tool result per call and exactly one terminal boundary per turn.
- Tests use real persisted sessions and process teardown/recreation; mock-only approval replay does not qualify the feature.
- Generated API/event documentation, bilingual Agent Notes, typecheck, lint, coverage, snapshot, module-graph, build, and package gates pass for each change.

## Risks

**False exactly-once claims.** A local phase record cannot prove what an external service did. The API and documentation must say "deduplicated when backed by a receipt" and retain `outcome-unknown` otherwise.

**Cross-package coupling.** Approval, session repair, tools, SDK transport, and Agent lifecycle all participate. Keeping the core seam approval-neutral and landing the work in three post-RFC changes limits dependency inversion and review size.

**Provider transcript damage.** Resuming inside an open step can duplicate or omit tool results. Recovery must reconstruct from durable call identities and validate the completed transcript before another model request.

**Cancellation races.** An answer, resume, and cancel can arrive concurrently. Durable monotonic transitions, not in-memory ordering, decide the winner.

**Old-log ambiguity.** Logs written before operation phases cannot be reinterpreted as safely recoverable. They retain current interrupted repair rather than guessing.

**Compatibility pressure on tools.** Exactly-once recovery is unavailable to tools without stable idempotency or receipt lookup. Capability advertisement keeps those tools usable while making the limitation explicit.
