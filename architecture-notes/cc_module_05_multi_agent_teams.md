# Claude Code 深度专题 · 模块五：多智能体协作（拓扑 × 通信 × 共享 × 安全 4 层全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「协作拓扑 × 控制面通信 × 数据面共享 × 并发安全边界」4 层坐标系**，将 Claude Code 的 Subagent、Fork、Coordinator、对抗式 Verification Agent 与 Agent Teams 全部收进一张全局图谱，并与 [模块二（Subagent 字段级隔离与 Worktree）](./cc_module_02_complex_tasks.md)、[模块四（DAG 任务板）](./cc_module_04_long_running.md) 及 [模块六（Dynamic Workflows）](./cc_module_06_extensions_and_workflows.md) 显式联动。  
> **双源边界声明**：
> - **`【官方公开契约/实证】`**：核验自官方文档（`agent-teams`）、本地仓库契约（[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md) 至 `v2.1.354`）与 Anthropic 官方消融研究；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏客户端源码（涵盖 `Coordinator` 纯协调者模式、`Verification Agent` 对抗式校验、`INTERNAL_WORKER_TOOLS`、`LocalAgentTaskState.pendingMessages`、`resumeAgentBackground` 及 `Continue vs Spawn` 决策原则）。

---

## 目录导航

- [导读：多智能体协作 4 层架构全景图（MECE 全局坐标）](#导读多智能体协作-4-层架构全景图mece-全局坐标)
- [一、第一层 · 协作拓扑谱系（四种形态对照与对抗式 Verification Agent）](#一第一层--协作拓扑谱系四种形态对照与对抗式-verification-agent)
- [二、第二层 · 定向控制面通信（单向 vs 双向信箱、停机复活与 Coordinator 四阶段）](#二第二层--定向控制面通信单向-vs-双向信箱停机复活与-coordinator-四阶段)
- [三、第三、四层 · 数据面共享总线（Agent Teams 双宿主、文件邮箱、DAG 看板与四层安全）](#三第三四层--数据面共享总线agent-teams-双宿主文件邮箱dag-看板与四层安全)
- [四、工程权衡、实证代价、选型决策树与 5 条通用原则](#四工程权衡实证代价选型决策树与-5-条通用原则)
- [五、面试表达框架与深度追问（4 层视角 95 分模板 + 6 道追问）](#五面试表达框架与深度追问4-层视角-95-分模板--6-道追问)

---

## 导读：多智能体协作 4 层架构全景图（MECE 全局坐标）

面试追问 Multi-Agent 架构时，最怕把「能派几个并发子代理」当成全部。真正决定生产可用性的是四个正交层次：

| 协作架构层 | 解决的核心问题 | Claude Code 核心载体与源码模块`【泄漏源码解析】` / `【官方公开契约/实证】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **L1 · 协作拓扑与独立角色分工层** | 按任务密度选对组织形态，打破单模型自我合理化偏见 | 常规 Subagent → Fork → Coordinator（主从扁平）→ Agent Teams（网状平级）+ **对抗式 `Verification Agent`** | **本篇第一节主讲**；Subagent 隔离与 Fork 机制详见 [模块二](./cc_module_02_complex_tasks.md) |
| **L2 · 定向控制面通信层** | 摆脱阻塞式 RPC，实现异步插话、停机唤醒与防递归编排 | 默认单向（2m 转后台 + `<task-notification>`）vs `pendingMessages` 异步信箱 + `resumeAgentBackground` + `INTERNAL_WORKER_TOOLS` | **本篇第二节主讲** |
| **L3 · 多对多数据面与共享总线层** | 零外部依赖支撑平级队友状态同步、任务解锁与质量门控 | `~/.claude/teams/{team}/inboxes/{agent}.json`（5 项可靠性加固）+ `~/.claude/tasks/{team}/` DAG 看板 + `TeammateIdle`/`TaskCompleted` Hook | **本篇第三节主讲**；DAG 任务机制联动 [模块四](./cc_module_04_long_running.md) |
| **L4 · 宿主隔离、安全信任与成本红线** | 防止跨 Agent 信任升级、多进程假冒、并发覆写丢事实与盲目拆分增本 | `in-process` vs `split-pane` 双宿主 + 4 层跨 Agent 信任模型（`origin.isVerified` 签名/精确目录信任）+ `isolation: worktree` + 3–5 人甜点与实证红线 | **本篇第三、四节主讲**；百千级确定性扇出详见 [模块六](./cc_module_06_extensions_and_workflows.md) |

---

## 一、第一层 · 协作拓扑谱系（四种形态对照与对抗式 `Verification Agent`）

### 1.1 四种多智能体协作形态全景对照`【官方公开契约/实证】` + `【泄漏源码解析】`

| 形态 | 拓扑结构 | 主 Agent 角色 | 通信方向与方式 | 缓存与成本特征 | 核心适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 常规 Subagent**（见 [模块二](./cc_module_02_complex_tasks.md)） | 父子星型 | 全能选手（自己干活 + 临时派帮手） | **默认单向**（超 2m 转后台，完成发 `<task-notification>` XML） | 空白上下文，5m 短缓存桶，仅回传精简结论 | 过程重、结论轻的单项探索/日志排查 |
| **2. Fork Subagent**（见 [模块二](./cc_module_02_complex_tasks.md)） | 父子分身 | 全能选手 | 单向返回结果 | `CacheSafeParams` 字节级对齐父前缀，**成本降至 ~10%** | 需继承完整父背景的独立对比/PR 描述（与 Coordinator 互斥） |
| **3. Coordinator 模式**`【泄漏源码解析】` | **主从扁平两层** | **退化为纯协调者**（只派单、亲自合成、不直接改码） | 默认异步并行扇出 + `SendMessage` 续命老 Worker | 最大化并行；严禁 Worker 再派孙节点防递归 | 大规模多模块并行调研 → 合成规格 → 实施 → 独立验证 |
| **4. Agent Teams**`【官方公开契约/实证】` | **Lead + 网状平级** | Team Lead（可与成员并肩统筹，用户可直连任一成员） | **全网状双向 `SendMessage`** + 共享 DAG 任务板自主认领 | 按活跃成员数线性放大（各成员独立完整 CC 实例） | 3–5 人竞争假设排障、跨前后端契约联动、多维互审 |

### 1.2 隐藏核心角色：对抗式校验代理 `Verification Agent`（Adversarial Verification）`【泄漏源码解析】`

单模型或同上下文改完代码后最顽固的缺陷是**确认偏差（Confirmation Bias）**——写代码的 Agent 上下文里塞满了自己的设计假设，自测时倾向挑「能跑通的路径」验证，极易漏掉边界破绽。

泄漏源码中专门在 Coordinator 编排流内设计了利益完全隔离的 **`Verification Agent`**（对抗式验证专员，区别于 [模块二 §2.1](./cc_module_02_complex_tasks.md) 的 5 类常规内置预设）：
- **角色利益隔离**：与写代码的执行 Agent 完全独立上下文，**绝不允许执行 Agent 给自己的工作打分**；
- **对抗性探测（Adversarial Probes）**：系统提示明确指示其以“设法击穿实现”的审慎视角构造边界用例、竞态探针与反例，而不是走过场式重跑作者写的单测；
- **三级硬性结构化判决**：必须冷酷输出 **`VERDICT: PASS`**、**`VERDICT: FAIL`** 或 **`VERDICT: PARTIAL`** 及明确复现证据，作为主协调者决定交付还是打回返工的客观门禁。

```mermaid
flowchart TB
    subgraph Coord["Coordinator 模式 (主从扁平两层, 禁递归)"]
        CLead["纯协调者 (调研 -> 亲自合成规格 -> 派实现 -> 派对抗验证)"]
        W1["Worker 1 (无协调工具)"]
        W2["Worker 2 (无协调工具)"]
        Ver["独立 Verification Agent (对抗探测 -> PASS / FAIL / PARTIAL)"]
        CLead <-->|"异步并行扇出 / SendMessage 续命"| W1 & W2
        CLead <-->|"利益隔离: 绝不续命写码 Worker"| Ver
    end

    subgraph Team["Agent Teams (Team Lead + 网状平级协作)"]
        U["用户 (可直连任意实例)"] --> Lead["Team Lead (主会话)"]
        Lead <--> T1["Teammate A (完整独立 CC 实例)"]
        Lead <--> T2["Teammate B (完整独立 CC 实例)"]
        Lead <--> T3["Teammate C (完整独立 CC 实例)"]
        T1 <-->|"点对点质证 / 契约同步"| T2
        T2 <--> T3
        T1 <--> T3
        Board[("共享 DAG 任务板 ~/.claude/tasks/{team}/")]
        T1 & T2 & T3 & Lead <-->|"状态流转 / blockedBy 自动解锁"| Board
    end
```

---

## 二、第二层 · 定向控制面通信（单向 vs 双向信箱、停机复活与 Coordinator 四阶段）

### 2.1 通信分水岭：为什么「同步 RPC」撑不起多 Agent 协作？`【泄漏源码解析】`

若父 Agent 中途想给正在并发跑的 5 个子 Agent 各自纠偏，阻塞式 RPC 立刻卡死。Claude Code 的通信架构有一道清晰分水岭：
1. **默认形态（未开团队开关）**：Subagent 同步起跑、超 **2 分钟（`120_000ms`）**自动转后台发单向 `<task-notification>` XML，主 Agent 不启用 `SendMessage` 无法中途插话。
2. **消息驱动形态（开启 `agent-teams`）**：每个子实例在全局任务表中持有 `LocalAgentTaskState`，核心字段为 **`pendingMessages: string[]`（异步信箱）**：
   - **运行中非阻塞入队**：若目标处于 `running`，执行 4 行非阻塞 `queuePendingMessage` 往 `pendingMessages` 尾部追加字条立刻返回，目标在工具边界自取注入上下文；
   - **停机自动复活（`resumeAgentBackground`）**：若目标已 `completed` 或停止，`SendMessage` **不报错，而是自动从磁盘 Transcript 恢复完整上下文、拼上新消息原地唤醒继续工作**！

### 2.2 Coordinator 纯协调者模式的五大硬核设计`【泄漏源码解析】`

开启 `CLAUDE_CODE_COORDINATOR_MODE=1` 后进入纯协调者模式（与 Fork Subagent 互斥）：
1. **主 Agent 退化为纯协调者**：系统提示强约束其只做派单、收结果、**亲自合成**与沟通，不再自己扎进代码堆。
2. **「并行是你的超能力」异步扇出**：单条 Assistant 消息并发输出多个派 Worker 调用，将串行 10 分钟压至 ~3 分钟。
3. **四阶段流水线（绝不当「转发传话筒」）**：
   - **Phase 1 调研**：多 Worker 并行查代码定位；
   - **Phase 2 合成（核心灵魂）**：**协调者必须亲自读完所有发现、吃透根因并写出精确实现规格**——提示词严禁偷懒转发 `"based on your findings, implement the fix"`；
   - **Phase 3 实现**：Worker 严格按规格改码；
   - **Phase 4 独立验证**：必派**独立新 Worker / Verification Agent**做对抗性测试验证。
4. **`Continue vs Spawn`（续命老 Worker 还是开新 Worker？）黄金法则**：
   - 上下文高度重叠（刚查完的文件现在要改）→ **`SendMessage` 续命老 Worker**（吃现成上下文与热缓存）；
   - 任务无关或老 Worker 已跑偏 → **新派 Worker** 防旧上下文干扰；
   - **验证/审查任务 → 永远新派 Worker**，绝不让写码 Worker 自审自验！
5. **扁平两层禁递归（`INTERNAL_WORKER_TOOLS` 黑名单）**：物理摘除 Worker 的 `TEAM_CREATE`、`TEAM_DELETE`、`SEND_MESSAGE`、`SYNTHETIC_OUTPUT` 等协调工具（注：`TeamCreate`/`TeamDelete` 系 `v2.1.88` 泄漏快照语境，官方自 `v2.1.178` 起已移除二者并改为单会话隐式团队，见 [CHANGELOG.md:L9765](../CHANGELOG.md#L9765)），锁死「1 协调者 + N 扁平 Worker」，杜绝失控递归树。

> [!IMPORTANT]
> **关键边界澄清（`agent-teams` ≠ `Coordinator`）**  
> 二者是独立开关：`agent-teams` 提供双向信箱与平级队友协作；`Coordinator` 是更激进的「主 Agent 退化为纯调度员、严禁 Worker 互调」的高并发主从编排模式，切勿混为一谈。

---

## 三、第三、四层 · 数据面共享总线（Agent Teams 双宿主、文件邮箱、DAG 看板与四层安全）

面对**竞争假设型复杂排障**（多实例实时互相证伪打破单模型锚定）与**跨前后端联改**，Claude Code 提供交互式 **Agent Teams**`【官方公开契约/实证】`（`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）：

```mermaid
sequenceDiagram
    participant U as "用户"
    participant Lead as "Team Lead (主会话)"
    participant FS as "本地状态层 (config.json / inboxes / tasks)"
    participant Gov as "Auto Mode 分类器 & Hooks"
    participant T1 as "Teammate A (backend)"
    participant T2 as "Teammate B (frontend)"

    U->>Lead: "提出复杂多维任务并要求组建团队"
    Lead->>FS: "初始化 session-<8位ID> 名册与共享 DAG 任务板"
    Lead->>T1: "Agent(name='backend') 启动独立实例 (不继承 Lead 历史)"
    Lead->>T2: "Agent(name='frontend') 启动独立实例"

    par "并行实施与网状自协调"
        T1->>FS: "完成任务 #1 -> 标记 completed (自动解锁下游 #2)"
        T1->>Gov: "SendMessage 同步接口契约变更给 frontend"
        Gov-->>FS: "Auto Mode 审查放行 -> 写后确认落盘 inboxes/frontend.json"
        FS-->>T2: "非阻塞投递 (正在跑的命令顺滑转后台) -> 认领已解锁任务 #2"
    and "用户直连任意成员干预"
        U->>T2: "切换至 frontend 直接补充约束或 Esc 打断"
    end

    T1->>Gov: "停机/结单触发 TeammateIdle & TaskCompleted Hook"
    alt "校验失败 (exit code 2)"
        Gov-->>T1: "阻断停机/结单, 将 stderr 回注继续修复"
    else "校验通过 (exit code 0)"
        T1->>Lead: "发送带终态答复的 Idle 通知"
    end

    Lead->>T1: "结构化协商 Shutdown 请求 (成员可同意或附理由拒绝)"
    Lead->>FS: "正常退出清理 ~/.claude/teams/{team}/, 保留 tasks/ 追溯"
```

### 3.1 拓扑约束与双宿主差异（`in-process` vs `split-pane`）`【官方公开契约/实证】`
- 仅在交互终端生效（`-p`/SDK 退化为普通 Subagent）；**单会话单团队**（自动命名 `session-<前8位>`）、**禁嵌套团队**；指定 `name`（非 `fork` 且无 `isolation`）自动作为 Teammate 启动（重名自动加序号后缀，[d.ts:L746-L751](../mods/types/claude-code.d.ts#L746-L751)）。

| 差异项 | `in-process`（同进程逻辑隔离，默认） | `split-pane`（`tmux`/`iTerm2` 独立 OS 进程） |
| :--- | :--- | :--- |
| **角色正文注入** | **追加（Append）**至默认 System Prompt 末尾 | **替换（Replace）**默认 System Prompt |
| **`mcpServers` / `--allowedTools`** | 沿用主进程 MCP 与全部 CLI 工具规则 | 独立加载角色 MCP；继承 `--tools`/`--disallowedTools` 但**不透传 `--allowedTools`** |
| **跨进程身份校验** | 内存直接担保 `origin.isVerified = true` | 依赖 Lead 密码学签名校验：存活超过 Lead 的分屏队友其发起的请求会被拒（[CHANGELOG.md:L3859](../CHANGELOG.md#L3859)），且 Lead 重启后新写入的消息无法通过旧分屏队友验签（[d.ts:L18261-L18265](../mods/types/claude-code.d.ts#L18261-L18265)） |

### 3.2 零外部依赖本地文件邮箱五项可靠性加固`【官方公开契约/实证】`
采用 `~/.claude/teams/{team-name}/config.json` 与按收件人拆分的 `inboxes/{agent-name}.json`（避免单文件写锁热点），历经真实生产迭代补齐五项容错：
1. **写后确认（Write-Before-Ack）**：收件箱落盘成功才返回发送成功，磁盘满直接报错绝不静默丢信；
2. **读时逐条 Schema 容错隔离**：单条损坏消息剔除，其余合法消息照常投递；
3. **Idle 通知携带终态载荷**（[CHANGELOG.md:L8131](../CHANGELOG.md#L8131)）：防止停机只发空心跳致 Lead 丢结论；
4. **非阻塞插话**（[L4349](../CHANGELOG.md#L4349)）：成员跑耗时命令时收到 `SendMessage`，命令顺滑转后台让消息立即送达；
5. **封堵四类真实分布式竞态**：邮箱加锁致权限重答（[L8026](../CHANGELOG.md#L8026)）、清理后迟到消息重建已删邮箱（[L4313](../CHANGELOG.md#L4313)）、旧关停确认误杀同名重生实例（[L4314](../CHANGELOG.md#L4314)）及主会话误退进程（[L4937](../CHANGELOG.md#L4937)）。

### 3.3 持久化 DAG 看板、确定性门控与四层防跨 Agent 信任升级`【官方公开契约/实证】`
- **DAG 看板与生命周期解耦**：落盘 `~/.claude/tasks/{team-name}/`（Lead 正常退出清理临时运行名册 `teams/` 但保留 `tasks/` 追溯；`v2.1.311` [CHANGELOG.md:L4627](../CHANGELOG.md#L4627) 进一步修复经 `--resume`/`--continue`/崩溃恢复后任务列表为空及 `/branch` 串写原会话任务列表的问题）；叠加 `TeammateIdle`（[d.ts:L19656](../mods/types/claude-code.d.ts#L19656-L19663)）/`TaskCompleted`（[L19632](../mods/types/claude-code.d.ts#L19632-L19642)）/`TaskCreated`（[L19644](../mods/types/claude-code.d.ts#L19644-L19654)）三大 `exit code 2` 硬门控。
- **四层防跨 Agent 信任升级（Multi-Agent Trust Escalation）**：
  1. `SendMessage` 绝不能代答人类权限弹窗；Auto Mode 将其他 Agent 转述授权标为不可信并在投递前审查；
  2. 分屏跨进程校验 Lead 密码学签名 `origin.isVerified`（[d.ts:L18238-L18271](../mods/types/claude-code.d.ts#L18238-L18271)、[CHANGELOG.md:L3859](../CHANGELOG.md#L3859)）；
  3. 权限单调不越权（修复手动模式分屏错进 `auto`，[L4335](../CHANGELOG.md#L4335)）；
  4. 复活历史成员加载 `.claude/agents/` 角色前强制校验**精确目录信任**（父目录不算数），未确认前剥离自定义工具与指令。
- **缓存与优雅关停**：结构化协商 `shutdown`；`in-process` 成员划入独立 **5 分钟 TTL 桶**（修复二轮重发工具声明致全量 Cache Miss [L7848](../CHANGELOG.md#L7848) 及长重试清空记录 [L7915](../CHANGELOG.md#L7915)）。

---

## 四、工程权衡、实证代价、选型决策树与 5 条通用原则

- **实证规模红线**`【官方公开契约/实证】`：**3–5 名成员**为甜点；单 Agent 胜任的任务硬拆角色反而**增本 ~55%**；多 Agent 并发写同一共享文档致 **57 条事实丢至 41 条（72%）**，按文件所有权单写再汇总才恢复 **100%（57/57）**。

```mermaid
flowchart TD
    Start["评估目标编码任务"] --> Q1{"单会话是否存在推理锚定 / 上下文过载 / 明显串行耗时?"}
    Q1 -->|"否 (常规开发)"| Single["单 Agent + Skills (零协调税, 吃满 1h 主缓存)"]
    Q1 -->|"是"| Q2{"是否涉及几十至上百项固定编排且需崩溃可重放?"}
    Q2 -->|"是"| WF["Dynamic Workflows (纯 JS 脚本 + Replay Journal + 5s 错峰)"]
    Q2 -->|"否"| Q3{"成员间是否需要网状直接沟通质证或共享看板?"}
    Q3 -->|"否 (主从汇总结论)"| Sub["常规 Subagent / Fork (需复用父前缀) / Coordinator (高并发分阶段 + Verification Agent)"]
    Q3 -->|"是 (3-5 人竞争假设排障 / 跨层联改)"| Team["Agent Teams (按文件切所有权 + Worktree + TeammateIdle/TaskCompleted Hook)"]
```

**五条可迁移 Multi-Agent 通用原则**：① 上下文隔离按字段粒度切分；② 通信走异步信箱而非阻塞 RPC（含停机从 Transcript 复活）；③ 工具权限分层与扁平禁递归；④ 缓存友好是核心架构能力（Fork 对齐降 90% 成本、短命成员 5m 桶）；⑤ 协调者亲自合成 + 验证永远独立对抗 + 按文件切分写所有权。

---

## 五、面试表达框架与深度追问（4 层视角 95 分模板 + 6 道追问）

### 5.1 必考母题的 95 分四层逐字答题框架

> **面试高频母题：「请系统拆解 Claude Code 的多智能体架构——它如何分层选型、如何通信防竞态、又如何避免越权、确认偏差和并发写冲突？」**

1. **第一层 · 自顶向下亮出「拓扑 × 通信 × 共享 × 安全 4 层坐标系」**：  
   「Claude Code 不是只有一种 Multi-Agent，而是沿四层构建完整协作栈：L1 按密度分四档拓扑（常规 Subagent → Fork → Coordinator → Agent Teams）并引入对抗式 `Verification Agent`；L2 用异步信箱与停机复活替代阻塞 RPC；L3 用零依赖本地文件邮箱 + 持久化 DAG 看板 + 质量门控 Hook 实现网状协作；L4 用双宿主签名、四层防信任升级、Worktree 与实证成本红线兜底。」
2. **第二层 · 指出朴素多 Agent 实现的四大败因**：  
   「粗暴全共享或全清空上下文引发视图污染/孤儿进程；同步 RPC 阻塞无法插话；协调者偷懒当传话筒且写码者自审自验陷确认偏差；多成员并发写同一文件丢失近三成事实。」
3. **第三层 · 展开硬核源码机制与量化证据**：  
   - **拓扑与对抗验证（L1–L2）**：同背景分身用 Fork `CacheSafeParams` + `getSystemPrompt:()=>''` 把成本打到 **~10%**；Coordinator 强约束主 Agent 退化纯协调者走「并行调研 → 亲自合成规格 → 实施 → 独立对抗验证」四阶段（`Verification Agent` 以对抗探测输出 `PASS`/`FAIL`/`PARTIAL`），用 `INTERNAL_WORKER_TOOLS` 扁平禁递归；开启团队模式后基于 `pendingMessages` 非阻塞入队，给已停机成员发信自动走 `resumeAgentBackground` 从 Transcript 复活；
   - **网状共享与安全（L3–L4）**：Agent Teams 按收件人拆 `inboxes/{agent}.json`（写后确认、读时容错、非阻塞插话、封堵 4 类竞态）+ `~/.claude/tasks/` DAG 自动解锁 + `TeammateIdle`/`TaskCompleted` (`exit 2`) 硬门控；安全上落实四层防信任升级（禁消息代答权限、Auto Mode 投递前审查、分屏密码学签名 `origin.isVerified`、复活精确目录信任校验），并严守 3–5 人甜点（防 +55% 过度拆分税与 57→41 覆写丢失）。
4. **第四层 · 沉淀选型口诀**：  
   「单 Agent 优先 → 隔离汇报用 Subagent/Fork → 高并发分阶段用 Coordinator + Verification Agent → 3–5 人网状互审用 Agent Teams → 百千级确定性扇出用 Dynamic Workflows。」

### 5.2 高频深度追问与参考回答（6 题）

1. **Q1：为什么 Coordinator 模式与 `Verification Agent` 都强调「验证必须由独立新实例执行，绝不续命写码 Worker」？**  
   **A**：续命老 Worker 适合“刚查完就改”的高上下文连续性场景以省 Token；但验证必须对抗确认偏差（Confirmation Bias）——写码 Worker 上下文塞满自己的实现假设，自审极易漏测边界漏洞。独立 `Verification Agent` 利益隔离，用对抗性探测冷酷给出 `PASS`/`FAIL`/`PARTIAL` 判决，才能真把漏洞挡在交付前。
2. **Q2：为什么 Agent Teams 用本地 JSON 文件邮箱而不是 Redis/SQLite？跟 OpenAI Codex 的 5 后端留言板有什么取舍差异？**  
   **A**：Claude Code 的按人拆分 JSON 文件邮箱零外部守护进程依赖、天然桥接同进程与 `tmux`/`iTerm2` 跨 OS 进程且明文易排查，代价是无事务语义且仅限单机 3–5 人；Codex 则抽成 `ext/agent-message-board` 五后端（含跨机 HTTP `Remote` 与 `Mcp`）+ 点对点流式抢占排空与停机 `tokio::join!` 防双向死锁，更重云端跨机平台扩展性。
3. **Q3：成员 A 读外部恶意代码遭遇提示词注入，通过 `SendMessage` 诱骗高权限成员 B 跑危险命令怎么防？**  
   **A**：四道联防：① `SendMessage` 不可代答人类权限弹窗；② Auto Mode 将其他 Agent 转述授权视为不可信并前置审查 `SendMessage`；③ 分屏跨进程验证 Lead 密码学签名 `isVerified`；④ 角色最小工具白名单与 OS 沙盒兜底。
4. **Q4：怎么防止成员在测试未过时提前停机或错误解锁下游任务？**  
   **A**：将验收下沉至确定性 Hook——`TaskCompleted` Hook 跑单测/类型检查，失败返回 `exit code 2` 阻断状态流转为 `completed`（保护下游 `blockedBy` 不被误解锁）并把报错喂回修复；`TeammateIdle` Hook 兜底拦截未达标停机。
5. **Q5：给已停止（`completed`）的成员发 `SendMessage` 会发生什么？复活时有什么安全隐患？**  
   **A**：自动触发 `resumeAgentBackground` 从磁盘 Transcript 恢复完整上下文拼上新消息原地续跑；安全上，复活加载 `.claude/agents/` 角色前强制校验**精确目录信任**（父目录不算数），未确认前剥离全部自定义工具与指令，防恶意仓库借复活提权。
6. **Q6：如何防范多成员并发修改代码或汇总文档时出现覆写丢事实？**  
   **A**：① 任务拆解严格按文件/模块切分写所有权，汇总文档坚持“每人独立写单页、最后统一归并”（避免官方实测的 57→41 覆写丢失）；② 同仓并行改码采用 `isolation: worktree` 物理隔离 Git 工作树。
