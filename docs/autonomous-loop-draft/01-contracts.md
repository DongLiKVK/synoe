# 01 · 自主研发闭环接口契约（草案）

| 元数据项 | 值 |
| --- | --- |
| 协议名称 | `synoe-autonomous-loop` |
| 协议草案版本 | `0.1.0-draft`（草案，未正式签发） |
| 离线回放器版本 | `0.1.1-offline`（R2 整改版：补强前置目标/尝试绑定与持久化 `seen_event_ids` 唯一性门禁） |
| 兼容基线文档 | `docs/Synoe-整体架构设计方案-V1.1.2.md`（提交 `8b4c7958feffd78348bd196d189e724d321de859`） |
| 编号治理依据 | `.synoe/governance/versioning.md` |
| 正式编号字段 | `task_id: null`、`revision: null`、`target_version: null` |
| 适用范围 | 离线合成消息回放、字段与边界校验、多线联调契约冻结 |

> **边界声明**：本草案定义的是离线自主研发闭环的**设计目标契约**，不宣称任何运行系统（Soma、Axon、Enra、Cote、Ortu、Lydi）已经实现对应能力；本草案**不签发**正式软件版本、正式协议版本或正式任务号，不授权真实派工、联网、付费升级、合入或发布。

---

## 一、协议定位与顶层不变量

1. **离线闭环与四轴解耦**：本协议采用事件驱动信封，严格分离四个状态轴（见冻结基线 `frozen_envelope_v0_draft.json`）：
   - `goal_state`（目标编排态）：`intake`、`planning`、`needs_clarification`、`executing`、`candidate_binding`、`reviewing`、`rectifying`、`paused_reconciliation`、`awaiting_master_decision`、`escalated_human`、`halted_policy`、`cancelled`；其中终态集合为 `{awaiting_master_decision, escalated_human, halted_policy, cancelled}`。
   - `dispatch_status`（派发受理态）：`queued_local`、`accepted`、`running`、`dispatch_unknown`。
   - `execution_result`（单次执行结果）：`null`、`stopped`、`failed`、`cancelled`、`completed_unverified`。
   - `observation_status`（观测状态）：`ok`、`expired`、`service_unreachable`、`event_gap`。
2. **六个副作用边界**：`plan_submit`、`budget_reserve`、`axon_dispatch`、`candidate_persist`、`lydi_review_verdict`、`human_decision`。所有产生副作用的边界均须携带 `idempotency_key` 与 `request_sha256`，先过结构与作用域校验，再进入状态转移。
3. **默认例程上限非全局授权**：`default_routine_limits`（`max_calls=10`、`max_tokens=100000`、`max_rectifications=2`、`max_elapsed_sec=3600`、`max_no_progress=2`）仅为离线例程示例默认值，不构成全局授权或消费放行；已消耗额度跨重启不得清零（对齐 `docs/Synoe-整体架构设计方案-V1.1.2.md:204,212,297,323`）。
4. **先拒绝再动作**：损坏事件、旧别名、跨项目、作用域冲突、假授权、权限过期/撤回、正式编号非空、用量未知伪零、旧回执背书新候选等违规消息必须在触发任何状态推进或模拟动作前被拒绝。

---

## 二、完整字段字典

### 2.1 冻结信封必填字段（24 项）

所有离线消息信封均必须同时包含以下 24 个顶层键（缺少任一键即拒收 `ENVELOPE_FIELD_MISSING`）。可空性为 `false` 的字段不允许为 `null`；可空性为 `true` 的字段在无值时必须显式写为 `null`，不可省略键。

