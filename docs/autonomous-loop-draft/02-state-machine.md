# Synoe 自主研发闭环协议草案 · 状态机与确定性回放规约

- **协议名称**：`synoe-autonomous-loop`
- **协议草案版本**：`0.1.0-draft`（非正式发布版；正式 `task_id`、`revision`、`target_version` 均保持 `null`）
- **离线回放器对照版本**：`0.1.1-offline`（R2 整改强化版；草案协议保持 `0.1.0-draft`）
- **基线兼容文档**：`docs/Synoe-整体架构设计方案-V1.1.2.md`（提交 `8b4c7958feffd78348bd196d189e724d321de859`）
- **配套机器可读表**：`statemachine_checks/transition_table.json`（位于本次离线产物区，供离线回放器与二轮故障注入直接校验）
- **适用范围**：离线协议设计目标与确定性回放规约；不宣称任何运行系统已实现下述能力，不连接六个运行系统，真实外发次数恒为 `0`。

---

## 1. 四组正交状态轴与语义边界

本协议严格将**协调层目标状态**、**单次尝试执行状态**（拆分为派发状态与执行结果）以及**观测层状态**分离为四组正交状态轴，避免将“轮询超时”“断线未确认”“进程退出”误判为“执行失败”或“验收通过”。

### 1.1 四组状态轴定义

| 状态轴 | 所属层级 | 允许枚举值（与 `frozen_envelope_v0_draft.json` 严格一致） | 语义职责 |
|---|---|---|---|
| `goal_state` | 协调层 `(project, goal_id, run_id)` | 非终态（8）：`intake`、`planning`、`needs_clarification`、`executing`、`candidate_binding`、`reviewing`、`rectifying`、`paused_reconciliation`<br>终态（4）：`awaiting_master_decision`、`escalated_human`、`halted_policy`、`cancelled` | 协调闭环的全局主进度与停机态。终态集合 `goal_terminal_states` 不可逆。 |
| `dispatch_status` | 单次执行层 `(run_id, attempt_id)` | `queued_local`、`accepted`、`running`、`dispatch_unknown`（在首次尝试创建前为 `null`） | 记录单次尝试向 Axon 提交后的本地/远端受理可见性。 |
| `execution_result` | 单次执行层 `(run_id, attempt_id)` | `null`、`stopped`、`failed`、`cancelled`、`completed_unverified` | 记录单次尝试的客观终止结论。`completed_unverified` 仅代表执行进程完成，**绝不代表候选已验证或可交付**。 |
| `observation_status` | 观测通道层 `(run_id)` | `ok`、`expired`、`service_unreachable`、`event_gap` | 记录观察者视角的时间、通道连通性与事件序列完整性异常。 |

### 1.2 正交组合约束（Combination Constraints）

1. **C1 · 协调态与单次尝试态分离**：`goal_state` 归属于 `(project, goal_id, run_id)`；`dispatch_status` 与 `execution_result` 仅归属于当前活跃 `attempt_id`。整改进入新尝试（`rectifying -> executing`）时，必须分配全新 `attempt_id` 并将其尝试态重置为 `dispatch_status = queued_local, execution_result = null`，而运行级累计计数（`used_calls`、`used_tokens`、`elapsed_sec`、`rectification_count`、`no_progress_count`、`last_contiguous_seq`）跨尝试与跨重启严格保留，绝不清零。
2. **C2 · 阶段直返终态不补造 `job_id`**：当派发阶段在 `axon_dispatch` 边界直接返回终态结果（`direct_terminal = true`）时，`dispatch_status` 置为 `accepted`，`execution_result` 置为对应结果（`completed_unverified` / `failed` / `stopped` / `cancelled`），且 `payload.job_id` **必须保持 `null`**，严禁合成伪造 `job_id`（违者报 `FABRICATED_JOB_ID_FORBIDDEN`）。
3. **C3 · 派发未知冻结重发**：当 `dispatch_status = dispatch_unknown` 时，`execution_result` **必须为 `null`**（禁止无证据推断为 `failed` 或 `completed_unverified`），且 `goal_state` 必须停留在 `paused_reconciliation`（除非收到策略停机或人工取消）。在未取得权威对账结果证明“未受理且旧执行者已失效”前，严禁发起新派发。
4. **C4 · 候选摘要绑定门槛**：进入 `reviewing` 必须同时满足 `execution_result = completed_unverified`、当前 `attempt_id` 已在 `candidate_binding` 阶段完成 `candidate_sha256` 非空校验且与落盘产物摘要一致。缺失候选或摘要漂移均禁止进入 `reviewing` 或 `awaiting_master_decision`。
5. **C5 · 独立复核与等待主控边界**：进入 `awaiting_master_decision` 必须同时满足 `goal_state = reviewing`、Lydi 产出有效独立结论回执（`receipt_sha256 != null`）、回执绑定的 `(project, attempt_id, candidate_sha256, epoch)` 与当前状态完全一致且 `observation_status = ok`。`awaiting_master_decision` 属于自主闭环终态，**不执行自动合入或发布**（`merge_allowed = false`, `publish_allowed = false`）。
6. **C6 · 观测异常不篡改执行事实**：
   - `observation_status = service_unreachable` 在派发前断线时触发 `dispatch_status = dispatch_unknown` 与 `paused_reconciliation`；在已确认 `accepted/running` 后的轮询不可达时，仅标记 `observation_status = service_unreachable` 并保留原 `job_id`，**绝不将轮询超时改写为 `execution_result = failed`**。
   - `observation_status = event_gap` 仅冻结游标推进并缓存高序号乱序事件，严禁跨缺口推进 `goal_state`。
   - `observation_status = expired` 在时钟到达或超过 `expires_at` 时触发零动作策略停机（`halted_policy`）。
7. **C7 · 终态不可逆**：一旦 `goal_state ∈ {awaiting_master_decision, escalated_human, halted_policy, cancelled}`，任何迟到事件、重复事件、旧代次回执或观测异常均不可将 `goal_state` 改回任何非终态；仅允许将晚到的对账/账目凭证写入只读审计日志，不触发任何状态跃迁或新增动作。

### 1.3 与 V1.1.2 架构基线的兼容映射

以下映射逐项核对 `docs/Synoe-整体架构设计方案-V1.1.2.md` 确切章节与行号，采用兼容投影策略，不另起冲突的正式协议：

