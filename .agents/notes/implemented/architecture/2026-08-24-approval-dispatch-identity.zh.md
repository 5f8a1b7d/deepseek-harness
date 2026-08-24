# Agent Note: 将审计标识带入审批分发

Status: implemented

[English](2026-08-24-approval-dispatch-identity.md) | 中文

## Problem

`ApprovalService.request()` 会生成审计 id、追加 `approval/asked`，随后分发不含该 id 的原始调用方请求。Web host 与 SDK server 中的外部应答器必须扫描可变 session 尾部，推断哪个未匹配 ask 属于当前实时回调。并行 ask 还需要已认领 id 注册表和对称 `callId` 匹配，使每个 bridge 都重复一套脆弱的关联逻辑。

## Decision

面向调用方的 `ApprovalRequest` 仍作为 `ctx.approval.request()` 的输入。提交 `approval/asked` 后，服务用相同的只读请求字段加上生成的 `id` 构造 `ApprovalDispatchRequest`，并通过 `approval/request` waterfall 分发该对象。因此，应答器收到的是服务实际提交的标识，而不是从时间和事件顺序中重建出来的标识。

`isPendingApprovalRequest()` 是 bridge 把同进程事件导出到另一个权限域之前使用的认证检查。它查找精确审计 id，要求工具名称、可选调用 id 和可选原因完全匹配，并拒绝已经跟随 `approval/decided` 的 id。因此，一个插件绕过服务审计准入直接 dispatch Cordis 事件时，不能仅凭提供一个形似 id 的字符串，就让 Web 或 SDK bridge 发布可应答请求。

Web host 与 SDK server 直接使用通过认证的 `req.id`。它们的所有权检查仍然独立：审计真实性证明服务准入，活动 agent registry 或 SDK 持有的 agent 树则证明特定 bridge 有权应答。最终的 `approval/decided` 仍由服务追加；应答器自身绝不写审计事件。

## Verification

审批服务测试要求分发 id 等于已提交的 `approval/asked` id，在 waterfall 期间通过认证，并在 `approval/decided` 后变为非 pending。Web host 测试保留对 stale-decided 和未经审计的直接 dispatch 的委托验证，并行请求覆盖不再依赖尾部扫描分配。SDK server 集成测试要求 server→client `approval/request` 携带同一 id，并保留根/后代所有权、外部 agent 委托、非法响应和中止行为。

## Alternatives considered

**继续扫描最新的未匹配 ask。** 通过已认领 id 表和对称 call-id 匹配可以把它做正确，但每个 bridge 都必须复现算法，并与未来审计字段保持同步。服务在 dispatch 前已经知道精确 id，因此推断只会增加故障模式，不会增加权限保障。

**让调用方提供审批 id。** 该 id 标识服务审计准入，而不是调用方意图。让 `ApprovalRequest` 接受它会允许意外复用或故意冲突，并削弱审计事件与应答器 dispatch 之间的关联。

**把 id 作为 waterfall 的第二个参数传递。** 现有 Cordis waterfall listener 的第二个参数是 `next`。在这里插入 id 会让旧有 `next()` 调用变成调用字符串而失败；在预发布 API 变更中使用有区分的 dispatch 对象，可以保持事件签名一致。

**信任任何携带 id 的 dispatch 对象。** Cordis 事件是同进程扩展点，可以被直接发出。外部 bridge 跨越更强的权限边界，因此在发布前会对照审计日志验证 id 与呈现字段。

## Consequences

审批关联现在只有一个生产者，并在审计、Web 与 SDK 通道间使用同一个稳定标识。Bridge 删除了“最新未匹配”扫描和并行认领注册表，同时未经审计或已经过期的直接事件仍会被委托。`ApprovalDispatchRequest` 是一次预发布事件 API 变更：把载荷显式标注为 `ApprovalRequest` 的 listener 在结构上仍兼容，但依赖对象引用完全相同的代码应改为比较只读字段。
