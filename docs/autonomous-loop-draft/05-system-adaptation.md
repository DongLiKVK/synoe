# Synoe 自主研发闭环协议（草案）· 05 六角色系统接口适配建议

> **重要声明（架构建议边界）**：**本文档仅架构适配建议，未在对应仓库施工**。本会话未读取 Soma、Ortu、Enra、Cote、Axon、Lydi 任一运行系统源码，未修改其仓库、登记表、工作区配置或已发布协议，亦不宣称任何组件已实现下文所述能力。所有代码路径引用（如涉及 V1.1.2 第 18.2 节历史快照）均仅作为架构基线溯源线索，进入目标仓库实施前须按各项目自身规则独立核实。  
> **协议标识**：`protocol_name = "synoe-autonomous-loop"` · `protocol_draft_version = "0.1.0-draft"` · `replayer_version = "0.1.0-offline"`  
> **正式编号策略**：`task_id = null`、`revision = null`、`target_version = null`（不自行签发正式版本或任务号）。  
> **项目命名规范**：严格使用 `.synoe/projects.json` 中的登记 `id`（`Soma`、`Ortu`、`Enra`、`Cote`、`Axon`、`Lydi`）；旧名/别名（`Genesis`、`Engram`/`SMS`、`Cortex`/`SCM`、`Themis`）仅作历史查找说明，严禁出现在新协议字段中。  
> **Enra 特别边界**：`Enra` 在 `.synoe/projects.json` 中登记为 `status = "root_unconfirmed"`、`workspace = null`，本文**仅说明契约边界，不推测任何源码路径、目录或实现形态**。

---

## 0. 全局对齐原则与跨角色共享基线

六个角色/系统在对接 `synoe-autonomous-loop`（`0.1.0-draft`）时，共同遵守以下五项架构红线：

1. **统一信封必填项（24 字段）**：`protocol_name`、`protocol_draft_version`、`project`、`goal_id`、`run_id`、`attempt_id`、`event_id`、`seq`、`epoch`、`event_type`、`producer`、`consumer`、`timestamp_sec`、`idempotency_key`、`request_sha256`、`candidate_sha256`、`receipt_sha256`、`approval_scope`、`budget_limit`、`expires_at`、`task_id`、`revision`、`target_version`、`payload`。
2. **别名与作用域冲突即拒**：拒绝任何旧别名（`Engram`/`SMS`/`Cortex`/`SCM`/`Genesis`/`Themis`）；`project` 与 `project_id` 并存且不等报 `SCOPE_CONFLICT`；`seq` 与 `event_seq` 并存且不等报 `SEQ_ALIAS_CONFLICT`。
3. **单一权威写入者（Single-Writer）**：沿用 V1.1.2 第 2.2 节（`L74-L86`）与第 14.1 节（`L926-L950`），每个事实域仅有一个权威写者；界面、缓存、只读参考均不得越权扣费、签发验收结论或授予执行许可。
4. **跨仓解耦与离线样本门禁**：沿用 V1.1.2 第 14.3 节（`L964-L982`）与第 14.6 节（`L1020-L1027`），跨系统只交换版本化 JSON 消息，不添加指向其他仓库的本机路径依赖，两端须通过同一套离线正反例向量验证。
5. **非授权默认关闭（Fail-Closed）**：任一角色离线、超时、字段不全或版本不兼容时，均采用可验证降级或停靠 `paused_reconciliation` / `halted_policy`，绝不靠猜测推断成功、零用量或权限。

---

## 1. 主控及交互入口（Master / Synoe 桌面宿主与 Soma 主控入口）

- **架构角色归属**：Synoe 桌面宿主 + Soma 主控智能体（`.synoe/projects.json` 对应项目 `Soma`，`status = local`）。
- **核心职责**：接收用户目标、确认授权范围（`approval_scope`）与预算上限（`budget_limit`）、处理澄清/对账/升级等关键决策（`human_decision`），并在独立复核通过后于 `awaiting_master_decision` 审核最终交付（模拟终态不执行真实合入或发布）。

