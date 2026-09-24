# 自主网格智能体 Wiki

本 Wiki 记录竞赛智能体（Autonomous Grid Agent）的设计、实现、运行与调试。仓库源码位于 `solution/`，最终以 Python 3.11 提交，运行时只依赖标准库。

这份首页是导航与总览。每块内容都在独立页面展开。

## 目标与优先级

所有设计以竞赛名次为准，按字典序取优先级：

1. 每个回合都返回合法响应，服务不中断。
2. 基地不先于对手被摧毁。
3. 入夜前把存活角色放到安全的防御位置。
4. 高效完成任务与宝藏目标。
5. 在不过度打击、不浪费动作的前提下最大化击杀分。
6. 根据对手态势动态选择防守、抢分或施压。
7. 在以上约束满足后优化经济收益。

可靠性优先于局部得分。任何新策略都要先证明不破坏前两条。

## 仓库结构

```text
solution/            提交用源码
tests/               合成与脱敏测试
tools/diagnostics/   有界只读诊断工具
tools/build_submission.py  可复现的提交包构建器
submissions/         已生成的平台提交包（按版本归档）
docs/                公开技术文档
```

官方资料与本地笔记不属于公开内容，已在 Git 之外维护。测试只使用合成或脱敏数据。

## 架构总览

一次决策请求沿固定分层向下流动，任何一层失败都回退到安全响应：

```text
HTTP 服务
  -> 请求兼容解析
  -> 不可变回合模型
  -> 跨回合世界状态
  -> 高层战略模式
  -> 昼夜规划器
  -> 多角色联合调度
  -> 动作校验
  -> 协议序列化
```

关键约束：策略层只生成内部动作对象，只有协议层能把它序列化成响应 JSON。这样校验与安全回退集中在一处。

主要模块分工：

| 模块 | 职责 |
| --- | --- |
| `main.py` | 进程生命周期与 HTTP 安全边界 |
| `engine.py` | 状态摄入与规划器调用边界 |
| `models.py` | 防御式请求模型 |
| `protocol.py` / `validation.py` | 响应序列化与 fail-closed 动作校验 |
| `geometry.py` / `grid.py` / `movement.py` | 坐标、站位、地图占用与八向寻路、联合走位 |
| `rules.py` | 集中式参数与策略开关 |
| `defense.py` / `combat.py` | 归一化防御几何、控制者分配与目标评分 |
| `economy.py` / `market.py` / `logistics.py` | 建造、采卖、官方新闻窗口与采购配送 |
| `tasking.py` 及 `task_*` | 任务、LLM 预算、沙箱、答案契约与证据状态机 |
| `treasure.py` | 宝藏线索、提前采购与竞速 |
| `opponent.py` | 对手压力估计与全局模式 |
| `planner.py` | 整局编排与模块降级 |
| `telemetry.py` | 有界脱敏事件编码与完整性校验 |

详细分层与设计规则见 [架构](Architecture)。

## 运行、测试与构建

启动服务（监听 `0.0.0.0:<port>`，接受 `/` 上的 JSON `POST`）：

```bash
bash run.sh 8000
```

系统 `python3` 若不是 3.11+，用 `PYTHON_BIN=/path/to/python3.11 bash run.sh 8000` 指定解释器。

运行测试与 HTTP 冒烟：

```bash
make test
make smoke PORT=8000
```

构建可提交的归档（输出 `submissions/v0/submission-v0.14.tar.gz`）：

```bash
python tools/build_submission.py
```

构建器把 `solution/` 下每个模块放进顶层 `CoreGeek/` 布局，校验文件清单并打印 SHA-256。归档只包含运行时文件，不含文档、测试、诊断和本地资料。命令细节见 [运行与测试](Run-and-Test)。

## 策略概览

### 归一化布局

正面统一朝上，两侧用同一套坐标旋转关系，不按屏幕方向各写一套。三个武器位在 14/15/16，先锋在 15 正后方，后方中间四格永久留空，保证角色通行。完整一级阵型为十六面墙；异常边缘地图保留合法格与独立控制者回退。

