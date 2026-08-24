# Agent Note: 持久化审批与工具操作续跑

Status: proposed

[English](2026-08-24-durable-approval-continuation.md) | 中文

## Problem

只要 Agent 进程仍然存活，审批请求就可以保持可回答；但等待回答的 JavaScript continuation 无法跨进程重启存活。持久化的 `approval/asked` 与 `approval/decided` 事件能够审计决策，却没有编码足以重建暂停工具调用的执行状态。

当前冷会话修复会有意关闭所有开放 turn。没有记录 `tool/call` 的工具调用会变成 `TOOL_NOT_STARTED`；已有调用记录但没有结果的调用会变成 `TOOL_OUTCOME_UNKNOWN`。工具调度器在 prepare 和审批之前记录 `tool/call`，因此“只是在等待审批时崩溃”与“外部副作用可能已经开始后崩溃”目前无法区分。单纯重放审批请求，要么没有 continuation 接收回答，要么会冒着把 mutation 执行两次的风险。

所以，冷审批恢复不能只是传输层功能。它需要一个由审批、工具派发、会话修复和 Agent loop 共享的持久化操作状态机。设计只能恢复确定尚未越过副作用边界的工作，并且必须为所有结果不明的情况保留当前的安全失败行为。

## Proposal

把持久化工具操作续跑作为可选的核心能力引入。可恢复的工具调用在同一个稳定操作身份下记录明确的阶段转换，并在跨越每个执行边界之前完成 flush。会话恢复在通用中断 turn 修复之前对这些事实分类，然后重建安全的 continuation，或者生成现有的中断结果。

持久记录表达语义状态，而不是序列化 Promise、回调或客户端 wire frame。在线审批请求只是该记录的投影。恢复后的客户端收到同一个审批身份并以幂等方式作答；Agent 从持久化的 assistant message 和工具事实中重建工具调用。

实现应继续拆成可独立审查的变更。已经分开的取消、双向审批传输、感知持久化的 SDK resume 和可信审批身份变更是前置条件。本提案获接受后，再用三个变更交付持久化续跑：操作事实与恢复词汇；Agent loop 续跑与副作用围栏；恢复后 SDK 审批投影及崩溃一致性测试。

### 持久化操作阶段

对可恢复调用，持久化一个由 session 与模型 `callId` 派生的操作身份，或等价的不透明 `OperationId`，并使其按以下语义阶段单调推进：

- `approval-pending`：审批审计请求已持久化，尚无决策，禁止派发。
- `approved`：允许决策已持久化，但工具执行尚未派发。
- `dispatched`：所有权可能已经进入工具或外部系统；缺少结果不再能证明重试安全。
- `result-committed`：规范工具结果或 mutation receipt 已持久化，必须重放而非重算。
- `cancelled`：取消在派发之前胜出，后续审批响应都不得启动工作。
- `outcome-unknown`：已经派发，但没有幂等 receipt 或结果能够确定其结局。

现有 assistant tool-call block 继续充当规划好的调用。阶段转换必须在相应的审批发布、派发或结果发布之前完成 flush。重复写入相同转换是幂等的；冲突或倒退转换安全失败。

`dispatched` 边界采取保守定义。工具可以提供更窄的持久化 provider receipt 契约，以稳定操作身份为 key，证明某个 effect 已经完成或安全地去重重试。没有该契约时，`dispatched` 后的恢复会生成 `TOOL_OUTCOME_UNKNOWN`，绝不自动再次调用工具。

### 恢复策略

冷加载先运行操作恢复，再由 `interruptedTurnClosers()` 修复尾部：

- `approval-pending` 使用原审批 id 重新发布可回答的审批投影。第一个持久化决定获胜；重复的相同回答返回现有决定，冲突回答被拒绝。
- `approved` 重建调用，并在重新检查取消状态与工具可恢复契约后派发一次。
- `dispatched` 仅在工具声明相关能力时查询幂等 receipt。找到 receipt 就把它提交为结果；不存在或不支持 receipt 时变成 `outcome-unknown`，不重试。
- `result-committed` 复用持久化结果，绝不再次执行操作。
- `cancelled` 撤回所有在线投影，并在不派发的情况下关闭调用。

不可恢复工具和旧日志继续沿用当前的中断 turn 修复行为。会话修复不能导入审批专属策略：核心 operation-recovery seam 对开放工具调用分类，审批插件只贡献使用该 seam 的审批事实和投影。

### 取消顺序

取消必须先持久化认领一个 `approval-pending` 或 `approved` 操作，再撤回其在线请求。一旦 `cancelled` 提交，任何审批回答、Agent resume、排队 prompt 或子任务都不能再把操作推进到 `dispatched`。如果 dispatch 已经提交，取消会继续传播到运行中的工具，但不会宣称外部 effect 已被回滚。

只有在恢复与在线 continuation 都不能再启动新工作以后，取消 API 才达到 quiescence。这保留了“停止本地执行”与“证明外部 mutation 已撤销”之间的区别。

### 客户端与 SDK 契约

现有 server-to-client 审批请求携带稳定审批 id。恢复后的投影还应标明它来自恢复，但不生成替代 id。响应在传输层继续通过 request id 关联，在语义层通过 approval id 关联。