### 1.1 复用点

- **主控会话与交互入口**：复用 V1.1.2 第 3.1 节（`L89-L99`）的四个基础入口（工作区、任务、资源设置、待处理）与第 4.2 节（`L141-L153`）主控持续交互模型——后台局部阻塞时前台对话保持响应。
- **权限与生命周期控制**：复用 V1.1.2 第 8.5 节（`L467-L476`）停止顺序、第 11.1～11.2 节（`L674-L706`）宿主退出回收语义与桌面监督设计，以及第 12.4～12.5 节（`L800-L825`）交付类型区分与补丁预览边界。
- **轻量选路与预算只读投影**：复用 V1.1.2 第 2.2 节（`L78`）“原预算显示降为回执只读投影，不二次扣费”以及第 10.6 节（`L628-L641`）本地确定性选路规则。

### 1.2 最小改造边界

- 在主控编排入口增加**协议信封封装层**与**独立控制命令通道**：
  - 所有目标发起显式构造 `approval_scope`、`budget_limit`、`expires_at`（严禁从旧会话隐式继承权限）。
  - 停止、暂停、取消、人工决策通过 `human_decision` 边界携带唯一 `idempotency_key` 与 `request_sha256` 提交，先在内存关闭新发送闸门再落盘（V1.1.2 `L471`）。
  - 重开宿主时强制以 `epoch + 1` 且零执行许可启动，只读展示未决 `Intent`、已用/未知账目与中断点，等待用户显式确认后才发出恢复决策。
- 不在主控层直接实现任务拆解算法、算力扣账账本或独立验收裁决。

### 1.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输出（发往 Ortu / 协调器） | 24 个信封必填项；`producer = "Master"`；`approval_scope` 必须明示 `project`、`session_origin`、`allowed_roles`、`allowed_actions`、`max_cost_tier`、`network_allowed`、`merge_allowed`、`publish_allowed`、`revoked`、`policy_version`；`budget_limit` 必须含 `max_calls`、`max_tokens`、`max_rectifications`、`max_elapsed_sec`、`max_no_progress`；`expires_at` 为正整数时间戳；草案期 `task_id`/`revision`/`target_version` 均置 `null`。 |
| 输出（`human_decision`） | `idempotency_key = "{project}:{goal_id}:{run_id}:human_decision:{decision_point}:{decision_seq}"`；`request_sha256` 绑定决策动作与目标证据摘要；`merge_allowed == false` 与 `publish_allowed == false` 下禁止产出真实合入/发布指令。 |
| 输入（消费状态与裁决） | 按 `(run_id, seq)` 连续游标消费状态投影；识别四组正交状态轴与 4 个终态；展示 Lydi `receipt_sha256`、已用/未知预算及停机守卫诊断，不把 `completed_unverified` 或补丁预览展示为已合入交付。 |

### 1.4 降级行为

- **界面/WebView 卡顿**：原生监督健康时关闭新发送、工具在安全点挂起，不凭页面超时强杀执行树（V1.1.2 `L696`）。
- **控制库写不可用**：立刻在内存阻断发送入口，界面提示“已停止新发送，存储待恢复”，重开默认零执行许可（V1.1.2 `L471-L474`）。
- **用户离线或待决策超时**：受影响分支停留在 `needs_clarification`、`paused_reconciliation`、`awaiting_master_decision` 或 `escalated_human`，绝不自动批准越权、自动提额或自动合入。

### 1.5 风险与待核实项

- **仅架构建议，未在 Soma 仓库施工**。实施前须在 Soma 仓库独立核实：
  1. 桌面双入口（普通桌面与 Tauri 入口，V1.1.2 §18.1 `L1216`）是否全部收敛到同一监督与 `epoch` 回收链。
  2. 既有自动化/定时触发是否已改为“先持久化唯一到期意图，再推进定时配置”（V1.1.2 §4.3 `L156`、§18.2 `L1228`）。
  3. 前端展示层是否严格分离“已知有效用量 / 已知故障用量 / 未知上界预留 / 剩余额度”四栏，避免误导用户认为未知用量等于零。

