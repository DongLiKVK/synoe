# Synoe 自主研发闭环协议（草案）· 03 故障恢复与停机守卫规约

> **文档状态**：草案（Draft），不签发正式协议版本或正式任务号。  
> **协议标识**：`protocol_name = "synoe-autonomous-loop"` · `protocol_draft_version = "0.1.0-draft"` · `replayer_version = "0.1.1-offline"`  
> **正式编号策略**：`task_id = null`、`revision = null`、`target_version = null`（依 `.synoe/governance/versioning.md` 与第 09 会话任务书，本草案阶段不签发正式编号）。  
> **架构基线**：`docs/Synoe-整体架构设计方案-V1.1.2.md`（HEAD `8b4c7958feffd78348bd196d189e724d321de859`）。  
> **输入边界**：离线合成回放与协议规约设计；不连接任何运行系统、不产生真实网络外发（`external_dispatch_count == 0`）。

---

## 1. 范围、状态轴与架构基线对齐

本规约定义 `frozen_envelope_v0_draft.json` 冻结的 **6 个副作用边界** 在 **4 个故障阶段** 下的确定性处置、恢复对账与停机守卫，确保离线回放器与未来实现严格遵守“零越权、零盲重发、零账目清零、结果不明先对账”的核心不变量。

### 1.1 四组正交状态轴引用

本规约严格沿用冻结信封的四组状态轴：

- **协调目标状态（`goal_state`）**：`intake`、`planning`、`needs_clarification`、`executing`、`candidate_binding`、`reviewing`、`rectifying`、`paused_reconciliation`、`awaiting_master_decision`、`escalated_human`、`halted_policy`、`cancelled`；其中终态集合为 `{awaiting_master_decision, escalated_human, halted_policy, cancelled}`，终态不可被迟到事件改回运行态。
- **单次派发状态（`dispatch_status`）**：`queued_local`、`accepted`、`running`、`dispatch_unknown`。阶段直接返回终态时不得补造 `job_id`（`job_id` 必须保持 `null`）。
- **单次执行结果（`execution_result`）**：`null`、`stopped`、`failed`、`cancelled`、`completed_unverified`。
- **观测状态（`observation_status`）**：`ok`、`expired`、`service_unreachable`、`event_gap`。

### 1.2 与 V1.1.2 架构设计方案的精确行号对照

| 主题 | V1.1.2 章节 | 确切行号（`docs/Synoe-整体架构设计方案-V1.1.2.md`） | 本规约继承的核心约束 |
|---|---|---|---|
| 全链路重试契约 | 第 5.3 节 | `L202-L219` | Task 总上限、Attempt 执行责任、Call 请求、ToolOp 工具副作用分层；重试计数跨重启保留；502/断流/超时无法证明未受理入 Unknown，禁 SDK 暗重试与竞速；轮询超时仅保留 `job_id` 查询不重派；同因连续无进展停机且权限/额度/模型锁等待不计无进展。 |
| 最小算力防线与请求账目 | 第 6.4～6.5 节 | `L291-L311` | 同事务校验 `epoch`/授权版本/停止态/剩余额度；按 `request_id` 唯一预留输入与输出上界；多方竞争最后额度最多一方成功；发送前持久化意图，未闭合按 Unknown；停止先关内存发送入口并拒绝旧许可。 |
| 未知用量、并发槽位与故障预算 | 第 6.6～6.7 节 | `L312-L342` | 区分连接结束、供应商受理、外部写入三类独立证据；本地槽位仅在连接销毁且旧执行者失效后回收；未知用量不按超时/重启/滚动窗口自动解冻；后到回执按原 `request_id` 幂等结算一次，重放不增加余额；未知请求禁换端点重放。 |
| 存储事务、事件与停止顺序 | 第 8.4～8.5 节 | `L459-L476` | 控制库单写队列 + `WAL` + `synchronous=FULL`；状态与事件同事务提交，按 `(run_id, seq)` 去重补读；数据库不可写时先关内存发送口并保持停止，重开无执行许可；事务不覆盖文件/Git/远端副作用，须走核实协议。 |
| 动态工具、出境与目的地仅收紧 | 第 9.4～9.5 节 | `L530-L545` | 有效能力取交集；撤销废止未用许可并在实际发送/写入点复核；任务允许目的地随读取资料单调收紧，换模型/新 Attempt/重启永不扩大；禁止跨项目继承授权。 |
| 进程监督、内核回收与核实协议 | 第 11.2～11.4 节 | `L692-L735` | 桌面宿主与受控 worker 同生命周期；区分渲染卡顿（挂起）与原生监督失联（租约过期+内核回收）与宿主退出（立即回收）与休眠唤醒（单调时钟+先关准入再核实）；每写操作一个 `op_id`，先 `Intent` 后执行再 `Observed`；前后不匹配或外部不可查转待核实。 |

---

## 2. 核心恢复原语

### 2.1 幂等键（`idempotency_key`）构造与作用域规范

所有产生副作用的边界必须携带确定性 `idempotency_key`，禁止包含随机 UUID、本地墙钟时间戳或重试次数（重试次数变化会导致重复受理）：

1. **统一前缀**：`{project}:{goal_id}:{run_id}:{boundary}:{scope_key}`。
   - `project` 必须属于 `frozen_envelope_v0_draft.json` 登记列表 `{Soma, Axon, Enra, Cote, Ortu, Lydi, Architecture, Governance}`。
   - 出现旧别名 `{Engram, SMS, Cortex, SCM, Genesis, Themis}` 直接在入口拒收（`REJECTED_ALIAS`），不产生任何副作用。
   - 若同时出现 `project` 与 `project_id` 且不等，拒收 `SCOPE_CONFLICT`；若同时出现 `seq` 与 `event_seq` 且不等，拒收 `SEQ_ALIAS_CONFLICT`。
2. **六个副作用边界的 `scope_key` 构造规则**：