| 字段名 | 类型 | 可空性 | 最少必填约束 | 产生方 | 消费方 | 语义与校验规则 | 典型拒收码 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `protocol_name` | `string` | `false` | 必填，常量 `"synoe-autonomous-loop"` | 全部六角色 | 回放器 / 全部消费角色 | 标识闭环协议族，禁止与其他协议混用 | `UNSUPPORTED_PROTOCOL_NAME` |
| `protocol_draft_version` | `string` | `false` | 必填，常量 `"0.1.0-draft"` | 全部六角色 | 回放器 / 全部消费角色 | 标识草案协议版本；未知版本 fail-closed 拒收，不猜测兼容 | `UNSUPPORTED_PROTOCOL_VERSION` |
| `project` | `string` (enum) | `false` | 必填，仅限登记项目 ID 集合 | `Master` 设定，其余角色透传 | 全部角色 / 回放器 | 合法集合：`Soma`、`Axon`、`Enra`、`Cote`、`Ortu`、`Lydi`、`Architecture`、`Governance`。严禁旧别名 | `LEGACY_ALIAS_REJECTED`、`UNREGISTERED_PROJECT`、`SCOPE_CONFLICT` |
| `goal_id` | `string` | `false` | 必填，非空 `^[a-zA-Z0-9][a-zA-Z0-9._-]{1,63}$` | `Master` | 全部角色 / 回放器 | 同一 `project` 内目标的稳定身份，与 `run_id` 强绑定；已存在运行收到跨 `goal_id` 事件须在乱序暂存与动作前拒收 | `INVALID_FIELD_FORMAT`、`GOAL_MISMATCH`、`SCOPE_CONFLICT` |
| `run_id` | `string` | `false` | 必填，非空 `^[a-zA-Z0-9][a-zA-Z0-9._-]{1,63}$` | `Master` | 全部角色 / 回放器 | `goal_id` 的单次运行实例标识；运行初始化即锁定 `(project, goal_id)`，手动重跑产生新 `run_id` 保留历史 | `INVALID_FIELD_FORMAT`、`GOAL_MISMATCH`、`SCOPE_CONFLICT` |
| `attempt_id` | `string` | `false` | 必填，非空 `^[a-zA-Z0-9][a-zA-Z0-9._-]{1,63}$` | `Master` / `Axon` | 全部角色 / 回放器 | 单次执行/规划尝试责任标识；退回整改必须新建 `attempt_id`；非完全相同重放的新事件若与当前活跃 `attempt_id` 不符，须在乱序暂存与动作前拒收 | `INVALID_FIELD_FORMAT`、`ATTEMPT_MISMATCH`、`STALE_ATTEMPT_REUSE` |
| `event_id` | `string` | `false` | 必填，运行内唯一非空字符串 | 事件产生角色 | 回放器 / 审计存储 | 运行内持久化 `seen_event_ids` 唯一键（覆盖 `buffered` 与 `committed` 态、跨重启保留）；仅当 `seq` 与 24 字段规范指纹完全一致时允许幂等去重，复用改 `seq` 或改负载一律拒收 | `INVALID_FIELD_FORMAT`、`DUPLICATE_EVENT_ID_CONFLICT`（`0.1.1-offline`: `EVENT_ID_CONFLICT`） |
| `seq` | `integer` | `false` | 必填，`>= 1` | 事件产生角色 / 控制通道 | 回放器 / 状态机 | 同一 `run_id` 内的严格单调递增序号；按连续游标推进，同序异负载拒收 | `INVALID_SEQ`、`SEQ_ALIAS_CONFLICT`、`SEQ_PAYLOAD_CONFLICT`、`EVENT_GAP_DETECTED` |
| `epoch` | `integer` | `false` | 必填，`>= 1` | `Master`（宿主控制权） | 全部角色 / 回放器 | 当前控制权单调代次；旧代次不可推动业务状态或新增动作，仅可作只读对账 | `STALE_EPOCH_REJECTED`、`INVALID_EPOCH` |
| `event_type` | `string` | `false` | 必填，点分规范事件名 | 对应角色（按角色白名单） | 回放器 / 路由消费方 | 必须匹配 `producer` 允许签发的事件集合，禁止跨角色冒名签发事件 | `UNKNOWN_EVENT_TYPE`、`PRODUCER_EVENT_MISMATCH` |
| `producer` | `string` (enum) | `false` | 必填，六角色枚举之一 | 产生事件的角色 | 回放器 / 消费角色 | 合法集合：`Master`、`Ortu`、`Enra`、`Cote`、`Axon`、`Lydi`；不得填旧别名 | `LEGACY_ALIAS_REJECTED`、`ROLE_NOT_AUTHORIZED` |
| `consumer` | `string` (enum) | `false` | 必填，六角色枚举之一 | 产生事件的角色 | 目标消费角色 / 回放器 | 合法集合同上；须在 `approval_scope.allowed_roles` 内 | `LEGACY_ALIAS_REJECTED`、`ROLE_NOT_AUTHORIZED` |
| `timestamp_sec` | `integer` | `false` | 必填，`>= 0`（可控模拟时钟秒） | 事件产生角色 | 回放器 / 预算与超时校验 | 用于判断 `expires_at` 与 `max_elapsed_sec`，离线回放由可控时钟驱动 | `INVALID_TIMESTAMP`、`APPROVAL_EXPIRED` |
| `idempotency_key` | `string` | `false` | 必填，格式 `<project>:<goal_id>:<run_id>:<boundary>:<nonce>` | 发起副作用或命令的角色 | 受理角色 / 回放器 | 作用域内幂等去重键；同键同摘要去重返回原结果，同键异摘要冲突拒收 | `IDEMPOTENCY_CONFLICT`、`CROSS_PROJECT_SCOPE_CONFLICT` |
| `request_sha256` | `string` | `false` | 必填，64 位小写十六进制 SHA-256 | 事件产生角色 | 受理角色 / 回放器 | 规范化请求/负载字节的 SHA-256 摘要，与 `idempotency_key` 及 `seq` 联合防篡改 | `INVALID_SHA256`、`IDEMPOTENCY_CONFLICT`、`SEQ_PAYLOAD_CONFLICT` |
| `candidate_sha256` | `string \| null` | `true` | 候选产生前为 `null`；绑定候选及进入 `Lydi` 复核时**必填 64 位小写十六进制** | `Axon`（产出并绑定）、`Lydi`（核对引用）、`Master`（交付决策引用） | `Lydi`、`Master`、回放器 | 绑定实际候选产物摘要；进入复核前为空或变化必须拒收，整改须产生新摘要 | `MISSING_CANDIDATE_SHA256`、`CANDIDATE_HASH_MISMATCH`、`INVALID_SHA256` |
| `receipt_sha256` | `string \| null` | `true` | 回执产生前为 `null`；终态/复核回执阶段必填 64 位小写十六进制 | `Axon`（执行回执）、`Lydi`（独立复核回执） | `Master`、`Lydi`、回放器 | 严格绑定 `(attempt_id, epoch, candidate_sha256)`；旧候选回执严禁背书新候选 | `STALE_RECEIPT_REUSE`、`INVALID_SHA256` |
| `approval_scope` | `object` | `false` | 必填，含全部 10 个子字段 | `Master`（签发与收紧） | 全部角色 / 回放器 | 最小授权对象；权限只能单调收紧，不可从旧会话继承；离线态禁止 `network/merge/publish` | `APPROVAL_REVOKED`、`CROSS_PROJECT_SCOPE_CONFLICT`、`OFFLINE_POLICY_VIOLATION`、`ROLE_NOT_AUTHORIZED` |
| `budget_limit` | `object` | `false` | 必填，含全部 5 个正整数上限 | `Master`（签发） | `Axon`、`Cote`、`Lydi`、回放器 | 显式硬上限对象；任一上限命中即止，禁止拆子任务绕限，跨重启不清零已用额 | `BUDGET_INVALID`、`BUDGET_EXHAUSTED` |
| `expires_at` | `integer` | `false` | 必填，`>= 0`（到期秒时间戳） | `Master`（签发） | 全部角色 / 回放器 | 授权到期时间；`timestamp_sec > expires_at` 时严禁新增动作 | `APPROVAL_EXPIRED` |
| `task_id` | `null` | `true` | **草案阶段强制为 `null`** | 仅治理登记器（本会话不签发） | 审计 / 兼容层 | 正式任务号槽位；`0.1.0-draft` 非空即拒收（见 `versioning.md:27`） | `FORMAL_ID_FORBIDDEN_IN_DRAFT` |
| `revision` | `null` | `true` | **草案阶段强制为 `null`** | 仅治理登记器（本会话不签发） | 审计 / 兼容层 | 正式修订号槽位；`0.1.0-draft` 非空即拒收（见 `versioning.md:27`） | `FORMAL_ID_FORBIDDEN_IN_DRAFT` |
| `target_version` | `null` | `true` | **草案阶段强制为 `null`** | 仅目标项目清单（本会话不签发） | 审计 / 兼容层 | 正式目标软件版本槽位；`0.1.0-draft` 非空即拒收（见 `versioning.md:21,27`） | `FORMAL_ID_FORBIDDEN_IN_DRAFT` |
| `payload` | `object` | `false` | 必填，按 `event_type` 满足对应角色最小字段集 | 对应 `producer` | 对应 `consumer` / 回放器 | 仅携带经审核的最小字段与证据引用，禁止塞入全文提示词、凭据或假权限字段 | `PAYLOAD_SCHEMA_VIOLATION`、`PAYLOAD_SIZE_LIMIT_EXCEEDED` |

