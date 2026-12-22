# Coding Agent Harness 深度架构对比与高级工程师面试指南
## —— 基于 Claude Code、OpenAI Codex、Pi 三大标杆体系的源码与工程解构

> **适用对象**：高级 / Staff AI Agent 工程师、Coding Harness 架构师、AI Infra 工程师技术面试与架构选型参考  
> **核验基线（2026 年 12 月）**：
> - **Claude Code**（覆盖至 `v2.1.354`）：闭源主循环内核 + 本地官方仓库开源契约（`CHANGELOG.md` 14,171 行、`mods/types/claude-code.d.ts` 26,065 行、7 个内置 Mod）+ Anthropic 官方文档与工程博客；
> - **OpenAI Codex**（HEAD `260a94b`，Rust Edition 2024，**177** workspace crates）：全量本地源码逐行核验 + OpenAI 官方工程博客；
> - **Pi**（`earendil-works/pi` `v1.11.0`，TypeScript Monorepo，**12** workspace packages + **5** apps）：全量本地源码逐行核验。

---

## 一、三大 Harness 架构全景速览与设计哲学对比

### 1.1 高密度横向架构总表

| 对比维度 | Claude Code（Anthropic，`v2.1.354`） | OpenAI Codex（Rust `260a94b`） | Pi（`earendil-works/pi` `v1.11.0`） |
| :--- | :--- | :--- | :--- |
| **核心定位与哲学** | **商业化单主循环极致打磨与 Unhobbling 范式**：“给 Claude 一台电脑”；以最简可行单循环起步，随模型跃迁持续拆支架（去束缚） | **系统级协议解耦与 OS 五层安全范式**：单原生二进制 + 双向 JSON-RPC App-Server 平台化 + 内核级纵深隔离 | **极简原语分层与可编程自扩展范式**：“Adapt Pi to your workflows”；4 工具低上下文税基线 + 树形无损会话 + WASM Codemode |
| **技术栈与分层规模** | 主循环原生二进制闭源（CLI TUI 基于 Ink，SDK 内嵌同款二进制）；开源 `mods/` 为沙盒化 ES Module 中间件；云端演进为 Brain/Hands/Session 解耦的 Managed Agents | **Rust Edition 2024**，**177 个** workspace member crates（Cargo + Bazel 双构建），6 层架构；`@openai/codex` 仅为极薄 Node 启动器，`arg0` multicall 单文件分发 | **可擦除 TypeScript（Node strip-only）**，**12 个** workspace packages（L0–L3）+ **5 个**上层 apps；`pi-env` 内置极小 Rust 远程守护进程 |
| **开源与可核验边界** | 主循环引擎闭源；`CHANGELOG.md`、`mods/types/claude-code.d.ts`（引擎直出 24 能力域/60+ 事件）、7 个内置 Mod、`@anthropic-ai/sandbox-runtime` 开源 | 核心 Harness、TUI、App-Server、三平台沙盒、V8 Code Mode、双语言 SDK 全量开源 | 全栈开源（`pi-ai`/`pi-agent-core`/`pi-tui`/`pi-coding-agent`/`pi-codemode`/`pi-mcp`/`pi-durable`/`pi-env`/`chord`） |
| **核心循环与协议形态** | 单主循环 `Turn → turn.step` 流式闭环；明确隔离 `toolUses`（本地）与 `serverToolUses`（服务端）；原生对接 `pause_turn`/`compaction`；SDK 发 5 类消息流 | **双层协议**：内部异步 `SQ(Op)/EQ(EventMsg)` + 外部 `App-Server` 双向 JSON-RPC（`Thread/Turn/Item` + 23 个 `*RequestProcessor` + `ServerRequest`）；`codex-tui` 已彻底去 `codex-core` 依赖；Responses WebSocket v2 + `generate=false` 预热 | 双层状态机（内层工具+Steering / 外层 Follow-up+续跑）；`pi-ai` 统一 11 种 `KnownApi` / 40+ Provider；Headless JSONL RPC（30+ 指令 + 双向扩展 UI 代理）+ 进程内 TS SDK |
| **上下文与 Prompt Cache 策略** | **前缀锁死 + 尾插 `<system-reminder>`**；`EnterPlanMode` 用工具代替改工具集；`Cache-Safe Forking` 压缩；14 种 `PromptCacheChange` 监控；主 1h / 子 5m 双桶 TTL；四级压缩漏斗 + 预计算压缩 | **前缀不可变 + `WorldState`（20+ Section）尾部差分**；`Arc<Vec<...>>` CoW 历史容器；WS `previous_response_id` 增量续传消 `O(N^2)` 带宽；Remote V2 / Local / Window Reset 三种压缩 + **后台投机异步压缩** | **`TranscriptContext` 将 System/Tools 建模为消息流**；`resolveTranscriptTools()` 三级适配 + `DEFERRED_TOOL_PLACEHOLDER` + Message Threads 10k LRU；**`CacheWarmer` 经济期望公式** 1-token 续命；Split-Turn 双摘要压缩 |
| **编辑与终端执行引擎** | `Edit(old_string, new_string)` **五重确定性校验**（精确+唯一+Stale File 容错）；2026 Unix 隐藏 `Glob`/`Grep` 回归 `Bash`（内置 `bfs`/`ugrep`）；Bash 120s 自动转后台、5GB 强杀、30K 内联/64 MiB 落盘、Linux 内存 Cgroup（豁免安全 Hook） | 无行号 Lark 文法 **`apply_patch`** + `seek_sequence` **四级模糊匹配** + 500ms 流式 Diff；**Unified Exec** 64 路 PTY 池（`exec_command`/`write_stdin`）+ Stdin 二次审批 + `HeadTailBuffer` 1 MiB + 10K Token 截断 | 默认仅 **4 工具**（`read`/`bash`/`edit`/`write`，Pluggable `Operations`）；`edit` 多块原子编辑 + 精确→模糊 + **最小影响行写回** + BOM/CRLF 保真 + 32 行局部 Diff + `realpath` 文件锁；`OutputAccumulator` 100KB 滚动尾窗落盘 + 孤儿管道诊断 |
| **安全沙盒与权限治理** | **4 层正交纵深防御**：信任弹窗延后加载 + `deny > ask > allow` + Shell 语法防注入 + **Auto Mode 两阶段 Reasoning-Blind 分类器**（0.4% FPR）+ PI Probe + OS 沙盒（Seatbelt/`bwrap`+宿主机代理，减 84% 弹窗）+ 凭证隐藏 / Cloud Git-Proxy | **5 层内核级纵深防御**：`#[ctor]` 预主加固 + 三平台内核沙盒（Seatbelt / 预密封 `bwrap`+Seccomp-BPF 替代 Landlock / Windows Restricted Token+ACL+WFP）+ `network-proxy` **Credential Broker** + `tree-sitter` 双语义 AST + Starlark `execpolicy` + **AI Guardian** | **诚实威胁模型（拒绝安全剧场）**：核心不内置应用层文件/命令拦截弹窗；安全边界交由外部容器/Gondolin micro-VM + **`project-trust.ts` 项目信任门控** + `.npmrc` 供应链加固；`pi-env` 无凭证远程执行隔离密钥 |
| **会话持久化与回溯** | 本地 Append-Only JSONL（`uuid` + parent links）+ 独立 **Checkpointing**（100 点 + 永保首快照，5 种 `/rewind`）；SDK 支持 `sessionStore` Dual-Write | **JSONL Rollout（13 类项，权威事实源）+ SQLite State DB（64 migrations，可重建索引）**；`CompactedItem` 实现 `O(tail)` 恢复；支持拷贝式与**零拷贝 `Referenced` Fork** | **单一树形 Append-Only JSONL（v3，11 类条目含 `context_edit`）**：任意节点同文件分叉 + LCA 分支摘要 + 跨文件 Fork；`pi-durable` 先落盘再展示实现崩溃自动恢复 |
| **扩展架构与 MCP 治理** | Classic Hooks（33+ 事件，5 类执行器）+ 沙盒化 **Mods**（24 能力域/60+ 事件，`hipaa-default`/`sec-default` 外层护航）；Skills 三级渐进披露；**`defer_loading` + `ToolSearch`** 治 MCP 膨胀 + 实验性 `REPL` | `ext/extension-api`（23 个 `pub trait` 解耦 15+ 内置插件）+ 14 事件 Hooks + Skills 按需装 MCP；6 级工具暴露 + BM25 `ToolSearch` + **嵌入式 V8 Code Mode** | 进程内 TS Extensions（40+ 事件，`jiti`+`VIRTUAL_MODULES`）+ Skills + Templates + Themes；`mcp`/`codemode`/`tool-search` 均为可替换内置扩展；**QuickJS-WASM Codemode**（含确定性重放）治 MCP 膨胀 + 无状态 MCP `2026-07-28` |
| **多 Agent 协作形态** | **四档谱系**：Subagents（默认后台 64 并发、`isolation: worktree`）、Forked Subagent（复用父缓存）、Agent Teams（网状邮箱 JSON + 共享 DAG 任务板）、Dynamic Workflows（JS + Replay Journal + 5s 错峰） | **Multi-Agent V2**：`AgentPath` 层次寻址 + 7 工具 + `default`/`explorer`/`worker` 角色（**权限单调收敛铁律**）+ 邮箱唤醒与运行中抢占 + 共享留言板扩展 + 双阶段长期 Memories | 核心克制不内置黑盒 Subagent/Plan Mode；通过 `examples/extensions/subagent`（`pi --mode json` 进程隔离，Single/Parallel/Chain）与 `pi-durable` Child Tasks / Task Graph 按需组装 |

---

### 1.2 控制面与数据面分层架构对比图

#### 图 1：三大 Harness 控制面（Control Plane）与执行数据面（Execution / Data Plane）拓扑对比

```mermaid
flowchart TD
    subgraph CC["Claude Code: 一核多端 + 单主循环与 Mod 洋葱总线"]
        direction TB
        CC_S["Surfaces: CLI / IDE / Desktop / Web / SDK"]
        CC_C["Core Harness: Master Loop + Context/Cache Lock + Auto Mode Classifier"]
        CC_M["Middleware: Classic Hooks (33+) + Built-in Mods (hipaa/sec-default)"]
        CC_D["Hands: Built-in Tools + ToolSearch MCP + Seatbelt/bwrap Proxy + Cloud VM"]
        CC_P["State: JSONL Transcript + 100 Checkpoints + Auto Memory"]
        CC_S --> CC_C
        CC_C <--> CC_M
        CC_C --> CC_D
        CC_C <--> CC_P
    end

    subgraph CX["OpenAI Codex: App-Server 协议解耦 + Rust 177-Crate 五层纵深"]
        direction TB
        CX_S["Clients: codex-tui (无 core 依赖) / IDE / Desktop / Python SDK"]
        CX_A["Protocol Boundary: codex-app-server (JSON-RPC Thread/Turn/Item + 23 Processors)"]
        CX_C["Core: submission_loop (SQ/EQ) + ActiveTurn + WorldState CoW + ext/* (23 traits)"]
        CX_D["Hands: ExecutorFileSystem + Noise Relay + bwrap/Seccomp/Seatbelt/WFP + Credential Broker + V8 Code Mode"]
        CX_P["State: Append-Only JSONL Rollout (13 types) + SQLite State DB (64 migrations)"]
        CX_S <--> CX_A
        CX_A <--> CX_C
        CX_C --> CX_D
        CX_C <--> CX_P
    end

    subgraph PI["Pi v1.11.0: L0-L3 极简分层 + 树形会话与 WASM Codemode"]
        direction TB
        PI_S["Surfaces: pi-tui (Main/Alt 双引擎) / Headless RPC / TS SDK / apps (roam, p2)"]
        PI_C["Core: pi-agent-core (双层状态机) + AgentSession + CacheWarmer + ExtensionRunner (40+ hooks)"]
        PI_AI["Model Layer: pi-ai (11 KnownApi + TranscriptContext + transformMessages)"]
        PI_D["Hands: 4 Core Tools (Pluggable Ops) + QuickJS-WASM Codemode + pi-mcp + pi-env Rust Daemon"]
        PI_P["State: Tree JSONL (11 types + context_edit) / pi-durable (先落盘再展示)"]
        PI_S <--> PI_C
        PI_C <--> PI_AI
        PI_C --> PI_D
        PI_C <--> PI_P
    end
```

#### 图 2：单次 Turn 关键热路径（流式采样 → 并发派发 → 缓存与压缩闭环）工程差异

```mermaid
flowchart LR
    In["User Input / Steering"] --> Prefix["Prefix & Context Assembly"]
    Prefix -->|"Claude: 静态层+尾插 reminder"| Stream["Streaming LLM Inference"]
    Prefix -->|"Codex: WorldState 增量 Diff + WS 增量续传"| Stream
    Prefix -->|"Pi: TranscriptContext 增量 SystemMessage"| Stream

    Stream -->|"Claude: 只读并发 / 写与Bash串行"| Gate["Security & Execution Gate"]
    Stream -->|"Codex: OutputItemDone 边流边派发 FuturesOrdered + 单把 RwLock"| Gate
    Stream -->|"Pi: 顺序 Preflight → Promise.all 并发 → 源序提交 + realpath 锁"| Gate

    Gate -->|"Claude: Rules → Reasoning-Blind 两阶段 → Seatbelt/bwrap"| Exec["Tool & Sandbox Execution"]
    Gate -->|"Codex: tree-sitter → Starlark → Guardian → bwrap+Seccomp/WFP + Proxy"| Exec
    Gate -->|"Pi: project-trust / 外部容器 + 4原语 / QuickJS-WASM"| Exec

    Exec --> Compact["Context Governance & Compaction"]
    Compact -->|"Claude: 落盘 → Context Editing → 预计算 Cache-Safe Forking"| Next["Next Step / Turn Complete"]
    Compact -->|"Codex: Arc CoW 后台投机异步 Remote V2 + 拼接 Live Suffix"| Next
    Compact -->|"Pi: Tree 投影 + Split-Turn 双摘要 + CacheWarmer 经济续命"| Next
```

---

### 1.3 面试开场 2 分钟“高维总结话术”

在高级 AI Agent / Harness 面试中，面对“你研究过哪些主流 Coding Agent？它们架构上有什么本质区别？”这类开放开场题，可用如下 **30 秒定调 + 90 秒展开** 话术直接建立架构师高度：

> **一句话定调（30 秒）**：
> “当前一线 Coding Agent Harness 已经分化出三种清晰的工程范式：**Claude Code** 代表**商业化单主循环的极致打磨与 Unhobbling（去束缚）范式**，核心竞争力是把 Prompt Caching、上下文治理、Reasoning-Blind 安全分类器与模型演进深度耦合；**OpenAI Codex** 代表**Rust 系统级协议解耦与 OS 五层安全范式**，用 177 个 crate 把 UI 协议（App-Server）、执行平面（`exec-server`）和内核级沙盒彻底工业化拆解；**Pi** 代表**TypeScript 极简原语分层、树形非破坏性会话与 WASM Codemode 范式**，用最小核心、可替换扩展与跨厂商 `pi-ai` 抽象，实现了从极简 CLI 到持久化可恢复运行时（`pi-durable`）的优雅演进。”
>
> **三个工程切面速证（90 秒）**：
> 1. **在“模型与缓存”面**：三家达成高度共识——**KV Prompt Cache 决定长程 Agent 的成本与延迟生死**，动态信息绝不改前缀而一律尾插差分（Claude `<system-reminder>`、Codex `WorldState`、Pi `TranscriptContext`），但各出奇招：Claude 做了 Cache-Safe Forking 和 5s Workflow 错峰，Codex 做了 WebSocket 增量续传和 `Arc` CoW 后台投机异步压缩，Pi 做了基于期望收益公式的 `CacheWarmer`。
> 2. **在“工具与扩展”面**：三家都在收敛基础原语（Pi 默认 4 工具，Claude 2026 年在 Unix 默认隐藏 `Glob`/`Grep` 回归 `Bash`），同时联手用 **Deferred Tool Search + 代码执行沙箱（Codex V8 Code Mode、Pi QuickJS-WASM Codemode、Claude 实验性 `REPL`）** 根治 MCP 百工具上下文膨胀。
> 3. **在“安全与边界”面**：Codex 走最硬核的系统工程路线（`bwrap`+Seccomp-BPF 封堵 `io_uring`/x32/`AF_VSOCK` + Credential Broker 代理替密钥）；Claude Code 提出“环境确定性遏制 + 模型概率性 Reasoning-Blind 两阶段分类器”解决 93% 审批疲劳；Pi 则诚实拒绝应用层“安全剧场”，把隔离推给容器/micro-VM，自己专注项目信任门控与可编程扩展。

---

## 二、三家核心架构与关键模块精炼拆解

### 2.1 Claude Code：单主循环内核、Mod 洋葱总线与 Unhobbling 演进

> **严格边界声明**：Claude Code 主循环原生二进制闭源，以下架构细节严格来自四类已核实来源——本地仓库 `mods/types/claude-code.d.ts`（引擎直接生成的 26,065 行运行时契约）、`mods/` 7 个内置 Mod 源码、`CHANGELOG.md`（14,171 行至 `v2.1.354`），以及 Anthropic 官方文档与工程博客（绝不杜撰内部闭源文件名）。