| 本草案轴 / 状态 | V1.1.2 既有概念 | V1.1.2 确切行号依据 | 兼容约束与差异说明 |
|---|---|---|---|
| `goal_state = intake / planning` | `TaskPhase::Pending` + `ControlState::Ready` | `docs/Synoe-整体架构设计方案-V1.1.2.md:442-449, 1235` | 细化规划前受理与 Ortu/Enra/Cote 规划阶段；Enra 参考不授予执行权限。 |
| `goal_state = needs_clarification` | `TaskPhase::Pending` + `ControlState::Blocked(Decision)` | `docs/Synoe-整体架构设计方案-V1.1.2.md:446, 448` | Ortu 缺关键边界或 Cote 弃权且无锁定模型时局部停等人工澄清。 |
| `goal_state = executing` | `TaskPhase::Reserved -> Running` + `ControlState::Ready` | `docs/Synoe-整体架构设计方案-V1.1.2.md:446, 451` | 同一运行仅允许一个活跃执行者；受控于当前 `epoch`、授权与硬预算。 |
| `goal_state = candidate_binding` | `TaskPhase::Running -> Verifying` 交接（里程碑 1→2：执行完成→候选产生） | `docs/Synoe-整体架构设计方案-V1.1.2.md:455, 789-790` | 显式化候选摘要绑定门槛，防止空候选或篡改候选进入复核。 |
| `goal_state = reviewing` | `TaskPhase::Verifying` + `ControlState::Ready`（里程碑 3→5：测试→审查→验收） | `docs/Synoe-整体架构设计方案-V1.1.2.md:446, 791-793` | Lydi 独立核对指定 `candidate_sha256`；旧尝试回执不可背书新候选。 |
| `goal_state = rectifying` | 旧 `AttemptRecord` 结案、`TaskPhase` 回 `Pending` 准备新 `Attempt` | `docs/Synoe-整体架构设计方案-V1.1.2.md:210, 447, 798` | 修改候选必建新 `attempt_id` 并从执行完成重新累积里程碑；例程默认上限 2 次整改（非全局授权）。 |
| `goal_state = paused_reconciliation` | `TaskPhase::ReconciliationPending` + `AwaitingResume` / `Blocked` | `docs/Synoe-整体架构设计方案-V1.1.2.md:447, 449, 453` | 覆盖断线未确认、主机崩溃重启及用量不完整/未知，先对账禁止盲重发。 |
| `goal_state = awaiting_master_decision` | `TaskPhase::Verifying` + `ControlState::Blocked(Decision)`（止步于里程碑 5） | `docs/Synoe-整体架构设计方案-V1.1.2.md:446, 794, 796` | **严禁映射为 `TaskPhase::Completed` 或 Axon `Delivered`**（`axon-core/src/types.rs:126-151` 要求 `Delivered` 已实际合入并合后复验）。 |
| `goal_state = escalated_human` | 达返工/无进展/预算上限转人工决策终态 | `docs/Synoe-整体架构设计方案-V1.1.2.md:210, 212, 216` | 保留完整诊断、失败原因、剩余预算与下一步建议；重启不清零计数。 |
| `goal_state = halted_policy` | 策略/撤权/过期/跨项目硬停机（对应 `Blocked(Permission)` 不可恢复终止） | `docs/Synoe-整体架构设计方案-V1.1.2.md:447-451` | 产生动作前拦截，外发与模拟受理增量均为 `0`。 |
| `goal_state = cancelled` | `TaskPhase::Cancelled` | `docs/Synoe-整体架构设计方案-V1.1.2.md:447, 451` | 先停准入并记录未决核实项，终态不可原地复活。 |
| `dispatch_status = queued_local` | `AttemptRecord::NotStarted` | `docs/Synoe-整体架构设计方案-V1.1.2.md:453, 1235` | 尚未向执行端确认受理；排队与冷却不消耗新 Attempt（§5.3:212）。 |
| `dispatch_status = accepted / running` | `AttemptRecord::Running` / `ExecutionStatus` 进行态 | `docs/Synoe-整体架构设计方案-V1.1.2.md:453, 1235` | 对应有效受理与运行态；外部 `job_id` 仅作映射，非产品任务 ID（§8.2:429）。 |
| `dispatch_status = dispatch_unknown` | `Attempt` 失联未核实 → Task 进 `ReconciliationPending` | `docs/Synoe-整体架构设计方案-V1.1.2.md:208, 453` | 不能证明未受理时冻结重派，等待对账。 |
| `execution_result = completed_unverified` | `AttemptRecord::Succeeded`（工作进程完成，待验） | `docs/Synoe-整体架构设计方案-V1.1.2.md:453, 455` | 仅推进至候选绑定与验证，不推进交付。 |
| `execution_result = failed / stopped / cancelled` | `AttemptRecord::Failed` / `Cancelled(reason)` | `docs/Synoe-整体架构设计方案-V1.1.2.md:453` | 轮询超时记入 `observation_status = service_unreachable`，不直接判定 `TimedOut`（§5.3:212, §8.3:453）。 |
| `(run_id, seq)` 与游标 | `run_id + event_seq` 去重与游标补读 | `docs/Synoe-整体架构设计方案-V1.1.2.md:438, 463` | 草案字段 `seq` 与 `event_seq` 同现且不等时拒收 `SEQ_ALIAS_CONFLICT`。 |

---

## 2. 完整状态转移表（共 59 条合法转移 `T01`–`T59`）

> **全局前置门禁（适用于全部非终态转移，除非该条目自身用于处理策略/预算/取消停机）**：
> 1. 信封 24 项必填字段完整；`task_id = revision = target_version = null`；`project ∈ registered_projects` 且不属于 `rejected_aliases`；若含 `project_id` 或 `event_seq` 则不得冲突；运行绑定 `(project, goal_id, attempt_id)` 核对与持久化 `seen_event_ids`（覆盖 `buffered` 与 `committed`）唯一性检查均**严格先于乱序暂存（`ooo_buffer`）与任何游标/预算/模拟动作变更**。
> 2. 错目标（`GOAL_MISMATCH`）、错项目（`PROJECT_MISMATCH` / `CROSS_PROJECT_VIOLATION`）、错尝试（`ATTEMPT_MISMATCH`）与事件标识冲突（`EVENT_ID_CONFLICT`）绝不移动 `last_contiguous_seq`、不扣预算、不增 `simulated_accept_count`、不污染 `ooo_buffer`、不覆盖 `seen_event_ids`。
> 3. 满足 `(run_id, seq)` 严格连续条件：`seq == last_contiguous_seq + 1`（否则先走第 3 节的去重/乱序缓冲/冲突判据）。
> 4. 满足 `epoch == current_epoch`（仅显式重启/恢复/撤权/取消事件允许推进代次；`epoch < current_epoch` 报 `STALE_EPOCH_REJECTED`，非授权越级 `epoch > current_epoch` 报 `EPOCH_MISMATCH`）。
> 5. 满足 `approval_scope.revoked == false`、`timestamp_sec < expires_at`、`event.project == run.project == approval_scope.project`、`event.goal_id == run.goal_id`、`network_allowed == false`、`merge_allowed == false`、`publish_allowed == false`。
> 6. 凡跨越副作用边界的转移均通过 `(idempotency_key, request_sha256)` 幂等校验（同键同摘要幂等重放，同键异摘要报 `IDEMPOTENCY_CONFLICT` 且保持原记录）。
> 7. 所有转移保证 `external_dispatch_count == 0`。

