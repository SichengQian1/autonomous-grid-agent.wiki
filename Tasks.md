# 三类任务

世界任务分三类，通过两种方式获取：推理类和长上下文类由世界新闻被动推送，自进化类由开拓者在任务点主动领取。本页按这个分类讲解实现，并给出每类在代码里的入口。

三类任务共用一位先锋，但状态机、证据规则和安全门相互独立：任务答案不能当宝藏线索，宝藏线索也不能当任务答案，官方消息只影响价格窗口。

## 获取通道与代码入口

| 分类 | 获取方式 | 数据字段 | 入口 | 关键模块 |
| --- | --- | --- | --- | --- |
| 推理类 | 世界新闻·官方消息（被动） | `world_news.official_news` | `state.market.observe` | `market.py`、`economy.py` |
| 长上下文类 | 世界新闻·民间传闻（被动） | `world_news.folk_legends` | `treasure.observe` | `treasure.py` |
| 自进化类 | 任务点·开拓者领取 | `turn.phase_task` | `TaskManager.plan` | `tasking.py` 及 `task_*` |

前两类每回合随回合数据到达，代码不需要主动请求。第三类只有先锋走到任务点并接取后，`turn.phase_task` 才会带内容。

## 推理类：官方消息与价格窗口

官方消息描述停产、涨价、恢复这类供需事件。代码分两级解析，先做确定性正则提取，再用模型补充叙述性解读。

### 确定性解析

`MarketMemory.observe`（`solution/market.py`）逐句解析官方消息：

- 按矿种别名匹配 `stone|石矿`、`iron|铁`、`copper|铜`，一句只认一个矿种。
- 时间窗支持三种写法：`第X天至第Y天`、`明天/明日/tomorrow`、`第X天`。有 `持续N天` 时按起点加天数推算终点。
- 提取显式的 `价格` 数字、`closed`（停工/停采）、`rising`（涨价/上涨）、`recovery`（恢复/重新开放）。
- 带否定词（`不会`、`不再`、`可能`、`may`）且不是恢复的句子直接丢弃。
- 恢复句没有明确跨度时，终点取第 10 天。
- 同矿种同区间的窗口会被覆盖，超过 40 条的旧窗口按到期清理。

解析结果存进 `PriceWindow`。`closed()`、`expected_price()`、`will_rise()` 是对外查询。

### 模型解读

叙述性消息里，日期和影响需要理解。`MarketMemory.ingest_interpretation` 接收模型返回的窗口列表，并逐条核验：

- `evidence` 必须是官方消息原文的真实子串，长度在 8 到 500 之间。
- `start_day` 到 `end_day` 必须落在 `source_day` 起的五天窗口内，且不超过第 10 天。
- `confidence` 必须不低于 0.95。
- 显式 `price` 必须是对应数字的整数，且该数字要出现在引用文本里，否则忽略价格。
- `recovery` 为真时才取消同窗口的关闭和涨价。

这条通道的入口在 `CompetitionPlanner._background_prompt`：只有存在实质新消息、且非任务预算还有额度时才发起，请求同时携带宝藏线索和官方消息，模型返回的 `market` 部分交给 `ingest_interpretation`。

### 如何影响决策

价格窗口只影响规划，当前成交始终用运行时价格。`economy.plan` 里的用法：

- `state.market.closed(ore, day)` 为真时跳过该矿点，不去采无法产出的矿。
- `expected_price` 在可等待时把未来价格纳入比较，`ore_hold_days`（默认 2）内把视野拉到持有期结束。
- `will_rise` 为真时给该矿的收益乘 `market_forecast_weight`（默认 1.25）。
- 前两天默认囤矿（`hoarding`），第三天起才按真实价格批量采卖；囤矿期间的提前出售只允许两类例外：必要防御资金缺口，或满背包的一个小工作批次。
- 第二天只有主矿工按官方消息支持的涨价或停采矿种优先选点，依据写入 `day_two_forecast`，并注明这是供应窗口推断，不等于已承诺的售价。
- 建墙用的石头不会被当普通库存卖掉（`planner` 里检查 `market.closed("stone", ...)`）。

任务书示例（塌方导致明后两天停采、铁价上涨、大后天恢复）正好对应 `observe` 的日期跨度、持续天数和 `recovery`：恢复句结束同窗口的关闭与涨价。

## 长上下文类：民间传闻与宝藏

宝藏的目标是：证据充分时，用最少的路程代价在正确的地点、时间和材料上开启祭坛。程序负责来源归属、商店绑定、数量、几何和时间校验，模型只负责解读叙述性效果。

