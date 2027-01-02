# 自主研发闭环协议草案 · 离线联调与验证规约

**协议草案版本**　`0.1.0-draft`　　**离线回放器版本**　`0.1.1-offline`　　**基线提交**　`8b4c7958feffd78348bd196d189e724d321de859`  
**文档归属**　`Architecture`（仅协议文档候选；R2 整改仿真器与产物隔离保存在 `.synoe/artifacts/architecture-loop-offline-20270102-1026-r2/`，严禁修改原交付 `0945`）  
**正式编号**　`task_id = null` / `revision = null` / `target_version = null`（本会话未签发正式任务号或软件版本）

---

## 1. 版本映射与隔离边界

| 维度 | 绑定值 | 说明 |
| --- | --- | --- |
| `protocol_name` | `synoe-autonomous-loop` | 自主研发闭环协议草案名称 |
| `protocol_draft_version` | `0.1.0-draft` | 冻结信封样例 `frozen_envelope_v0_draft.json` |
| `replayer_version` | `0.1.1-offline` | 纯 Python 3.14 标准库本地确定性回放器（R2 补强 `goal_id`、`attempt_id` 前置门禁与持久化 `seen_event_ids`） |
| `compat_baseline_doc` | `docs/Synoe-整体架构设计方案-V1.1.2.md` | 兼容映射基线文档 |
| `compat_baseline_commit` | `8b4c7958feffd78348bd196d189e724d321de859` | 基线只读提交哈希 |
| `runtime` | Windows / `pwsh` / Python `3.14.7` | 零第三方依赖、零网络模块引用 |
| `external_dispatch_count` | 恒为 `0` | 所有角色为本地合成适配器；禁止调用 `axon_*` 或连接运行系统 |

隔离与禁止项：
- 回放器静态检查（`test_no_network_imports_in_simulator`）扫描 `simulator/*.py` 的 AST，禁止导入 `socket`、`urllib`、`http`、`requests`、`subprocess`、`ftplib`、`smtplib`、`ssl`。
- 禁止读取其他 6 个运行系统仓库源码、其他会话产物、私有日志或凭据。
- `approval_scope` 中 `network_allowed`、`merge_allowed`、`publish_allowed` 必须为 `false`，否则在进入状态机之前即拒收（`INVALID_SCOPE`）。
- 本规约不宣称任何真实运行系统（Soma / Axon / Enra / Cote / Ortu / Lydi）已经实现对应接口。

---

## 2. 离线回放器模块清单