| 边界名（`boundary`） | 幂等键模式 | 说明 |
|---|---|---|
| `plan_submit` | `{project}:{goal_id}:{run_id}:plan_submit:{plan_round}` | 样例：`Architecture:goal-synth-001:run-synth-001:plan_submit:1`；`plan_round` 从 `1` 单调递增，仅在用户补充澄清后递增。 |
| `budget_reserve` | `{project}:{goal_id}:{run_id}:budget_reserve:{attempt_id}:{call_seq}` | `call_seq` 为该 `attempt_id` 内从 `1` 递增的逻辑请求序号；父级 Attempt 预留引用与请求级预留分离，禁止父子重复扣账（V1.1.2 `L310`）。 |
| `axon_dispatch` | `{project}:{goal_id}:{run_id}:axon_dispatch:{attempt_id}` | 每个 `attempt_id` 最多对应一次模拟/托管派发受理；轮询或查询状态复用同一键，禁止按轮询次数生成新键（V1.1.2 `L435`）。 |
| `candidate_persist` | `{project}:{goal_id}:{run_id}:candidate_persist:{attempt_id}:{op_seq}` | 绑定单次可观察持久化操作 `op_id` / `op_seq`，与最终绑定摘要 `candidate_sha256` 关联。 |
| `lydi_review_verdict` | `{project}:{goal_id}:{run_id}:lydi_review_verdict:{attempt_id}:{candidate_sha256}` | 严格绑定非空 `candidate_sha256`；整改生成新 `attempt_id` 与新 `candidate_sha256` 后形成全新键，旧回执天然无法覆盖或背书新候选。 |
| `human_decision` | `{project}:{goal_id}:{run_id}:human_decision:{decision_point}:{decision_seq}` | 绑定特定人工决策点（澄清、对账确认、升级裁决、最终交付确认）与单调决策序号，防止双击/重放重复执行交付或恢复。 |

### 2.2 请求摘要（`request_sha256`）核对协议

1. **规范化计算**：对边界不可变业务意图载荷（含 `project`、`goal_id`、`run_id`、`attempt_id`、`boundary`、`approval_scope` 核心约束与规范化 `payload`，排除易变传输重试元数据）执行规范 JSON 序列化（UTF-8、键字典序、无多余空白）后取小写 64 位十六进制 SHA-256。
2. **三态判定**：
   - **未命中 `idempotency_key`**：进入原子准入校验（租约、`epoch`、授权、预算、序连续性），通过后写入 `Intent` 并受理。
   - **命中 `idempotency_key` 且 `request_sha256` 相同**：判定为**幂等重放（Idempotent Duplicate）**；直接返回原已记录状态/回执，不增加 `simulated_accept_count`，不重复扣减预算，不推进已达终态。
   - **命中 `idempotency_key` 且 `request_sha256` 不同**：立即拒收 **`IDEMPOTENCY_CONFLICT`**；**保持原记录原封不动**，写入冲突诊断事件，零新增动作、零覆盖写。

### 2.3 恢复凭据（`recovery_token` 与预写 `journal`）

沿用 V1.1.2 第 8.4～8.5 节（`L459-L476`）与第 11.3 节（`L707-L718`）的 `Intent -> Execute -> Observed` 协议：

1. **预写 `Intent`（Write-Ahead Journal）**：
   - 在任何副作用边界触发发送或持久化前，必须在本地控制库单事务中落盘 `Intent` 记录（`synchronous=FULL`），最低包含：
     - `op_id`、`boundary`、`idempotency_key`、`request_sha256`
     - `run_id`、`attempt_id`、`epoch`、`seq`
     - `recovery_token`：`rec:{run_id}:{epoch}:{boundary}:{op_id}:{intent_digest_prefix}`（由控制库随 `Intent` 同事务生成并持久化）
     - `pre_state_digest`（写前基线/余额/游标摘要）、`expected_post_digest`（预期后置状态或 `null`）
     - `intent_status`：`intent_persisted` → `dispatched_unacked` → `observed_confirmed` / `observed_aborted` / `reconciliation_required`
     - `created_at_sec`、`policy_version`
2. **`recovery_token` 的作用**：
   - 在 `sent_unacked`、`accepted_unpersisted` 与 `replay_after_restart` 场景下，恢复器持 `recovery_token` + `idempotency_key` + `request_sha256` 向下游/账本/文件快照发起**只读对账查询**，用于证明本次恢复属于原控制库意图并核验远端是否已受理。
   - `recovery_token` 绑定签发时的 `epoch`；旧 `epoch` 的 `recovery_token` 仅可用于**只读对账与补记 `Observed`**，**绝不可用于发起新的外发、预留或状态推进**。
3. **闭合 `Observed`**：
   - 仅当收集到可独立核验的后置证据（如 `receipt_sha256`、`candidate_sha256`、文件前后摘要、账本结算流水、或下游显式返回的 `not_found_never_accepted` 证明）时，同事务将 `Intent` 闭合为 `Observed` 并更新状态机与事件游标。
   - 重启扫描时，所有未闭合的 `Intent` 构成待核实集合；在全部核实前，系统禁止任何新的消费性动作。

### 2.4 租约（Lease）与执行代次（`epoch`）失效条件

沿用 V1.1.2 第 6.4 节（`L297`）、第 8.2～8.3 节（`L427-L458`）与第 11.2 节（`L692-L706`）：

- **`epoch` 单调递增**：每个 `run_id` 维护持久化单调整数 `epoch`（初始 `1`）。宿主正常退出重开、崩溃重启、原生监督失联回收或执行权交接时，`epoch` 必须严格 `+1` 且永不回退。
- **租约结构**：`{lease_id, owner_id, epoch, acquired_at_sec, lease_ttl_sec, lease_expires_at_sec, last_heartbeat_monotonic_ms}`。
- **六类强制失效条件（任一命中即立刻失效并阻断新副作用）**：
  1. **代次过期（`STALE_EPOCH`）**：消息、回调、写入意图或工具执行携带的 `epoch != persisted_current_epoch`。旧代次回执仅允许写入对账审计槽位，**禁止**推进 `goal_state`、开启新 `attempt_id` 或解冻额度。
  2. **租约到期（`LEASE_EXPIRED`）**：本地单调时钟判定超过 `lease_ttl_sec` 或可控时钟 `now_sec >= lease_expires_at_sec`。工作进程在下一次动作前自停；控制面仅在递增 `epoch` 并确认旧执行者已失效/回收后才可接管对账。
  3. **授权到期（`AUTH_EXPIRED`）**：`now_sec >= envelope.expires_at`（休眠唤醒后必须先关准入再按实际时钟复核，V1.1.2 `L700`）。
  4. **策略撤销或降权（`AUTH_REVOKED` / `POLICY_VERSION_MISMATCH`）**：`approval_scope.revoked == true`、策略版本递增导致当前许可作废、或目的地集合收紧后目标不在允许集合内（V1.1.2 `L532-L545`）。
  5. **宿主生命周期终止或监督失联**：桌面宿主退出/强杀立即失效当前 `epoch` 并依赖操作系统回收受控执行树（Windows Job Object `KILL_ON_JOB_CLOSE` / Linux cgroup v2，V1.1.2 `L702-L706`）；独立原生监督失联超阈值终止执行树；仅 WebView/UI 卡顿时关闭新发送并安全挂起工具，不凭页面超时强杀（V1.1.2 `L696-L698`）。
  6. **控制库写入不可用（`STORAGE_UNAVAILABLE`）**：SQLite/本地存储写失败时，先在内存关闭发送闸门、废止当前许可，保持停止态，禁止凭内存状态继续推进或消费（V1.1.2 `L471-L474`）。

