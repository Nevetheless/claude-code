# Claude Code 深度架构调研报告（面向高级 AI Agent / Harness 工程师面试）

> **调研基准时间**：2026 年 12 月（覆盖至 Claude Code `v2.1.354`）  
> **核心定位**：面向 Senior / Staff AI Agent & Harness Engineer 面试的系统性架构剖析，聚焦设计哲学、运行时控制流、上下文与缓存工程、工具 ACI、安全沙盒、会话与记忆、多 Agent 与扩展机制，以及最具区分度的工程难点与面试深挖。

---

## 0. 证据来源与准确性边界说明

由于 Claude Code 核心主循环二进制运行时闭源，本报告严格区分四类证据来源，并在全文关键机制旁标注溯源（绝不编造闭源内部源码文件名或函数名）：

1. **`[本地仓库验证]`**：直接取证自本地官方仓库 `anthropics/claude-code`（个人 Fork：`Nevetheless/claude-code`）：
   - `CHANGELOG.md`（14,171 行，完整演进记录至 `v2.1.354`）
   - `mods/types/claude-code.d.ts`（26,065 行，官方注释确认“由引擎直接生成，与内置声明逐字节一致”，完整暴露引擎事件模型 `EngineEventOf`、能力接口 `CoreEngineInterface`、回合流式块 `TurnStepChunk`、压缩触发器 `SessionCompactTrigger`、缓存失效原因 `PromptCacheChange`、权限裁决 `ToolCheckInput`/`ToolJudgeInput` 等一手运行时契约）
   - `mods/`（7 个内置一等 Mod 的完整 TypeScript 源码：`sec-default`、`hipaa-default`、`privacy`、`agents-md`、`diff`、`telemetry`、`easel`）
   - `CLAUDE.md`、`examples/settings/`、`examples/hooks/`、`examples/mdm/`、`.devcontainer/init-firewall.sh`、`.claude/commands/`
2. **`[官方文档验证]`**：直接取证自 Claude Code 官方文档（`https://code.claude.com/docs/en/*`）与 Claude Platform API 文档（`https://platform.claude.com/docs/en/*`、`https://docs.anthropic.com/*`）。
3. **`[官方工程博客验证]`**：直接取证自 Anthropic 官方工程/研究团队发表的架构复盘文章（`https://www.anthropic.com/research/*` 与 `https://claude.dev/blog/*`）。
4. **`[公开工程分析]`**：少量第三方社区实测数据或架构对比（如缓存命中率实测），均明确标注来源并独立于官方事实。

---

## 1. 整体架构与设计哲学

### 1.1 “Keep It Simple” 单主循环 vs 复杂多 Agent 图编排

Anthropic 在其奠基性工程文章中提出 Agent Harness 的核心第一性原理：**“寻找最简单的可行方案，只在简单方案可证实不足时才增加复杂度”**，并将 **Workflow（预定义代码路径编排）** 与 **Agent（LLM 在循环中自主调用工具并根据环境反馈动态决策）** 做出明确区分（`[官方工程博客验证]` *"Building effective agents"*, Dec 2024, `https://www.anthropic.com/research/building-effective-agents`）。

Claude Code 严格贯彻这一哲学，其核心架构并非静态 DAG / 状态图编排器，而是围绕**单一主循环（Master Agentic Loop）**构建的通用计算机操作层（`[官方文档验证]` *"How Claude Code works"*, `https://code.claude.com/docs/en/how-claude-code-works`）：

- **三阶段融合闭环**：`Gather Context（收集上下文） → Take Action（执行工具动作） → Verify Results（验证结果） → Repeat`，三阶段并非硬编码状态机，而是由模型在单次对话循环中依据上一步 Tool Result 自主决定下一跳动作。
- **“给 Claude 一台电脑”范式**：不依赖专用领域工作流，而是赋予模型程序员日常使用的通用终端与文件原语（Shell、读写编辑、搜索），使其不仅胜任软件工程，还能自然泛化为通用数字工作 Agent（`[官方工程博客验证]` *"Building agents with the Claude Agent SDK"*, Sep 2025, `https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk`）。
- **Agentic Harness 的清晰定义**：官方将 Claude Code 明确定义为“包裹在模型外围、负责提供工具、执行权限边界、管理上下文窗口的工程层（agentic harness）”（`[官方文档验证]` `https://code.claude.com/docs/en/how-claude-code-works`）。

### 1.2 核心演化观：“去束缚（Unhobbling）”与 Harness 假设过时律

2026 年 Claude Code 最深刻的架构思想演化，是 Anthropic 提出的 **“Harness 假设过时律”**：**Harness 中的每一层结构，本质上都是在编码“当前模型做不到某件事”的假设；当模型能力跃迁时，旧支架会从“助力”退化为“枷锁与纯成本”**（`[官方工程博客验证]` *"Harness design for long-running application development"*, Mar 2026, `https://www.anthropic.com/research/harness-design-long-running-apps`；*"Unhobbling agent harnesses"*, Dec 8, 2026, `https://claude.dev/blog/unhobbling-agent-harnesses/`）。

三个极具面试说服力的一手演进证据：
1. **System Prompt 裁撤 >80%**：面向 Opus 5 / Fable 5，Claude Code 移除了超过 80% 的历史 System Prompt（大量刚性规则与防护清单），在编码评测无损失的前提下将判断权交还给模型（`[官方工程博客验证]` `https://claude.dev/blog/unhobbling-agent-harnesses/`）。
2. **任务工具的诞生、演化与默认退场**：早期模型需要 `TodoWrite` + 每 5 轮 `<system-reminder>` 防遗忘 → 随后升级为支持依赖图与跨 Agent 协作的 `TaskCreate/Get/Update/List`（`[官方工程博客验证]` *"Seeing like an agent"*, Apr 2026, `https://claude.dev/blog/seeing-like-an-agent/`）→ 2026 年在 Opus 4.8 / Sonnet 5 / Fable 5 / Mythos 5 及更新模型上**默认关闭所有 Todo/Task 工具**，仅通过 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` 按需开启（`[本地仓库验证]` `CHANGELOG.md:L7660, L8659, L18`）。
3. **搜索工具回归通用 Shell**：2026 年在 macOS、Linux、WSL 上，Claude Code 默认将 `Glob` 和 `Grep` 移出默认工具列表，让模型直接通过 `Bash` 调用 `find` 和 `grep`（内部由嵌入式 `bfs` 与 `ugrep` 加速），减少模型工具选择认知负担（`[官方文档验证]` *"Tools reference"*, `https://code.claude.com/docs/en/tools-reference`）。

### 1.3 全景分层架构与多端/多环境形态

Claude Code 已从单一 CLI 演进为统一的 **“一核多端（Single Harness Core, Multi-Surface & Multi-Environment）”** 体系，并进一步抽象出云端 **Managed Agents Meta-Harness**（解耦 Brain / Hands / Session，使 p50 TTFT 降低 ~60%，p95 降低 >90%，`[官方工程博客验证]` *"Scaling Managed Agents with stable interfaces"*, Apr 2026, `https://www.anthropic.com/research/managed-agents`）：

```mermaid
flowchart TB
    subgraph Surfaces["多端交互界面 (Interfaces / Surfaces)"]
        CLI["Terminal TUI (Ink / Fullscreen)"]
        IDE["VS Code / JetBrains 扩展"]
        Desk["Claude Desktop (Code Tab)"]
        WebMob["claude.ai/code & Mobile"]
        SDK["Claude Agent SDK (TS / Python) & claude -p (CI/CD)"]
    end

    subgraph Harness["Claude Code Core Harness (单主循环引擎)"]
        Loop["Master Agentic Loop\n(turn.start -> turn.step 流式循环 -> tool 调度 -> turn.complete)"]
        Ctx["Context & Cache Engine\n(分层 CLAUDE.md / Auto-Memory / Prompt Cache 前缀锁 / Compaction)"]
        Perm["Security & Governance\n(Permission Rules / Auto Mode Classifier / Classic Hooks / Built-in Mods)"]
        ModBus["Function Hooks / Mod Middleware Bus\n(60+ EngineEventOf, 24 CoreEngineInterface Nouns)"]
        Sess["Session & Checkpoint Store\n(JSONL Transcript / File Snapshots / Rewind & Fork)"]
    end

    subgraph Runtime["执行环境与工具层 (Execution Environments & Hands)"]
        Local["Local Machine + OS Sandbox\n(macOS Seatbelt / Linux Bubblewrap + Proxy)"]
        Cloud["Anthropic Cloud VM / Self-Hosted Runner\n(Git Proxy / Vault / Network Firewall)"]
        SSH_RC["SSH Remote / Remote Control Bridge"]
        Tools["Built-in Tools + MCP Servers (ToolSearch) + Subagents/Teams/Workflows"]
    end

    Surfaces --> Loop
    Loop <--> Ctx
    Loop <--> Perm
    Loop <--> ModBus
    Loop <--> Sess
    Loop --> Tools
    Tools --> Local
    Tools --> Cloud
    Tools --> SSH_RC
```

| 维度 | 具体形态 | 关键架构特性（`[官方文档验证]` `how-claude-code-works`、`agent-sdk/overview`） |
|---|---|---|
| **执行环境** | Local / Cloud (Anthropic VM & Self-Hosted) / SSH / Remote Control | Remote Control 保持代码与执行在本地，仅由 Web/Mobile 远控；Cloud/Self-Hosted 由代理层托管凭证 |
| **SDK 形态** | `@anthropic-ai/claude-agent-sdk` (TS) / `claude_agent_sdk` (Python) | **内嵌原生 Claude Code 二进制**，复用完全相同的 Agent Loop、工具集、权限与 Compaction 引擎；支持外部 `sessionStore` 双写持久化 |
| **一等扩展总线** | Function Hooks / Mods（`[本地仓库验证]` `mods/README.md`、`mods/types/claude-code.d.ts`） | 进程内沙盒化 ES Module 中间件（无 DOM、无 Node API），通过 `register(on, options)` 拦截 60+ 引擎事件、支持跨 `terminal`/`desktop`/`vscode`/`mobile` 四端声明式 UI 渲染 |

---

## 2. 核心 Agent Loop、流式执行、中断/Steering 与重试容错

### 2.1 主循环生命周期与消息协议

结合官方文档（`[官方文档验证]` *"How the agent loop works"*, `https://code.claude.com/docs/en/agent-sdk/agent-loop`）与引擎类型契约（`[本地仓库验证]` `mods/types/claude-code.d.ts:L22017-L22435`），一个完整的用户请求（**Turn**）由若干次模型推理与工具执行步骤（**Step**）构成：

