# Agent Note: Carry the audited identity into approval dispatch

Status: implemented

English | [中文](2026-08-24-approval-dispatch-identity.zh.md)

## Problem

`ApprovalService.request()` generated an audit id, appended `approval/asked`, and then dispatched the caller's original request without that id. External answerers in the Web host and SDK server had to scan the mutable session tail to infer which unmatched ask belonged to a live callback. Parallel asks required a claimed-id registry and symmetric `callId` matching, duplicating fragile correlation logic in each bridge.

## Decision

The caller-facing `ApprovalRequest` remains the input to `ctx.approval.request()`. After committing `approval/asked`, the service constructs an `ApprovalDispatchRequest` with the same readonly request fields plus the generated `id` and sends that object through the `approval/request` waterfall. The answerer therefore receives the identity that the service actually committed rather than reconstructing it from timing and event order.

`isPendingApprovalRequest()` is the authentication check for bridges that export a same-process event to another authority domain. It finds the exact audit id, requires the tool name, optional call id, and optional reason to match, and rejects an id already followed by `approval/decided`. A plugin that directly dispatches the Cordis event without the service's audit admission therefore cannot make the Web or SDK bridge publish an answerable request merely by supplying an id-shaped string.

The Web host and SDK server use the authenticated `req.id` directly. Their ownership checks remain separate: audit authenticity proves service admission, while the live agent registry or SDK-owned agent tree proves that the particular bridge is authorized to answer. The service still appends the final `approval/decided`; answerers never write audit events themselves.

## Verification

Approval service tests require the dispatched id to equal the committed `approval/asked` id, authenticate during the waterfall, and become non-pending after `approval/decided`. Web host tests retain stale-decided and unaudited direct-dispatch delegation, while parallel request coverage no longer depends on tail-scan assignment. SDK server integration tests require the same id on the server-to-client `approval/request` and retain root/descendant ownership, foreign-agent delegation, malformed response, and abort behavior.

## Alternatives considered

**Keep scanning the newest unmatched ask.** It can be made correct with claimed-id tables and symmetric call-id matching, but every bridge must reproduce the algorithm and remain synchronized with future audit fields. The service already knows the exact id before dispatch, so inference adds failure modes without adding authority.

**Let callers supply the approval id.** The id identifies service audit admission, not caller intent. Accepting it on `ApprovalRequest` would allow accidental reuse or deliberate collision and weaken the link between the audit event and answerer dispatch.

**Pass the id as a second waterfall argument.** Existing Cordis waterfall listeners receive `next` as their second argument. Inserting an id there would turn old `next()` calls into string invocation failures; a discriminated dispatch object keeps the event signature coherent during the pre-release API change.

**Trust any dispatch object carrying an id.** Cordis events are same-process extension points and can be emitted directly. External bridges cross a stronger authority boundary, so they verify the id and presented fields against the audit log before publishing it.

## Consequences

Approval correlation has one producer and one stable identity across audit, Web, and SDK channels. Bridges delete their newest-unmatched scans and parallel claim registries, while unaudited or stale direct events still delegate. `ApprovalDispatchRequest` is a pre-release event API change: listeners that explicitly typed the payload as `ApprovalRequest` remain structurally compatible, but code relying on exact object identity must instead compare the readonly fields.