---

## 2. Ortu（自主研发规划与任务书角色）

- **架构角色归属**：`.synoe/projects.json` 对应项目 `Ortu`（`status = local`，历史旧名 `Genesis` 仅用于查找，协议与新登记一律用 `Ortu`）。
- **核心职责**：接收 `Master` 经授权的目标，返回结构化任务依赖、文件所有权边界、验收条件与待确认项；规划缺关键边界时明确输出澄清请求使目标停在 `needs_clarification`。

### 2.1 复用点

- **任务书与交接元数据规范**：复用 `.synoe/governance/versioning.md` 中对 Ortu 交接对象的最小化原则——只转交经审核的最小元数据字段（7 个审核字段口径），不携带整份冗长报告或保留样本。
- **规划职责边界**：对齐 V1.1.2 第 5.1 节 Planner 边界（`L172`）与第 12.1 节验收基线派工前冻结要求（`L758`）——在执行前明确文件边界与验收条件。

### 2.2 最小改造边界

- 在 Ortu 规划入口增加 `plan_submit` 幂等适配层：
  - 以 `idempotency_key = "{project}:{goal_id}:{run_id}:plan_submit:{plan_round}"` + `request_sha256` 落本地幂等受理表，支持重启后凭 `recovery_token` 只读查询既有规划结果。
  - 当目标缺少项目边界、可写文件清单、验收条件或交付契约时，返回显式 `clarification_required` 负载（含结构化缺口列表），不强行猜测缺失约束或直接派工。
  - 严格遵守 `formal_id_policy`：规划草案输出保留 `task_id = null`、`revision = null`、`target_version = null`，不越权调用正式台账签发器。

### 2.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输入（消费 `plan_submit`） | 校验 24 个信封必填项、`project` 合法性（拒收 `Genesis` 等旧别名）、`approval_scope` 未撤销且 `now_sec < expires_at`、`budget_limit` 有效；消费 Enra 参考片段时将其标记为只读上下文，不作为权限来源。 |
| 输出（返回规划结论） | `producer = "Ortu"`、`consumer = "Master"`（或协调器）；`payload` 必须包含：`plan_status`（`ready` / `needs_clarification` / `rejected`）、`dependencies`（任务依赖列表）、`file_boundaries`（允许/冻结路径边界）、`acceptance_criteria`（可核验验收条件清单）、`open_questions`（待确认项列表，当 `plan_status == "needs_clarification"` 时非空）、`audited_metadata`（经审核最小交接字段）；回填原 `idempotency_key` 与 `request_sha256`。 |

### 2.4 降级行为

- **规划缺关键边界**：返回 `plan_status = "needs_clarification"` 与具体缺失项，驱动目标停在 `needs_clarification`，零执行派发。
- **规划超时或不可达**：调用方保持 `paused_reconciliation` + `observation_status = service_unreachable`，按 `idempotency_key` 对账，禁止绕过规划直接执行复杂协同任务。
- **Enra 不可用或 Cote 弃权**：Ortu 可在无历史参考/无模型建议下继续纯边界规划，并在 `open_questions` 中显式标注“未获取历史参考 / 待确定模型路由”，不伪造依据。

### 2.5 风险与待核实项

- **仅架构建议，未在 Ortu 仓库施工**。实施前须在 Ortu 仓库独立核实：
  1. 现有任务书输出格式与 `versioning.md` 7 字段最小交接对象的字段映射差异及是否夹带未脱敏正文。
  2. 既有任务规划器是否仍遗留旧名 `Genesis` 或隐式写入正式 `task_id` 的默认逻辑，需在协议边界做零容忍拦截。
  3. 规划阶段自身消耗的模型调用与 Token 是否能正确回传计量给根任务预算账本，避免规划消耗脱离硬上限（V1.1.2 `L295`）。