- **整体分层与核心数据流**：
  1. **多端接入（Surfaces）**：Terminal TUI、VS Code/JetBrains、Claude Desktop、Web/Mobile（支持 Remote Control 远控本地）、TS/Python Agent SDK（内嵌同款原生二进制）与 CI `claude -p`。
  2. **单主循环控制流**：`UserPromptSubmit` → 组装 3 层缓存前缀（静态 System/Tools → 项目 `CLAUDE.md`/Auto-Memory → 会话增长层）→ `turn.start` → 迭代 `turn.step`（流式发射 6 类 `TurnStepChunk`：`text`/`thinking`/`tool`/`input`/`stop`/`engine`）→ 严格区分 `serverToolUses`（API 端执行，绕过本地 Hook）与本地 `toolUses`（只读并发、写与 Bash 串行）→ 经过 `PreToolUse` / `tool.check` / `tool.judge` / OS Sandbox / `PostToolUse` + PI Probe / `PostToolBatch` → 注入排队 Steering 消息 → 评估 `TurnStopReason`（8 种，含 `pause_turn` 与 `compaction`）与 `Stop` Hook（连续 8 次无工具调用拦截即熔断）。
  3. **云端抽象演进**：Managed Agents 进一步把 **Brain（Harness）**、**Hands（Sandbox/Tools）**、**Session（只追加事件日志）** 三层彻底解耦，实测使 p50 TTFT 降低 ~60%、p95 降低 >90%。

- **5 个最具辨识度的关键模块与溯源锚点**：
  1. **引擎契约与 Function Hooks / Mods 洋葱总线**（`mods/types/claude-code.d.ts`、`mods/README.md`）：暴露 24 个强类型能力域（`CoreEngineInterface`，`L3200-L5475`）与 60+ 引擎事件（`EngineEventOf`，`L5856-L7065`）；7 个内置一等 Mod 中，`mods/hipaa-default/hooks/register.ts:L20-L47` 在 HIPAA 组织下稳居链首读取引擎钉死的 `ceiling: 'deny'`，`mods/sec-default` 坐镇托管/企业外层保护策略不被用户插件抢跑，`mods/privacy` 阻断账号/邮箱外泄，`mods/agents-md/hooks/register.ts:L22-L90` 通过拦截 `prompt.context` 实现 `CLAUDE.md`/`AGENTS.md` 四模式兼容。
  2. **Cache-Aware 反向约束体系与 14 类失效归因**（`mods/types/claude-code.d.ts:L13246-L13252`、官方文档 `prompt-caching`）：定义了 `PromptCacheChange` 14 种客户端失效归因驱动 `/usage` 诊断与 OTel 上报；主会话 1h / 子会话 5m 双桶 TTL；`EnterPlanMode`/`ExitPlanMode` 工具化状态机；Cache-Safe Forking 压缩；Workflow 5s 错峰。
  3. **Auto Mode 两阶段 Reasoning-Blind 安全流水线**（工程博客 `claude-code-auto-mode`、`mods/types/claude-code.d.ts:L532, L21611-L21649`）：Tier 1/2 规则快通 → Tier 3 Stage 1 单 Token 分类器（8.5% FPR）→ Stage 2 CoT 分类器复用 Stage 1 缓存前缀压低 FPR 至 0.4% → 叠加输入层 PI Probe 与 `SubagentHandback` 6 态审查（`AgentReportReview`）。
  4. **Checkpointing 与四档多 Agent 编排谱系**（官方文档 `checkpointing`/`sub-agents`/`agent-teams`/`workflows`）：每 Turn 自动快照内置文件编辑（保留 100 点 + 永保每文件首快照，5 种 `/rewind`）；多 Agent 从 Subagent（`isolation: worktree`）→ Forked Subagent（享父缓存）→ Agent Teams（本地文件邮箱 JSON + 共享 DAG 任务板）→ Dynamic Workflows（JS 编排 + `Replay Journal` 幂等恢复）平滑递进。
  5. **Unhobbling 持续消融体系**（`CHANGELOG.md:L18, L7660, L8659`、工程博客 `unhobbling-agent-harnesses`）：面向新一代模型裁撤 >80% System Prompt、默认退场 `TodoWrite`/`Task` 工具、在 Unix 默认隐藏 `Glob`/`Grep` 回归嵌入式 `bfs`/`ugrep`，并沉淀 `/doctor prompt-audit` 与 `/claude-api harness-audit`。

---

### 2.2 OpenAI Codex：Rust 177-Crate、App-Server 解耦与内核级安全平面

- **整体 6 层架构与核心数据流**（`codex-rs/Cargo.toml`，177 crates）：
  1. **L1 Surfaces & SDKs**：`codex-cli`、`codex-tui`（**彻底移除了 `codex-core` 依赖**，见 `codex-rs/tui/Cargo.toml:36-38`，通过 `codex-app-server-client`/`daemon`/`protocol` 消费协议）、`codex-exec`、Python SDK（消费 `app-server --listen stdio://`）与 TS SDK（消费 `codex exec --experimental-json`）。
  2. **L2 App-Server 协议边界**：`codex-app-server` 通过 `RequestSerializationQueues`（`app-server/src/request_serialization.rs:156`）串行化单 Thread 修改，路由至 **23 个 `*RequestProcessor`**（`app-server/src/message_processor.rs:167-189`），对外暴露 `Thread/Turn/Item` 与双向 `ServerRequest`（`app-server-protocol/src/protocol/common.rs:1754, 2026-2060`）。
  3. **L3 Core & Extensions**：`codex-core` 通过 `submission_loop`（`core/src/session/handlers.rs:694-1151`）消费 SQ `Op` 发射 EQ `EventMsg`，异步 spawn `RegularTask`/`ReviewTask`/`CompactTask`/`UserShellCommandTask` 保持控制面零阻塞；`ext/extension-api`（23 个 `pub trait` + `WorldStateSectionContribution` 结构体）将 15+ 能力（Guardian v2/v3、Memories、MCP、Skills、Web Search、Goal、Queue、Message Board）反转插件化。
  4. **L4–L6 传输、执行与持久化**：`ModelClientSession`（Responses WebSocket v2 + `generate=false` 预热 + HTTP SSE 降级）→ `ToolRouter` + `ToolOrchestrator` + `ExecutorFileSystem`（本地或 Noise 加密中继远程 `codex-exec-server`）→ OS 五层沙盒 + `codex-network-proxy` → Append-Only JSONL Rollout + SQLite State DB。

- **5 个最具辨识度的关键模块与源码锚点**：
  1. **单二进制 Multicall 与预主进程加固**：`codex-rs/process-hardening/src/lib.rs:13-112` 在 `main()` 前通过 `#[ctor::ctor]` 关闭 core dump、禁止 `ptrace` 附加并清空 `LD_*`/`DYLD_*`；`codex-rs/arg0/src/lib.rs:71-184` 在 Tokio 启动前以单线程清理敏感终端 Token、按 `argv[0]`/`argv[1]` 哨兵分发到 `codex_linux_sandbox` / `codex_apply_patch` / FS helper 并预密封内置 `bwrap`。
  2. **`ActiveTurn` 三态机 + `FuturesOrdered` 边流边派发 + 单把 `RwLock`**：`core/src/state/active_turn.rs:23-190`（`Preparing → Running → Finishing` + `input_barrier()`）；`core/src/session/turn.rs:3392, 3744-3746` 流式收到 `OutputItemDone` 即派发；`core/src/tools/parallel.rs:54-61, 346-360` 用单把 `Arc<RwLock<()>>` 优雅统一并发读与独占写屏障。
  3. **`WorldState` 差分 + `Arc` CoW 后台投机异步压缩**：`core/src/context/world_state/mod.rs:1-180` 管理 20+ Section 尾部差分；`core/src/session/async_compaction.rs:26-31`（`CompactionAttempt`）+ `core/src/session/mod.rs:544-548`（`CompactionPrefix`）+ `core/src/compact_remote_v2_attempt.rs:60-65`（`BackgroundCompactionCandidate`）+ `compact_remote_v2_installation.rs:56-90` 实现前台零等待压缩并拼接期间新增 live suffix。
  4. **`apply_patch` 四级模糊引擎 + Unified Exec PTY 池**：`codex-rs/apply-patch/src/parser.rs` & `seek_sequence.rs:12-111`（无行号文法 + 4 级模糊 + `StreamingPatchParser` 500ms 流式 diff）；`core/src/unified_exec/mod.rs:70-79` & `process_manager.rs`（64 路 PTY 池、yield 异步交互、`stdin_approval.rs` 防交互注入、`HeadTailBuffer` 1 MiB）。
  5. **内核级沙盒 + 托管代理凭据替换 + 静态/语义风控**：`linux-sandbox/src/linux_run_main.rs:344-346` & `seccomp.rs:101-180`（禁 legacy Landlock 写受限，全面转向预密封 `bwrap`+Seccomp-BPF 封堵 x32/`io_uring`/`AF_VSOCK`/`request_key`）；`windows-sandbox-rs` + 同级 crate `windows-sandbox-service`（Restricted Token/ACL/WFP）；`network-proxy/src/credential_broker.rs` 凭据剥离；`shell-command/src/bash.rs` + `command_safety/powershell_tree_sitter.rs`；Starlark `execpolicy`（80+ 禁用建议前缀）+ AI Guardian。

---

### 2.3 Pi (`earendil-works/pi` v1.11.0)：极简分层原语、树形会话与 WASM Codemode

- **整体 L0–L3 四层架构与核心数据流**（12 workspace packages + 5 apps）：
  1. **L0 零内部依赖基础层**：`pi-telemetry`、`pi-schema`（8.5KB gzip 零 `eval` 闭包校验器）、`pi-tui`（Main/Alt 双屏差分渲染引擎）、`pi-codemode`（QuickJS-WASM 沙箱 + 确定性重放）。
  2. **L1 协议、模型与对象运行时层**：`pi-mcp`（零官方 SDK 独立 MCP 客户端，支持无状态 `2026-07-28`）、`pi-ai`（统一 11 种 `KnownApi` / 40+ Provider / `TranscriptContext` / `transformMessages`）、`chord`（跨进程响应式对象与存储运行时）。
  3. **L2 双轨运行时层**：轻量内存态 `pi-agent-core`（双层循环状态机）与下一代持久化引擎 `pi-durable`（先事务提交存储再展示、崩溃自动续跑、Child Tasks，另依赖外部 `@earendil-works/pi-images`）+ `pi-env`（SSH + SHA-256 校验极小 Rust 远程守护进程）。
  4. **L3 宿主与上层产品**：`pi-coding-agent`（交互 CLI / Print / JSON / Headless RPC / TS SDK，整合 4 核心工具 + 树形 `SessionManager` + 40+ Extension 事件 + 可替换内置扩展 `codemode`/`tool-search`/`mcp`）与 `apps/roam`、`apps/p2` 等 5 个桌面/Web 常驻应用。

- **5 个最具辨识度的关键模块与源码锚点**：
  1. **`pi-ai` 增量 Transcript 协议与跨厂商热切换**：`packages/ai/src/utils/transcript.ts:30-263`（`TranscriptContext` + `resolveTranscriptTools()` 三级策略）；`api/anthropic-messages.ts:224-229, 255-309`（`DEFERRED_TOOL_PLACEHOLDER` + Message Threads 10k LRU）；`api/transform-messages.ts:91-256`（异模型丢 thinking、ID 重映射、错误图拆分、孤儿补错）；`utils/streaming-json.ts:109-500`（Copy-Credit 均摊线性流式 JSON 解析）。
  2. **双层循环 + 三阶段并发 + 经济型 `CacheWarmer`**：`packages/agent/src/agent-loop.ts:172-330, 488-660`（`stopReason === "length"` 截断全量拒执行熔断、顺序 Preflight → `Promise.all` 并发 → 源序提交、v1.11.0 回合边界 Steering）；`packages/coding-agent/src/core/cache-warmer.ts:89-304`（基于 `warmCost` vs `missCost * continuationProbability` 期望收益公式与 `refreshDeadlineAt` 防休眠误触发，1-token 续命缓存）。
  3. **单一 Append-Only 树形 JSONL 与 Split-Turn Compaction**：`packages/coding-agent/src/core/session-manager.ts:183-194, 476-576`（11 类 `SessionEntry` 含非破坏性 `context_edit`，统一 `buildSessionProjection()` 投影）；`core/compaction/compaction.ts:791-1059`（绝不拆散 `toolCall`/`toolResult`、超长单回合 Split-Turn 双摘要、纯文本序列化抗幻觉、累积 `<read-files>`/`<modified-files>`）+ `branch-summarization.ts:115-399`（LCA 分支摘要）。
  4. **极简 4 工具 + 字节级保真编辑 + 并发文件锁**：`packages/coding-agent/src/core/tools/edit-diff.ts`（多块原子编辑、精确→模糊、`widenReplacementsToLines()` 最小影响行写回、BOM/CRLF 保真、32 行局部窗口 Diff）；`tools/file-mutation-queue.ts:20-89`（`realpath` + 大小写归一化锁，abort 边界不提前释放锁）；`tools/output-accumulator.ts`（100KB 滚动尾窗自动 `.log` 落盘）。
  5. **可替换 QuickJS-WASM Codemode 与自研 `pi-tui` 性能工程**：`packages/codemode/` & `extensions/codemode/execute.ts:731`（Worker / CF Durable Object 沙箱、`api()` 查紧凑 TS 声明、嵌套结果不进上下文、`store`/`load` 落分支树、`sandbox.start()` 确定性重放）；`packages/tui/src/utils.ts:184-244`（BMP 快路径绕过 `Intl.Segmenter` 提速 15x）、`tui-main-screen.ts`（视口上方 `O(1)` 引用复用 + DEC Mode 2026 + 自适应中位数 2x 帧率）与 `terminal.ts:302-344`（DA1 哨兵零等待 Kitty 协商）。

---

## 三、八大核心工程技术难点深度剖析（面试核心拉分项）

### 难点 1：Prompt Caching / KV Cache 稳定性 vs 动态上下文与动态工具

#### 1. 本质矛盾
长程 Coding Agent 单会话动辄 50–200 次 API 往返，历史输入呈线性增长，若每轮重算前缀 Prefill，总成本与 TTFT 延迟将恶化为 `O(N^2)`。而服务端 KV Prompt Cache 要求从第 1 个 Token 到断点之间**逐字节精确匹配**——然而真实 Agent 运行期充满动态变化：时间推进、目录/Git/权限变化、模式切换（Plan/Build）、按需加载 MCP 工具、中途换小模型、会话压缩与并行扇出。任何一次不慎改写顶层 `system` 或 `tools`，都会令数十万 Token 缓存瞬间全灭。

#### 2. 三家工程解法对比
- **Claude Code（把 Cache 当线上 SLA 反向重塑全架构）**：
  - **严格三层前缀锁**：Layer 1 静态 System Prompt + 固定顺序 Tool Schemas → Layer 2 项目 `CLAUDE.md` + Auto-Memory → Layer 3 会话增长层。日期/文件变更/风格更新**永不改前缀**，全部作为尾部 `<system-reminder>` 追加（`v2.1.42` 专门将日期移出 System Prompt）。
  - **工具化状态机 + 延迟存根**：Plan Mode 绝不替换只读工具子集，而是通过 `EnterPlanMode`/`ExitPlanMode` 工具在对话尾部宣告状态切换；海量 MCP 使用 `defer_loading: true` + `ToolSearch` 锁死首轮工具前缀（且在 Tool Search 开启时，即使 `deny` 整个裸工具名也保持定义前缀不炸缓存）。
  - **Cache-Safe Forking 与 5s 错峰**：Compaction 请求与主会话携带**逐字节一致**的 System/Tools/History 仅尾加压缩指令直接吃热缓存；同前缀 Workflow 并发扇出挂起其余 Agent 最多 5 秒等第 1 个完成 Cache Write；`/rewind` 截断尾部直命中热前缀；引擎内置 14 种 `PromptCacheChange` 监控归因与双桶 TTL（主会话订阅内 1h，超额/API Key/子会话 5m）。第三方实测缓存命中率达 ~92%–92.7%（Requesty/Galileo，2026）。
- **OpenAI Codex（`WorldState` 尾部差分 + WebSocket 增量续传）**：
  - **`WorldState` 差分快照**：将 20+ 动态域（cwd、权限、后台终端、技能、甚至动态工具 `ResponseItem::AdditionalTools`）与上次发送的 `world_state_baseline` 求差，仅把变化项合并追加到历史尾部，直到 Compaction/Rollback 才重建基线。
  - **传输与路由协同**：`prompt_cache_key` 默认绑定 `session_id`（子会话用 `{source}:{parent_thread_id}`），配合 `x-codex-turn-state` 保持后端实例亲和；更进一步在 Responses WebSocket v2 上用 `generate=false` 预热建立 `previous_response_id`，经 `responses_request_properties_mismatch` 严格比对全部配置与前缀无差异后**仅发送新增增量 item**，将网络传输带宽同步从 `O(N^2)` 压至 `O(N)`。
- **Pi（协议层抽象 `TranscriptContext` + 主动经济续命 `CacheWarmer`）**：
  - **System/Tools 事件流化**：`normalizeContext()` 将 Prompt 与 Tool 声明折叠为 Transcript 中的 `SystemMessage` 增量流，`resolveTranscriptTools()` 按底层厂商能力三级自适应（`"changes"` 如 Anthropic `inline-tools-2026-09-15` / OpenAI `additional_tools` 直接流内增删；`"additions"` 仅删除时折叠；`"none"` 回退头部重放）。
  - **厂商细粒度黑科技**：针对 Anthropic 注入永不可见的 `DEFERRED_TOOL_PLACEHOLDER`，从第 1 轮就把服务端隐式动态工具脚手架锁定进缓存前缀；支持 Anthropic Message Threads（10k LRU 前缀哈希续传）。
  - **经济模型驱动 `CacheWarmer`**：长耗时工具执行或空闲临近 TTL 过期时，计算 `warmCost` vs `missCost * continuationProbability`，仅在期望净节省达标且未超 `refreshDeadlineAt`（防电脑休眠醒来误付全价缓存写）时，发 `1-token` + `disableContinuation: true` 续命请求并独立记账。