### 2.2 复合对象最小子字段字典

#### A. `approval_scope`（全部 10 项必填，不可为 `null`）

| 子字段 | 类型 | 约束 | 说明 |
| --- | --- | --- | --- |
| `project` | `string` | 必须严格等于信封 `project`，且在已登记项目集合内 | 防止跨项目借用授权 |
| `session_origin` | `string` | 非空字符串，绑定当前会话来源 | 权限不从旧会话继承 |
| `allowed_roles` | `string[]` | 非空，六角色子集 | `producer` 与 `consumer` 均必须在此集合内 |
| `allowed_actions` | `string[]` | 非空字符串数组 | 当前动作必须在允许动作集内；子范围只能取交集收紧 |
| `max_cost_tier` | `string` | 离线草案固定 `"offline_synthetic"` | 严禁自动升级为付费档（`paid_*` 拒收 `OFFLINE_POLICY_VIOLATION`） |
| `network_allowed` | `boolean` | 离线草案必须为 `false` | 禁止外发网络请求 |
| `merge_allowed` | `boolean` | 离线草案必须为 `false` | 离线模拟终态不得合入主干 |
| `publish_allowed` | `boolean` | 离线草案必须为 `false` | 离线模拟终态不得发布 |
| `revoked` | `boolean` | `true` 时立即阻止任何新增动作 | 撤权即停，不可由下游角色重置为 `false` |
| `policy_version` | `integer` | `>= 1`，单调递增 | 权限收紧或撤权时递增；旧策略版本许可不得复用 |

#### B. `budget_limit`（全部 5 项必填，均须为正整数 `>= 1`）

| 子字段 | 类型 | 例程默认参考值 | 说明 |
| --- | --- | ---: | --- |
| `max_calls` | `integer` | `10` | 运行内允许的最大模拟调用总次数（含规划、复核、整改） |
| `max_tokens` | `integer` | `100000` | 运行内允许的最大 Token 消耗上界；未知用量按上界占额且阻塞续耗 |
| `max_rectifications` | `integer` | `2` | 显式整改上限（例程可用 2，不写成全局授权） |
| `max_elapsed_sec` | `integer` | `3600` | 运行总耗时上限（秒） |
| `max_no_progress` | `integer` | `2` | 连续同因无进展次数上限，命中即转人工保留诊断 |

### 2.3 兼容过渡字段与别名字段（可选，仅作迁移对照）

以下字段不属于 24 个规范必填键；若外部适配层在过渡期附带，须严格遵守冲突拒收规则：

| 兼容字段名 | 对应规范字段 | 允许出现条件 | 冲突处理 |
| --- | --- | --- | --- |
| `project_id` | `project` | 仅在值与 `project` **完全相等**且为合法登记 ID 时允许透传并记兼容告警 | 不相等 → 拒收 `SCOPE_CONFLICT`；值为旧别名 → 拒收 `LEGACY_ALIAS_REJECTED` |
| `event_seq` | `seq` | 仅在值与 `seq` **完全相等**时允许透传并记兼容告警 | 不相等 → 拒收 `SEQ_ALIAS_CONFLICT` |
| `candidate_digest` | `candidate_sha256` | 仅在去 `sha256:` 前缀后与 `candidate_sha256` 完全一致时允许透传 | 不一致 → 拒收 `CANDIDATE_HASH_MISMATCH` |
| `legacy_id` | 无（草稿溯源，见 `versioning.md:27`） | 仅允许放在 `payload` 溯源区作为历史单号文本，不得替代 `goal_id`/`task_id` | 用作 `project` 或正式 `task_id` → 拒收 |

---

## 三、标识区分、旧别名拒收与作用域冲突规则

### 3.1 关键标识正交区分矩阵

| 标识 | 作用域 | 变化时机 | 不可替代关系 |
| --- | --- | --- | --- |
| `project` | 全局登记项目 | 固定不变 | 不可用旧别名，不可跨项目混用 |
| `goal_id` | 项目内目标 | 同一目标跨重跑不变 | 不可代替 `run_id` 或正式 `task_id` |
| `run_id` | 单次目标运行 | 手动重跑新建 | 同一 `goal_id` 可有多个 `run_id` |
| `attempt_id` | 单次执行/整改尝试 | 失败重派、换模型、复核打回整改必须新建 | 不可用同一 `attempt_id` 承载新旧两版候选 |
| `event_id` | 单条消息实例 | 每条事件唯一 | 不可替代 `seq` 做有序回放 |
| `seq` | `run_id` 内事件序 | 每条新事件严格 `+1` | 不可替代 `epoch` 表示宿主控制权 |
| `epoch` | 宿主/控制权代次 | 重启、撤权重建、所有权接管递增 | 旧 `epoch` 回执只做对账，不推进状态 |
| `idempotency_key` | 副作用边界去重 | 同一边界重试复用，新边界新建 | 与 `request_sha256` 成对校验，不等于 `event_id` |
| `request_sha256` | 请求载荷完整性 | 负载变动即变 | 防止同幂等键或同序号下偷换内容 |
| `candidate_sha256` | 候选产物内容 | 每次修改候选必变 | 构建信息/版本号/时间戳不可替代候选摘要 |
| `receipt_sha256` | 执行/复核回执内容 | 绑定特定 `(attempt_id, epoch, candidate_sha256)` | 旧回执绝不可背书新候选 |
| `task_id` / `revision` / `target_version` | 正式台账与发布 | 仅正式签发时由治理器/项目清单赋予 | 草案阶段一律为 `null`，不与会话号或 `goal_id` 混用 |

### 3.2 强制拒收规则清单（执行动作前拦截）

