# Agent Note: Resume persisted SDK sessions on first access

Status: implemented

English | [中文](2026-08-24-sdk-persistent-session-resume.zh.md)

## Problem

The SDK server treated its in-memory session map as the complete existence check. After the runtime subprocess exited, a later process receiving the same `sessionId` always called `agents.create()`. With session persistence composed, that either collided with the stored identity or failed to restore the conversation history, so a stable SDK session id was not actually a restart boundary.

## Decision

The server lazily opens a session on its first `session/prompt`. If `sessionPersistence` is composed, it snapshots the backend's materialized session identities once. An existing identity is opened through `agents.resume()`; an absent identity is opened through `agents.create()`. The server adds every successfully opened identity to the snapshot and retains the existing per-id in-flight creation coalescing, so concurrent first prompts still publish one live agent.

The snapshot is intentional. DSH persistence admits one live owner per session and does not support another process adding sessions behind an active runtime. Re-listing for every new SDK id would turn each first prompt into a growing metadata scan without creating a supported concurrency guarantee. A failed initial list remains a runtime failure rather than silently creating over an unknown durable state.

A resumed session retains its persisted header, event history, and persistence repair result. The current SDK initialization still supplies the agent's active provider, model, and optional output cap; this matches ordinary DSH resume, where the new loop instance owns its current route while reconstructing retained request state from the log. Without a persistence service, behavior remains in-memory creation only.

This change restores a balanced or crash-repaired session but does not revive a JavaScript continuation that died inside an open turn. In particular, an unanswered approval is still part of an interrupted turn after persistence repair. Recovering that interaction and deciding whether its protected tool call may continue requires a separate durable-continuation contract.

## Verification

The SDK server integration suite starts a real JSONL-backed runtime, completes and flushes one turn, disposes the complete process context, mounts a fresh runtime over the same persistence root, and prompts the same id. The second model request must contain both the pre-restart and post-restart user content, and the resumed session must contain two turns. Existing tests continue to pin concurrent first-access coalescing, creation retry, relative cwd handling for fresh sessions, teardown, cancellation, approvals, and provider routing.

## Alternatives considered

**Require an explicit `session/resume` wire method.** The existing `session/prompt` already promises lazy opening by stable id, and both high-level SDKs reuse that id across runs. Making callers know whether the backend contains an artifact would leak persistence inventory through the protocol and introduce a race between probing and opening.

**Attempt `agents.resume()` and catch “not found.”** The persistence seam exposes no typed not-found error. Matching error text could misclassify corruption or backend failure and then create over state the runtime failed to validate. The typed `list()` inventory keeps failures distinct.

**Call `list()` before every unknown id.** Persistence is single-owner during a runtime lifetime, so external additions are unsupported. Repeated scans add cost without closing a valid race; one snapshot plus locally materialized ids is the matching model.

**Treat persistence as required by the SDK server.** Custom compositions may deliberately run ephemeral automation. Optional discovery preserves that use while making the bundled persistent composition restart-safe.

## Consequences

A materialized SDK session id now survives runtime subprocess replacement and resumes through the public agent factory instead of colliding with its artifact. Fresh and persistent compositions retain the same wire API. The boundary restores durable history, not in-flight promise stacks; durable approval continuation remains separate work.