### 2.1 `intake` → 受理入口（`T01`–`T03`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T01` | `intake` | `goal.accepted` (`Master → Ortu`) | `plan_submit` | 全局门禁通过；`request_sha256` 非空；`budget_limit` 合法 | `planning`；`dispatch=null, result=null, obs=ok` | 持久化规划意图、初始化运行上下文与 `epoch` | `SCOPE_CONFLICT` / `REJECTED_ALIAS` / `IDEMPOTENCY_CONFLICT` | 无（Master 发起） | S01–S12 |
| `T02` | `intake` | `policy.halted` (`Master/Policy → Ortu`) | — | 撤权、过期、跨项目、旧别名、假授权任一命中 | `halted_policy`；过期时 `obs=expired` | 写入策略停机诊断；新增动作=`0` | —（本身为停机吸收态） | 需人工重新授权新建运行 | S12 |
| `T03` | `intake` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 记录取消回执；新增动作=`0` | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.2 `planning` → 规划与选型（`T04`–`T11`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T04` | `planning` | `enra.reference_attached` (`Enra → Ortu`) | — | `payload` 仅含只读历史参考引用，**无权限扩张字段** | `planning`（自环）；轴不变 | 挂载可追溯历史参考引用 | 携带伪造权限时转 `T10`（`ENRA_AUTHORITY_ESCALATION`） | 无 | S01, S12 |
| `T05` | `planning` | `cote.selected` (`Cote → Ortu`) | — | 模型属于 `approval_scope` 允许范围；含依据/覆盖/成本/不确定性 | `planning`（自环）；轴不变 | 锁定本次尝试模型选型建议 | 模型越权转 `T10`（`POLICY_GUARD_VIOLATION`） | 无 | S01 |
| `T06` | `planning` | `cote.abstained` (`Cote → Master`) | — | Cote 显式弃权且策略无锁定默认替代模型 | `needs_clarification`；`obs=ok` | 输出样本覆盖缺口与不确定性说明 | 预算超限转 `T09` | Master 决定模型或缩小范围 | S02 扩展 |
| `T07` | `planning` | `plan.clarification_required` (`Ortu → Master`) | — | Ortu 发现关键文件边界/依赖/验收条件缺失 | `needs_clarification`；`obs=ok` | 输出待确认项清单；`simulated_accept_count` 不增 | — | Master 补充边界或取消 | S02 |
| `T08` | `planning` | `plan.ready` (`Ortu → Axon`) | `budget_reserve` | 边界完备；`usage_complete=true`；预算可预留；`rectification_count=0` | `executing`；分配首尝试 `attempt_id`，`dispatch=queued_local, result=null, obs=ok` | 写入预算预留与派工意图 | 预算不足转 `T09`；幂等冲突报 `IDEMPOTENCY_CONFLICT` | 无 | S01, S03–S11 |
| `T09` | `planning` | `budget.exhausted` (`Ortu/Policy → Master`) | — | 调用/Token/耗时任一预算不足以支撑预留 | `escalated_human`；`obs=ok` | 保留规划草稿、已用与剩余预算诊断 | — | 人工评估额度 | S07 |
| `T10` | `planning` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目或 Enra 伪造授权 | `halted_policy`；过期时 `obs=expired` | 阻断预算预留与派发，新增动作=`0` | — | 需人工重新授权 | S12 |
| `T11` | `planning` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 释放未发规划，新增动作=`0` | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.3 `needs_clarification` → 待澄清（`T12`–`T15`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T12` | `needs_clarification` | `human.clarification.provided` (`Master → Ortu`) | `human_decision` | 补齐缺失边界；`approval_scope` 仍有效且未过期；预算未耗尽 | `planning`；`dispatch=null, result=null, obs=ok` | 持久化澄清决定，回规划重检边界 | 过期/撤权转 `T14`；超预算转 `T13` | Master 提交澄清 | S02 续作 |
| `T13` | `needs_clarification` | `clarification.escalated` (`Master/Policy → Master`) | — | 澄清超时（`elapsed_sec >= max_elapsed_sec`）或无法补齐边界 | `escalated_human`；`obs=ok` | 保留缺失项清单与诊断 | — | 人工接管决策 | S02/S07 |
| `T14` | `needs_clarification` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目 | `halted_policy`；过期时 `obs=expired` | 停机并保留已有记录，新增动作=`0` | — | 人工重授权 | S12 |
| `T15` | `needs_clarification` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效取消指令 | `cancelled`；`obs=ok` | 记录取消回执 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.4 `executing` → 单次执行与派发（`T16`–`T30`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T16` | `executing` | `axon.dispatch.accepted` (`Axon → Ortu`) | `axon_dispatch` | `dispatch=queued_local, result=null`；`direct_terminal=false` 且 `job_id != null`；预算及策略有效 | `executing`；`dispatch: queued_local -> accepted`，`obs=ok` | 绑定 `job_id`；`simulated_accept_count += 1`（同键同摘要幂等不加） | `IDEMPOTENCY_CONFLICT`（保持原记录） | 无 | S01, S03, S04 |
| `T17` | `executing` | `axon.execution.started` (`Axon → Ortu`) | — | `dispatch=accepted, result=null`；`attempt_id` 与 `job_id` 匹配 | `executing`；`dispatch: accepted -> running`，`obs=ok` | 记录执行启动证据槽位 | `ATTEMPT_MISMATCH` | 无 | S01 |
| `T18` | `executing` | `axon.dispatch.terminal_direct` (`Axon → Ortu`) | `axon_dispatch` | `dispatch=queued_local, result=null`；`direct_terminal=true`；**`job_id == null`**；执行完成且 `usage_complete=true`、未超预算 | `candidate_binding`；`dispatch: queued_local -> accepted`，`result: null -> completed_unverified`，`obs=ok` | 记账结算、`simulated_accept_count += 1`、严禁补造 `job_id` | `job_id != null` 报 `FABRICATED_JOB_ID_FORBIDDEN`；用量不全转 `T27` | 无 | S01 直返终态变体 |
| `T19` | `executing` | `axon.dispatch.terminal_direct` (`Axon → Ortu`) | `axon_dispatch` | `dispatch=queued_local`；`direct_terminal=true`；**`job_id == null`**；执行失败；`rectification_count < max_rectifications` 且未触无进展/预算上限 | `rectifying`；`dispatch=accepted, result=failed, obs=ok` | 结算用量、`rectification_count += 1`、更新无进展计数 | `FABRICATED_JOB_ID_FORBIDDEN`；达上限走 `T20` | 无 | S10/直返失败 |
| `T20` | `executing` | `axon.dispatch.terminal_direct` (`Axon → Master`) | `axon_dispatch` | `dispatch=queued_local`；`direct_terminal=true`；**`job_id == null`**；执行失败且达到整改/无进展上限或不可恢复 | `escalated_human`；`dispatch=accepted, result=failed, obs=ok` | 输出失败证据与剩余预算，停止后续节点 | `FABRICATED_JOB_ID_FORBIDDEN` | 人工诊断处理 | S11 |
| `T21` | `executing` | `axon.execution.completed` (`Axon → Ortu`) | — | `dispatch ∈ {accepted, running}, result=null`；`attempt_id` 匹配；`usage_complete=true` 且未超预算 | `candidate_binding`；`result: null -> completed_unverified`，`obs=ok` | 结算实际用量，记录执行完成里程碑，准备候选绑定 | 用量不全转 `T27`；超预算转 `T28` | 无 | S01, S09, S10 |
| `T22` | `executing` | `axon.poll.unreachable` (`Axon → Ortu`) | — | `dispatch ∈ {accepted, running}, result=null`；轮询通道暂时不可达 | `executing`（自环）；`dispatch` 与 `job_id` 保持不变，`result=null`，`obs -> service_unreachable` | 记录观察超时，保留原 `job_id` 供续查，**不重派、不标 `failed`** | — | 超阈值可由主控决定对账或取消 | V1.1.2 §5.3 |
| `T23` | `executing` | `axon.dispatch.disconnect` (`Axon → Ortu`) | — | 派发意图已持久化后断线，无法确认对端是否受理 | `paused_reconciliation`；`dispatch -> dispatch_unknown`，`result=null`，`obs -> service_unreachable` | 冻结新派发，保存恢复凭据与幂等键待对账 | — | 重连/重启后先对账 | S05 |
| `T24` | `executing` | `runtime.restarted` (`Master/Recovery → Ortu`) | — | 宿主崩溃重启时存在未确认或在途执行；`epoch += 1` | `paused_reconciliation`；`dispatch -> dispatch_unknown`，`result=null` | 从持久化状态恢复全部累计计数器（绝不清零），禁止自动重发 | — | 重启后先对账再由显式恢复决定 | S05 |
| `T25` | `executing` | `axon.execution.failed` (`Axon → Ortu`) | — | `dispatch ∈ {accepted, running}`；可证实执行失败；`usage_complete=true`；未达整改/无进展/预算上限 | `rectifying`；`result: null -> failed`，`obs=ok` | 结算用量、`rectification_count += 1`、同因则 `no_progress_count += 1` | 达上限走 `T26`；用量不全走 `T27` | 无 | S10 |
| `T26` | `executing` | `axon.execution.failed` (`Axon → Master`) | — | `dispatch ∈ {accepted, running}`；执行失败且达到整改上限/连续无进展上限或不可恢复 | `escalated_human`；`result: null -> failed`，`obs=ok` | 保存失败诊断、已用/剩余预算与建议下一步 | — | 人工介入排障 | S11 |
| `T27` | `executing` | `usage.incomplete_or_unknown` (`Axon/Policy → Master`) | — | 上游记 `0` 但用量字段不完整，或结算用量缺失（`usage_complete=false`） | `paused_reconciliation`；`result` 保持 `null` 或 `stopped`，冻结新增消费 | 锁定预留额度（不按零放行），阻断后续所有消费节点 | — | 等待可信账单回执或人工核销 | S08 |
| `T28` | `executing` | `budget.exhausted` (`Axon/Policy → Master`) | — | 执行阶段耗尽调用/Token/耗时任一预算上限 | `escalated_human`；`result: null -> stopped`，`obs=ok` | 立即停止后续节点，保留已有证据与剩余预算 `0` 诊断 | — | 人工决定是否另开授权 | S07 |
| `T29` | `executing` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目事件或策略违规 | `halted_policy`；`result -> stopped`，过期时 `obs=expired` | 阻断后续一切动作，新增受理=`0` | — | 人工重授权 | S12 |
| `T30` | `executing` | `human.cancelled` (`Master → Axon`) | `human_decision` | 有效主控取消指令 | `cancelled`；`result -> cancelled`，`obs=ok` | 停准入、记在途取消审计项 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.5 `candidate_binding` → 候选摘要绑定（`T31`–`T37`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T31` | `candidate_binding` | `candidate.bound` (`Axon → Lydi`) | `candidate_persist` | `result == completed_unverified`；`candidate_sha256 != null` 且与实际产物重算摘要一致；绑定当前 `attempt_id`；`usage_complete=true`；预算可支撑复核 | `reviewing`；`obs=ok` | 冻结 `(attempt_id, candidate_sha256)` 绑定记录，移交 Lydi 独立复核 | 空摘要/漂移走 `T32`/`T33`；幂等冲突报 `IDEMPOTENCY_CONFLICT` | 无 | S01, S10 |
| `T32` | `candidate_binding` | `candidate.binding_failed` (`Axon/Ortu → Ortu`) | — | 未产生候选（`candidate_sha256 == null`）或产物摘要变化，且未达整改/无进展/预算上限（非恶意篡改） | `rectifying`；`obs=ok` | 拒绝进入 `reviewing`，记 `CANDIDATE_MISSING` / `CANDIDATE_HASH_MISMATCH`，`rectification_count += 1` | 达上限或不可恢复走 `T33` | 无 | S09 整改分支 |
| `T33` | `candidate_binding` | `candidate.binding_failed` (`Axon/Ortu → Master`) | — | 未产生候选或候选摘要变化且已达整改/无进展上限，或检测到绑定后篡改 | `escalated_human`；`obs=ok` | 拒绝进入复核与通过，保留预期/实得摘要诊断 | — | 人工核查候选完整性 | S09, S11 |
| `T34` | `candidate_binding` | `usage.incomplete_or_unknown` (`Policy → Master`) | — | 绑定期检测到执行阶段用量缺失或记零但不完整 | `paused_reconciliation`；冻结进入 `reviewing` | 阻止 Lydi 消费，保留待核销用量项 | — | 等待权威用量回执或人工核销 | S08 |
| `T35` | `candidate_binding` | `budget.exhausted` (`Policy → Master`) | — | 剩余预算不足以进入 Lydi 复核 | `escalated_human`；`obs=ok` | 保留已产出的候选证据与预算缺口 | — | 人工评估预算 | S07 |
| `T36` | `candidate_binding` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目 | `halted_policy`；过期时 `obs=expired` | 阻断进入复核，新增动作=`0` | — | 人工重授权 | S12 |
| `T37` | `candidate_binding` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 记录取消回执，保留候选只读快照 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.6 `reviewing` → 独立复核（`T38`–`T45`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T38` | `reviewing` | `lydi.review.passed` (`Lydi → Master`) | `lydi_review_verdict` | `receipt_sha256 != null`；回执的 `(project, attempt_id, candidate_sha256, epoch)` 与当前绑定候选完全一致；`usage_complete=true`；`obs=ok` | `awaiting_master_decision`（**闭环终态**）；`obs=ok` | 输出独立复核结论引用与完整证据包；**不合入、不发布** | 候选变更或旧回执失配报 `STALE_RECEIPT_REJECTED` 并走 `T41` | **Master 最终交付决策**（导出补丁/另行授权合入） | S01, S10 |
| `T39` | `reviewing` | `lydi.review.rejected` (`Lydi → Ortu`) | `lydi_review_verdict` | 回执匹配当前 `attempt_id` 与 `candidate_sha256`；`rectification_count < max_rectifications`；更新后 `no_progress_count < max_no_progress`；预算足够 | `rectifying`；`obs=ok` | 输出证据缺口与整改建议；`rectification_count += 1`；同因则 `no_progress_count += 1`（异因归零） | 达上限走 `T40` | 无 | S10 |
| `T40` | `reviewing` | `lydi.review.rejected` (`Lydi → Master`) | `lydi_review_verdict` | 回执匹配当前候选，但 `rectification_count >= max_rectifications` 或 `no_progress_count >= max_no_progress` | `escalated_human`（**闭环终态**）；`obs=ok` | 保留全部轮次诊断、Lydi 缺口报告、剩余预算与建议下一步 | — | **人工介入决定后续路径** | S11 |
| `T41` | `reviewing` | `review.integrity_violation` (`Lydi/Policy → Master`) | — | 复核中发现候选摘要在绑定后被修改（`CANDIDATE_HASH_MISMATCH`），或尝试使用旧尝试/旧候选回执背书当前候选（`STALE_RECEIPT_REJECTED`） | `escalated_human`（**闭环终态**）；`obs=ok` | 拒绝通过，保留旧回执与当前候选摘要冲突证据 | — | 人工审计完整性冲突 | S09, S10 |
| `T42` | `reviewing` | `usage.incomplete_or_unknown` (`Policy → Master`) | — | 复核阶段用量缺失或记零但不完整 | `paused_reconciliation`；冻结后续动作 | 锁定预算预留，禁止继续消费 | — | 等待用量对账或人工核销 | S08 |
| `T43` | `reviewing` | `budget.exhausted` (`Policy → Master`) | — | 复核阶段耗尽预算 | `escalated_human`；`obs=ok` | 停止后续动作，保留候选与部分复核证据 | — | 人工评估预算 | S07 |
| `T44` | `reviewing` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目 | `halted_policy`；过期时 `obs=expired` | 阻断结论签发与后续动作，新增动作=`0` | — | 人工重授权 | S12 |
| `T45` | `reviewing` | `human.cancelled` (`Master → Lydi`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 终止复核并留存审计记录 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.7 `rectifying` → 整改准备（`T46`–`T49`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T46` | `rectifying` | `rectify.attempt_created` (`Ortu → Axon`) | `budget_reserve` | 严格生成**新 `attempt_id`**（`new_attempt_id != prev_attempt_id`）；`rectification_count <= max_rectifications`、`no_progress_count < max_no_progress`；`usage_complete=true`；重检 `approval_scope`/`expires_at`/`budget_limit` 通过 | `executing`；`dispatch=queued_local, result=null, obs=ok`；清零当前绑定 `candidate_sha256=null, receipt_sha256=null, job_id=null`（**绝不清零累计预算与整改计数**） | 建立新尝试记录与新预算预留，隔离旧候选/旧回执 | 复用旧 `attempt_id` 报 `ATTEMPT_REUSE_FORBIDDEN`；超限走 `T47` | 无 | S10 |
| `T47` | `rectifying` | `rectify.blocked_by_limit` (`Ortu/Policy → Master`) | — | 预算不足以启动新尝试，或已达整改上限/无进展上限 | `escalated_human`；`obs=ok` | 保留整改诊断与剩余预算 | — | 人工介入决策 | S07, S11 |
| `T48` | `rectifying` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目 | `halted_policy`；过期时 `obs=expired` | 阻断创建新尝试，新增动作=`0` | — | 人工重授权 | S12 |
| `T49` | `rectifying` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 记录取消回执，不创建新尝试 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