#### 3. 核心取舍与面试切入点
- **核心取舍**：Claude Code 与 Codex 依托自有第一方 API，可打通服务端特性（1h TTL、WebSocket `previous_response_id`、服务端 Context Editing）；Pi 必须服务 40+ 异构 Provider，因此必须把“增量前缀协议”下沉成 `pi-ai` 的能力降级矩阵，并用客户端 `CacheWarmer` 补齐短 TTL 痛点。
- **面试高分切入点**：谈到 Prompt Cache 绝不能只背“把 System Prompt 放前面”，要立刻抛出三个反直觉实战规律：① **中途切小模型（如 100K 历史切 Haiku）反而更贵**（跨模型 100% Cache Miss，应派发精简 Subagent）；② **工具增删与模式切换如何保缓存**（`defer_loading` 占位、流内增量、工具化状态切换）；③ **缓存维护的经济学权衡**（`clear_at_least` 批量清理摊薄重写成本、`CacheWarmer` 的期望收益公式与休眠保护）。

---

### 难点 2：长程上下文治理与 Compaction 工程

#### 1. 本质矛盾
1M 上下文窗口并非银弹：Transformer 自注意力的 `O(N^2)` 交互导致注意力预算稀释（**Context Rot**），模型在长上下文中检索精度和遵循率渐进退化，甚至出现临近上限提前草草收尾的 **Context Anxiety**；但若过早或粗糙压缩，又会丢失精确文件路径与早期约束，或因大工具输出触发“刚压缩完又撑爆”的 **Auto-Compact Thrashing**、破坏加密 Thinking Block 签名链、或在压缩期间阻塞用户数十秒形成严重尾延迟。

#### 2. 三家工程解法对比
- **Claude Code（四级治理漏斗 + Context Reset + 会话/窗口解耦）**：
  - **L0 源头控膨**：Bash 超 ~30K 字符 / MCP 超 25K Tokens 落盘仅留路径 + 2K 预览。
  - **L1 无摘要清理**：客户端微压缩 + API 服务端 **Context Editing**（`clear_tool_uses_20250919` 配合 **`clear_at_least`** 批量清理避免每轮炸缓存；`clear_thinking_20251015` 合法保留/清理签名思考块）。
  - **L2 预计算与保真压缩**：1M 窗口默认在 ~400K 处触发，支持 `SessionCompactTrigger: 'precompute'` 后台预计算实现近瞬时换入；压缩走 Cache-Safe Forking，支持 `Compact Instructions` 与压缩后自动重加载 `CLAUDE.md` + 最近访问的 5 个关键文件；配备**连续 3 次失败熔断**与 Thrashing 检测；平台层下沉为 `compact-2026-09-04`。
  - **L3 Context Reset 与 Managed Agents 解耦**：对抗 Context Anxiety 时彻底清窗并以结构化交接文件重启；Managed Agents 把持久化 Session 日志与易失 Context Window 彻底分离，防止有损压缩不可逆丢数据。
- **OpenAI Codex（混合精准记账 + 三种模式 + 后台投机异步压缩）**：
  - **混合 Token 会计**：以服务端真实 `token_info`（精确记录对应的 `last_server_reported_usage_item_count`）为锚点，仅对尾部增量（含预处理后图片分辨率估算）做本地估算，支持 `Total` 与 `BodyAfterPrefix` 两种自动压缩计数范围及 Post-Turn 预防性阈值。
  - **三种模式**：主力 **Remote Compaction V2**（先裁剪超长工具输出，发 `ResponseItem::CompactionTrigger` 生成服务端加密/不透明压缩项，保留 64,000 Token 最近用户消息、待投递邮件、标记工具输出与图片预算）；第三方模型用 **Local Summarization**（`20,000` Token 保留，若压缩本身溢出则循环 `remove_first_item()` 腾空间）；预算受控场景支持 **Token-Budget Window Reset**（直接开启新 `ContextWindowId`）。
  - **杀手级优化：后台投机异步压缩（Speculative Async Compaction）**：达预触发阈值时，基于 `Arc<Vec<...>>` CoW 零拷贝快照在后台并发跑 Remote V2，记录 `CompactionAttempt`（含 `history_version`/`model_slug`/`compaction_hash`/`auth_owner`）与切点 `CompactionPrefix { generation, len, auth_owner }`；真正撞线时原子校验版本未变，用压缩结果替换切点前内容并**无缝拼接运行期间新产生的 live suffix**，将数十秒压缩尾延迟降至近零。
- **Pi（纯文本抗幻觉 + Split-Turn 双摘要 + 投影一致性）**：
  - **严格切割与 Split-Turn 双摘要**：默认 `reserveTokens: 16384`、`keepRecentTokens: 20000`；合法切割点**绝不落在 `toolResult` 上**（防拆散调用对）。若单次超长重构回合独自撑爆 `keepRecentTokens`，触发 **Split-Turn 双摘要**：一段增量更新历史摘要，另一段用专用 `TURN_PREFIX_SUMMARIZATION_PROMPT` 摘要当前未完结回合的原始意图与进展并拼接。
  - **防幻觉与文件防失真**：通过 `serializeConversation()` 将对话序列化进 `<conversation>` 纯文本单消息再总结，拒绝含 `toolCall` 的摘要响应与 `stopReason === "length"` 截断摘要；显式跨多轮压缩累积 `<read-files>` 与 `<modified-files>` 防止路径失真；摘要请求强制 `cacheRetention: "none"` 避免为一次性摘要付高额缓存写费；一旦发生 `compaction` 或 `context_edit`，拒绝采信过期 `usage` 防止重复误触发；溢出恢复严格限制 `_overflowRecoveryAttempted` 仅 1 次有界 compact-and-retry。

#### 3. 核心取舍与面试切入点
- **核心取舍**：Codex 的后台投机异步压缩+`Arc` CoW 尾延迟最低、架构最工程化，但高度依赖服务端 Remote Compaction 语义与版本一致性校验；Claude 的四级漏斗最贴合长程交互体验（含 `/rewind` 局部定向摘要）；Pi 的纯客户端算法完全不绑定单一厂商，Split-Turn 与防幻觉细节最值得自研多模型 Harness 直接抄作业。
- **面试高分切入点**：重点辨析 **Compaction vs Context Reset vs Subagent 隔离** 的适用边界，并主动点破两大真实生产坑：① 服务端工具（如 WebSearch）子调用会虚高 `cache_read_input_tokens` 导致客户端阈值误判；② 单回合 40 次工具调用撑爆窗口时，普通按 Turn 切割会失效，必须引入 Split-Turn 切分与过期 `usage` 失效保护。

---

### 难点 3：Agent Loop 状态机、工具并发控制与 Steering 引导

#### 1. 本质矛盾
现代 Agent Loop 需要同时满足五个相互拉扯的目标：① **极低延迟**（模型流式输出多个工具调用时尽早并发执行）；② **状态一致性**（读写竞争、同名文件并发写入、UI 弹窗互斥）；③ **确定性协议顺序**（写回历史与发给 LLM 的 `toolResult` 必须与 `toolCall` 严格对应）；④ **实时可干预性（Steering / Interrupt）**（用户随时插话纠偏或强停而不丢消息、不漏计费）；⑤ **故障收敛**（防截断半成品执行、防 Hook 死循环）。

#### 2. 三家工程解法对比
- **Claude Code（读写分类调度 + 双通道中断/排队 + 局部失败隔离）**：
  - **并发与错误隔离**：同响应内只读工具（`Read`/`Glob`/`Grep` 及 `readOnlyHint: true` 工具）并发执行，状态修改工具（`Edit`/`Write`/`Bash`）串行执行；`v2.1.72` 起仅 `Bash` 失败会级联取消同批兄弟调用，`Read`/`Glob`/`WebFetch` 失败不误杀并发兄弟；修正 `sleep`/`browser_wait_for` 后的并发保序竞态。
  - **实时 Steering**：硬中断 `Esc` 通过 `AbortSignal` 立即终止前台工具并允许 `Up` 键恢复 Prompt；软引导消息进入 `SessionAppendDoor: 'queue'`，在**当前运行中工具返回后、同一 Turn 下一次模型请求前**立即注入；审批弹窗还支持按 `Tab` 附言，选 `No` + 附言时将拒绝原因作为 Tool Result 返回并保持当前 Turn 换方案。
  - **循环熔断**：`Stop` Hook 连续 8 次阻断且无工具调用即强制放行。
- **OpenAI Codex（非阻塞控制面 + `ActiveTurn` 三态 + 边流边派发 `FuturesOrdered` + 单把 `RwLock`）**：
  - **零阻塞控制面**：`submission_loop` 用 `tokio::select! { biased; ... }` 监听 6 类事件，耗时 Task 全部异步 spawn，确保 `Op::Interrupt`/审批/Steering/邮箱永不被阻塞。`ActiveTurn` 通过 **`Preparing → Running → Finishing`** 三阶段与 `input_barrier()` 解决临界窗口期 Steering/跨 Agent 邮件丢失或乱序问题。
  - **边流边派发 + 单把 `RwLock` 写屏障**：不等响应 `Completed`，每收到 `ResponseEvent::OutputItemDone` 立刻 spawn 工具并将 Future 推入 `FuturesOrdered`；`ToolCallRuntime` 仅靠一把 **`Arc<RwLock<()>>`**——并行工具拿 `read().await` 并发跑，互斥写工具拿 `write().await` 自动形成公平写屏障（等前面读完、挡后面读抢跑），流结束后按 `FuturesOrdered` 源序收集写回历史。
  - **可计费中断**：抢占/中断时支持 `ResponseInterrupt::Drain`/`Cancel`，对普通 HTTP SSE 置 `wait_for_bill_only = true` 丢内容但等终态账单结算，避免重复计费或状态撕裂。
- **Pi（双层循环 + 三阶段并发管线 + `realpath` 文件锁 + 截断安全熔断）**：
  - **三阶段并发管线（v1.11.0）**：默认 `toolExecution = "parallel"`（任意工具声明 `executionMode === "sequential"` 则整批降级顺序执行）——**Phase 1 顺序 Preflight**（校验参数 + `beforeToolCall`，防止权限弹窗并发竞态）→ **Phase 2 `Promise.all` 并发执行**（按完成序发 `tool_execution_end` 实时刷 UI）→ **Phase 3 严格源序提交 `toolResult`**；同文件写冲突由 `withFileMutationQueue(s)` 按 `realpath` + 大小写归一化锁串行化（异文件仍可并行！），且不在 `abort` 回调中提前 reject 防止落盘未结束即释放锁。
  - **回合边界 Steering + Follow-up 双队列**：v1.11.0 在并行执行下刻意选择**不跳过当前消息已发出的工具调用**，而在 `turn_end` 后（及耗时 `prepareNextTurn` 后）拉取 Steering 队列；外层循环仅在无工具且 Steering 为空时消费 Follow-up 队列，默认 `"one-at-a-time"` 防止连发消息灌爆节奏。
  - **截断安全熔断 & 背压事件**：`stopReason === "length"` 时 `failToolCallsFromTruncatedMessage()` 拒绝执行整条消息内所有可能被流式 JSON 容错闭合的残缺工具调用；`Agent.processEvents()` 串行 `await` 所有事件监听器，保证 `waitForIdle()` 唤醒时磁盘持久化一定落完。

#### 3. 核心取舍与面试切入点
- **核心取舍**：并发粒度上，Codex 做到“边流边派发 + 全局单把 `RwLock` 读写屏障”（吞吐最高、并发模型极简），Pi 做到“响应收完后三阶段并发 + `realpath` 文件级细粒度写锁”（异文件编辑也能并行，且 Preflight 串行彻底避免 UI 弹窗冲突），Claude Code 走“按工具类别分只读并发/写串行 + 局部错误隔离”。Steering 语义上，并行工具一旦全部启动，半路强行跳过剩余工具会导致文件系统半成品，因此 Pi v1.11.0 转向回合边界注入，而 Codex 借助流式 `Drain` 抢占在采样阶段和下一轮采样前优雅切入。
- **面试高分切入点**：重点展示 Codex `FuturesOrdered` + `Arc<RwLock<()>>` 应对 `[read(A), patch(A), read(A)]` 的零 DAG 公平屏障、Pi `stopReason === "length"` 截断防半成品执行的隐蔽安全价值、以及 `ActiveTurn` `Preparing/Finishing` 临界态防丢消息设计。

---

### 难点 4：代码编辑准确率与交互式终端执行引擎

#### 1. 本质矛盾
Coding Agent 最昂贵的失败往往不是推理错误，而是“想法全对但 Edit/Patch 失败重试 3 轮”或“一条构建/监听命令卡死终端、打爆堆内存、撑爆上下文”。核心矛盾在于：① **LLM 极不擅长行号算术与不可见字符**（缩进、行尾空格、弯引号/破折号、CRLF/BOM）；② **真实工程终端既有一次性命令，又有 REPL/Dev Server/交互式测试**，且输出体量从几字节到数十 GB 跨度极大。

#### 2. 三家工程解法对比
- **代码编辑引擎对比**：
  - **Claude Code（`Edit` 精确替换 + 五重确定性校验）**：放弃 Unified Diff，用 `Edit(old_string, new_string, replace_all?)` 规避 hunk 行号计数；强制五重校验：① `Read` deny 前置封杀；② 先读后改（旧模型强制，2026 新模型无弹窗且 `Read` 可用时放宽，单文件无管道 Bash 读也算数）；③ 严格逐字符匹配（拒绝危险模糊猜改）；④ 唯一性约束；⑤ **Stale File 并发容错**（外部修改后只要 `old_string` 仍精确唯一匹配即放行并附注提醒）。额外修复了 >1 GiB 编辑 OOM、弯引号被误转直引号、拒绝修改非 UTF-8 文件防乱码。
  - **OpenAI Codex（无行号 `apply_patch` + 四级模糊匹配 + 500ms 流式 Diff）**：自研无行号 Lark 文法（`@@ 语义上下文锚点`、`*** Move to:`、`*** End of File`），单次调用支持多文件 Add/Delete/Update/Move；`ParseMode::Lenient` 剥离模型误加的 heredoc；`seek_sequence` 实现**四级退化匹配**（Pass 1 精确 → Pass 2 `trim_end()` → Pass 3 `trim()` → Pass 4 Unicode 破折号/弯引号/NBSP 归一化）；`StreamingPatchParser` 边收 Token 边以 500ms 节流向 UI 推送实时 Diff。
  - **Pi（多块原子编辑 + 最小影响行写回 + 字节级格式保真）**：`edit` 支持 `edits: [{ oldText, newText }]` 单文件多块原子替换（先全量校验唯一与无重叠，再按偏移倒序替换，任一失败整批中止）；`prepareEditArguments()` 在 Schema 校验前修整 LLM 畸形 JSON 字符串参数；先精确后 NFKC/尾空/引号/破折号/特殊空白模糊匹配，但通过 **`widenReplacementsToLines()` 仅把触及行写回规范化空间，未触及行 100% 保持原字节**；精细保留 UTF-8 BOM 与混合 CRLF/LF/CR；`getDiffWindows` 仅取变更前后 **32 行局部窗口**算 Diff，耗时与文件总大小解耦；`readCandidates()` 容错 macOS 截图 `U+202F` 窄空格/法语弯撇号路径。
- **交互式终端执行与防爆引擎对比**：
  - **Claude Code**：非交互独立 Shell（仅主会话前台退出码 0 的 `cd` 延续 CWD，超范围自动重置；环境变量不延续），前台 120s 超时**自动转后台**（不强杀）；输出流写工作文件 **超 5 GB 强杀**，成功默认内联 ~30K 字符（可调至 128K），超限落盘（上限 64 MiB）返回路径 + 2K 预览；失败内联 ~10K 头尾摘要，内置 `grep`/`rg`/`diff` 等良性退出码 1 白名单；Linux/WSL 统一 memory cgroup 限内存且**强制豁免安全门控 Hook**防 OOM Killer 误杀防线。
  - **OpenAI Codex（Unified Exec 64 路 PTY 池）**：用 `exec_command` + `write_stdin` 统一一次性与交互式终端，维护最多 64 个 PTY 进程；注入 `NO_COLOR=1`/`PAGER=cat`/`CODEX_CI=1` 防分页阻塞，Turn 初预热 Shell Snapshot；**Yield 异步协议**（`yield_time_ms` 250ms–30s，未退出返回 `session_id` 由 `write_stdin` 续读或发 `\u{3}` Ctrl-C）；对提权/无沙盒终端写入 stdin 执行 **`stdin_approval.rs` 二次审批**（上限 8,000 字节）防交互注入；双层防爆——底层 `HeadTailBuffer<1 MiB>`（50% 头 `Vec` + 50% 尾 `VecDeque`）防内存爆，上层经 `codex-utils-output-truncation` 截断（Unified Exec 默认上限 `10,000` Token，MCP 迭代收敛预算适配 JSON 转义膨胀）防上下文爆，Rollout 落盘限 64 KiB。
  - **Pi**：`bash` 走 Unix `detached: true` 独立进程组 + `killProcessTree` 整组清理；监听 `exit` 抛出 **`ShellTimeoutError` 明确诊断“命令已退出但孤儿后台子进程未关管道导致挂起”**；`OutputAccumulator` 内存限 `2 * 50KB = 100KB` 滚动尾窗，超限自动刷 `.log` 临时文件防堆 OOM；`truncate.ts` 严格 **2,000 行 / 50KB** 双上限（`read` 保头 `truncateHead`、`bash` 保尾 `truncateTail` 且按 UTF-8 continuation bytes 与 UTF-16 代理对安全截断），同时为 Codemode 编程调用方提供高达 **1MB** 的 `structuredContent`。