---

## 3. Enra（三级记忆与可追溯历史参考角色）

- **架构角色归属**：`.synoe/projects.json` 对应项目 `Enra`（`former_id = "Engram"`、`alias = "SMS"`，**`status = "root_unconfirmed"`、`workspace = null`**）。
- **特别边界声明**：因 `Enra` 主仓库尚未确认（`root_unconfirmed`），本节**严格限定在离线接口契约边界与架构约束层面，不推测任何源码路径、语言栈、存储引擎或现有目录结构**。
- **核心职责**：按需提供可追溯的历史参考片段与证据索引；**历史记录绝对不能授予、继承或扩大任何执行权限、数据出境范围或消费额度**。

### 3.1 复用点（仅架构契约层）

- **按需召回与防污染规则**：直接对齐 V1.1.2 第 2.2 节（`L81`）“按授权检索，冻结自动镜像与双向回写”以及第 7.4 节（`L402-L411`）“写入历史、提取候选、晋升为经验、注入模型分别授权；检索片段继承原文的数据范围”。
- **单向只读边界**：在闭环草案中，Enra 仅作为只读参考提供方（`recall_ref`），不参与 6 个副作用边界中的任何写/扣账/裁决权。

### 3.2 最小改造边界（仅契约接口定义）

- 定义无状态只读契约端点 `enra.recall_ref`：
  - 输入必须限定目标 `project`、允许数据域与最大返回条数/字节上限，严禁跨项目越权召回（V1.1.2 `L536`、`L540`）。
  - 返回仅限脱敏摘要、来源标识、时间戳、原数据分类标签与可追溯引用摘要（`ref_sha256`），**禁止**在载荷中携带 `approval_scope` 覆写字段、`allowed_actions` 增量、`budget_limit` 提升或伪造凭据。
  - 若需在闭环末期记录经验候选，仅能以异步只读候选提交进入隔离候选区，Phase 0～2 禁止自动晋升与默认注入（V1.1.2 `L406`）。

### 3.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输入（查询请求） | 24 个信封必填项；`consumer = "Enra"`；`project` 必须使用登记 ID（拒收 `Engram`/`SMS`）；携带 `approval_scope` 只用于校验是否包含 `recall_ref` 许可及数据范围交集，不授予 Enra 任何反向写权限。 |
| 输出（参考响应） | `producer = "Enra"`；`payload` 必须包含：`references`（每条含 `ref_id`、`source_project`、`data_scope`、`summary`、`ref_sha256`、`recorded_at_sec`）、`authority_grant` 恒为 `false`（硬语义约束：历史参考绝不授予执行权限）、`truncated` 标记。若响应违规夹带授权字段或跨项目片段，消费方立即触发 `SG-05` 拒收。 |

### 3.4 降级行为

- **Enra 不可达 / 主仓未确认 / 检索超时**：视作可降级只读依赖，返回空参考集并记录 `observation_status = service_unreachable`（标注“历史参考缺失，按零参考继续”），**不阻塞**闭环主流程，也不伪造历史经验。
- **命中高敏感或跨项目数据标签**：按 V1.1.2 第 9.5 节（`L540`）丢弃越界片段或先收紧任务允许目的地；来源不明的资料默认不可外发。

### 3.5 风险与待核实项

- **仅架构契约建议，未推测或访问任何 Enra 源码**。待 `Enra` 主仓库在 `.synoe/projects.json` 完成确认并解除 `root_unconfirmed` 后，须独立核实：
  1. 现有存储是否按 `project` 与数据敏感级别物理或逻辑隔离，能否强制防止跨项目检索泄露。
  2. 检索结果是否能提供稳定的 `ref_sha256` 与来源版本追溯，避免引用漂移或污染。
  3. 历史旧名 `Engram`/`SMS` 在既有数据中的映射清理边界（旧记录仅保留追溯，新协议输出一律使用 `Enra`）。

