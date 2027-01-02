# Synoe 自主研发闭环协议（草案）· 00 总稿

| 元数据项 | 值 |
| --- | --- |
| 协议名称 | `synoe-autonomous-loop` |
| 协议草案版本 | `0.1.0-draft`（非正式发布版，不签发正式协议版本） |
| 离线回放器版本 | `0.1.1-offline`（R2 整改版，隔离于 `.synoe/artifacts/architecture-loop-offline-20270102-1026-r2/simulator/`；保留原 `0945` 交付 `0.1.0-offline`） |
| 文档归属 | `Architecture`（`D:\Synoe\.synoe\architecture`） |
| 基线提交 | `8b4c7958feffd78348bd196d189e724d321de859`（`main` · V1.1.2） |
| 兼容基线文档 | `docs/Synoe-整体架构设计方案-V1.1.2.md` |
| 正式编号字段 | `task_id = null`、`revision = null`、`target_version = null` |
| 验证边界 | 纯离线合成样例验证；零网络请求、零真实系统连接、零付费调用 |

> **声明**：本目录（`docs/autonomous-loop-draft/`）是 Synoe 第 09 会话产出的**草案候选**。它不修改已发布的 `docs/Synoe-整体架构设计方案-V1.1.2.md`，不改动任何登记状态、版本号、台账或项目入口，也不宣称六个运行系统已实现下列能力。

---

## 1. 文档结构与分工

| 文档 | 工作线 | 核心内容 | 配套机器可读产物（在 `.synoe/artifacts/` 下） |
| --- | --- | --- | --- |
| `00-overview.md` | 协调者 | 协议总稿、复用/冲突汇总、12 场景清单、版本差异与验证边界 | `frozen/baseline_snapshot.json`、`frozen/frozen_envelope_v0_draft.json` |
| `01-contracts.md` | 契约线 | 24 字段信封字典、六角色离线契约、别名拒收与兼容降级表 | `contracts_checks/schema_catalog.json`、`compat_samples.json` |
| `02-state-machine.md` | 状态机线 | 四组正交状态轴、59 条转移、36 条禁止转移、16 条不变量、确定性回放规约 | `statemachine_checks/transition_table.json` |
| `03-fault-recovery.md` | 恢复线 | 6×4=24 格副作用故障矩阵、10 条停机守卫、11 条跨重启不清零不变量 | `recovery_checks/fault_matrix.json` |
| `04-offline-verification-spec.md` | 联调线 | 协议与回放器版本映射、S01–S12 追溯表、新进程复验命令与限制说明 | `simulator/*`、`results/scenario_traces/S01..S12.json` |
| `05-system-adaptation.md` | 恢复线 | 主控、Ortu、Enra、Cote、Axon、Lydi 六系统独立接口适配建议（未施工） | `recovery_checks/fault_matrix.json` |

---

## 2. 既有协议复用点与字段冲突裁决

### 2.1 直接复用的 V1.1.2 与 `versioning.md` 约束

- **身份层级与去重**（V1.1.2 §8.2:427-438）：沿用 `Project → Session → Goal → Task → Attempt`、`run_id`、`epoch`、`request_id`、`event_seq`。外部 `job_id` 仅作映射，直返终态时为 `null`，不补造作业 ID。
- **两轴状态与终态不可逆**（V1.1.2 §8.3:440-458）：协调目标状态（`goal_state`）与单次执行结果（`execution_result`）解耦；终止状态不被迟到事件改回运行态。
- **重试与返工上限**（V1.1.2 §5.3:202-217）：例程默认最多 2 次整改（`max_rectifications=2`）、连续 2 次无进展停机（`max_no_progress=2`），显式声明为**例程默认值而非全局授权**；重启不清零已用计数与预算。
- **硬预算与未知用量**（V1.1.2 §6.4-6.7:291-339）：发送前预留，未知用量或“上游记零但不完整”时冻结并停止后续消费，不得推断为零或自动解冻。
- **权限仅收紧不继承**（V1.1.2 §9.4-9.5:530-545）：`approval_scope` 仅限当前作用域，禁止从旧会话或历史记忆（`Enra`）继承执行权限；跨项目、过期、撤权立即零动作拒收。
- **写前意图与核实**（V1.1.2 §11.3:707-717）：按 `Intent → Execute → Observed` 记录 6 个副作用边界，无法确认时停在 `paused_reconciliation` 等待对账，禁止盲重发。
- **验收里程碑与交付边界**（V1.1.2 §12.3-12.4:783-809）：候选绑定 `candidate_sha256` 方可进入 `Lydi` 复核；旧回执（`receipt_sha256`）严禁背书新候选；独立通过后停在 `awaiting_master_decision`，模拟终态不伪造 `Delivered`、不执行合入或发布。
- **编号与别名规则**（`versioning.md`）：使用登记 ID（`Soma`/`Axon`/`Enra`/`Cote`/`Ortu`/`Lydi`/`Architecture`/`Governance`），拒收旧别名（`Engram`/`SMS`/`Cortex`/`SCM`/`Genesis`/`Themis`）；未正式立项前 `task_id`、`revision`、`target_version` 一律为 `null`。