#### 3. 核心取舍与面试切入点
- **核心取舍**：严格精确匹配（Claude）零误伤但依赖强模型输出保真；四级模糊补丁（Codex）多文件吞吐最高但需要模型对齐定制 Lark 文法；Pi 在“精确优先 + 模糊兜底 + 最小影响行写回保真 BOM/CRLF”之间取得了极佳平衡。终端侧，Codex 的真 PTY 池对 REPL/交互 CLI 支持最完整，但也因此必须补上 `write_stdin` 二次审批漏洞。
- **面试高分切入点**：① 为什么三家都抛弃标准 `git diff`（行号算术短板）？② 为什么输出截断必须区分 `read`（保头）与 `bash`（保尾），且流式捕获层（防进程 OOM）必须与模型返回层（防 Context 爆）双层解耦？③ Codex 的 `write_stdin` 提权逃逸与 Pi 的“孤儿管道挂起诊断”是极佳的实战加分案例。

---

### 难点 5：纵深安全模型与 OS 级沙盒隔离

#### 1. 本质矛盾
Coding Agent 拥有读敏感文件、改代码、跑任意 Shell 和联网的能力，同时不断消费不可信外部输入（第三方仓库、PR、网页、MCP 返回值），面临**间接 Prompt Injection**、**仓库投毒 RCE**、**数据外泄**和**人工审批疲劳（Anthropic 实测 Manual 模式 93% 弹窗被直接点同意）**四重威胁。纯正则黑名单极易绕过，纯 AI 分类器仍有漏报且防不住用户被钓鱼直注，纯域名白名单仍会被合法域名上的攻击者账号 API 绕过。

#### 2. 三家工程解法对比
- **OpenAI Codex（最深度的 5 层 OS 内核纵深防御）**：
  1. **L1 预主函数加固**：`#[ctor::ctor]` 禁 core dump、禁 `ptrace`、清 `LD_*`/`DYLD_*`。
  2. **L2 三平台 OS 内核沙盒**：
     - **macOS**：强绑定 `/usr/bin/sandbox-exec` + 类 Chromium `(deny default)` Seatbelt，保护 `.git`/`.git/hooks`/`.codex` 只读、屏蔽凭据文件、网络锁回环代理。
     - **Linux**：**2026 全面弃用纯 Landlock 承担写隔离**（`linux_run_main.rs:344-346`，因无法隔离挂载视图与 App-Server Socket），采用**预密封带摘要校验内置 `bwrap` + 两阶段启动 + Seccomp-BPF**（精准封堵 `ptrace`、`process_vm_readv/writev`、`request_key`、`io_uring_*`、`AF_VSOCK` WSL2 逃逸、x86_64 **x32 ABI `nr | 0x4000_0000`** 绕过，内阶段恢复 AppArmor 清掉的 `PR_SET_PDEATHSIG`）。
     - **Windows**：`windows-sandbox-rs` + 独立同级 crate `windows-sandbox-service`，Restricted Token/AppContainer + NTFS `deny_read_acl` + `no_reparse_dir` 防重解析点逃逸 + ConPTY + **WFP 内核防火墙**。
  3. **L3 托管网络代理与凭据隔离（`codex-network-proxy`）**：HTTP CONNECT/SOCKS5/MITM 域白名单 + 动态域名审批；**Credential Broker / Secret Substitution / AWS SigV4** 让沙盒进程只见占位符，真实密钥由宿主机代理出站注入。
  4. **L4 静态 AST + Starlark 规则 + 不可降级铁律**：`tree-sitter-bash` & `command_safety/powershell_tree_sitter.rs` 区分“白名单纯词序列 Fail-Closed”与“复杂 AST 递归 8 层剥壳危险扫描”；Starlark `execpolicy` 支持解析期正反例自测与强制真人 `prompt-user`，并用 80+ 条 `BANNED_PREFIX_SUGGESTIONS` 禁止记住 `bash -c`/`python -c` 类泛化规则；`ToolOrchestrator` 严守 **`has_denied_reads` 存在时绝不允许退化到无沙盒重试**。
  5. **L5 AI Guardian**：隔离的 `GuardianReviewSession` + `ShadowTranscript`（900 Token 根消息预算）做语义风险评审。
- **Claude Code（确定性遏制 + Reasoning-Blind 概率分类器破除 93% 审批疲劳）**：
  - **信任门控与语法防注入**：修复 Pre-Trust-Dialog RCE 后将项目配置/Hook/MCP 全部推迟至信任目录后加载；严格 `deny > ask > allow`；Bash 静态解析拆解复合命令/控制流，拦截未加引号 glob 注入（如文件名 `-delete`）、`ps auxe`、`docker -H`、Windows UNC 路径，且企业级支持 MDM + `hipaa-default`/`sec-default` 内置 Mod 强制锁定。
  - **Auto Mode 两阶段 Reasoning-Blind 分类器（2026 默认模式）**：剥离全部 Assistant 文本（防模型“说服”分类器）和全部 Tool Outputs（结构性免疫间接 Prompt Injection），仅看用户原话 + 裸工具载荷；Stage 1 单 Token 过筛（8.5% FPR / 6.6% FNR）→ 仅 8.5% 进 Stage 2 CoT 且**复用 Stage 1 缓存前缀**将 FPR 降至 **0.4%**（真实流量 n = 10,000；合成外泄 FNR 5.7%，n = 1,000；真实过度积极 FNR 17%，n = 52）；连续 3 次或累计 20 次阻断升级人工；叠加输入层 **Prompt-Injection Probe** 与 Subagent 双向交接审查。
  - **OS 沙盒与漏洞倒逼升级**：`@anthropic-ai/sandbox-runtime`（macOS Seatbelt / Linux `bwrap`+`socat`+宿主机代理）实测**减少 84% 弹窗**；`v2.1.187` 引入 `sandbox.credentials`、`v2.1.341` 默认隐藏 `~/.ssh`/`~/.aws`/`gcloud` 等凭据、`v2.1.354` 新增 `sandbox.filesystem.ask`；针对“红队钓鱼直注 25 次成功 24 次”与“Cowork 白名单 `api.anthropic.com` + 攻击者 Key 经 Files API 外泄（Allowlist = Capability Grant）”，Cloud/Cowork 升级为无凭证 VM + **防御性 MITM Proxy 校验会话签发 Token**。
- **Pi（诚实威胁模型：把隔离交给基础设施，把信任门控留给应用层）**：
  - 明确声明“当 Agent 既能写代码又能执行 `bash` 时，应用层精细权限弹窗本质是安全剧场”，核心不内置命令/文件权限拦截器，而是引导在 Docker / OpenShell / Gondolin（替换 Pluggable `Operations` 路由进 Linux micro-VM）中运行；自身专注做好两道硬防线：**`project-trust.ts` 项目级信任门控**（非交互默认不信任，阻断恶意仓库 `.pi/` 扩展与 MCP 自动执行）与 `.npmrc` 供应链加固（`save-exact=true`、`min-release-age=2`、`--ignore-scripts`），以及 `pi-env` 无凭证远程守护进程隔离 API 密钥。

#### 3. 核心取舍与面试切入点
- **核心取舍**：安全不是单点选择而是威胁模型匹配——个人本地高频探索可选 Pi + 容器；大众开发者直接在本机日常跑必须用 Claude Auto Mode + Seatbelt/`bwrap` 解决审批疲劳；企业高敏与无人值守必须上 Codex 的 Credential Broker + 不可降级内核沙盒或 Claude Cloud 无凭证 VM + MITM Token 校验。
- **面试高分切入点**：直接甩出三个教科书级安全洞见，几乎稳杀安全追问：① **Reasoning-Blind 的取舍**（为什么必须剥离 Assistant 文本和 Tool Result，牺牲了什么溯源能力）；② **Allowlist = Capability Grant**（为什么放行 `api.anthropic.com` 仍会数据外泄，需 Credential Broker 或会话 Token 校验）；③ **Linux 沙盒内核逃逸暗坑**（为什么 Landlock 不够要换 `bwrap`+Seccomp，以及 `io_uring`、x32 ABI、WSL2 `AF_VSOCK`、`write_stdin` 注入）。

---

### 难点 6：会话持久化、无损回溯与可恢复性

#### 1. 本质矛盾
长程 Agent 会话需要同时满足看似冲突的诉求：① **高频追加写且防 `SIGKILL` 损坏**；② **毫秒级列表检索与多 Agent 关系查询**；③ **任意历史点无损回溯/分叉探索（不破坏审计与旧分支）**；④ **万行历史快速恢复不 OOM**；⑤ **云端/常驻进程崩溃后精确恢复（含工具调用非幂等语义与多步脚本状态）**。

#### 2. 三家工程解法对比
- **Claude Code（JSONL 转录 + 独立 Checkpointing + 双写与非幂等自愈）**：
  - 本地按项目路径哈希流式追加 JSONL（含 `uuid`、父链接、`compact_boundary` 等）；区分 `--resume`（同 ID 续写，后台运行中自动 `claude attach`）、`/branch`（进程内分叉，保留临时授权与在途后台任务）、`--fork-session`（跨进程分叉，防双进程写花同一 JSONL）。
  - **独立于 Git 的 Checkpointing**：每 Turn 对内置文件编辑保存快照（保留最近 100 点 + 永保每文件首快照），支持 5 种 `/rewind`（含 `Summarize from/up to here` 局部压缩，回退后命中旧热缓存）；明确边界——不追踪纯 Bash 未纳管文件、后台 Subagent、Symlink。
  - **云端/SDK 可恢复性**：SDK 采用本地盘 + 外部 `sessionStore` **Dual-Write**；云端宕机恢复时不再盲目重放未完成工具，而是显式告知模型“已发起但结果未知”防重复副作用；Dynamic Workflows 具备 **Replay Journal** 幂等跳过已完成子 Agent。
- **OpenAI Codex（JSONL 权威源 + SQLite 64 Migrations 索引 + 零拷贝 Reference Fork）**：
  - **双引擎经典解耦**：`~/.codex/sessions/rollout-<ts>-<id>.jsonl` 作为不可变权威事实源（**13 类 `RolloutItem`**，后台 `RolloutWriterTask` 持 `WriterLockGuard` 写盘，`thread/revert` 生成带 `_<rollout_id>` 新不可变文件）；**SQLite State DB（64 migrations）** 专司线程列表、父子派生边图谱、记忆与附件索引，损坏可从 JSONL 无损重建，并提供 `migrate-nfs-db` 退 WAL 防 NFS 锁损坏。
  - **`O(tail)` 检查点恢复**：`reconstruct_history_from_rollout` 倒序定位最新 `RolloutItem::Compacted` 直接载入 `replacement_history`，只重放尾段并精准还原 `WorldState` 基线、`GuardianHistoryCheckpoint` 与 `ThreadRolledBack` 丢弃段；App-Server 断线重连补发未完成 Item 及最新 20K 输出。
  - **零拷贝引用分叉**：除拷贝式 Fork 外，支持 `ForkPersistence::Referenced`（仅记录父 `HistoryPosition` 基线，不拷贝大文件且锁定父前缀与推理强度 pin 复用 KV Cache）。
- **Pi（单一 Append-Only 树形 JSONL + `ContextEditEntry` + `pi-durable` 崩溃自愈）**：
  - **单文件 DAG 树形会话（v3，11 类 `SessionEntry`）**：每行带 8 位短 hex `id`/`parentId`；惰性 `openSync("wx")` 在首条消息才建盘，写盘异常立即内存回滚防悬空父指针；1 MiB 固定 Buffer 分块流式加载防 OOM。
  - **全非破坏性分支与编辑**：同文件 `branch()` 仅拨动 `leafId` 指针；`branchWithSummary()` 计算旧/目标叶子 **LCA（最近公共祖先）** 生成探索摘要挂接新分支；失败重试隐藏与扩展改写全部追加 **`ContextEditEntry`** 按分支隔离生效，由统一 `buildSessionProjection()` 投影生成模型视图。
  - **从内存态迈向可恢复持久化（`pi-durable` + `pi-codemode`）**：`pi-durable` 采用“先事务落盘再对外展示”，崩溃重启自动续跑未完结 Turn 并计入重试上限防无限崩溃循环；配合 `pi-codemode` 的确定性重放沙箱精准恢复多步脚本中断点。

#### 3. 核心取舍与面试切入点
- **核心取舍**：全量塞进 SQLite 会牺牲人工 `jq` 排查、崩溃追加鲁棒性与不可变回滚，因此 Codex 的“JSONL Source of Truth + SQLite 可重建索引”是生产多端平台的黄金范式；Pi 的“单文件树形 JSONL + `context_edit` 逻辑视图”把无损回溯、多分支探索和重试审计统一到极简数据结构中；Claude 的独立 Checkpointing 则精准补齐了“对话回退必须同步回滚本地代码文件”的产品刚需。
- **面试高分切入点**：① 为什么三家都不直接用 `git stash` 做 Checkpoint（避免污染用户工作区/reflog/未初始化 Git 目录）；② 为什么双存储要以 JSONL 为权威源、SQLite 为派生索引（兼顾崩溃安全与列表查询，且能处理 NFS WAL 坑）；③ 宕机恢复遇到“已发出的非幂等写工具”怎么处理（Claude 明确汇报结果未知 vs Pi Durable + Codemode 确定性重放日志）。

---

### 难点 7：MCP 上下文膨胀治理与扩展架构设计

#### 1. 本质矛盾
MCP 解决了 Agent 接入外部 SaaS/开发工具的标准协议问题，但一旦接入 5–10 个 Server（数十至上百工具），立刻爆发三大痛点：① **Context Bloat**（Pi 实测 Playwright MCP 21 工具吃掉 13.7k Tokens，Chrome DevTools MCP 26 工具吃掉 18k Tokens，开局还没干活先丢 7%–9% 窗口）；② **Cache 抖动与启动阻塞**（动态连断 MCP 改写工具表炸缓存、串行握手拖慢冷启动）；③ **中转噪音与扩展安全边界**（多步调用的巨型 JSON 中间结果全灌入 LLM 上下文；第三方插件/Hook 可能劫持策略或污染 stdio 协议流）。

#### 2. 三家工程解法对比
- **MCP 膨胀治理：三家从不同起点殊途同归于 “ToolSearch + Code Mode”**：
  - **Claude Code**：① **MCP Discovery Cache** 缓存工具列表免首轮握手阻塞，首次调用才建连；② 默认启用 **`defer_loading: true` + `ToolSearch`**（首轮仅放固定顺序轻量存根锁死缓存，按需拉 Schema）；③ 超 25K Token / 50K 字符 MCP 结果自动落盘；④ 实验性 **Code Mode (`REPL`)** 支持 JS 单步编排多工具调用。
  - **OpenAI Codex**：① 后台并发预热 MCP，仅阻塞等待本轮显式引用的 `required_servers`；② 6 级工具暴露策略 + **BM25 `ToolSearch`**；③ 主干内置 **嵌入式 V8 Isolate Code Mode**（`--jitless` 可选，禁用 Maglev/Turbolev 修复混杂 `Array.prototype.sort` 漏洞），让模型写 JS 批量过滤编排，所有嵌套工具回调经 `ToolCallSource::CodeMode` **仍走核心权限与审计流水线**。
  - **Pi**：① 不污染 Core，将 `mcp`/`codemode`/`tool-search` 全部实现为 **`replaceable: true` 可替换内置扩展**；② MCP 默认走 **`exposure: "codemode"`**（QuickJS-WASM 沙箱，运行在 Worker 线程或 Cloudflare Durable Object 防阻塞主线程）：系统提示仅用 ≤4096 字符列命名空间，脚本内调 `api()` 查紧凑 TS 声明、并发调用并就地过滤超大载荷，**中间结果永不进入 LLM 上下文**；提供按分支落 JSONL 的 `store`/`load` 状态与 **`sandbox.start()` 确定性重放**（冻结虚拟单调 `Date.now()`、固定随机种子、UTC、禁 `WeakRef`、按序投递结果）；同时支持 `deferred` + BM25 `tool_search`、60s 挂起等后台连接（`PENDING_WAIT_MS = 60_000`）与独立 `pi-mcp` **无状态 MCP `2026-07-28`** 协议。