---

## 4. Cote（模型选择、学习与不确定性评估角色）

- **架构角色归属**：`.synoe/projects.json` 对应项目 `Cote`（`status = local`，历史旧名 `Cortex`、别名 `SCM` 仅用于查找，协议与新登记一律用 `Cote`）。
- **核心职责**：结合任务特征、历史表现与预算约束，返回模型选择依据、样本覆盖度、预期成本与不确定性评估；**显式允许弃权（`abstain`）**，且无权突破用户模型锁定、授权范围或免费/付费边界。

### 4.1 复用点

- **调度依据与模型选择权**：复用 V1.1.2 第 5.2 节（`L183-L201`）调度依据（含失败与返工总成本）及第 6.3 节（`L262-L290`）四种用户模型策略（锁定 / 优先 / 限定 / 自动）与禁用名单约束。
- **按需参与原则**：复用 V1.1.2 第 5.2 节（`L200`）与第 10.6 节（`L630`）——用户已锁定模型或属于轻量路径时，本地确定性规则直接命中，无需额外调用模型做选路。
- **实验与运行编号分离**：对齐 `.synoe/governance/versioning.md`，Cote 实验/运行编号与研发任务编号各自独立，草案阶段不签发正式实验号。

### 4.2 最小改造边界

- 在 Cote 建议接口增加**受约束只读决策适配器（`select_model`）**：
  - 仅在传入的 `candidate_models`（已由 Policy 与 Miton 预筛选后的合法集合）内排序推荐，**禁止**返回未授权模型、付费升级项或替换用户锁定模型。
  - 强制输出结构化 `abstain` 布尔标记与量化依据（`sample_coverage`、`estimated_cost`、`uncertainty`），样本不足时主动弃权而非编造高置信度。
  - 本身不直接调用模型供应商、不持有 API 凭据、不触碰预算扣账表。

### 4.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输入（路由评估请求） | 24 个信封必填项；`consumer = "Cote"`（拒收 `Cortex`/`SCM`）；`payload` 含任务类型、`allowed_models`（Policy + 用户锁定 + 目的地收紧后的交集）、`max_cost_tier`、`remaining_budget`、`policy_version`。 |
| 输出（路由建议响应） | `producer = "Cote"`；`payload` 必须包含：`abstain`（`bool`）、`abstain_reason`（弃权时必填）、`selected_model`（弃权时必须为 `null`，非弃权时必须属于输入 `allowed_models`）、`rationale`（选择依据）、`sample_coverage`（`{sample_count, domain_match_ratio}`）、`estimated_cost`（`{estimated_tokens, cost_tier, basis}`）、`uncertainty`（`0.0..1.0` 或显式分级枚举）。 |

### 4.4 降级行为

- **Cote 主动弃权（`abstain == true`）**：回退至用户已配置的角色默认/锁定模型，或停在人工确认点等待 `Master` 指定；**绝不**自动升级至付费档或放宽目的地限制（V1.1.2 `L289`、`L624`）。
- **Cote 超时、不可达或输出越界模型**：消费方丢弃越界建议（越界记录审计事件），按本地确定性规则降级到允许集合内的受控默认策略；若锁定模型不可用，前台立即提示、后台限时等待并最终转待处理（V1.1.2 §10.5 `L622-L627`）。

### 4.5 风险与待核实项

- **仅架构建议，未在 Cote 仓库施工**。实施前须在 Cote 仓库独立核实：
  1. 现有模型画像/学习输出是否包含可量化的样本覆盖度与不确定性字段，还是仅输出单点分数。
  2. 样本统计是否区分“真实工程验收样本”与“合成/未验证样本”，防止未通过独立验收的记录反向污染选路（V1.1.2 §13 `L828`）。
  3. 是否存在对旧名 `Cortex`/`SCM` 的硬编码字段或跨项目聚合泄露风险。

---

## 5. Axon（任务编排、算力调度与执行证据槽位角色）