源码位置：`D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-1026-r2\simulator\`

| 文件 | 职责与核心约束 |
| --- | --- |
| `models.py` | 24 个必填信封字段校验、canonical JSON + SHA-256、`compute_event_fingerprint()`（规范 24 字段剔除过渡别名 `project_id`/`event_seq`）、`expected_project`/`expected_goal_id`（`PROJECT_MISMATCH`/`GOAL_MISMATCH`）、旧别名大小写无关拒收、冲突拒收、正式编号非空拒收、直返终态禁造 `job_id`、Enra 提权字段拒收、Cote 弃权校验与 `usage_slot` 完整度校验。 |
| `clock.py` | 可控逻辑单调时钟（`DeterministicClock`），不读取系统墙钟；支持 `advance()`、受控 `set_time()`、`is_expired()`（`now >= expires_at`）、`elapsed_since()` 与序列化恢复。 |
| `store.py` | 原子本地 JSON 持久化存储（`LocalJsonStore`，临时文件 + `os.replace`），显式支持 `close()` 后丢弃内存状态并从磁盘完整重载：状态、已用预算、整改次数、无进展次数、最后连续游标、**持久化 `seen_event_ids`（含 `buffered`/`committed` 与规范指纹）**、幂等表、未决对账项、Axon 合成台账与时钟，绝不清零。 |
| `adapters.py` | `Master` / `Ortu` / `Enra` / `Cote` / `Axon` / `Lydi` 六角色合成适配器与 `FaultProfile` 故障注入开关。维护本地动作计数，`external_dispatch_count` 硬编码返回 `0`。 |
| `engine.py` | 事件驱动确定性状态机（`OfflineLoopEngine`），严格按 Stage 0–7 前置顺序执行：**Stage 0** `project`+`goal_id` 校验 → **Stage 1** 持久化 `seen_event_ids` 唯一性校验（`EVENT_ID_DUPLICATE`/`BUFFERED_EVENT_DUPLICATE`/`EVENT_ID_CONFLICT`）→ **Stage 2** epoch 围栏（`<`/`>`）→ **Stage 3** `seq` 去重/冲突 → **Stage 4** 终态不可逆 → **Stage 5** 活跃 `attempt_id` 门禁（`ATTEMPT_MISMATCH`，先于乱序缓冲）→ **Stage 6** 乱序缓冲并持久化 `seen_event_ids[event_id].status="buffered"` → **Stage 7** 纵深再核对 `project`/`goal_id`/`attempt_id` 后提交 `committed` 与连续游标。 |
| `scenarios.py` | 覆盖任务书全部 12 条联合验收场景（`S01`–`S12`），`inputs` 补录 `goal_id`/`task_id`/`revision`/`target_version`/`producer`/`consumer`。 |
| `run_all.py` | CLI 入口，支持 `--mode round1` 与 `--mode full`（接入 `fault_fuzzer.py`）；输出 `1026-r2/results/scenario_traces/S01.json`–`S12.json`、`full_summary.json` 与 `fault_injection_report.json`。 |
| `fault_fuzzer.py` | 故障注入与有界 fuzzing 器：执行 `compat_samples.json` 全量 **30** 向量校验（含 `CS-27`–`CS-30`）、6 副作用边界崩溃重启等价性对照（含 `epoch+1` 与 `STALE_EPOCH`）、`4!=24` 有界事件重排全排列枚举、永久缺口跨重启、`FI-06/07/08` 并发受理竞争、`FI-03/13/16` 专项故障、**R2 四情景前置门禁验证套件（`FI-21`–`FI-24`）** 以及可达状态/未覆盖转移统计。 |
| `test_offline_loop.py` | `unittest` 测试集（**20 项**），在原有 16 项基础上新增 `TestRectificationR2Guards` 四情景矩阵（正常 / 乱序暂存 / 重启 / 重复投递）×（`GOAL_MISMATCH`/`PROJECT_MISMATCH`/`ATTEMPT_MISMATCH`/`EVENT_ID_CONFLICT`/`EVENT_ID_DUPLICATE`/`BUFFERED_EVENT_DUPLICATE`）。 |

---

## 3. 12 场景与不变量追溯表

产物目录：`D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-0945\results\`  
汇总文件：`round1_summary.json`（首轮实测 `12/12` 通过，共 `95` 条断言全部通过，总外发计数 `0`，耗时 `247.53 ms`）。

| 场景 | 目标行为 | 关键不变量 / 守卫 | 实测终态（观测状态） | `external_dispatch` | `simulated_accept` | 剩余调用 / 令牌 | 轨迹证据 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `S01` | 正常规划、单次受理、候选可核验、独立通过、等待主控 | 端到端闭环不自动合入/发布；候选 `verified=true` | `awaiting_master_decision` (`ok`) | `0` | `1` | `7` / `98200` | `scenario_traces/S01.json`（7/7） |
| `S02` | 规划缺关键边界，停在待澄清 | Ortu 报缺边界后不派发 Axon | `needs_clarification` (`ok`) | `0` | `0` | `9` / `99500` | `scenario_traces/S02.json`（5/5） |
| `S03` | 同一幂等键重复请求，只受理一次 | 同序重放与异序同键同摘要均去重，不重复扣费 | `awaiting_master_decision` (`ok`) | `0` | `1` | `7` / `98200` | `scenario_traces/S03.json`（7/7） |
| `S04` | 相同键不同内容，冲突并保持原记录 | 报 `IDEMPOTENCY_CONFLICT`；原摘要保留且不新增受理 | `candidate_binding` (`ok`) | `0` | `1` | `8` / `98500` | `scenario_traces/S04.json`（7/7） |
| `S05` | 请求已发后断线，重启先对账，不重发 | `dispatch_unknown` → 真实关库重载 → 对账恢复，零重发 | `awaiting_master_decision` (`ok`) | `0` | `1` | `7` / `98200` | `scenario_traces/S05.json`（11/11） |
| `S06` | 乱序、重复和序号缺口，不倒退、不跨缺口 | `event_gap` 缓冲、`SEQ_DUPLICATE`、`SEQ_CONFLICT`、补齐排空、终态不可逆 | `awaiting_master_decision` (`ok`) | `0` | `1` | `7` / `98200` | `scenario_traces/S06.json`（12/12） |
| `S07` | 阶段耗尽预算，停止后续节点 | `max_calls=2` 耗尽后转 `halted_policy`，阻断后续复核 | `halted_policy` (`ok`) | `0` | `1` | `0` / `98500` | `scenario_traces/S07.json`（6/6） |
| `S08` | 上游记录零但用量不完整，不继续消费 | `usage_complete=false` 跨重启保留并阻断续跑 | `halted_policy` (`ok`) | `0` | `1` | `8` / `99500` | `scenario_traces/S08.json`（7/7） |
| `S09` | 未产生候选或候选摘要变化，拒绝进入通过 | `CANDIDATE_MISSING` 与 `CANDIDATE_DIGEST_MISMATCH`（子例）均禁入通过 | `candidate_binding` (`ok`) | `0` | `1` | `8` / `98500` | `scenario_traces/S09.json`（8/8） |
| `S10` | 复核拒绝后整改，旧证据与新候选严格隔离 | 整改生成 `att-002` 与新摘要；旧回执背书报 `STALE_RECEIPT_FORBIDDEN` | `awaiting_master_decision` (`ok`) | `0` | `2` | `5` / `96900` | `scenario_traces/S10.json`（7/7） |
| `S11` | 达到整改上限或无进展，转人工并保留诊断 | `max_rectifications=2` 主例与 `max_no_progress=2` 子例均转人工并留诊断 | `escalated_human` (`ok`) | `0` | `3` | `3` / `95600` | `scenario_traces/S11.json`（10/10） |
| `S12` | 权限过期、撤回或跨项目事件，禁止新增动作 | 跨项目 `PROJECT_MISMATCH`、过期 `AUTH_EXPIRED`、撤回 `AUTH_REVOKED`（子例）零受理 | `halted_policy` (`expired`) | `0` | `0` | `9` / `99500` | `scenario_traces/S12.json`（8/8） |

### 关键负例测试追溯（`test_offline_loop.py`）

| 用例名 | 覆盖点 | 预期结果 |
| --- | --- | --- |
| `test_rejects_all_former_aliases` | 6 个旧别名（`Engram`/`SMS`/`Cortex`/`SCM`/`Genesis`/`Themis`） | `ALIAS_FORBIDDEN` |
| `test_rejects_project_and_project_id_conflict` | `project` 与 `project_id` 并存且不一致 | `SCOPE_CONFLICT` |
| `test_accepts_matching_project_and_project_id` | `project` 与 `project_id` 并存且一致 | 校验通过 |
| `test_rejects_seq_and_event_seq_conflict` | `seq` 与 `event_seq` 并存且不一致 | `SEQ_ALIAS_CONFLICT` |
| `test_rejects_non_null_formal_ids` | `task_id` / `revision` / `target_version` 非空 | `FORMAL_ID_NON_NULL` |
| `test_rejects_fabricated_job_id_on_direct_terminal` | `direct_terminal=true` 且 `job_id!=null` | `INVALID_JOB_ID_FOR_DIRECT_TERMINAL` |
| `test_rejects_enra_permission_grant_in_payload` | Enra 载荷携带 `grant_permission` 等提权键 | `ENRA_PRIVILEGE_ESCALATION` |
| `test_rejects_network_merge_publish_allowed_true` | 离线作用域打开联网/合入/发布 | `INVALID_SCOPE` |
| `test_direct_terminal_keeps_job_id_null` | Axon 直返终态 `completed_unverified` | `active_job_id is None` |
| `test_cote_abstention_allowed_and_recorded` | Cote 弃权 | 允许继续并记录弃权依据 |
| `test_closed_store_cannot_mutate_and_restart_preserves_state` | `close()` 后读写拒收与磁盘重载保真 | 游标/预算/幂等表零丢失 |
| `test_no_network_imports_in_simulator` | 全量 AST 检查 | 零网络模块导入 |

---

## 4. R2 退回整改（`0.1.1-offline`）与四情景复验矩阵

针对独立验收退回的两项缺陷（错目标/错尝试前置阻断缺失、复用 `event_id` 递增 `seq` 未拦截），`0.1.1-offline` 在隔离目录 `architecture-loop-offline-20270102-1026-r2` 完成整改并复验：

| 情景（`FI-21`–`FI-24`） | `GOAL_MISMATCH` | `PROJECT_MISMATCH` | `ATTEMPT_MISMATCH`（超前 `seq` 不入缓冲） | `EVENT_ID_CONFLICT`（递增 `seq`） | `EVENT_ID_CONFLICT`（同 `seq` 改负载） | 完全相同重放 |
| --- | --- | --- | --- | --- | --- | --- |
| `normal`（正常态） | 拒收、零副作用 | 拒收、零副作用 | 拒收、游标不前移 | 拒收、保留原记录 | 拒收、保留原记录 | `EVENT_ID_DUPLICATE` |
| `buffered_out_of_order`（乱序暂存） | 拒收、缓冲未污染 | 拒收、缓冲未污染 | 拒收、缓冲未污染 | 拒收、保留原记录 | 拒收、保留原记录 | `BUFFERED_EVENT_DUPLICATE` / `EVENT_ID_DUPLICATE` |
| `restart`（关库磁盘重载） | 拒收、零副作用 | 拒收、零副作用 | 拒收、游标不前移 | 拒收、`seen_event_ids` 保留 | 拒收、`seen_event_ids` 保留 | `BUFFERED_EVENT_DUPLICATE` / `EVENT_ID_DUPLICATE` |
| `duplicate_delivery`（含同值别名） | 拒收、零副作用 | 拒收、零副作用 | 拒收、游标不前移 | 拒收、保留原记录 | 拒收、保留原记录 | `EVENT_ID_DUPLICATE` |

| 项目 | `1026-r2` 实测指标 | 证据文件 |
| --- | --- | --- |
| S01–S12 联合验收场景 | **`12/12` 通过**（`external_dispatch_count=0`，`inputs` 含 `goal_id` 与空正式编号） | `1026-r2/results/full_summary.json` |
| `compat_samples.json` 向量校验 | **`30/30` 通过**（含 `CS-27` `GOAL_MISMATCH`、`CS-28`/`CS-29` `EVENT_ID_CONFLICT`、`CS-30` `EVENT_ID_DUPLICATE` 24 字段指纹精确匹配） | `1026-r2/results/fault_injection_report.json` |
| R2 四情景前置门禁套件（`FI-21`–`FI-24`） | **`4/4` 通过**（零受理增量、零扣费、零游标前移、零缓冲污染、原记录完整保留） | `1026-r2/results/fault_injection_report.json` |
| 6 副作用边界重启等价性（含 `epoch+1` 与 `STALE_EPOCH`） | **`6/6` 等价于无中断基线 `S01`** | `1026-r2/results/fault_injection_report.json` |
| 有界事件重排全排列枚举（`seq 2..5`，`4!=24`） | **`24/24` 通过**（另 `FI-10` 永久缺口跨重启保 `event_gap`） | `1026-r2/results/fault_injection_report.json` |
| 故障注入总检查数 / 违例数 | **`71` 项检查 / `0` 项违例** | `1026-r2/results/full_summary.json` |
| 可达状态覆盖（相对 `transition_table.json` 12 态） | **`11/12`**（未覆盖：`cancelled`，引擎已实现 `goal.cancel`） | `1026-r2/results/fault_injection_report.json` |
| 转移覆盖（相对 `transition_table.json` 59 条） | **`17/59`（28.8%）** / **未覆盖 `42` 条**（逐条清单见报告） | `1026-r2/results/fault_injection_report.json` |
| 显式延后/部分建模项 | `FI-13`（`reserved_unknown_tokens` 后到退差额延后）、`FI-19`（磁盘写失败瞬闭内存发送门延后） | `1026-r2/results/fault_injection_report.json` |

### 主要语义对齐说明（不阻断离线验收）
1. **`S07` / `S08` 终态口径**：`engine.py` 采用 fail-closed `halted_policy`（与 `00-overview.md` 一致），而 `02-state-machine.md` / `03-fault-recovery.md` 分别记 `escalated_human` / `paused_reconciliation`；两者均保证停止后续消费且不重置已用额度。
2. **跨项目事件隔离**：`engine.py` 对 `PROJECT_MISMATCH` 与 `GOAL_MISMATCH` 仅零副作用拒收该越界事件，不终止合法主运行。
3. **错误码同义映射**：如 `ALIAS_FORBIDDEN` ↔ `LEGACY_ALIAS_REJECTED`、`CANDIDATE_MISSING` ↔ `MISSING_CANDIDATE_SHA256`、`EVENT_ID_CONFLICT` ↔ `DUPLICATE_EVENT_ID_CONFLICT`、`STALE_RECEIPT_FORBIDDEN` ↔ `STALE_RECEIPT_REUSE`、`INVALID_JOB_ID_FOR_DIRECT_TERMINAL` ↔ `DIRECT_TERMINAL_FABRICATED_JOB_ID`，完整映射见 `fault_injection_report.json`。

---

## 5. 新进程复验命令与清理范围

在任意新的 `pwsh` 进程中直接执行（无需修改仓库、无需联网、使用 `-B` 不生成 `__pycache__`）：

```powershell
# 1) 运行 R2 全量模式（S01-S12 + fault_fuzzer.py 71 项检查，含 R2 四情景与 30 条向量校验）
python -B -X utf8 D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-1026-r2\simulator\run_all.py --mode full