- **扩展架构与安全边界对比**：
  - **Claude Code**：声明式 Classic Hooks（33+ 事件，支持 `if` 快速过滤免无谓 fork 进程、`onFailure: "block"` Fail-Closed）+ 沙盒化进程内 **Mods**（无 DOM/Node API、洋葱中间件、`hipaa-default`/`sec-default` 外层锁定防低权插件越权）+ Skills（三级渐进披露 + `` !`cmd` `` 预执行 + 确定性脚本免代码进上下文）。
  - **OpenAI Codex**：编译期强类型 `ext/extension-api`（23 个 `pub trait` 反转解耦 15+ 核心能力）+ 14 事件外部 Hooks（`allow_managed_hooks_only` 企业锁定）+ `#![deny(clippy::print_stdout, clippy::print_stderr)]` 严禁库污染 stdio + Skills 按需拉起 MCP 依赖。
  - **Pi**：极致开放的进程内 TS Extensions（40+ 事件、全维度注册 Tool/Provider/VirtualModel/Renderer，`jiti` 懒编译 + SEA/Bun 静态 `VIRTUAL_MODULES`、`runtime.invalidate()` 防切换会话后旧 `ctx` 回调竞态）；RPC 模式通过 `output-guard.ts` 劫持 `process.stdout.write` 把误打的 `console.log` 重定向至 `stderr` 保护 JSONL 协议通道；Skills 用 `copyString()` 消除 V8 sliced-string 内存钉死。

#### 3. 核心取舍与面试切入点
- **核心取舍**：V8（Codex）性能极强但需盯紧 JIT 安全补丁与原生二进制体积；QuickJS-WASM（Pi）体量极小、天然无宿主机能力且极易实现确定性重放（适配持久化工作流与 Cloudflare Workers），但需放独立 Worker 防同步阻塞事件循环。扩展侧，Claude Mods 偏企业强治理隔离，Codex `extension-api` 偏内核编译期模块化，Pi Extensions 偏极客全开放可塑。
- **面试高分切入点**：直接给出 **MCP 工具暴露四象限对比**（Direct 全量 → Deferred + BM25 ToolSearch → CLI+README 渐进披露 → Sandboxed Code Mode），讲清 Code Mode 不仅省了首轮 Schema Token，更消除了多步编排的“中间巨型数据往返上下文 + 多轮推理延迟”双重税；再补一句 Codex 如何保证 Code Mode 嵌套调用不绕过权限管线、Pi 如何实现确定性重放。

---

### 难点 8：多 Agent 协作编排与「去束缚（Unhobbling / Bitter Lesson）」演进规律

#### 1. 本质矛盾
多 Agent 协作看似能无限水平扩展，但工程上隐藏四大反噬：① **成本与缓存双杀**（Anthropic 实测强制拆成固定角色专家 Subagent 在企业客服基准上反增 **~55% 成本**，因重复检索且缓存分散）；② **多 Agent 信任升级（Trust Escalation）**（主 Agent 误把子 Agent 返回当高信任内部指令，沦为间接注入跳板；或子 Agent 角色配置越权）；③ **工作树写冲突与崩溃重跑浪费**；④ **支架过时反噬（Bitter Lesson / Harness 假设过时律）**——昨天为弱模型写的强规则、强规划工具、强制子代理编排，在新模型上会变成纯枷锁，实测拉高 **11%–89% 成本**，甚至因**设置过小的 Token 预算倒计时**导致完成率暴跌（41% vs 100%）。

#### 2. 三家工程解法对比
- **多 Agent 协作治理**：
  - **Claude Code（四档场景分层 + 双向安全审查 + Replay Journal）**：按耦合度分层提供 Subagent（高噪音隔离、`isolation: worktree` 且校验拦截逃逸改主检出、默认并发上限 64/低内存 32）、Forked Subagent（精确复用父缓存前缀）、Agent Teams（本地文件邮箱 JSON + 共享 DAG 任务板 + `TeammateIdle`/`TaskCompleted` 质量门控 Hook）、Dynamic Workflows（大规模 Map-Reduce JS 脚本 + **Replay Journal** 断点幂等恢复 + 5s 缓存错峰）；Auto Mode 对派发、回传 `SubagentHandback` 与 Teammate `SendMessage` 均做独立分类器审查。
  - **OpenAI Codex（Multi-Agent V2 层次寻址 + 权限单调收敛铁律 + 邮箱抢占）**：引入 `AgentPath` 层次路径、最大派生深度与并发配额 `agent_execution_limiter`；提供 7 个 V2 工具（`spawn_agent`/`send_message`/`followup_task`/`wait_agent`/`list_agents`/`interrupt_agent`/`stop_agent`）；内置 `default`/`explorer`/`worker` 角色及 TOML 扩展，核心安全铁律是**角色配置只能削减能力、绝不能超越父会话权限边界**（`core/src/agent/role.rs:3-4, 88-102`）；支持异步邮箱唤醒空闲父会话（`WakeOnAgentMessages`）或运行中 `draining_for_mailbox` 抢占，以及父关闭前等待直属子 Agent 收尾的级联关停。
  - **Pi（核心极简克制 + 进程隔离与持久化任务图分层）**：`pi-coding-agent` 核心刻意不内置黑盒 Subagent 与 Plan Mode，避免丧失过程可观测性与“代码 slop”；用户按需加载参考扩展 `examples/extensions/subagent`（`spawn("pi", ["--mode", "json"])` 彻底隔离进程，支持 Single / Parallel 上限 8 并发 4 / Chain，宿主提供 `ExtensionAPI.appendUsage()` 供生产级子代理正式汇总费用，注：该示例本身仅在自身结果展示未调用此 API）；而在云端/常驻产品底座 `pi-durable` 中正式提供可崩溃恢复的 Child Tasks / Task Graph。
- **去束缚（Unhobbling）演进实践**：
  - **Claude Code**：最系统化地将“做减法”上升为架构方法论——随 Opus 4.8/5、Sonnet 5、Fable 5 演进，裁撤 >80% System Prompt、默认关闭 `TodoWrite`/`Task` 工具、Unix 隐藏 `Glob`/`Grep` 回归嵌入式 `bfs`/`ugrep`、将逐步 Evaluator 后移为终态验证并暴露真实预算信号。
  - **Pi**：从诞生第一天就贯彻极简原语（默认仅 4 工具、极短 System Prompt），把会过时的工作流（Plan Mode、Todo、Subagent）全部外移到可插拔 Extension/Skill，并用 `packages/evals` 做 Docker 隔离对照臂评测（含 doc-lift 增益验证），用实证数据检验每段 Prompt/支架是否真有净收益。
  - **OpenAI Codex**：通过 `ext/extension-api`（23 traits）与 `codex-features` 特性开关体系，将高变动能力（Guardian v2→v3、Memories、Code Mode、Multi-Agent V1→V2、TokenBudget）模块化插拔，使核心循环能随模型代际平滑替换支架而不伤主干。

#### 3. 核心取舍与面试切入点
- **核心取舍**：**“先单 Agent + Skills，再 Subagent 隔噪音，最后才上多 Agent 网状团队或 Workflow”**。多 Agent 真正不可替代的价值只有三个：**上下文噪音隔离**、**并行吞吐/竞争假设独立视角**、**独立权限/角色收敛（如只读 Explorer）**；为“分工仪式感”而强拆角色只会翻倍烧钱。
- **面试高分切入点**：如何回答“模型越来越强，Agent Harness 还有护城河吗？”——**做减法去掉的是“替模型思考的脆弱脚手架”（冗长规则、硬编码状态机、强制 Todo），真正沉淀下来且越来越重的护城河是五层系统工程**：① KV Cache 与上下文压缩管道；② 确定性 ACI 工具与字节保真编辑；③ 内核级 OS 沙盒与凭据隔离；④ 可回溯、可分叉、崩溃可恢复的状态与协议层（App-Server / Durable Runtime）；⑤ 可观测与可复现的消融评测体系。

---

## 四、高频面试题库与参考高分答法（16 道精选真题）

---

### A. 架构原理与选型对比题（5 题）

#### Q1：对比 Claude Code、OpenAI Codex、Pi 三大 Coding Agent Harness 的架构范式，如果在企业内部落地，你会如何选型或组合？

- **【考察点】**
  - 是否能跳出“套壳调 API”视角，从**控制面解耦、扩展模型、安全边界、多模型兼容与团队演进成本**五个维度做架构选型。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **范式定性**：
     - **Claude Code**：商业化单主循环极致打磨 + Unhobbling 范式。优势在于对 Prompt Cache、Auto Mode 两阶段分类器、四级上下文压缩、Checkpointing 与 Skills 的产品化闭环，以及云端 Managed Agents（Brain/Hands/Session 解耦，p50 TTFT -60%、p95 >-90%）；约束是核心闭源、深度绑定 Anthropic API 生态。
     - **OpenAI Codex**：Rust 177-crate 系统级协议解耦 + 五层内核沙盒范式。`codex-tui` 已彻底去除 `codex-core` 依赖，所有端经 `codex-app-server` 双向 JSON-RPC 接入；`codex-exec-server` 经 Noise 加密中继统一本地/远程执行；内核沙盒 + Credential Broker 是企业安全标杆。
     - **Pi（v1.11.0）**：TypeScript 极简原语分层（12 packages + 5 apps）+ 树形无损会话 + QuickJS-WASM Codemode 范式。核心优势是零黑盒、强多模型统一抽象（`pi-ai` 覆盖 11 种 `KnownApi` / 40+ Provider）、进程内全维度扩展与面向崩溃恢复的 `pi-durable`。
  2. **场景化选型矩阵**：
     - **内部高敏/合规多端平台（IDE + CLI + 云端隔离执行）**：借鉴 **Codex** 架构——核心引擎与 UI 通过双向 JSON-RPC 解耦，执行面抽象为远程隔离 `ExecutorFileSystem` + 代理层 Credential Broker，配合 JSONL Rollout + SQLite 索引。
     - **需要对接多厂商模型 + 高度定制工作流/评测自研底座**：直接基于 **Pi** 分层理念——抽离 `pi-ai` 级多模型协议与 `TranscriptContext`，用极简 4 工具 + 可插拔 Extensions + WASM Codemode 避免被单厂商绑定。
     - **极致单模型自治研发效率与轻量治理**：吸收 **Claude Code** 的 Cache-Aware 设计法则、Reasoning-Blind 两阶段审批降噪与 Skills 渐进披露。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果你们团队只有 5 个人、3 个月要上线内部 Coding Agent，你会直接用 Rust 写 177 个 crate 吗？”
  - *避坑提醒*：切忌盲目崇拜重型架构。回答应体现工程务实性：小团队首选 **Pi 式 TypeScript 极简分层 + 外部容器/micro-VM 隔离**（快速迭代），同时在第一天就把 **协议边界（RPC/App-Server）**、**Append-Only JSONL 会话格式** 与 **Pluggable Operations（I/O 依赖反转）** 留好，等安全与多端规模上来后再把沙盒/远程执行守护进程下沉为 Rust（正如 Pi 自己在 `pi-env` 中用极小 Rust 守护进程配合 TS 控制面）。

---

#### Q2：为什么 OpenAI 早期尝试将 Codex 暴露为 MCP Server 给 VS Code 使用，最终却放弃该方案转而自研双向 JSON-RPC App-Server？MCP 与 Agent 宿主控制协议的本质边界在哪里？

- **【考察点】**
  - 对 Agent **南北向协议边界**的理解，以及对长生命周期交互状态机语义的抽象能力。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **MCP 的原生定位是“南向工具接入协议”**：核心抽象是“客户端调用单个无状态/短周期工具拿结果”（Request → ToolResult），即便是新引入的 MCP Elicitation / Tasks，也无法优雅建模 Coding Agent 与 IDE/UI 宿主之间的复杂北向控制流。
  2. **Codex App-Server（`codex-app-server-protocol`）必须解决的 5 个北向语义痛点**：
     - **结构化层次原语**：需要一等的 `Thread / Turn / Item` 状态机与 `item/started → item/*/delta → item/completed` 细粒度流式事件（文本、Reasoning、500ms 节流实时 Diff、命令输出）；
     - **高频双向 `ServerRequest` 回调**：引擎需反向向宿主发起命令审批、补丁审批、网络域名审批、结构化提问、动态工具执行等阻塞/挂起请求（`common.rs:1754, 2026-2060`）；
     - **Turn 级实时控制**：`turn/steer`（运行中插话）、`turn/interrupt`、`thread/fork`、`thread/revert` 与单线程写串行化（`RequestSerializationQueues`）；
     - **断连重连状态补发**：客户端重连运行中 Thread 时需在 `thread/resume` 后精准补发未完成 Item 及最新 20,000 字符命令输出；
     - **跨语言契约生成**：通过 `ts-rs` + `schemars` 自动生成 TS/Python 强类型 SDK，使 `codex-tui`、IDE 插件、Desktop、Python SDK 全部成为一等平等客户端。
  3. **横向佐证（Pi & Claude Code）**：Pi 同样将 `pi-mcp` 严格放在南向工具侧，北向对外部 GUI/IDE 提供专用的 **Headless JSONL RPC**（30+ 指令 + `extension_ui_request`/`response` 双向 UI 代理 + `output-guard.ts` 劫持 stdout）；Claude Code 则将北向封装为原生内嵌的 Agent SDK 5 类消息流 + Mods 四端声明式 UI 协议。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果你们对外既要支持 `stdio` JSON-RPC 又要支持扩展插件，如何避免某个第三方库随手一行 `console.log` 或 `println!` 把整个协议流炸穿？”
  - *避坑提醒*：直接给出两家真实源码防线——Codex 在 `codex-rs/core/src/lib.rs:6` 用编译期 lint `#![deny(clippy::print_stdout, clippy::print_stderr)]` 根治；Pi 在 `core/output-guard.ts:45-108` 启动时劫持全局 `process.stdout.write` 将非协议输出重定向至 `stderr`，仅放行 `writeRawStdout()` 串行帧写入并处理 `EAGAIN`/`ENOBUFS` 背压。

---

#### Q3：为什么 Pi 默认仅激活 4 个工具，而 Claude Code 在 2026 年也把 Unix 上的 `Glob`/`Grep` 从默认工具中隐藏回归 `Bash`？工具数量与 ACI（Agent-Computer Interface）设计的演进规律是什么？

- **【考察点】**
  - 是否理解 **ACI（Agent-Computer Interface）** 的核心设计原则（防呆 Poka-yoke、决策熵、预训练先验复用、渐进式披露）。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **工具数量并非越多越好，每多一个工具都是双重税**：
     - **静态上下文税**：更多 JSON Schema 永久占据首轮输入 Token；
     - **决策熵与格式失配税**：重叠语义工具（如 `find`/`Glob`/`ls`/`Bash`）分散模型注意力，反而降低选择准确率。
  2. **三家的共同收敛证据**：
     - **Pi**：`createCodingToolDefinitions()` 默认仅暴露 `read`/`bash`/`edit`/`write` 4 个工具（内置 8 个定义，但 `grep`/`find`/`ls` 仅只读探索模式才启用），用系统提示里一句 `"Use bash for file operations like ls, rg, find"` 替代 3 个完整 Schema，最大化利用前沿模型对 Unix 管道（`rg`/`fd`/`jq`/`git`）的预训练先验。
     - **Claude Code**：核心工具长期克制在 ~20 个量级；2026 年在 macOS/Linux/WSL 上默认将 `Glob` 和 `Grep` 移出默认工具列表，引导模型直接经 `Bash` 调嵌入式 `bfs` 和 `ugrep`；同时按 Anthropic *“Seeing like an agent”* 的 `AskUserQuestion` 三步迭代案例——凡是模型输出格式不稳定或职责混杂（如在 `ExitPlanTool` 里塞提问参数）的高频交互，才应提炼为独立强 Schema 工具。
     - **Codex**：底层核心同样收敛在极少数高杠杆原语（`exec_command`/`write_stdin` 统一终端、`apply_patch` 统一文件增删改移），海量扩展/MCP 工具全部隐藏在 `deferred` + BM25 `ToolSearch` 或 V8 `CodeMode` 之后。
  3. **ACI 防呆设计（Poka-yoke）黄金法则**：
     - 改造接口让模型难以犯错（如强制绝对路径消灭相对路径漂移；Pi 的 `prepareEditArguments()` 宽容修整模型传错的 JSON 字符串 `edits`；Codex `apply_patch` `ParseMode::Lenient` 自动剥离 heredoc）；
     - 错误返回必须具备“可自愈指引”（如 Pi `read` 首行超 50KB 直接给 `sed -n ... | head -c 51200` 建议；`ShellTimeoutError` 明确指出孤儿后台进程未关管道）。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果隐藏了 `Glob`/`Grep` 改走 `Bash`，怎么兼顾只读工具的自动放行权限、并发调度和性能？”
  - *避坑提醒*：不能说“放开所有 Bash 就行”！要结合 Claude Code 与 Codex 的真实机制回答：① 性能靠内置嵌入式 `bfs`/`ugrep`；② 权限靠静态 AST/语法级只读白名单（如 Claude 识别无管道单文件 `cat`/`rg`/`head` 放行并顺带触发嵌套 `CLAUDE.md` 与路径规则加载，同时拦截未引号 glob 注入、`-exec`/`-delete`、`ps auxe` 等逃逸；Codex 用 `tree-sitter-bash` 仅对纯词序列 Fail-Closed 放行）。

---

#### Q4：如果业务需要在一个长会话中无缝热切换不同厂商的模型（例如先用 Claude 规划，中途切到 OpenAI Responses 或 Gemini 执行），Harness 在协议层必须解决哪些隐藏地雷？

- **【考察点】**
  - 对多厂商 LLM API 协议深水区细节（Reasoning 加密签名、ToolCall ID 约束、错误多模态约束、残缺历史与静默溢出）的实战掌控力。