### 来源记忆

`TreasureKnowledge.observe` 每回合把民间传闻按固定长度切段保存，段间重叠 100 字符，避免短要求被切断。每段带来源编号、日期、偏移和指纹。整局约 192 KiB 上限，超出部分记入 `omitted` 并写进日志；来源去重上限 256 条。新线索到来只把 `reason` 置为 `new_evidence_pending` 并递增 `version`，等下一次分析。

`prompt` 组装请求时各部分有独立预算：来源正文 14000、来源索引 9000、商店目录 10000。显式回查的来源排在最前，其次是上次用过的来源，最后才是新段。这样旧线索编号不会因为后缀切片而消失。模型可以返回 `{"treasure":{"lookup":[...]}}` 回查被省略的旧来源（`recall`），下一轮优先送入。

### 证据绑定

`ingest_llm` 只接受满足 `_evidence` 的条目：每条必须带 `source` 和 `quote`，`quote` 至少 3 个字符且是原文的真实子串，`source` 必须是本次请求实际提供过的来源。材料还要求：

- 道具名能在当前商店目录里找到，且 `shop_quote` 是描述子串，或本身就是传闻直接点名的道具名。
- 数量是 1 到 40 的整数，且数量有单独的 `quantity_evidence`。
- `kind_count` 等于材料种类数，`total_quantity` 等于数量之和，两者都要有 `count_evidence`。

地点必须是当前地图内坐标且带证据；时间窗满足 `1 <= day <= end_day <= 10`，相位是 `day`、`night` 或 `any`。省略的字段按增量更新沿用旧结论，显式空字段撤销旧结论，冲突则停止采购（`unresolved_conflicts`）。`confidence` 字段只作兼容保留，绝不当作执行证据。

### 执行

`TreasureKnowledge.plan` 按当前状态决定动作：

1. 先锋在危险区：先撤离。
2. 材料不齐：白天或已有守卫接力时去商店买，且要留足 `treasure_gold_reserve`（默认 125）和当期发展资金；到期防御缺口会阻断采购。
3. 材料齐但地点、窗口未定：等待。
4. 窗口未到或未到出发时机：等待。
5. 夜间出发前必须确认替补已就位（`guard_ready`）。
6. 到达地点且窗口开启：`SUMMON_TREASURE` 开启。

`departure_due` 按真实最短路径长度反推出发时机，窗口在白天而当前是夜里时顺延到下一个白天。`expedition_ready` 要求携带材料是背包的可行子集，且该候选签名不在 `rejected` 里。

平台结果由 `apply_result` 处理：`1` 已开启、`4` 已被取走都置为 `exhausted`；`2` 地点或时间错误、`3` 材料错误会撤销完整性、把该签名记入 `rejected`，并递增 `version` 触发一次基于真实反馈的重新分析；`0` 表示非法或缺失反馈，同样拉黑该签名。失败组合不会被原样重复尝试。

任务书里"全图唯一、成功开启后再开无奖励"对应 `exhausted`；"同回合双方都正确召唤则都得奖励"是平台行为，代码不做假设。

## 自进化类：任务点与状态机

### 任务结束的四个条件

任务书列出四种结束方式，代码里的对应：

| 结束条件 | 代码位置 |
| --- | --- |
| 任务被完成 | `TaskManager._finish` 检查平台 `last_action_results` 为 `True` 且本回合无错误 |
| 超过超时回合数 | `timeout_rounds` 与 `accepted_round` 换算的剩余回合 |
| 离开任务点一格内 | `_plan_active` 检查 `pioneer.pos.distance_to(task_position) > 1` |
| 领取任务的开拓者死亡 | `pioneer is None` 时规划返回空，由 `active_seen` 触发结算 |

任务结束后无论成败都消失，代码在 `_finish` 里给该任务点设两回合冷却，并累计 `completed` 或 `failed`。任务书给出的 30 回合刷新是平台行为，代码用平台反馈和冷却窗口判断可接取性，不硬编码这个数字。金币等于奖励乘通过率，由平台结算，代码只读取平台结果。

### 先分类，再决定路线

类别由任务点周围的区域类型决定，不依赖任务数组的顺序（`task_audit.task_category`）。区域名以 `1` 或 `2` 结尾时取该数字，否则回退到任务自身的 `task_type`：

| 类别 | 含义 | 主要流程 |
| --- | --- | --- |
| 1 | API 统计题 | 先取数，再让模型按当前数据计算 |
| 2 | 工程修复题 | 读规范、打补丁、跑真实检查器 |
| 0 | 未识别 | 保留通用模型/脚本路线 |