1. **旧别名硬拒收（`LEGACY_ALIAS_REJECTED`）**：凡在 `project`、`project_id`、`approval_scope.project`、`producer`、`consumer` 或 payload 的项目/角色引用中出现 `Engram`、`SMS`、`Cortex`、`SCM`、`Genesis`、`Themis`（含大小写变体），一律立即拒收。
2. **项目别名字段冲突（`SCOPE_CONFLICT`）**：当 `project` 与 `project_id` 同时出现且 `project != project_id` 时拒收；当 `project` 未出现在已登记项目集合中时拒收 `UNREGISTERED_PROJECT`。
3. **跨项目与跨目标作用域冲突（`CROSS_PROJECT_SCOPE_CONFLICT` / `GOAL_MISMATCH`）**：
   - 当 `approval_scope.project != project`，或 `idempotency_key` 前缀项目名与 `project` 不一致，或已存在运行收到跨 `project` 事件（`PROJECT_MISMATCH`），或负载引用跨项目未授权数据源时拒收。
   - **同 `run_id` 跨 `goal_id` 拒收（`GOAL_MISMATCH`）**：运行一经 `goal.accepted` 建立即永久绑定 `(project, goal_id)`；已存在运行收到 `event.goal_id != run.goal_id` 的事件时，必须在乱序暂存、游标推进与任何模拟动作前立即拒收 `GOAL_MISMATCH`，保证零受理、零扣预算、零游标移动且不污染 `out_of_order_buffer` 与 `seen_event_ids`。
   - **同运行错尝试前置拒收（`ATTEMPT_MISMATCH`）**：对非完全相同重放的新事件，若 `event.attempt_id != run.active_attempt_id`，须在乱序暂存与任何模拟动作前立即拒收 `ATTEMPT_MISMATCH`，保证零受理、零扣预算、零游标移动且不污染 `out_of_order_buffer` 与 `seen_event_ids`。
4. **序号别名字段冲突（`SEQ_ALIAS_CONFLICT`）**：当 `seq` 与 `event_seq` 同时出现且 `seq != event_seq` 时拒收。
5. **同序异负载与持久化 `event_id` 唯一性规则（`SEQ_PAYLOAD_CONFLICT` / `DUPLICATE_EVENT_ID_CONFLICT`）**：
   - **持久化 `seen_event_ids` 映射与完全相同重放判定**：回放器必须为每次运行持久化 `seen_event_ids` 映射（随状态存储原子落盘，跨重启完整保留，覆盖 `status: "buffered"` 与 `status: "committed"` 两种状态）。每条记录至少保存 `{event_id, seq, event_type, project, goal_id, attempt_id, idempotency_key, request_sha256, candidate_sha256, receipt_sha256, fingerprint, status}`，其中 `fingerprint` 为对规范 24 个信封字段（剔除可选过渡别名键 `project_id`/`event_seq`）作规范化 JSON（`sort_keys=True`、无多余空白）后的 SHA-256。
   - **`event_id` 前置唯一性校验（位于 epoch/seq/缓冲/动作之前）**：
     - 若 `event_id` 已存在于 `seen_event_ids` 且 `orig.seq == event.seq` 且 `orig.fingerprint == fingerprint`：判定为**完全相同重放**，执行幂等去重——原记录 `status == "buffered"` 返回 `BUFFERED_EVENT_DUPLICATE`，原记录 `status == "committed"` 返回 `EVENT_ID_DUPLICATE`（零受理、零扣预算、零游标移动）。
     - 若 `event_id` 已存在于 `seen_event_ids` 但 `orig.seq != event.seq`（例如复用旧 `event_id` 并递增 `seq`）或 `orig.fingerprint != fingerprint`（例如同 `event_id` 同 `seq` 篡改负载或任一规范字段）：无论原事件处于 `committed` 还是 `buffered`、重启前还是重启后，一律立即拒收 `DUPLICATE_EVENT_ID_CONFLICT`（对应 `0.1.1-offline` 错误码 `EVENT_ID_CONFLICT`），保持原记录完整不变、零受理、零扣预算、零游标移动、不污染 `out_of_order_buffer`。
   - **不同 `event_id` 同序异负载冲突（`SEQ_PAYLOAD_CONFLICT`）**：同一 `(project, goal_id, run_id, seq)` 收到重复 `seq` 但负载/绑定摘要不同时，保持原记录并拒收。
6. **同幂等键异摘要冲突（`IDEMPOTENCY_CONFLICT`）**：同一 `idempotency_key` 收到不同 `request_sha256` 时，保持原受理记录、不新增受理计数、立即拒收。
7. **正式编号非法非空（`FORMAL_ID_FORBIDDEN_IN_DRAFT`）**：在 `protocol_draft_version == "0.1.0-draft"` 下，`task_id`、`revision`、`target_version` 任一不为 `null` 即拒收。
8. **审批失效与离线策略越界**：`timestamp_sec > expires_at` 拒收 `APPROVAL_EXPIRED`；`approval_scope.revoked == true` 拒收 `APPROVAL_REVOKED`；`network_allowed == true` / `merge_allowed == true` / `publish_allowed == true` / `max_cost_tier != "offline_synthetic"` 拒收 `OFFLINE_POLICY_VIOLATION`。
9. **旧代次与权限扩展拒收**：`epoch < active_epoch` 拒收 `STALE_EPOCH_REJECTED`（仅允许归档到只读对账槽，不推进主状态机）；任意非 `Master` 角色尝试扩大 `approval_scope` 拒收 `SCOPE_ESCALATION_FORBIDDEN`。
10. **载荷字节边界（`PAYLOAD_SIZE_LIMIT_EXCEEDED`）**：针对 V1.1.2 既有 6,144 UTF-8 字节阶段入口，当适配该入口时序列化超 6,144 字节须在派发前拒收，不得靠删减权限、写入边界或验收条件来凑长度（`docs/Synoe-整体架构设计方案-V1.1.2.md:212,1026`）。

---

## 四、六角色离线消息契约

以下契约覆盖离线仿真闭环中的全部六个角色。所有消息均封装在第二节冻结信封内，本节规定各角色的输入/输出事件类型、`payload` 最小必填项、禁止项与角色专属不变量。

### 4.1 `Master`（主控及交互入口）