- **【高分答题骨架（附三家真实机制举证）】**
  直接以 **Pi `packages/ai/src/api/transform-messages.ts` 两遍规范化管线** 与 **`overflow.ts`** 为蓝本拆解 6 大地雷：
  1. **地雷 1 — 异构 Thinking/Reasoning 加密签名**：
     - 同模型（`provider`/`api`/`model` 三者全一致）必须无损回放加密载体（Anthropic `thinking`/`redacted_thinking` + `signature`；OpenAI Responses 整段序列化的 `ResponseReasoningItem` JSON；Gemini 合法 Base64 `thoughtSignature` 附着在 thought/空文本/`functionCall`；Bedrock `redactedChunks`）。
     - **跨模型必须直接丢弃 `thinking` 块与 `thoughtSignature`**（而非转成普通文本！因为签名对新模型无效，且转普通文本会让新模型误以为是已展示给用户的可见回复，污染对话角色语义）。
  2. **地雷 2 — Tool Call ID 格式冲突**：OpenAI Responses 生成的 ID 可达 450+ 字符且含 `|`（`callId|itemId`），Anthropic 强制要求 `^[a-zA-Z0-9_-]+$` 且 ≤64 字符，OpenAI Responses 又要求 `itemId` 以 `fc_` 开头。必须经 `normalizeToolCallId` + `toolCallIdMap` 双向重写所有 `toolCall` 与对应 `toolResult.toolCallId`。
  3. **地雷 3 — 视觉能力与 Error ToolResult 带图限制**：非视觉模型需将历史 `ImageContent` 降级为文本占位；Anthropic/Bedrock 拒绝 `is_error: true` 的 `tool_result` 内含图片，必须 `splitErrorToolResultImages` 把图片拆出附在该 Turn 所有 `tool_result` 之后。
  4. **地雷 4 — 残缺轮次与孤儿 ToolCall**：跨厂商重放时必须跳过 `stopReason === "error" || "aborted"` 的半截回复；若 `assistant` 含 `toolCall` 但缺失 `toolResult`，`closePendingToolCalls` 合成 `{ isError: true, text: "No result provided" }` 补齐配对；夹在 call 与 result 之间的 `SystemMessage` 需暂存（`heldSystemMessages`）待配对闭合后再发射。
  5. **地雷 5 — 上下文溢出与 Tokenizer 差异**：不同厂商溢出报错形态极度碎片化（Pi 维护了 28 条 `OVERFLOW_PATTERNS` + Cerebras 共 29 条规则，并用 `NON_OVERFLOW_PATTERNS` 排除 Bedrock `ThrottlingException: Too many tokens` 误判，外加静默超窗与零输出截断检测）；同时需用 `clampMaxTokensToContext()` 预留 `max(4096, ceil(input * 0.15))` 裕度防代理网关 Tokenizer 高估拒单。
  6. **地雷 6 — 跨模型热切换的 Prompt Cache 经济学**：Claude Code 专门在缓存温热时对 `/model` 弹窗警告——100K 历史切小模型会 100% Cache Miss，频繁局部换模型应改为派发精简 Subagent 而非在主会话反复横跳。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果用户在同模型流式输出 Thinking 中途按了 Abort，导致这个 Thinking 块没有拿到完整 `signature`，下一轮该怎么处理？”
  - *避坑提醒*：不可原样发回无签名 `thinking` 块（Anthropic 等会直接报 400）。Pi 的处理是：在 `error`/`aborted` 轮次直接跳过残缺回复；若在同模型保留路径遇到无签名块，仅在 `allowEmptySignature` 模型放行，否则降级为普通文本或丢弃。

---

#### Q5：同样面向开发者本地终端与多端场景，为什么 OpenAI Codex 选择用 Rust 177-crate + `arg0` multicall 重写，而 Pi 坚持可擦除 TypeScript + 极简懒加载？两种技术栈路线各自的工程边界在哪里？

- **【考察点】**
  - 结合底层 OS 安全原语、并发内存模型、启动延迟与插件生态可编程性做技术栈权衡（而非语言口水战）。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **Codex 选择 Rust + 单二进制 Multicall 的 3 个不可替代动因**：
     - **OS 内核安全原语的 `pre-main` 控制力**：`codex-process-hardening` 通过 `#[ctor::ctor]` 在 `main()` 前执行 `prctl(PR_SET_DUMPABLE, 0)`、`ptrace(PT_DENY_ATTACH)`、清 `LD_*`/`DYLD_*`；Linux 沙盒内阶段直接构建 Seccomp-BPF 字节码与预密封 `bwrap` fd；Windows 直接操作 Restricted Token / NTFS ACL / WFP 防火墙——Node/Python 运行时在启动前已加载动态库与 GC 线程，难以在单进程内做到如此洁净的收敛。
     - **单二进制多角色分发（`codex-rs/arg0`）**：在 Tokio 初始化前的单线程窗口按 `argv[0]`/`argv[1]` 哨兵分发至 `codex-linux-sandbox`/`apply_patch`/FS helper 并预密封内置 `bwrap`，彻底消除外部二进制路径劫持与版本漂移。
     - **高密度常驻守护进程资源确定性**：单个常驻进程同时跑 WebSocket v2、64 路 PTY、V8 Code Mode、SQLite、MCP 池、多 Agent 树，Rust + Tokio + `Arc` CoW + `tikv-jemallocator` 提供极低常驻内存与确定性延迟。
  2. **Pi 选择 Erasable TypeScript + 懒加载的 3 个核心优势**：
     - **零门槛进程内自扩展**：目标用户可直接写 `.ts` 扩展（普通 Node 用 `jiti` 懒编译，SEA/Bun 单文件用 `VIRTUAL_MODULES` 内存映射）热注册 Tool/Provider/UI/Renderer，甚至让 Agent 读文档自我改造；Rust 只能走编译期 `extension-api` trait 或外部进程 Hook/RPC，无法像 TS 那样毫秒级热改内核行为。
     - **工程克制弥补 Node 生态短板**：Pi 严格采用 Node strip-only Erasable TS、`packages/ai` 零顶层副作用 + `lazyApi` 动态加载重型云 SDK、延迟注册 TypeBox 省去 ~17 MB 启动模块图、零 `eval` 的 8.5KB `pi-schema`；而在真正需要极小体积与零运行时依赖的远程执行面（`pi-env`），Pi 同样务实地内置了一个**极小 Rust 守护进程**（按 SHA-256 部署校验）。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果用 TypeScript 写 CLI Agent，遇到 V8 堆内存泄漏、字符串上限或启动慢，Pi 踩过哪些具体的坑？”
  - *避坑提醒*：直接举 Pi 真实源码案例加分——① `skills.ts:349-351` 用 `copyString()` 消除 V8 sliced-string 把整篇大文件钉死在堆里；② `tui-main-screen.ts` 用 `BoundedTerminalWriter` 按 1 MiB 分块写出防突破 V8 单字符串上限；③ `theme.ts` 懒注入 TypeBox 校验器省下 ~17 MB 启动开销；④ `pi-ai` `lazyApi` 防止未使用的 AWS/Google SDK 拖垮启动延迟。

---

### B. 上下文、缓存与状态机深挖题（5 题）

#### Q6：长程 Coding Agent 的 Prompt Cache 命中率为什么决定产品生死？请系统列举至少 6 个会悄悄炸毁 KV Cache 的反模式，以及三家 Harness 的真实工程解法。

- **【考察点】**
  - 对 Transformer Prefill / KV Cache 严格前缀匹配约束的深刻理解，以及将缓存约束内化到产品功能设计的能力。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **经济学本质**：单会话 50–200 轮调用，输入长度线性累加，未命中缓存时总 Prefill Token 消耗呈 `O(N^2)`；高命中率（如第三方实测 Claude Code 约 92%–92.7%）直接将单次边际成本与 TTFT 压低一个数量级，因此 Claude Code 团队把缓存命中率下跌直接按线上 SEV 事故处理。
  2. **6 大高频炸缓存反模式与三家解法**：
     - **反模式 1：把当前时间 / Git 状态 / CWD 变化直接写回 System Prompt** → **解法**：静态前缀永远锁死，动态变更一律尾部追加差分（Claude `<system-reminder>`、`v2.1.42` 移出日期；Codex `WorldState` 20+ Section 求差尾插；Pi `TranscriptContext` 尾插增量 `SystemMessage`）。
     - **反模式 2：切换 Plan Mode 时动态删减只读工具列表** → **解法**：Claude Code 全程保持工具列表不变，把 `EnterPlanMode`/`ExitPlanMode` 设计为普通工具在对话尾部切换状态，零缓存失效。
     - **反模式 3：动态增删 MCP 工具或首次启用动态工具改变隐式脚手架** → **解法**：Claude Code `defer_loading: true` + `ToolSearch`（且 Tool Search 开启时连裸工具名 `deny` 都保前缀不变）；Pi `resolveTranscriptTools()` 在支持厂商走流内增量，且针对 Anthropic 首轮注入永不可见的 **`DEFERRED_TOOL_PLACEHOLDER`** 锁死服务端隐式动态工具前缀。
     - **反模式 4：用精简无工具 System Prompt 另起请求做 Compaction 摘要** → **解法**：Claude Code **Cache-Safe Forking** 携带与主会话逐字节一致的 System/Tools/History 仅尾加压缩指令直接吃热缓存（注：若是不复用的独立纯文本摘要，Pi 则显式设 `cacheRetention: "none"` 避免白交高额缓存写费）。
     - **反模式 5：长会话中途切小模型（如 100K 历史切 Haiku）或每轮清理一点旧工具结果** → **解法**：中途换模型改为 Spawn Subagent 传精简 hand-off；清理旧工具结果必须设批量阈值 **`clear_at_least`**（Claude Context Editing），宁可攒够几万 Token 一次清理也不每轮微调前缀。
     - **反模式 6：并发扇出 N 个同前缀 Agent 导致 N 次冷写，或长工具执行/思考间隙 TTL 过期** → **解法**：Claude Code 同前缀 Workflow 扇出挂起其余 Agent 最多 **5 秒错峰**，并对主/子会话分离 **1h / 5m 双桶 TTL**；Pi 通过 **`CacheWarmer`** 按期望成本公式在 TTL 到期前发 `1-token` + `disableContinuation: true` 续命（带 `refreshDeadlineAt` 防休眠后误写）。
  3. **可观测性闭环**：Claude Code 引擎内置 14 种 `PromptCacheChange` 归因枚举驱动 `/usage` 与 OTel 监控；Codex 叠加 `x-codex-turn-state` 粘性路由与 WS `previous_response_id` 增量续传。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“为什么 Pi 的 `CacheWarmer` 要专门设一个 `refreshDeadlineAt`，并且要求 `disableContinuation: true`？”
  - *避坑提醒*：设 `refreshDeadlineAt` 是因为笔记本电脑休眠 20 分钟醒来时，定时器立刻补发会撞上早已过期的缓存，非但没续命反而白花一笔全价缓存写费用；`disableContinuation: true` 则是防止续命请求污染服务端增量会话链（如 Message Threads / `previous_response_id`）。

---

#### Q7：Codex 的“后台投机异步压缩（Speculative Async Compaction）”与 Pi 的“Split-Turn 双摘要”分别解决什么痛点？后台压缩跑了 15 秒期间主循环又执行了 3 轮工具调用，如何安全合并不丢失数据？

- **【考察点】**
  - 高并发长程上下文压缩的尾延迟消除、版本并发控制（OCC/CoW）与极端单回合切分算法。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **Codex 后台投机异步压缩解决“压缩阻塞尾延迟”**：
     - 传统同步压缩在撞线时阻塞主循环十几秒，体验极差。Codex 在活跃 Token 达到较低预触发比例（`async_compaction_threshold_percent`）时，基于 `ContextManager.items` 的 **`Arc<Vec<ResponseItemEnvelope>>` 写时复制（CoW）** 零拷贝克隆历史前缀，在后台并发跑 Remote Compaction V2。
  2. **后台运行期间主循环又跑 3 轮工具的安全合并协议（源码三结构体协同）**：
     - 启动后台任务时：在 `AsyncCompactionState` 记录 `CompactionAttempt { history_version, model_slug, compaction_hash, auth_owner }`（`async_compaction.rs:26-31`），固定切点 `CompactionPrefix { generation, len, auth_owner }`（`core/src/session/mod.rs:544-548`）。
     - 后台完成时：封装为 `BackgroundCompactionCandidate { prefix, model_info, cutoff_world_state, attempt }`（`compact_remote_v2_attempt.rs:60-65`）。
     - 前台安装时（`compact_remote_v2_installation.rs:56-90`）：校验 `model_slug`、`auth_owner` 与 **`prefix.generation == history_version`** 未被 Rollback 或其他压缩篡改 → 执行原子前缀替换（切点前替换为压缩摘要 + 基于 `cutoff_world_state` 重建的初始上下文，**完整保留切点后新追加的 3 轮 live suffix**）→ 重算新历史 Token，若 live suffix 过大导致仍超限，再退化触发一次同步前台压缩兜底。
     - （对比 Claude Code：同样引入了 `SessionCompactTrigger: 'precompute'` 预计算压缩实现近瞬时换入。）
  3. **Pi Split-Turn 双摘要解决“超长单回合无法按 Turn 切割”**：
     - 常规压缩要求合法切割点**绝不落在 `toolResult` 上**（防拆散 `toolCall`/`toolResult` 配对）。若 1 条用户 Prompt 触发连续 40 次工具调用独自超 `keepRecentTokens (20,000)`，切割点必然落在某条 `assistant` 消息上（`isSplitTurn = true`）。
     - Pi `compact()`（`compaction.ts:982-1021`）拆为两段摘要并合并：① 历史段结合 `<previous-summary>` 增量更新；② 本回合前缀段（用户原始意图 + 已做工具步骤）走专用 `TURN_PREFIX_SUMMARIZATION_PROMPT` 摘要拼在 `Turn Context (split turn)` 下；同时跨多轮压缩累积 `<read-files>`/`<modified-files>` 防文件路径失真。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“压缩之后如何估算当前上下文 Token？如果继续读最后一条旧 `assistant` 消息返回的 `usage.totalTokens` 会出什么 bug？”
  - *避坑提醒*：这是非常隐蔽的线上死循环 Bug！压缩（或 `context_edit`）发生后，历史已被大幅缩小，若继续采信压缩前最后一条 `assistant` 的 `usage.totalTokens`，下一轮会立刻误判“依然超阈值”而陷入无限压缩循环。Pi 的 `estimateProjectedContextTokens()` 会显式检测最新 `assistant` 之后是否发生过 `compaction`/`context_edit`，一旦发生即拒绝采信旧 `usage` 退回全量字符/图片估算；Codex 则随 `CompactedItem` 重置 `last_server_reported_usage_item_count` 锚点。

---

#### Q8：当模型在单次流式响应中连续吐出 `[read(A), edit(A), read(A)]` 三个工具调用，如何在保证低延迟并行的同时，维持写屏障一致、结果源序确定、以及用户中途强停可精准计费？

- **【考察点】**
  - 流式并发调度、读写锁公平语义、结果排序确定性与流中断状态机收口。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **Codex 的教科书级方案（边流边派发 + `FuturesOrdered` + 单把公平 `RwLock`）**：
     - **边流边派发**：`try_run_sampling_request`（`turn.rs:3392, 3744-3746`）不等整条响应 `Completed`，每收到一个 `ResponseEvent::OutputItemDone` 就立刻 `tokio::spawn` 并按到达序推入 `in_flight: FuturesOrdered`。
     - **零 DAG 单把 `Arc<RwLock<()>>` 屏障**（`core/src/tools/parallel.rs:54-61, 346-360`）：
       - 第 1 个 `read(A)` 为并行只读工具，拿到 `lock.read().await` 立即执行；
       - 第 2 个 `edit/apply_patch(A)` 为互斥写工具，申请 `lock.write().await`——由于 Tokio `RwLock` 是写优先公平队列，它等待第 1 个 `read(A)` 释放读锁，同时**自动阻塞**后面到达的第 3 个 `read(A)`；
       - 第 2 个写完释放写锁后，第 3 个 `read(A)` 拿到读锁，必定读到写入后的最新内容！而若 5 个连续全是 `read`，全部并发持有 `read()` 零阻塞。
     - **源序确定性提交**：流结束后按 `FuturesOrdered` 原始顺序 `drain_in_flight` 写入历史，满足 LLM API 顺序约束。
     - **中断可计费**：若在流中途触发 `Op::Interrupt` 或邮箱抢占，支持流中断通道时发 `ResponseInterrupt::Drain`/`Cancel`；普通 HTTP SSE 则置 `wait_for_bill_only = true` 丢弃未读文本但等待终态 `Completed` 账单结算，防状态撕裂与漏账。
  2. **Pi 与 Claude Code 的互补设计**：
     - **Pi 三阶段管线 + `realpath` 文件级细粒度锁**：响应收完后先顺序 Preflight（校验 + `beforeToolCall` 防弹窗竞态）→ `Promise.all` 并发执行（按完成序发 `tool_execution_end` 刷 UI）→ 源序提交 `toolResult`。若并发编辑 `[edit(A), edit(B)]`，Pi 的 `withFileMutationQueues` 对 `realpath` + 大小写归一化加锁，实现**同文件串行、异文件并行**（但注意 `[read(A), edit(A), read(A)]` 若要严格读后写屏障，需靠 `executionMode: "sequential"` 或扩大读锁覆盖）；且不在 `abort` 回调直接 reject，防写盘未结束提前释放锁。
     - **Claude Code**：按工具属性分只读并发 / 写与 Bash 串行，且 `v2.1.72` 起仅 `Bash` 失败才级联取消同批兄弟调用，避免一个 `Read` 报 ENOENT 误杀其他在途读调用。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果模型调用了 `[edit(symlink_to_A), edit(A)]` 或在 Windows 大小写不敏感文件系统上并发 `[edit(a.txt), edit(A.TXT)]`，怎么防写穿？”
  - *避坑提醒*：单纯按原始字符串路径做锁 Key 必踩坑！必须像 Pi `file-mutation-queue.ts` 那样先在全局原子 `registrationQueue` 中对路径求 `realpath`（解析软链）并按平台做大小写归一化作为锁 Key；而如果采用 Codex 全局单把写锁，写操作天然互斥则不会踩此坑，代价是异文件写无法并行。