### 2.5 无法确认结果时的强制对账规则（`paused_reconciliation`）

> **铁律：结果未知必进 `paused_reconciliation`，严禁盲重发。**

当任何副作用边界落入以下任一情形时：
- `dispatch_status == "dispatch_unknown"`（断线、502、流中断、观察超时且无上游确认）；
- 存在未闭合的 `dispatched_unacked` 日志项；
- 候选持久化前后摘要均不匹配或检测到并发外部修改；
- 上游返回零用量但字段不完整（`usage_complete != true`）；
- 下游无查询接口导致无法证实是否已受理；

系统必须执行：
1. 将 `goal_state` 置为或保持在 `paused_reconciliation`（对应 V1.1.2 `ReconciliationPending`，`L445`、`L454`），并记录对应 `observation_status`（如 `service_unreachable` / `expired` / `event_gap`）。
2. **禁止**自动重发原请求、**禁止**切换其他模型/端点重放原未知请求、**禁止**隐藏 SDK 重试或竞速（V1.1.2 `L206`、`L331`）。
3. **冻结**关联预算预留（按保守上界计入占用，不随超时、重启或滚动窗口自动解冻，V1.1.2 `L318-L320`）。
4. 仅允许两条合法退出路径：
   - **可验证对账闭合**：通过 `recovery_token` + `idempotency_key`（或账本 `request_id`、文件/Git 摘要）获取独立证据——若证实已受理且结果完整，补记 `Observed` 并推进到证据支持的下一状态；若证实**未执行且旧执行者/旧 `epoch` 已彻底失效**，方可在剩余预算与重试上限内按规则重派（必须新建 `attempt_id`）。
   - **显式人工裁决**：若上游不可查询或发生并发冲突，持续保持 `paused_reconciliation` 直到 `Master` 通过 `human_decision` 显式决定核销、放弃或转入 `escalated_human` / `cancelled`。

---

## 3. 六大副作用边界 × 四阶段故障处置矩阵（24 格完整规约）

本节与产物区 `recovery_checks/fault_matrix.json` 中的 24 格（`FM-01-01` ～ `FM-06-04`）一一严格对应。四阶段定义如下：

- **发出前（`before_send`）**：已完成或正在准备请求，尚未越过发送/写入边界（或尚未写入 `dispatched_unacked`）即发生崩溃、拒收或中断。
- **已发待确认（`sent_unacked`）**：请求已离开调用方边界（已落盘 `dispatched_unacked`），但在收到受理回执前断线、502、超时或崩溃。
- **已受理未落盘（`accepted_unpersisted`）**：下游/目标已完成受理或写入并返回结果，但协调器在将 `Observed` / 回执 / 新状态持久化到本地控制库前崩溃或写失败。
- **重启后重放（`replay_after_restart`）**：进程重开并递增 `epoch` 后，控制库扫描未闭合 `Intent` 与历史事件日志，或外部/队列重新投递同一事件/命令。

---

### 3.1 边界 1：`plan_submit`（Master → Ortu 规划提交）