每题开始时重新读取当前要求，不复用上一题的答案、凭证或方法。`TaskManager.plan` 用 `turn.phase_task` 的哈希做任务签名；签名变化就清空待提交答案、命令输出、上下文和方法复用标记，并重置 `accepted_round`。这样上一题的残留不会污染新题。

### 任务状态机

`TaskManager` 是这道状态机。活跃阶段由 `TaskPhase` 枚举描述：

```text
IDLE -> TRAVEL -> ACCEPTING -> WAITING_LLM / WAITING_COMMAND
     -> WAITING_SYNTHESIS -> WAITING_RESULT -> COOLDOWN
                      \-> FAILED
```

规划入口是 `TaskManager.plan`，分三种情况：

1. 场上没有活跃任务：从合法任务里选一个，走近则 `ACCEPT_TASK`，否则朝任务点移动。
2. 平台正在给出 `phase_task`：进入 `_plan_active`，这是解题的主循环。
3. 上一题已结束：`_finish` 结算成败、给该任务点设两回合冷却，回到 `COOLDOWN`。

错误码 `1/2/4/5` 直接把阶段置为 `FAILED`，但保留已收集的证据，允许修正答案后重试。`WAITING_RESULT` 下平台反馈为 `False` 时也转入 `FAILED`，并拉黑刚提交的答案哈希。

选任务的规则在 `_choose_task`：先按 `OccupancyGrid` 与 `distance_field` 算到所有交互格的步数，再要求剩余时间够用（`TravelBudget.fits`）、超时不低于 `task_minimum_timeout`、且不在冷却中。收益按 `(score_reward * 3 + gold_reward) / (distance + 5)` 排序取最高。没有 `timeout_rounds` 的任务直接跳过，因为缺截止时间就无法换算安全返程预算。

#### 命令预算

`_plan_active` 把一次任务的命令次数压在 `step_limit` 内，取 `task_command_step_limit`（默认 8）与 `(timeout_rounds + 1) // 2 + 1` 的较小值。剩余步数、剩余回合和阶段状态都会写进提示词，让模型自己在预算内收敛。超过 `task_stall_limit` 没有进展时，提示词追加没有有效进展的提醒。

命令输出上限为 `task_command_output_limit`（默认 16000）。沙箱结果由 `parse_sandbox_result` 解析 `[exitCode:n]`、`[TIMEOUT]`、`[JUDGER_ERROR]`，再由 `sandbox_category` 归类成可读类别（如 `missing_file`、`syntax_error`、`procedure_check_failed`）。类别会驱动 `recovery` 文案，告诉模型下一步该修路径、修语法还是修断言，而不是重发原命令。

### 沙箱流程

所有命令都经过 `task_programs.SANDBOX_PROGRAM`，一段自包含的 Python。它只在 `/tmp/selfEvolutionTask` 内活动，`inside()` 拒绝任何越界路径，`remaining()` 在 9 秒预算耗尽时抛 `procedure_deadline`。

支持的程序类型：

| kind | 作用 |
| --- | --- |
| `bootstrap` | 读取平台在题面里点名的文件，再转成 `inspect` |
| `inspect` | 按路径、偏移和预算读取文档与源文件 |
| `repair` | 在给定 `cwd` 内做唯一替换，然后跑真实检查器 |
| `script` | 执行有界 shell 脚本 |
| `python` | 编译并执行 Python 源，可带独立校验程序 |
| `api` | 调用环回服务取数并聚合 |

`safe_task_command` 检查自由命令：拒绝删除、关机、提权、外部 URL 等操作，只允许 `_TASK_PROGRAMS` 里的程序名；多行命令或带工作区的命令会被包装成 `script` 程序。模型直接给 Python 源时先用 `ast.parse` 验证再编译传输。任务书里"沙盒无外部网络"和"基础 shell 与 python"正是 `_TASK_PROGRAMS` 与环回限制所覆盖的范围。

#### 修复题

`task_workflows.run_workflow` 负责修复题。它要求答案契约只有一个字段、且目录下只有一个唯一检查器；规范文件名固定为 `spec.md`，歧义就返回 `specification_ambiguous`。

`parse_rules` 从规范里解析三类操作：目录、权限、配置行。`apply` 先校验全部目标（含符号链接逃逸），再逐个改动，并对每个改动记录前后哈希。之后最多跑三轮检查器：检查成功且输出能提取到凭证就返回 `repair_checked`；失败行会被 `parse_rules(feedback=True)` 解析成新的一组待修操作，但同一组修正不会重复应用。检查器本体永远不允许被修改（`checker_edit_forbidden`）。