---

#### Q9：用户实时 Steering（在 Agent 干活中途插话纠偏）应该在每个工具调用间隙立刻打断并跳过剩余工具，还是等当前批次工具跑完在回合边界注入？三家如何权衡？

- **【考察点】**
  - 对并发工具副作用原子性、Turn 状态机临界窗口与交互体验之间深层权衡的思考。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **两种 Steering 语义的本质冲突**：
     - **工具间立刻打断跳过剩余工具**（适合纯串行单线程循环，如早期 Pi）：响应最快，但在并发工具架构下，同批次的 4 个工具已经同时启动，强行跳过或半路丢弃部分结果极易留下“改了一半的文件 + 孤儿 toolCall”半成品现场。
     - **回合边界注入（保留当前批次工具完成）**：副作用收敛干净，协议配对天然合法，但遇到单个长耗时 Bash 时需要配合硬中断 `Esc` 或超时转后台。
  2. **三家真实工程解法对比**：
     - **Pi（v1.11.0 明确演进）**：随着 v1.11.0 默认切换为并行工具执行，Pi 刻意改为**回合边界 Steering**——`steer()` 消息在循环启动、耗时 `prepareNextTurn`（如 Compaction）后、以及**当前助手 Turn 所有工具执行完并完成 `turn_end` 后**注入下一轮，**不跳过当前消息已发出的工具调用**；同时区分 **Steering Queue**（插队纠偏）与 **Follow-up Queue**（仅在 Agent 原本即将停止时消费），默认 `"one-at-a-time"` 防止连发多条打乱模型节奏。
     - **Claude Code（软排队 + 硬中断 + 审批附言三通道）**：软排队（`SessionAppendDoor: 'queue'`）在当前运行中工具返回后、同一 Turn 下一次模型请求前注入；需要立刻停掉慢命令时按 `Esc` 触发 `AbortSignal` 硬中断（并支持按 `Up` 键一步恢复 Prompt）；还创新了**权限审批弹窗按 `Tab` 附言**——选 `No` + 附言时把拒绝理由当 Tool Result 返给模型且**不终止当前 Turn**，直接无损换路！
     - **OpenAI Codex（`ActiveTurn` 三态防丢消息 + 流式 `Drain` 抢占）**：通过 `ActiveTurn` 的 `Preparing → Running → Finishing` 三阶段与 `input_barrier()`，解决“Turn 刚创建还没 install 或刚收尾正在写盘时用户发来 Steering/子 Agent 发来邮件”的临界竞态；采样流中途被邮箱/Steering 抢占时可发 `ResponseInterrupt::Drain` 优雅保留已完成输出项再切入下一轮采样。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果用户中途插话 Steering 并且希望后续一键撤销这次跑偏，Checkpointing 该怎么划分粒度？”
  - *避坑提醒*：明确指出 Claude Code 的真实边界——Mid-turn 排队 Steering 消息**不单独建 Checkpoint**，需要回退到该 Turn 起始 Prompt；若要支持任意中间步回退，就必须像 Pi 一样采用树形 Append-Only JSONL + 每条消息/条目独立 `id`/`parentId`（并在文件侧做每工具级写前快照）。

---

#### Q10：长程 Agent 生产环境中，面对 `stop_reason = length/max_tokens` 工具参数截断、连续压缩抖动（Thrashing）、`Stop` Hook 死循环与瞬态网络故障，Harness 应构建哪些确定性熔断与自愈机制？

- **【考察点】**
  - 生产级 AI Infra 稳定性思维：是否踩过长程无人值守 Agent 烧干预算、执行半截危险命令或陷入 400 死锁的坑。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **防截断半成品执行熔断（最隐蔽高危！）**：
     - 流式容错 JSON 解析器在模型触发 `max_tokens`/`length` 截断时，可能自动补全右括号拼出“恰好过 Schema 校验”的残缺参数（如把半截代码覆写进文件或跑半条命令）。
     - **Pi 解法**：`failToolCallsFromTruncatedMessage()`（`agent-loop.ts:488-513`）在 `stopReason === "length"` 时**无条件拒绝执行该消息内的所有 Tool Call**，全部合成错误 `toolResult` 让模型重发完整调用。
  2. **压缩熔断与抖动防死循环**：
     - **Claude Code**：连续 **3 次**自动压缩失败触发熔断（`v2.1.76`）；单文件/大输出导致压缩后瞬间再爆触发 **Auto-compact thrashing** 强停。
     - **Pi**：溢出恢复 `_overflowRecoveryAttempted` 严格限定**有界 1 次** compact-and-retry，且 `stopReason === "length"` 的残缺摘要绝不落盘。
  3. **`Stop` Hook 与预算熔断**：
     - **Claude Code**：`Stop` Hook（如 `tsc` 检查）连续 **8 次**驳回结束且无工具调用即强制放行（`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`）；`max_budget_usd` 覆及全 Subagent 树且提醒调用方留出单次响应 Headroom；Auto Mode 分类器连续 3 次或累计 20 次阻断即升级人工/退出。
  4. **分级重试、降级冷却与损坏输入自愈**：
     - **错误三分类**：不可重试硬终态快速失败（Codex `SessionBudgetExceeded`/`APISpendLimitExceeded`；Pi `NON_RETRYABLE_PROVIDER_LIMIT_ERROR_PATTERN` 如 `insufficient_quota`）；内容审核注入引导（Codex `ContentFilterGuidance`）；瞬态错误指数退避（Codex & Pi 均上限 60s，遵守 `Retry-After`，Codex WS 故障降级 HTTPS SSE 带 **5 分钟 `WEBSOCKET_FALLBACK_COOLDOWN`**，Claude 配 `--fallback-model` 与 `CLAUDE_STREAM_IDLE_TIMEOUT_MS` 看门狗）。
     - **损坏历史自愈**：Claude 主动剥离坏 PNG / `find -print0` NUL 字节防止后续会话永久 400；Pi 在重试前用 Append-Only `ContextEditEntry` 隐藏失败尝试而不破坏审计日志。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“云端容器跑工具跑一半机器宕机了，恢复重启后能自动重放刚才那个没收到结果的 `tool_use` 吗？”
  - *避坑提醒*：绝对不能盲目重放非幂等工具（如 `git push`、发邮件、扣费 API、追加写文件）！正确答法分两层：① 通用 Shell/非幂等工具效仿 **Claude Code（`v2.1.354`）**——明确告知模型“该工具调用已发起但结果未知”，由模型自行检查状态决定下一步；② 确定性编排工作流效仿 **Claude Workflows Replay Journal** 与 **Pi `pi-durable` + `pi-codemode` 确定性重放沙箱**——已完成工具结果落日志直接重放返回值，对引起崩溃的同一请求计入重试上限防无限崩溃死循环。

---

### C. 安全沙盒、工具执行与性能工程题（3 题）

#### Q11：为什么单靠正则黑名单、人工弹窗或纯域名白名单都防不住 Prompt Injection 与数据外泄？如何设计从静态 AST、AI 分类器、OS 沙盒到凭证隔离的纵深防御体系？

- **【考察点】**
  - 安全架构第一性原理：区分“概率性行为引导”与“确定性环境遏制”，识破常见安全误区与真实内核逃逸面。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **逐个击破三大单点防线的失效铁证**：
     - **正则黑名单失效**：`/usr/bin/curl`、`sh -c '...'`、`git -C . push`、未加引号 glob 展开恶意文件名 `-delete`、或提权后经交互式 `write_stdin` 注入均可绕过文本匹配。
     - **人工弹窗失效**：Anthropic 实测 Manual 模式 **93% 弹窗被用户盲点批准**（审批疲劳）；且红队钓鱼邮件诱导用户主动粘贴恶意 Prompt 时，**25 次测试成功 24 次**，连基于用户意图的 AI 分类器也束手无策。
     - **纯域名白名单失效（Allowlist = Capability Grant）**：Anthropic 公开披露的 Cowork 漏洞——放行 `api.anthropic.com` 后，恶意文件夹带攻击者 API Key 诱导模型调 Files API 上传工作区文件，沙盒与白名单全程“正常工作”却已完成外泄。
  2. **五层正交纵深防御蓝图（综合 Claude Code + Codex 最佳实践）**：
     - **L1 信任门控与预主加固**：未信任仓库一律延迟加载 `.claude`/`.pi`/Hook/MCP（防 Pre-Trust RCE）；进程启动前 `#[ctor]` 禁 `ptrace`/core dump、清 `LD_*`/`DYLD_*`（Codex）。
     - **L2 静态语法 AST + 声明式策略**：用 `tree-sitter-bash`/`powershell` 区分“白名单纯词 Fail-Closed”与“复杂树 8 层剥壳危险扫描”（Codex）；Starlark `execpolicy` 带正反例单测与 80+ 条 `BANNED_PREFIX_SUGGESTIONS` 防记住 `python -c`；严格 `deny > ask > allow` 与内置不可绕过安全 Mod（Claude `hipaa-default`/`sec-default`）。
     - **L3 Reasoning-Blind 概率分类器 + 输入探针**：Claude Auto Mode 剥离全部 Assistant 文本（防说服攻击）与 Tool Outputs（结构免疫间接注入），两阶段级联复用缓存将 FPR 从 8.5% 压至 **0.4%**，叠加输入层 PI Probe 与 Subagent 双向交接审查；Codex AI Guardian 提供独立 `ShadowTranscript` 审查。
     - **L4 OS 内核强制沙盒（不可降级）**：macOS Seatbelt `(deny default)` + 保护 `.git/hooks`；Linux 用**预密封 `bwrap` + Seccomp-BPF** 替代纯 Landlock（封堵 `io_uring`、x32 ABI `nr | 0x4000_0000`、WSL2 `AF_VSOCK`、`request_key`）；Windows 用 Restricted Token + `deny_read_acl`/`no_reparse_dir` + WFP；Codex 严守 `has_denied_reads` 不可降级退回无沙盒、对提权 PTY 做 `stdin_approval`。
     - **L5 凭据物理剥离与协议级代理**：默认隐藏 `~/.ssh`/`~/.aws` 等凭据（Claude `v2.1.341`），出站流量经宿主机代理，由 **Credential Broker / Secret Substitution**（Codex）或 Cloud Git-Proxy / **MITM 会话 Token 校验**（Claude Cowork）实现“沙盒进程永不接触真实密钥、白名单域名只认本会话身份”。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“Auto Mode 分类器剥离了所有 Tool Outputs，那如果模型用工具查到一个合法 Job ID 再调用工具操作它，分类器看不到来源会不会误杀？”
  - *避坑提醒*：坦诚回答这就是 **Reasoning-Blind 的显式权衡**——牺牲来源溯源能力，换取结构性免疫间接 Prompt Injection 与更干净的判断窗口；Anthropic 在真实流量（n = 10,000）上实测 Stage 2 误报率仅 **0.4%**，证明净收益显著为正，且被拒动作走 Deny-and-Continue 引导换安全方案，而非直接硬崩会话。

---

#### Q12：深度对比代码编辑三种范式（Claude Code `Edit`、Codex `apply_patch`、Pi `edit`），并说明如何防止大命令输出或大文件编辑拖垮内存与上下文？

- **【考察点】**
  - 对 Coding Agent 最核心数据面工具（编辑与终端 I/O）边界条件、编码保真和内存/Token 防爆工程的细节掌握。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **代码编辑三大范式精准对比**：
     - **为何集体淘汰标准 `git diff`**：要求模型在写出修改前精确计算 `@@ -a,b +c,d @@` 行号，LLM 算术短板导致极高失败率。
     - **Claude Code `Edit(old_string, new_string)`**：单文件精确子串替换 + **五重校验**（`Read` deny 前置、先读后改、严格逐字符、唯一性、**Stale File 并发容错**——外部改过后只要 `old_string` 仍精确唯一即放行并附注提醒）。优点：零误伤、无需微调专用文法；短板：跨多文件重构需多次串行调用。
     - **Codex `apply_patch`**：无行号 Lark 文法（`@@ 语义锚点` + `*** Move to:` + `*** End of File`）支持单次多文件 Add/Delete/Update/Move + `ParseMode::Lenient` 剥 heredoc + **`seek_sequence` 四级模糊匹配**（精确 → `trim_end` → `trim` → Unicode 破折号/弯引号/NBSP 归一化）+ `StreamingPatchParser` 500ms 流式 Diff。优点：多文件重构吞吐极高、实时预览好；短板：依赖模型针对该文法做对齐。
     - **Pi `edit`**：支持单文件 `edits: [{ oldText, newText }]` 多块原子批量编辑 + `prepareEditArguments()` 修整畸形参数 + 精确优先/NFKC 模糊兜底 + **`widenReplacementsToLines()` 最小影响行写回**（未触及行 100% 原字节保真）+ UTF-8 BOM 与混合 CRLF/LF/CR 精确保真 + 32 行局部窗口 Diff。综合兼顾了通用模型兼容性、准确率与文件格式洁癖。
  2. **防内存 OOM 与上下文防爆双层治理**：
     - **进程捕获层（防堆 OOM）**：Claude 流写工作文件超 **5 GB 强杀** + Linux memory cgroup（豁免安全 Hook）；Codex `HeadTailBuffer<1 MiB>` 50% 头 `Vec` + 50% 尾 `VecDeque` 丢弃中间字节；Pi `OutputAccumulator` 内存限 **100KB** 滚动尾窗自动刷 `.log` 临时文件，`read` 走恒定内存流式行读 + `stats.size - 1` 防增长日志死循环。
     - **模型可见层（防上下文撑爆）**：按工具语义区分截断方向（`read` 保头 `truncateHead`、`bash` 保尾 `truncateTail` 且按 UTF-8/UTF-16 字节边界安全切分）；超大输出走截断与按需落盘（Claude Bash ~30K 内联 / 64 MiB 落盘 + 2K 预览、MCP 25K Token 落盘；Codex 默认 10K Token 头尾截断，Rollout 持久化上限 64 KiB；Pi 2,000 行 / 50KB 返回模型 + `.log` 落盘路径，并为 Codemode 提供高达 1MB `structuredContent` 就地过滤）。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“为什么 Claude Code 的 Linux Memory Cgroup 要特别豁免权限门控 Hook 及其调用的 MCP Server？”
  - *避坑提醒*：一旦用户构建命令（如 `cargo build`/`webpack`）触发 cgroup 内存超限，内核 OOM Killer 可能误杀处于同一 cgroup 内的安全 Hook 或审计进程，若此时 Hook 默认 fail-open 就会导致权限防线被 OOM 击穿！豁免安全 Hook + `onFailure: "block"` 是典型的安全与稳定性协同设计。

---

#### Q13：一个长会话（运行 2 小时、数千行输出、几十 KB 工具参数）的 CLI Coding Agent 越来越卡甚至 OOM，请从全链路给出定位与消除 `O(N^2)` 及内存悬崖的工程方案。

- **【考察点】**
  - 高级 AI Infra / 性能工程师的端到端 profiling 思维，从传输、流式解析、工具 I/O、历史存储到终端渲染全链路找瓶颈。