- **幂等键**：`{project}:{goal_id}:{run_id}:plan_submit:{plan_round}`
- **摘要校验**：`request_sha256` 覆盖规范化的目标描述、项目边界、约束与 `plan_round`；同键异摘要必拒 `IDEMPOTENCY_CONFLICT`。
- **关键约束**：规划缺关键边界时停在 `needs_clarification`，不跳过规划直接执行；规划调用同样计入根任务预算（V1.1.2 `L295`）。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-01-01` | 发出前 (`before_send`) | 提交给 Ortu 前进程中断、预检拒绝或未落盘 `dispatched_unacked`。 | 若未落盘 `Intent` 则无记录；若已落盘 `intent_persisted` 但未外发，标记 `observed_aborted`。未消费 `recovery_token`。 | 校验 `epoch` 有效、租约未过期、授权未撤/未过期。 | `goal_state` 保持 `intake`/`planning`，`dispatch_status = queued_local`，`execution_result = null`，`observation_status = ok`。允许在策略有效且额度充足时按原幂等键重试（不计入整改次数）。 |
| `FM-01-02` | 已发待确认 (`sent_unacked`) | 已向 Ortu 发出规划请求但断线/超时，未收到规划回执。 | `Intent` 停留在 `dispatched_unacked`，持有 `recovery_token` 与 `request_sha256`。 | 冻结当前 `plan_round` 推进；旧 `epoch` 回调不可推进状态。 | **禁止盲重发**。`goal_state -> paused_reconciliation`，`dispatch_status = dispatch_unknown`，`execution_result = null`，`observation_status = service_unreachable`（或 `expired`）。持 `recovery_token` 与 `idempotency_key` 只读查询 Ortu；若不可查则等待人工对账。 |
| `FM-01-03` | 已受理未落盘 (`accepted_unpersisted`) | Ortu 已受理并生成计划（含任务边界/待确认项），但控制库落盘前崩溃。 | 本地仍见 `dispatched_unacked`；Ortu 侧保留以 `idempotency_key` 为键的受理记录。 | 重启递增 `epoch`，旧写者租约作废。 | 启动后不得新建 `plan_round` 盲提交。通过 `recovery_token` + `idempotency_key` 向 Ortu 对账取回既有计划与 `request_sha256` 核对；匹配后补记 `Observed`，依据计划完整性转 `executing` 或 `needs_clarification`（若摘要不匹配则报 `IDEMPOTENCY_CONFLICT` 并转 `paused_reconciliation`）。 |
| `FM-01-04` | 重启后重放 (`replay_after_restart`) | 重启后恢复队列或上游再次投递同一 `plan_submit` 事件/命令。 | 查询幂等表与 `Intent` 账本，核对 `idempotency_key` + `request_sha256`。 | 必须在当前新 `epoch` 下以只读回放先恢复 `last_contiguous_seq`，未经显式恢复不自动新消费。 | 若原记录已闭合且摘要一致：幂等返回原计划，不重复受理（`simulated_accept_count` 不增）；若摘要不同：拒收 `IDEMPOTENCY_CONFLICT` 并保持原记录；若原记录未闭合：留在 `paused_reconciliation` 先对账，已耗预算不清零。 |

---

### 3.2 边界 2：`budget_reserve`（预算预留与账本扣占）

- **幂等键**：`{project}:{goal_id}:{run_id}:budget_reserve:{attempt_id}:{call_seq}`
- **摘要校验**：`request_sha256` 覆盖 `attempt_id`、`call_seq`、目标角色/模型、输入输出保守上界与 `policy_version`。
- **关键约束**：同事务检查全局与根任务剩余额度（V1.1.2 `L295`、`L304`）；并发竞争最后一份额度最多一方成功；未知用量预留绝不凭超时/重启自动释放（V1.1.2 `L318-L320`）。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-02-01` | 发出前 (`before_send`) | 预留事务开启前崩溃、缺预算参数、或额度不足预检失败。 | 未写入有效预留记录（或事务回滚无残留）；`Intent` 标记 `observed_aborted`。 | 校验 `epoch`、授权版本、非停止态；任一不满足即拒。 | 缺预算参数或额度不足直接拒收并转 `halted_policy`（零预留、零外发）；若仅为启动前本机中断且未提交，重启恢复检查预算后由控制面决定是否重新发起。 |
| `FM-02-02` | 已发待确认 (`sent_unacked`) | 跨进程/远端账本预留请求已发出但未收到 `reservation_id` 确认。 | `Intent` 置 `dispatched_unacked`，记录保守预留上界与 `recovery_token`。 | 禁止发起第二笔预留或跳过预留直发模型（V1.1.2 `L295`）。 | **禁止盲重发**。`goal_state -> paused_reconciliation`，`dispatch_status = dispatch_unknown`，`observation_status = service_unreachable`。本地保守锁定请求上界，凭 `recovery_token` + `idempotency_key` 查账本：确认已预留则绑定原 `reservation_id`；确认未创建且旧 `epoch` 失效后方可重新申请。 |
| `FM-02-03` | 已受理未落盘 (`accepted_unpersisted`) | 账本已扣占预留并生成 `reservation_id`，但调用方在记录预留绑定前崩溃。 | 账本侧存在以 `idempotency_key` 为键的生效预留；调用方本地仍为 `dispatched_unacked`。 | 重启后 `epoch + 1`，旧调用者不得再使用该预留外发。 | 重启先以 `idempotency_key` 对账找回已生效的 `reservation_id`：若确认尚未发生对应下游发送，按账本规则以独立释放凭证核销退回或绑定到经核验的恢复流程；若下游发送状态未知，预留继续保持锁定（转 Unknown 账目，V1.1.2 `L318-L320`），绝不重复预留第二份。 |
| `FM-02-04` | 重启后重放 (`replay_after_restart`) | 重启后重放同一预留请求或迟到的结算回执重复投递。 | 按 `idempotency_key` 与 `request_sha256` 查预留表；结算按原 `request_id` 去重。 | 核验新 `epoch`；旧 `epoch` 结算回执仅允许幂等对账，不开启新执行。 | 同键同摘要返回既有 `reservation_id`（不二次扣账）；同键异摘要报 `IDEMPOTENCY_CONFLICT` 保持原预留；同一结算回执重放不二次增加可用余额（V1.1.2 `L321`、`L334`）；重启绝不清零已用 calls/tokens 与未知预留。 |

---

### 3.3 边界 3：`axon_dispatch`（Axon 执行派发与作业受理）