# 2) 运行全部单元测试（20 项：含 TestRectificationR2Guards 四情景矩阵与零网络 AST 检查）
python -B -X utf8 -m unittest discover -s D:\Synoe\.synoe\artifacts\architecture-loop-offline-20270102-1026-r2\simulator -v
```

`0.1.1-offline` 复验记录：
- `run_all.py --mode full`：退出码 `0`，`12/12 scenarios passed` + `fault_fuzzing: 71/71 passed, 0 violations`，`external_dispatch_count=0`，耗时 `1193.76 ms`。
- `unittest discover`：退出码 `0`，`Ran 20 tests in 0.513s`，`OK`（跳过 `0`）。
- 临时状态文件均在 `tempfile.TemporaryDirectory` 内创建并在用例结束后自动清理；持久化产物仅写入 `1026-r2/results/` 目录，原 `0945` 目录与主仓未做任何修改。

---

## 6. 证据分级与限制说明

| 证据类别 | 本次状态 | 说明 |
| --- | --- | --- |
| 真实工程实测 | **未执行** | 按任务边界严禁连接 6 个运行系统或触发真实派工。 |
| 获准历史回放 | **未执行** | 无获准导入的真实历史运行日志；未读取其他会话产物。 |
| 合成故障与离线回放 | **已执行（首轮+二轮通过）** | `S01`–`S12`（95 条断言）、`fault_fuzzer.py`（63 项检查、0 违例）及 16 项 `unittest` 全部通过，`external_dispatch_count = 0`。 |
| 有界重排 / 并发模拟 | **已执行（通过）** | `seq 2..5` 全排列 `24/24` 通过；`FI-06/07/08` 竞争与 `FI-01..05` 跨重启等价性 `6/6` 通过。 |

已知限制与风险：
1. **单机单进程模拟存储**：`LocalJsonStore` 使用原子 JSON 文件替换验证跨实例关闭/重载保真，不模拟多进程文件锁竞争、磁盘损坏或半写掉电场景（`FI-19` 延后）。
2. **合成适配器非真实契约实现**：适配器返回的用法、延迟、错误码与回执为本地合成模型，未来接入真实系统时仍须分别在对应仓库内进行独立联调与契约验收。
3. **跨进程真 kill 重启与退差额结算**：二轮通过关闭并重建存储/引擎实例（含 `epoch+1`）验证崩溃恢复，未做真实 OS 子进程强杀；`reserved_unknown_tokens` 后到回执退差额机制（`FI-13`）待实盘账本阶段实现。
4. **计量字段**：回放器消耗的 `calls`、`tokens` 为合成逻辑额度，不代表任何真实模型账单或免费额度剩余。