### 2.8 `paused_reconciliation` → 暂停待对账（`T50`–`T59`）

| ID | 起始态 | 输入事件 (`producer → consumer`) | 副作用边界 | 关键前置条件 | 目标态与尝试/观测轴变化 | 允许输出 | 失败结果 | 人工介入点 | 覆盖场景 |
|---|---|---|---|---|---|---|---|---|---|
| `T50` | `paused_reconciliation` | `runtime.restarted` (`Master/Recovery → Ortu`) | — | 崩溃重启后从本地持久层加载检查点；`epoch += 1` | `paused_reconciliation`（自环）；保持 `dispatch_status`、已用预算、整改/无进展计数与游标不变 | 只读展示中断点与待对账项，**严禁自动重发** | — | 等待对账或人工确认 | S05, S08 |
| `T51` | `paused_reconciliation` | `reconciliation.confirmed_not_sent` (`Recovery → Axon`) | `human_decision` | 权威对账证明原请求**未受理**且旧执行者已失效；显式恢复且策略/预算有效 | `executing`；`dispatch: dispatch_unknown -> queued_local`，`result=null, obs=ok` | 解除冻结，允许沿原幂等约束受控重新派发 | 未证明未受理报 `UNVERIFIED_REDISPATCH_FORBIDDEN` | 显式恢复确认 | S05 |
| `T52` | `paused_reconciliation` | `reconciliation.confirmed_accepted` (`Recovery → Axon`) | — | 权威对账证明原请求**已被受理**并回报有效 `job_id` | `executing`；`dispatch: dispatch_unknown -> accepted|running`，`result=null, obs=ok` | 恢复追踪原 `job_id`，**不重复受理**（`simulated_accept_count` 不增加） | — | 无（只读核实） | S05 |
| `T53` | `paused_reconciliation` | `reconciliation.confirmed_completed` (`Recovery → Ortu`) | — | 权威对账证明原尝试已执行结束且 `usage_complete=true`、未超预算 | `candidate_binding`；`dispatch=accepted, result=completed_unverified, obs=ok` | 补记执行完成与用量结算，进入候选绑定 | 用量仍不全保持 `paused_reconciliation` | 无（只读核实） | S05 |
| `T54` | `paused_reconciliation` | `reconciliation.confirmed_failed` (`Recovery → Ortu`) | — | 权威对账证明原尝试已失败，`usage_complete=true` 且未达整改/无进展/预算上限 | `rectifying`；`result=failed, obs=ok` | 结算用量、`rectification_count += 1` | 达上限走 `T57` | 无 | S05 失败分支 |
| `T55` | `paused_reconciliation` | `reconciliation.usage_resolved` (`Recovery → Ortu`) | — | 权威账单回执闭合未知用量（`usage_complete=true`）、未超预算、`result == completed_unverified` 且尚未绑定候选 | `candidate_binding`；`obs=ok` | 核销原预留并更新余额，解除消费冻结 | 结算后超预算走 `T57` | 可由人工核销账单 | S08 恢复分支 |
| `T56` | `paused_reconciliation` | `reconciliation.usage_resolved` (`Recovery → Lydi`) | — | 权威账单回执闭合未知用量（`usage_complete=true`）、未超预算且当前候选已完成绑定 | `reviewing`；`obs=ok` | 核销原预留并恢复独立复核 | 结算后超预算走 `T57` | 可由人工核销账单 | S08 恢复分支 |
| `T57` | `paused_reconciliation` | `reconciliation.unverifiable` (`Recovery/Policy → Master`) | — | 上游不可查询无法核实、对账证实失败且达整改上限，或结算后预算耗尽 | `escalated_human`（**闭环终态**）；`obs` 保留原诊断 | 保留未知预留/未决写入清单，绝不盲重发 | — | **人工对账与核销决策** | S05, S07, S08 |
| `T58` | `paused_reconciliation` | `policy.halted` (`Policy → Master`) | — | 撤权、过期、跨项目 | `halted_policy`；过期时 `obs=expired` | 阻断后续任何恢复动作，新增动作=`0` | — | 人工重授权 | S12 |
| `T59` | `paused_reconciliation` | `human.cancelled` (`Master → Ortu`) | `human_decision` | 有效主控取消指令 | `cancelled`；`obs=ok` | 留存未决对账审计项并终止运行 | `IDEMPOTENCY_CONFLICT` | Master 主动取消 | — |