- **幂等键**：`{project}:{goal_id}:{run_id}:axon_dispatch:{attempt_id}`
- **摘要校验**：`request_sha256` 覆盖 `attempt_id`、计划引用、文件边界、选定模型/策略、预算预留引用与 `approval_scope` 摘要。
- **关键约束**：严格区分 `queued_local`、`accepted`、`running`、`dispatch_unknown`；阶段直接返回终态时 `job_id` 必须为 `null`（绝不补造 `job_id`）；轮询超时只记 `observation_status` 不重派（V1.1.2 `L211`、`L454`）。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-03-01` | 发出前 (`before_send`) | 派发前载荷超过 6,144B 限制（V1.1.2 `L211`、`L1026`）、权限/预算/模型锁失败或进程崩溃。 | `Intent` 停留在 `intent_persisted` 未外发，转 `observed_aborted`；无 `job_id` 分配。 | 校验当前 `epoch`、有效租约、目的地未越界、未处停止态。 | 权限/预算/越界失败立即转 `halted_policy`（零派发、不耗返工次数）；仅本地连接未发出且确认未触达发送口时，可按 V1.1.2 `L206` 保留原 `attempt_id` 与同一预留（最多一次同端点重连），否则等待控制面决策。 |
| `FM-03-02` | 已发待确认 (`sent_unacked`) | 派发请求已发出后断线、502 或观察超时，未知 Axon 是否已受理。 | `Intent` 为 `dispatched_unacked`，持久化 `recovery_token`、`idempotency_key`、`request_sha256`。 | 冻结该 `attempt_id` 重派，禁止自动新建 `attempt_id` 或换端点重放。 | **禁止盲重发**。`goal_state -> paused_reconciliation`，`dispatch_status = dispatch_unknown`，`execution_result = null`，`observation_status = service_unreachable`（或 `expired`）。保留预留与关联账目，持 `recovery_token` / `idempotency_key` 只读查询 Axon 受理表；若无法查询则等待人工对账。 |
| `FM-03-03` | 已受理未落盘 (`accepted_unpersisted`) | Axon 已受理（返回 `job_id` 或直接返回终态 `job_id = null`）并可能已执行，但控制库落盘回执前崩溃。 | Axon 受理表存在 `idempotency_key` 记录；本地 `Intent` 仍未闭合。 | 重启递增 `epoch`，废止旧执行租约；若为共享服务需验证 `owner_id` 与 `epoch` 归属（V1.1.2 `L703`）。 | 重启进入只读对账：凭 `idempotency_key` + `recovery_token` 拉取 Axon 实际记录并校验 `request_sha256`——若已受理运行中则补记 `accepted`/`running` 与真实 `job_id` 并继续观测；若阶段已直接返回终态则补记真实 `execution_result` 且保持 `job_id = null`（严禁补造 `job_id`）；不重复派发。 |
| `FM-03-04` | 重启后重放 (`replay_after_restart`) | 重启后重复投递同一 `axon_dispatch` 命令，或迟到的旧 `attempt_id` 运行事件到达。 | 核对 `idempotency_key` + `request_sha256` + `(run_id, seq)` 连续游标。 | 校验 `epoch` 与终态不可逆约束；已终止的 `execution_result` 绝不可被迟到事件改回 `running`。 | 同键同摘要去重返回既有受理槽位（`simulated_accept_count` 不增加）；同键异摘要报 `IDEMPOTENCY_CONFLICT` 保持原记录；未确认结果保持 `paused_reconciliation`；重启后已耗 `used_calls`/`used_tokens`/`rectification_count`/`no_progress_count` 绝不清零。 |

---

### 3.4 边界 4：`candidate_persist`（候选产物持久化与摘要绑定）

- **幂等键**：`{project}:{goal_id}:{run_id}:candidate_persist:{attempt_id}:{op_seq}`
- **摘要校验**：`request_sha256` 覆盖写入意图（规范路径、工作树标识、写前基线摘要 `pre_state_digest`、预期候选摘要 `expected_candidate_sha256`）。
- **关键约束**：执行完成后必须绑定真实非空 `candidate_sha256` 才能进入 `reviewing`；采用临时文件原子替换与写前/写后双摘要核对，发现外部并发改动立即停写不覆盖（V1.1.2 `L649`、`L709-L717`）。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-04-01` | 发出前 (`before_send`) | 写文件/生成补丁前预检发现工作树脏改动、越权路径、缺少候选产物或进程崩溃。 | `Intent` 未进入实际写入，核对 `pre_state_digest` 仍与现场一致后标记 `observed_aborted`。 | 校验 `epoch`、写权限、文件所有权与非停止态。 | 若未产生候选产物或越权，**拒绝进入 `reviewing`**，维持 `candidate_binding` 失败路径或转 `halted_policy`/`escalated_human`；若发现并发外部改动立即停写并报冲突，不覆盖用户文件。 |
| `FM-04-02` | 已发待确认 (`sent_unacked`) | 已调用隔离工作树写入/补丁导出，但在确认落盘与回算 `candidate_sha256` 前中断。 | `Intent` 处于 `dispatched_unacked`，记录目标规范路径、`pre_state_digest` 与 `expected_post_digest`。 | 冻结向 Lydi 派审与任何覆写重试，直至现场核实闭合。 | **禁止盲重写**。`goal_state -> paused_reconciliation`，`observation_status = service_unreachable`（本地写核实未完成）。按 V1.1.2 §11.3（`L711-L717`）重算目标实际摘要：等于 `expected_post_digest` 则补记 `Observed`；等于 `pre_state_digest` 且旧写者已死方可评估重建；前后均不匹配（含外部修改）继续保持 `paused_reconciliation` 等待人工裁决。 |
| `FM-04-03` | 已受理未落盘 (`accepted_unpersisted`) | 候选文件/补丁已落盘且内容完整，但控制库在绑定 `candidate_sha256` 前崩溃。 | 磁盘存在有效候选产物，但控制库 `candidate_sha256` 仍为空且 `Intent` 未闭合。 | 重启递增 `epoch`；仅在核对工作树基线无漂移后补记绑定。 | 重启扫描未闭合 `candidate_persist` 意图，重新计算落盘产物真实 SHA-256 并比对 `expected_post_digest`：一致则同事务补记 `Observed` 与 `candidate_sha256`（不重跑开发，V1.1.2 `L454`）；若摘要漂移或缺失则拒绝进入 `reviewing` 并转 `paused_reconciliation`（或触发冲突诊断）。 |
| `FM-04-04` | 重启后重放 (`replay_after_restart`) | 重启后重复执行候选绑定，或试图以旧尝试的候选摘要覆写新尝试。 | 按 `idempotency_key` + `request_sha256` 查绑定记录，并比对 `attempt_id` 与当前树摘要。 | 校验 `epoch` 及 `attempt_id` 唯一绑定；禁止无新 `attempt_id` 就地改写候选。 | 同键同摘要幂等返回原 `candidate_sha256`；同键异摘要报 `IDEMPOTENCY_CONFLICT`；若磁盘候选摘要在复核前发生变化（`CANDIDATE_DIGEST_DRIFT`），立即阻断通过/复核并保留诊断，整改必须创建新 `attempt_id` 与新 `candidate_sha256`。 |

---

### 3.5 边界 5：`lydi_review_verdict`（Lydi 独立复核与裁决落账）