- **架构角色归属**：`.synoe/projects.json` 对应项目 `Axon`（`status = local`）。
- **核心职责**：承担 `budget_reserve`、`axon_dispatch`（及隔离工作树下的 `candidate_persist` 证据收集）核心执行边界，提供提交、受理、执行、用量与终态的实际证据槽位。

### 5.1 复用点

- **状态内核与账本原语**：复用 V1.1.2 第 8.2～8.3 节（`L427-L458`）、第 18.2 节（`L1235-L1240`）中已规划的状态机、控制存储（WAL、幂等命令、事件游标、租约恢复）、预留/结算/未知账本原语，以及 Windows 受控启动器经验（V1.1.2 §11.2 `L702`）。
- **反竞速与硬防线设计**：对齐 V1.1.2 第 5.3 节（`L206-L217`）、第 6.4～6.7 节（`L291-L342`）——冻结竞速与隐藏重试，强制单写控制库与逐请求预留。

### 5.2 最小改造边界

- **边界 1 · 严格预算预留准入（补齐硬防线缺口）**：
  - 托管入口缺失预算参数、许可无效、或无法证明输入/输出上界时**一律拒绝受理**（禁止返回跳过预留，对齐 V1.1.2 §18.1 `L1216`、§18.2 `L1237`）。
  - 请求级 `budget_reserve` 按 `idempotency_key` 事务去重；并发竞争最后一份额度最多一方成功；未知用量保持保守上界锁定，不随超时/重启自动解冻。
- **边界 2 · 四态派发与直返终态不造 `job_id`**：
  - `axon_dispatch` 显式区分 `queued_local`、`accepted`、`running`、`dispatch_unknown`；若阶段同步直接返回终态（`stopped`/`failed`/`cancelled`/`completed_unverified`），`job_id` **必须保持 `null`**，严禁伪造占位 `job_id`。
  - 6,144 字节既有阶段入口限制在派发前按真实 UTF-8 序列化长度预检，超限于发出前拒绝且不消耗返工次数（V1.1.2 `L211`、`L1026`）。
- **边界 3 · 完整用量证据槽位与独立观测轴**：
  - 用量回执必须显式携带 `usage_complete: bool`、`usage_status`（`known` / `unknown` / `estimated_upper_bound`）、`input_tokens`、`output_tokens`、`request_id`、`billing_basis`；上游记零但字段不全时强制标记 `usage_complete = false`，阻断继续消费。
  - 轮询超时仅产出 `observation_status = expired`（或 `service_unreachable`），保留原 `job_id` 对账，不自动重派。
- **边界 4 · 共享服务生命周期隔离**：
  - 仅能绑定 `owner_id`、`epoch`、短期租约且支持取消与核查的作业才可纳管；宿主退出或 `epoch` 失效后拒绝旧代次写入（V1.1.2 `L703`）。

### 5.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输入（`budget_reserve` / `axon_dispatch`） | 24 个信封必填项；校验 `epoch`、`idempotency_key`、`request_sha256`、`approval_scope`、`budget_limit`、`expires_at`、`formal_id` 为 `null`；同键异摘要必拒 `IDEMPOTENCY_CONFLICT`。 |
| 输出（受理、执行与终态槽位） | `producer = "Axon"`；`payload` 必须提供规范槽位：`dispatch_status`（4 枚举）、`job_id`（异步受理为真实 ID，直返终态必须为 `null`）、`execution_result`（5 枚举含 `null`）、`observation_status`（4 枚举）、`reservation_id`、`usage`（含 `usage_complete`、`usage_status`、`input_tokens`、`output_tokens`、`request_id`）、`candidate_sha256`（产生候选后绑定，未产生时为 `null`）、`recovery_token`。 |

### 5.4 降级行为