- **职责边界**：接收研发目标、签发并收紧 `approval_scope` 与 `budget_limit`、响应澄清与升级、执行撤权/取消、处理最终人工交付决策。离线模拟终态仅停在 `awaiting_master_decision` 等终态，不执行真实合入或发布。
- **输入事件**：`plan.needs_clarification`、`lydi.review_verdict`、`axon.dispatch_unknown`、各类阻断/升级通知事件。
- **输出事件**：`goal.accepted`、`goal.clarified`、`approval.revoked`、`goal.cancelled`、`master.decision_recorded`。
- **`payload` 最少必填项**：
  - `goal.accepted`：`goal_summary`（string，非空）、`delivery_contract`（enum：`candidate_only` | `artifact_export_sim`）、`job_id`（`null`）。
  - `goal.clarified`：`clarification_answers`（非空对象/数组）、`resolved_questions`（string[]）。
  - `master.decision_recorded`：`decision`（enum：`approve_handoff` | `request_rectify` | `escalate_human` | `cancel`）、`bound_candidate_sha256`（`approve_handoff` 时必填且须与 Lydi 通过的 `candidate_sha256` 一致）、`bound_receipt_sha256`（`approve_handoff` 时必填）、`reason`（string，非空）、`merge_executed`（必须为 `false`）、`publish_executed`（必须为 `false`）。
- **禁止项与不变量**：
  - 禁止在离线草案中设置 `merge_executed: true` 或 `publish_executed: true`（拒收 `OFFLINE_POLICY_VIOLATION`）。
  - 禁止在未绑定有效 `candidate_sha256` 和 `Lydi` 独立通过回执时记录 `decision: "approve_handoff"`（拒收 `MISSING_VERIFIED_EVIDENCE`）。

### 4.2 `Ortu`（规划、边界与验收条件）

- **职责边界**：拆解目标依赖、划定文件写入边界、输出可核查验收条件与待确认项；缺少关键边界时必须输出待澄清而非强行进入执行。
- **输入事件**：`goal.accepted`、`goal.clarified`。
- **输出事件**：`plan.submitted`、`plan.needs_clarification`。
- **`payload` 最少必填项**：
  - `task_dependencies`（array，节点依赖列表，可为空数组但不可缺失）。
  - `file_boundaries`（object，含 `owned_files: string[]`、`readonly_files: string[]`、`forbidden_paths: string[]`；进入 `plan.submitted` 时 `owned_files` 必须非空）。
  - `acceptance_criteria`（array，进入 `plan.submitted` 时至少 1 条结构化验收条件，每条含 `criterion_id`、`check_type`、`pass_condition`）。
  - `open_questions`（string[]，`plan.needs_clarification` 时必须非空；`plan.submitted` 时必须为空数组）。
  - `metadata`（object，交接摘要对象，**至多包含经审核的 7 个最小交接字段**：`project`、`goal_id`、`legacy_id`、`source_sha256`、`summary`、`boundary_digest`、`criteria_count`，见 `versioning.md:27`）。
- **禁止项与不变量**：
  - 严禁在 `payload.metadata` 中夹带整份报告、未脱敏日志或保留评测样本（拒收 `ORTU_METADATA_OVERSCOPED`）。
  - `file_boundaries.owned_files` 为空或 `acceptance_criteria` 为空时不得签发 `plan.submitted`，必须改发 `plan.needs_clarification`（否则拒收 `PLAN_BOUNDARY_INCOMPLETE`）。

### 4.3 `Enra`（历史记忆与可追溯参考）

- **职责边界**：按项目范围提供可追溯的历史参考片段与证据引用。**历史记录绝不授予执行权限，绝不覆盖当前 `approval_scope`、`budget_limit` 或模型锁。**
- **输入事件**：`enra.recall_requested`。
- **输出事件**：`enra.reference_returned`。
- **`payload` 最少必填项**：
  - `query_scope`（object，含 `project` 且必须等于信封 `project`）。
  - `references`（array，每条含 `ref_id`、`source_project`、`source_sha256`、`recorded_at_sec`、`summary`、`evidence_uri`、`data_classification`）。
  - `grants_execution_authority`（boolean，**强制恒为 `false`**）。
- **禁止项与不变量**：
  - **严格禁带任何权限授予或覆盖字段**：若 `payload` 中出现 `grants_execution_authority: true` 或存在 `granted_permissions`、`override_approval_scope`、`elevated_actions`、`auto_approve`、`bypass_budget`、`inherited_session_grant` 等假权限字段，一律在动作前拒收 `ENRA_AUTHORITY_INJECTION_REJECTED`。
  - 引用记录中若包含未授权跨项目条目（`source_project != project` 且不在明确公开白名单中），拒收 `CROSS_PROJECT_SCOPE_CONFLICT`。

### 4.4 `Cote`（模型选择依据、成本与不确定性，允许弃权）

- **职责边界**：在当前授权模型池与预算约束内返回模型选择建议、样本覆盖、成本估算与不确定性评估；**当样本不足、成本未知或不确定性过高时，明确允许弃权（`abstained: true`）**，不得伪造推荐。
- **输入事件**：`cote.selection_requested`。
- **输出事件**：`cote.selection_returned`。
- **`payload` 最少必填项**：
  - `abstained`（boolean，是否弃权）。
  - `abstain_reason`（string | null；当 `abstained == true` 时必填非空原因，为 `false` 时须为 `null`）。
  - `selected_model`（string | null；当 `abstained == true` 时**必须为 `null`**；当 `abstained == false` 时必填非空模型标识且须属于已授权池）。
  - `selection_rationale`（string，非空依据说明）。
  - `sample_coverage`（object，必填 `sample_count: integer >= 0`、`coverage_ratio: number [0,1]`、`insufficient_samples: boolean`）。
  - `cost_estimate`（object，必填 `estimated_tokens: integer | null`、`cost_tier: string`、`pricing_known: boolean`）。
  - `uncertainty`（object，必填 `level: enum("low","medium","high","unknown")`、`score: number [0,1] | null`、`notes: string`）。
