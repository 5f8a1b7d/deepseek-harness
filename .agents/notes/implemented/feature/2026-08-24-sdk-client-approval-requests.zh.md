# Agent Note: SDK 客户端持有的审批请求

Status: implemented

[English](2026-08-24-sdk-client-approval-requests.md) | 中文

## Problem

SDK 传输结构上支持双向请求，但 TypeScript 客户端没有安装请求处理器，JSON-RPC 服务器也从未使用 server→client 请求。因此，隐藏在应用 UI 后方的 harness 无法请求该 UI 审批受保护的工具调用。部署只能组合一个无法与客户端交互的进程内应答器，或者按 unavailable 安全关闭。

## Decision

协议定义 `approval/request`，携带 `sessionId`、持久的 `approval/asked` 标识、`toolName`，以及可选的 `callId` 和 `reason`。结果包含一个 `ApprovalOutcome`。TypeScript 客户端提供通用的 `HarnessClientOptions.onRequest` 应答器，而不把 UI 策略硬编码进 SDK。Python 低层已有的 `next_request()` 与 `respond()` 原语已经与双向传输对称，无需增加协议专用 API。

JSON-RPC 服务器为自身创建的根 agent 及其进程内后代安装审批应答器。权限边界由 agent 所有权决定，而不是调用方提供的 session id；同一 Cordis 组合中外部 agent 的请求会继续交给下一个应答器。对于持有的请求，服务器将实时请求关联到已提交的 `approval/asked` 事件，防止并发复用同一标识，并携带审批的中止信号发送反向 JSON-RPC 请求。

该边界按安全关闭处理。客户端缺少处理器时返回 JSON-RPC method-not-found。传输请求被拒绝、outcome 非法或客户端断开时解析为 `unavailable`；等待被中止时解析为 `cancelled`。只有 `ApprovalOutcome` 封闭集合中的四个值能够返回审批服务。

此变更刻意只桥接实时审批等待，不会在进程重启后重建挂起的等待方。持久待审批发现与恢复需要独立的生命周期约定，以确保重新连接不会意外重复执行受保护操作。

## Verification

协议测试固定具名请求/结果类型与中止传播。TypeScript 客户端测试通过真实子进程传输证明：配置的应答器能够把结果返回运行时，缺失应答器会返回 method-not-found。服务器集成测试使用真实 agent、会话日志、模拟对话模型和审批服务，覆盖根与后代所有权、外部 agent 委托、持久 id 关联、非法响应、中止传播和安全关闭结果。

## Alternatives considered

**只在高层 SDK 暴露审批回调。** 这会把通用 JSON-RPC 客户端耦合到某一个当前运行时扩展，并让未来由服务器发起的交互缺少传输层接缝。`onRequest` 保持客户端通用，协议 map 则为已知方法保留类型。

**拦截 Cordis 组合中的所有审批。** 服务器插件可能与自身并不持有的 agent 共享上下文。认领这些请求会越过权限边界，并可能把无关审批路由到错误的外部客户端，因此所有权只从 SDK 创建的根节点传播给进程内子节点。

**生成第二个临时关联 id。** 审批服务在询问应答器之前已经提交稳定的请求标识。复用它可以直接关联 UI 决定与会话审计事件，不必增加一个竞争性的 id 命名空间。

**传输断开后继续等待。** 此时已没有客户端可以应答，无界等待还会阻止取消与关闭达到停稳。因此实时传输丢失返回 `unavailable`；持久恢复另行定义。

## Consequences

进程外 SDK 应用现在可以为自己持有的 agent 树展示并应答实时审批，而不会削弱进程内审批链。API 保持策略中立并按安全关闭处理。审批决定仍由现有审批服务持久审计，但在恢复约定落地前，未应答的交互仍无法跨越运行时进程丢失。