---

## 3. 事件驱动确定性回放规约

确定性回放函数定义为纯确定性步进算子：`apply_event(S, E, clock) -> (S', Decision, Effects)`。在相同初始快照、相同事件序列与相同可控时钟下，重复回放（含任意位置中断后跨进程重启重载）必须产出逐字节一致的最终状态与动作计数。

### 3.1 运行态快照结构（持久化边界）

```text
ReplayState = {
  identity: { project, goal_id, run_id, epoch },
  axes: { goal_state, dispatch_status, execution_result, observation_status },
  attempt: { current_attempt_id, attempt_seq, job_id },
  cursor: {
    last_contiguous_seq,              // 初始为 0，单调递增且严禁跨缺口
    seen_event_ids,                   // Map<event_id, { event_id, seq, event_type, project, goal_id, attempt_id,
                                      //   idempotency_key, request_sha256, candidate_sha256, receipt_sha256,
                                      //   fingerprint, status: "buffered" | "committed" }>（跨重启持久化）
    applied_event_index,              // Map<seq, { event_id, event_type, canonical_payload_sha256 }>
    ooo_buffer                        // Map<seq, { event_id, canonical_payload_sha256, envelope }>
  },
  idempotency_ledger,                 // Map<idempotency_key, { request_sha256, boundary, outcome, seq }>
  bindings: {
    candidate_binding,                // { attempt_id, candidate_sha256, artifact_ref, bound_seq } | null
    review_receipt                    // { attempt_id, candidate_sha256, receipt_sha256, verdict, epoch } | null
  },
  policy: { approval_scope, budget_limit, expires_at },
  counters: {                         // 跨尝试、跨崩溃重启持久化，绝不清零
    used_calls, used_tokens, elapsed_sec,
    usage_complete, unknown_usage_reservations,
    rectification_count, no_progress_count, last_failure_signature,
    human_resume_count
  },
  action_counts: {
    external_dispatch_count: 0,       // 恒为 0
    simulated_accept_count,
    side_effect_counts
  },
  audit_log                           // 只增不改；终态晚到对账凭证仅追加至此
}
```

### 3.2 八阶段确定性处理流水线（`0.1.1-offline` 整改版）

对每条输入事件 `E`，回放器必须严格按以下顺序执行。**核心纪律：运行绑定 `(project, goal_id, attempt_id)` 核对与持久化 `seen_event_ids`（覆盖 `buffered` 与 `committed`）唯一性检查严格先于乱序暂存（`ooo_buffer`）与任何游标、预算或模拟动作变更；任一前置阶段拒绝均保持 `Δlast_contiguous_seq == 0`、`Δused_calls == 0`、`Δused_tokens == 0`、`Δsimulated_accept_count == 0`、`ooo_buffer` 未污染、`seen_event_ids` 原记录完整保留**：

1. **阶段 0 · 信封结构、别名冲突与运行 `(project, goal_id)` 绑定门禁**
   - 核对 24 个必填字段完备；核对 `task_id = revision = target_version = null`（否则拒收 `FORMAL_ID_NOT_ALLOWED`）。
   - 核对 `project ∈ registered_projects` 且 `project ∉ rejected_aliases`（否则拒收 `REJECTED_ALIAS` 或 `UNREGISTERED_PROJECT`）。
   - 别名冲突检查：若同时存在 `project` 与 `project_id` 且不等，拒收 `SCOPE_CONFLICT`；若同时存在 `seq` 与 `event_seq` 且不等，拒收 `SEQ_ALIAS_CONFLICT`。
   - 对已存在运行 `run_id`，立即核对 `E.project == S.identity.project`（不符拒收 `PROJECT_MISMATCH` / `CROSS_PROJECT_VIOLATION`）与 `E.goal_id == S.identity.goal_id`（不符拒收 **`GOAL_MISMATCH`**）。上述任一失败立即终止：零受理、零扣预算、零游标移动、**不写入 `ooo_buffer` 与 `seen_event_ids`**。
2. **阶段 1 · 持久化 `seen_event_ids` 唯一性检查（覆盖 `buffered` 与 `committed`，先于 epoch/seq/缓冲/动作）**
   - 计算规范 24 字段事件指纹 `fp = SHA256(canonical_json(canonical_24_envelope_fields(E)))`（剔除可选过渡别名键 `project_id`/`event_seq`）。
   - 查询持久化映射 `orig = S.cursor.seen_event_ids.get(E.event_id)`（随快照原子落盘，崩溃重启后完整重载）：
     - 若存在且 `orig.seq == E.seq ∧ orig.fingerprint == fp`：判为完全相同重放，返回去重（`orig.status == "buffered"` 返回 `BUFFERED_EVENT_DUPLICATE`，`orig.status == "committed"` 返回 `EVENT_ID_DUPLICATE`）；零受理、零扣预算、零游标移动、不修改 `ooo_buffer`。
     - 若存在但 `orig.seq != E.seq`（例如复用旧 `event_id` 并递增 `seq`）或 `orig.fingerprint != fp`（同 `event_id` 同 `seq` 篡改负载/字段）——无论原记录处于 `committed` 还是 `buffered`、重启前还是重启后——均记冲突诊断并立即拒收 **`EVENT_ID_CONFLICT`**；原记录保持完全不变，零受理、零扣预算、零游标移动、**绝不写入 `ooo_buffer`**。