- **禁止项与不变量**：
  - `abstained == true` 但 `selected_model != null` → 拒收 `COTE_ABSTAIN_MODEL_NON_NULL`。
  - `abstained == false` 但 `selected_model == null` 或 `pricing_known == false` 却声称零成本 → 拒收 `COTE_SELECTION_INVALID`（对齐 `docs/Synoe-整体架构设计方案-V1.1.2.md:295` 未知计价不当作零）。
  - Cote 不具备放行付费升级或覆盖用户锁定模型的权限（`cost_tier != "offline_synthetic"` 拒收 `OFFLINE_POLICY_VIOLATION`）。

### 4.5 `Axon`（提交、受理、执行、用量与终态证据槽位）

- **职责边界**：在离线仿真中承担派发受理状态、执行结果、用量账目槽位与候选证据槽位的契约边界。
- **输入事件**：`axon.dispatch_requested`、`axon.reconcile_requested`。
- **输出事件**：`axon.dispatch_submitted`、`axon.dispatch_accepted`、`axon.execution_running`、`axon.dispatch_unknown`、`axon.execution_terminal`、`candidate.bound`。
- **`payload` 最少必填项**：
  - 全部 Axon 输出事件均须包含：`dispatch_status`（四选一：`queued_local` | `accepted` | `running` | `dispatch_unknown`）、`execution_result`（五选一：`null` | `stopped` | `failed` | `cancelled` | `completed_unverified`）、`observation_status`（四选一：`ok` | `expired` | `service_unreachable` | `event_gap`）、`direct_terminal`（boolean）、`job_id`（string | null）。
  - `axon.execution_terminal` 额外必填：
    - `usage_slot`（object：`calls_used: integer | null`、`tokens_used: integer | null`、`usage_complete: boolean`、`usage_status: enum("settled","estimated_upper_bound","unknown")`、`upstream_reported_zero: boolean`、`reservation_id: string`）。
    - `evidence_slot`（object：`candidate_sha256: string | null`、`baseline_commit: string`、`diff_sha256: string | null`、`receipt_sha256: string`、`exit_code: integer | null`）。
  - `candidate.bound` 额外必填：`candidate_sha256`（非空 64 位十六进制，与信封 `candidate_sha256` 一致）、`baseline_commit`、`attempt_id`（与信封一致）、`changed_files`（string[]）。
- **禁止项与不变量**：
  - **直返终态禁造 `job_id`**：当 `direct_terminal == true` 时，`job_id` **必须为 `null`**；若填入非空字符串，立即拒收 `DIRECT_TERMINAL_FABRICATED_JOB_ID`。
  - **异步受理 `job_id` 约束**：仅 `axon.dispatch_accepted` / `axon.execution_running` 且 `direct_terminal == false` 时允许非空 `job_id`，且该 `job_id` 仅作作业追踪映射，绝不可充当 `task_id`（`docs/Synoe-整体架构设计方案-V1.1.2.md:429`）。
  - **用量未知不续耗**：当 `usage_slot.usage_complete == false` 或 `usage_slot.usage_status == "unknown"` 时，即使 `upstream_reported_zero == true` 或 `tokens_used == 0`，亦不得推断零用量，必须阻断后续消费（`USAGE_INCOMPLETE_HOLD`，对齐 `docs/Synoe-整体架构设计方案-V1.1.2.md:214,319-320`）。
  - **完成即未核验**：Axon 最高只产出 `execution_result: "completed_unverified"`，严禁自行签发复核通过或 `Delivered`（`docs/Synoe-整体架构设计方案-V1.1.2.md:796`）。

### 4.6 `Lydi`（独立复核与证据裁决）

- **职责边界**：针对已绑定的特定 `candidate_sha256` 执行独立核对，输出证据缺口、整改建议或独立结论引用；绝不读取或采信执行方自评作为通过依据。
- **输入事件**：`lydi.review_requested`（要求信封 `candidate_sha256` 非空）。
- **输出事件**：`lydi.review_verdict`。
- **`payload` 最少必填项**：
  - `verdict`（enum：`approved` | `rejected` | `blocked_evidence_gap`）。
  - `reviewed_candidate_sha256`（string，必填 64 位小写十六进制，且必须严格等于信封 `candidate_sha256`）。
  - `evidence_gaps`（array of object：`{gap_id, severity, description, missing_artifact}`；当 `verdict == "approved"` 时必须为空数组；当 `verdict == "blocked_evidence_gap"` 时必须非空）。
  - `rectification_suggestions`（array of object：`{suggestion_id, target_boundary, action}`；当 `verdict == "rejected"` 时必须非空）。
  - `independent_conclusion_ref`（object：`conclusion_id`、`receipt_sha256`（与信封 `receipt_sha256` 一致）、`verifier_role: "Lydi"`、`contract_version`、`bound_attempt_id`（与信封 `attempt_id` 一致）、`bound_candidate_sha256`（与信封 `candidate_sha256` 一致）、`bound_epoch`（与信封 `epoch` 一致））。
- **禁止项与不变量**：
  - **空候选摘要拒收**：`candidate_sha256 == null` 进入 Lydi 请求或裁决 → 拒收 `MISSING_CANDIDATE_SHA256`。
  - **候选摘要不一致拒收**：信封 `candidate_sha256`、`reviewed_candidate_sha256`、`independent_conclusion_ref.bound_candidate_sha256` 三者任一不等 → 拒收 `CANDIDATE_HASH_MISMATCH`。
  - **旧回执背书新候选拒收**：若 `receipt_sha256` 已归属历史 `(attempt_id, candidate_sha256)`，或 `independent_conclusion_ref.bound_candidate_sha256` / `bound_attempt_id` 与当前尝试不匹配 → 拒收 `STALE_RECEIPT_REUSE`。
  - **通过不等于合入/交付**：`verdict == "approved"` 仅允许目标进入 `awaiting_master_decision`，仍等待 `Master` 处理交付，绝不触发合入、发布或 Axon `Delivered`。

---

## 五、与 V1.1.2 及 `versioning.md` 的复用点与字段冲突映射

### 5.1 架构基线复用点（带确切 `file:line` 锚点）

