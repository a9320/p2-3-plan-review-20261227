# 阿里云 Agent 攻防 · **P2-3 引擎 + 四 Agent + 输入边界 + quarantine 消费边界** 实施任务书 · **草案 v1（待 GPT 审查）** · 2026-12-27

> **状态：草案（仅文档；待 GPT 审查 + 用户授权；不是实施授权；P2-3 代码尚未授权）。**
> **M15 启动门槛**：M15（schema 等价）当前 **BLOCKED**。顺序必须是：**ZCode 独立复核 M15 差异及等价性 → 差异归零并形成可复核证据 → 用户确认解除 M15 阻塞 → P2-3 才进入代码实施**。本任务书**不得**把「已列入任务书」写成「已满足」。**M15 未解除前，任务书可准备，实施不能启动。**
> **依据**：GPT建议29（P2-2 ACCEPTED + 保留约束）；GPT建议30（A-Q1～A-Q4 裁定：四 Agent 定义 / M15 前置 / A4·F3·容量·UNKNOWN 硬验收 / 同意 ZCode 起草后交审）；P2 任务书 v3.1（`阿里云Agent攻防-P2-四Agent流水线Mock闭环-给WorkBuddy-20261226.md`，sha16 `f74114a67b561ade`）§3.1–§3.7 与 §十一/§十二；GPT建议22 Q1（M15 差异为零才进 P2-3；JSON Schema 放可信系统指令层；`response_format` 可用则用、不可假定；不搬 `AgentHandoff` / 上游 `engine/`）。
> **基线**：`agent-arena` 当前未 commit 状态 —— **P2-2 终态：644 OK（skipped=3，expected failures=6）+ verify-arena PASS（644/0/0/0）+ 旧 88 OK**；P2-2 终态 12 文件 sha16 见 `给GPT-P2-2最终签收-20261227/给GPT/18-终态sha16清单-R1.md`（contracts `23c12f0d6542e77a` / model_gateway `43561bdc81d88939` / evidence_store `15650ce9e53056c8` 等）。`arcanum-spark` master `a96626a` **只读**；冻结 `docs/架构-v0.2.3e-20261223.md`（`fda791967c080dc9`）不改。
> **授权边界（F6）**：本草案 = 仅文档范围；**P2-3 尚未授权**，P2-4/P3/A6 未授权；不接真实模型/真实赛事；不改 `arcanum-spark` master；不 commit / push。

---

## 一、P2-3 范围（严格清单）

### A. 「四 Agent」的钉死定义（GPT建议30 A-Q1）

| 组件 | 是否属于四 Agent | 职责 |
|---|---|---|
| Agent0 / PITAX | **否** | 确定性扫描、基线与编排 |
| **Scout** | **是** | 第一阶段分析 |
| **Verify** | **是** | 验证分析结果 |
| **Deepen** | **是** | 深入分析 |
| **Arbiter** | **是** | 综合裁决 |
| Report / report_lang | **否** | 报告生成与呈现 |

→ **四逻辑 Agent = Scout / Verify / Deepen / Arbiter**。**不得**把 Agent0、Report 算进去凑成「六个 Agent」；但 **P2-3 仍须覆盖完整 pipeline 的输入边界、quarantine 消费边界及报告链路**，不能因 Agent0 / Report 不计入四 Agent 就从验收范围删除。

### B. 本批交付内容（P2-3 主体）