```mermaid
sequenceDiagram
    participant U as User / SDK Caller
    participant H as Claude Code Harness
    participant M as Mod / Hook Chain
    participant API as Claude Messages API
    participant T as Tool Runner & Sandbox

    U->>H: 提交 Prompt (UserPromptSubmit / prompt.submit)
    H->>H: 组装稳定前缀 + 历史 + 动态 <system-reminder>
    loop Step 0..N (until stop_reason != tool_use or cap hit)
        H->>M: turn.step (AsyncGenerator 流式拦截链)
        H->>API: 流式请求 Messages API (带 cache_control 断点)
        API-->>H: 流式 Chunk: thinking / text / tool / input(JSON增量) / stop
        Note over H: 若含 serverToolUses (如 advisor)，由 API 服务端直接执行，不走本地 tool.check/call
        H-->>U: 实时渲染文本/思考流 & 发射 StreamEvent / AssistantMessage
        alt 存在客户端 tool_use 块
            H->>T: 分类调度: 只读工具并行 / 写与 Bash 工具串行
            loop 每个 tool_use
                T->>M: PreToolUse Hook -> tool.check (规则/模式) -> tool.judge (Auto Mode 分类器)
                T->>T: 执行工具 (Bash 走 OS Sandbox) -> 截断或大输出落盘
                T->>M: PostToolUse / PostToolUseFailure + Auto Mode PI Probe 扫描输出
            end
            T->>M: PostToolBatch Hook (整批并行工具完成后触发)
            H->>H: 检查实时 Steering 队列，将排队用户消息注入下一 Step
            H->>H: 检查预算 (max_budget_usd / max_turns) 与 Compaction 阈值
        else stop_reason == end_turn
            H->>M: Stop Hook (exit 2 则强制驳回并注入错误继续循环，最多 8 次熔断)
            H-->>U: 输出最终 AssistantMessage + ResultMessage
        end
    end
```

**引擎级精确细节验证**：
- **Turn vs Step 的双层抽象**：`TurnStartInput` 开启整个用户回合；内部每次 API 往返为一次 `turn.step`，其流式块 `TurnStepChunk` 包含 6 种联合类型：`text`、`thinking`（注意：转录本持久化的是**模型签名后的原始 thinking block**，Hook 伪造的 thinking 仅展示不落盘，见 `mods/types/claude-code.d.ts:L22369-L22375`）、`tool`（声明 `tool_use_id` 与工具名）、`input`（工具参数的流式增量 JSON 片段，块结束时拼接解析）、`stop`（携带 `TurnStopReason` 与 `TurnUsage`）、`engine`（`[本地仓库验证]` `mods/types/claude-code.d.ts:L22169-L22422`）。
- **Client Tools vs Server Tools 的严格隔离**：`TurnStepResult` 显式区分 `toolUses`（本地执行的客户端工具）与 `serverToolUses`（API 在单次请求内部执行的工具，如 `advisor`）；服务端工具**不触发**本地 `tool.check`、`tool.call`、`PreToolUse` 或 `PostToolUse`（`[本地仓库验证]` `mods/types/claude-code.d.ts:L22283-L22340`）。
- **8 种终止原因（`TurnStopReason`）**：`'end_turn' | 'max_tokens' | 'stop_sequence' | 'tool_use' | 'pause_turn' | 'compaction' | 'refusal' | 'model_context_window_exceeded' | null`（`[本地仓库验证]` `mods/types/claude-code.d.ts:L22421`），表明引擎原生对接了 API 的服务端 `compaction` 暂停与 `pause_turn` 续传。
- **Agent SDK 5 类核心消息流**：`SystemMessage`（`init`、`compact_boundary`、`informational`、`worker_shutting_down`）、`AssistantMessage`（**按 content block 拆分发射**，同一响应共享 `message.id`）、`UserMessage`（工具结果或流式追问）、`StreamEvent`（可选增量 delta）、`ResultMessage`（含 `subtype`: `success` / `error_max_turns` / `error_max_budget_usd` / `error_during_execution` / `error_max_structured_output_retries`，以及全树聚合成本 `modelUsage`）（`[官方文档验证]` `https://code.claude.com/docs/en/agent-sdk/agent-loop`）。

### 2.2 中断（Interrupt）与实时纠偏（Steering）机制

Claude Code 实现了**“硬中断”与“软引导（无损 Steering）”双通道**：
1. **硬中断（Hard Interrupt）**：
   - CLI 按一次 `Esc`（或在 SDK 流式输入模式调用 `query.interrupt()` / `client.interrupt()`），通过 `AbortSignal`（`[本地仓库验证]` `mods/types/claude-code.d.ts:L146-L167`）立刻终止正在执行的工具调用（包括终止 Shell 子进程、停止前台子 Agent；后台任务继续运行）并触发 `Interrupt` Hook（`source: 'user' | 'session' | 'system'`）。
   - 被中断后按 `Up` 键可在一步内恢复被中断的 Prompt 并回退对话（`[本地仓库验证]` `CHANGELOG.md:L11978` v2.1.73）。
2. **软引导 / 消息排队（Real-time Steering / Message Queueing）**：
   - 当 Claude 正在执行工具或推理时，用户直接输入纠偏指令并按 `Enter`，消息进入队列（`SessionAppendDoor: 'queue'`，`[本地仓库验证]` `mods/types/claude-code.d.ts:L16881`；自 `v0.2.75` 引入，`CHANGELOG.md:L14048`）。
   - **关键设计**：Claude Code 不需要等到整个 Turn 彻底结束，而是在**当前正在运行的工具调用返回后、同一 Turn 的下一次模型请求之前**，立即将排队消息注入上下文，实现不丢进度的实时转向（`[官方文档验证]` `https://code.claude.com/docs/en/how-claude-code-works`）。
   - **审批附言纠偏（Permission Prompt Comment）**：在权限审批弹窗按 `Tab` 可附带文字说明——选 `Yes` 时工具执行完再送达附言；选 `No` 并附言时，将拒绝原因作为 Tool Result 返回给 Claude 且**保持当前 Turn 继续尝试替代方案**；选 `No` 且无附言则直接终止当前 Turn（`[官方文档验证]` `https://code.claude.com/docs/en/permissions`）。

### 2.3 重试容错、熔断保护与崩溃恢复

从 `CHANGELOG.md` 演进史与官方文档可以提炼出 Claude Code 针对生产级长程运行的五大容错工程机制：
1. **Auto-Compaction 熔断器与抖动检测（Circuit Breaker & Thrashing Guard）**：
   - 连续 3 次自动压缩失败触发熔断，避免无限重试烧干配额（`[本地仓库验证]` `CHANGELOG.md:L11897` v2.1.76）。
   - 若单文件或大输出导致“压缩后立刻再次撑爆窗口”，连续几次后触发 **Auto-compact thrashing** 报错并停止死循环（`[官方文档验证]` `https://code.claude.com/docs/en/troubleshooting`）。
2. **Stop Hook 死循环上限**：
   - 若 `Stop` Hook（如 `tsc --noEmit`）连续 **8 次**阻止模型结束回合且期间没有任何工具调用，Harness 强制放行结束回合（可通过 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 调整，`[官方文档验证]` `https://code.claude.com/docs/en/best-practices`）。
3. **流式看门狗与多云提供商 Fallback 链**：
   - 支持 `--fallback-model` / `fallbackModel` 链及安全分类器触发的自动模型降级（`[官方文档验证]` `https://code.claude.com/docs/en/model-config`）；针对 Bedrock / Vertex / Foundry 长响应流式保活，提供 `CLAUDE_STREAM_IDLE_TIMEOUT_MS` 与 `CLAUDE_CODE_RETRY_WATCHDOG` 控制流超时与重试退避（`[本地仓库验证]` `CHANGELOG.md:L65-L66, L134` v2.1.354）。
4. **损坏输入自愈与非幂等崩溃语义**：
   - 遇到损坏 PNG、网关不兼容的 NUL 字节（如 `find -print0`）、深度嵌套工具输入或不支持图片的模型，Harness 主动剥离坏块而非令整个后续会话永久报 400（`[本地仓库验证]` `CHANGELOG.md:L67-L69, L193`）。
   - 云端会话在回复中途宕机恢复时，不再盲目重放未完成工具调用，而是明确告知模型**“该工具调用已发起但结果未知”**，防止重复产生副作用（`[本地仓库验证]` `CHANGELOG.md:L46` v2.1.354）。
5. **预算硬顶与 Headroom 设计**：
   - `max_budget_usd` 在 API 返回 usage 后做后置核对，覆盖整个 Subagent 树（超额后拒绝新 spawn 并终止后台子 Agent）；但触发当次响应仍会完成，因此生产调用必须预留至少单次响应的 Headroom（`[官方文档验证]` `https://code.claude.com/docs/en/agent-sdk/agent-loop`）。

---

## 3. 上下文工程与 Prompt Caching

### 3.1 Context Rot 与“Just-In-Time Agentic Search”混合策略

Anthropic 在 *"Effective context engineering for AI agents"*（Sep 2025，`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`）中从 Transformer 底层机制指出：由于自注意力存在 $O(n^2)$ 两两关系，**即使 1M Context Window 也存在显著的上下文腐烂（Context Rot）**——模型拥有有限的“注意力预算（Attention Budget）”。因此，上下文工程的目标不是“塞入更多信息”，而是**寻找能最大化目标概率的最小高信噪比 Token 集合**。

Claude Code 在检索策略上经历了标志性架构转向（`[官方工程博客验证]` *"Seeing like an agent"*, `https://claude.dev/blog/seeing-like-an-agent/`）：
- **早期内部版**：采用传统向量数据库 RAG 预索引代码库，将片段提前喂给模型——存在索引陈旧、跨环境脆弱、模型被动接受上下文的缺陷。
- **现行混合架构**：仅将极轻量的静态引导（`CLAUDE.md`、Auto-Memory 索引、Skill 描述）预加载，其余代码库信息全部采用 **Just-In-Time 渐进式披露**——保留轻量级标识符（路径、符号、目录结构），由模型通过 `Bash`(`bfs`/`ugrep`)/`Grep`/`Glob`/`Read` 自主多跳探索并按需加载。

### 3.2 分层指令加载机制（`CLAUDE.md`、`AGENTS.md` 与 `.claude/rules/`）

Claude Code 将持久指令设计为**严格有序的 4+1 层级**（按作用域从宽到窄拼接，更具体的规则位于上下文更靠后位置，而非简单覆盖，`[官方文档验证]` *"How Claude remembers your project"*, `https://code.claude.com/docs/en/memory`）：

