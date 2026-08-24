# Agent Note: Quiescent SDK session cancellation

Status: implemented

English | [中文](2026-08-24-sdk-session-cancel.zh.md)

## Problem

The SDK JSON-RPC wire could enqueue work but could not stop it. A client that no longer wanted a running turn had to close the complete runtime process, losing unrelated live sessions and making a request timeout only a local abandonment while model or tool work continued server-side.

## Decision

The SDK protocol exposes `session/cancel` with `{ sessionId }` parameters and an `{ accepted: true }` result. The JSON-RPC server resolves only sessions it created, rejects unknown or detached agents, calls the public `Agent.cancel({ kind: 'user' })` primitive, and waits for `Agent.whenIdle()` before acknowledging. The default agent cancellation semantics clear work already queued before the cancellation edge, so the acknowledgement is a quiescent boundary for that session. Input accepted after the edge belongs to later activity and is not cancelled retroactively.

Both client SDKs mirror the wire. TypeScript exposes `HarnessClient.cancel(sessionId)` and `HarnessSession.cancel()`; Python exposes `HarnessClient.session_cancel(session_id)` and `Session.cancel()`. These calls may race a running `run()` from another asynchronous task or thread and settle only after server-side convergence.

The operation is deliberately session-scoped rather than prompt-scoped. `session/prompt` still returns only a durable inbox receipt, and the runtime does not assign later activity to that prompt. Cancellation therefore cannot claim that it stopped one causally identified message while preserving other work that was already queued on the same session.

## Verification

Protocol and TypeScript client tests drive a real stdio transport against a scripted runtime, cancel after the running status edge, and require the aborted turn's idle edge before the cancellation promise settles. Server tests pin unknown-session rejection, the public agent cancellation cause, and the `whenIdle()` barrier. Python tests pin accepted and malformed acknowledgements through a real subprocess transport.

## Alternatives considered

**Treat request timeout as cancellation.** A timeout belongs to one JSON-RPC waiter and can occur on initialization, shutdown, or any extension method. Making it implicitly mutate session state would conflate transport patience with user intent and still lack a session identity for some methods.

**Add prompt-id cancellation.** The existing protocol intentionally does not assign an assistant response, turn, or activity interval to one enqueued `MessageId`. A prompt-id method would imply causality the runtime cannot uphold when steering and multiple queued inputs share an activity.

**Return immediately after `Agent.cancel()`.** The primitive requests cancellation synchronously but the active model, tool, approval, and child cleanup may still be converging. Waiting for `whenIdle()` makes the wire acknowledgement useful as a lifecycle boundary and prevents callers from treating an accepted request as completed teardown.

**Preserve the inbox with `keepInbox: true`.** That would allow already queued work to start after the active turn aborts, so a cancellation acknowledgement could not mean that pre-edge work had stopped. Callers needing preserved work must submit it again after cancellation or use a future, separately specified queue operation.

## Consequences

Clients can stop one SDK session without terminating the runtime or unrelated sessions, and an acknowledged cancellation has reached agent quiescence. The cost is intentionally broad cancellation within the target session: all work queued before the edge is cleared, and there remains no per-prompt result, prompt-level cancel, or session-close method.