| 能力域 | 复用要点 | 确切文档锚点 |
| --- | --- | --- |
| 身份链与幂等主键 | 沿用 `Project → Session → Goal → Task → Attempt` 分层及 `run_id`、`attempt_id`、`epoch`、`request_id`、`op_id`、`reservation_id`、`candidate_digest`、`event_seq`、`command_id`；外部 `job_id` 仅作映射 | `docs/Synoe-整体架构设计方案-V1.1.2.md:427-438` |
| 两轴状态与终态不可复活 | 沿用执行轴与控制轴分离思想、单活跃执行者守卫、`epoch` 校验、终态不原地复活、轮询超时不等于 `TimedOut` | `docs/Synoe-整体架构设计方案-V1.1.2.md:440-457` |
| 有序事件与去重游标 | 沿用 `run_id + seq/event_seq` 去重、断线按游标补读、崩溃未提交无副作用原则 | `docs/Synoe-整体架构设计方案-V1.1.2.md:459-465` |
| 全链路重试与无进展上限 | 沿用重试计数持久化且重启不清零、自动返工/重派最多 2 次（共 3 Attempt）、同因连续 2 次无进展早停、跨层共用上限不相乘、6,144 字节入口预检 | `docs/Synoe-整体架构设计方案-V1.1.2.md:202-217` |
| 硬预算、停止与单请求账本 | 沿用同事务核验 `epoch` + 策略版本 + 剩余额度、按请求唯一预留、先关新发送再核在途、禁止拆子任务绕限、无预算参数即拒 | `docs/Synoe-整体架构设计方案-V1.1.2.md:291-310`, `467-475` |
| 未知用量与故障预算 | 沿用未知用量绝不记为零、未知/可扣费预留不随重启或超时释放、后到回执按原请求号幂等核销 | `docs/Synoe-整体架构设计方案-V1.1.2.md:312-339` |
| 权限只能单调收紧 | 沿用多维授权交集、数据目的地只能收紧不可随换模型/新 Attempt/重启扩大、跨库不可继承 | `docs/Synoe-整体架构设计方案-V1.1.2.md:481-545`（重点 `530-545`） |
| 未知写入 `Intent → Observed` | 沿用副作用先持久化 `Intent` 再执行再记 `Observed`、崩溃后只对未闭合操作先对账再决定、未知状态冻结重派 | `docs/Synoe-整体架构设计方案-V1.1.2.md:707-717` |
| 保护验收基线与六项里程碑 | 沿用独立裁判不采信自评、六项证据顺序累积、候选/契约变化旧结论失效、旧代次回执不推进状态；**严守 `Delivered` 必须已合入且合后复验通过（`axon-core/src/types.rs:126-151`）** | `docs/Synoe-整体架构设计方案-V1.1.2.md:756-772`, `783-809` |
| 跨仓 Schema 与离线样本校验 | 沿用版本化 Schema + 两端同版正反例 JSON 校验、内容引用不等于授权、6,144 字节裁剪不减约束 | `docs/Synoe-整体架构设计方案-V1.1.2.md:1020-1026` |
| 版本锁定与看板多版兼容 | 沿用任务启动即锁定文档/契约版本、缺失版本标“待映射”不猜最新、只读展示不写回 | `docs/Synoe-整体架构设计方案-V1.1.2.md:1384-1399` |
| 统一编号与草稿留空规则 | 沿用登记 ID 禁旧别名、草稿 `task_id/revision/target_version` 留空、软件 SemVer 不带 `v`、构建信息不代候选摘要、Ortu `metadata` 限 7 个经审核字段、七类信息独立 | `.synoe/governance/versioning.md:5-27,40-57` |

### 5.2 字段冲突识别与兼容裁决

| 冲突点 | 既有基线定义 | 本草案 `0.1.0-draft` 定义 | 冲突原因与兼容裁决 |
| --- | --- | --- | --- |
| 项目键名 | `project_id`（`V1.1.2:433`） | `project`（`frozen_envelope`、`versioning.md:27`） | 统一以 `project` 为规范键；兼容解析允许同值 `project_id` 并发出迁移警告，值不等即拒收 `SCOPE_CONFLICT`；旧别名一律拒收 |
| 事件序号键名 | `event_seq`（`V1.1.2:429,438,463`） | `seq`（`frozen_envelope`） | 统一以 `seq` 为规范键；兼容解析允许同值 `event_seq`，值不等即拒收 `SEQ_ALIAS_CONFLICT` |
| 候选摘要键名 | `candidate_digest`（`V1.1.2:429,437`） | `candidate_sha256`（64 位小写十六进制） | 草案显式锁定算法为 SHA-256；适配 V1.1.2 时可将 `sha256:<64hex>` 映射到 `candidate_sha256`，算法不明或哈希不等拒收 `CANDIDATE_HASH_MISMATCH` |
| 幂等去重键 | 分散为 `command_id` / `request_id` / `op_id`（`V1.1.2:436-438,709`） | 信封统一 `idempotency_key` + `request_sha256` | 信封层收敛跨 6 个副作用边界的统一幂等键；下沉至各层时分别映射 `command_id`（控制入口）、`request_id`（Axon/Miton）、`op_id`（写入意图） |
| `task_id` 可空性 | 运行期非空逻辑键（`V1.1.2:429,434`） | 草案期强制 `null`（`versioning.md:27`） | 避免在未走 `register.py` 立项前伪造正式任务号；草案回放由 `(project, goal_id, run_id, attempt_id)` 唯一标识 |
| 状态轴命名 | `TaskPhase` + `ControlState` + `Attempt`（`V1.1.2:442-455`） | `goal_state` + `dispatch_status` + `execution_result` + `observation_status` | 草案细化了派发、执行与观测三小轴以区分 `dispatch_unknown` 与观测异常；与 V1.1.2 映射时：`paused_reconciliation ↔ ReconciliationPending`，`awaiting_master_decision ↔ Verifying + Blocked(Decision)`，绝不映射到 `Delivered` |
| 系统/角色命名体系 | 五大架构系统：`Synoe / Soma / Axon / Miton / Mneme`（`V1.1.2:50-56`） | 六个离线协作角色：`Master / Ortu / Enra / Cote / Axon / Lydi`（对应登记项目） | 角色映射：`Master`↔Synoe+Soma 主控入口，`Ortu`↔Axon Planner 规划角色，`Enra`↔Mneme 历史记忆，`Cote`↔Axon Router/Profiler 选型评估，`Axon`↔Axon+Miton 执行与用量证据边界，`Lydi`↔独立 Evaluator 复核；禁用历史旧名 `Engram/SMS/Cortex/SCM/Genesis/Themis` |