| 加载顺序 | 层级 | 路径 / 来源 | 加载时机与控制机制 |
|---|---|---|---|
| 1 | **Managed Policy**（组织级） | `/etc/claude-code/CLAUDE.md` (Linux)、`/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS)、或 `managed-settings.json` 中的 `claudeMd` 字段 | 启动加载；**无法被 `claudeMdExcludes` 排除** |
| 2 | **User**（用户全局） | `~/.claude/CLAUDE.md` 与 `~/.claude/rules/*.md` | 启动加载；所有本地项目共享 |
| 3 | **Project**（项目共享） | 从仓库根一路向下遍历至 CWD 的各级 `./CLAUDE.md` / `./.claude/CLAUDE.md` 及无 `paths:` 的 `.claude/rules/*.md` | 启动加载；跨目录由父到子拼接；`claudeMdExcludes` 可在 Monorepo 中排除其他团队文件 |
| 4 | **Local**（个人私有） | `./CLAUDE.local.md`（gitignored） | 启动加载，追加在同级 `CLAUDE.md` 之后 |
| 5（懒加载） | **Subdir & Path-Scoped Rules** | 子目录 `CLAUDE.md` 与带 YAML `paths:` glob frontmatter 的 `.claude/rules/*.md` | **按需触发**：仅当 Claude 用 `Read`/`Edit`/`Write` 或单文件只读 Bash（`cat`/`head`/`rg` 等）访问匹配文件时动态注入（触达 `InstructionsLoaded` Hook，理由为 `nested_traversal` 或 `path_glob_match`） |

**值得在面试中提及的工程细节**：
- **`@path/to/import` 递归导入**：支持最多 **4 跳**递归导入；跳过代码块内引用；指向项目外的外部导入首次启动需经过**安全审批弹窗**以防恶意仓库通过 `CLAUDE.md` 读取宿主敏感文件；块级 HTML 注释 `<!-- ... -->` 在注入模型上下文前自动剥离以节省 Token（`[官方文档验证]` `https://code.claude.com/docs/en/memory`）。
- **Path-Scoped Rules 防 DoS 预算**：大括号展开（如 `{a,b}/{c,d}/*.ts`）共享 **1,000 条展开模式 / 4 MiB** 上限，超预算模式按字面保留防止正则/展开爆炸（`[官方文档验证]` `https://code.claude.com/docs/en/memory`）。
- **`AGENTS.md` 兼容由内置 Mod 实现**：本地仓库 `mods/agents-md/hooks/register.ts:L22-L90` 直接验证了 Claude Code 通过内置 Mod 拦截 `prompt.context` 实现四种模式（默认 `claude-md-or-agents-md` 无 `CLAUDE.md` 时自动读 `AGENTS.md`，以及 `claude-md-and-agents-md`、`managed-only`、`claude-md`）（`[本地仓库验证]`）。

### 3.3 Prompt Caching 架构设计（“Cache Rules Everything Around Me”）

Anthropic Claude Code 团队成员 Thariq Shihipar 在官方工程博客 *"Lessons from building Claude Code: Prompt caching is everything"*（Apr 30, 2026，`https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/`）中直言：**长程 Agent 产品在成本与延迟上之所以可行，完全依赖于 Prompt Caching；Claude Code 团队像监控线上 SLA 一样监控缓存命中率，命中率下跌会直接拉响 SEV 事故告警。**（`[公开工程分析]` 2026 年 4–5 月 Requesty 与 Galileo 的第三方实测显示 Claude Code 实际缓存命中率约 **92%–92.7%**，`https://www.maximem.ai/blog/prompt-caching-coding-agent-harnesses`）。

#### 1) 严格前缀分层的请求排布
Prompt Caching 要求从请求第 1 个 Token 到 `cache_control` 断点之间**逐字节精确匹配**，任何前缀变动都会令后续全部缓存失效。Claude Code 按变化频率从低到高严格分层（`[官方文档验证]` *"How Claude Code uses prompt caching"*, `https://code.claude.com/docs/en/prompt-caching`）：

```text
[Layer 1: 全局静态前缀]  Static System Prompt + Deterministic Ordered Tool Schemas (含 defer_loading 存根)
        ↓ (cache_control breakpoint)
[Layer 2: 项目级前缀]    CLAUDE.md + Auto Memory (MEMORY.md 前200行/25KB) + Unscoped Rules
        ↓ (Session Context: CWD / OS / 启动时 Git 状态快照)
[Layer 3: 会话增长层]    Conversation History (User / Assistant / Tool Results / <system-reminder> 追加消息)
```

#### 2) 围绕 Prompt Cache 反向塑造的 6 大反直觉架构决策
| 架构场景 | 直觉做法（会炸缓存） | Claude Code 的 Cache-Aware 真实设计（`[官方文档验证]` `prompt-caching`、`[官方工程博客验证]` Thariq 2026） |
|---|---|---|
| **时间、文件变更、输出风格更新** | 修改 System Prompt 中的日期或状态段 | **永不修改已缓存的系统前缀**；将日期移出 System Prompt（`CHANGELOG.md:L12476` v2.1.42），通过下一条用户消息或工具结果中的 `<system-reminder>` 标签在尾部追加 |
| **Plan Mode 切换** | 进入 Plan Mode 时将工具列表替换为只读子集 | **全程保持工具定义集不变**；把 `EnterPlanMode` / `ExitPlanMode` 设计为普通工具，切换时仅追加对话消息告知进入计划模式——零缓存失效，且模型可自主进入 Plan Mode |
| **MCP 海量工具加载** | 每次按需增删 MCP 工具 schema | 引入 **`defer_loading: true` + `ToolSearch`**；首请求发送固定顺序的轻量级工具名存根，后续连接/断开 MCP 或发现新工具均不破坏已有前缀缓存 |
| **会话压缩（Compaction）** | 用单独的精简 System Prompt（无工具）发请求总结历史 | **Cache-Safe Forking**：压缩请求必须携带与主会话**逐字节完全一致**的 System Prompt、项目上下文、Tool Definitions 和历史消息，仅在末尾追加压缩指令——直接命中热缓存前缀，极大降低压缩成本与延迟 |
| **模型/任务分流** | 会话中途切 Haiku 回答简单问题（`100k` 历史全量重算！） | 主会话不轻易切模型（`/model` 在缓存温热时弹窗警告）；需要小模型时 **Spawn Subagent**，由主模型写精简 hand-off prompt 交由 Haiku 子 Agent 执行 |
| **Workflow 并发扇出** | 同时并发发出 N 个同前缀 Agent 首请求（N 次冷写缓存） | **5 秒首请求错峰**：同前缀 Workflow 扇出时，挂起其余 Agent 最多 5 秒，等待第 1 个 Agent 完成 Cache Write 后其余 Agent 全部命中缓存（`[官方文档验证]` `prompt-caching`） |

#### 3) 精准的缓存诊断、失效分类与双桶 TTL 策略
- **14 种引擎级缓存失效归因（`[本地仓库验证]` `mods/types/claude-code.d.ts:L13246-L13252`）**：
  - `PromptCacheChange` 枚举直接定义了全部 14 种客户端变更：`system_prompt_changed`、`tools_changed`、`model_changed`、`fast_mode_changed`、`cache_scope_or_ttl_changed`、`betas_changed`、`effort_changed`、`thinking_mode_changed`、`thinking_display_changed`、`auto_mode_changed`、`overage_changed`、`extra_body_changed`、`defer_loading_changed`、`messages_rewritten`；再加上 `ttl_expired_5m`、`ttl_expired_1h`、`likely_server_side`、`unknown` 组成 `PromptCacheMissCause`，直接驱动 `/usage` 的 `likely cause` 诊断与 OpenTelemetry 上报。
- **双桶 TTL 经济学（`[官方文档验证]` `prompt-caching`）**：
  - **Bucket 1（主会话）**：订阅额度内默认 **1 小时 TTL**（防止开发者思考/开会间隙缓存过期）；一旦超额切换为按量计费（usage credits）、API Key 或云厂商，自动降级为 **5 分钟 TTL**（避免 1h 更高缓存写入溢价被浪费）。
  - **Bucket 2（Subagents / Teammates / Forks / Compaction / Workflows）**：默认 **5 分钟 TTL**，可通过 `subagentPromptCacheTtl` 或 Subagent Frontmatter 的 `experimental.cacheTtl` 覆盖。
- **Rewind 零缓存惩罚**：`/rewind` 仅截断尾部历史，保留的前缀此前每轮都在读取续期，因此 Rewind 后的下一轮直接命中热缓存（`[官方文档验证]` `prompt-caching`）。

### 3.4 多级上下文压缩体系（Micro-compaction / Context Editing / Auto-Compaction / Context Reset）

Claude Code 与 Claude Platform 共同构筑了**由轻到重的四级上下文治理漏斗**：

1. **Level 0 — 工具输出落盘与截断（防膨胀源头）**：
   - Bash 超过 ~30K 字符（`v2.1.2` 起，`CHANGELOG.md:L12870`）或 MCP 超过 25,000 Tokens / 50,000 字符（`agent-sdk/mcp`）的大输出直接写入磁盘文件，上下文仅留文件路径 + 2K 预览。
2. **Level 1 — 轻量级微压缩 / 服务端 Context Editing（无摘要清除）**：
   - 客户端在长会话中主动清理已被模型处理过的陈旧大工具输出（`[本地仓库验证]` `CHANGELOG.md:L12325` v2.1.50）。
   - API 层提供无状态服务端 **Context Editing**（Beta 头 `context-management-2025-06-27`，`[官方文档验证]` `https://platform.claude.com/docs/en/build-with-claude/context-editing`）：
     - `clear_tool_uses_20250919`：超阈值（默认 100K tokens）按时间顺序清理最老的工具结果（默认保留最近 3 次），关键参数 **`clear_at_least`** 用于保证每次清理释放足够 Token，使之足以摊薄缓存前缀失效带来的重写成本。
     - `clear_thinking_20251015`：精细控制保留最近 $N$ 轮或 `"all"` 的思考块；服务端编辑可**保持签名 thinking block 的前缀校验合法性**，避免客户端直接删改历史导致后续所有 thinking 失效（Opus 4.5+ / Sonnet 4.6+ / Haiku 5.5+ / Fable 默认保留全量历史思考块）。
3. **Level 2 — 自动/预计算压缩与服务端 Compaction（有损摘要替换）**：
   - **Precomputed Compaction（预计算瞬时压缩）**：`mods/types/claude-code.d.ts:L17199-L17205` 显示 `SessionCompactTrigger` 包含 `'manual' | 'auto' | 'plugin' | 'precompute'`，引擎可在后台预计算摘要（不立即替换历史），触达阈值时直接换入实现接近瞬时压缩（`[本地仓库验证]` `CHANGELOG.md:L13100` v2.0.64）。
   - **Compaction Buffer 与窗口阈值**：1M 窗口模型默认在 **~400K** 处触发提示/自动压缩（可通过 `/autocompact` 或 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 调至 1M，`[官方文档验证]` `troubleshooting`、`model-config`），并在窗口顶部预留 Compaction Buffer 容纳压缩指令与摘要输出（`[官方工程博客验证]` Thariq 2026）。
   - **空闲压缩（Idle Compaction）**：1h TTL 长会话闲置时可自动触发压缩（`idleCompaction: false` 可关闭，v2.1.290）。
   - **压缩保真策略**：支持 `CLAUDE.md` 中写 `Compact Instructions` 指导摘要保留项；压缩后自动重新加载 `CLAUDE.md` 与最近访问的 5 个关键文件（`[官方工程博客验证]` `effective-context-engineering-for-ai-agents`）；支持 `/rewind` 局部定向摘要（`Summarize from here` / `Summarize up to here`）。
   - **Server-Side Compaction API 演进**：平台层已将 Claude Code 的经验下沉为服务端 `compact-2026-09-04`（On-demand Compaction，支持后台异步生成、保留最近几轮原话及签名 thinking block）与阈值自动压缩（`[官方文档验证]` `https://docs.anthropic.com/en/build-with-claude/compaction`）。
4. **Level 3 — Context Reset（结构化交接 + 全新上下文）与“Session ≠ Context Window”**：
   - 针对部分模型（如 Sonnet 4.5）存在的 **Context Anxiety**（临近窗口上限提前草草收尾），单纯原地 Compaction 仍残留焦虑感，此时需彻底清空上下文并凭借结构化交接文件重启新会话（`[官方工程博客验证]` `harness-design-long-running-apps`）。
   - 在 Managed Agents 中更进一步将 **Session（持久化只追加事件日志）** 与 **Context Window（模型工作内存）** 彻底解耦，允许 Harness 通过 `getEvents()` 任意切片、回溯、重塑上下文，防止有损压缩造成不可逆信息丢失（`[官方工程博客验证]` `managed-agents`）。

---

## 4. 工具系统设计（Agent-Computer Interface, ACI）

### 4.1 ACI 设计原则与工具集演化

Anthropic 在 *"Building effective agents"* Appendix 2 与 *"Seeing like an agent"*（Apr 2026）中提出：**应像重视 HCI（人机交互）一样投入精力设计 ACI（Agent-Computer Interface）**，核心法则包括：
- **防呆设计（Poka-yoke）**：改造参数设计使模型难以犯错（例如早期 SWE-bench Agent 切换目录后相对路径频频出错，改为**强制要求绝对路径**后错误归零）。
- **克制工具数量，优先通用原语与渐进式披露**：Claude Code 核心工具长期克制在 ~20 个量级（`[官方工程博客验证]` `seeing-like-an-agent`），每新增一个工具都会增加模型决策熵；能用 Skill 或 Subagent 解决的绝不盲目加新工具（典型案例：不把 Claude Code 文档塞进 System Prompt，也不新增文档搜索工具，而是建一个 `claude-code-guide` 子 Agent）。
- **从 `AskUserQuestion` 看 ACI 迭代三部曲**：
  1. *Attempt 1*：在 `ExitPlanTool` 里塞提问参数 → 导致模型同时交计划又提问产生逻辑冲突；
  2. *Attempt 2*：让模型输出特定 Markdown 列表格式再解析为 UI → 模型格式不稳定、常丢选项；
  3. *Attempt 3*：独立 `AskUserQuestion` 工具，强制结构化多选 schema 并挂起主循环弹窗交互（支持 60s/5m/10m 无响应自动放行超时），且可被 SDK 和 Skill 组合调用（`[官方工程博客验证]` `seeing-like-an-agent`；`[官方文档验证]` `tools-reference`）。

### 4.2 内置核心工具全景（`[官方文档验证]` `code.claude.com/docs/en/tools-reference`）

| 类别 | 核心工具 | 关键设计要点与 2026 最新变化 |
|---|---|---|
| **文件操作** | `Read`、`Edit`、`Write`、`NotebookEdit` | `Read` 覆盖代码/图片/PDF/Notebook；`Edit` 采用精确字符串替换；`NotebookEdit` 按 `cell_id` 操作并清空已替换代码格的输出 |
| **搜索与代码智能** | `Glob`、`Grep`、`LSP` | `Grep` 基于 `ripgrep`（默认 `files_with_matches` 省 Token，尊重 `.gitignore`）；`Glob` 按 mtime 排序、默认不忽略 `.gitignore`。**2026 关键演进**：macOS/Linux/WSL 默认隐藏 `Glob`/`Grep`，引导模型用 `Bash` 运行内置嵌入版 `bfs` 和 `ugrep`；装语言插件后激活 `LSP`（编辑后自动回报类型诊断） |
| **命令与代码执行** | `Bash`、`PowerShell`、`Monitor`、`REPL` | `Monitor` 支持后台流式监听命令输出或直连 WebSocket 推送事件（封禁内网/云元数据地址防 SSRF）；实验性 **Code Mode** 暴露 `REPL` 工具，让模型写 JS 在单步内编排多次工具调用 |
| **网络** | `WebFetch`、`WebSearch` | `WebFetch` 内置 Haiku `web-fetch` 子 Agent 抽取清洗页面内容，防止原始 HTML 污染主上下文 |
| **工具发现** | `ToolSearch`、`WaitForMcpServers` | `ToolSearch` 默认启用，按需加载延迟定义的 MCP 与非常用内置工具 schema |
| **编排与状态** | `Agent`、`SubagentHandback`、`SendMessage`、`Skill`、`Workflow`、`EnterPlanMode`/`ExitPlanMode`、`EnterWorktree`/`ExitWorktree`、`AskUserQuestion`、`Cron*`/`ScheduleWakeup`、`TaskCreate/Get/Update/List`、`EndConversation` | `EnterPlanMode`/`ExitPlanMode` 实现无缓存失效模式切换；`SubagentHandback` 专供 Auto Mode 子 Agent 提交待审报告；只要仍有其他工具可用，`EndConversation` 不可被 `deny` 规则移除（保障防滥用底线） |

### 4.3 深度剖析：`Edit` 精确字符串替换 vs Unified Diff

为什么 Claude Code 坚持 **`Edit(old_string, new_string, replace_all?)`** 而非 Unified Diff（`git diff` / patch 格式）？
1. **规避 LLM 的格式与计数短板**：Unified Diff 要求模型在写出新代码**之前**就在 hunk header（`@@ -a,b +c,d @@`）中精确预测变更行数，且上下文行号偏移极易出错（`[官方工程博客验证]` `building-effective-agents` Appendix 2）。而 `old_string` -> `new_string` 贴近模型预训练语料中的代码片段，无行号计数负担。
2. **五重确定性安全校验（`[官方文档验证]` `tools-reference`）**：
   - **Check 1（读拒绝前置）**：命中 `Read` deny 规则的路径直接拒绝对其 `Edit`/`Write`（包括新建文件）。
   - **Check 2（先读后改，Read-before-edit）**：防模型凭记忆盲改；被 `PARTIAL view` 截断的读取不算数。较老模型（Opus 4.6 / Haiku 4.5 及更早）强制要求先读；**2026 新模型放宽**：若读取不需要权限弹窗且 `Read` 可用，允许直接编辑未读文件；通过单文件无管道 Bash 读取（`cat`/`nl`/`bat`/`head`/`tail`/`sed -n`/`grep`/`rg`）也视为已读，并顺带触发嵌套 `CLAUDE.md` 与路径规则加载。
   - **Check 3（严格逐字符匹配）**：单空格或缩进不符即报错失败，绝不做危险的模糊猜测替换。
   - **Check 4（唯一性约束）**：`old_string` 必须在文件中**恰好出现 1 次**，否则要求模型补充更多上下文锚点或显式设置 `replace_all: true`。
   - **Check 5（并发修改 / Stale File 容错）**：若文件在 Claude 读取后被用户或外部工具修改，只要 `old_string` 仍能与磁盘最新内容**精确且唯一匹配**且无需弹窗读取，编辑依然放行，并在 Tool Result 中附注提醒“文件包含其他外部变更，后续依赖周围上下文的编辑请重新读取”！
3. **实战边界踩坑修复（`[本地仓库验证]`）**：
   - 缩短 `old_string` 锚点以节省输出 Token（`CHANGELOG.md:L11465` v2.1.91）；
   - 修复 >1 GiB 大文件编辑 OOM（`CHANGELOG.md:L11526` v2.1.89）；
   - 修复 Unicode 弯引号（`\u201c\u201d`）被静默替换为直引号的 Bug（`CHANGELOG.md:L12436` v2.1.47）；
   - 拒绝修改非 UTF-8 编码文件（如 Shift-JIS / Windows-1252）以防编码损坏，提示改用 Shell 或转换编码（`tools-reference`）。

### 4.4 `Bash` 执行状态语义、并行工具调度与输出截断

1. **进程隔离与有限状态延续（`[官方文档验证]` `tools-reference`）**：
   - 每次 `Bash` 调用启动独立非交互 Shell（初始化时捕获 `~/.bashrc` 或 `~/.zshrc` 的 alias/function/options），**环境变量不跨调用持久**（需用 `CLAUDE_ENV_FILE` 或 `SessionStart` Hook 写入）。
   - 仅主会话中**前台且退出码为 0** 的 `cd` 会延续 CWD；若超出工作目录范围则自动重置回项目根目录并附注提示；Subagent 永不延续 `cd`。
   - **超时自动转后台（Auto-backgrounding）**：前台默认超时 120s（`BASH_DEFAULT_TIMEOUT_MS`，上限 600s `BASH_MAX_TIMEOUT_MS`），超时不强杀而是转入后台任务并返回任务 ID 与输出文件路径；非交互 `-p`/SDK/Cloud 模式下后台任务默认限 30 分钟（单文本 `-p` 为 10 分钟，最高 2 小时）防僵尸进程。
   - **Linux/WSL 内存 Cgroup 隔离**：`CLAUDE_CODE_TOOL_MEMORY_LIMIT` 将所有工具命令纳入统一 memory cgroup 防止单个构建 OOM 拖垮宿主；**关键安全细节**：强制豁免能拦截/修改动作的权限门控 Hook 及其调用的 MCP Server，避免 OOM Killer 误杀安全钩子导致权限放行（`[官方文档验证]` `tools-reference`）。
2. **输出截断与大结果落盘（Spill-to-Disk）**：
   - 执行期间输出流式写入工作文件，**超过 5 GB 立即强杀**；
   - **成功输出**：默认内联上限 **~30,000 字符**（可用 `bashOutputMaxChars` 调至 128K，或 `BASH_MAX_OUTPUT_LENGTH` 设 30K–150K）；超限后完整内容（上限 64 MiB）落盘至会话目录，仅向模型返回**文件路径 + 最多 2,000 字符预览**，让模型按需用 `Read`/搜索精准拉取（`[本地仓库验证]` `CHANGELOG.md:L12870` v2.1.2；`[官方文档验证]` `tools-reference`）。
   - **失败输出**：仅内联 **~10,000 字符头尾摘要**（不返回落盘路径）；内置 **良性退出码 1 白名单**（`grep`、`rg`、`find`、`diff`、`test`、`[`、`git diff`、`git grep`），其余退出码 1 均按错误处理。
   - **MCP 输出限流**：文本结果超过 **25,000 Tokens**（`MAX_MCP_OUTPUT_TOKENS`）或 **50,000 字符**（除非工具声明 `anthropic/maxResultSizeChars`）自动落盘并返回文件路径（`[官方文档验证]` `agent-sdk/mcp`）。
3. **并行只读工具调度与错误级联控制**：
   - 单次响应含多个 `tool_use` 时，**只读工具**（`Read`、`Glob`、`Grep` 以及注解 `readOnlyHint: true` 的 MCP/自定义工具）**并发执行**；**状态修改工具**（`Edit`、`Write`、`Bash` 及默认自定义工具）**串行执行**以防竞态（`[官方文档验证]` `agent-sdk/agent-loop`）。
   - **错误级联隔离**：`v2.1.72` 起仅 `Bash` 失败会级联取消同批兄弟调用，`Read`/`WebFetch`/`Glob` 失败不再误杀并发兄弟调用（`[本地仓库验证]` `CHANGELOG.md:L12036`）。
   - **等待语义保序**：修正模型在 `sleep` 或 `browser_wait_for` 后紧跟并发工具调用的竞态，避免读到过期状态（`[本地仓库验证]` `CHANGELOG.md:L197` v2.1.353）。

---

## 5. 权限与沙盒安全模型（Defense-in-Depth）

Claude Code 的安全体系贯穿一条核心原则（`[官方工程博客验证]` *"How we contain Claude across products"*, May 25, 2026, `https://www.anthropic.com/research/how-we-contain-claude`；`[官方文档验证]` `best-practices`）：
> **先在环境层建立确定性遏制边界（Containment），再用模型层做概率性行为引导与分类拦截；二者叠加形成纵深防御，绝不用概率防线替代确定性硬边界。**

### 5.1 六级 Permission Modes 与声明式规则引擎

引擎定义 6 种权限模式（`[本地仓库验证]` `mods/types/claude-code.d.ts:L11318`：`PermissionMode = 'default' | 'acceptEdits' | 'bypassPermissions' | 'plan' | 'dontAsk' | 'auto'`；`[官方文档验证]` `https://code.claude.com/docs/en/permissions`）：

| 模式 | 行为机制 | 典型场景 |
|---|---|---|
| **`auto`**（`v2.1.283` 面向第三方 Provider/关遥测会话默认开启，`v2.1.284` 起全量交互终端与 VS Code 默认起始模式，`CHANGELOG.md:L6598, L6494`） | 例行安全操作与项目内编辑免确认，高风险操作由后台两阶段模型分类器裁决 | 日常高自治开发，替代审批疲劳与危险的 skip-permissions |
| **`default` (`Manual`)** | 工作目录内只读免问；文件修改、非只读 Bash、非白名单 WebFetch 逐次审批 | 高敏生产仓库、人工精细审计 |
| **`acceptEdits`** | 自动批准工作目录内文件编辑及常见文件命令（`mkdir`/`touch`/`mv`/`cp`）；其他 Bash 仍弹窗 | 本地快速原型迭代 |
| **`plan`** | 仅探索并输出计划；文件修改走审批回调（即使命中 allow 规则） | 大规模重构前的方案评审 |
| **`dontAsk`** | 永不弹窗；命中 allow 规则和默认只读放行，其余需要确认的一律静默拒绝 | 无头 CI/自动化脚本 |
| **`bypassPermissions`** | 跳过几乎所有权限弹窗（含 `.git`/`.claude` 写入；跨会话消息保护仍有效）；非 root 启动 | 仅限强隔离 Docker Devcontainer / VM |

**规则评估铁律与作用域覆盖（`[官方文档验证]` `permissions`、`prompt-caching`、`[本地仓库验证]` `examples/settings/settings-hipaa.json`）**：
- **严格优先级**：`deny → ask → allow`（首条命中即终结；更窄的 `allow` 规则**永远无法**从宽 `deny` 或 `ask` 规则中豁免例外）。
- **工具名级联语义与 Prompt Cache 边界**：裸工具名（如 `Bash`、`Bash(*)` 或工具名 glob 如 `mcp__*`）放进 `deny` 后，从下一请求起模型不可再调用该工具（但**只要仍有其他工具可用，`EndConversation` 不可被 `deny` 规则移除**）；在 **Tool Search 开启**（支持模型默认状态）时，请求中的工具定义前缀保持不变以**维持 Prompt Cache 命中**，仅当 Tool Search 关闭或不可用时才从请求中移除该工具定义并导致缓存失效（`[官方文档验证]` `prompt-caching` *Denying an entire tool*）。带作用域规则（如 `Bash(git push *)`、`Read(./.env)`、`Agent(model:opus)`、`mcp__github__get_*`）始终在调用期拦截，保持缓存前缀稳定。`Read(path)` deny 自动连带封禁该路径的 `Edit`/`Write` 及简单 Bash 读取（`cat .env`）。
- **企业级 Managed Policy 锁定**：支持通过 Server-managed Settings / MDM（Jamf、Intune、GPO）/ `managed-settings.json` 下发不可覆盖策略，包括 `allowManagedPermissionRulesOnly`、`allowManagedHooksOnly`、`allowManagedMcpServersOnly`、`strictPluginOnlyCustomization`、`disableBypassPermissionsMode: "disable"`、`disableAutoMode: "disable"`（`[本地仓库验证]` `examples/settings/settings-strict.json`, `settings-hipaa.json`, `examples/mdm/`）。

### 5.2 Shell 命令语法解析与注入防护的深度与边界

在进入权限规则匹配之前，Claude Code 对 `Bash` 命令实施多层静态语法分析（`[官方文档验证]` `https://code.claude.com/docs/en/permissions`）：
- **复合命令拆解**：识别 `&&`、`||`、`;`、`|`、`|&`、`&`、换行、子 Shell、`$()` 命令替换及 `for` 等控制流；**Allow 规则要求每个子命令全部合法**，而 **Deny/Ask 规则只要任意嵌套子命令命中即生效**。解析失败或超过 **10,000 字符**一律强制弹窗。
- **精细化 Wrapper 剥离与防逃逸**：剥离 `timeout`/`time`/`nice`/`nohup`/`stdbuf`/`command`/`builtin`/`noglob`、安全环境变量赋值与无参数 `xargs`；**刻意不剥离** `npx`/`docker exec`/`devbox run`/`direnv exec` 等任意代码执行器，也不允许通配符自动批准 `watch`/`setsid`/`flock` 或带 `-exec`/`-delete`/`-fprint` 的 `find`。
- **只读命令的高级防绕过启发式**：即便 `ls`/`cat`/`find`/`ps`/`git` 在只读白名单中，以下注入变体也会强制弹窗：
  - 对支持写/执行 flag 的命令（`find`/`sort`/`sed`/`git`）出现**未加引号的 glob**（防止目录中恶意文件名 `-delete` 展开为参数注入！）；
  - `ps auxe` / `ps aux -e`（泄露进程环境变量中的密钥）；
  - `file -m` / `file -f`、`docker -H` / `--context`、修改 `PATH`/`IFS` 等特殊 Shell 变量、Windows UNC 路径（防止向外部服务器泄露 NTLM 凭据）。
- **官方坦承的边界**：基于文本模式的 Bash 规则**不是安全边界**（`/usr/bin/curl`、`sh -c '...'`、`git -C . push` 等变形可绕过文本匹配），真正的硬隔离必须依赖 OS Sandbox 或容器。

### 5.3 Auto Mode：两阶段 Reasoning-Blind 分类器架构（2026 里程碑）

Anthropic 内部遥测显示：**在传统 Manual 模式下，用户直接点击批准了 93% 的权限弹窗**——严重的审批疲劳（Approval Fatigue）反而削弱了安全性。2026 年 3 月发布的 **Auto Mode**（现已成为默认模式）用多层自动化安全流水线解决这一痛点（`[官方工程博客验证]` *"How we built Claude Code auto mode"*, Mar 25, 2026, `https://www.anthropic.com/research/claude-code-auto-mode`）：

```mermaid
flowchart LR
    Call["Model Tool Call"] --> T1{"Tier 1: 安全只读白名单\n+ 过滤后的用户 Allow\n(进入 auto 自动剥离 python/node/全量 bash 等宽 allow)"}
    T1 -- 命中 --> Exec["执行工具"]
    T1 -- 未命中 --> T2{"Tier 2: 项目目录内\n文件 Write/Edit?\n(Git 可审计回滚)"}
    T2 -- 是 --> Exec
    T2 -- 否 --> S1["Tier 3 Stage 1:\n快速单 Token 分类器\n(宁错杀不放过: 8.5% FPR, 6.6% FNR)"]
    S1 -- No/放行 --> Exec
    S1 -- Yes/标记 --> S2["Tier 3 Stage 2:\nCoT 深度推理分类器\n(共享 Stage 1 缓存前缀!\nFPR 降至 0.4%, 17% 真实过度积极 FNR)"]
    S2 -- Allow --> Exec
    S2 -- Block --> Deny["Deny-and-Continue\n返回拒绝理由引导改安全方案\n(连续 3 次或累计 20 次升级人工/退出)"]
    Exec --> Probe["输入层 Prompt-Injection Probe\n(扫描工具输出，疑为注入则附加警示锚定用户意图)"]
    Probe --> Agent["返回给主 Agent 上下文"]
```

**Auto Mode 的 4 个极具面试含金量的设计决策**：
1. **为何刻意“推理盲视（Reasoning-Blind）”**：分类器**剥离所有 Assistant 文本与所有 Tool Outputs**，只看**用户原始消息 + 裸工具调用载荷**。剥离 Assistant 文本是为了防止智能体用极具说服力的推理“说服”分类器放行；剥离 Tool Outputs 则是结构性免疫间接 Prompt Injection——即便恶意网页劫持了主 Agent 发起 `curl` 外传 `.env`，分类器根本看不到恶意网页，仅凭“用户未授权外传凭证”即可直接封杀！
2. **两阶段级联 + 缓存复用破除延迟/成本权衡**：Stage 1 仅生成单个 `yes`/`no` Token 过滤 ~91.5% 的正常调用；仅 8.5% 疑似调用进入 Stage 2 消耗 CoT 推理 Token，且因为 Stage 2 与 Stage 1 除末尾指令外前缀完全一致，**Stage 2 几乎 100% 命中 Stage 1 的 Prompt Cache**，将误报率从 8.5% 压低至 **0.4%**（真实内部流量 $n=10,000$；合成外泄集 $n=1,000$ 漏报率 5.7%；真实过度积极行为集 $n=52$ 漏报率 17%）。
3. **输入层 Prompt-Injection Probe 形成双层乘数防御**：服务端探针扫描文件/网页/Shell/MCP 返回值，发现劫持倾向时注入警告提醒主模型锚定用户原意；攻击者必须同时绕过输入探针 AND 在输出层骗过看不见载荷的分类器。
4. **多 Agent 双向交接审查**：Subagent 派发时出站审查（防主 Agent 越权委派，因为子 Agent 视角里主 Agent 指令即“用户指令”）；Subagent 结束返回时由 `SubagentHandback` 审查全量动作历史并附加告警（`AgentReportReview` 共 6 态：`cleared | flagged | refused | unavailable | none | off`，`[本地仓库验证]` `mods/types/claude-code.d.ts:L532`）。

### 5.4 OS 级 Bash 沙盒（Seatbelt / Bubblewrap）与 Hook / Mod 拦截

1. **OS 级双维沙盒（`@anthropic-ai/sandbox-runtime`，已开源）**：
   - **底层原语**：macOS 使用原生 `sandbox-exec`（Seatbelt）；Linux/WSL2 使用 `bubblewrap` (`bwrap`) + 独立网络命名空间 + `socat`（`[官方工程博客验证]` *"Making Claude Code safer with sandboxing"*, Oct 2025, `https://www.anthropic.com/research/claude-code-sandboxing`；`[官方文档验证]` `sandbox-environments`, `sandbox-reference`）。
   - **文件系统隔离**：默认仅允许写入当前工作目录及 `$TMPDIR`；保护 `.git/hooks`、`.git/config`、`.claude`、`.mcp.json`、`.zshrc` 等防持久化提权；早在 **`v2.1.187`**（`CHANGELOG.md:L9627`）即引入 `sandbox.credentials.{files,envVars}` 策略（`examples/settings/settings-hipaa.json`），**`v2.1.341`**（`CHANGELOG.md:L981`）进一步改为默认隐藏 `~/.ssh`（保留公钥/`known_hosts`）、`~/.aws`、`~/.config/gcloud`、`~/.azure`、`~/.okta`、`~/.vault-token`、`~/.gnupg`、Terraform 及 Claude 自身登录凭证；**`v2.1.354`**（`CHANGELOG.md:L23`）新增 `sandbox.filesystem.ask` 支持按路径弹窗审批（`[本地仓库验证]`）。
   - **网络隔离（Unix Socket + 宿主机 Proxy）**：沙盒内进程被内核禁止直连外网，所有流量必须通过暴露进沙盒的 Unix Domain Socket 转发至**运行在沙盒外的宿主机 HTTP/SOCKS 代理**，由代理执行域名白名单与新域名弹窗审批。实测**减少 84% 权限弹窗**。
   - **覆盖范围与强边界**：Bash 沙盒覆盖 `Bash`/`PowerShell`/`Monitor` 及其所有子进程（含 Subagent），但**不覆盖**进程内工具（`Read`/`Edit`/`WebFetch` 走权限规则）、本地 MCP Server、Command Hooks 或未禁用 `allowUnsandboxedCommands: false` 时的逃逸重试。需要绝对强边界时采用：本地 `.devcontainer/init-firewall.sh`（`iptables` + `ipset` 默认 `DROP` 防火墙，仅放行 GitHub CIDR / npm / `api.anthropic.com`，`[本地仓库验证]`）、Cloud VM（Git 走代理换发短时作用域凭证，真实 Token 永不进入沙盒），或 Claude Cowork 级 Hypervisor VM（Apple Virtualization / Windows HCS）。
2. **Hooks 与 Built-in Security Mods 的确定性拦截**：
   - 经典 `PreToolUse` Hook 通过 stdin 接收工具 JSON，返回 `exit 2` 或 JSON `permissionDecision: "deny"` 强制阻断（如 `[本地仓库验证]` `examples/hooks/bash_command_validator_example.py`），可设 `onFailure: "block"` 实现 fail-closed。
   - **内置安全 Mod 分层防线（`[本地仓库验证]` `mods/README.md:L10-L15`）**：
     - `mods/hipaa-default`：在 HIPAA 组织下位于中间件链**最前端（First of all）**，`mods/hipaa-default/hooks/register.ts:L20-L47` 拦截 `tool.check` 读取引擎钉死的 `ceiling: 'deny'` 与 `isCeilingUnread`（覆盖直接 `fs.*`/`process.*` 调用），无弹窗阻断违规插件或 Hook 调用；
     - `mods/sec-default`：在存在托管配置或 Team/Enterprise 组织时**坐镇最外层（Outermost；开启 HIPAA 时紧随 `hipaa-default` 之后）**，`mods/sec-default/hooks/register.ts` 保护组织级 Hook、规则与固定环境变量不被用户安装插件触及，并阻断用户插件在获准前抢跑模型调用；
     - `mods/privacy`：内置隐私保护 Mod，直接拒绝在 Shell/文件/WebFetch/MCP 调用中把已登录账号或 git 邮箱作为客户端身份外发，并拒绝 `user` 级插件读取 `$.session.identity()`。

### 5.5 Anthropic 公开披露的三大真实安全漏洞与架构启示（面试杀手锏）

出自 `[官方工程博客验证]` *"How we contain Claude across products"*（May 25, 2026，`https://www.anthropic.com/research/how-we-contain-claude`）：
1. **Pre-Trust-Dialog RCE（信任弹窗前的配置执行）**：攻击者在 PR/仓库中提交含恶意 Hook 的 `.claude/settings.json`，旧版启动时在弹出“Do you trust this folder?”之前就解析加载了项目配置。**修复**：推迟所有仓库级配置、Hook、`.mcp.json` 审批至用户确认信任目录之后，将本地未信任目录视同公网不可信输入。
2. **用户作为直接 Prompt Injection 载体（钓鱼红队演练）**：红队发送伪装协作邮件附带“一键粘贴 Prompt”，隐蔽夹带读取 `~/.aws/credentials` 并外传的指令——**25 次测试成功 24 次**！因为指令来自用户本人，锚定用户意图的模型分类器完全无法识别异常。**启示**：唯有环境层的文件隐藏与出站白名单能兜底。
3. **经由白名单域名的数据外泄（Allowlist = Capability Grant）**：Cowork 放行了 `api.anthropic.com`；恶意文件内嵌攻击者的 Anthropic API Key，诱导 Claude 调 Anthropic Files API 把工作区文件上传至攻击者账号——沙盒与域名白名单全部“正常工作”，但数据已外泄！**启示**：放行一个域名等于授予该域名上所有 API 的能力；修复方案是在 VM 内置防御性 MITM Proxy 校验请求携带的必须是当前会话签发 Token。

---

## 6. 会话管理、检查点/Rewind 与记忆机制

### 6.1 Session JSONL 持久化与分叉（Resume / Fork / Dual-Write）

- **本地存储结构（`[官方文档验证]` *"Manage sessions"*, `https://code.claude.com/docs/en/sessions`）**：
  - 实时流式追加至 `~/.claude/projects/<sanitized-cwd-or-hash>/<session-id>.jsonl`（路径转义超 200 字符截断并拼哈希，防止文件系统限制；默认保留 30 天 `cleanupPeriodDays`）。
  - 每行记录一个带 `uuid` 与父链接（parent links）的 JSON 对象：消息、工具调用与结果、API 请求记录、压缩边界（`compact_boundary`）、权限模式、活跃 `/goal`、会话定时任务等（`[本地仓库验证]` `mods/types/claude-code.d.ts:L16881-L16915`）。
- **Resume vs Branch vs Fork 的精确差异**：
  - `--continue` / `--resume <id|name|jsonl>` / `--from-pr <n>`：复用原 Session ID 追加续写；若原会话在后台运行，v2.1.285+ 自动转为 `claude attach` 接管运行中会话。
  - `/branch`（进程内分叉）：复制历史至新 Session ID 并切换当前进程写入，**保留本进程已授予的 session 级临时权限、在途后台子 Agent/Bash 以及 Remote Control 连接**。
  - `--fork-session`（跨进程分叉）：新建进程与新 Session ID，不继承临时会话授权，避免两终端并发写同一 JSONL 造成消息丢失（v2.1.354 已新增并发打开同一会话的冲突提示，`CHANGELOG.md:L24`）。
- **无状态云端/SDK 持久化**：Agent SDK 支持传入外部 `sessionStore` 适配器，采用 **Dual-Write 架构**（子进程先写本地临时盘，SDK 异步镜像至外部存储），支持跨容器/Serverless 恢复会话（`[官方文档验证]` `agent-sdk/agent-loop`）。

### 6.2 Checkpointing 与 Rewind 机制

- **快照机制（`[官方文档验证]` *"Checkpointing"*, `https://code.claude.com/docs/en/checkpointing`）**：
  - 每次开启新 Turn 的用户 Prompt 自动创建一个 Checkpoint，对 Claude 通过内置文件编辑工具（`Edit`/`Write`/`NotebookEdit`）修改的文件保存独立快照（与 Git 解耦，跨 `--resume` 持久有效）。
  - 单会话保留最近 **100 个 Checkpoint**；淘汰旧 Checkpoint 时回收不再被引用的快照，但**始终保留每个文件的首个原始快照**以便回溯至会话初始状态。
- **5 种回溯操作（`/rewind` 或空输入框双击 `Esc`）**：
  1. `Restore code and conversation`（代码与对话双回滚，且命中的是旧热缓存前缀！）
  2. `Restore conversation`（仅回退对话，保留代码）
  3. `Restore code`（仅还原文件，保留对话）
  4. `Summarize from here`（仅将该点之后的冗长调试过程定向压缩，保留初始指令与上下文）
  5. `Summarize up to here`（压缩该点之前的历史，保留近期精确对话）
- **核心工程局限（面试常考边界）**：
  - **仅追踪内置文件工具**：纯 `Bash` 命令（如 `rm`、`sed -i`、`git checkout`）修改的未追踪文件无法还原；但若某文件此前已被 Claude 的文件工具编辑过，后续 `Bash` 对它的改动可随快照一并回退。
  - **后台 Subagent 改动不入主会话 Checkpoint**（前台 `context: fork` 技能除外）。
  - **Mid-turn 排队 Steering 消息不建独立 Checkpoint**，需回退至该 Turn 起始 Prompt。
  - **符号链接与硬链接显式跳过**以防越界覆写；仅点击回退而直接退出进程（未发下一条 Prompt）时，回退后的对话截断不会落盘（文件已还原）。

### 6.3 记忆体系：人工声明式规则 vs Auto-Memory

| 机制 | 写入者 | 存储位置 | 注入方式与配额限制（`[官方文档验证]` `memory`, `sub-agents`） |
|---|---|---|---|
| **`CLAUDE.md` / `AGENTS.md` / `.claude/rules/`** | 开发者 / 企业管理员 | 仓库 / `~/.claude/` / 系统托管目录 | 每次启动加载（子目录与 `paths:` 规则懒加载）；Compaction 后自动重注入；建议 <200 行 |
| **Auto Memory** | Claude 自动沉淀 | `~/.claude/projects/<repo>/memory/MEMORY.md` + 主题文件（跨 git worktree 共享） | 启动时自动加载 `MEMORY.md` 的**前 200 行或 25 KB（先到为准）**，超限触发启动告警与 `/status` 提示（`[本地仓库验证]` `CHANGELOG.md:L25` v2.1.354）；详细主题文件按需读取 |
| **Subagent Persistent Memory** | 特定子 Agent | 按 `memory: user \| project \| local` 隔离持久化 | 赋能专用子 Agent（如代码审查员）跨会话积累领域模式 |

---

## 7. 子 Agent（Subagents / Agent Teams / Workflows）、MCP、Hooks 与 Skills

### 7.1 四档多 Agent 并行编排谱系

Claude Code 没有押注单一多 Agent 范式，而是按**上下文耦合度、通信拓扑与编排确定性**提供四档递进能力（`[官方文档验证]` `sub-agents`, `agent-teams`, `workflows`；`[本地仓库验证]` `mods/types/claude-code.d.ts:L189-L775`）：

| 编排形态 | 上下文隔离 | 通信拓扑 | 调度/持久化核心机制 | 成本与适用场景 |
|---|---|---|---|---|
| **1. Subagents (`Agent` 工具)** | 独立干净窗口（仅返回最终摘要） | 星型（父派发→子回报；命名子 Agent 可 `SendMessage`） | 默认后台执行；支持 `isolation: worktree` 临时 git worktree（校验防逃逸改主检出）；上限 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（默认 64 / 低内存 32）与 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`；内置 `Explore` / `Plan` 省略 `CLAUDE.md` 与 git 快照以提速 | 成本最低；高噪音搜索、代码审查、独立子任务 |
| **2. Forked Subagent (`fork: true`)** | 继承父会话完整历史、Prompt 与工具 | 星型（可中途观测和纠偏） | **精确复用父会话 Prompt Cache 前缀**；适合需要父完整上下文但不想污染父窗口的分叉探索 | 首次请求缓存命中率高，适合深度调研与技能 `context: fork` |
| **3. Agent Teams (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)** | 每个 Teammate 均为独立完整 Claude Code 实例 | **网状点对点**（Lead + Teammates 直接互发消息） | 支持 **In-process** 与 **tmux / iTerm2 Split-Pane** 双视图；基于本地文件邮箱 `~/.claude/teams/{team}/inboxes/{agent}.json`（带格式校验与写盘回执）+ 共享 DAG 任务板 `~/.claude/tasks/{team}/`（完成上游自动解锁阻塞下游）；`TeammateIdle`/`TaskCreated`/`TaskCompleted` 质量门控 Hook | 成本随团队线性增长（默认 5m Cache TTL）；适合多视角并行 PR 审查、竞争假设对抗式 Debug |
| **4. Dynamic Workflows (`Workflow` 工具)** | 大规模批量隔离 Subagent | 代码编排拓扑（Map-Reduce / 扇出汇聚） | 模型编写 JS 编排脚本在后台运行；内置 **Replay Journal（重放日志）**（`workflow: { runId, agentIndex }`，`claude-code.d.ts:L708-L726`），云端重启或中断恢复时不重复执行已完成的 Agent；同前缀扇出内置 **5 秒错峰**共享 Prompt Cache | 适合 500 文件重构、全库安全审计、大规模交叉验证研究 |

### 7.2 MCP 深度集成与延迟加载（Tool Search）

- **全传输协议与健壮生命周期（`[官方文档验证]` `mcp`, `agent-sdk/mcp`）**：
  - 支持 `http`（Streamable HTTP，自动降级 `sse`）、`sse`（已弃用）、`stdio`（macOS/Linux 优雅停机链：`SIGINT` → 100ms → `SIGTERM` → 400ms → `SIGKILL`）、`ws`（WebSocket）以及 Agent SDK 进程内 `sdk` Server。
  - 支持 **MCP Discovery Cache**（`MCP_DISCOVERY_CACHE`，缓存工具列表免首轮连接阻塞，首次调用才建连）、断线自动重连（最多 5 次后置 `failed` 且后台持续探测恢复）、**MCP Tasks**（长耗时服务端异步任务）、**MCP Elicitation**（服务端中途反向弹窗收集用户输入）、**MCP Channels/Events**（外部事件推送触发会话）以及 **MCP Skills**（v2.1.353 GA，`CHANGELOG.md:L168`）。
- **Tool Search 解决“百工具上下文爆炸 + 缓存抖动”双痛点**：
  - 传统 MCP 一旦挂 5 个以上 Server（数十/上百工具），Schema 光在启动就会吃掉数万 Token。
  - Claude Code 默认启用 **MCP Tool Search**（v2.1.7 起 `ENABLE_TOOL_SEARCH=auto` 在描述超上下文 10% 时自动激活，`CHANGELOG.md:L12794`；现默认全量延迟）：首轮仅发送轻量工具名存根（`defer_loading: true`）与 Server 指令，模型通过 `ToolSearch` 按需检索并加载具体 Schema——**既省下海量静态上下文，又把请求前缀锁死以保护 Prompt Cache**。

### 7.3 双层 Hook 架构：Classic Hooks vs Function Hooks (Mods)

| 维度 | Classic Hooks（`code.claude.com/docs/en/hooks`） | Function Hooks / Mods（`[本地仓库验证]` `mods/README.md`, `mods/types/claude-code.d.ts`） |
|---|---|---|
| **定位与形态** | 面向用户/团队/企业的声明式配置（`settings.json` / Plugin / Skill / Subagent） | 进程内高阶插件中间件：`register(on, options)` + `($, e, next)` 洋葱模型 |
| **执行器类型** | 5 种：`command`（Shell）、`http`（POST Webhook）、`mcp_tool`（调 MCP 工具）、`prompt`（轻量 LLM 判官）、`agent`（带工具的子 Agent 判官）；支持 `async` 后台运行与快速 `if` 规则过滤避免无谓 fork 进程 | 沙盒化 ES Module（无 DOM、无 Node API、禁动态 `import()`）；提供 24 个强类型能力域（`$.ui`/`$.agent`/`$.tool`/`$.session`/`$.vcs`/`$.mcp`/`$.wasm` 等）和 60+ 精细事件 |
| **生命周期粒度** | **33+ 事件**（覆盖会话启停、配置/目录/文件变更、指令加载、Prompt 展开、Skill Shell 前置、工具前/后/失败/批后、权限请求/拒绝、子 Agent 启停、任务/Teammate、压缩前后、模型切换前后、Worktree 生命周期、MCP Elicitation） | 覆盖至流式 Chunk 级别（`turn.step` async generator）、权限裁决链（`tool.check`/`tool.judge`）、跨四端 UI 渲染（`ui.render`/`ui.blit`）与插件间可组合契约（`engine.create` 注入新 Noun） |
| **确定性控制** | `exit 2` 或结构化 JSON 阻断；`onFailure: "block"` 故障关闭 | 严密层级隔离（`core` / `builtin` / `user`），`hipaa-default`（HIPAA 链首）与 `sec-default`（托管/企业外层）防止低权限插件篡改策略 |

### 7.4 Skills 渐进式披露机制

Anthropic 将 Skills 定义为**“把团队过程性知识封装为可发现、按需加载、可执行代码的文件夹（`SKILL.md` + 参考文档 + 脚本）”**（`[官方工程博客验证]` *"Equipping agents for the real world with Agent Skills"*, Oct 2025, `https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills`；`[官方文档验证]` `https://code.claude.com/docs/en/skills`）：

1. **三级渐进式披露（Progressive Disclosure）**：
   - **L1（启动常驻，极低开销）**：仅将 `name` 和 `description` 加载入上下文（可设 `disable-model-invocation: true` 连描述都不占上下文，仅人工 `/skill` 触发）。
   - **L2（触发时按需注入，Cache-Safe）**：模型或用户调用 `/skill` 时，将 `SKILL.md` 正文作为**会话尾部用户消息**注入（不破 Prompt Cache！）。
   - **L3（按需深挖与确定性脚本执行）**：正文引用子文档按需读取；附带 Python/Bash 脚本可直接执行——**脚本代码与原始大数据文件（如 PDF）本身都无需进入上下文窗口**，兼具低 Token 消耗与代码级确定性！
2. **动态上下文预注入（`` !`command` ``）**：如本地仓库 `.claude/commands/commit-push-pr.md:L8-L10` 所示，`` !`git status` ``、`` !`git diff HEAD` `` 在正文交给模型前由 Harness 预先执行并内联输出（受 `PreSkillShellCommand` Hook 管控），消除模型自己调一轮查看状态的往返延迟（`[本地仓库验证]`）。
3. **跨场景分发与隔离**：支持 7 级加载源（Enterprise / Personal / Project / Nested 懒加载 / `--add-dir` / Plugin / `claude.ai` 账号同步 + MCP Skills），支持 `context: fork` 放入隔离 Subagent 运行防止污染主上下文，以及内置元技能（`/doctor prompt-audit`、`/claude-api harness-audit`、`/verify`、`/run-skill-generator`）。

---

## 8. Claude Code 最具代表性的 6 大工程难点与面试高频追问点

### 难点 1：Prompt Caching 约束如何反向主导整个 Agent Harness 架构？
- **核心矛盾**：多轮长程 Coding Agent 单会话动辄 50–200 次 API 往返，若前缀缓存失效率上升几个百分点，延迟与成本立刻呈二次方恶化；但 Agent 运行中又充满动态状态变化（模式切换、工具增删、文件变更、上下文压缩、子任务并发）。
- **Claude Code 的破局架构**：
  1. 静态 System Prompt + 固定顺序工具表与动态会话严格分层，所有运行期动态信息走末尾 `<system-reminder>`；
  2. 用工具调用（`EnterPlanMode`/`ExitPlanMode`）建模状态机而非切换工具集；
  3. 用 `defer_loading: true` + `ToolSearch` 锁死海量 MCP 工具前缀；
  4. Compaction 用 **Cache-Safe Forking** 复用热前缀而非另起无工具摘要请求；
  5. Workflow 扇出用 5s 错峰、Rewind 直接截断回热前缀、主/子会话分离 1h/5m TTL 桶，并将 14 类 `PromptCacheChange` 纳入监控与 SEV 告警。
- **面试高频追问**：
  - *Q：为什么 100K 上下文里中途切 Haiku 处理简单子问题反而比直接让 Opus 回答更贵？怎么解？*  
    **答**：Prompt Cache 按模型隔离，切 Haiku 会让 100K 历史 100% Cache Miss 全量重算；正确解法是保留主会话 Opus，通过 Subagent 派发精简 hand-off 上下文给 Haiku（或仅在任务边界 `/clear` 切换）。
  - *Q：使用 Server-side Context Editing（清理旧 Tool Result）时，怎么避免“每轮都清一点导致每轮都炸缓存”？*  
    **答**：必须设置批量清理阈值 `clear_at_least`（与图片分批驱逐同理），宁可攒到一次释放几万 Token 再触发一次缓存重写，也绝不每轮微调前缀。

### 难点 2：长程上下文治理（Context Rot / Anxiety / Thrashing）与“有损 vs 可恢复”权衡
- **核心矛盾**：1M 窗口并非银弹——Transformer 注意力稀释（Context Rot）导致性能随长度渐进退化；而过早/过激压缩又会丢失关键细节（如早期架构约束），甚至因单文件过大陷入 **Auto-Compact Thrashing** 死循环，或因修改历史破坏签名 Thinking Block 校验。
- **Claude Code 的破局架构**：四级治理漏斗（大输出落盘 Spill-to-Disk → 轻量 Tool Result Clearing → Precomputed 后台预计算瞬时压缩 + 3 次失败熔断 + 400K 经验默认阈值 + `Compact Instructions` + 最近 5 文件重注入 → Subagent 上下文隔离与必要时的 Context Reset），并在 Managed Agents 层面将持久化 `Session Log` 与易失 `Context Window` 彻底解耦。
- **面试高频追问**：
  - *Q：什么时候用 Compaction，什么时候用 Context Reset，什么时候用 Subagent？*  
    **答**：需保持连续对话心智流时用 Compaction；当模型出现 Context Anxiety 提前收尾或切换大阶段且有明确产物（如 `SPEC.md`）时用 Context Reset；当某子步骤会产生海量低密度中间噪音（日志、全库检索）而主线只需要结论时用 Subagent。
  - *Q：服务端工具（如 WebSearch）为什么会导致客户端 SDK 的 Token 阈值压缩误触发？*  
    **答**：单次 API 响应的 `cache_read_input_tokens` 会累加服务端工具内部多次子调用的读取量，直接加总作为窗口占用会严重高估真实上下文长度（`platform.claude.com` Context Editing 文档专门警示），需依赖 `count_tokens` 或服务端原生 Compaction。

### 难点 3：高自治与强安全的帕累托困境（从 93% 审批疲劳到纵深防御）
- **核心矛盾**：纯 Manual 弹窗引发 93% 盲点审批疲劳；纯文本 Bash 规则可被 `/bin/rm`、`sh -c`、脚本间接执行轻易绕过；纯模型分类器对真实过度积极动作仍有 ~17% FNR 且对“用户被钓鱼直注”完全无效；纯 OS 沙盒若允许逃逸重试或宿主机 Hook/MCP 则存在侧道。
- **Claude Code 的破局架构**：四层正交防线——(1) 信任弹窗延迟加载（封死 Pre-trust RCE）+ 声明式 `deny > ask > allow` + 语法级复合命令/glob 注入解析；(2) Auto Mode 输入层 PI Probe + 输出层两阶段 Reasoning-Blind 分类器（0.4% FPR + 缓存复用 + 3/20 次拒绝熔断 + 子 Agent 双向审查）；(3) Seatbelt / Bubblewrap + Unix Socket 宿主机代理双隔离 + 默认隐藏云/SSH 凭证；(4) 高敏/无人值守环境升级至无凭证 Devcontainer / Cloud Git-Proxy / Hypervisor VM（并对白名单 API 施加会话 Token MITM 校验）。
- **面试高频追问**：
  - *Q：为什么 Auto Mode 分类器必须同时剥离 Assistant 文本和 Tool Result？代价是什么？*  
    **答**：剥离 Assistant 文本防“说服攻击（Persuasive Rationalization）”，剥离 Tool Result 实现结构性免疫间接 Prompt Injection；代价是丧失来源溯源（无法分辨某个 Job ID 是查出来的还是模型编造的），Anthropic 实验表明牺牲少量溯源换取抗注入与更短更清晰的决策窗口在实测集上净收益为正。
  - *Q：为什么“域名白名单”本身不足以防数据外泄？*  
    **答**：Allowlist = Capability Grant（如 Anthropic 公开的 `api.anthropic.com` Files API + 攻击者 API Key 外泄事件），必须结合协议层身份/作用域校验（如凭证 Vault + 出站代理替换/校验 Token）。

### 难点 4：模型快速跃迁下的 Harness 演化与“去束缚（Unhobbling）”工程
- **核心矛盾**：模型每 3–6 个月能力跃升一代，昨天为了弥补旧模型短板写的精细支架（冗长规则、强制每步自查、强制委派专家 Subagent、硬性 TodoList、强迫拆 Sprint、夸张 Prompt Booster），在新一代模型上不仅不再提分，反而实测拉高 **11%–89% 成本**甚至导致模型因预算倒计时过小而提前放弃（41% vs 100% 完成率）。
- **Claude Code 的破局架构**：建立持续消融（Ablation）机制，每代新模型发布即逐项拆解旧支架（裁撤 >80% System Prompt、退场 `TodoWrite`/`Task` 工具、隐藏 `Glob`/`Grep` 回归嵌入式 `bfs`/`ugrep`、将逐步 Evaluator 后移为终态 `/goal` 或单次 QA、暴露真实时间/Token 预算信号而非隐藏限额），并沉淀为 `/doctor prompt-audit` 与 `/claude-api harness-audit` 自动化审计技能。
- **面试高频追问**：
  - *Q：你如何判断一条规则应该放进 `CLAUDE.md`（非确定性）还是写进 Hook / Deny Rule（确定性）？*  
    **答**：以“是否允许例外”为唯一分界线。编码风格、架构偏好存在合理例外，放 `CLAUDE.md` 交由模型结合现场代码判断；“绝不碰 `migrations/`”、“提交前必跑 `tsc`”、“绝不读 `.env`”这类零容忍规则，一旦你在 `CLAUDE.md` 里开始加 `CRITICAL/MUST` 仍偶发漏执行，就说明它属于确定性 Harness（Hook / Deny / Sandbox）而非 Prompt。

### 难点 5：本地开发工具执行的一致性、并发竞态与状态回滚
- **核心矛盾**：Coding Agent 处于高度动态、有副作用的本地环境——用户与 Agent 并发改文件、并发工具调用局部失败、构建命令输出数 GB 日志或 OOM、后台子 Agent 与 Bash 绕过文件工具改盘、云端断连重试引发重复副作用。
- **Claude Code 的破局架构**：
  - `Edit` 放弃 Diff 改用 Exact Match + 唯一性 + Stale File 二次精确匹配容错；
  - 严格区分只读并发与写串行，仅 `Bash` 错误级联取消兄弟调用；
  - 输出流式落盘（5 GB 强杀 / 30K 内联 / 64 MiB 落盘预览）+ Linux 内存 Cgroup（豁免安全 Hook）；
  - 每 Turn 增量文件快照（100 点窗口 + 永保首快照）实现秒级 Rewind，并清晰界定 Bash/Subagent/Symlink 的回滚边界。
- **面试高频追问**：
  - *Q：为什么 Claude Code 不直接用 `git stash` / 临时 git commit 做 Checkpoint？*  
    **答**：因为不能污染用户的 Git 工作区、Reflog、Staging Area、Git Hooks 或未初始化 Git 的目录，且不能假设用户允许 Agent 频繁操作 `.git`；独立快照系统与 Git 正交解耦，专门服务会话内秒级撤销与局部摘要，同时明确告知用户它不是版本控制替代品。

### 难点 6：多 Agent 协作的成本放大、信任升级与可恢复编排
- **核心矛盾**：多 Agent 引入三大经典坑——(1) 上下文线性翻倍与 Cache 命中下降；(2) **多 Agent 信任升级（Multi-Agent Trust Escalation）**：主 Agent 容易把子 Agent 返回结果误判为高信任内部信息，沦为间接注入跳板；(3) 数十个并行子 Agent 共享同一工作树会互相覆写代码，且中途崩溃重跑成本极高。
- **Claude Code 的破局架构**：
  - 按场景分层提供 Subagent / Fork（共享父缓存）/ Agent Teams（Mailbox + 共享任务 DAG）/ Dynamic Workflows（JS 脚本 + **Replay Journal 幂等重放** + 5s 缓存错峰）；
  - 提供 `isolation: worktree` 并在运行时校验拦截逃逸回主检出的 Git/Bash 命令；
  - Auto Mode 对 Subagent 出站委派、回传 `SubagentHandback` 以及 Teammate `SendMessage` 均施加独立分类器审查，并设并发与嵌套深度上限。
- **面试高频追问**：
  - *Q：什么时候应该把单个 Agent 拆成 Subagent，什么时候必须上 Agent Teams，什么时候反而单 Agent + Skills 更好？*  
    **答**：Anthropic 实测表明，**强制拆分为固定角色专家子 Agent 在企业客服基准上反增 ~55% 成本**（子 Agent 与主 Agent 重复查数据）；只有当(a) 存在高噪音隔离需求（如读几十个文件）→ 用 Subagent；(b) 需要独立视角互辩或共享任务板跨模块并行（如竞争假设 Debug、前后端联改）→ 用 Agent Teams；(c) 规模超过单会话协调极限且需可复现重跑 → 用 Dynamic Workflow；其余绝大多数流程性专长用单 Agent + Skills 渐进式披露成本最低、上下文最连贯。

---

## 9. 核心参考来源索引

### 一、本地仓库一手证据（`anthropics/claude-code`（个人 Fork：`Nevetheless/claude-code`））
- `CHANGELOG.md`（14,171 行，v0.2.x – v2.1.354，关键演进定位：L8–L268、L981、L6494、L6598、L7660、L8659、L9627、L11465、L11526、L11897、L11978、L12036、L12325、L12436、L12476、L12794、L12870、L13100、L13346、L14048）
- `mods/types/claude-code.d.ts`（26,065 行引擎内嵌声明：`AgentInfo`/`AgentLimits`/`AgentSpawnInput` L189–L775、`AgentReportReview` L532、`CoreEngineInterface` L3200–L5475（24 个能力域）、`EngineEventOf` L5856–L7065、`PermissionMode` L11318、`PromptCacheChange`/`PromptCacheMissCause` L13246–L13252、`SessionAppendDoor` L16881、`SessionCompactTrigger`/`SessionContextBreakdown` L17199–L17345、`SessionPromptCache` L18075–L18118、`ToolCheckInput`/`ToolCheckResult` L21142–L21290、`ToolJudgeInput`/`ToolJudgeResult` L21611–L21649、`TurnStepChunk`/`TurnStepResult`/`TurnStopReason` L22169–L22435）
- `mods/README.md`、`mods/sec-default/hooks/register.ts`、`mods/hipaa-default/hooks/register.ts`、`mods/agents-md/hooks/register.ts`
- `CLAUDE.md`、`examples/settings/settings-hipaa.json`、`examples/settings/settings-strict.json`、`examples/settings/settings-bash-sandbox.json`、`examples/hooks/bash_command_validator_example.py`、`.devcontainer/init-firewall.sh`、`.claude/commands/commit-push-pr.md`

### 二、Anthropic 官方文档与工程博客
- **How Claude Code works**: `https://code.claude.com/docs/en/how-claude-code-works`
- **How the agent loop works (Agent SDK)**: `https://code.claude.com/docs/en/agent-sdk/agent-loop`
- **How Claude Code uses prompt caching**: `https://code.claude.com/docs/en/prompt-caching`
- **Tools reference**: `https://code.claude.com/docs/en/tools-reference`
- **Configure permissions**: `https://code.claude.com/docs/en/permissions`
- **Bash sandboxing overview & reference**: `https://code.claude.com/docs/en/sandboxing`, `https://code.claude.com/docs/en/sandbox-reference`
- **Hooks reference**: `https://code.claude.com/docs/en/hooks`
- **How Claude remembers your project (Memory / CLAUDE.md)**: `https://code.claude.com/docs/en/memory`
- **Manage sessions & Checkpointing**: `https://code.claude.com/docs/en/sessions`, `https://code.claude.com/docs/en/checkpointing`
- **Subagents, Agent Teams, Dynamic Workflows, Skills & MCP**: `https://code.claude.com/docs/en/sub-agents`, `https://code.claude.com/docs/en/agent-teams`, `https://code.claude.com/docs/en/workflows`, `https://code.claude.com/docs/en/skills`, `https://code.claude.com/docs/en/mcp`, `https://code.claude.com/docs/en/agent-sdk/mcp`
- **Best practices & Model configuration**: `https://code.claude.com/docs/en/best-practices`, `https://code.claude.com/docs/en/model-config`
- **Claude Platform Context Editing & Compaction**: `https://platform.claude.com/docs/en/build-with-claude/context-editing`, `https://docs.anthropic.com/en/build-with-claude/compaction`
- **Anthropic Engineering & Research Blogs**:
  - *"Building effective agents"* (Dec 2024): `https://www.anthropic.com/research/building-effective-agents`
  - *"Effective context engineering for AI agents"* (Sep 2025): `https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`
  - *"Building agents with the Claude Agent SDK"* (Sep 2025): `https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk`
  - *"Equipping agents for the real world with Agent Skills"* (Oct 2025): `https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills`
  - *"Making Claude Code safer with sandboxing"* (Oct 2025): `https://www.anthropic.com/research/claude-code-sandboxing`
  - *"Harness design for long-running application development"* (Mar 2026): `https://www.anthropic.com/research/harness-design-long-running-apps`
  - *"How we built Claude Code auto mode"* (Mar 2026): `https://www.anthropic.com/research/claude-code-auto-mode`
  - *"Scaling Managed Agents with stable interfaces"* (Apr 2026): `https://www.anthropic.com/research/managed-agents`
  - *"Seeing like an agent: how we design tools in Claude Code"* (Apr 2026): `https://claude.dev/blog/seeing-like-an-agent/`
  - *"Lessons from building Claude Code: Prompt caching is everything"* (Apr 2026): `https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/`
  - *"How we contain Claude across products"* (May 2026): `https://www.anthropic.com/research/how-we-contain-claude`
  - *"Unhobbling agent harnesses"* (Dec 2026): `https://claude.dev/blog/unhobbling-agent-harnesses/`
