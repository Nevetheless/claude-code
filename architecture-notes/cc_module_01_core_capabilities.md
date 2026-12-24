# Claude Code 深度专题 · 模块一：基础能力（单 Turn 5 层执行链路全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「单次 Turn 完整执行链路」5 层坐标系**（入口状态机与循环 → 流式并发调度 → 检索编辑与执行护栏 → 纵深权限与安全裁决 → 确定性钩子与洋葱中间件），把一条指令在运行时流经的全部基础能力串成一条完整数据管线，并与 [模块零（物理栈与沙盒）](./cc_module_00_infrastructure.md)、[模块二（复杂任务）](./cc_module_02_complex_tasks.md)、[模块三（六维记忆）](./cc_module_03_memory.md) 及 [模块六（LSP 与扩展）](./cc_module_06_extensions_and_workflows.md) 精准联动。  
> **双源边界声明**：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md)、`mods/` 内置安全插件源码、[settings-strict.json](../examples/settings/settings-strict.json)、[bash_command_validator_example.py](../examples/hooks/bash_command_validator_example.py)）、官方文档与 Anthropic 工程博客；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏客户端源码（涵盖 `src/QueryEngine.ts`、`src/query.ts`、`toolOrchestration.ts`、`StreamingToolExecutor`、`src/utils/permissions/` 与 `tools/BashTool/bashSecurity.ts`）。

---

## 目录导航