### 工人与经济

一名稳定工程工人负责建墙、采石、墙物资采购与夜间支援，固定保留 5 石头，使用后补足。另一名工人在开局直接采矿，建设完成后也转为采矿。采矿默认只在己方半图，并计入返程与出售的实际路径成本。

### 采购与防御时间表

三个武器先全部升到二级，再全部升到三级。基础防御主要用实际到账的任务资金，不预支未完成任务的奖励。

| 截止 | 目标 |
| --- | --- |
| 第二晚 | 三炮二级、必要墙位，基地通常一级 |
| 第五晚 | 基地二级；墙 2/3 至少一面三级 |
| 第六晚 | 墙 1–4 全三级；墙 5/6 与侧 A 二级 |
| 后续 | 保持阵型；破墙先重建再恢复等级 |

### 三类任务

世界任务分三类，推理类和长上下文类由世界新闻被动推送，自进化类由开拓者在任务点主动领取。

- 推理类（官方消息）解析停产、涨价、恢复窗口，只影响规划的采矿选点与囤矿时机，当前成交始终用运行时价格。
- 长上下文类（民间传闻）把线索分段存为可回查来源，地点、材料和时间都要有原文证据才行动。
- 自进化类（任务点）先按区域位置分出 API 题和修复题，再走状态机解题、沙箱执行、证据闸门和同局方法复用。

三类任务共用一位先锋和每日 LLM 预算，但状态机、证据规则和安全门相互独立。详见 [三类任务](Tasks)，策略层取舍见 [策略](Strategy)，尚未证实的平台行为见 [平台校准](Platform-Calibration)。

## 遥测与诊断

智能体向标准错误写有界 `AGLOG3` 记录，采用认证加密，解码密钥随公开仓库发布，因此持有代码即可解密。事件先脱敏再加密，日志设整局字节预算，超限会明确记录截断。

```bash
python tools/diagnostics/decode_match_log.py match.log.xz --summary
python tools/diagnostics/decode_match_log.py match.log.xz --operations --day 3 --role 7
python tools/diagnostics/decode_match_log.py match.log.xz --trace --task-id T002 --detail-limit 128
```

合成回放是回归工具，不是官方模拟器：

```bash
python tools/diagnostics/synthetic_replay.py --side challenger
python tools/diagnostics/synthetic_replay.py --side defender
```

详见 [遥测与诊断](Telemetry-and-Diagnostics)。

## 版本与提交

- `VERSION` 是下一次产物命名的唯一来源，格式 `v<major>.<minor>`。
- 兼容迭代留在 `codex/v<major>` 分支并只递增次版本号；重大策略或架构更新才开新主分支。
- 每次上传前从干净解压校验归档，保留对应 Git 版本与 SHA-256，上传同一个文件，不重新打包。

发布流程见 [版本与提交](Release)。

## Wiki 导航

- [架构](Architecture) — 分层、模块边界与设计规则
- [运行与测试](Run-and-Test) — 启动、测试、构建与 HTTP 接口
- [策略](Strategy) — 全局目标、实验基线与安全门
- [运行逻辑](Operating-Logic) — 工人、任务、防御与宝藏的实际行为
- [三类任务](Tasks) — 推理类、长上下文类与自进化类的实现
- [平台校准](Platform-Calibration) — 证据标签、实战观测与未验证边界
- [实验](Experiments) — 可复现实验模板与队列
- [遥测与诊断](Telemetry-and-Diagnostics) — 日志格式、解码与诊断工具
- [版本与提交](Release) — 版本策略与提交包构建

## 阅读约定

文档只声明已被证据支持的行为。合成测试证明内部不变量，不证明实战分数或胜率。未证实的规则在 [平台校准](Platform-Calibration) 中明确标注，并配一个能区分假设的最小实验，而不是直接写成永久默认值。
