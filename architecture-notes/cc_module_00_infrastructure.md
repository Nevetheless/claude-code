# Claude Code 深度专题 · 模块零：基础设施与横切底座（5 层物理栈全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「请求穿越系统的 5 层物理栈」坐标系**（启动分发 → 多端协议 → 模型缓存 → 执行沙盒 → 持久化回滚），自底向上拆解支撑 Claude Code 全部上层能力的地基，并与 [模块一（基础能力）](./cc_module_01_core_capabilities.md)、[模块二（复杂任务）](./cc_module_02_complex_tasks.md)、[模块三（六维记忆）](./cc_module_03_memory.md) 显式联动。  
> **双源边界声明**：本文对信息来源作显式标注：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md)、[settings-bash-sandbox.json](../examples/settings/settings-bash-sandbox.json)、[init-firewall.sh](../.devcontainer/init-firewall.sh)）、官方文档与 Anthropic 工程博客；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏 TypeScript 客户端源码（涵盖 `src/main.tsx`、`src/setup.ts`、`src/entrypoints/`、`src/constants/prompts.ts`、`src/utils/api.ts` 与 `src/constants/systemPromptSections.ts`）。

---

## 目录导航

- [导读：请求穿越系统的 5 层物理栈全景图（MECE 全局坐标）](#导读请求穿越系统的-5-层物理栈全景图mece-全局坐标)
- [一、第一、二层 · 启动冷启预热、多入口形态、Bridge 与云端解耦](#一第一二层--启动冷启预热多入口形态bridge-与云端解耦)
- [二、第三层 · System Prompt 工程与 KV Prompt Cache 四块拆分治理](#二第三层--system-prompt-工程与-kv-prompt-cache-四块拆分治理)
- [三、第四层 · 执行平面与 OS 级双维沙盒底座](#三第四层--执行平面与-os-级双维沙盒底座)
- [四、第五层 · 会话持久化（UUID 链表 JSONL）与文件 Checkpointing](#四第五层--会话持久化uuid-链表-jsonl与文件-checkpointing)
- [五、面试表达框架与深度追问（5 层视角 95 分模板 + 7 道追问）](#五面试表达框架与深度追问5-层视角-95-分模板--7-道追问)

---

## 导读：请求穿越系统的 5 层物理栈全景图（MECE 全局坐标）

当用户在终端或 IDE 里敲下一行需求时，这条请求必须依次穿越五层基础设施。先立起这张全局物理栈坐标表，后续对比 OpenAI Codex 或 Pi 时可以逐层一一对标：

| 物理栈层级 | 解决的核心工程问题 | Claude Code 核心载体与源码位置`【泄漏源码解析】` / `【官方公开契约/实证】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **L1 · 进程启动与多入口分发层** | 压低冷启动延迟，以同一代码库承载 CLI / SDK / MCP Server / Daemon 等 8 大类模式 | Bun + TS + React/Ink + Zustand + Zod v4；`src/main.tsx`（MDM/Keychain 抢跑预热）、`src/setup.ts`、`src/entrypoints/` | **本篇第一节主讲** |
| **L2 · 多端接入、Bridge 与云端解耦层** | 杜绝终端/IDE/桌面/移动端行为分裂，并削平云端托管容器冷启尾延迟 | 一核多端 `RenderSurface`、`src/bridge/`（IDE/Remote Control 桥接）、Agent SDK 5 类消息流、云端 Brain/Hands/Session 解耦 | **本篇第一节主讲**；`claude-vscode` 专用 MCP 桥接见 [模块六](./cc_module_06_extensions_and_workflows.md)（Remote Control 详见本节） |
| **L3 · 模型传输与 KV Prompt Cache 层** | 驯服 50–200 轮 `O(N^2)` 上下文账单与 TTFT 延迟，支撑 4 大 API 后端 | `splitSysPromptPrefix()` 4 块拆分 + `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` + 双桶 TTL + 14 类失效归因 + 4 提供商适配 | **本篇第二节主讲**；首条 User Message 数据注入与冻结机制详见 [模块三](./cc_module_03_memory.md) |
| **L4 · 执行平面与内核级 OS 沙盒层** | 封死「合法命令包裹恶意子进程」的逃逸面并默认隐藏云/SSH 凭据 | `@anthropic-ai/sandbox-runtime`（Seatbelt / `bwrap` + 宿主机 Unix Socket 代理）+ `sandbox.credentials` + `.devcontainer/init-firewall.sh` | **本篇第三节主讲**；应用层权限与 Auto Mode 详见 [模块一](./cc_module_01_core_capabilities.md) |
| **L5 · 会话持久化与无损回滚层** | 支撑崩溃恢复、分叉试验、局部压缩与免污染 Git 的代码倒流 | Append-Only **UUID 链表 JSONL（含 Sidechain）** + 100 点滑动且永保首快照的 File Checkpointing + `/rewind` | **本篇第四节主讲**；局部压缩方向 `from`/`up_to` 详见 [模块二](./cc_module_02_complex_tasks.md) |

---

## 一、第一、二层 · 启动冷启预热、多入口形态、Bridge 与云端解耦

### 1.1 第一层：技术栈、`main.tsx` 冷启动抢跑与 8 大类多入口架构`【泄漏源码解析】`

很多开发者以为 Claude Code 只是一个简单的 Node.js CLI 脚本。从泄漏源码看，它是一套深度优化的 **Bun + TypeScript + React/Ink + Commander.js + Zustand + Zod v4** 生产级多入口系统（~1,884 个源文件、51.2 万行代码）：

1. **利用模块加载窗口做并行冷启预热（`src/main.tsx`）**：
   - 在任何常规 `import` 语句执行完毕**之前**，`main.tsx` 顶层先以副作用并行触发两项慢速系统 I/O——**企业 MDM 策略配置读取**与 **macOS 钥匙串（Keychain）鉴权预取**；
   - 巧妙借用后续庞大模块图加载所需的 **~135ms 窗口**把这两项系统调用重叠消化，实测为每次 CLI 启动硬省下约 **65ms**；
   - 随后的 `src/setup.ts` 负责统一编排运行环境初始化：运行时校验、Git 根目录检测、Worktree 初始化、权限模式装配以及本地 UDS（Unix Domain Socket）消息服务启动。
2. **一棵代码库支撑 8 大类运行入口（`src/entrypoints/`）**：
   - **标准 CLI**（含交互式 React/Ink TUI 与无头 `-p`）；
   - **MCP Server 模式**（以 `claude/tengu` 暴露自身工具给其他宿主调用）；
   - **Agent SDK 模式**（暴露 `coreSchemas.ts` / `controlSchemas.ts` 供外部 TS/Python 嵌入）；
   - **Chrome 扩展集成**（含 `--claude-in-chrome-mcp` 与 `--chrome-native-host` 两个入口 flag）；
   - **Computer Use MCP**（`CHICAGO_MCP` 特性门控下提供桌面操控后端）；
   - **Daemon Worker**（由守护进程派生的后台常驻工作进程）；
   - **Remote Control / Bridge**（`remote-control` / `rc` / `bridge`，将本地会话双向桥接到远端或 IDE）；
   - **Ablation Baseline**（`ABLATION_BASELINE` 内部消融基线模式，用于 A/B 验证拆除 thinking/compact 等支架后的真实收益）。

### 1.2 第二层：一核多端、IDE/远程桥接与云端 Brain/Hands/Session 解耦`【官方公开契约/实证】`

```mermaid
flowchart TB
    subgraph Surfaces["L2 多端交互界面 (Surfaces)"]
        CLI["Terminal TUI (React + Ink)"]
        IDE["VS Code / JetBrains 扩展 (src/bridge/)"]
        Desk["Claude Desktop (Code Tab)"]
        WebMob["claude.ai/code & Mobile (Remote Control / BRIDGE_MODE)"]
        SDK["Agent SDK (TS / Python) & claude -p"]
    end

    subgraph Core["L1-L3 Claude Code Core Harness (单一核心运行时)"]
        Boot["main.tsx 抢跑预热 (MDM / Keychain) + 8 大类入口分发"]
        Loop["QueryEngine + queryLoop + 缓存治理 + 权限/Hooks/Mods"]
        Boot --> Loop
    end

    subgraph Providers["模型与云端后端适配"]
        API["Anthropic API / AWS Bedrock / GCP Vertex / Azure Foundry"]
    end

    subgraph Hands["L4 执行平面 (Execution Environments)"]
        Local["本机环境 + OS 双维沙盒 (Seatbelt / bwrap + Proxy)"]
        Cloud["Anthropic Cloud VM / Managed Agents (Brain / Hands / Session 解耦)"]
    end

    Surfaces --> Core
    Core --> Providers
    Core --> Local
    Core --> Cloud
```

1. **一核多端（Single Harness Core, Multi-Surface）**：契约通过 [`Elements`](../mods/types/claude-code.d.ts#L5687-L5780) 与 [`RenderSurface`](../mods/types/claude-code.d.ts#L16637) 显式区分 `terminal`、`desktop`、`mobile`、`vscode` 四类渲染表面，并在 `session.detach`（[`SessionDetachInput`](../mods/types/claude-code.d.ts#L17406-L17433)）中支持多端无损 Attach/Detach，避免不同前端能力分叉。
2. **Bridge / Remote Control 门控边界**`【泄漏源码解析】` + `【官方公开契约/实证】`：远程桥接需要 `BRIDGE_MODE` 构建标志、`tengu_ccr_bridge` 开关与 **Claude.ai OAuth 令牌**（不支持纯 API Key / Bedrock / Vertex 路径）；IDE 侧通过 `src/bridge/` 与 VS Code/JetBrains 建立双向通知（如文件更新与事件回流）。
3. **Agent SDK 5 类结构化消息流**`【官方公开契约/实证】`：`@anthropic-ai/claude-agent-sdk`（TS）与 `claude_agent_sdk`（Python）内嵌原生二进制，统一发射 `SystemMessage`、`AssistantMessage`、`UserMessage`、`StreamEvent`、`ResultMessage`（含终态 `subtype` 与汇总全子代理树的 `modelUsage` 账单）。
4. **Managed Agents 云端解耦实证**`【官方公开契约/实证】`：云端大规模托管若把推理、执行容器和会话存储绑死在单容器，冷启动与排队会拉爆尾延迟。Anthropic 将单进程拆为独立扩缩容的 **Brain（推理调度）**、**Hands（隔离沙盒容器池）** 与 **Session（持久事件流）**——官方博客 *Scaling Managed Agents with stable interfaces*（Apr 2026）实证：**p50 TTFT 降低约 60%，p95 降低超过 90%**。

> [!IMPORTANT]
> **关键边界澄清（What it is NOT）**  
> 1. **Remote Control ≠ 云端执行（Cloud VM）**：Remote Control 仅把本机运行的会话画面与审批通道桥接到手机/网页，代码和命令仍在本机执行，笔记本合盖即暂停；真正 24 小时云端运行须使用云端 Managed Agents / Cloud VM。  
> 2. **无头 SDK 默认不是自动放行**：自 `v2.1.302`（[CHANGELOG.md:L5012](../CHANGELOG.md#L5012)）起，在**第三方提供商、关闭遥测或全新安装**场景下，`claude -p` 与 Agent SDK 未指定 `permissionMode` 时默认以 `default`（Manual）启动（显式传 `--permission-mode auto` 仍保持 `auto`）；无头环境无人点弹窗会直接拒绝未授权调用，务必显式配置 `--allowedTools`、`canUseTool` 或 `permissionMode: 'auto'`。

### 1.3 实操示例

```ts
import { query } from '@anthropic-ai/claude-agent-sdk'

for await (const msg of query({
  prompt: '检查 src/auth/ 的单元测试并修复失败项',
  options: {
    permissionMode: 'auto', // 显式开启两阶段自动审，避免无头模式默认 default 拒绝写操作
    maxBudgetUsd: 1.5,
  },
})) {
  if (msg.type === 'assistant') {
    console.log('[assistant]', msg.message.content)
  } else if (msg.type === 'result') {
    console.log('[done]', msg.subtype, msg.total_cost_usd)
  }
}
```

---

## 二、第三层 · System Prompt 工程与 KV Prompt Cache 四块拆分治理

### 2.1 真实问题：50–200 轮 `O(N^2)` 账单下，1 个字节改动就能炸毁全部缓存

一次中等复杂度的重构任务往返 **50–200 轮**，历史累积到 50K–150K Token，总输入按 `O(N^2)` 暴涨。KV Prompt Cache 的前缀匹配铁律极其严苛：**从第 1 个字节开始严格逐字节比对，只要前面改动 1 个字符，改动点之后的全部历史缓存 100% 瞬间失效**（Cache Read 单价仅为全量输入的约 1/10，且 TTFT 可从十几秒压到几百毫秒）。

### 2.2 System Prompt 的七大工业级工程准则`【泄漏源码解析】`

1. **身份定位与 URL 红线**：定位为 `interactive agent`（非被动 `chatbot`），主动驱动行动；严禁编造或猜测未在对话/本地出现过的 URL，防止编造恶意依赖链接。
2. **「先肯定范围、再画禁令红线」**：安全任务先明确允许授权测试、防御研究、CTF 与教学，再明确拒绝 DoS、大规模扫描与供应链攻击。
3. **改代码前先读（Read-before-modify）**：禁止对未阅读过的源码提修改建议，杜绝臆造接口或引入重复代码。
4. **「少即是多」防过度重构**：禁止修 Bug 时顺手重构无关代码或加未要求的抽象层——源码金句：**「三行相似代码胜过一个过早的抽象」**。
5. **失败处理「先诊断、再换方案」**：既反盲目原地重试同一报错命令，也反一次失败就草率放弃。
6. **输出效率硬约束（治「话痨」）**：工具调用间过渡文字 `≤ 25` 词、终态回复精简（约 100 词内），跳过开场白与复述。
7. **运行时环境信息注入**：显式提供 CWD、是否 Git 仓库、OS 平台、Shell 类型、模型与知识截止期。

### 2.3 `splitSysPromptPrefix()` 四块拆分与「规则 vs 数据」双轨缓存架构`【泄漏源码解析】` + `【官方公开契约/实证】`

```mermaid
flowchart TB
    subgraph SysArr["system[] 数组: splitSysPromptPrefix() 四块拆分 (src/utils/api.ts)"]
        B1["Block 1: 计费归因头 attributionHeader (cacheScope: null, 同版本短常量不携用户私密态)"]
        B2["Block 2: CLI 基础前缀 cliPrefix (cacheScope: null, 同版本固定前缀)"]
        B3["Block 3: 静态核心段 (cacheScope: 'global' -> 同版本全网跨用户共享缓存!)\n身份 / 安全红线 / 编码准则 / 工具偏好 / 语气 / 效率指南 + 稳定 Tool Schemas"]
        Boundary["=== SYSTEM_PROMPT_DYNAMIC_BOUNDARY 静动分割线 ==="]
        B4["Block 4: 动态段 (cacheScope: null, 但靠 memoize 在会话内保持字节稳定)\n- 缓存型 systemPromptSection: Memory 行为规则模板 (~3K, 随开关组装故放动态段) / 环境 / 技能指引\n- 易变型 DANGEROUS_uncachedSystemPromptSection: mcp_instructions (唯一允许每轮重算)"]
        B1 --> B2 --> B3 --> Boundary --> B4
    end

    subgraph MsgArr["messages[] 数组: 消息级会话缓存 (严格 Append-Only)"]
        M0["messages[0]: prependUserContext() 注入首条 isMeta: true 的 User Message\n包裹 system-reminder: 4 层 CLAUDE.md + AutoMem (MEMORY.md <=200行 & <=25KB) / TeamMem + 初始日期\n(经 getUserContext() memoize 冻结, 绝不污染全局 System Prompt 缓存!)"]
        M1["messages[1..N]: 正常 User / Assistant / Tool Results 对话流"]
        Tail["动态变化一律尾插 system-reminder (跨天日期变更 / 外部文件变更 / 条件规则 / 并行预取记忆)"]
        M0 --> M1 --> Tail
    end

    SysArr --> MsgArr
```

- **四块拆分与双轨分离的经济学精妙之处**`【泄漏源码解析】`：
  1. **为什么 `Block 1/2` 在 `Block 3` 之前却不击穿 `global` 共享缓存？**：`Block 1`（`attributionHeader`）与 `Block 2`（`cliPrefix`）本身不携带单用户/单项目差异文本（属于同版本恒定短前缀，或由服务端按版本/计费通道归并匹配），因此其后的 `Block 3`（带 `cacheScope: 'global'` 标记）仍可在同版本所有用户之间共享 KV 缓存；真正因开关/环境而异的段落全部严格后置到 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 之后的 `Block 4`（例如 Memory 行为规则模板虽然约 ~3K 无用户数据，但因受 `autoMemoryEnabled` 等开关条件控制且经 `systemPromptSection` 组装，故放于 `Block 4` 靠 `memoize` 维持会话内稳定）。
  2. **为什么 `CLAUDE.md` 和 `MEMORY.md` 绝不塞进 `system[]`？**：`CLAUDE.md` 与 `MEMORY.md` 因人因项目而异且体量极大，放到 `messages[0]`（`isMeta: true` 伪装首条 User Message）吃**会话消息级缓存**，既不破坏全网共享缓存，又能靠 `getUserContext()` 的 `memoize` 在会话内逐轮复用（详见 [模块三第三节](./cc_module_03_memory.md#三第二三维--短期记忆与工作记忆及最易混淆的规则数据双轨注入)）。
  3. **动态段内部再分两类 Section**（`src/constants/systemPromptSections.ts`）：绝大多数用 **`systemPromptSection(...)`（`memoize` 冻结直到 `/clear` 或 `/compact`）**；唯独像 MCP 动态连接/断开指令这样必须实时变化的字段，才用带警告前缀的函数名 **`DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)`**，从命名上强提醒开发者「改这里会毁缓存」。

### 2.4 六项「死守前缀」反直觉架构约束、双桶 TTL 与 14 类失效归因`【官方公开契约/实证】`

Anthropic 在 *Lessons from building Claude Code: Prompt caching is everything*（Apr 2026）将缓存命中率视为线上 SLA 级指标（长会话实测 ~92%），反向约束了 6 项上层设计：
1. **动态状态一律尾插**：将日期移出头部系统提示（[CHANGELOG.md:L12476](../CHANGELOG.md#L12476)）——会话初始日期在 `messages[0]` 中随 `getUserContext()` 冻结，跨天日期变更与其他运行时动态变化统一尾插 `<system-reminder>`；
2. **切 Plan Mode 不删工具 Schema**：改用 `EnterPlanMode`/`ExitPlanMode` 工具切换状态机，保头部工具表逐字节不变；
3. **MCP 延迟加载锁存根**：用 `defer_loading: true` + `ToolSearch` 仅放稳定轻量存根，且泄漏源码中进一步引入 `tengu_agent_list_attach` 将动态子代理清单移出工具描述改为 attachment 注入（消除占全网约 **10.2%** 的 `cache_creation` 失效）；
4. **后台智能全部走 `Cache-Safe Forking`**：压缩、`SessionMemory`、`extractMemories`、`AutoDream` 复用父前缀字节；
5. **主会话不轻易中途切小模型**：100K 热上下文主会话切模型直接 100% Cache Miss，应保留主模型并另派精简 Subagent 给小模型；
6. **Workflow 5s 错峰 & Cron `*/5` 提前 15s**：并发扇出同前缀 Workflow 子代理时挂起兄弟最多 5 秒让首个写热缓存；`*/5` 定时循环刻意在 **4m45s** 触发踩在 5 分钟 TTL 过期前。

- **双桶 TTL**：订阅主会话默认 **1 小时 TTL**（超额计费、纯 API Key 或第三方云降 5 分钟防写溢价）；Subagents、进程内 Teammates、Forks、Compaction 与 Workflows 划入 **5 分钟 TTL** 桶（按需可设 `subagentPromptCacheTtl: "1h"`）。
- **14 类客户端失效归因**（[d.ts:L13246-L13252](../mods/types/claude-code.d.ts#L13246-L13252)）：精确追踪 `system_prompt_changed`、`tools_changed`、`model_changed`、`fast_mode_changed`、`cache_scope_or_ttl_changed`、`betas_changed`、`effort_changed`、`thinking_mode_changed`、`thinking_display_changed`、`auto_mode_changed`、`overage_changed`、`extra_body_changed`、`defer_loading_changed`、`messages_rewritten`；交互中可随时用 `/context` 与 `/cost` 诊断缓存健康度。

---

## 三、第四层 · 执行平面与 OS 级双维沙盒底座

### 3.1 真实问题：应用层只看得见 `npm test`，看不见恶意依赖子进程偷偷 `curl ~/.aws`

应用层权限规则和 Prompt 红线都拦不住「合法外层命令包裹恶意嵌套脚本」的越界 I/O。Claude Code 通过已开源的 **`@anthropic-ai/sandbox-runtime`** 将隔离下沉至操作系统内核层`【官方公开契约/实证】`：

- **文件系统 + 网络双维内核隔离**：macOS 用 **Seatbelt**、Linux/WSL2 用 **`bubblewrap`（`bwrap`）+ Network Namespace**；沙盒内内核禁直连任何外部 TCP/UDP，出站流量必须经映射进沙盒的 **Unix Domain Socket** 交给沙盒外的宿主机代理校验 `allowedDomains` 白名单。
- **显著削减审批疲劳**：Anthropic 实证（Oct 2025），启用双维沙盒并开启沙盒内自动放行后，**开发者遇到的权限弹窗减少了 84%**。
- **凭据默认隐藏演进**：`v2.1.187`（[CHANGELOG.md:L9627](../CHANGELOG.md#L9627)）引入 `sandbox.credentials`；`v2.1.341`（[L981](../CHANGELOG.md#L981)）升级为**默认禁止沙盒命令读取已保存的 SSH、云端及类似登录凭证**（[L784](../CHANGELOG.md#L784) 另明确列出隐藏的 `~/.ssh`、`~/.aws`、`~/.okta` 等目录写保护；可通过 `sandbox.filesystem.allowRead` 单项放行或 `sandbox.credentials.preset: "none"` 关闭）；`v2.1.354`（[L23](../CHANGELOG.md#L23)）新增 `sandbox.filesystem.ask` 按路径弹窗放行。
- **高危容器防火墙与云端零凭据**：本地仓库提供 [.devcontainer/init-firewall.sh](../.devcontainer/init-firewall.sh)（`iptables` + `ipset` 出站默认 `DROP`，仅放行 GitHub/npm/Anthropic 白名单 IP）；云端 VM 采用 **Git Proxy** 确保容器内零持久真实凭据。

```mermaid
flowchart LR
    Bash["Claude Code 发起 Bash 命令"] --> Box["OS 内核沙盒\n(macOS Seatbelt / Linux bwrap + Net Namespace)"]
    Box --> FS{"文件系统隔离规则"}
    FS -->|"允许写"| Work["当前工作目录 + TMPDIR"]
    FS -->|"强保护只读 / 隐藏"| Sec["保护 .git/hooks, .claude, .mcp.json\n默认隐藏 ~/.ssh (留公钥/known_hosts), ~/.aws,\n~/.config/gcloud, ~/.azure, ~/.gnupg 等凭证"]
    Box -->|"内核禁直连外网\n仅允许 Unix Socket"| Sock["socat / Unix Domain Socket 桥接"]
    Sock --> Proxy["宿主机代理进程 (沙盒外)"]
    Proxy -->|"校验 allowedDomains"| Net["放行白名单域名 / 未知域名弹窗审批"]
```

> [!IMPORTANT]
> **关键边界澄清（What it is NOT）**  
> **本地 Bash 沙盒只包裹 `Bash` 子进程**，不覆盖主进程内执行的内置工具（`Read`/`Edit`/`WebFetch`）及独立启动的本地 MCP Server——后者由 [模块一](./cc_module_01_core_capabilities.md) 的权限规则、Hook 与工具白名单管控。

### 3.2 实操模板（[examples/settings/settings-bash-sandbox.json](../examples/settings/settings-bash-sandbox.json)）`【官方公开契约/实证】`

```json
{
  "allowManagedPermissionRulesOnly": true,
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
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

- **注意**：`allowUnsandboxedCommands: false` 可彻底封死沙盒失败后请求“脱离沙盒重试”的口子；仅在必须访问特定守护进程（如 `docker`）时做极小化白名单放行。

---

## 四、第五层 · 会话持久化（UUID 链表 JSONL）与文件 Checkpointing

### 4.1 真实问题：把 AI 探索试错和 Git 提交混在一起，会污染仓库历史且难回退

Claude Code 将「对话持久化」与「代码回滚」正交解耦`【官方公开契约/实证】` + `【泄漏源码解析】`：

1. **Append-Only UUID 链表 JSONL（含 Sidechain 支持）**：
   - 落盘于 `~/.claude/projects/<project-hash>/<session-id>.jsonl`，每条记录携带 `uuid` 与 `parentUuid` 构成可分叉的链表树（原生支持 Sidechain 支线，如 Fork Subagent 与试验分支），完整记录消息、工具调用、压缩边界、权限模式、活跃 `/goal` 与定时任务；
   - 支持三种续跑动作：`--resume` 原地续写、`/branch` 进程内分叉（保留临时权限与后台任务）、`--fork-session` 跨进程派生新会话 ID。
2. **文件 Checkpointing（与 Git 解耦的会话级代码快照）**：
   - 每次提交用户 Prompt 自动留存被内置编辑工具修改过的文件快照，通过 `/rewind`（或空输入框连按两次 `Esc`）支持五种精确动作：`Restore code and conversation`、`Restore conversation`、`Restore code`、`Summarize from here`、`Summarize up to here`（局部压缩方向缓存权衡详见 [模块二](./cc_module_02_complex_tasks.md)）；
   - **100 点滑动窗口 + 永保首个原始快照**：单会话保留最近 **100 个 Checkpoint**，但**永远保留每个被追踪文件的首个原始快照**（随时可一键退回修改前干净基线）；默认约 **30 天**后清理（可用 `cleanupPeriodDays` 延长）；SDK 支持 `sessionStore` 本地落盘 + 远端镜像双写。

> [!IMPORTANT]
> **必须牢记的 5 条硬性工程边界（What Checkpointing Is NOT）**`【官方公开契约/实证】`  
> 1. **自始至终只被 `Bash` 修改的文件不回滚**：仅经内置 `Edit`/`Write`/`NotebookEdit` 改过的文件才进入追踪集（入集后后续 `Bash` 的二次改动才可一并撤销）；  
> 2. **后台 Subagent 新改动不纳入主会话快照**：须靠 Git 或 `isolation: worktree` 隔离；  
> 3. **Mid-turn Steering 纠偏消息无独立快照**（标 `No code restore`，回滚须选该回合起始 Prompt）；  
> 4. **安全跳过符号链接与硬链接**：还原代码时显式跳过 symlink/hard link，防恶意仓库借软链接越界覆写工作区外宿主机文件；  
> 5. **回退随下条 Prompt 落盘 + 多窗口并发打开告警**（[CHANGELOG.md:L24](../CHANGELOG.md#L24)）。Checkpointing 是会话试错安全网，**绝不能替代 Git**。

---

## 五、面试表达框架与深度追问（5 层视角 95 分模板 + 7 道追问）

### 5.1 必考母题的 95 分四层逐字答题框架

> **面试高频母题：「请从底层基础设施视角拆解 Claude Code 的整体底座架构——它是如何同时兼顾启动性能、多端一致、KV Prompt Cache、安全隔离与试错回滚的？」**

1. **第一层 · 自顶向下亮出「5 层物理请求栈坐标系」（15 秒立总纲）**：  
   「Claude Code 不是简单的终端 CLI 套壳，而是一套 **5 层物理栈底座**：L1 是 Bun/TS 多入口启动与并行预热层、L2 是『一核多端 + Bridge + 云端 Brain/Hands/Session 解耦』接入层、L3 是『四块拆分 + 双轨注入 + 锁前缀约束』的 KV Prompt Cache 治理层、L4 是内核级双维 OS 沙盒层、L5 是 UUID 链表 JSONL 持久化与文件 Checkpointing 回滚层。」
2. **第二层 · 指出朴素 Coding Agent 底座必踩的四颗雷**：  
   「多端各写一套逻辑导致能力分裂；把时间戳、`CLAUDE.md` 或动态工具表塞进全局 System Prompt 导致 `O(N^2)` 缓存 100% 击穿；只做应用层规则防不住恶意嵌套子进程窃密；拿 Git 做高频试错回滚既脏历史又打断心流。」
3. **第三层 · 逐层落地硬核工程机制与量化证据**：  
   - **启动与多端解耦（L1–L2）**：`main.tsx` 在模块加载 ~135ms 窗口里抢跑并行拉取 MDM 与 Keychain 省下 ~65ms，一棵代码库承接 CLI/SDK/MCP/Bridge 等 8 大类入口；云端 Managed Agents 解耦 Brain/Hands/Session 将 **p50 TTFT 降 60%、p95 降超 90%**；
   - **缓存治理（L3）**：`splitSysPromptPrefix()` 将 `system[]` 拆成 4 块，用 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 把全网共享静态区（`cacheScope: 'global'`）与会话动态段硬隔离，而把个性化大块的 `CLAUDE.md`/`MEMORY.md` 挪进首条 `isMeta: true` 的 User Message 吃消息级缓存；配合六项锁前缀约束（尾插 `<system-reminder>`、`EnterPlanMode` 保工具表、`defer_loading`、`tengu_agent_list_attach` 消 10.2% 缓存创建浪费、Workflow 5s 错峰、Cron `*/5` 提前 15s）、1h/5m 双桶 TTL 与 14 类失效归因守住 ~92% 命中率；
   - **OS 沙盒与回滚（L4–L5）**：Seatbelt/`bwrap` + 宿主机 Unix Socket 代理 + 默认隐藏 SSH/AWS/GCP 等云凭证（降 84% 弹窗）；UUID 链表 JSONL 支持 Sidechain 分叉，Checkpointing 保持 100 点滑动窗口 + 永保首快照并安全跳过软硬链接。
4. **第四层 · 沉淀可迁移原则**：  
   「底座设计只有两条铁律：**能静动分离锁前缀的绝不原地改头部，能下沉内核原语和独立快照的绝不赌模型自觉。**」

### 5.2 高频深度追问与参考回答（7 题）

1. **Q1：`splitSysPromptPrefix()` 为什么要把 System Prompt 拆成 4 块，而且把 `CLAUDE.md` 和 `MEMORY.md` 挪到第一条 User Message 里？**  
   **A**：`Block 3`（分割线前）是全网所有用户逐字节一致的静态规范，享有 `cacheScope: 'global'` 跨用户共享缓存；而 `CLAUDE.md` 与 `MEMORY.md` 因人因项目而异且体量可能极大，若塞进 System Prompt 会直接把全局共享缓存降级为单人独享甚至击穿。挪到 `messages[0]`（标 `isMeta: true` 并用 `memoize` 冻结）后，静态区继续吃全局缓存、项目规则与记忆吃会话消息级缓存，兼得两层收益。
2. **Q2：`DANGEROUS_uncachedSystemPromptSection` 为什么起了一个带 `DANGEROUS_` 的名字？**  
   **A**：这是极佳的防回归工程文化——System Prompt 动态段里绝大多数 Section 都靠 `memoize` 保持会话内不变，只有像 `mcp_instructions`（MCP 服务器可能在轮间连断）这样不得不每轮重算的字段才允许不缓存。加 `DANGEROUS_` 前缀能在代码评审时一眼警示开发者：往这里塞任何易变内容都会引发缓存雪崩。
3. **Q3：为什么把 Subagent、Teammate 和 Compaction 划入 5 分钟 TTL 缓存桶，而不是跟主会话一样用 1 小时桶？**  
   **A**：1h Cache Write 溢价明显高于 5m。主会话持续数小时且穿插人工思考，1h 桶能用一次写溢价换几十轮 1/10 单价的 Cache Read；而 Subagent 和压缩几分钟内即销毁，付 1h 写溢价纯属浪费。
4. **Q4：云端托管 Agent 为什么要把 Brain、Hands 和 Session 拆成三个独立子系统？**  
   **A**：绑在单容器里会导致容器冷启动直接拖垮首字延迟、崩溃易丢状态。解耦后 Brain 无状态秒级拉起、Session 独立持久化事件流、Hands 容器池热分配，实测将 p50 TTFT 降低约 60%、p95 降低超过 90%。
5. **Q5：`main.tsx` 是怎么在不改业务功能的前提下把 CLI 冷启动压低 65ms 的？**  
   **A**：利用 JS/Bun 模块图加载需要约 135ms 的自然等待期，在文件最顶部所有重型 `import` 完成之前，先以副作用异步并发触发两项最慢的系统调用（企业 MDM 配置读取 + macOS Keychain 鉴权查询），将原本串行的「加载模块 → 查配置 → 查钥匙串」折叠为并行预热。
6. **Q6：OS 沙盒已经限制了写目录和域名白名单，为什么还需要应用层权限规则和 Auto Mode？反过来为什么有了 Auto Mode 还要开沙盒？**  
   **A**：本地 OS 沙盒只包裹 `Bash` 子进程，既识别不了工作区内的语义破坏（如删核心业务代码）也不管内置工具；而应用层规则与 AI 分类器既看不透嵌套依赖脚本的底层 I/O，又挡不住用户被钓鱼亲手粘进输入框的恶意 Prompt（红队 24/25 穿透）——只有「语义风控 + 内核沙盒默认隐藏云凭证」才构成纵深防御。
7. **Q7：Checkpointing 为什么设 100 点滑动窗口却要「永保首个快照」？如果文件全程只被 `Bash` 改过能用 `/rewind` 撤销吗？**  
   **A**：100 点上限控磁盘，永保首快照保证无论试错多少轮都能一键退回修改前干净基线（且显式跳过软硬链接防越界写宿主机）；全程只被 `Bash` 改过的文件**不会**进入追踪集（须先被 `Edit`/`Write`/`NotebookEdit` 改过入集，后续 `Bash` 改动才会一并纳入），因此必须依靠 Git 兜底。
