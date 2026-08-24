# Agent Note: SDK 首次访问时恢复持久会话

Status: implemented

[English](2026-08-24-sdk-persistent-session-resume.md) | 中文

## Problem

SDK server 把进程内 session map 当作完整的存在性检查。运行时子进程退出后，后续进程收到相同 `sessionId` 时总会调用 `agents.create()`。组合了 session persistence 时，这会与已存储标识冲突，或者无法恢复会话历史，因此稳定的 SDK session id 实际上不能构成重启边界。

## Decision

服务器在首次 `session/prompt` 时按需打开会话。组合了 `sessionPersistence` 时，它会对后端已经物化的 session 标识建立一次快照。已有标识通过 `agents.resume()` 打开；不存在的标识通过 `agents.create()` 打开。服务器把每个成功打开的标识加入快照，并保留已有的按 id 合并并发创建机制，因此并发的首次提示词仍只会发布一个活动 agent。

采用一次快照是刻意的。DSH persistence 对每个 session 只允许一个活动所有者，不支持另一个进程在活动运行时背后添加 session。为每个新的 SDK id 重复列举，会让每次首次提示词承担不断增长的元数据扫描成本，却不能建立一项受支持的并发保证。初次列举失败会继续作为运行时失败，而不是在持久状态未知时静默创建。

恢复的会话保留其持久 header、事件历史和 persistence 修复结果。当前 SDK 初始化仍为 agent 提供活动 provider、model 和可选输出上限；这与普通 DSH resume 一致：新的 loop 实例持有当前路由，同时从日志重建保留的请求状态。没有持久化服务时，行为仍然只在内存中创建。

此变更能够恢复已平衡或已经崩溃修复的 session，但不会复活在开放 turn 中死亡的 JavaScript continuation。尤其是，未应答审批经过 persistence 修复后仍属于一个已经 interrupted 的 turn。恢复该交互，并决定其受保护工具调用是否可以继续，需要独立的持久 continuation 约定。

## Verification

SDK server 集成测试启动真实 JSONL 持久运行时，完成并 flush 一个 turn，释放整个进程上下文，再在同一 persistence root 上挂载全新的运行时并提示相同 id。第二次模型请求必须同时包含重启前和重启后的用户内容，恢复的 session 必须包含两个 turn。既有测试继续固定并发首次访问合并、创建失败重试、新会话相对 cwd 解析、teardown、取消、审批和 provider 路由。

## Alternatives considered

**要求显式的 `session/resume` 协议方法。** 现有 `session/prompt` 已经承诺按稳定 id 惰性打开，两个高层 SDK 也会跨 run 复用该 id。让调用方了解后端是否存在 artifact，会把 persistence inventory 泄漏进协议，并在探测与打开之间制造竞态。

**先尝试 `agents.resume()`，再捕获“not found”。** persistence seam 没有公开带类型的 not-found 错误。匹配错误文本可能把损坏或后端故障误分类，随后在运行时未能验证的状态之上创建。带类型的 `list()` inventory 可以保持故障类别独立。

**每遇到未知 id 都调用 `list()`。** 在一个运行时生命周期中，persistence 采用单所有者模型，因此外部新增不受支持。重复扫描只会增加成本，无法关闭有效竞态；一次快照加本地物化 id 才与该模型匹配。

**让 SDK server 强制要求 persistence。** 自定义组合可能刻意运行临时自动化。可选发现保留这种用途，同时使内置持久组合具备重启安全性。

## Consequences

已经物化的 SDK session id 现在能够跨运行时子进程替换存活，并通过公开 agent factory 恢复，而不会与自身 artifact 冲突。临时与持久组合保持同一协议 API。该边界恢复持久历史，而不是进程内 Promise 栈；持久审批 continuation 仍是独立工作。