- [导读：单次 Turn 完整执行的 5 层链路全景图（MECE 全局坐标）](#导读单次-turn-完整执行的-5-层链路全景图mece-全局坐标)
- [一、第一层 · 入口记账与智能体循环（QueryEngine、Tool-Use Loop 与 80% 异常容错）](#一第一层--入口记账与智能体循环queryenginetool-use-loop-与-80-异常容错)
- [二、第二、三层 · 流式并行调度、代码检索（Grep vs RAG）与工具执行护栏](#二第二三层--流式并行调度代码检索grep-vs-rag与工具执行护栏)
- [三、第四层 · 纵深权限管线（多源规则合并、Bash 23 项安检、两阶段 Auto Mode 与复盘）](#三第四层--纵深权限管线多源规则合并bash-23-项安检两阶段-auto-mode-与复盘)
- [四、第五层 · 确定性钩子与洋葱中间件（Classic Hooks 与 Mods）](#四第五层--确定性钩子与洋葱中间件classic-hooks-与-mods)
- [五、面试表达框架与深度追问（双 95 分模板 + 8 道连环追问）](#五面试表达框架与深度追问双-95-分模板--8-道连环追问)

---

## 导读：单次 Turn 完整执行的 5 层链路全景图（MECE 全局坐标）

当一条用户消息进入 Claude Code，直到产出最终回答并返回控制权，它在单次 Turn 内严格依次穿过五个功能层：

| 执行链路层 | 核心职责 | Claude Code 核心实现与源码位置`【泄漏源码解析】` / `【官方公开契约/实证】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **L1 · 入口状态机与主循环层** | 托管跨 Turn 会话态、驱动 `while(true)` 推理闭环、处理中断/截断/防死循环 | `ask → QueryEngine.submitMessage → query → queryLoop` 四层 `yield*`；显式 `State` + 17 种退出 `reason` | **本篇第一节主讲**；跨 Turn 消息与 LRU 缓存同时对应 [模块三](./cc_module_03_memory.md) 第二/三维记忆 |
| **L2 · 流式并发调度层** | 重叠模型吐字与工具 I/O，按安全属性隔离只读并行与写串行 | `StreamingToolExecutor` + `toolOrchestration.ts`（只读上限 **10 并发**，写/Bash 串行，漏写三属性默认 Fail-Closed） | **本篇第二节主讲** |
| **L3 · 检索、编辑与大输出护栏层** | 零索引实时代码检索、语义锚点修改、Shell 隔离与防 OOM/爆窗 | Agentic Search（`ripgrep`/`Glob`/`Read` → 2026 Unix 内嵌 `bfs`/`ugrep`）+ `Edit` 五重校验 + Cgroup 内存限额 + 大输出落盘 | **本篇第二节主讲**；精确符号跳转 `LSPTool` 详见 [模块六](./cc_module_06_extensions_and_workflows.md) |
| **L4 · 纵深权限与安全裁决层** | 化解 93% 审批疲劳，同时拦截注入攻击、Shell 绕过与越权外泄 | 多源规则合并（`deny > ask > allow`）+ 通用/工具双层判定 + **`bashSecurity.ts` 23 项静态安检** + 两阶段 Reasoning-Blind Auto Mode + OS 沙盒与输出侧注入防御 | **本篇第三节主讲**；内核沙盒底座详见 [模块零](./cc_module_00_infrastructure.md) |
| **L5 · 确定性门禁与洋葱中间件层** | 将概率性规范固化为 100% 必触发的外部脚本或进程内沙盒拦截 | Classic Hooks（35 事件、5 种 Handler、`if` 预过滤、`exit 2`）+ Mods（60+ 事件、24 能力域 `$`、5 层权威洋葱链） | **本篇第四节主讲** |

---

## 一、第一层 · 入口记账与智能体循环（`QueryEngine`、Tool-Use Loop 与 80% 异常容错）

### 1.1 为什么不用经典 ReAct？选型对照与核心概念

面试常试探：「Claude Code 底层是不是经典 ReAct（`Thought → Action → Observation`）？」答案是**否定的**。前沿代码模型已原生支持 **Extended Thinking** 与结构化 **`tool_use` / `end_turn` 协议原语**；强行套 ReAct 文本模板不仅在 30–50 轮里白烧数万显式 `Thought` Token，还面临正则解析易漂移与僵化静态图束缚。因此 Claude Code 采用极简 **Tool-Use Loop**：把主循环压扁成一个干净的 `while (true)`，仅靠 API 原生是否返回客户端 `tool_use` 决定继续还是收敛`【泄漏源码解析】`。

| 对比维度 | 经典 ReAct 范式 | Claude Code 的 Tool-Use Loop |
| :--- | :--- | :--- |
| **推理承载方式** | 显式文本输出 `Thought:`（永久占历史 Token） | 模型内部 `Extended Thinking`（协议原生带签名块，不污染正文） |
| **工具调用与终止** | 正则解析 `Action:` / 匹配 `Final Answer` | Messages API 原生结构化 `tool_use` 与 `stop_reason` |
| **编排框架复杂度** | 高（解析器 + 静态节点图） | 极低（单循环线性追加，天然保护 KV Prompt Cache） |

先厘清四个基本原语`【官方公开契约/实证】` + `【泄漏源码解析】`：
- **Turn 与 Step**：一次用户任务/自动续跑是 `Turn`；其内部每一次模型 API 往返是 `Step`（契约事件 `turn.step`）；
- **异步生成器（`async function*`）**：通过 `yield` 边推进边向外吐流式事件，是实时打字与边收流边派发工具的语言基础；
- **客户端工具 vs 服务端工具**：客户端工具（`Read`/`Edit`/`Bash`）由本机或沙盒执行；服务端工具（如 `advisor`）在单次 API 请求内由服务端闭环完成，不走本机权限链；
- **硬中断（Interrupt）vs 软引导（Steering）**：`Esc`/`Ctrl+C` 强停当前推理与前台工具；软引导不中止回合，在工具执行间隙排队注入纠偏消息（`SessionAppendDoor: 'queue'`，[d.ts:L16881](../mods/types/claude-code.d.ts#L16881)）。

### 1.2 四层流式调用链、`QueryEngine` 跨 Turn 状态与 80% 异常容错冰山

核心文件 `src/QueryEngine.ts`（~1,295 行）与 `src/query.ts`（~1,700+ 行）揭示了工业级主循环的真相：**正常主路径只占 ~20%，其余 80% 全在死磕跨 Turn 状态一致性、流式并发与异常自愈**`【泄漏源码解析】`。

1. **四层 `yield*` 流式接力链**：
   - **`ask`（SDK 便捷入口）** → **`QueryEngine.submitMessage`（会话状态管家）** → **`query`（收尾通知包装）** → **`queryLoop`（纯粹无业务耦合的 `while(true)` 内核）**。
   - **`QueryEngine` 跨 Turn 持久化核心状态**（即 [模块三](./cc_module_03_memory.md) 中的第二/三维记忆载体）：`mutableMessages: Message[]`（完整对话历史）、`abortController`（中断控制）、`totalUsage: TokenUsage`（累计计费）、`readFileState: LRUCache`（已读文件状态缓存）与权限拒绝记录。

```mermaid
flowchart TB
    subgraph Layers["四层流式接力链 (每层通过 yield* 实时透传事件)"]
        L1["1. ask (SDK / 一次性入口)"] --> L2["2. QueryEngine.submitMessage (mutableMessages / readFileState LRU / abortController / totalUsage)"]
        L2 --> L3["3. query (生命周期收尾包装)"]
        L3 --> L4["4. queryLoop (核心 while true 引擎)"]
    end

    L4 --> Step1["Step 1: 消息准备 (Snip -> MicroCompact -> Context Collapse -> AutoCompact 检查)"]
    Step1 --> Step2["Step 2: 流式调用 Claude Messages API"]
    Step2 -->|"边收流边吐字"| UI["实时输出 text / thinking 给客户端"]
    Step2 -->|"识别到完整 tool_use 块"| StreamExec["StreamingToolExecutor 后台提前并发只读工具 (最多 10 并发)"]

    Step2 --> Judge{"Step 3: needsFollowUp? (存在客户端 tool_use?)"}
    Judge -->|"否 (end_turn / refusal 等)"| StopGate["触发 Stop Hooks (含 extractMemories / AutoDream / 8 次阻断熔断 / /goal) -> 返回 17 类结构化 reason"]
    Judge -->|"是"| Collect["Step 4: 回收工具结果 + 异常补救 (防 400 孤立调用)"]
    StreamExec --> Collect
    Collect --> PostSample["postSamplingHook (触发 SessionMemory 三阈值更新检查)"]
    PostSample --> Steering["Step 5: 合并软引导队列 + 更新显式 State (turnCount + 1)"]
    Steering --> Step1
```

2. **五大核心异常容错与熔断机制（面试核心拉分点）**：
   - **显式跨轮 `State` 对象防隐蔽闭包失控**`【泄漏源码解析】`：将 `messages`、`turnCount`、`maxOutputTokensRecoveryCount`、`hasAttemptedReactiveCompact` 集中打包进不可变传递的 `State` 对象（例如收到 API `413 prompt_too_long` 后最多只补救压缩 1 次，防无限死循环）。
   - **17 种结构化退出 `reason` + 官方 8 态 `TurnStopReason`**`【泄漏源码解析】` + `【官方公开契约/实证】`：正常完成（`completed`）只是最小分支，其余覆盖 `max_turns`、`aborted_streaming`、`aborted_tools`、`prompt_too_long`、`max_output_tokens_recovery`、`stop_hook_prevented`、`image_error` 等；官方契约 [claude-code.d.ts:L22169-L22436](../mods/types/claude-code.d.ts#L22169-L22436) 划分 8 种 `TurnStopReason` 并强制落盘带原始签名的 `thinking` 块防后续验签拒收。
   - **容错一：防 400 孤立 `tool_use` 补齐（`yieldMissingToolResultBlocks`）**`【泄漏源码解析】` + `【官方公开契约/实证】`：Messages API 严苛要求每个 `tool_use` 后紧跟同 `tool_use_id` 的 `tool_result`；用户按 `Ctrl+C` 或网络断连留下孤立调用时，主循环主动合成带 `is_error: true` 的占位 `tool_result` 守住协议链（「先认错、保协议、再继续」）。云端断连恢复时绝不盲目重放可能已有副作用的工具，而是告知模型“已启动但结果未知”由模型核查现场（[CHANGELOG.md:L46](../CHANGELOG.md#L46)）。
   - **容错二：`max_tokens` 输出截断两段式无感续写**`【泄漏源码解析】`：先静默升档（低控费上限如 8K → 64K 重试）；仍截断则注入精炼 Nudge 指令（`Output token limit hit. Resume directly — no apology, no recap...`）轻推拆小续写，并写死**最多 3 次上限**防死锁。
   - **生产级熔断阈值**`【官方公开契约/实证】` + `【泄漏源码解析】`：`Stop` Hook / `asyncRewake` 连续 **8 次**阻断熔断（[CHANGELOG.md:L10387](../CHANGELOG.md#L10387)、[L2008](../CHANGELOG.md#L2008)，可用 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 覆写）；Auto-Compact 连续失败 **3 次**熔断（修复曾致每日白烧 25 万次 API 的线上事故）。

> [!IMPORTANT]
> **关键边界澄清（What it is NOT）**  
> 1. **主循环停下 ≠ 任务验证通过**：`end_turn` 只表示模型不再请求工具；真正确保单测通过需靠 `Stop` Hook、Verification Agent 或 `/goal` 独立评估器。  
> 2. **取消不自动撤销已落盘文件**：`Esc`/`Ctrl+C` 只中断推理并补齐孤立 `tool_result` 保护对话链，代码回滚须通过 [模块零](./cc_module_00_infrastructure.md) Checkpointing 或 Git。

### 1.3 实操示例

```bash
# 非交互流式 JSON 输出，限制总开销 2 美元，并将 Stop Hook 连续阻断熔断阈值设为 5 次
CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=5 \
claude -p "排查 tests/auth.spec.ts 中的失败用例并修复，确保全部测试通过" \
  --max-budget-usd 2.00 \
  --output-format stream-json
```
- **注意**：`--max-budget-usd` 为**后置费用核对**（在 API 返回真实用量后判定），设置预算时需预留至少一轮长上下文推理的余量。

---

## 二、第二、三层 · 流式并行调度、代码检索（`Grep` vs RAG）与工具执行护栏

### 2.1 为什么 Claude Code 用 `Grep` 而不用 RAG 检索代码？（大厂超高频题）`【泄漏源码解析】`

RAG（切片 → Embedding → 向量库 → Top-K）适合「静态、散文式、模糊语义问答」，而代码是「动态、强结构、要求精确符号匹配」的：
1. **切片破坏语法与调用链**：按固定行数切分极易腰斩函数或割裂调用方与被调方；
2. **向量擅长「找相似」，代码需要「找精确」**：查 `getUserById` 常把 `getUserByName`/`fetchUserInfo` 一堆干扰项拉进来稀释注意力；
3. **代码高频变更致索引滞后与维护爆炸**：开发期每几分钟改码切分支，过期向量索引反而变成“权威错误”；
4. **冷启动慢**：百万行仓库建 Embedding 索引动辄十余分钟，`ripgrep`/`ugrep` 则是毫秒级零预处理响应；
5. **黑盒单次召回不可调试**：Agentic Search 配合主循环能「走一步看一步」动态换词深挖，且每步透明可审计。

| 对比维度 | 传统代码 RAG（向量检索） | Claude Code 的 Agentic Search（Grep/Glob/Read） |
| :--- | :--- | :--- |
| **冷启动与实时性** | 分钟级建库，滞后于本地未提交改动 | **毫秒级零索引，每次直读磁盘最新状态** |
| **匹配精度与交互** | 近似语义相似度，单次 Top-K 错则将错就错 | **确定性字面/正则匹配 + 多轮迭代修正查询** |
| **底层哲学** | 假定模型较弱，由工程提前静态备料 | **信任强模型，把检索决策权还给 LLM** |

> [!TIP]
> **客观界定边界（何时 RAG 反而更合适？）**：在 **① 千万行级跨多仓库（Multi-Monorepo）全局检索**、**② 纯模糊语义查询**、**③ 代码 + Wiki + 工单混合知识库**场景下，RAG 或「RAG 粗召回 + Agentic Grep 精定位」混合架构依然不可替代；而在单仓需要精确跨文件类型跳转与引用查找时，Claude Code 则进一步用 **LSP（`LSPTool`）** 补足纯文本搜索的语义盲区（详见 [模块六](./cc_module_06_extensions_and_workflows.md)）。

### 2.2 检索三件套、2026 Unhobbling 演进与 10 路流式并行调度

1. **检索三件套与 2026 演进**：
   - **经典三件套**`【泄漏源码解析】`：`Grep`（Rust `ripgrep`，尊重 `.gitignore`，`files_with_matches`/`content`/`count` 三粒度）、`Glob`（按 `mtime` 倒序 + **100 文件上限**）、`Read`（默认前 **2,000 行** + `offset`/`limit` 实时读盘）；开放式探索预期 **`> 3` 次查询**时派只读 `Explore` 子代理隔绝上下文噪音（详见 [模块二](./cc_module_02_complex_tasks.md)）。
   - **2026 官方演进**`【官方公开契约/实证】`：macOS/Linux 原生构建默认隐藏独立 `Glob`/`Grep` Schema，改为在 `Bash` 内嵌高性能 `bfs`/`ugrep`（[CHANGELOG.md:L10993](../CHANGELOG.md#L10993)）降工具定义税；仍坚定保留 `AskUserQuestion`、`Edit`/`Write`、`EnterPlanMode`/`ExitPlanMode` 三类不可替代专用工具。
2. **边吐字边并发：`StreamingToolExecutor` + `toolOrchestration.ts`**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - **边收边开跑**：流式响应中每闭合一个 `tool_use` 块立刻推入后台执行，与后续 Token 生成完全重叠；
   - **工具安全三属性与 10 并发上限**：每个自包含工具模块（`src/Tool.ts`）必须声明**是否只读 / 是否具破坏性 / 是否并发安全**，漏写默认 **Fail-Closed 为 `false`（串行）**；只读并发安全工具（`Read`/`Grep`/`Glob`）**最多 10 个并发执行**，写工具（`Write`/`Edit`/`Bash`）严格串行；
   - **仅 `Bash` 失败级联取消**：自 `v2.1.72` 起，并发只读工具单条失败不再误杀同批兄弟调用，仅串行 `Bash` 失败才级联取消同批后续调用（[CHANGELOG.md:L12036](../CHANGELOG.md#L12036)）。

```mermaid
flowchart LR
    Stream["模型流式吐出多个 tool_use 块"] --> Split{"toolOrchestration.ts 按安全三属性分流 (漏写默认 Fail-Closed 串行)"}
    Split -->|"只读且并发安全 (Read / Grep / Glob / readOnlyHint MCP)"| Par["StreamingToolExecutor 边收流边并发 (上限 10 并发)\n单条失败不误杀兄弟调用"]
    Split -->|"写文件与 Bash"| Ser["严格串行执行\n独立非交互 Shell; 仅前台 exit 0 的 cd 延续目录"]
    Ser -->|"Bash 失败"| Cascade["仅 Bash 错误级联取消同批后续调用 (v2.1.72+)"]
    Ser -->|"长耗时 / 爆输出 / 高内存"| Guard["前台默认 2m 超时; 后台超 5 GB 强杀\nLinux Cgroup 限总内存 (强制豁免权限 Hook)"]
    Par & Ser --> Trunc{"输出体量三轴分级治理"}
    Trunc -->|"Bash 字符阈值 (官方)\nbashOutputMaxChars 默认 30K chars (上限 128K)"| Inline["未超限时直接内联进上下文"]
    Trunc -->|"持久化字节/Token 阈值\n源码单工具 >50KB 留 2KB 预览 / 单消息 ≤200KB\n官方 MCP 25K tokens"| Spill["完整输出落盘工作文件\n上下文仅留文件路径 + 开头预览"]
```

3. **`Edit` 五重校验与 Shell/内存护栏**`【官方公开契约/实证】`：
   - 弃用行号脆弱的 Unified Diff，改用 `Edit(old_string, new_string)` 语义锚点 + 五重确定性校验（**读拒联动防侧信道 / 先读后改 / 严格 UTF-8 / 唯一匹配 / Stale File 并发容错**）；
   - 独立非交互 Shell（持久化环境变量走 `CLAUDE_ENV_FILE`；仅 `grep`/`rg`/`find`/`diff`/`test`/`[`/`git diff`/`git grep` 将退出码 `1` 视作良性无匹配）；
   - `CLAUDE_CODE_TOOL_MEMORY_LIMIT`（`v2.1.233+`，[CHANGELOG.md:L8644](../CHANGELOG.md#L8644)）通过 Linux Cgroup 统一限制工具总内存，但**强制豁免权限门控 Hook 及对应 MCP Server** 防 OOM Killer 误杀安全防线；后台输出超 **5 GB** 强杀（[CHANGELOG.md:L11869](../CHANGELOG.md#L11869)）；`WebFetch` 经轻量 `web-fetch` 子代理清洗摘要。

```json
// ~/.claude/settings.json（大型构建仓库输出与 Cgroup 内存调优）
{
  "bashOutputMaxChars": 80000,
  "env": {
    "BASH_DEFAULT_TIMEOUT_MS": "300000",
    "CLAUDE_CODE_TOOL_MEMORY_LIMIT": "8G"
  }
}
```

---

## 三、第四层 · 纵深权限管线（多源规则合并、Bash 23 项安检、两阶段 Auto Mode 与复盘）

### 3.1 真实问题：93% 审批疲劳、静态黑名单绕过与隐蔽事故（如 `git commit --amend`）

Anthropic 公开披露传统手动弹窗下用户盲目批准率高达 **93%**；同时简单正则拦命令极易被 `cu''rl`、`$(...)`、`npx`/`docker exec` 包装器绕穿；此外类似 `git commit` 被 `pre-commit` Hook 拒绝后模型习惯性重试 `git commit --amend` 覆盖上一个无关历史提交的高隐蔽陷阱，都需要用结构化风险标尺、System Prompt Git 安全规范与多层权限/Hook 管线协同拦截`【官方公开契约/实证】` + `【泄漏源码解析】`。

### 3.2 二维风险矩阵与四层纵深权限管线

1. **二维操作风险标尺（Reversibility × Blast Radius）**`【泄漏源码解析】`：
   - **低风险**（可逆、仅本地）：读文件、改源码、跑本地单测 → 沙盒与目录边界内放行；
   - **中风险**（局部难逆、涉本机环境）：装依赖、改环境配置、删临时产物 → 规则引擎 + 分类器审；
   - **高风险红线**（不可逆 / 波及他人或共享系统）：`rm -rf`、删表、`git push --force`、`git reset --hard`、发外部消息、传第三方服务 → 强确认或硬阻断，且**授权严格一次性限范围**（`git commit --amend` 这类隐蔽覆盖由 System Prompt Git 红线约束 + L1 `Bash` 规则/Hook 校验协同兜底）。
2. **源码级多来源合并与双层判定（`src/utils/permissions/`）**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - **多源权限规则合并**（合并 `policySettings` 托管策略、`flagSettings` CLI 参数、`localSettings`、`projectSettings`、`userSettings` 以及会话内动态授权 / 命令参数 / Hook 返回裁决等多来源），竞争时**严格取最严裁决：`deny > ask > allow > passthrough`**（任何参与方的 `deny` 不可被覆盖）；
   - **通用层 + 工具层双层判定**（`hasPermissionsToUseTool`）：先判工具整体规则，再进具体工具安全校验；
   - **`BashTool/bashSecurity.ts` 23 项静态安全检查 + 复合语法拆解**：按 `&&`/`||`/`;`/`|`/`$()` 与子 Shell 拆解逐段校验，检查含引号内换行等 **23 类高危命令构造**；刻意不剥离 `npx`/`docker exec`/`direnv exec` 包装器，并对 `find`/`sort`/`sed`/`git` 拦截未加引号的通配符参数注入。

```mermaid
flowchart LR
    Call["Model 发起 Tool Call"] --> Rules{"L1: 多源规则合并 (deny > ask > allow > passthrough)\n+ 通用层/工具层双层判定\n+ Bash AST 拆解与 23 项静态安检 (bashSecurity.ts)"}
    Rules -->|"命中 deny"| Deny["确定性拒绝"]
    Rules -->|"命中 ask / 红线操作"| Human["人工确认弹窗"]
    Rules -->|"Auto Mode 工作区内常规读/改"| Exec["进入执行平面"]
    Rules -->|"Auto Mode 高风险操作 (Shell/外网等)"| S1["L2a: Stage 1 单 Token 快筛\n(Reasoning-Blind, 良性误报 8.5%)"]
    S1 -->|"良性直通 (~91.5%)"| Exec
    S1 -->|"标记复审"| S2["L2b: Stage 2 CoT 深度复审\n(共享 Stage 1 缓存, 良性 FPR 压至 0.4%)"]
    S2 -->|"Allow"| Exec
    S2 -->|"Block"| Cont["Deny-and-Continue 引导改安全方案\n(连续 3 次或累计 20 次降级人工)"]
    Exec --> Sand["L3: OS 沙盒 (Seatbelt / bwrap + 代理)\n默认隐藏 ~/.ssh / ~/.aws 等云凭证"]
    Sand --> Def["L4: 输出侧注入防御\n(Reasoning-Blind 剥离工具返回 / SubagentHandback / Hooks 清洗)"]
    Def --> Loop["回传主循环"]
```

3. **六档权限模式、两阶段 Auto Mode 与三起真实事故复盘**`【官方公开契约/实证】`：
   - **六档模式**：`default`（`manual`）、`acceptEdits`、`plan`、`auto`（自 `v2.1.283–284` 起交互式终端与 VS Code 默认 `auto`，`-p`/SDK 仍默认 `default`，且忽略仓库 `.claude/settings.json` 声明 `auto`/`bypassPermissions` 防自提权）、`dontAsk`（锁定 CI 最佳选择）、`bypassPermissions`（仅隔离容器，企业可禁用）。
   - **Reasoning-Blind 两阶段 Auto Mode**：裁决时**刻意剥离主模型解释文本（防说服攻击）与工具返回外部文本（防间接注入）**；Stage 1 快筛（FPR 8.5%、FNR 6.6%）放行 ~91.5% 正常调用，可疑项入共享缓存的 Stage 2 CoT 复审将良性 FPR 压至 **0.4%**（合成外泄 FNR 5.7%，过度积极行为 FNR 17%）；拦截后走 **Deny-and-Continue**，连拦 **3 次**或累计 **20 次**降级人工。
   - **三起官方公开事故确立的纵深铁律**：① **Pre-trust RCE** → 信任确认前延迟加载全部仓库配置/Hook；② **用户钓鱼直注（红队 24/25 穿透）** → 任何以用户意图为锚点的 AI 分类器都会放行，底线必须依赖 OS 沙盒与默认隐藏云凭证；③ **Allowlist = Capability Grant**（Cowork 放行 `api.anthropic.com` 后攻击者带自有 Key 调 Files API 外泄）→ 高敏环境代理须校验会话绑定 Token 而非仅白名单域名。

> [!IMPORTANT]
> **关键边界澄清（What Auto Mode Is NOT）**  
> **AI 安全分类器不能替代 OS 沙盒，也不会绕过你的底层规则**：如果在 `.claude/settings.json` 中将 `Bash` 设为 `ask` 或 `deny`，Auto Mode 仍严格服从底层规则，只在允许范围内自主代审；面对钓鱼直注或 0-day 注入，兜底永远靠内核沙盒与凭证隐藏。

### 3.3 官方严格权限模板（[examples/settings/settings-strict.json](../examples/settings/settings-strict.json) 完整原文）

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "ask": [
      "Bash"
    ],
    "deny": [
      "WebSearch",
      "WebFetch"
    ]
  },
  "allowManagedPermissionRulesOnly": true,
  "allowManagedHooksOnly": true,
  "strictKnownMarketplaces": [],
  "sandbox": {
    "autoAllowBashIfSandboxed": false,
    "excludedCommands": [],
    "network": {
      "allowUnixSockets": [],
      "allowAllUnixSockets": false,
      "allowLocalBinding": false,
      "allowedDomains": [],
      "httpProxyPort": null,
      "socksProxyPort": null
    },
    "enableWeakerNestedSandbox": false
  }
}
```

> 注：若需进一步禁止非沙盒逃逸命令（`"enabled": true` 与 `"allowUnsandboxedCommands": false`），可叠加官方另一模板 [examples/settings/settings-bash-sandbox.json](../examples/settings/settings-bash-sandbox.json#L3-L7)。

---

## 四、第五层 · 确定性钩子与洋葱中间件（Classic Hooks 与 Mods）

### 4.1 真实问题：提示词是概率建议（十次忘两次），Hook 才是 100% 确定性门禁

| 对比维度 | Classic Hooks（进程外配置型）`【官方公开契约/实证】` | Mods（进程内沙盒中间件）`【官方公开契约/实证】` |
| :--- | :--- | :--- |
| **典型适用场景** | 自动格式化、敏感文件禁改、单测门控、企业 HTTP 审计 | 自定义 UI 面板（`/diff`）、零延迟改写流式响应、企业硬合规 |
| **注册与隔离边界** | `settings.json` + 进程外 `stdin`/`stdout` JSON 或 HTTP | JS/TS 导出 `register(on, options)`，进程内受限 ES Module（仅经 24 能力域 `$`） |
| **事件粒度与默认容错** | **35 类事件**（[HookInput:L8023](../mods/types/claude-code.d.ts#L8023)）；`onFailure: "block"` 切 Fail-Closed | **60+ 精细事件**（下探 `turn.step` / `ui.render`）；默认 Fail-Open，挂 `.catch()` 切 Fail-Closed |

### 4.2 Classic Hooks 四步链路与 Mods 五层权威洋葱链`【官方公开契约/实证】`

1. **Classic Hooks**：托管/用户/项目/本地/插件合并（托管 Hook 不可关闭）→ 进程内 **`matcher` + `if` 预过滤**（如 `"if": "Bash(rm *)"`，未命中绝不 `fork` 子进程）→ **5 种 Handler**（`command`/`http`/`mcp_tool`/`prompt`/`agent`；`command` 退出码 **`0` 无输出=不表态、`2`=确定性阻断并把 `stderr` 喂给模型、`1`=仅给用户报错**；`http` 受域名与环境变量白名单约束）→ 耗时任务支持 `async`/`asyncRewake`（8 次连续唤醒熔断）。
2. **Mods 五层权威洋葱链**（[d.ts:L20835-L20856](../mods/types/claude-code.d.ts#L20835-L20856) + 本地开源 `mods/` 实证）：

```mermaid
flowchart LR
    Evt["引擎触发事件 (tool.check / settings.read / turn.step)"] --> T1["Tier 1: prepend (组织最高权威)\n例: hipaa-default (链首) / sec-default"]
    T1 -->|"普通调用: next(e)"| T2["Tier 2: user (用户安装的第三方 Mod)"]
    T1 -.->|"受保护企业事件: next.to(e, 'append')\n物理越过整个 user 层"| T3["Tier 3: append (组织内层 Mod)"]
    T2 -->|"next(e)"| T3
    T3 -->|"next(e)"| T4["Tier 4: builtin (内置 Mod: privacy / agents-md / diff / telemetry)"]
    T4 -->|"next(e)"| T5["Tier 5: core (引擎默认行为底端)"]
    T5 -->|"结果沿洋葱逐层回溯审查/改写\n外层 .catch() 锁死 Fail-Closed"| T1
```

- **本地三大开源安全 Mod 实证**：
  - **`hipaa-default`**（[mods/hipaa-default/hooks/register.ts](../mods/hipaa-default/hooks/register.ts)）：坐镇链首，拦截 `ceiling: 'deny'`、`isCeilingUnread: true` 及直接 `fs.*`/`process.*`，末端挂 `.catch(...)` 锁死 Fail-Closed；
  - **`sec-default`**（[mods/sec-default/hooks/register.ts](../mods/sec-default/hooks/register.ts)）：以 `EarlyRun.createCallMemory()` 防 `user` 插件在审批放行前抢跑工具调用，安全 Mod 失效时以 `untilStopped` 锁定会话；
  - **`privacy`**（[mods/privacy/hooks/register.ts](../mods/privacy/hooks/register.ts) & [text-of.ts](../mods/privacy/hooks/outbound/text-of.ts)）：双视图扫描外发文本（扫原文 + 剥离 Shell 引号反斜杠识破 `cu''rl` 并解码 `\uXXXX` 再扫），且禁 `user` Mod 调 `$.session.identity()`。

> [!IMPORTANT]
> **关键边界澄清（What `PreToolUse` Hook on `Edit|Write` Is NOT）**  
> 仅把敏感文件保护 Hook 挂在 `Edit|Write` 上，**拦不住模型用 `Bash` 重定向（`echo ... > .env`）改文件**；真正底线必须由「`PreToolUse` Hook + `permissions.deny` + OS 沙盒」三层收口。

### 4.3 本地仓库真实源码示例

#### 示例 A：Classic Hook 校验脚本（[examples/hooks/bash_command_validator_example.py](../examples/hooks/bash_command_validator_example.py) 节选）

```python
import json, re, sys

_VALIDATION_RULES = [
    (r"^grep\b(?!.*\|)", "Use 'rg' (ripgrep) instead of 'grep' for better performance"),
    # ... 略去 find -name 规则与 helper 函数
]

def main():
    try:
        input_data = json.load(sys.stdin)
    except json.JSONDecodeError as e:
        print(f"Error: Invalid JSON input: {e}", file=sys.stderr)
        sys.exit(1)  # exit 1: 报错仅展示给用户，不喂给模型

    if input_data.get("tool_name") != "Bash":
        sys.exit(0)  # exit 0 无输出: 不表态，交回默认权限流

    command = input_data.get("tool_input", {}).get("command", "")
    issues = [msg for pat, msg in _VALIDATION_RULES if re.search(pat, command)]
    if issues:
        for msg in issues:
            print(f"• {msg}", file=sys.stderr)
        sys.exit(2)  # exit 2: 确定性阻断，并把 stderr 原文反馈给模型改用 rg
```

#### 示例 B：进程内安全 Mod（[mods/hipaa-default/hooks/register.ts](../mods/hipaa-default/hooks/register.ts) 节选）

```ts
import type { On } from 'claude-code'
import { blockedToolRefusal, unreadCeilingRefusal } from './rules'

export function register(on: On): void {
  on(
    'tool.check',
    { ceiling: 'deny' },
    ($, e, next) => blockedToolRefusal(e.tool, next.origin) ?? next(e),
  ).catch(($, e, next) => blockedToolRefusal(e.tool, next.origin) ?? next(e))

  on(
    'tool.check',
    { isCeilingUnread: true },
    ($, e, next) => unreadCeilingRefusal(e.tool, next.origin) ?? next(e),
  ).catch(($, e, next) => unreadCeilingRefusal(e.tool, next.origin) ?? next(e))
}
```

---

## 五、面试表达框架与深度追问（双 95 分模板 + 8 道连环追问）

### 5.1 两大必考母题的 95 分四层逐字答题框架

#### 母题 A：面试官问「Claude Code 的主循环、并发执行与安全权限链路是怎么设计的？」
1. **第一层 · 自顶向下亮出「单 Turn 5 层执行链路」**：  
   「Claude Code 单次 Turn 严格穿过五层：L1 四层流式 `QueryEngine`/`queryLoop` 状态机、L2 `StreamingToolExecutor` 流式并发调度、L3 Agentic Search 与工具执行护栏、L4 8 来源规则 + Bash 23 项安检 + 两阶段 Auto Mode 权限管线、L5 Classic Hooks 与 Mods 确定性门禁。」
2. **第二层 · 指出朴素方案的三大硬伤**：  
   「显式 ReAct 模板每轮浪费数万 `Thought` Token 且解析脆弱；等流完再串行跑工具拖垮延迟；93% 人工审批疲劳让弹窗形同虚设，而简单正则拦命令会被 Shell 语法轻易绕穿。」
3. **第三层 · 展开核心机制与源码证据**：  
   - **L1–L2 循环与并发**：`ask → QueryEngine → query → queryLoop` 全链路 `yield*`；80% 代码在容错（显式 `State`、17 种退出 `reason`、`yieldMissingToolResultBlocks` 防 400、8K→64K+Nudge 3 次上限续写、Stop Hook 8 次熔断）；工具边收流边开跑，只读上限 **10 并发**，写/Bash 串行（漏写三属性默认 Fail-Closed），仅 `Bash` 失败级联取消；
   - **L3–L4 检索与权限**：用 `ripgrep`/`Glob`/`Read`（2026 Unix 演进为 `Bash` 内嵌 `bfs`/`ugrep`）+ `Edit` 五重校验 + Cgroup 限内存（豁免安全 Hook）；权限按 8 来源 `deny > ask > allow` 收敛 + `bashSecurity.ts` 23 项静态安检 + Reasoning-Blind 两阶段 Auto Mode（良性误杀压至 **0.4%**）+ OS 沙盒兜底钓鱼直注；
   - **L5 确定性门禁**：Classic Hooks 靠 `if` 预过滤避无效 `fork`、`exit 2` 确定性拦截；Mods 靠受控 `$` 句柄、5 层权威洋葱链与 `.catch()` 锁死 Fail-Closed。
4. **第四层 · 沉淀可迁移原则**：  
   「信任强模型保持编排极简、边收流边并发压榨 I/O 重叠、错误自愈优先于崩溃、把概率风控与确定性内核/Hook 底线严格分层。」

#### 母题 B：面试官问「为什么 Claude Code 用 `grep` 而不用 RAG 检索代码？」
1. **一句话亮明本质**：核心不是没条件上向量库，而是**把检索决策权还给 LLM**；
2. **拆透 RAG 在代码场景的 5 大硬伤**：切片破坏语法与调用链、向量近似找不准精确符号、高频改代码致索引滞后、百万行冷启动慢、黑盒单次 Top-K 错则将错就错；
3. **讲清 CC 分级检索与演进**：简单定位用 Agentic Search（`ripgrep` 三粒度/`Glob` 按 mtime 倒序/`Read` 实时读盘，2026 Unix 收敛为内嵌 `bfs`/`ugrep`），精确符号跳转配 `LSPTool`，超 3 次开放调研派只读 `Explore` 子代理防主上下文污染；
4. **客观划清边界防反杀**：千万行跨多仓全局检索、纯模糊语义查询与代码+Wiki 混合知识库仍是 RAG 主场，生产可按需做“粗召回 + Agentic 精定位”混合架构。

### 5.2 大厂高频连环追问（8 题）

1. **Q1：为什么工具跑挂或用户按 `Ctrl+C` 中断后，不能直接发下一轮请求？Claude Code 怎么解？**  
   **A**：Messages API 强制要求每个 `tool_use` 必须紧跟同 ID 的 `tool_result`，孤立调用会直接 `400` 报废整条会话。Claude Code 用 `yieldMissingToolResultBlocks` 合成 `is_error: true` 占位 `tool_result` 补齐协议链（云端恢复同样显式告知“已启动但结果未知”而非盲目重放）。
2. **Q2：输出被 `max_tokens` 截断时，为什么做两段式恢复还要写死 3 次上限？**  
   **A**：首次低控费上限（如 8K）截断时静默升至 64K 重试保无感；仍截断则注入精炼 Nudge 指令从断点拆小续写，显式 `State` 锁死最多 3 次防止无限续写死循环。
3. **Q3：既然 `Grep` 设计精巧，为何 2026 年 Unix 原生版反而隐藏了独立 `Glob`/`Grep` 工具？**  
   **A**：**Unhobbling（随模型变强持续拆冗余支架）**——前沿模型已极度娴熟 Unix 命令，在 `Bash` 内嵌 `bfs`/`ugrep` 可省去冗余 Tool Schema 上下文税，而涉及校验或交互状态机的 `Edit`/`AskUserQuestion`/`PlanMode` 继续保留。
4. **Q4：并发返回 5 个工具调用时，如何防止读写踩踏？单条失败要取消同批其他工具吗？**  
   **A**：工具强制声明三安全属性，漏写默认 Fail-Closed 串行；只读并发安全工具由 `StreamingToolExecutor` 上限 **10 并发**执行且单条失败不误杀兄弟调用；写工具与 `Bash` 严格串行，仅 `Bash` 失败才级联取消同批后续调用（`v2.1.72+`）。
5. **Q5：为什么放弃标准 Unified Diff 改用 `Edit(old_string, new_string)`？文件读后被外部修改怎么办？**  
   **A**：自回归模型难算准 diff hunk 行号；`Edit` 用语义锚点 + 唯一性校验消除行号算术。遭遇 Stale File 时，只要 `old_string` 在最新文件中仍精确唯一匹配即放行落盘并提示存在外部改动。
6. **Q6：权限规则来自 8 个来源时如何裁决冲突？Auto Mode 为什么要做 Reasoning-Blind，又为什么挡不住钓鱼直注？**  
   **A**：多来源严格按 **`deny > ask > allow > passthrough`** 取最严裁决，外加 `bashSecurity.ts` 23 项静态安检；Auto Mode 剥离主模型文本防说服攻击、剥离工具返回防间接注入，两阶段将良性误杀压至 **0.4%**，但用户亲手粘入恶意 Prompt 时（红队 24/25 穿透）任何以用户意图为锚点的分类器都会放行，必须靠 OS 沙盒隐藏云凭证兜底。
7. **Q7：Classic Hook 怎么避免高频 `fork` 拖慢交互？Linux Cgroup 限内存时怎么防误杀安全 Hook？**  
   **A**：配置中用权限规则语法的 **`if` 进程内预过滤**（如 `"if": "Bash(rm *)"`），未命中绝不拉起子进程；启用 `CLAUDE_CODE_TOOL_MEMORY_LIMIT` 限内存时，引擎**强制豁免权限门控 Hook 及对应 MCP Server**。
8. **Q8：进程内第三方 Mod 插件如何防止篡改企业配置或在审批放行前抢跑工具？**  
   **A**：四重防线：① 屏蔽原生 Node API，全走 24 能力域 `$` 并带不可伪造 `next.origin`；② 五层洋葱链 `["prepend","user","append","builtin","core"]`，组织层调用对 `user` 不可见；③ `sec-default` 用 `next.to(e, "append")` 物理绕过 `user` 层并以 `EarlyRun.createCallMemory()` 防抢跑；④ `hipaa-default` 全链挂 `.catch(...)` 锁死 Fail-Closed。
