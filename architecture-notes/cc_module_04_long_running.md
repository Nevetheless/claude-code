# Claude Code 深度专题 · 模块四：长期运行（驱动源 × 生命周期 4 层全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「驱动源 × 生命周期跨度」4 层坐标系**（可观测任务对象 → 后台长进程保真 → 主动推进与离线值守 → 墙钟定时与外部事件唤醒），打通从 2 分钟构建到 7×24 云端值守的全部长运行机制，并与 [模块一（中途软引导与熔断）](./cc_module_01_core_capabilities.md)、[模块五（Agent Teams 协作）](./cc_module_05_multi_agent_teams.md) 与 [模块六（`/goal` 与 Dynamic Workflows）](./cc_module_06_extensions_and_workflows.md) 显式联动。  
> **双源边界声明**：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md)）与官方文档（`scheduled-tasks`、`agent-view`、`tools-reference`）；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏客户端源码（涵盖 2 分钟 `auto-background`、`<task-notification>` XML 以及特性门控下的未发布自主守护模式 `KAIROS` / `PROACTIVE`）。

---

## 目录导航

- [导读：长期运行 4 层架构全景图（MECE 全局坐标）](#导读长期运行-4-层架构全景图mece-全局坐标)
- [一、第一层 · 可观测任务对象与持久化 DAG 任务板](#一第一层--可观测任务对象与持久化-dag-任务板)
- [二、第二层 · 后台长进程保真（统一抽象、2m 自动转后台、Monitor 与 Agent View）](#二第二层--后台长进程保真统一抽象2m-自动转后台monitor-与-agent-view)
- [三、第三层 · 主动推进与离线值守边界（Steering、/goal 与未发布 KAIROS 守护模式）](#三第三层--主动推进与离线值守边界steeringgoal-与未发布-kairos-守护模式)
- [四、第四层 · 定时调度与外部唤醒（三级矩阵、Cache-Aware Jitter 与来源溯源）](#四第四层--定时调度与外部唤醒三级矩阵cache-aware-jitter-与来源溯源)
- [五、面试表达框架与深度追问（4 层视角 95 分模板 + 6 道追问）](#五面试表达框架与深度追问4-层视角-95-分模板--6-道追问)

---

## 导读：长期运行 4 层架构全景图（MECE 全局坐标）

把 Coding Agent 从 3 分钟单轮问答推进到数小时构建、通宵自愈乃至 7×24 巡检，不同场景的**驱动源**和**跨度**完全不同，必须按四层精确落位：

| 长期运行层 | 驱动源与生命周期跨度 | 核心工程载体`【官方公开契约/实证】` / `【泄漏源码解析】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **L1 · 可观测任务对象与依赖图层** | 状态驱动 / 跨多轮与多重启 | `~/.claude/tasks/{team}/` 持久化 DAG（`blockedBy`/`blocks`）+ `TaskCreated`/`TaskCompleted` (`exit 2`) 质量门控 | **本篇第一节主讲**；团队共享协作详见 [模块五](./cc_module_05_multi_agent_teams.md) |
| **L2 · 后台长进程保真与观测控制面** | I/O 与事件流驱动 / 分钟至小时级 | `BackgroundTaskSummary`（1,000 字符截断）+ 2m `auto-background` + `<task-notification>` XML + `Monitor` 事件推送 + `/background` & `claude agents` | **本篇第二节主讲** |
| **L3 · 主动推进与 7×24 离线值守层** | 人类插队 / 目标收敛 / 心跳主动监控 | 中途软引导队列（Steering）+ 原生 `/goal` 独立评估器 + `/proactive`（`/loop` 别名）与未发布特性门控 **`KAIROS`**（Tick + 焦点检测 + 每日日志） | **本篇第三节主讲**；`/goal` 实现机制详见 [模块六](./cc_module_06_extensions_and_workflows.md) |
| **L4 · 墙钟定时调度与外部事件唤醒层** | Cron / Webhook / API 驱动 / 小时至跨月 | 三级调度（Cloud / Desktop / Session `/loop`）+ **Cache-Aware Jitter（`*/5` 提前 15s）** + `ScheduleWakeup` + `UserPromptSubmit.source` 6 类溯源 | **本篇第四节主讲** |

---

## 一、第一层 · 可观测任务对象与持久化 DAG 任务板

### 1.1 真实问题：把 20 步任务写在聊天记录里会被压缩洗掉，且容易乱序抢跑

长程改造跨越 20 个步骤或多个协作者时，待办清单若仅存在于对话文本中，一触发压缩就会模糊丢失，且极易发生「数据库迁移还没写完，就抢跑写依赖新表的接口测试」的乱序事故。

**持久化任务系统（Task System）**`【官方公开契约/实证】` 提供落盘状态机（`TaskCreate` / `TaskUpdate` / `TaskGet` / `TaskList`）：
- **DAG 依赖边自动解锁**：任务 B 声明 `blockedBy: [A]` 进入阻塞态；一旦 A 标记为 `completed`，引擎**自动解锁 B**；
- **独立目录与生命周期解耦**：落盘 `~/.claude/tasks/{team-name}/`（与临时运行名册 `~/.claude/teams/` 解耦，支持 `--resume` 恢复与事后审计）；
- **确定性门控防口头糊弄**：挂载 `TaskCreated` / `TaskCompleted` Hook（[d.ts:L19632-L19654](../mods/types/claude-code.d.ts#L19632-L19654)），单测未过返回 `exit code 2` 强制拦停结单并阻止下游错误解锁；`v2.1.335`（[CHANGELOG.md:L1557](../CHANGELOG.md#L1557)）修复 `TaskUpdate` 添加指向不存在任务的依赖时误报成功，`v2.1.353`（[L249](../CHANGELOG.md#L249)）补齐认领阻塞任务显式告警；
- **Unhobbling 协同**：2026 前沿模型默认关闭单会话 Todo/Task 降 Token 税，需要 DAG 看板或 `TaskCompleted` 门控时设 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`。

```json
// .claude/settings.json：单测不通过禁止标 completed，防止错误解锁下游 blockedBy 任务
{
  "hooks": {
    "TaskCompleted": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "npm test -- --silent || { echo '单测未通过，禁止标记 completed' >&2; exit 2; }"
          }
        ]
      }
    ]
  }
}
```

---

## 二、第二层 · 后台长进程保真（统一抽象、2m 自动转后台、`Monitor` 与 Agent View）

### 2.1 真实问题：长构建卡死前台、多开窗口失联、日志输出反撑主窗口

Claude Code 用四层互补机制打通异步后台能力：
1. **`BackgroundTaskSummary` 统一抽象**`【官方公开契约/实证】`：一套元数据统一纳管 `shell`、`subagent`、`monitor` / `MCP task` 与 `workflow`（[d.ts:L1183-L1214](../mods/types/claude-code.d.ts#L1183-L1214)）；`description`/`command` 强制截断于 **1,000 字符**（追加 `... [+N chars]`）防反向撑爆主上下文；`v2.1.277` 移除冗余 `TaskOutput` 工具，统一改用标准 `Read` 翻阅后台输出文件、统一调 `TaskStop` 终止。
2. **2 分钟 `auto-background` + `<task-notification>` XML**`【泄漏源码解析】`：短耗时同步任务在前台执行完毕直接返回；超过 **2 分钟（`120_000ms`）** 自动降级转后台释放交互权，完成后把状态、输出文件路径与用量拼成 `<task-notification>` XML 伪装成用户消息入队，零额外状态机自然唤醒主循环。
3. **`Monitor` 工具（事件流推送）**`【官方公开契约/实证】`：后台挂载日志流、CI 监控或 WebSocket，每产出一行事件立刻推送唤醒模型，替代高耗空转轮询。
4. **全会话后台化（`/background`）与跨会话控制面（`claude agents`）**`【官方公开契约/实证】`：一键将整条会话推入后台续跑，在单一面板查看全部本地/后台会话并支持 Enter 无损 Attach、双击 `Ctrl+C` 无损 Detach。

```mermaid
flowchart LR
    Main["主会话交互流 (不阻塞)"] --> BG{"统一抽象 BackgroundTaskSummary (文本硬截断 1,000 字符)"}
    BG --> S["shell: 超 2m 自动转后台 / 输出落盘供 Read 读取\n(无人值守限 30m-2h, 输出超 5 GB 强杀)"]
    BG --> A["subagent: 超 2m (120_000ms) 自动转后台\n完成后以 task-notification XML 推回主循环"]
    BG --> M["monitor / MCP task: 持续事件流推送 (替代空转轮询)"]
    BG --> W["workflow: 大规模 JS 编排子代理扇出 (详见模块六)"]
    S & A & M & W --> View["观测控制面: /tasks & TaskStop | /background + claude agents (Attach / Detach)"]
```

- **归属生命周期清晰**：前台 Subagent 启动的后台命令随该 Subagent 结束自动回收；主会话或后台 Subagent 启动的后台命令在回复后继续存活直至退出或超限（本地交互无上限；无人值守 `-p`/SDK/CI 默认 30m、上限 2h）。

> [!IMPORTANT]
> **关键边界澄清（`Monitor` vs `/loop`）**  
> 盯持续增长的构建日志、CI 流或 WebSocket 时，优先用 **`Monitor`**（事件驱动、零空转）；不要用固定频率 `/loop` 每分钟重复烧完整上下文轮询。

---

## 三、第三层 · 主动推进与离线值守边界（Steering、`/goal` 与未发布 `KAIROS` 守护模式）

### 3.1 从被动问答到 7×24 主动值守的三级能力演进

对比 OpenAI Codex 将持久离线排队（`ext/queue`）与目标循环（`ext/goal`）做成微内核插件，Claude Code 在这一层呈现为**两项已 GA 能力 + 一项源码曝光的未发布演进路线**：

| 机制 | 状态与来源 | 触发与控制机制 | 解决什么问题 |
| :--- | :--- | :--- | :--- |
| **1. Mid-turn Steering 软引导队列** | 已 GA`【官方公开契约/实证】` | 工具执行间隙输入文字直接入 `SessionAppendDoor: 'queue'`，工具返回即注入纠偏；审批弹窗按 `Tab` 附意见就地改道 | 不打断当前长回合即可中途纠偏（注意它不像 Codex `ext/queue` 那样作为跨重启持久化队列独立存在） |
| **2. 原生 `/goal` 目标循环** | 已 GA（`v2.1.139+`）`【官方公开契约/实证】` | 会话级 `prompt` 型 `Stop` Hook，由独立无工具评估模型仅凭 Transcript 证据裁决收敛，连续空口不调工具即暂停交还人工（详见 [模块六](./cc_module_06_extensions_and_workflows.md)） | 单次下达可验证终态条件，让 Agent 自主多轮推进并防「既当运动员又当裁判」 |
| **3. `KAIROS` 自主守护模式**（注：`/proactive` 已在 `v2.1.105` 作为 `/loop` 别名上线，[CHANGELOG.md:L11202](../CHANGELOG.md#L11202)） | **未发布 / 特性门控**`【泄漏源码解析】` | 源码内部代号 `KAIROS (assistant mode)`（`bridge worker` 标为 `claude_code_assistant`）：内建 **Tick 主动心跳 + 终端焦点检测（防打扰）+ 每日追加日志 `logs/YYYY/MM/YYYY-MM-DD.md` + GitHub Webhook 订阅 + 后台 Daemon Worker + 5 分钟 Cron 刷新 + 夜间 `/dream` 记忆蒸馏** | 揭示 Anthropic 从「交互式编程 CLI」迈向「用户离开电脑后 7×24 主动巡检与维护的全能后台助手」的架构演进方向 |

> [!IMPORTANT]
> **关键边界澄清（已发布能力 vs 未发布特性门控）**  
> 面试中提到 `KAIROS` 时务必主动说明边界：**它属于泄漏源码中重度特性门控（feature-gated）的内部/桌面端演进架构，而非当前公开发布 CLI 的默认开启功能**；现阶段生产环境需要本机关机照跑的 7×24 巡检，应使用下一节已 GA 的 **Cloud Scheduled Tasks**。

---

## 四、第四层 · 定时调度与外部唤醒（三级矩阵、Cache-Aware Jitter 与来源溯源）

### 4.1 真实问题：把传统 OS Cron 直接搬进 Coding Agent 会连踩四颗雷

1. **整点惊群击穿限流**：成千上万任务卡在 `09:00:00` 整点齐射引发峰值雪崩；
2. **「5 分钟定时」刚好撞碎 5 分钟 KV Prompt Cache**：`/loop 5m` 若准点或晚 2 秒唤醒，服务端 5 分钟缓存刚刚过期，每轮巡检退化为 100% 全量 Cache Write，成本暴涨近 **10 倍**；
3. **双窗重复触发与休眠补发风暴（Catch-up Storm）**：双窗口开同一会话重复执行副作用；笔记本合盖 8 小时醒来一口气补发 96 次积压任务打爆配额；
4. **机器唤醒与人类指令混同**：若无触发源标记，安全策略无法对无人值守自动唤醒施加更严权限护栏。

### 4.2 三级调度矩阵、Cache-Aware Jitter 与来源溯源`【官方公开契约/实证】`

| 对比维度 | Cloud Scheduled Tasks（原 Routines） | Desktop Scheduled Tasks | Session-Scoped `/loop` & `Cron*` |
| :--- | :--- | :--- | :--- |
| **运行宿主** | Anthropic 云端托管（本机关机照跑） | 本机 Desktop（跨重启持久化） | 当前会话（`/background` 后脱离终端续跑） |
| **代码访问** | 每次全新拉取远端 Git 仓库 | 直接访问本机工作区 | 直接访问当前会话上下文与工作区 |
| **触发方式** | Cron / 一次性 / **API / GitHub 事件** | Cron / 一次性 | 固定 Cron / 一次性 / **自调节 `ScheduleWakeup`** |
| **粒度与过期** | 最小 1 小时；云端持久 | 表单 1h / 模型创建 1m | 1 分钟粒度；单会话上限 **50 个**；**30 天**过期 |

```mermaid
flowchart TD
    Cron["会话定时任务注册 (上限 50 个 / 30 天过期 / 无滞后补发)"] --> Kind{"按周期类型差异化 Jitter"}
    Kind -->|"常规循环 (10m / 1h / 每天)"| Late["向后延迟错峰防惊群 (最多半周期, 封顶 30m)"]
    Kind -->|"整点 :00 或半点 :30 一次性任务"| Early1["最多提前 90 秒触发"]
    Kind -->|"每 5 分钟循环 (*/5 * * * *)"| CacheHit["Cache-Aware Jitter: 绝不延后!\n反向刻意提前 15 秒 (4m45s) 触发\n精准踩在 5 分钟 KV Prompt Cache 过期前命中热缓存"]
    Late & Early1 & CacheHit --> Gate{"触发前护栏校验"}
    Gate -->|"双窗打开同一会话"| Dedup["仅在最近写入的窗口执行一次 (v2.1.354)"]
    Gate -->|"会话正在生成回复"| Queue["低优先级排队, 等 Turn 空闲间隙再注入, 绝不打断当前回答"]
    Dedup & Queue --> Tag["注入 UserPromptSubmit 并标记 source: loop_wakeup | schedule_wakeup"]
```

四项高含金量工程细节：
1. **Cache-Aware Jitter（`*/5` 反向提前 15 秒）**：常规周期向后错峰打散惊群，唯独 `*/5 * * * *` 反向提前到 **4 分 45 秒**触发——KV Prompt Cache 经济学反向塑造定时器的教科书级设计。
2. **多窗去重 + 无滞后补发**：`v2.1.354`（[CHANGELOG.md:L52](../CHANGELOG.md#L52)）保证双窗仅在最近写入窗口执行一次；休眠错过窗口直接跳过杜绝 Catch-up Storm。
3. **自调节 `/loop`（`ScheduleWakeup`）与真实缓存事故**：不带间隔运行 `/loop <任务>` 时，模型每次检查完动态调 `ScheduleWakeup` 决定 1 分钟～1 小时后醒来，达标调 `stop: true`（裸 `/loop` 读 `.claude/loop.md` 上限 25KB）；`v2.1.248`（[CHANGELOG.md:L8202](../CHANGELOG.md#L8202)）曾修复账号**进入超额使用（usage overage）状态**后执行 `--resume` 时，`ScheduleWakeup` 工具定义变更导致恢复首轮整段缓存失效的真实线上事故。
4. **Prompt 来源溯源（[d.ts:L23770-L23772](../mods/types/claude-code.d.ts#L23770-L23772)）**：`UserPromptSubmitHookInput.source` 严格区分 `user`、`sdk`、`loop_wakeup`、`schedule_wakeup`、`system` 与 `poll_event`，供企业对自动唤醒施加更严格只读或阻断策略。

> [!IMPORTANT]
> **实操防坑边界（停止两种 `/loop` 的差异）**  
> **自调节 `/loop`（未指定间隔）** 按 `Esc` 或空闲 `Ctrl+C` 即可取消挂起唤醒；但**固定间隔 `/loop 5m`** 按 `Esc`/`Ctrl+C` 不会取消，必须明确指令模型取消该循环（内部调 `CronDelete`）。

```text
/loop 5m 检查当前分支 GitHub Actions 状态，失败立即定位日志        # 自动启用 4m45s 保缓存 Jitter
/loop 盯住 PR #418 流水线与 Review 评论，合并后结束循环               # 模型自调节 ScheduleWakeup 间隔
/background                                                         # 整条会话转后台，用 claude agents 跨窗接管
```

---

## 五、面试表达框架与深度追问（4 层视角 95 分模板 + 6 道追问）

### 5.1 必考母题的 95 分四层逐字答题框架

> **面试高频母题：「如何为 Coding Agent 设计覆盖长耗时构建、目标推进和定时巡检的长期运行体系，既不空转烧钱、又不惊群失控？」**

1. **第一层 · 自顶向下亮出「驱动源 × 生命周期 4 层坐标系」**：  
   「长期运行不能简单套一个系统 Cron，而是要按驱动源分成四层：L1 持久化 DAG 任务对象层、L2 后台进程保真与事件流推送层、L3 主动推进与目标收敛层、L4 缓存感知的墙钟/事件定时调度层。」
2. **第二层 · 指出朴素方案的四大坑**：  
   「用固定轮询盯日志白烧上下文；`*/5` 整点触发刚好撞碎 5 分钟 Prompt Cache 导致成本涨近 10 倍；休眠补发风暴打爆配额；双窗并发重跑副作用且不区分人机触发源带来权限隐患。」
3. **第三层 · 逐层落地 CC 工程方案与量化细节**：  
   - **L1–L2 任务与后台**：`~/.claude/tasks/` 持久化 DAG（`blockedBy` 自动解锁）+ `TaskCompleted` (`exit 2`) 质量门控；`BackgroundTaskSummary`（1,000 字符截断，删 `TaskOutput` 回归 `Read`）统一纳管四类后台任务，超 **2 分钟（`120_000ms`）**自动转后台发 `<task-notification>` XML；有输出流一律用 **`Monitor`** 推送，整会话用 `/background` + `claude agents` 无损 Attach/Detach；
   - **L3 主动推进**：人类中途软引导队列 + 原生 `/goal` 独立评估器闭环（并补充源码中面向 7×24 守护演进的 `KAIROS` Tick + 焦点检测 + 每日日志架构）；
   - **L4 缓存感知调度**：Cloud / Desktop / Session 三级选型；常规周期向后错峰，唯独 **`*/5` 反向提前 15 秒（4m45s）**踩热缓存；双窗去重、无滞后补发、空闲低优排队；自调节 `ScheduleWakeup` 动态控频；以 `UserPromptSubmit.source` 区分 6 类来源做分级鉴权。
4. **第四层 · 沉淀可迁移原则**：  
   「**有事件流绝不用轮询、定时器必须感知缓存 TTL、任何无人值守触发必须携带来源标签做最小权限收敛。**」

### 5.2 高频深度追问与参考回答（6 题）

1. **Q1：为什么普通周期任务向后延迟防惊群，唯独 `*/5 * * * *` 反向提前 15 秒？**  
   **A**：5 分钟周期恰好踩在服务端 5 分钟 KV Prompt Cache TTL 边界，准点或延迟哪怕 1 秒都会触发 100% 全量 Cache Write；反向提前到 4m45s 让每次巡检稳稳命中 1/10 单价的 Cache Read，成本直降近一个数量级。
2. **Q2：盯一个 20 分钟的 CI 构建或部署流，什么时候用 `Monitor`，什么时候用 `/loop`？**  
   **A**：凡有持续输出流（`gh run watch`、日志流、WebSocket）一律用 **`Monitor`**（事件驱动、零空转）；仅在外部系统无流式接口需低频拉取时用 `/loop`（且优先用模型自调节的 `ScheduleWakeup`）。
3. **Q3：会话定时任务面对双窗并发、休眠醒来、模型正在回复时如何防故障？**  
   **A**：① 双窗打开同一会话仅在最近写入窗口执行一次（`v2.1.354`）；② 休眠错过的窗口直接跳过无补发风暴；③ 回复生成中低优先级排队，仅等 Turn 空闲间隙注入绝不打断当前回答。
4. **Q4：对比 Claude Code 内置 `/loop` 与 OpenAI Codex 内核刻意不内置 Cron，各自有什么架构取舍？**  
   **A**：Claude Code 走一体化终端/云端产品路线，内置 `/loop` 叠加 Cache-Aware Jitter 与 `ScheduleWakeup`，把个人高频盯梢的体验和缓存省钱做到极致；Codex 走微内核平台路线，为保持 `codex-core` 无常驻时钟耦合、可随时跨机 Rollout 迁移，把墙钟 Cron 交给外部高可用宿主经 `codex exec`/`app-server` 驱动，内核专注做好 `ext/queue` 与 `ext/goal`。
5. **Q5：为什么 `BackgroundTaskSummary` 硬截断 1,000 字符且 `v2.1.277` 移除了 `TaskOutput` 工具？**  
   **A**：1,000 字符截断防止冗长命令行反向撑爆主上下文与 Hook 载荷；移除 `TaskOutput` 统一改用标准 `Read` 读后台落盘文件，既削减多余 Tool Schema 税又复用成熟的分页读取能力。
6. **Q6：如何防止定时或外部事件自动唤醒的 Prompt 借高权限执行破坏操作？**  
   **A**：借助 `UserPromptSubmitHookInput.source`（严格区分 `user` 与 `loop_wakeup`/`schedule_wakeup`/`poll_event`），在权限规则或 Hook 中对非人类交互唤醒的回合施加更严格的只读或阻断策略。