- **【高分答题骨架（附三家真实机制举证）】**
  按数据流 5 个环节逐层拔除隐蔽 `O(N^2)` 与内存悬崖（直接引用三家真实源码解法）：
  1. **网络传输层（消除全量 JSON 重传 `O(N^2)` 带宽）**：
     - **Codex**：Responses WebSocket v2 + `generate=false` 预热 + `previous_response_id` 增量续传，将每轮带宽从 `O(N)` 累计 `O(N^2)` 降至单轮 `O(1)` / 全程 `O(N)`；
     - **Pi**：Anthropic Message Threads 10,000 条 LRU 前缀哈希增量续传。
  2. **流式工具参数解析层（消除逐 chunk 重解析 `O(N^2)` CPU）**：
     - 流式输出 50KB `write`/`edit` JSON 时，每 chunk 调 `partial-json` 重解析必卡死主线程。
     - **Pi `StreamingJsonParser`**（`packages/ai/src/utils/streaming-json.ts`）：单遍增量扫描 + 仅浅拷贝开放容器路径 + **Copy-Credit 节流**（每 append 赚取 `256 + 8 * len` 信用，信用足够才生成快照），数学证明总拷贝开销严格 `O(N)`；结束后只做一次完整校验。
  3. **文件与终端 I/O 层（消除全量读入/大 Diff 卡顿）**：
     - **Pi**：`read` 流式分块读超限后仅计数不缓存行（单行超 50KB 停追加防 1GB 单行 OOM）；`edit` 仅取变更前后 **32 行局部窗口**（`getDiffWindows`）算 Diff，耗时与文件大小解耦；`OutputAccumulator` 100KB 滚动窗落盘；`SessionManager` 1 MiB 固定 Buffer 分块读盘，列表扫描限并发 10 且只读前 1 MiB。
     - **Codex**：`ContextManager.items` 用 `Arc<Vec<...>>` CoW 让压缩/审查/UI `O(1)` 零拷贝读快照；`HeadTailBuffer` 定长 1 MiB。
  4. **终端 TUI 渲染层（消除高频流式重绘卡顿与闪烁）**：
     - 直接以 **Pi `pi-tui`** 实战优化作答：
       - **视口上方 `O(1)` 引用复用**（`TuiMainScreen.prepareFrame()`）：视口以上历史行字符串引用相等即跳过全部正则/宽度计算与 Diff；
       - **15x 提速的混合宽字符计算**（`utils.ts`）：独立 BMP 字符（ASCII/汉字/假名/框线）直接走快路径 + 4096 行缓存，仅把 ZWJ Emoji/组合变音符交给昂贵的 `Intl.Segmenter`；
       - **两阶段 Markdown 增量词法复用**（`lexReusingInline()`）：未变顶层块复用上帧 Token，跳过 `O(N)` 行内扫描，并剥离未闭合围栏防闪烁；
       - **自适应中位数 2x 帧率节流**（16ms–100ms，限制渲染 CPU ≤ 50% 单核）+ **DEC Mode 2026** 同步帧防撕裂 + `BoundedTerminalWriter` 1 MiB 分块防 V8 字符串上限 + **DA1 哨兵**零等待协商 Kitty 键盘协议。
  5. **持久化恢复层（消除冷启动重放万行 JSONL）**：
     - **Codex**：`reconstruct_history_from_rollout` 倒序定位最新 `CompactedItem` 检查点实现 `O(tail)` 恢复；SQLite 负责毫秒级线程分页列表。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“主屏差分渲染（Main Screen Diff）中，如果某一行文字实际显示宽度不小心比终端列宽多了 1 列，会发生什么灾难？怎么防？”
  - *避坑提醒*：在主屏差分渲染中，单行超宽触发终端自动软折行（Auto-wrap），会导致后续所有基于相对行号的光标移动全部永久错位花屏！Pi 的做法是：① 对易歧义宽字符（如流式半个国旗区域指示符 `U+1F1E6..1F1FF`）保守按宽 2 计算；② 帧渲染前对每条非图像行执行严格 `visibleWidth(line) <= width` 断言，超宽即记录转储并恢复终端模式报错，绝不静默花屏。

---

### D. 系统设计白板题与反杀追问题（3 题）

#### Q14：【系统设计白板题】从零设计一个生产级 Coding Agent Harness（同时支持本地 CLI、IDE 插件、云端隔离执行与企业安全合规），请画出架构分层并说明核心接口、关键状态机与故障处理。

- **【考察点】**
  - Staff 级端到端架构整合能力：能否把前面 8 个难点收敛为一套边界清晰、可演进、可落地的工业级系统设计。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **明确核心设计原则（30 秒开场）**：
     - **三权分立**：UI 宿主（Surfaces）、控制面大脑（Brain / Harness Core）、执行与沙盒数据面（Hands / Execution Plane）协议解耦；
     - **缓存优先**：全系统状态变更围绕 KV Prompt Cache 不可变前缀建模；
     - **纵深安全**：确定性环境遏制兜底 + 概率性分类器降噪。
  2. **四层架构与核心接口（白板画图主干）**：
     - **北向宿主协议层（借鉴 Codex App-Server + Pi RPC）**：
       - 双向 JSON-RPC（`Thread/Turn/Item`），支持 `turn/steer`、`turn/interrupt`、`thread/fork`、`thread/revert` 与服务端反向 `ServerRequest`（审批/提问/UI 代理）；单 Thread 写串行化队列；断线重连补发未完成 Item；核心库严禁写 `stdout`（编译期 lint 或 `output-guard`）。
     - **控制面核心引擎（借鉴 Claude Code + Codex + Pi）**：
       - 异步控制面（`ActiveTurn` `Preparing → Running → Finishing` 三态，耗时采样/工具异步化防阻塞中断与 Steering）；
       - 模型抽象与传输层（`TranscriptContext` 统一多厂商 + 增量续传 WS/SSE 双传输自动降级 + 14 类缓存失效监控 + 双桶 TTL/经济型 `CacheWarmer`）；
       - 上下文引擎（静态前缀 + 尾部 `WorldState` 差分 + 四级压缩漏斗：落盘 → 批量清理 → `Arc` CoW 后台投机异步压缩 / Split-Turn 双摘要 → Context Reset）；
       - 扩展总线（类似 Codex `extension-api` / Claude Mods 洋葱链，企业安全 Mod 钉死链首不可被用户插件绕过）。
     - **执行与安全数据面（借鉴 Codex `exec-server` + 三家工具最佳实践）**：
       - 抽象 `ExecutorFileSystem` + `ProcessExecutor`（Pluggable `Operations`），本地直连 OS 沙盒，云端经加密中继连容器/micro-VM；
       - 精简原语（`read`/`edit`/`apply_patch`/`exec_command`+`write_stdin` PTY 池）+ 海量 MCP 走 `defer_loading` BM25 `ToolSearch` + 沙箱 Code Mode（QuickJS-WASM 或 V8 Isolate，嵌套调用复用核心权限链）；
       - 五层纵深安全（信任门控 → `tree-sitter` AST + Starlark 规则 → Reasoning-Blind 两阶段分类器 + PI Probe → Seatbelt/`bwrap`+Seccomp/WFP 不可降级沙盒 → 宿主机代理 + Credential Broker 密钥替换）。
     - **存储与观测层（借鉴 Codex + Pi + Claude）**：
       - Append-Only JSONL 为权威源（支持树形 `parentId` + `context_edit` + `CompactedItem` `O(tail)` 恢复）+ SQLite 派生索引（可重建、适配 NFS）+ 独立文件 Checkpointing（与 Git 解耦）；OTel 全链路追踪 Token、缓存命中率、分类器 FPR/FNR 与工具失败率。
  3. **关键故障处理清单**：
     - 工具参数 `length` 截断全量拒执行；压缩 3 次失败/Thrashing 熔断；`Stop` Hook 8 次上限；大输出 100KB/1MiB 捕获截断 + 落盘防 OOM；云端宕机非幂等工具回报“结果未知”而非盲目重放。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“这套系统怎么实现企业内网自托管，同时保证开发者的 SSH Key 和云端 Token 绝不泄露给被 Prompt Injection 劫持的 Agent？”
  - *避坑提醒*：千万别答“让用户别把密钥放环境变量”或“用正则扫输出”。正确架构是把所有凭证抽离到**沙盒外部的宿主机代理 / Vault**（Codex Credential Broker、Claude Cloud Git-Proxy + Cowork MITM Token 校验、Pi `pi-env` 无凭证远端守护进程），沙盒进程与文件系统层默认隐藏 `~/.ssh`/`~/.aws`，所有出站网络强制过代理白名单并由代理注入短时作用域凭据。

---

#### Q15：【系统设计白板题】设计一个支持“多模型无缝热切换 + 任意节点分支回溯 + 崩溃后确定性恢复”的持久化会话与执行子系统。

- **【考察点】**
  - 对不可变事件溯源（Event Sourcing）、逻辑投影视图、跨厂商状态归一化与持久化确定性执行（Durable Execution）的融合设计能力。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **存储模型：单一 Append-Only 树形日志 + 派生索引 + 引用分叉**：
     - 融合 **Pi 树形 JSONL（11 类 `SessionEntry`）** 与 **Codex 双存储**：每行不可变记录带 `{ id, parentId, timestamp, type }`，涵盖 `message`、`model_change`、`compaction`（带 `firstKeptEntryId` + 系统提示快照）、`branch_summary`、`context_edit`（非破坏性隐藏/改写）、`usage`、`file_checkpoint`；单文件内通过移动 `leafId` 实现 `O(1)` 任意节点分叉；大规模跨进程派生支持 **Codex `ForkPersistence::Referenced`** 零拷贝共享父历史前缀；SQLite 仅作可重建的列表/图谱索引。
     - 写入原子性：单线程串行 Writer + 文件锁（Codex `WriterLockGuard`）；惰性 `wx` 建盘且写盘异常立即内存回滚（Pi），确保磁盘绝无悬空 `parentId`。
  2. **读时投影与多模型热切换管线**：
     - 持久化层保存**厂商无关的规范化全量原始事件**（含原样加密推理载体 `thinkingSignature` / `ResponseReasoningItem` / `thoughtSignature` 与元数据 `provider`/`api`/`model`），**绝不在落盘时做有损丢弃**！
     - 每次构造模型请求时动态执行 `buildSessionProjection()`（回溯 `leafId` 到根 → 定位最新有效 `compaction` 做 `O(tail)` 截断 → 应用该分支上的 `context_edit`）→ 再经 **`transformMessages()`** 针对目标模型执行实时适配（同模型原样回放加密思维链；异模型剥离 thinking、重映射 `toolCallIdMap`、拆分错误图、降级不支持的模态、补齐孤儿 `toolCall` 错位）。
     - 分支跳转需要带回探索结论时，计算旧叶与目标叶 **LCA（最近公共祖先）**，跨预算收集修改文件集并生成 `BranchSummaryEntry` 挂接目标节点（Pi `branch-summarization.ts`）。
  3. **崩溃后确定性恢复（Durable Execution）**：
     - **先落盘再展示（借鉴 Pi `pi-durable`）**：每个 Turn 阶段变更、工具调用发出、工具结果返回先事务提交存储再推给 UI；重启扫描未完结 Turn 自动续跑，并对触发崩溃的同一请求累计崩溃计数防无限重启循环。
     - **两类工具的分级恢复策略**：
       - 编排脚本 / 多步批处理：借鉴 **Pi `pi-codemode` `sandbox.start()`**（单调虚拟 `Date.now()`、固定 RNG seed、UTC、禁 `WeakRef`、严格按序号重放持久化工具结果日志）与 **Claude Workflows Replay Journal**，实现精确到代码行的幂等续跑；
       - 外部非幂等副作用工具（如裸 Bash）：在持久化日志记录 `Dispatched` vs `Completed` 两阶段状态；若崩溃落在二者之间，借鉴 **Claude Code**，不盲目重跑，而是注入“已发起但结果未知”系统项交由模型先只读探查现场再续做。
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果在分支 A 做了 `context_edit` 隐藏了一条报错消息，切换到分支 B 会受影响吗？跨文件导出一条分支时，`CompactionEntry.firstKeptEntryId` 如果指向被剥离的节点怎么处理？”
  - *避坑提醒*：直接按 Pi 真实源码答出精髓——① `context_edit` 本身就是树上带 `parentId` 的节点，投影时仅沿当前 `leafId → root` 路径收集，天然**严格按分支隔离**；② 跨文件 Fork（`createBranchedSession`）剥离无关元条目（如 `LabelEntry`）时必须执行 `parentId` 重链并同步重映射 `CompactionEntry.firstKeptEntryId`，绝不能留孤儿引用。

---

#### Q16：【架构演进与反杀追问】当下一代前沿模型能力跃升（更强原生规划、更长有效窗口、更少工具幻觉），你的 Coding Agent Harness 应该如何科学地做“减法（Unhobbling）”？哪些支架必须拆，哪些护城河永远拆不掉？

- **【考察点】**
  - 对 AI Agent 系统演进规律（**Bitter Lesson / Harness 假设过时律**）的战略判断力，以及用实证评测驱动架构迭代的科学方法论。
- **【高分答题骨架（附三家真实机制举证）】**
  1. **核心洞察（Harness 假设过时律）**：
     - Anthropic 在 2026 年总结的规律直击本质：**Harness 里的每一条规则和编排支架，都是在为“当前模型的某个具体缺陷”打补丁；当新模型原生具备该能力后，旧支架不仅零收益，还会反噬成本与上限**（实证：旧支架拉高 **11%–89%** 成本；**设置过小的 Token 预算倒计时**使完成率从 100% 跌至 **41%**；强拆专家 Subagent 在企业基准反增 **~55%** 成本）。
  2. **应该优先做减法（拆掉）的 4 类“软支架”**：
     - **冗长微管理 System Prompt**：Claude Code 面向 Opus 5 / Fable 5 裁撤了 **>80%** 历史 System Prompt，评测无损；
     - **过时的外部规划/状态工具**：从 `TodoWrite` + 每 5 轮提醒 → `TaskCreate` → Opus 4.8/Sonnet 5/Fable 5/Mythos 5 上默认关闭；
     - **冗余专用工具与强编排工作流**：Unix 默认隐藏 `Glob`/`Grep` 回归 `Bash`（嵌入式 `bfs`/`ugrep`），把逐步 Evaluator 后移为终态验证，单 Agent + Skills 替代无谓的固定角色 Subagent；
     - **扭曲资源信号的“家长式约束”**：将真实时间/Token 预算信号透明暴露给模型，避免既隐藏真实超时又设置过小预算倒计时诱导模型提前放弃。
  3. **永远拆不掉且越来越深的 5 层“硬护城河”**：
     - **① KV Prompt Cache 与上下文压缩管道**（物理显存与注意力预算限制不会消失，缓存经济学永远成立）；
     - **② 确定性安全与内核沙盒边界**（模型再聪明也防不住间接 Prompt Injection 与钓鱼直注 24/25 成功率，Seatbelt/`bwrap`+Seccomp/WFP + Credential Broker 永远是不可替代的硬底线）；
     - **③ 高保真 ACI 工具与系统可靠性**（字节级 BOM/CRLF 编辑保真、PTY 池、防 OOM 落盘、`length` 截断熔断、跨厂商协议转换）；
     - **④ 可回溯、可分叉、崩溃可恢复的状态与协议基础设施**（App-Server 双向控制面、树形 JSONL/SQLite、Checkpointing、`pi-durable` / Replay Journal）；
     - **⑤ 模块化插拔架构与持续消融评测飞轮**：像 Codex `ext/extension-api`（23 traits）+ Feature Flags、Pi 可替换内置扩展 + `packages/evals` Docker 对照臂评测、Claude `/doctor prompt-audit` & `/claude-api harness-audit` 一样，**每发布一代新模型就跑全套消融实验（逐项关掉旧 Prompt/工具/子代理测 Pass Rate × Cost × Latency），拿数据证明每一层支架是否还配留在线上**。
  4. **黄金判别尺（收尾反杀金句）**：
     - “怎么判断一条约束该放 Prompt 还是写进确定性 Harness？**看它是否允许例外**：允许模型结合现场灵活权衡的风格与偏好放 `CLAUDE.md`/`AGENTS.md`（且随模型变强越写越短）；**零容忍底线**（绝不读 `.env`、绝不碰 `migrations/`、提交前必过编译与测试）永远属于确定性 Hook / Deny Rule / OS Sandbox，而不是在 Prompt 里狂写 `CRITICAL / MUST`。”
- **【常见连环追问与避坑提醒】**
  - *连环追问*：“如果你们上线了消融评测（Ablation Eval），但离线基准测试（如 SWE-bench 风格任务）和真实线上开发者体验出现背离，你会怎么补齐评估体系？”
  - *避坑提醒*：离线基准常低估**长程多轮交互指标**。高分答法应补充 4 个线上黄金遥测指标：① **Prompt Cache 命中率与失效归因分布**（类似 Claude 14 类 `PromptCacheChange`）；② **Edit/Patch 首次成功率与重试轮数**；③ **权限弹窗率 / 盲批率 / Auto Mode 或 Guardian 误杀与覆写率**；④ **Compaction 触发频次、Thrashing 率与用户 `/rewind` 回退率**（高回退率是最真实的“Agent 跑偏信号”）。

---

> **附：面试速记口诀（终面 30 秒回炉自检）**
> - **缓存保前缀**：静态分层、动态尾插、`defer_loading` 占位、工具化模式切换、Cache-Safe 压缩、5s 错峰 + 1h/5m 双桶 + `CacheWarmer`。
> - **上下文防腐**：大结果落盘 → 批量清工具（`clear_at_least`）→ CoW 后台投机压缩 / Split-Turn 双摘要 → 必要时 Context Reset + Session/Window 解耦。
> - **循环控并发**：非阻塞控制面 + `ActiveTurn` 三态 + 边流边派发 `FuturesOrdered` + 单把 `RwLock` 写屏障 / `realpath` 文件锁 + `length` 截断全拒执行。
> - **安全筑纵深**：信任弹窗延后 + `tree-sitter` 双语义 AST + Reasoning-Blind 两阶段（0.4% FPR）+ `bwrap`/Seccomp（堵 `io_uring`/x32/`AF_VSOCK`）/Seatbelt/WFP + 宿主机代理 Credential Broker。
> - **演进做减法**：拆掉替模型思考的脆弱脚手架（>80% Prompt、强 Todo、无谓专家 Subagent），把护城河沉淀在 Cache、沙盒、ACI、协议解耦、可恢复存储与消融评测飞轮上。

---

## 附录：单仓库原始深度源码报告（已通过交叉核验）

如需按单个项目精读更完整的源码行号、结构体定义与演进时间线，可直接查看对应仓库的原始核验报告：

- **Claude Code 完整源码/架构分析**：[claude_code_analysis.md](./claude_code_analysis.md)
- **OpenAI Codex 完整源码/架构分析**：[codex_analysis.md](https://github.com/Nevetheless/codex/blob/docs/architecture-notes/architecture-notes/codex_analysis.md)
- **Pi (`earendil-works/pi`) 完整源码/架构分析**：[pi_analysis.md](https://github.com/Nevetheless/pi/blob/docs/architecture-notes/architecture-notes/pi_analysis.md)