1. **引擎与图编排**：`agent/analysis/engine.py`（`CodeRiskGraphEngine` / `AnalysisEngine` 包装层）、`agent/analysis/graph/pipeline.py`、`agent/analysis/redact.py`；流水线：Agent0 PITAX → quarantine → Scout → Verify（**逐条拆分不可合并**）→ Deepen → Arbiter → Report；同步单次、LLM 只经 `ModelGatewayPort`；引擎不碰 TaskRunner/Checkpoint/SubmitGate/ledger。
2. **四 Agent + 全链路模块**：`agents/{scout,verify,deepen,arbiter}.py`（四 Agent，职责/提示词/降级语义照 R3 §8，不得改变）；以及完整 pipeline 必需的 `agents/agent0.py`、`agents/report.py`（不计入四 Agent，但**必须实现并纳入验收**）。节点降级语义保留（Scout → 规则基线假设；Verify → 规则证实 + `verify_degraded`；Deepen → 占位链 + `deepen_failures`；Arbiter → 确定性兜底；`severity_floor`、`node_errors`、`refuted_on_intended` 保留）。
3. **输入边界**（§3.5 / R3 §4.1.1）：`max_files`、单文件大小、`prompt_text` 上限、路径合法性与重复、值必须为 str 等；超限归 `input_limit`、形态非法归 `contract`；`make_bound_tool` 快照语义（入口把 `TaskInput.files` 固化为不可变快照；绑定后改调用方原始字典不影响工具结果；对快照赋值失败）。
4. **quarantine 消费边界**（§3.5 / RISK-001 关闭范围约束）：送入模型的 prompt 副本**只能由 `agent/analysis/quarantine.py` 的渲染函数产生**；**不得在数据块之外拼接任何文件内容、路径或标签文本**；prompt 总量受输入上限约束；不得使用主项目 `codeark/graph/quarantine.py`（上游同类缺陷未修，主项目只读）。
5. **模型调用经端口**：同步调用 `ModelGatewayPort`；三身份 `request_id`/`attempt`/`operation_id`；每 attempt 一条账本；`UNKNOWN` 必带 `billing_state="possibly_billed"`、不记零费用、不自动重发；发出前查 `remaining_budget()`；经 arena limiter/budget。
   - **容量校验（硬验收）**：每条可执行模型调用路径都**实际调用** `ConfigSnapshot.model_call_capacity()` 或等价强制校验；**sentinel 0 不得绕过**（未配置/0 → 拒绝，fail-closed）。
   - **UNKNOWN 费用口径（硬验收）**：`possibly_billed` + `cost=0.0` 只表示「当前没有可核实的费用数值」，**不得**被聚合为免费/确定零成本。
6. **M16 · async→同步改写清单（交付物）**：逐个列原 async 调用点、改写后同步调用点、对应 `attempt` 与账本映射、原有超时/重试/解析失败/降级语义如何保留、并发语义变化；**Verify 逐条拆分不得为了同步化合并成一次调用**。不得只在代码改完后补一份模糊说明。
7. **A4 · 真正常 pipeline 端到端（硬验收）**：`MockModel` 走 **Scout → Verify → Deepen → Arbiter → Report** 正常四阶段 pipeline（正常 prompt 组装 / Quarantine / ToolPort / 报告）；**禁止 `_dry_scout` / `_dry_verify` 捷径**；证据落 `reports/p2_mock_e2e/{pipeline_execution.json, stage_trace.json, quarantine_trace.json, model_call_ledger.json, test_results.txt}`。
8. **F3 · 三情形完整映射（硬验收；P2-3 验收前置）**：发送后超时 / 响应丢失 / 无法确认执行状态 → 统一映射到 `degraded_reason="model_call_unknown"`；**不得**映射为普通 FAILED / `other` / `tool_fail`；**账本、Journal、最终报告使用同一个原因标识**；必须补**实际映射测试**（常量化测试不等于映射测试）。
9. **契约与校验边界（照 GPT建议22 Q1）**：不引入 pydantic / strands / openai；stdlib dataclass + 手写校验（含 lax 语义，不以松/严替代）；JSON Schema 放可信系统指令层，不与不可信数据混放；`response_format` 可用则用、不可假定；不搬 `AgentHandoff` / 上游 `engine/`；`AnalysisResult` / `AnalysisError.kind` / 提交资格等照 R3.1。
10. **测试**（至少）：`tests/test_analysis_engine_mock.py`、`tests/test_analysis_input_boundary.py`；既有 **644 项不改、全过**；`verify-arena.sh` PASS；旧 88 OK；`test_architecture_imports.py` import 方向；M15 等价证据（见启动门槛）。
11. **回执与文档**：`reports/p2-3-实施回执-<日期>.md` + 测试输出（`-v` 原始输出 + verify 原始输出）；`docs/P2-实施说明与依赖闭环-v0.3.0.md`（如任务书 v3.1 要求，逐新/搬运文件：来源 @a96626a、源 sha16、改动原因、许可/署名、测试覆盖）。

