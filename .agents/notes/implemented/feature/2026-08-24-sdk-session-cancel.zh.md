# Agent Note: SDK 会话取消与停稳确认

Status: implemented

[English](2026-08-24-sdk-session-cancel.md) | 中文

## Problem

SDK JSON-RPC 协议可以将工作排入队列，却无法停止它。客户端不再需要正在运行的轮次时，只能关闭整个运行时进程；这会丢失其他无关的活动会话，而且请求超时只是在客户端本地放弃等待，服务端模型或工具工作仍会继续。

## Decision

SDK 协议新增 `session/cancel`，参数为 `{ sessionId }`，结果为 `{ accepted: true }`。JSON-RPC server 只解析由自身创建的会话，拒绝未知或已脱离的 agent，调用公开的 `Agent.cancel({ kind: 'user' })` 原语，并在确认前等待 `Agent.whenIdle()`。默认 agent 取消语义会清空取消边界之前已经排队的工作，因此该确认构成目标会话的停稳边界。边界之后接受的输入属于后续活动，不会被追溯取消。

两个客户端 SDK 对称实现该协议。TypeScript 提供 `HarnessClient.cancel(sessionId)` 与 `HarnessSession.cancel()`；Python 提供 `HarnessClient.session_cancel(session_id)` 与 `Session.cancel()`。这些调用可以从另一个异步任务或线程与正在执行的 `run()` 竞争，并且只在服务端完成收敛后结束。

该操作刻意限定在会话范围，而不是提示词范围。`session/prompt` 仍然只返回持久 inbox 回执，运行时不会把后续活动归属于该提示词。因此，取消不能声称只停止一条具有因果标识的消息，同时保留同一会话内已经排队的其他工作。

## Verification

协议与 TypeScript 客户端测试通过真实 stdio 传输驱动脚本化运行时，在收到 running 状态边界后取消，并要求取消 Promise 只在已中止轮次的 idle 边界后结束。Server 测试固定未知会话拒绝、公开 agent 取消原因和 `whenIdle()` 屏障。Python 测试通过真实子进程传输固定正常与畸形确认。

## Alternatives considered

**把请求超时视作取消。** 超时属于某一个 JSON-RPC 等待方，而且可能发生在初始化、关闭或任意扩展方法上。让它隐式修改会话状态会混淆传输等待时限与用户意图，并且部分方法根本没有会话标识。

**增加按提示词 ID 取消。** 现有协议刻意不把助手响应、轮次或活动区间归属于某个已排队的 `MessageId`。当 steering 和多条排队输入共享一次活动时，按提示词 ID 的方法会暗示运行时无法保证的因果关系。

**调用 `Agent.cancel()` 后立即返回。** 该原语会同步发出取消请求，但活动模型、工具、审批和子级清理可能仍在收敛。等待 `whenIdle()` 使协议确认成为有用的生命周期边界，并防止调用方把“已接受请求”误认为“已完成清理”。

**使用 `keepInbox: true` 保留 inbox。** 这会让已经排队的工作在活动轮次中止后继续启动，使取消确认无法表示边界之前的工作已经停止。需要保留工作的调用方必须在取消后重新提交，或使用未来单独定义的队列操作。

## Consequences

客户端现在可以停止一个 SDK 会话，而不终止运行时或其他无关会话；取消得到确认时，agent 已经停稳。代价是目标会话内刻意采用较宽的取消范围：边界之前排队的所有工作都会被清空，而且仍然没有逐提示词结果、提示词级取消或会话关闭方法。