重连可以重放 pending 投影，进程重启可以重建它，所以客户端必须容忍重复投递。客户端不会把原始 server-request frame 持久化或当作权威来源。只有决定完成持久化以后响应才被确认；在确认前断开连接，可以使用同一个审批 id 安全重试。

### 交付顺序

预期代码系列为七个可审查变更，外加本提案：

1. 可等待静止的 session mid-turn 取消。
2. 双向 server-to-client SDK 审批请求。
3. 首次访问时感知持久化的 SDK session resume。
4. 由服务生成并认证的审批派发身份。
5. 持久化工具操作阶段与恢复分类 seam。
6. Agent loop 续跑、取消围栏及幂等 receipt 集成。
7. 恢复后的 SDK 审批投影、幂等回答与端到端崩溃一致性测试。

前四个变更是安全的前置条件，并不声称已经支持冷审批恢复。第 5–7 个变更只有在维护者接受状态机方向后才开始，因为它们会改变核心 session 与工具语义。

## Alternatives considered

**持久化并重放 server-to-client 审批 frame。** 拒绝，因为 wire frame 不是可执行 continuation。它可能重新显示一个已死亡的问题，而原 Promise 与工具调用已经不存在。

**重启后重放用户 prompt 或重新运行模型。** 拒绝，因为模型可能选择不同的工具或参数，并可能重复已经完成的工作。它无法保持原调用身份或 exactly-once 边界。

**重试所有缺少持久化结果的工具调用。** 拒绝，因为在外部 mutation 之后、结果持久化之前崩溃会让结局不明。自动重试会把可用性能力变成数据损坏机制。

**序列化 JavaScript continuation。** 拒绝，因为 closure、插件状态、stream 与外部资源无法形成跨版本、跨进程稳定可移植的表示。

**把 `approval/asked` 和 `approval/decided` 当作完整恢复日志。** 拒绝，因为这些事件确定的是用户意图，而不是执行是否已经派发或其 effect 是否已提交。

**只在 StudyBuddy bridge 中实现恢复。** 当 StudyBuddy 自己拥有完整 operation-receipt 状态机时，这仍是可用的产品壳回退方案；但它会让通用 DSH SDK 和 Agent 语义继续不完整，不能诚实地认定 DSH 本身通过冷审批恢复资格。

**把所有 Agent turn 迁移到通用 workflow engine。** 本提案拒绝该方案，因为它会替换远超所需 continuation 边界的 Agent loop。窄的持久化 operation seam 可以保留现有 session 与插件架构。

## Acceptance criteria

- JSONL 与 SQLite 持久化都能恢复相同且稳定的 operation 和 approval 身份，不重复 `approval/asked` 或工具结果。
- 崩溃测试覆盖：审批发布前；`approval-pending` 已持久化但尚未送达；决定已持久化但尚未派发；dispatch intent 之后但工具进入之前；外部 effect 之后但结果提交之前；结果提交之后但 turn 完成之前。
- 等待审批或已批准但尚未派发的操作无需第二次模型调用即可恢复，并且最多派发一次。
- dispatch 后的操作绝不自动重试，除非声明的幂等/receipt 契约能够证明重试或结果恢复安全。
- 重复的相同审批回答具有幂等性，冲突回答安全失败，恢复请求保留原审批 id。
- 取消与审批响应、冷 resume、dispatch、子任务和进程关闭发生竞态；只要取消在 dispatch 前提交，就不能再启动新的模型请求或副作用。
- 对旧日志、不可恢复工具、损坏事实、未知版本和结果不明场景，通用中断 turn 修复仍然是回退路径。
- 恢复生成 provider-valid transcript，每个调用恰好一个工具结果，每个 turn 恰好一个终止边界。
- 测试使用真实持久化 session 以及进程销毁/重建；仅用 mock 重放审批不能认定功能合格。
- 每个变更都通过生成 API/event 文档、双语 Agent Note、typecheck、lint、coverage、snapshot、module-graph、build 与 package 门禁。

## Risks

**错误宣称 exactly-once。** 本地阶段记录无法证明外部服务实际做了什么。API 与文档必须表述为“有 receipt 支撑时去重”，其他情况继续使用 `outcome-unknown`。

**跨包耦合。** 审批、session repair、工具、SDK transport 与 Agent lifecycle 都会参与。保持 core seam 与审批解耦，并在 RFC 后用三个变更交付，可以限制依赖倒置与审查规模。

**破坏 provider transcript。** 在开放 step 内恢复可能重复或遗漏工具结果。恢复必须按持久调用身份重建，并在下一次模型请求前验证完整 transcript。

**取消竞态。** 回答、resume 与 cancel 可能并发到达。赢家由持久化单调转换决定，而不是内存中的执行顺序。

**旧日志歧义。** 操作阶段出现之前写入的日志不能被重新解释成可安全恢复。它们继续使用当前中断修复，而不是猜测。

**工具兼容压力。** 没有稳定幂等性或 receipt 查询的工具无法获得 exactly-once 恢复。能力声明让这些工具仍可使用，同时把限制显式化。