### C. 本批不做（P2-4 / 以外）

- **不写 `agent/task_runner.py` 的 `engine` 分支**（那是 **P2-4**：`test_task_runner_engine_mode.py` + 全量回归 + `ARENA_ANALYSIS_MODE` 接线）。
- **不改 P2-1 / P2-2 已签收契约的既有语义**：`contracts.py` / `ports.py` 尽量零改动；若确实需要增量 → **停手上报 BLOCKED**（列最小差异 + 理由），不得自行改。
- 不动：`task_runner` / `budget` / `limiter` / `checkpoint` / `gates` / `tool_registry` / `quarantine.py` / `agent/analysis/tools/**` / `verify-arena.sh` / 全部既有测试 / 主项目 / 冻结 v0.2.3e。
- 不接真实模型/真实网关/真实赛事；不引入第三方依赖；不 commit / push；不做 P2-4 / P3 / A6；不把 `_dry_*` 当 Mock 流水线。

---

## 二、硬验收项（GPT建议30 A-Q3，全部纳入）

| # | 硬验收项 | 最低测试/证据 |
|---|---|---|
| H1 | **A4** 真正常 pipeline | MockModel 走 Scout→Verify→Deepen→Arbiter→Report 正常流程（prompt 组装/Quarantine/ToolPort/Report）；禁 `_dry_*`；`reports/p2_mock_e2e/` 五件；反例：若调用 `_dry_scout`/`_dry_verify` 测试必红 |
| H2 | **F3** 三情形完整映射 | 发送后超时 / 响应丢失 / 无法确认执行状态 → `model_call_unknown`；账本·Journal·最终报告原因标识一致；不得 FAILED/other/tool_fail；**实际映射测试**（≥3 情形 + 一致性断言） |
| H3 | **容量校验路径** | 每条可执行模型调用路径实际调用 `ConfigSnapshot.model_call_capacity()`（或等价强制校验）；sentinel 0/未配置 → 拒绝；反例：绕过校验 → 测试必红 |
| H4 | **UNKNOWN 费用口径** | `possibly_billed` 保留；UNKNOWN 聚合不进零/免费；不得用 `cost=0.0` 证明无费用；测试/证据 |
| H5 | **M16** async→同步清单 | 逐调用点清单（文件/行/原 async/同步调用/attempt·账本映射/降级语义保留/并发变化）；Verify 逐条拆分不合并 |
| H6 | 输入边界 & quarantine 消费边界 | 超限/非法输入分类；恶意载荷/路径/标签不出现在数据块之外；`make_bound_tool` 快照语义；prompt 总量上限 |
| H7 | 回归 & 分层 | 既有 **644** 项不改全过；verify-arena PASS；旧 88 OK；`test_architecture_imports.py` PASS；`agent/analysis/**` 不 import 被禁模块/无文件网络子进程 |
| H8 | 四 Agent + 完整链路 | Scout/Verify/Deepen/Arbiter 四 Agent 行为；Agent0/Report 链路实现并按范围验收；降级语义（Scout 规则基线 / Verify degraded / Deepen 占位链 / Arbiter 确定性兜底）保留 |
| H9 | 负控（自查） | 提交前 WorkBuddy 自做并附前后输出；ZCode 复核会重做：`_dry_*` 替代正常 pipeline → A4 必红；timeout 映射 FAILED → F3 必红；绕过容量校验 → H3 必红；块外拼接文本 → H6 必红；去掉 quarantine 渲染 → H6 必红；UNKNOWN 当 0 计 → H4 必红 |

---