- **502 / 断流 / 观察超时**：置 `dispatch_status = dispatch_unknown`、`goal_state = paused_reconciliation`，冻结预留与重派，禁止换端点重放未知请求（V1.1.2 `L331`）。
- **429 限流 / 端点故障预算耗尽**：遵守配额域冷却与 `Retry-After`；故障预算耗尽停止该范围自动恢复，等待人工或冷却后经新预检继续（V1.1.2 `L294`、`L331`）。
- **控制库写失败**：先关内存发送门再停机，重开进入只读对账态（V1.1.2 `L471`）。

### 5.5 风险与待核实项

- **仅架构建议，未在 Axon 仓库施工**。实施前须在 Axon 仓库独立核实：
  1. V1.1.2 §18.2（`L1237`）提及的 HTTP/CLI 缺预算跳过预留点是否已全部封口。
  2. 共享端口服务（如 `:4771`，V1.1.2 `L703`）是否已具备按 `owner_id + epoch + lease` 精细取消与结果查询的能力，未具备前不得承接无人值守强保证路径。
  3. 现有 `Delivered` 状态不变量（V1.1.2 §12.3 `L796`）与仅交付补丁场景的分离映射是否已在产品入口严格区分，避免伪造 `Delivered`。

---

## 6. Lydi（独立验收、证据审计与裁决角色）

- **架构角色归属**：`.synoe/projects.json` 对应项目 `Lydi`（`status = local`，历史旧名 `Themis` 仅用于查找，协议与新登记一律用 `Lydi`）。
- **核心职责**：核对指定非空 `candidate_sha256` 对应的真实产物与基线证据，独立输出证据缺口、整改建议或独立结论引用（`receipt_sha256`）；不接受开发者自评，不让旧回执为新候选背书。

### 6.1 复用点

- **独立验收基线保护与差异审计**：复用 V1.1.2 第 12.1 节（`L756-L773`）——验收契约、必跑清单与夹具在派工前冻结并由验收方独立持有；审计删除/弱化断言、新增 `ignore`、零测试与受保护文件变更。
- **六项里程碑与回执绑定约束**：复用 V1.1.2 第 12.3 节（`L783-L799`）——回执严格绑定任务、尝试、基线、候选树摘要、验收契约版本、环境、验证者与 `epoch`；开发者无权写验收库。

### 6.2 最小改造边界

- 在 Lydi 裁决边界实现 `lydi_review_verdict` 强校验入口：
  - **强绑定非空 `candidate_sha256`**：若入参 `candidate_sha256` 为空或与实际读取候选重算摘要不一致，直接拒收（`CANDIDATE_UNBOUND` / `CANDIDATE_DIGEST_MISMATCH`），绝不签发通过回执。
  - **严禁旧回执复用**：幂等键 `{project}:{goal_id}:{run_id}:lydi_review_verdict:{attempt_id}:{candidate_sha256}` 将每次整改尝试与候选摘要物理绑定；输出不可变 `receipt_sha256` 覆盖 `attempt_id`、`candidate_sha256`、契约版本与结论摘要。
  - **只给证据缺口，不接收开发内部自评**：退回整改时仅返回结构化 `evidence_gaps` 与 `rectification_advice`，驱动协调器在未超限时创建全新 `attempt_id`；通过时仅返回独立结论引用，交由协调器停在 `awaiting_master_decision`（Lydi 不执行合入或发布）。

### 6.3 必填字段对齐

| 方向 | 关键字段与对齐要求 |
|---|---|
| 输入（复核请求） | 24 个信封必填项；`consumer = "Lydi"`（拒收 `Themis`）；**`candidate_sha256` 必须非空且为合法 64 位小写 hex**；`payload` 含基线提交/摘要、冻结验收契约版本、候选引用摘要、可信测试输出引用（不含开发代理内部推理）。 |
| 输出（独立裁决） | `producer = "Lydi"`；**`candidate_sha256` 回显受审摘要**；**`receipt_sha256` 必须非空且唯一绑定本次裁决**；`payload` 必须包含：`verdict`（`approved` / `rejected` / `inconclusive`）、`bound_attempt_id`、`bound_candidate_sha256`、`contract_version`、`evidence_gaps`（缺口列表，通过时为空数组）、`rectification_advice`（整改建议列表）、`verdict_ref`（独立结论归档引用）、`failure_signature`（供连续无进展检测比对）。 |