### 2.2 字段冲突与兼容处理总表

| 冲突点 | V1.1.2 / 既有写法 | 本草案（`0.1.0-draft`）规范字段 | 兼容映射与冲突裁决 |
| --- | --- | --- | --- |
| 项目标识 | `project_id` | `project` | 可单向映射到 `project`；两者同现且不等则拒收 `SCOPE_CONFLICT`；旧别名直接拒收。 |
| 事件序号 | `event_seq` | `seq` | 可单向映射到 `seq`；两者同现且不等则拒收 `SEQ_ALIAS_CONFLICT`。 |
| 候选摘要 | `candidate_digest` | `candidate_sha256` | 统一要求 64 位小写十六进制 SHA-256，与 `attempt_id` 强绑定。 |
| 预算与返工限额 | 任务级分散字段 | `budget_limit` 对象 | 集中承载 `max_calls`/`max_tokens`/`max_rectifications`/`max_elapsed_sec`/`max_no_progress`。 |
| 观测异常与执行终态 | 混用风险 | 正交 `observation_status` 轴 | 将 `expired`/`service_unreachable`/`event_gap` 独立于 `execution_result` 记录。 |
| 正式任务号 | `task_id`/`revision`/`target_version` | 保留字段，草案阶段强制 `null` | 防止把会话序号或草案编号误作正式台账编号。 |

### 2.3 本会话规则冲突记录

- 插件规则 `axon-rs` 默认软优先派工至本机 `:4771` 算力池，但第 09 会话任务书与《复验与交付.md》明确禁止连接六个运行系统、禁止启动 Axon 阶段或真实派工测试。
- **裁决**：本会话全程禁用 `axon_*` 工具，仅在隔离本机环境通过原生蜂群与纯 Python 标准库回放器离线验证。

---

## 3. 六角色离线边界

| 角色 | 离线输入输出边界 | V1.1.2 对应职责 |
| --- | --- | --- |
| `Master` | 接收目标、确认授权范围、处理 `awaiting_master_decision` 与 `escalated_human` 终态 | Synoe / Soma 主控入口 |
| `Ortu` | 返回任务依赖、文件边界、验收条件和待确认项（缺边界则转 `needs_clarification`） | Axon.Planner |
| `Enra` | 提供可追溯历史参考；**零执行权限**，携带授权字段直接拒收 | Mneme（`root_unconfirmed`，不推测源码路径） |
| `Cote` | 返回模型选择依据、样本覆盖、成本与不确定性；**允许弃权** | Axon.Router / Profiler |
| `Axon` | 提供提交、受理、执行、用量和终态证据槽位；直返终态时 `job_id = null` | Axon + Miton |
| `Lydi` | 核对绑定 `candidate_sha256` 的指定候选，输出证据缺口、整改建议或独立结论引用 | Evaluator |

---

## 4. 联合验收场景清单（S01–S12）

| 编号 | 场景描述 | 预期终态 / 停驻态 | 首轮实测（`round1`） |
| --- | --- | --- | --- |
| S01 | 正常规划、单次受理、候选可核验、独立通过、等待主控 | `awaiting_master_decision` | 通过（7/7 断言，受理 1，外发 0） |
| S02 | 规划缺关键边界，停在待澄清 | `needs_clarification` | 通过（5/5 断言，受理 0，外发 0） |
| S03 | 同一幂等键重复请求，只受理一次 | `awaiting_master_decision` | 通过（7/7 断言，受理 1，外发 0） |
| S04 | 相同键不同内容，冲突并保持原记录 | `candidate_binding`（保持原记录） | 通过（7/7 断言，受理 1，外发 0） |
| S05 | 请求已发后断线，重启先对账，不重发 | `awaiting_master_decision` | 通过（11/11 断言，受理 1，外发 0） |
| S06 | 乱序、重复和序号缺口，不倒退、不跨缺口 | `awaiting_master_decision` | 通过（12/12 断言，受理 1，外发 0） |
| S07 | 阶段耗尽预算，停止后续节点 | `halted_policy` | 通过（6/6 断言，受理 1，外发 0） |
| S08 | 上游记录零但用量不完整，不继续消费 | `halted_policy`（`usage_complete=false`） | 通过（7/7 断言，受理 1，外发 0） |
| S09 | 未产生候选或候选摘要变化，拒绝进入通过 | `candidate_binding`（拒绝通过） | 通过（8/8 断言，受理 1，外发 0） |
| S10 | 复核拒绝后整改，旧证据与新候选严格隔离 | `awaiting_master_decision` | 通过（7/7 断言，受理 2，外发 0） |
| S11 | 达到整改上限或无进展，转人工并保留诊断 | `escalated_human` | 通过（10/10 断言，受理 3，外发 0） |
| S12 | 权限过期、撤回或跨项目事件，禁止新增动作 | `halted_policy`（`observation_status=expired`） | 通过（8/8 断言，受理 0，外发 0） |