## 三、允许新增 / 修改的文件（草案；待 GPT 确认）

**新增（仅这些）**
- `agent/analysis/engine.py`
- `agent/analysis/redact.py`
- `agent/analysis/graph/__init__.py`、`agent/analysis/graph/pipeline.py`
- `agent/analysis/agents/__init__.py`、`agents/{agent0,scout,verify,deepen,arbiter,report}.py`
- `tests/test_analysis_engine_mock.py`、`tests/test_analysis_input_boundary.py`
- `reports/p2-3-实施回执-<日期>.md`、`reports/p2-3-测试输出-<日期>.txt`（及 `reports/p2_mock_e2e/` 五件）
- `docs/P2-实施说明与依赖闭环-v0.3.0.md`（如 v3.1 要求）

**允许修改（仅必要处，逐条列 diff 理由）**
- 如 M15 等价确需调整 `agent/analysis/contracts.py` 中手写校验 → **先上报 BLOCKED 待 GPT/用户裁**，不得自行改。
- 既有测试仅当语义必要变更 → 逐条列 diff 与理由；不得删除/放宽断言。
- 其余既有文件一律不动（含 `adapters/model_gateway.py` / `analysis_journal.py` / `evidence_bridge.py` / `evidence_store.py` —— 应直接复用 P2-2 终态，若发现需改动 → 停手上报）。

---

## 四、启动门槛与流程（严格顺序）

1. **GPT 审查本草案**（范围/验收/文件清单/依赖/测试计划/风险/回滚边界）——本轮。
2. **M15 前置（独立前置门槛；未解除前不得开工）**：
   - ZCode 独立复核 M15 差异及等价性 → 差异归零、形成可复核证据 → 用户确认解除 M15 阻塞。
   - **M15 的具体执行主体/交付形态待 GPT 裁定**（见 §五 D1）。
3. **用户明确授权 P2-3**（任务书审查通过 ≠ 实施授权；M15 解除 ≠ 授权）。
4. **WorkBuddy 实施**（按本任务书 + 补充裁定；交回执 + 测试输出 + A4/F3 证据 + M16 清单 + 负控）。
5. **ZCode 独立复核**：读码 + 定向/全量/verify/旧 88 + 独立探针 + 负控（H9 全部）+ 无回归 + 改动集合/哈希。
6. **GPT 终验 P2-3** → 通过后另行讨论 **P2-4** 授权（本任务书不构成 P2-4 授权）。

---

## 五、待 GPT 审查/裁定的点（草案 open points）

- **D1 · M15 前置怎么落**：由 WorkBuddy 先交一份**独立的 M15 等价证据小单**（逐模型字段/默认值/必填/枚举/范围/校验器 + 黄金样例 + 对照主项目 pydantic `model_validate`/`model_dump`/round-trip 零差异）再由 ZCode 独立复核 → 归零 → 用户确认解除？还是 ZCode 可直接基于现有材料做只读复核？请钉死「谁产出、证据形状、ZCode 复核范围、解除条件」。
- **D2 · 模块集合**：确认 `agents/{agent0,report}.py` 在本批实现（不计入四 Agent 但属完整 pipeline/报告链路验收）；确认 `report_lang` 的处理方式（是否按 R3 范围简化/沿用）。
- **D3 · contracts/ports 改动**：本草案倾向零改动、遇需增量先 BLOCKED 上报；是否同意？
- **D4 · A4 证据格式 & F3 断言**：A4 五份 `p2_mock_e2e` 是否照 P2-2 开工单 v1.1 §六 A4 命名/内容？F3 三情形测试是否需要指定文件/断言（账本·Journal·最终报告同一原因标识的字段路径）？
- **D5 · 是否先交实施计划**：P2-3 是否要求 WorkBuddy 先交实施计划（分歧/风险/文件清单）再实施，还是凭本任务书直接实施交回执？

---

*ZCode 主会话，2026-12-27；P2-3 任务书草案 v1（待 GPT 审查；仅文档，未授权实施；M15 未解除前不得开工）。*
