# Claude Code 深度专题 · 模块二：复杂任务（事前对齐、事中分治与事后续航全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「事前对齐 → 事中分治 → 事后续航」三阶段破局坐标系**，系统解决大型长程任务中的**写歪方向、上下文噪音污染与窗口腐烂溢出**三大瓶颈，并与 [模块零（KV Cache 与 Checkpointing）](./cc_module_00_infrastructure.md)、[模块三（六维记忆与 Session Memory）](./cc_module_03_memory.md) 及 [模块五（Coordinator 与 Agent Teams）](./cc_module_05_multi_agent_teams.md) 深度联动。  
> **双源边界声明**：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md)）、官方文档与 Anthropic 工程博客；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏客户端源码（涵盖 `builtInAgents.ts`、`loadAgentsDir.ts`、`filterToolsForAgent`、`createSubagentContext`、`CacheSafeParams`、`tengu_agent_list_attach` 与 `src/services/compact/` 全套压缩算法）。

---

## 目录导航

- [导读：复杂任务三阶段破局全景图（MECE 全局坐标）](#导读复杂任务三阶段破局全景图mece-全局坐标)
- [一、阶段一 · 事前对齐：Plan Mode 工具化切换与 Unhobbling 演进](#一阶段一--事前对齐plan-mode-工具化切换与-unhobbling-演进)
- [二、阶段二 · 事中分治：子代理体系、字段级隔离、缓存优化与 Fork 分身](#二阶段二--事中分治子代理体系字段级隔离缓存优化与-fork-分身)
- [三、阶段三 · 事后续航：多级渐进压缩、SessionMemory 优先复用、双方向与 PTL 重试](#三阶段三--事后续航多级渐进压缩sessionmemory-优先复用双方向与-ptl-重试)
- [四、面试表达框架与深度追问（三阶段视角 95 分模板 + 7 道追问）](#四面试表达框架与深度追问三阶段视角-95-分模板--7-道追问)

---

## 导读：复杂任务三阶段破局全景图（MECE 全局坐标）

当单会话任务跨越数十个文件、持续数小时运行，基础 Agent 循环必然面临三类按时间先后爆发的结构性挑战。用三阶段坐标系可以不重不漏地收口全部工程解法：

| 破局阶段 | 要解决的瓶颈 | Claude Code 核心组件与源码模块`【泄漏源码解析】` / `【官方公开契约/实证】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **阶段一 · 事前对齐（规划与进度层）** | 未读透代码就盲目动手返工；切只读模式炸毁 Prompt Cache；旧支架束缚强模型 | `EnterPlanMode`/`ExitPlanMode`（5 轮防走神提醒）+ Todo/Task 演进与 2026 Unhobbling 默认退场 | **本篇第一节主讲**；DAG 看板与 `TaskCompleted` 门控详见 [模块四](./cc_module_04_long_running.md) |
| **阶段二 · 事中分治（子代理与隔离层）** | 多模块探索噪音稀释主注意力；子代理越权/污染父状态；动态 Agent 列表炸缓存 | 5 类内置 Agent + 6 级覆盖优先级 + 三道工具门 + 字段级隔离 + `tengu_agent_list_attach` + Fork `CacheSafeParams` + `isolation: worktree` | **本篇第二节主讲**；Coordinator 纯协调者与 Agent Teams 网状协作详见 [模块五](./cc_module_05_multi_agent_teams.md) |
| **阶段三 · 事后续航（多级渐进压缩层）** | `O(N^2)` 账单、TTFT 变慢、Lost in the Middle、触顶同步卡顿及超窗递归失败 | L1 大结果落盘 → L2 `Snip` → L3 `MicroCompact`（热/冷双策）→ L4 `Context Collapse` vs L5 压缩（优先 `trySessionMemoryCompaction` / 回退 `Full Compact` + `from`/`up_to` 双方向 + PTL 递归重试）→ Context Reset | **本篇第三节主讲**；后台持续笔记 `SessionMemory` 写入机制详见 [模块三](./cc_module_03_memory.md#四第四维--摘要记忆session-memory-后台持续记笔记与零等待压缩复用) |

---

## 一、阶段一 · 事前对齐：Plan Mode 工具化切换与 Unhobbling 演进

### 1.1 真实问题：切个只读模式为何会炸缓存？强制填 TODO 表为何反拖累强模型？

1. **防方向跑偏且保 KV Prompt Cache**：若进入规划态时直接把 `Edit`/`Write` 从顶部 `tools` 定义中删除，会瞬间触发 `tools_changed` 炸毁几万 Token 的热缓存。Claude Code 采用**「工具即能力（Mode as Tool）」**——把规划态封装为 **`EnterPlanMode` 与 `ExitPlanMode` 两个标准工具**，主循环 `queryLoop` 保持最简 `while(true)` 且头部 Tool Schema 逐字节不动`【泄漏源码解析】` + `【官方公开契约/实证】`。
2. **三步流转与 5 轮防走神提醒**：
   - 模型评估任务复杂时主动调 `EnterPlanMode`（或用户按 `Shift+Tab` / `--permission-mode plan` 切入），写计划至 `.claude/plans/`；
   - 长规划探索中每隔约 **5 轮**自动附带提醒，防止模型探索深处遗忘自己仍在 Plan Mode 而试图改源码`【泄漏源码解析】`；
   - 调 `ExitPlanMode` 呈报审批，获批后恢复写权限实施。
3. **待办工具的三阶段演进与 2026 Unhobbling 退场**`【官方公开契约/实证】`：
   - 阶段一 `TodoWrite` + 周期提醒 → 阶段二支持 `blockedBy`/`blocks` DAG 的 `Task*` 家族 → 阶段三（`v2.1.233` / `v2.1.268`，[CHANGELOG.md:L8659](../CHANGELOG.md#L8659)、[L7660](../CHANGELOG.md#L7660)、[L18](../CHANGELOG.md#L18)）：**在 Opus 4.8、Sonnet 5、Fable 5、Mythos 5 及更新模型上默认关闭全部 Todo/Task 追踪工具**，拆除针对旧模型短板的冗余支架（如需配合工作流或 Hook，可设 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`）。

> [!IMPORTANT]
> **关键边界澄清（What it is NOT）**  
> Hook 审批路径（`PermissionRequest` 匹配 `ExitPlanMode` 返回 `allow`）总是留在当前上下文继续实施，**无法**像交互式弹窗那样选择「清窗新开实现会话」。

---

## 二、阶段二 · 事中分治：子代理体系、字段级隔离、缓存优化与 Fork 分身

### 2.1 子代理发现体系：内置 5 类岗位、6 级优先级与 `tengu_agent_list_attach` 缓存救赎`【泄漏源码解析】`

对模型而言，子代理不是一套神秘语法，而是一个普通工具（`Agent`），模型根据各角色 `description` 自主推理何时委派：
1. **三类来源与 6 级同名覆盖优先级**（`src/tools/AgentTool/builtInAgents.ts` & `loadAgentsDir.ts`）：
   - **内置 5 类通用 Agent**：`general-purpose`（通用多步）、`Explore`（只读代码库快速探索）、`Plan`（只读架构规划）、`claude-code-guide`（使用指南）、`statusline-setup`（状态栏配置）；此外在 Coordinator 编排流中还配有利益隔离的对抗式专员 **`Verification Agent`**（不属于上述 5 类常规预设，详见 [模块五 §1.2](./cc_module_05_multi_agent_teams.md)）；
   - **自定义与插件 Agent**：`.claude/agents/*.md`（YAML Frontmatter + 正文作独立 System Prompt）、`settings.json` 的 `agents` 字段与插件注入；
   - **同名覆盖顺序（后者覆盖前者）**：`built-in < plugin < userSettings < projectSettings < flagSettings < policySettings`。
2. **一条价值 10.2% 全网缓存成本的血泪优化（`tengu_agent_list_attach`）**：
   - 早期将所有已注册 Agent 清单直接拼进 `Agent` 工具的 `description` 中；结果每次 MCP 或插件列表微调都会改变工具描述，直接击穿工具前缀缓存（实测占全网 `cache_creation` Token 的 **~10.2%**！）；
   - 优化后通过特性开关 `tengu_agent_list_attach` 将动态 Agent 列表改为 **attachment 消息尾插注入**，彻底锁死顶部工具 Schema 静态不变。
3. **主模型委派的三条铁律（注入 System Prompt）**：
   - **`"Never delegate understanding"`**：禁止偷懒写“根据你的发现去修 Bug”，主模型必须先理解再给精确指令；
   - **`"Don't peek"`**：禁止在后台 Fork 运行中途去偷读它的输出文件，等通知即可；
   - **`"Don't race"`**：Fork 返回前严禁猜测或编造结论。

### 2.2 双维精细隔离与 Fork 字节级缓存复用（成本降至 ~10%）

为什么子代理上下文既不能「全共享」（子覆写共享 `readFileState` 污染父读取视图、异步写花主 UI）也不能「全清空」（用户按 `Ctrl+C` 传不到子代理、子拉起的后台 Bash 失联成孤儿进程）？

```mermaid
flowchart TB
    Main["主会话 (持有 80K 热上下文与 1h 缓存)"] --> Gate1["工具隔离三道门 (filterToolsForAgent)\n1. 通用黑名单 (禁嵌套派 Agent / 问用户 / 切 Plan)\n2. 自定义 Agent 加严黑名单\n3. 后台异步白名单 (默认禁止, 明列放行)"]
    Gate1 --> Gate2["上下文按字段粒度隔离 (createSubagentContext)\n- readFileState: 克隆独立副本 (cloneFileStateCache)\n- setAppState: 置空 () => {} 防写花主 UI\n- setAppStateForTasks: 例外保留防孤儿进程\n- 独立 agentId + queryTracking.depth + 1"]

    Gate2 --> Branch{"按场景选择派生形态"}
    Branch -->|"指定其他 subagent_type (零历史/独立角色)"| Fresh["常规 Subagent\n超 2 分钟 (120_000ms) 自动转后台\n完成后以 task-notification XML 回传"]
    Branch -->|"subagent_type: fork (v2.1.302+; v2.1.88 为省略该字段)"| Fork["Fork Subagent (CacheSafeParams 五项字节对齐)\ngetSystemPrompt 返回空串直接复用父已渲染字节 → 成本降至 ~10%"]
    Branch -->|"需独立改代码跑编译"| WT["Worktree Subagent (isolation: worktree)\n独立 Git Worktree 目录文件系统隔离"]

    Fresh & Fork & WT -->|"Auto Mode 下经 SubagentHandback 复审 (AgentReportReview 6 态)"| Main
```

1. **工具隔离三道门（`filterToolsForAgent`）**`【泄漏源码解析】` + `【官方公开契约/实证】`：通用黑名单 `ALL_AGENT_DISALLOWED_TOOLS`（禁再派子代理/问人/切 Plan/停全局任务）→ 自定义 Agent 加严黑名单 `CUSTOM_AGENT_DISALLOWED_TOOLS` → 后台异步白名单 `ASYNC_AGENT_ALLOWED_TOOLS`；官方契约下 `disallowedTools` 优先级高于 `tools`，开启 `memory` 自动补齐 `Read`/`Write`/`Edit`。
2. **字段粒度上下文隔离（`createSubagentContext`）**`【泄漏源码解析】`：克隆 `readFileState`、置空 `setAppState`、**例外保留 `setAppStateForTasks` 登记回收子后台进程**、分配独立 `agentId` 与 `depth + 1` 防递归爆炸。
3. **2 分钟 `auto-background` 与 `<task-notification>` XML**`【泄漏源码解析】`：超 `120_000ms` 自动转后台释放交互权；完成后将 `task-id`/`output-file`/`status`/`summary`/`result`/`usage` 拼成 XML 伪装成用户消息入队，零额外状态机自然复用主循环。
4. **Fork vs Fresh 字节级对比与 `v2.1.302` 契约演进**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - **Fork Subagent（`v2.1.302+` 公开契约显式为 `subagent_type: "fork"`，早期 `v2.1.88` 泄漏快照为不指定 `subagent_type`）**：继承父完整对话、通过 `CacheSafeParams` 五项字节对齐（`systemPrompt`/`userContext`/`systemContext`/`toolUseContext`/`forkContextMessages`）+ `FORK_AGENT.getSystemPrompt` 刻意返回**空字符串 `''`** 直接原样复用父渲染字节，把成本压到 **~10%**（与 Coordinator 模式互斥）；自 `v2.1.302`（[CHANGELOG.md:L5013](../CHANGELOG.md#L5013)）起在 `claude -p`、Agent SDK、Desktop、VS Code 与终端均默认开启，可设 `CLAUDE_CODE_FORK_SUBAGENT=0` 关闭，且 `claude mcp serve` 永不提供；
   - **Fresh Subagent（指定 `Explore`/`Plan`/自定义角色等非 `fork` 类型）**：零历史空白启动、独立缓存，适合独立视角审查或专项探索，Prompt 需写完整背景汇报。
5. **并发规模与 55% 过度拆分成本红线**`【官方公开契约/实证】`：常规并发上限 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 为 **64**（低内存 **32**，`/effort ultracode` 解除）；Auto Mode 下回传报告经 `SubagentHandback`（[d.ts:L532](../mods/types/claude-code.d.ts#L532)）防跨代理注入；Anthropic 消融实证对单 Agent 可胜任的任务硬拆专家子代理反而**增本 ~55%**。

> [!IMPORTANT]
> **关键边界澄清（What Subagent Is NOT）**  
> **Subagent 隔离的是「上下文」，不是「文件系统」**。并发改代码必须配 `isolation: worktree`，且后台 Subagent 的文件改动**不纳入**主会话 `/rewind` Checkpointing。

---

## 三、阶段三 · 事后续航：多级渐进压缩、`SessionMemory` 优先复用、双方向与 PTL 重试

### 3.1 真实问题：窗口扩到 1M/2M 为什么依然救不了 Agent？常见三种思路为何全翻车？

即使 1M/2M 窗口也逃不过三大物理约束：① **钱**（`O(N^2)` 累计计费）；② **慢**（150K 序列注意力推理显著拉高 TTFT）；③ **Lost in the Middle / Context Rot / Context Anxiety**（上下文越长中段注意力越退化、近上限易草草收尾）。而业界常见的滑动窗口（丢开局全局规则）、每 N 轮定期摘要（排错半途切碎现场）、向量召回历史（破坏因果时序与 `tool_use`/`tool_result` 配对）全都不适用 Coding Agent`【泄漏源码解析】`。

### 3.2 完整多级渐进压缩金字塔（从零成本静音减负到全量重写与清窗）

Claude Code 的总原则是：**压缩必有损失，能不压就不压；必须压时从零 API 成本逐级升级，且把压缩与 Prompt Cache 当作共生关系设计**`【泄漏源码解析】` + `【官方公开契约/实证】`：

```mermaid
flowchart TD
    Grow["长程任务上下文持续膨胀"] --> L1["L1: 大结果存磁盘 (零 API 开销)\n单工具 >50KB 落盘留 2KB 预览 / 单消息总额 <=200KB\n(官方: bashOutputMaxChars 30K / MCP 25K tokens)"]
    L1 --> L2["L2: Snip 砍远古消息 (搭便车极轻开销)\n模型顺手按 ID 标删旧消息, 传 snipTokensFreed 给上层防重压"]
    L2 --> L3["L3: MicroCompact 静音微压缩 (热/冷双子策略, 零摘要开销)\n热缓存: 缓存友好编辑 (配合服务端 clear_tool_uses / clear_at_least)\n冷缓存 (>60m 过期): 清空 Read/Bash/Grep/Glob/Web/Edit/Write 输出仅留近 5 个\n(绝不压用户消息 / 系统消息 / 助手分析 / Agent 结果)"]
    L3 --> Gate{"L4 vs L5 互斥开关 (二选一, 绝不叠加!)"}
    Gate -->|"内部灰度开启 Context Collapse"| L4["L4: Context Collapse 读时投影 (90% 触发 / 95% 升级)\n写时不动原历史, 调 API 时动态算压缩视图"]
    Gate -->|"对外默认主力兜底 (双层绝对缓冲 20K+13K≈33K)"| L5Gate{"L5 顶层压缩双路径"}

    L5Gate -->|"优先路径 (近零等待!)"| SM["L5a: trySessionMemoryCompaction()\n直接复用模块三后台维护好的 Session Memory 9 段笔记 + 留 10K-40K 热尾\n(对应官方 precompute 后台预计算思路)"]
    L5Gate -->|"回退路径 / 手动 /compact"| FC["L5b: compactConversation() (Full Compact)\n全量重写 + PTL 超窗递归分组截断重试 + from/up_to 局部方向\n+ 按半衰期分通道恢复 (5 文件 x 5K / 总 50K, 清 CLAUDE.md 缓存)"]
    SM & FC -->|"多次压缩后仍失真或焦虑"| Reset["终极兜底: Context Reset (进度落盘 -> /clear 干净新窗接力)"]
```

> [!IMPORTANT]
> **两大极易混淆的架构边界**`【泄漏源码解析】`  
> 1. **L4（`Context Collapse`）与 L5（`Auto-Compact`）互斥二选一**：L4 在 90%/95% 动作，L5 触发线卡在 ~93%，同时开启会导致 L5 直接端掉 L4 的精细投影视图。  
> 2. **压缩与记忆互补闭环**：压缩解决「当前会话别爆窗」，记忆（[模块三](./cc_module_03_memory.md)）解决「下次会话接得上」——而第四维 **`Session Memory`** 正是横跨二者的桥梁，让 L5 优先走零等待复用路径。

### 3.3 L3 `MicroCompact` 与 L5 `Full Compact` 六大工业级深水细节

1. **L3 `MicroCompact` 热缓存 vs 冷缓存双子策略**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - **缓存还热着时**：尽量走不破坏前缀的静音/服务端上下文编辑（官方 `clear_tool_uses` 配合 `clear_at_least` 门槛摊薄缓存重写成本 + `clear_thinking`）；
   - **缓存已冷（距上次调用 `> 60` 分钟）时**：反正前缀缓存大概率已过期，干脆大刀阔斧清空可重新获取的旧工具输出（`Read`/`Bash`/`Grep`/`Glob`/`WebSearch`/`WebFetch`/`Edit`/`Write`），仅留最近 5 个，且**绝不触碰用户消息、系统消息、助手分析文本与 Agent 返回结果**。
2. **触发绝对双层缓冲 + 每天省 25 万 API 的熔断与递归守卫**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - **绝对值双层缓冲（不按百分比防 1M 窗口浪费 200K）**：基于线上摘要输出 **p99.99 = 17,387 Token** 预留 `MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000`，再回退 `AUTOCOMPACT_BUFFER_TOKENS = 13_000`，合计离上限约 **33K**；
   - **血泪熔断实证（`autoCompact.ts` 注释）**：2026-03-10 BigQuery 统计线上 **1,279 个会话连续压缩失败 50+ 次（单会话最高 3,272 次），每日白烧 ~250K 次 API 调用**——3 行代码设 `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3` 连续失败 3 次即禁用本会话自动压缩，彻底止血；
   - **递归守卫**：`if (querySource === 'session_memory' || querySource === 'compact') return false` 3 行封死自我触发死循环；
   - **官方预计算契约**：[claude-code.d.ts:L17199-L17205](../mods/types/claude-code.d.ts#L17199-L17205) 专设 `SessionCompactTrigger: 'precompute'`，与泄漏源码的 `trySessionMemoryCompaction()` 遥相呼应。
3. **PTL（Prompt Too Long）递归分组截断重试**`【泄漏源码解析】`：
   - 当 `Full Compact` 准备把全部旧消息发给 API 生成摘要时，如果**这批待压缩消息本身已经超出了上下文窗口**（「用来解决太长的方法，自己也太长了」），引擎不会直接崩溃，而是启动 **PTL 重试循环**：按消息组从最老端逐步截断，每次少送一组，直至能够安全塞进窗口完成摘要。
4. **局部压缩双方向：`'from'`（保前缀缓存）vs `'up_to'`（保最新尾巴）**`【泄漏源码解析】` + `【官方公开契约/实证】`：
   - 对应 `/rewind` 的 `Summarize from here` 与 `Summarize up to here`：
     - **`'from'` 模式**：保留前半段对话、压缩后半段——静态段与前半段消息逐字节不动，**Prompt Cache 照常命中**（典型用于砍掉中间失败排错支线）；
     - **`'up_to'` 模式**：压缩前半段、保留后半段——缓存前缀必然失效，但完整保留了最近热代码与现场。
   - **启示**：选择压缩方向不只是信息留存决策，更是 **Prompt Cache 成本控制决策**。
5. **反直觉「全量重写 + 按信息半衰期分通道恢复」**`【泄漏源码解析】`：
   - `buildPostCompactMessages` 拼出四段干净结构：`[boundaryMarker, summaryMessages, attachments, hookResults]`：
     - **语义决策** → 进 9 段结构化摘要；
     - **精确状态** → 并发走**附件通道**原样恢复（最近活跃 **5 个文件 × 每文件 ≤ 5K / 总预算 ≤ 50K Token**，且若文件已留在保留消息中自动去重不重读；另含计划文件、活跃技能、后台任务状态）；
     - **永久规则（`CLAUDE.md`）** → 不进摘要也不进附件，主动清空 `getUserContext()` 缓存让下轮从磁盘自动重载；
     - **System Prompt** → 由 `buildEffectiveSystemPrompt` 刷新重建。
6. **摘要 Prompt 工程与同主模型复用缓存**`【泄漏源码解析】`：
   - 首尾连喊两遍 `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.`（防模型手痒调 `Read`）；
   - `<analysis>` 思考草稿（最终剥离不入历史）+ `<summary>` **9 段强制交接清单**（死守第 6 项枚举全部用户非工具消息 + 第 8 项精确到文件与函数名的进度）；
   - 用**当前主模型**做摘要而非换冷启动小模型——直接走 Cache-Safe Forking 吃 1/10 单价热缓存，既高保真又省钱；自动压缩打开 `suppressFollowUpQuestions` 禁止发问打断节奏，末尾附原始 transcript 路径供必要时“翻底牌”。

### 3.4 实操示例

```markdown
<!-- 在项目 CLAUDE.md 中声明压缩必留项 -->
## Compact Instructions
执行上下文压缩时务必完整保留：已修改文件路径与符号、最近一次测试失败报错栈、未完成任务项与显式安全约束。
```

```text
/compact 重点保留 PostgreSQL 迁移脚本的回滚约束与当前失败用例     # 手动带聚焦指引压缩
/rewind -> 选中排错起点 -> "Summarize from here"                 # 'from' 模式：保前半段热缓存，压掉中间排错噪音
```

---

## 四、面试表达框架与深度追问（三阶段视角 95 分模板 + 7 道追问）

### 4.1 必考母题的 95 分四层逐字答题框架

> **面试高频母题：「面对跨越几十个文件、数小时连续运行的复杂研发任务，Claude Code 是如何通过规划、子代理与压缩体系系统性解决方向跑偏、噪音污染和窗口爆掉的？」**

1. **第一层 · 自顶向下亮出「三阶段 MECE 坐标系」**：  
   「Claude Code 按**事前对齐（Plan Mode 工具化切换 + Unhobbling）、事中分治（子代理三道门 + 字段级隔离 + Fork 缓存分身 + Worktree）、事后续航（多级渐进压缩 + SessionMemory 零等待复用 + Context Reset）**三个阶段把复杂任务闭环。」
2. **第二层 · 指出朴素方案的三大致命硬伤**：  
   「切只读删工具表炸缓存；子代理全共享污染父状态、全清空留孤儿进程；压缩用滑动窗口丢全局规则、定期摘要切碎排错现场、向量召回历史破坏时序与工具配对。」
3. **第三层 · 讲清每个阶段最硬核的源码工程细节与量化数据**：  
   - **事前对齐**：`EnterPlanMode`/`ExitPlanMode` 工具化保头部 Schema 不动 + 5 轮防走神提醒；2026 前沿模型默认关 Todo/Task 贯彻 Unhobbling；
   - **事中分治**：内置 5 角色 + 6 级优先级覆盖，并用 `tengu_agent_list_attach` 将动态 Agent 清单移出工具描述消掉全网 **10.2%** 的 `cache_creation` 浪费；`filterToolsForAgent` 三道门 + `createSubagentContext` 字段级隔离（克隆 `readFileState`、置空 `setAppState`、特留 `setAppStateForTasks` 防孤儿进程）；同背景用 Fork `CacheSafeParams` + `getSystemPrompt: () => ''` 把成本打到 **~10%**，并行改码配 `isolation: worktree`，并警惕过度拆角色 **+55% 成本**红线；
   - **事后续航**：从 L1 50KB 落盘 → L2 `Snip` → L3 `MicroCompact`（热缓存保前缀 vs 60m 冷缓存清旧工具输出）→ L4 `Context Collapse` 与 L5 互斥 → L5 触顶按 **20K + 13K ≈ 33K** 绝对缓冲触发，**优先走 `trySessionMemoryCompaction()` 复用后台现成 9 段笔记实现近零等待**，回退 `Full Compact` 则辅以 **PTL 超窗递归截断重试**、**`from`（保缓存）vs `up_to`（保尾部）双方向**、**3 次连续失败熔断（止血日烧 250K API 事故）**，以及按半衰期分通道恢复（最近 5 文件 × 5K / 总 50K，去重不重读，`CLAUDE.md` 清缓存重载）。
4. **第四层 · 沉淀可迁移原则**：  
   「**① 所有模式与分身设计先过 Prompt Cache 前缀审查；② 隔离必须按字段语义切分而非一刀切；③ 压缩按信息半衰期拆通道并用后台预摘要抹平同步卡顿。**」

### 4.2 高频深度追问与参考回答（7 题）

1. **Q1：为什么把动态 Agent 列表放进 `Agent` 工具的 `description` 会造成全网 10.2% 的 `cache_creation` 浪费？怎么修的？**  
   **A**：工具定义排在请求最前段，只要 MCP Server 或插件变化导致可用 Agent 列表增删一个字，就会触发整段前缀 `tools_changed` 缓存失效重写。Claude Code 通过 `tengu_agent_list_attach` 把动态 Agent 列表改为尾部的 attachment 消息注入，让顶部 `Agent` 工具 Schema 永远静态不变。
2. **Q2：Auto-Compact 触发时为什么先走 `trySessionMemoryCompaction()`？如果待压缩历史本身就超出窗口（PTL）怎么办？**  
   **A**：优先复用 [模块三](./cc_module_03_memory.md) 后台持续维护的 `Session Memory` 9 段笔记 + 留 10K–40K 热尾，可以把 20–40 秒的前台同步等待压到近乎零；回退 `Full Compact` 时若待压缩消息本身已超上下文上限，引擎启动 **PTL 递归重试**，从最老的消息组开始逐组截断再调摘要 API，直至塞进窗口，配合连续失败 **3 次熔断**（解决日耗 25 万次 API 事故）确保绝不死循环。
3. **Q3：局部压缩里的 `'from'` 模式和 `'up_to'` 模式在 Prompt Cache 上有什么本质区别？**  
   **A**：`'from'` 模式（`Summarize from here`）保留前半段对话、只压缩后半段，前缀与静态区逐字节不变，**KV Prompt Cache 照常命中**；`'up_to'` 模式（`Summarize up to here`）压缩前半段、保留最新尾部，前缀改变会导致缓存失效，但完整保留了最近代码现场——压缩方向本质是信息留存与缓存成本的权衡。
4. **Q4：Auto-Compact 为什么要把 200 轮历史全量重写，而不是保留最近 20 轮只压前面 180 轮？为什么阈值用 33K 绝对值不用 80%？**  
   **A**：① 受 Lost in the Middle 影响，保留一堆冗长工具日志会稀释注意力；按**信息半衰期**分通道后，语义进 9 段摘要，精确状态（最近 5 个文件 × 5K / 总 50K、已存在则去重）走附件原样恢复，`CLAUDE.md` 清缓存重载；② 摘要输出长度不随总窗口等比膨胀（线上实测 p99.99 为 17,387 Token，取整 20K + 13K 缓冲 ≈ 33K），用 80% 百分比在 1M 窗口会白白浪费 200K 空间。
5. **Q5：为什么摘要要用昂贵的当前主模型而不是换便宜小模型？**  
   **A**：一方面交接摘要不能丢关键细节（小模型漏需求导致后续返工更贵）；另一方面同主模型可以 **Cache-Safe Forking 复用热前缀缓存**，1/10 单价的 Cache Read 往往比冷启动一个小模型做全量 Cache Write 更省钱更快。
6. **Q6：Fork Subagent 的 `getSystemPrompt` 为什么要刻意返回空字符串 `''`？**  
   **A**：KV Prompt Cache 要求**字节级完全一致**。重新运行提示词拼装函数哪怕因动态开关差 1 个字节就会 100% Cache Miss；返回空串配合 `CacheSafeParams` 五项对齐，直接原样拿父 Agent 已渲染好的字节流，将成本压至 ~10%。
7. **Q7：给 Subagent 构造上下文，为什么 `setAppState` 要置空，但 `setAppStateForTasks` 必须例外保留？**  
   **A**：置空 `setAppState` 彻底封堵异步子代理并发写花主线程 React UI 状态；例外保留 `setAppStateForTasks` 专供子代理将自己拉起的后台 Bash 进程登记到全局任务表，保证中断或退出时能统一回收、绝不留下孤儿进程。