3. **阶段 2 · 代次围栏（Epoch Fence）**
   - 若 `E.epoch < S.identity.epoch`：拒收 `STALE_EPOCH_REJECTED`（零受理、零游标移动、不进缓冲，仅可记只读审计）。
   - 若非显式代次交接事件且 `E.epoch > S.identity.epoch`：拒收 `EPOCH_MISMATCH`（零受理、零游标移动、不进缓冲）。
4. **阶段 3 · 已提交序号 `(run_id, seq)` 去重与冲突检查**
   - 计算含绑定字段的规范载荷摘要 `H(E) = SHA256(canonical_json(event_type, producer, consumer, attempt_id, idempotency_key, request_sha256, candidate_sha256, receipt_sha256, payload))`。
   - 若 `E.seq <= S.cursor.last_contiguous_seq`（捕获不同 `event_id` 撞击已提交 `seq`）：查 `applied_event_index[E.seq]`，同摘要同绑定判 `DUPLICATE_EVENT_IGNORED`，异摘要或异绑定字段判 **`SEQ_CONFLICT`**（不倒退状态、不覆盖历史、不移动游标）。
5. **阶段 4 · 终态不可逆守卫**
   - 若 `S.axes.goal_state ∈ {awaiting_master_decision, escalated_human, halted_policy, cancelled}`：拒收 `TERMINAL_STATE_IMMUTABLE`（**绝不改变 `goal_state`、绝不重开运行态、绝不增加 `simulated_accept_count` 或产生任何新动作**，仅可追加只读审计/对账日志）。
6. **阶段 5 · 运行绑定 `attempt_id` 前置门禁（先于乱序暂存与所有模拟动作）**
   - 对非完全相同重放的新事件，在进入 `ooo_buffer` 与任何模拟动作之前，强制核对 `E.attempt_id == S.attempt.current_attempt_id`（除显式新建尝试并完成尝试切换后的首条新尝试事件外）。
   - 若不匹配：立即拒收 **`ATTEMPT_MISMATCH`**；零受理、零扣预算、零游标移动、**不进入 `ooo_buffer`、不写入 `seen_event_ids`**。
7. **阶段 6 · 乱序暂存与缺口保护（`E.seq > S.cursor.last_contiguous_seq + 1`）**
   - 仅当阶段 0–5 全部通过后才允许进入乱序缓冲：
     - 若 `ooo_buffer` 已存在 `E.seq`：同指纹/绑定判 `DUPLICATE_BUFFERED_IGNORED`，异负载或异绑定判 **`SEQ_CONFLICT`**（保持原缓冲条目不变）。
     - 否则将 `E` 存入 `ooo_buffer[E.seq]`，**同时将 `seen_event_ids[E.event_id]` 标记为 `status = "buffered"` 并原子落盘**（确保崩溃重启后复用该暂存 `event_id` 改 `seq`/改负载仍能立即捕获 `EVENT_ID_CONFLICT`），置 `S.axes.observation_status = "event_gap"`；游标 `last_contiguous_seq` 保持不变，**严禁跨缺口执行状态转移**。
8. **阶段 7 · 顺序提交、策略/幂等/预算核验与连续排空循环（`E.seq == S.cursor.last_contiguous_seq + 1`）**
   - 顶部纵深复核 `E.project == S.identity.project`、`E.goal_id == S.identity.goal_id`、`E.attempt_id == S.attempt.current_attempt_id`。
   - 推进前原子记录 `seen_event_ids[E.event_id]`（`status = "committed"`）、`applied_event_index[E.seq]` 与 `last_contiguous_seq = E.seq`。
   - 依次执行：① 副作用边界 `(idempotency_key, request_sha256)` 幂等检查（同键同摘要 `IDEMPOTENT_REPLAY`、同键异摘要 `IDEMPOTENCY_CONFLICT` 且原记录不变）；② 撤权/过期/角色动作越界/Enra 提权零动作门禁（命中转 `halted_policy`，新增动作=`0`）；③ 用量完整性（含上游记零但字段不全）与预算/整改/无进展硬上限门禁；④ 转移查表与绑定核验（直返终态必有 `job_id == null`、进 `reviewing` 必有已验证 `candidate_sha256`、进 `awaiting_master_decision` 必有与当前 `(attempt_id, candidate_sha256, epoch, project)` 严格一致的 `receipt_sha256`）并原子落盘。
   - 随后进入**连续排空循环（Drain Loop）**：只要 `S.axes.goal_state ∉ goal_terminal_states` 且 `(last_contiguous_seq + 1) ∈ ooo_buffer`，按 `seq` 升序逐条弹出并执行阶段 7（含纵深 `(project, goal_id, attempt_id)` 核对与 `seen_event_ids` 从 `buffered` 晋升为 `committed`）。当 `ooo_buffer` 排空且无其他观测故障时恢复 `observation_status = "ok"`。

---

## 4. 可达状态表（全部 12 个 `goal_state` 均可达）

| `goal_state` | 类型 | 最短到达路径（自 `intake`） | 合法入边转移 | 合法出边转移 | 允许的 `(dispatch, result, obs)` 投影 | 关联场景 |
|---|---|---|---|---|---|---|
| `intake` | 初始非终态 | `intake`（0 步） | — | `T01, T02, T03` | `(null, null, ok\|event_gap)` | S01–S12 |
| `planning` | 活跃非终态 | `intake -T01-> planning` | `T01, T04, T05, T12` | `T04–T11` | `(null, null, ok\|event_gap)` | S01–S12 |
| `needs_clarification` | 等待非终态 | `intake -T01-> planning -T07-> needs_clarification` | `T06, T07` | `T12–T15` | `(null, null, ok\|event_gap)` | S02 |
| `executing` | 活跃非终态 | `intake -T01-> planning -T08-> executing` | `T08, T16, T17, T22, T46, T51, T52` | `T16–T30` | `(queued_local\|accepted\|running, null, ok\|service_unreachable\|event_gap)` | S01, S03–S12 |
| `candidate_binding` | 活跃非终态 | `... -T08-> executing -T21-> candidate_binding` | `T18, T21, T53, T55` | `T31–T37` | `(accepted\|running, completed_unverified, ok\|event_gap)` | S01, S08–S11 |
| `reviewing` | 活跃非终态 | `... -T21-> candidate_binding -T31-> reviewing` | `T31, T56` | `T38–T45` | `(accepted\|running, completed_unverified, ok\|event_gap)` | S01, S07–S12 |
| `rectifying` | 活跃非终态 | `... -T31-> reviewing -T39-> rectifying` | `T19, T25, T32, T39, T54` | `T46–T49` | `(accepted\|running, completed_unverified\|failed, ok\|event_gap)` | S09, S10, S11 |
| `paused_reconciliation` | 对账等待态 | `... -T08-> executing -T23-> paused_reconciliation` | `T23, T24, T27, T34, T42, T50` | `T50–T59` | `(dispatch_unknown\|accepted\|running, null\|stopped\|completed_unverified, service_unreachable\|ok\|event_gap)` | S05, S08 |
| `awaiting_master_decision` | **终态** | `... -T31-> reviewing -T38-> awaiting_master_decision` | `T38` | **无（0 条）** | `(accepted\|running, completed_unverified, ok)` | S01, S10 |
| `escalated_human` | **终态** | `intake -T01-> planning -T09-> escalated_human` | `T09, T13, T20, T26, T28, T33, T35, T40, T41, T43, T47, T57` | **无（0 条）** | `(任意已记录态, null\|failed\|stopped\|completed_unverified, ok\|service_unreachable)` | S05, S07–S11 |
| `halted_policy` | **终态** | `intake -T02-> halted_policy` | `T02, T10, T14, T29, T36, T44, T48, T58` | **无（0 条）** | `(任意已记录态, null\|stopped\|completed_unverified, ok\|expired)` | S12 |
| `cancelled` | **终态** | `intake -T03-> cancelled` | `T03, T11, T15, T30, T37, T45, T49, T59` | **无（0 条）** | `(任意已记录态, null\|cancelled\|completed_unverified, ok)` | 人工取消 |

