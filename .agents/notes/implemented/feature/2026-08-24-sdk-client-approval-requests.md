# Agent Note: SDK client-owned approval requests

Status: implemented

English | [中文](2026-08-24-sdk-client-approval-requests.zh.md)

## Problem

The SDK transport was structurally duplex, but the TypeScript client installed no request handler and the JSON-RPC server never used server-to-client requests. A harness embedded behind an application UI therefore could not ask that UI to approve a protected tool call. Deployments either composed an in-process answerer with no client interaction or failed closed as unavailable.

## Decision

The wire defines `approval/request`, carrying `sessionId`, the durable `approval/asked` identity, `toolName`, and optional `callId` and `reason`. Its result contains one `ApprovalOutcome`. The TypeScript client exposes one generic `HarnessClientOptions.onRequest` responder rather than hard-coding a UI policy into the SDK. The existing Python low-level `next_request()` and `respond()` primitives already mirror the duplex transport and require no wire-specific API.

The JSON-RPC server installs an approval answerer for the roots it creates and their in-process descendants. Agent ownership, not a caller-supplied session id, is the authority boundary; requests from foreign agents in the same Cordis composition continue to the next answerer. For an owned request, the server correlates the live request with its committed `approval/asked` event, prevents concurrent reuse of that identity, and sends the reverse JSON-RPC request with the approval abort signal.

The boundary fails closed. A missing client handler returns JSON-RPC method-not-found. A rejected transport request, malformed outcome, or disconnected client resolves to `unavailable`; an aborted wait resolves to `cancelled`. Only the four closed `ApprovalOutcome` values cross back into the approval service.

This change deliberately bridges only a live approval wait. It does not reconstruct a pending waiter after process restart. Durable pending-approval discovery and recovery require a separate lifecycle contract so that reconnect behavior cannot accidentally re-run the protected operation.

## Verification

Protocol tests pin the named request/result types and abort propagation. TypeScript client tests use a real subprocess transport to prove that a configured responder reaches the runtime and that an absent responder returns method-not-found. Server integration tests use a real agent, session log, mock conversation model, and approval service to cover root and descendant ownership, foreign-agent delegation, durable id correlation, malformed responses, abort propagation, and fail-closed outcomes.

## Alternatives considered

**Expose only an approval callback on the high-level SDK.** That would couple the generic JSON-RPC client to one current runtime extension and leave future server-initiated interactions without a transport-level seam. `onRequest` keeps the client generic while the protocol map preserves typed known methods.

**Intercept every approval in the Cordis composition.** A server plugin may share a context with agents it does not own. Claiming their requests would cross an authority boundary and could route unrelated approvals to the wrong external client, so ownership is propagated only from SDK-created roots to their in-process children.

**Generate a second transient correlation id.** The approval service already commits a stable request identity before asking answerers. Reusing that identity keeps UI decisions and session audit events joinable without adding a competing id namespace.

**Keep waiting after transport loss.** No client remains able to answer, and an unbounded wait would prevent cancellation and shutdown from reaching quiescence. Live transport loss therefore returns `unavailable`; durable recovery is specified separately.

## Consequences

Out-of-process SDK applications can render and answer live approval requests for their owned agent tree without weakening the in-process approval chain. The API remains policy-neutral and fail-closed. Approval decisions are durably audited by the existing approval service, but an unanswered interaction still cannot survive runtime process loss until the recovery contract lands.