- **幂等键**：`{project}:{goal_id}:{run_id}:lydi_review_verdict:{attempt_id}:{candidate_sha256}`
- **摘要校验**：`request_sha256` 覆盖受审 `attempt_id`、非空 `candidate_sha256`、基线摘要与验收契约版本。
- **关键约束**：空 `candidate_sha256` 或摘要变更禁止进入通过；旧 `receipt_sha256` 绝对不可给新候选背书（V1.1.2 `L765`、`L798`）；复核通过后只停在 `awaiting_master_decision`，不自动合入或发布。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-05-01` | 发出前 (`before_send`) | 提交 Lydi 复核前发现 `candidate_sha256 == null`、摘要漂移、验收契约缺失或进程中断。 | 未发送复核请求，`Intent` 标记 `observed_aborted`。 | 校验 `epoch`、受审 `attempt_id` 为当前活跃尝试且未达终态。 | 若因空 `candidate_sha256` 或摘要不匹配导致：拒收并禁止进入通过（记录 `CANDIDATE_UNBOUND` / `CANDIDATE_DIGEST_MISMATCH`），转 `paused_reconciliation` 或 `halted_policy`；若仅为发出前本地中断且候选完好，允许按原幂等键重新提交。 |
| `FM-05-02` | 已发待确认 (`sent_unacked`) | 已向 Lydi 发起复核请求但断线/超时，未收到裁决回执与 `receipt_sha256`。 | `Intent` 停留在 `dispatched_unacked`，持有 `recovery_token` 与受审 `candidate_sha256`。 | 禁止跳过复核推进交付，禁止以旧回执替代当前回执。 | **禁止盲重发**。`goal_state -> paused_reconciliation`，`dispatch_status = dispatch_unknown`，`observation_status = service_unreachable`（或 `expired`）。凭 `recovery_token` + `idempotency_key` 向 Lydi 只读查询既有裁决；证实未受理且旧 `epoch` 失效后方可重提（同一树重跑环境类验证不篡改原候选，V1.1.2 `L798`）。 |
| `FM-05-03` | 已受理未落盘 (`accepted_unpersisted`) | Lydi 已签发独立结论（通过或拒绝及证据缺口）与 `receipt_sha256`，但控制库落盘前崩溃。 | Lydi 侧已留存带 `candidate_sha256` 与 `receipt_sha256` 的不可变裁决；控制库仍未闭合。 | 重启递增 `epoch`；核对回执绑定的 `attempt_id` 与当前 `candidate_sha256` 完全一致。 | 重启只读对账取回 Lydi 原裁决，校验 `request_sha256` 与 `candidate_sha256`：若匹配且通过 → 补记 `Observed` 并转 `awaiting_master_decision`（不合入/不发布）；若匹配且拒绝 → 补记 `Observed`，在未触达 `max_rectifications` 与 `max_no_progress` 时转 `rectifying`（新建 `attempt_id`），触达上限则转 `escalated_human`。 |
| `FM-05-04` | 重启后重放 (`replay_after_restart`) | 重启后重复投递 Lydi 裁决，或旧尝试的通过回执在新候选上被重放。 | 严格比对 `idempotency_key`、`request_sha256`、回执绑定的 `attempt_id` 与 `candidate_sha256`。 | 校验终态不可逆与 `epoch`；拒绝旧尝试/旧候选回执推动当前状态（V1.1.2 `L798`）。 | 同键同摘要幂等去重；同键异摘要报 `IDEMPOTENCY_CONFLICT`；若回执绑定的 `candidate_sha256` 或 `attempt_id` 与当前候选不符，直接拒收 **`STALE_RECEIPT_FOR_NEW_CANDIDATE`** 并保留诊断；重启不重置 `rectification_count` 与 `no_progress_count`。 |

---

### 3.6 边界 6：`human_decision`（Master / 人工确认、对账、升级与最终交付决策）

- **幂等键**：`{project}:{goal_id}:{run_id}:human_decision:{decision_point}:{decision_seq}`
- **摘要校验**：`request_sha256` 覆盖 `decision_point`、`decision_seq`、决策动作（`approve_resume` / `clarify` / `reconcile_resolve` / `cancel` / `accept_delivery_sim`）、绑定候选/账本引用与操作人身份。
- **关键约束**：本草案阶段 `merge_allowed = false`、`publish_allowed = false`，任何模拟决策均不执行真实合入或发布；已进入终态 `cancelled` / `halted_policy` 不可原地复活（手动重跑必须创建新 `run_id`，V1.1.2 `L433`、`L445`）。

| 编号 | 故障阶段 | 触发与现象 | `Intent`/`Observed` 与 `recovery_token` | 租约与 `epoch` 核验 | 处置规则与状态输出 |
|---|---|---|---|---|---|
| `FM-06-01` | 发出前 (`before_send`) | 主控提交人工决策前客户端断开、授权已过期/撤销、或意图未提交。 | 无有效持久化决策或 `Intent` 标记 `observed_aborted`。 | 校验操作人权限、`approval_scope` 与目标未处不可逆冲突态。 | 维持当前等待态（`needs_clarification` / `paused_reconciliation` / `awaiting_master_decision` / `escalated_human`），零状态变更、零新增消费；用户可重新确认后提交。 |
| `FM-06-02` | 已发待确认 (`sent_unacked`) | 主控已发出决策命令（如恢复、取消或核销未知账）但在收到控制库确认回执前界面断连。 | 控制面或客户端持有 `idempotency_key` 与 `recovery_token`；决策落盘状态未确认。 | 禁止静默更改决策内容重发（会触发异摘要冲突）；停止/取消命令走独立高优通道（V1.1.2 `L469`）。 | **禁止盲改重发**。保持 `paused_reconciliation`（或原等待态加 `observation_status = service_unreachable`），重连后先按 `idempotency_key` 查询决策账本：已提交则同步投影，未提交则提示用户以原载荷确认重提。 |
| `FM-06-03` | 已受理未落盘 (`accepted_unpersisted`) | 控制库事务已受理决策并生成新事件（如 `resume` 或 `cancel`），但界面广播或下游状态投影落盘前崩溃。 | 控制库决策日志已提交但事件广播/投影未完成（V1.1.2 `L463`）。 | 重启递增 `epoch`；重启默认无自动消费许可（V1.1.2 `L452`、`L693`）。 | 重启按有序事件表从 `last_contiguous_seq` 补读投影：若已提交 `cancel`，最终态定格 `cancelled`；若已提交 `approve_resume`，因发生跨进程重启，仍须先校验未决 `Intent` 与当前 `epoch`/授权有效期，确认无未决异常且保留历史消耗计数后再推进，绝不自动清零额度或绕过复核。 |
| `FM-06-04` | 重启后重放 (`replay_after_restart`) | 重启后重放旧 `human_decision`（如旧放行令牌、双击重发、或在已 `cancelled`/`halted_policy` 终态后重放恢复）。 | 核对 `idempotency_key`、`request_sha256`、`decision_seq` 与历史终态记录。 | 核验当前 `epoch`、策略撤销版本与终态不可逆约束。 | 同键同摘要幂等返回原决策回执；同键异摘要拒收 `IDEMPOTENCY_CONFLICT`；对已达终态（`halted_policy` / `cancelled`）的重放恢复命令一律拒收 **`TERMINAL_STATE_IMMUTABLE`**（需新建 `run_id` 重跑，且不得继承旧会话权限）；显式恢复不重置已用预算、整改次数与无进展计数（V1.1.2 `L211`）。 |

---

## 4. 停机守卫、诊断留证与跨重启守恒不变量

### 4.1 强制停机与升级守卫清单

下表与 `recovery_checks/fault_matrix.json` 中的 `stop_guards`（`SG-01` ～ `SG-10`）完全一致：

| 守卫编号 | 触发条件 | 错误码 | 目标状态 | 阻断行为 | 必填诊断留证字段 | 下一步动作 |
|---|---|---|---|---|---|---|
| `SG-01` | `approval_scope.revoked == true` 或策略版本撤销当前许可 | `AUTH_REVOKED` | `halted_policy` | 立即关闭发送门，废止未用许可；零新增受理、零外发（V1.1.2 `L532`）。 | `guard_id`, `event_id`, `seq`, `epoch`, `policy_version`, `revoked_at_sec`, `blocked_boundary`, `remaining_budget` | 终止本运行；如需继续须由 Master 签发新授权并新建 `run_id`。 |
| `SG-02` | `now_sec >= expires_at`（含休眠唤醒后时钟复核） | `AUTH_EXPIRED` | `halted_policy` | 动作前拒收，零新增受理、零外发（V1.1.2 `L700`）。 | `guard_id`, `event_id`, `seq`, `epoch`, `now_sec`, `expires_at`, `blocked_boundary`, `remaining_budget` | 终止本运行；展示中断点与未决写入，待 Master 重新授权。 |
| `SG-03` | `project` 未登记、属于旧别名、`project != approval_scope.project`、`project != project_id`、同 `run_id` 跨目标（`goal_id != expected_goal_id`）或错尝试（`attempt_id != active_attempt_id`） | `SCOPE_CONFLICT` / `REJECTED_ALIAS` / `PROJECT_MISMATCH` / `GOAL_MISMATCH` / `ATTEMPT_MISMATCH` | `halted_policy`（单条越权/错目标/错尝试事件在乱序暂存前即刻拒收并保持原运行状态不被污染） | 位于乱序暂存与所有模拟动作之前：入口即拒，零受理、零扣预算、零游标移动（`last_contiguous_seq` 不变）、不写 `out_of_order_buffer` 与 `seen_event_ids`。 | `guard_id`, `event_id`, `seq`, `expected_project`, `observed_project`, `observed_project_id`, `expected_goal_id`, `observed_goal_id`, `expected_attempt_id`, `observed_attempt_id`, `approval_scope_project` | 保留违规事件审计摘录，隔离拒绝并通知 Master 核查来源。 |
| `SG-04` | `seq != event_seq`、同一 `(run_id, seq)` 收到不同负载/绑定摘要、或复用已见 `event_id`（无论 `committed` 还是 `buffered` 态，含跨重启）递增 `seq` 或改写负载 | `SEQ_ALIAS_CONFLICT` / `SEQ_CONFLICT` / `EVENT_ID_CONFLICT`（契约等价码 `DUPLICATE_EVENT_ID_CONFLICT`） | `paused_reconciliation`（单条冲突事件在动作与游标前即刻拒收，持续/破坏性冲突升级 `halted_policy`） | 先于 `epoch`/`seq`/乱序暂存核查持久化 `seen_event_ids`：同 `event_id` + 同 `seq` + 同 24 字段规范 `fingerprint` 判为完全相同重放去重（`EVENT_ID_DUPLICATE` / `BUFFERED_EVENT_DUPLICATE`）；否则拒收 `EVENT_ID_CONFLICT`，零受理、零扣预算、不移动 `last_contiguous_seq`、不污染 `out_of_order_buffer`、原记录完整保留。 | `guard_id`, `run_id`, `event_id`, `seq`, `event_seq`, `existing_fingerprint`, `incoming_fingerprint`, `existing_status`, `existing_payload_sha256`, `incoming_payload_sha256`, `last_contiguous_seq` | 停止自动消费或隔离拒绝，保持原记录与游标不变，导出冲突轨迹供对账或人工介入。 |
| `SG-05` | 越权角色/动作、目的地集合企图扩大、或 Enra 载荷企图携带执行授权 | `PERMISSION_DENIED` / `DESTINATION_WIDENING_FORBIDDEN` / `ENRA_AUTHORITY_FORBIDDEN` | `halted_policy` | 写前/发前阻断，任务目的地集合维持只收紧不扩大（V1.1.2 `L538-L545`）。 | `guard_id`, `producer`, `action`, `allowed_actions`, `allowed_destinations`, `requested_destination`, `policy_version` | 阻断越权调用并留证；公开协作需从获准独立模板新建隔离任务。 |
| `SG-06` | `used_calls`、`used_tokens + reserved_unknown_tokens`、`elapsed_sec` 或免费端点故障子限额任一超限 | `BUDGET_EXHAUSTED` | `halted_policy` | 预留事务拒收，关闭后续节点派发，禁止拆子任务绕限（V1.1.2 `L295`、`L332`）。 | `guard_id`, `budget_limit`, `used_calls`, `used_tokens`, `reserved_unknown_tokens`, `elapsed_sec`, `requested_upper_bound`, `completed_milestones` | 停止后续节点，向 Master 展示剩余证据、已完成阶段与预算缺口。 |
| `SG-07` | 用量未知（502/断线/无回执）或上游记零（`tokens == 0`）但字段不全（`usage_complete != true` 或缺必填计量字段） | `USAGE_INCOMPLETE_OR_UNKNOWN` | `paused_reconciliation`（不可核销则保持冻结，禁继续消费） | 拒绝把未知/不全零值视作零消耗；按保守上界锁定预留，阻断后续消费（V1.1.2 `L215`、`L318-L324`）。 | `guard_id`, `request_id`, `reservation_id`, `reported_usage`, `missing_fields`, `conservative_upper_bound`, `usage_status`, `remaining_budget` | 保持消费冻结，等待可信回执按原 `request_id` 幂等对账或 Master 人工核销。 |
| `SG-08` | `no_progress_count >= budget_limit.max_no_progress`（例程默认 `2`，非全局授权） | `NO_PROGRESS_LIMIT_REACHED` | `escalated_human` | 停止自动重试/整改；注意权限、额度、模型锁导致的等待**不计入** `no_progress_count`（V1.1.2 `L217`）。 | `guard_id`, `no_progress_count`, `max_no_progress`, `recent_attempt_ids`, `failure_signatures`, `candidate_digests`, `remaining_budget`, `suggested_next_steps` | 转交 Master 人工介入，提供去重后的根因与差异证据。 |
| `SG-09` | `rectification_count >= budget_limit.max_rectifications`（例程默认 `2`，含首次共 3 次自动尝试，V1.1.2 `L208`） | `RECTIFICATION_LIMIT_REACHED` | `escalated_human` | 禁止自动开启第 `max_rectifications + 1` 轮整改，保护历史尝试与回执隔离。 | `guard_id`, `rectification_count`, `max_rectifications`, `attempt_history`, `lydi_evidence_gaps`, `remaining_budget`, `suggested_next_steps` | 转交 Master 裁决（人工修正、调整目标、追加授权或取消）。 |
| `SG-10` | 存储写失败、停止门开启、`epoch` 过旧或租约过期 | `STORAGE_UNAVAILABLE` / `STOP_GATE_ACTIVE` / `STALE_EPOCH` / `LEASE_EXPIRED` | `paused_reconciliation`（或 `cancelled` 若显式取消） | 先在内存关闭发送闸门再尝试落盘，不等待失败磁盘刷盘；重开零执行许可（V1.1.2 `L471-L474`）。 | `guard_id`, `current_epoch`, `incoming_epoch`, `lease_expires_at_sec`, `storage_error`, `unclosed_intent_ids` | 隔离旧执行者，恢复存储后先只读对账未闭合意图，再由 Master 显式决定是否恢复。 |

### 4.2 跨重启绝对不清零不变量（Anti-Reset Invariants）

进程崩溃、宿主退出重开、系统休眠唤醒或 Master 显式恢复时，以下持久化状态**严禁清零、回退或自动放宽**：

1. **预算与账目**：`used_calls`、`used_tokens`、`reserved_unknown_tokens`、`elapsed_sec`、`fault_budget_used` 全部持久化累加；重启后余额不得凭空增加，未知预留不得随超时或滚动窗口自动解冻（V1.1.2 `L204`、`L320`）。
2. **重试与进展计数**：`rectification_count` 与 `no_progress_count` 跨重启严格保留；人工暂停后的显式恢复另记 `resume_count`，不扣自动返工次数但绝不清零已耗额度与历史计数（V1.1.2 `L211`）。
3. **事件游标、幂等账本与持久化事件标识映射（`RPI-08`～`RPI-10`, `RPI-12`）**：`last_contiguous_seq`、已提交 `(run_id, seq)` 哈希表、`idempotency_ledger`（`idempotency_key -> request_sha256 + receipt`）、未闭合 `Intent` 列表以及 **`seen_event_ids` 持久化映射（`RPI-12`）** 必须随存储原子落盘并在重启后完整重载。其中 `RPI-12` 要求 `seen_event_ids` 同时覆盖 **`committed`（已提交）** 与 **`buffered`（乱序暂存）** 两类状态，每条记录保留 `{event_id, seq, event_type, project, goal_id, attempt_id, idempotency_key, request_sha256, candidate_sha256, receipt_sha256, fingerprint, status}`（`fingerprint` 为 24 个规范信封字段的 canonical JSON SHA-256，剔除可选过渡别名 `project_id`/`event_seq`），绝不在重启时丢失或清空，从而跨重启持续拦截复用 `event_id` 递增 `seq` 或改负载的 `EVENT_ID_CONFLICT`，并对完全相同重放准确去重（`EVENT_ID_DUPLICATE` / `BUFFERED_EVENT_DUPLICATE`）。
4. **安全与代次单调性（`RPI-07`, `RPI-11`）**：`epoch` 跨重启严格单调递增（`new_epoch = old_epoch + 1`）；任务级 `allowed_destinations` 只收紧不扩大（V1.1.2 `L540`）；终态（`awaiting_master_decision` / `escalated_human` / `halted_policy` / `cancelled`）永久不可逆。

---

## 5. 首轮后单变量故障注入与 R2 整改验证导引

遵循 `复验与交付.md` 第 4 条纪律：在首轮 12 项联合验收场景（S01～S12）全部通过后，转入二轮单变量故障注入与 R2 整改复验（对照回放器 `0.1.1-offline`）。每轮实验固定基线样例、可控时钟与环境，**每次仅改变单一故障变量**，落盘最小复现轨迹，并逐项校验：

1. **跨进程重启等价性（`FI-01`～`FI-05`）**：将单进程完整运行与“在关键边界断开、关闭存储实例、递增 `epoch` 从磁盘重载后继续”做终态、剩余预算、计数与外部外发次数（恒为 `0`）的逐字段等价性比对。
2. **并发受理与预算竞争（`FI-06`～`FI-08`）**：同一 `idempotency_key` 并发同摘要/异摘要竞争，以及最后一份调用/Token 额度并发争抢，验证最多一方受理且零双扣。
3. **有界事件重排与重复投递（`FI-09`～`FI-12`）**：在窗口内枚举乱序、缺口与重复投递，验证不跨缺口（`event_gap`）、不倒退、终态免疫迟到事件。
4. **复合叠加边界（`FI-13`～`FI-20`）**：用量不完整（上游记零但 `usage_complete = false`）叠加重启与迟到回执重放（对齐 V1.1.2 L05 `L1334`）、候选漂移/旧回执隔离、整改与无进展计数跨重启守恒、`STALE_EPOCH`、存储写失败闭门与策略守卫。
5. **R2 四情景作用域绑定与持久化 `event_id` 唯一性复验（`FI-21`～`FI-24`）**：分别在**正常流（`FI-21`）**、**乱序暂存（`FI-22`）**、**跨进程重启（`FI-23`）**、**重复投递（`FI-24`）**四种情况下，系统性验证错目标（`GOAL_MISMATCH`）、错尝试（`ATTEMPT_MISMATCH`）、同 `event_id` 递增 `seq` 或改负载（`EVENT_ID_CONFLICT`）与完全相同重放（`EVENT_ID_DUPLICATE` / `BUFFERED_EVENT_DUPLICATE`），逐项断言：`simulated_accept_count` 增量=0、`external_dispatch_count`=0、`calls_used`/`tokens_used` 增量=0、`last_contiguous_seq` 增量=0、`out_of_order_buffer` 未污染、原 `seen_event_ids` 记录完整保留。

完整的 24 格机器可读故障矩阵、10 条停机守卫、12 条跨重启不清零不变量（`RPI-01`～`RPI-12`）与 24 条单变量故障注入用例（`FI-01`～`FI-24`）见产物文件：`recovery_checks/fault_matrix.json`。