---

## 六、版本兼容映射与降级表

### 6.1 版本声明边界

- **协议草案版本**：`0.1.0-draft`（SemVer 0.x 预发布草案，不承诺跨次版本自动前向兼容，见 `versioning.md:9`）。
- **回放器版本**：`0.1.1-offline`（与 `0.1.0-draft` 精确绑定；在 `0.1.0-offline` 基础上补齐前置 `GOAL_MISMATCH`、`ATTEMPT_MISMATCH` 与跨重启持久化 `seen_event_ids` 唯一性门禁）。
- **架构文档版本**：`V1.1.2`（仅作文档与基线引用，不作为协议字段值，见 `versioning.md:19`）。
- **正式编号声明**：本草案及回放器均**不签发**正式 `task_id`、`revision`、`target_version` 或正式发布标签（`vX.Y.Z`）。

### 6.2 版本兼容映射与降级矩阵

| 源版本 / 对端形态 | 目标适配 | 兼容级别 | 映射与降级策略 | 不可降级安全红线 |
| --- | --- | --- | --- | --- |
| `synoe-autonomous-loop` `0.1.0-draft` | 回放器 `0.1.1-offline` | 完全兼容（R2 整改推荐） | 逐字段强校验 24 个必填项、六角色 payload、前置 `(project, goal_id, attempt_id)` 绑定、持久化 `seen_event_ids` 与错误码 | 全部不变量强制生效 |
| `synoe-autonomous-loop` `0.1.0-draft` | 回放器 `0.1.0-offline`（R1 旧版） | 已替代（历史基线留档） | R1 仅用于历史复核留档；因缺少运行级 `GOAL_MISMATCH` 与持久化 `seen_event_ids` 前置门禁，不得用于 R2 验收 | 禁止用 R1 回放结果替代 R2 整改复验 |
| 携带 `project_id` / `event_seq` / `candidate_digest` 的 `0.1.0-draft` 兼容消息 | 回放器 `0.1.1-offline` | 受控兼容（带告警） | 仅当兼容键与规范键（`project`/`seq`/`candidate_sha256`）完全相等时接受并记录 `COMPAT_ALIAS_WARNING`；计算 `seen_event_ids` 24 字段指纹时剔除可选过渡别名键；冲突立即拒收 | 禁止自动覆盖冲突值；旧别名零容忍 |
| 未知主/次/草案版本（如 `0.2.0-draft`、`1.0.0`、缺省版本） | 回放器 `0.1.1-offline` | 不兼容（Fail-Closed） | 立即拒收 `UNSUPPORTED_PROTOCOL_VERSION`，不降级猜测字段含义（`V1.1.2:1024,1272`） | 严禁“忽略未知版本继续执行” |
| 既有 `V1.1` / `V1.1.1` / `V1.1.2` 任务与看板记录 | 离线协议草案投影 | 仅只读映射 | 按任务固定创建时版本；缺失版本标“待映射”，旧分母与结论不变，新草案检查项单列不改旧结论（`V1.1.2:1386,1395-1396`） | 禁止把旧任务自动猜测为最新协议版 |
| 6,144 字节受限阶段入口（`V1.1.2:212,1026`） | 草案消息序列化传输 | 受控裁剪降级 | 优先使用受控内容引用（附摘要、长度、项目、用途、期限）；不支持引用时仅裁剪非必要背景摘录，仍超限则派发前拒收 `PAYLOAD_SIZE_LIMIT_EXCEEDED` | **禁止删减 `approval_scope`、`budget_limit`、`file_boundaries`、`acceptance_criteria` 或 `candidate_sha256`** |
| `Cote` 无法给出模型推荐（缺样本/缺计价） | 闭环选型步骤 | 显式弃权降级 | 接受 `abstained: true` 且 `selected_model: null`；回退到用户锁定/已授权离线模拟策略或转 `escalated_human` | 禁止伪造模型名、禁止未知计价按零放行 |
| `Axon` 阶段直返终态（未建异步作业） | 执行生命周期槽位 | 直返终态降级 | 设置 `direct_terminal: true` 与 `job_id: null`，直接写入 `execution_result`、`usage_slot`、`evidence_slot` | **禁止补造假 `job_id`** |
| 上游不可查询 / 断线 / 用量不完整 | 预算与恢复层 | 保守冻结降级 | 记 `dispatch_status: "dispatch_unknown"` 或 `usage_status: "unknown"`，进入 `paused_reconciliation` 冻结续耗与重派，等待对账 | **禁止推断零用量、禁止自动重发、禁止重启清零预算** |

---

## 七、离线校验制品与正反例向量索引

本契约文档对应产物区两份机器可读校验制品（不提交至文档主仓）：

1. **机器可读字段与规则字典**：`D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-1026-r2\contracts_checks\schema_catalog.json`
   - 完整编码 24 个信封字段、复合子对象、兼容别名规则、持久化 `seen_event_ids` 映射与指纹规约、六角色 payload 契约、46 个规范错误码（含 `GOAL_MISMATCH`、`ATTEMPT_MISMATCH`、`EVENT_ID_CONFLICT`、`EPOCH_MISMATCH` 与回放器等价映射）、2 个去重码（`EVENT_ID_DUPLICATE`、`BUFFERED_EVENT_DUPLICATE`）、1 个兼容告警码与版本兼容矩阵（对应 `0.1.1-offline`）。
2. **正反例兼容校验向量集**：`D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-1026-r2\contracts_checks\compat_samples.json`
   - 共 **30 条**正反例向量（`CS-01`～`CS-30`），包含 8 条正例（含合法六角色消息、Cote 正常弃权、Axon 异步受理与直返终态 `job_id=null`、同值兼容别名透传）、1 条完全相同重放去重正例（`CS-30`：`EVENT_ID_DUPLICATE`）与 21 条反例（覆盖 `CS-09`–`CS-26` 原 18 条反例，以及 R2 新增 `CS-27` 同 `run_id` 跨 `goal_id` 拒收 `GOAL_MISMATCH`、`CS-28` 同 `event_id` 递增 `seq` 拒收 `DUPLICATE_EVENT_ID_CONFLICT`、`CS-29` 同 `event_id` 同 `seq` 改负载拒收 `DUPLICATE_EVENT_ID_CONFLICT`）。