#### API 题

`task_api.run_api` 只接受环回地址。它按 `records_path` 定位记录数组，按 `filter` 验证服务确实应用了查询条件，按 `pagination` 翻完所有页，最后用 `fields` 里声明的聚合（`count`、`count_equal`、`unique`、`sum`、`min_by`、`max_by`、`constant`）算出答案。完整性、筛选证实和逐字段验证三者都满足，才返回 `checked=True`。任何一步不确认，`TaskContext.data_ready` 就是假，模型答案只能当候选而非已验证结果。

`task_workflows` 里还有一条面向 `{city, total_count}` 家族的自动查询流程，用一次负向查询对照区分服务忽略了查询参数、和服务有意不回显查询对象两种情况。它只在这类已知契约上自动执行，未知契约退回模型/脚本路线。

### 答案契约与证据闸门

程序不猜答案，只校验形状。`task_contracts.current_contract` 从当前文档里找答案形状，来源是两处：被"答案、输出、提交"标记引入的 JSON 示例，或答案章节里的字段与类型行。两份候选冲突时返回 `conflicting_document_contracts`，互不包含时返回 `ambiguous_document_contracts`，都交给模型澄清而不是静默取一个。

`task_answers.shape_error` 校验字段与类型，支持 `string`、`integer`、`number`、`boolean`、`array`、`object`、`null` 及 `list[...]`。类型不合法返回 `contract_type`，缺字段返回 `missing_field`。整数与数字不接受布尔值。

提交前有多道闸门：

- API 题：`TaskContext.data_ready` 为真，且 `data_answer_error` 通过。查询对象、记录条数、子集计数、分类集合都要对得上。
- 修复题：凭证必须在本题最新一次真实检查器输出里出现过，否则以 `proof_without_current_output` 拦下。
- 通用题：没有成功执行证据时不允许提交（`answer_without_execution_evidence`）。
- 重复答案：`rejected_answers` 里出现过的答案哈希不允许再提交。
- 重复程序：`failed_programs` 里的程序指纹不允许再执行。

截止前有一条例外：`task_partial_answer_turns`（默认 1）内，若存在结构完整但未验证的候选，会提交一次以争取部分分，并在日志里明确标记 `deadline_candidate`，不当作已检查的答案。

### 同局方法复用

任务书要求"形成固定 SOP 或 SKILL 实现自进化"。代码用 `TaskSeries` 实现，它记住的是方法，不是答案。它保留认证头、查询参数、记录路径、分页方式这类可复用元数据，以及 `observed`、`executed`、`platform_full` 三级证据。复用只在两种情况下计数：当前执行重新验证了同一方法，或当前成功输出里提取到凭证。任何新认证值、服务绑定、查询对象和记录都必须来自当前题。方法提示减少首次探索，但失效即回退并清除复用标记（`invalidations`）。

## 共用的 LLM 预算

`LlmBudget`（`solution/state.py`）管每日调用。非任务调用每天最多 3 次；任务进行中的调用不占这个额度。只要还有未处理的请求（`pending_since_round` 非空）就不能再发，超时未回则释放。推理类和长上下文类的解读共用这个预算：宝藏解读只在有实质新线索、商店描述变化或平台错误时才发起，单纯价格变化不触发语义求解。

## 日志与诊断

三类任务的事件都先脱敏再加密。自进化类记录匿名题号、类别、模型请求编号、字段契约、实际计划、执行结果、提交与平台结算；凭证、密码和修复 proof 先经 `Redactor` 脱敏。文档与模型输出以内容指纹、分块编号、长度和截断标记的形式保留，便于判断是否缺块或截断。宝藏事件记录来源分段、模型输入输出分块、材料证据、采购、岗位交接、献祭与结果。

```bash
python tools/diagnostics/decode_match_log.py match.log.xz --tasks
python tools/diagnostics/decode_match_log.py match.log.xz --trace --task-id T002 --detail-limit 128
python tools/diagnostics/decode_match_log.py match.log.xz --operations --treasure-stage candidate --detail-limit 12
```

## 已知边界

合成测试只证明内部不变量，不证明平台判分。自然语言含义、隐含推理、LLM 自报置信度仍要靠实战校准。日志有整局字节预算，超限会明确记录截断和丢弃，分析时不能补造缺失内容。完整运行规则见 [运行逻辑](Operating-Logic)，未验证的平台行为见 [平台校准](Platform-Calibration)。