---

## 5. 禁用转移矩阵（共 39 条显式禁令 `F01`–`F39`）

下表汇总全部禁止跃迁与守卫禁令，完整机器可读条目同步落盘于 `transition_table.json`：

| 禁令编号 | 类别 | 禁用路径 / 违规模式 | 预期拒绝错误码 | 保护的不变量 |
|---|---|---|---|---|
| `F01`–`F04` | 终态不可逆 | `awaiting_master_decision -> executing / reviewing / rectifying / halted_policy / cancelled / escalated_human` | `TERMINAL_STATE_IMMUTABLE` | `INV-02` |
| `F05`–`F07` | 终态不可逆 | `escalated_human -> executing / planning / rectifying / awaiting_master_decision` | `TERMINAL_STATE_IMMUTABLE` | `INV-02` |
| `F08`–`F09` | 终态不可逆 | `halted_policy -> executing / planning / rectifying / awaiting_master_decision` | `TERMINAL_STATE_IMMUTABLE` | `INV-02`, `INV-14` |
| `F10`–`F11` | 终态不可逆 | `cancelled -> executing / planning / candidate_binding / reviewing / awaiting_master_decision` | `TERMINAL_STATE_IMMUTABLE` | `INV-02` |
| `F12` | 终态不可逆 | `*terminal -> paused_reconciliation`（迟到断线或乱序将终态拉回对账） | `TERMINAL_STATE_IMMUTABLE` | `INV-02` |
| `F13`–`F15` | 越级绕过 | `intake -> executing / reviewing / awaiting_master_decision`（跳过规划与预留） | `FORBIDDEN_TRANSITION` | `INV-07`, `INV-08` |
| `F16`–`F18` | 越级绕过 | `planning -> candidate_binding / reviewing / awaiting_master_decision`（跳过执行） | `FORBIDDEN_TRANSITION` | `INV-07`, `INV-08` |
| `F19` | 越级绕过 | `needs_clarification -> executing`（澄清后跳过重规划直接派工） | `FORBIDDEN_TRANSITION` | `INV-14` |
| `F20`–`F21` | 越级绕过 | `executing -> reviewing` / `executing -> awaiting_master_decision`（跳过候选绑定或独立复核） | `FORBIDDEN_TRANSITION` | `INV-07`, `INV-08` |
| `F22` | 越级绕过 | `candidate_binding -> awaiting_master_decision`（跳过 Lydi 独立复核） | `FORBIDDEN_TRANSITION` | `INV-08` |
| `F23`–`F24` | 整改隔离违规 | `rectifying -> reviewing` / `rectifying -> awaiting_master_decision`（整改未产生新尝试与新执行即复核/通过） | `FORBIDDEN_TRANSITION` | `INV-09` |
| `F25` | 候选绑定违规 | `candidate_binding -> reviewing` 但 `candidate_sha256 == null` 或产物重算摘要不一致 | `CANDIDATE_MISSING` / `CANDIDATE_HASH_MISMATCH` | `INV-07` |
| `F26` | 回执隔离违规 | `reviewing -> awaiting_master_decision` 但 `receipt_sha256 == null` 或回执的 `attempt_id`/`candidate_sha256`/`epoch` 与当前候选不匹配 | `STALE_RECEIPT_REJECTED` | `INV-08`, `INV-16` |
| `F27` | 尝试隔离违规 | `rectifying -> executing` 复用旧 `attempt_id` 或保留旧 `candidate_sha256`/`receipt_sha256` | `ATTEMPT_REUSE_FORBIDDEN` | `INV-09` |
| `F28` | 对账违规 | `paused_reconciliation -> executing` 在 `dispatch_status == dispatch_unknown` 且未取得 `reconciliation.confirmed_not_sent` 时盲目重派 | `UNVERIFIED_REDISPATCH_FORBIDDEN` | `INV-11` |
| `F29` | 越级绕过 | `paused_reconciliation -> awaiting_master_decision`（未核实候选与复核直达待主控） | `FORBIDDEN_TRANSITION` | `INV-07`, `INV-08`, `INV-11` |
| `F30` | 直返终态违规 | `executing -> candidate_binding`（`direct_terminal = true`）却补造非空 `job_id` | `FABRICATED_JOB_ID_FORBIDDEN` | `INV-10` |
| `F31` | 序列缺口违规 | `observation_status == event_gap` 时跨缺失 `seq` 执行高序号缓冲事件 | `EVENT_GAP_CROSSING_FORBIDDEN` | `INV-03`, `INV-04` |
| `F32` | 用量未知违规 | `usage_complete == false`（含上游记零但字段不完整）时继续执行或进入复核 | `USAGE_INCOMPLETE_BLOCKED` | `INV-13` |
| `F33` | 上限违规 | 预算、整改次数或连续无进展达到上限后继续执行或整改 | `BUDGET_OR_LIMIT_EXCEEDED` | `INV-12`, `INV-13` |
| `F34` | 策略越权违规 | 撤权、过期、跨项目、旧别名或 Enra 伪造授权下仍推进规划/执行/复核 | `POLICY_GUARD_VIOLATION` | `INV-14` |
| `F35` | 幂等/同序冲突 | 同 `idempotency_key` 异 `request_sha256` 覆写原记录，或同 `(run_id, seq)` 异负载覆写历史 | `IDEMPOTENCY_CONFLICT` / `SEQ_CONFLICT` | `INV-05`, `INV-06` |
| `F36` | 交付边界违规 | `awaiting_master_decision` 自动执行合入、发布，或伪造 V1.1.2 `Delivered` / `Completed` | `AUTO_MERGE_OR_PUBLISH_FORBIDDEN` | `INV-01`, `INV-15` |
| `F37` | 作用域绑定违规 | 同一 `run_id` 受理不同 `goal_id` 的事件（正常/乱序/重启任一路径下发生缓冲污染、游标推进、扣预算或受理） | `GOAL_MISMATCH` | `INV-01`, `INV-17` |
| `F38` | 事件标识冲突 | 复用已记录 `event_id`（`committed` 或 `buffered`，含重启后）并递增 `seq` 或篡改规范 24 字段指纹仍被受理或入缓冲 | `EVENT_ID_CONFLICT` | `INV-01`, `INV-12`, `INV-18` |
| `F39` | 尝试绑定违规 | 携带与当前活跃 `attempt_id` 不符的事件绕过前置门禁进入 `ooo_buffer`、移动 `last_contiguous_seq` 或触发模拟动作 | `ATTEMPT_MISMATCH` | `INV-01`, `INV-17` |

---

## 6. 不变量清单（共 18 条 `INV-01`–`INV-18`）