### 6.4 降级行为

- **证据不全、零测试、工具链缺失或环境不可复现**：返回 `verdict = "inconclusive"`（或 `rejected` 附环境缺口），**绝不**推断通过；环境失败单列记录，不消耗模型自动返工次数（V1.1.2 `L217`、`L780`）。
- **Lydi 服务不可达或裁决未确认落盘**：目标停留在 `paused_reconciliation`，持 `recovery_token` + `idempotency_key` 只读查回执，禁止绕过独立验收直接进入 `awaiting_master_decision`。
- **检测到修改裁判/弱化断言**：直接返回 `verdict = "rejected"` 并标注受保护基线违规，阻断任何通过标记（V1.1.2 `L760`、`L1292`）。

### 6.5 风险与待核实项

- **仅架构建议，未在 Lydi 仓库施工**。实施前须在 Lydi 仓库独立核实：
  1. 既有验收接口与 `.synoe/governance/contracts/lydi.md`（参见 `versioning.md` 末尾引用）之间的字段命名差异，确保兼容映射而非另起冲突协议。
  2. 独立验收执行器是否在隔离身份与只读基线下运行，开发者进程是否确实无权写入验收回执库（V1.1.2 §9.6 `L551`、§14.7 `L1035`）。
  3. 裁决回执的 `failure_signature` 生成是否足够稳定，以支撑协调器准确判定“同因连续无进展”而不误判正当进展。

---

## 7. 六角色适配总览与分阶段联调门禁

| 角色 / 系统 | `projects.json` 状态 | 参与的副作用边界 | 权威事实域（单写者） | 离线草案验证方式 | 真实施工前置门禁 |
|---|---|---|---|---|---|
| 主控及交互入口 (`Soma` / Master) | `local` | `plan_submit`, `human_decision` | 用户目标、显式授权、停止指令、人工决策 | 合成 Master 适配器 + 可控时钟 | 核实双入口生命周期回收、停止门顺序与预算只读投影 |
| `Ortu` | `local` | `plan_submit` | 规划依赖、文件边界、验收条件、待确认项 | 合成 Ortu 适配器（含缺边界澄清反例） | 核实 7 字段最小交接、清除旧别名、规划耗额入账 |
| `Enra` | `root_unconfirmed` | 无（只读参考） | 可追溯历史参考（**零执行权限**） | 合成 Enra 只读适配器（含假权限拒收反例） | **先确认主仓库根与工作区**，再核实跨项目隔离与 `ref_sha256` |
| `Cote` | `local` | 无（只读选路建议） | 模型选择依据、样本覆盖、成本与不确定性（可弃权） | 合成 Cote 适配器（含 `abstain` 降级） | 核实样本质量隔离、不越权突破锁定/免费池 |
| `Axon` | `local` | `budget_reserve`, `axon_dispatch`, `candidate_persist` | 任务调度、算力预留结算、执行与候选槽位 | 合成 Axon 适配器（含直返终态 `job_id=null`、断线、用量不全） | 封口缺预算路径、验证 `owner_id+epoch+lease`、通过 Phase 0.5A/B |
| `Lydi` | `local` | `lydi_review_verdict` | 独立验收裁决、`receipt_sha256`、证据缺口 | 合成 Lydi 适配器（含空摘要/篡改/旧回执反例） | 核实验收库写隔离、`candidate_sha256` 强绑定与稳定 `failure_signature` |

> **结语**：六个系统在各自项目获得独立授权开工前，应先以本协议草案的离线正反例向量（`contracts_checks/compat_samples.json`、`statemachine_checks/transition_table.json`、`recovery_checks/fault_matrix.json`）完成本端序列化与行为一致性验证，禁止以单端模拟通过替代跨系统联合验收。