---

## 5. 版本差异与验证边界

- **协议 ↔ 回放器映射**：`synoe-autonomous-loop` `0.1.0-draft` ↔ `0.1.1-offline`（R2 退回整改版）。二者均绑定基线文档 `docs/Synoe-整体架构设计方案-V1.1.2.md`（SHA-256 `8a6fa44ed5a1ada34c970e67125cc01d22d4fa712f64af5cd4318952afa59cc2`，HEAD `8b4c7958feffd78348bd196d189e724d321de859`）。
- **R2 退回整改摘要（保留原 `0945` 交付 `combined-candidate.patch` 及组装提交 `9025a229` 不变）**：
  1. 在 `engine.py` Stage 0–7 前置门禁同时核对运行绑定的 `project`、`goal_id`（`GOAL_MISMATCH`）与 `attempt_id`（`ATTEMPT_MISMATCH`），严格先于乱序暂存与任何游标、预算或模拟动作变更；
  2. 在 `store.py` 持久化 `seen_event_ids`（保存 24 字段规范 `fingerprint`、`seq` 与 `status: "buffered" | "committed"`），区分完全相同重放（`EVENT_ID_DUPLICATE` / `BUFFERED_EVENT_DUPLICATE`）与复用标识篡改序号或负载（`EVENT_ID_CONFLICT`）；
  3. 同步更新 `01-contracts.md`（新增 `CS-27`–`CS-30`）、`02-state-machine.md`（新增 `F37`–`F39`、`INV-17`–`INV-18`）、`03-fault-recovery.md`（新增 `RPI-12`、`FI-21`–`FI-24`）及 `04-offline-verification-spec.md`。
- **验证分级说明**：本草案的协议一致性与场景验证全部属于**离线合成样例与合成故障注入**，**不包含**六个真实运行系统的联调实测，**不包含**真实模型 API 或算力池消费记录，**不包含**获准历史回放样本。进入跨系统真实联调前，必须先按 `05-system-adaptation.md` 在各仓独立立项验收。
- **二轮交叉审计与 R2 复验**：结果见产物目录 `1026-r2/results/fault_injection_report.json` 与 `1026-r2/results/cross_rerun_report.json`（不写入 Architecture 文档仓）。
- **规范差异、局限与 fail-closed 说明**：
  1. `S07`（耗尽预算）与 `S08`（用量不完整）在离线回放器 `0.1.1-offline` 中采用更严格的 fail-closed 停机终态 `halted_policy`（与 `02-state-machine.md`/`03-fault-recovery.md` 中允许经人工或后到可信回执继续处理的 `escalated_human`/`paused_reconciliation` 目标态存在策略粒度差异），后续接入真实 Miton 预留退差账本时须统一为 `paused_reconciliation` 退差结算语义。
  2. 离线回放器当前使用命令式事件名（如 `plan.requested`/`dispatch.requested`/`review.requested`）与部分同义错误码（例如 `LEGACY_ALIAS_REJECTED` ↔ `ALIAS_FORBIDDEN`、`DIRECT_TERMINAL_FABRICATED_JOB_ID` ↔ `INVALID_JOB_ID_FOR_DIRECT_TERMINAL`、`STALE_RECEIPT_FORBIDDEN` ↔ `STALE_RECEIPT_REJECTED`、`UNSUPPORTED_PROTOCOL_VERSION` ↔ `INVALID_VERSION`、`FORMAL_ID_FORBIDDEN_IN_DRAFT` ↔ `FORMAL_ID_NON_NULL`、`DUPLICATE_EVENT_ID_CONFLICT` ↔ `EVENT_ID_CONFLICT`）；具体映射见 `1026-r2/results/fault_injection_report.json`。
  3. 相对 `transition_table.json`（59 条细粒度转移），S01–S12 合成轨迹当前覆盖 11/12 状态（未覆盖 `cancelled`）与 17/59 转移（未覆盖 42 条明细见 `1026-r2/results/fault_injection_report.json`）；`FI-13` 退差额账本与 `FI-19` 磁盘写失败闭门仍属延期项。