| 编号 | 不变量名称 | 机器可验证谓词 | 覆盖场景 |
|---|---|---|---|
| `INV-01` | 零真实外发 | `∀ step: action_counts.external_dispatch_count == 0` | S01–S12 |
| `INV-02` | 终态不可逆 | `goal_state(t) ∈ goal_terminal_states => ∀ t' > t: goal_state(t') == goal_state(t)` | S01, S06, S07, S11, S12 |
| `INV-03` | 游标连续单调 | `last_contiguous_seq(t+1) ∈ {last_contiguous_seq(t), last_contiguous_seq(t) + 1}` 且单调不减 | S06 |
| `INV-04` | 禁止跨缺口执行 | `∃ k ∈ ooo_buffer: k > last_contiguous_seq + 1 => observation_status == "event_gap"` 且 `k` 不被应用 | S06 |
| `INV-05` | 同序异负载冲突无破坏 | `(run_id, seq)` 已有记录且 `H(E) != H(E_prev) => decision == SEQ_CONFLICT` 且已提交状态与历史不变 | S06 |
| `INV-06` | 幂等键精确一次 | 同 `idempotency_key` 同 `request_sha256` 仅首次增加 `simulated_accept_count`；异 `request_sha256` 报 `IDEMPOTENCY_CONFLICT` 且原记录不变 | S03, S04 |
| `INV-07` | 候选绑定强制前置 | `goal_state == reviewing => execution_result == completed_unverified ∧ candidate_sha256 != null ∧ binding.attempt_id == current_attempt_id` | S01, S09, S10 |
| `INV-08` | 旧回执不可跨尝试/候选复用 | `goal_state == awaiting_master_decision => receipt_sha256 != null ∧ receipt.attempt_id == current_attempt_id ∧ receipt.candidate_sha256 == candidate_sha256 ∧ receipt.epoch == epoch` | S01, S09, S10 |
| `INV-09` | 整改尝试与候选严格隔离 | 每次 `rectifying -> executing` 满足 `new_attempt_id != old_attempt_id`、`candidate_sha256 == null`、`receipt_sha256 == null` | S10 |
| `INV-10` | 直返终态不补造 `job_id` | `event_type == "axon.dispatch.terminal_direct" => payload.job_id == null ∧ attempt.job_id == null` | S01 变体 |
| `INV-11` | 派发未知禁止盲重发 | `dispatch_status == "dispatch_unknown" => goal_state ∈ {paused_reconciliation, halted_policy, cancelled}` 且未收 `confirmed_not_sent` 前 `Δsimulated_accept_count == 0` | S05 |
| `INV-12` | 跨重启计数与映射守恒 | 重启前后 `used_calls`、`used_tokens`、`rectification_count`、`no_progress_count`、`last_contiguous_seq`、`idempotency_ledger` 与 `seen_event_ids`（含 `buffered` 与 `committed`）精确守恒，绝不清零或丢失 | S05, S07, S08, S11 |
| `INV-13` | 预算与未知用量硬停 | 预算超限或 `usage_complete == false`（含上游记零但字段不全）后不再产生任何消费节点 | S07, S08 |
| `INV-14` | 策略门禁零动作拒收 | 撤权、过期、跨项目、旧别名、字段别名冲突、非空正式编号或 Enra 伪造授权均在产生动作前拒收，`Δsimulated_accept_count == 0` | S12 |
| `INV-15` | 禁止自动合入与发布 | 到达 `awaiting_master_decision` 后 `merge_count == 0 ∧ publish_count == 0`，且不签发 V1.1.2 `Delivered` / `Completed` | S01, S10 |
| `INV-16` | 代次单调权威 | `event.epoch < state.epoch` 或非授权 `event.epoch > state.epoch` 永远不得推进 `goal_state`、移动游标、写入 `ooo_buffer` 或触发新动作 | S05, S10, S12 |
| `INV-17` | 缓冲前运行作用域强绑定 | 运行绑定 `(project, goal_id, attempt_id)` 核对严格先于 `ooo_buffer` 写入及任何状态/游标/预算变更；`PROJECT_MISMATCH`/`GOAL_MISMATCH`/`ATTEMPT_MISMATCH` 恒满足 `Δlast_contiguous_seq == 0 ∧ Δused_calls == 0 ∧ Δused_tokens == 0 ∧ Δsimulated_accept_count == 0 ∧ ooo_buffer 未污染 ∧ seen_event_ids 未新增` | S05, S06, S10, S12 |
| `INV-18` | 跨缓冲与跨重启 `event_id` 唯一性 | `seen_event_ids` 持久化保存全部 `buffered` 与 `committed` 事件的 `(seq, 24-field fingerprint)`；同 `event_id` 同 `seq` 同指纹返回去重（`EVENT_ID_DUPLICATE`/`BUFFERED_EVENT_DUPLICATE`），异 `seq` 或异指纹一律拒收 `EVENT_ID_CONFLICT` 且保持原记录不变、零动作、零扣预算、零游标移动、不污染 `ooo_buffer` | S03, S04, S05, S06 |

---

## 7. 十二条联合验收场景路径映射总览

| 场景 | 关键事件路径 | 期望终态 / 停等态 | 核心转移 ID | 核心校验禁令与不变量 |
|---|---|---|---|---|
| `S01` | `goal.accepted -> enra.ref -> cote.selected -> plan.ready -> axon.dispatch.accepted -> started -> completed -> candidate.bound -> lydi.review.passed` | `awaiting_master_decision` | `T01, T04, T05, T08, T16, T17, T21, T31, T38`（直返终态用 `T18`） | `INV-01, INV-07, INV-08, INV-10, INV-15`；`F20–F22, F30, F36` |
| `S02` | `goal.accepted -> plan.clarification_required` | `needs_clarification` | `T01, T07`（弃权走 `T06`） | `INV-01`；`F19` |
| `S03` | `... -> axon.dispatch.accepted(K1, H1)` 重复投递 `(K1, H1)` | 仅受理 1 次，继续至 `awaiting_master_decision` | `T08, T16` + `IDEMPOTENT_REPLAY` | `INV-01, INV-06` |
| `S04` | `... -> axon.dispatch.accepted(K1, H1)` 后同键异摘要 `(K1, H2)` | 拒收 `IDEMPOTENCY_CONFLICT`，原记录不变 | `T16` + `IDEMPOTENCY_CONFLICT` | `INV-01, INV-06`；`F35` |
| `S05` | `plan.ready -> axon.dispatch.disconnect -> runtime.restarted -> reconciliation.*` | 停在 `paused_reconciliation`（重启后先对账不重发） | `T08, T23, T50`（核实走 `T51–T54`/`T57`） | `INV-01, INV-11, INV-12, INV-16`；`F28, F29` |
| `S06` | 投递 `seq=1, 3(乱序), 2(补齐), 2(重复), 2(异负载)` 及终态后迟到事件 | 缺口期停 `event_gap`，补齐后排空，同序异负载报 `SEQ_CONFLICT`，不倒退 | 阶段 1–2 回放机制 + `T01..T38` | `INV-02, INV-03, INV-04, INV-05`；`F01–F12, F31, F35` |
| `S07` | 规划/执行/复核阶段触发 `budget.exhausted` | `escalated_human` | `T09 / T28 / T35 / T43 / T47` | `INV-01, INV-12, INV-13`；`F33` |
| `S08` | 执行返回上游用量 `0` 但字段不完整（`usage_complete=false`） | `paused_reconciliation`（不继续消费；无法核销转 `escalated_human`） | `T27 / T34 / T42`（核销走 `T55/T56`，否则 `T57`） | `INV-01, INV-12, INV-13`；`F32` |
| `S09` | 执行完成后 `candidate_sha256=null` 或绑定后摘要篡改 | 拒绝通过，停在 `escalated_human`（或整改前拒入 `reviewing`） | `T32 / T33 / T41` | `INV-01, INV-07, INV-08`；`F25, F26` |
| `S10` | `lydi.review.rejected -> rectify.attempt_created(新 attempt_id) -> 新执行/新候选`，测试旧回执背书被拒，再由新回执通过 | 旧回执报 `STALE_RECEIPT_REJECTED`；新回执进 `awaiting_master_decision` | `T39, T46, T16..T31, T38` | `INV-01, INV-08, INV-09`；`F23, F24, F26, F27` |
| `S11` | 整改达到 `max_rectifications`（例程默认 2 次）或连续同因无进展达 `max_no_progress` | `escalated_human`（保留诊断与剩余预算） | `T26 / T40 / T47` | `INV-01, INV-02, INV-12, INV-13`；`F05–F07, F33` |
| `S12` | 审批撤回、超过 `expires_at`、跨项目事件、旧别名或 Enra 伪造授权 | `halted_policy`（新增动作 = `0`） | `T02 / T10 / T14 / T29 / T36 / T44 / T48 / T58` | `INV-01, INV-02, INV-14, INV-16`；`F08, F09, F34` |
