# Claude Code 深度专题 · 模块六：扩展生态与工作流（扩展形态 × 确定性 5 层全景）

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「扩展形态 × 确定性程度」5 层坐标系**（声明式规则 → 渐进式知识包 Skills → 外部协议与代码智能 MCP/LSP/Bridge → 确定性门禁与分发打包 Hooks/Mods/Plugins → 大规模工作流与自主总纲），收口 Claude Code 全套工程化六件套与高阶自治能力，并与 [模块零（Bridge 与云端）](./cc_module_00_infrastructure.md)、[模块一（Hooks/Mods 与检索）](./cc_module_01_core_capabilities.md) 与 [模块三（CLAUDE.md 与记忆）](./cc_module_03_memory.md) 显式联动。  
> **双源边界声明**：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[.claude/commands/commit-push-pr.md](../.claude/commands/commit-push-pr.md)、[claude-code.d.ts](../mods/types/claude-code.d.ts)、[CHANGELOG.md](../CHANGELOG.md)）、官方文档与 Anthropic 官方消融研究；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏客户端源码（涵盖 `src/services/lsp/LSPServerManager.ts`、9 类语义操作清单、Skills `realpath()` 冲突检测与 `claude-vscode` 专享桥接通知）。

---

## 目录导航

- [导读：扩展生态 5 层全景与工程化六件套速查表（MECE 全局坐标）](#导读扩展生态-5-层全景与工程化六件套速查表mece-全局坐标)
- [一、第一、二层 · 六件套联动、Agent Skills 渐进披露与冲突检测](#一第一二层--六件套联动agent-skills-渐进披露与冲突检测)
- [二、第三层 · MCP 生态、LSP 代码智能双通道与上下文膨胀治理](#二第三层--mcp-生态lsp-代码智能双通道与上下文膨胀治理)
- [三、第四层 · 确定性门禁与 Plugins 分发打包安全模型](#三第四层--确定性门禁与-plugins-分发打包安全模型)
- [四、第五层 · 大规模工作流运行时（Dynamic Workflows 与 Replay Journal）](#四第五层--大规模工作流运行时dynamic-workflows-与-replay-journal)
- [五、第五层 · 目标自主循环（原生 /goal 独立评估器与四大自治原语）](#五第五层--目标自主循环原生-goal-独立评估器与四大自治原语)
- [系列收束总纲 · 集成式 Harness 架构总纲（单循环收敛与 Unhobbling 消融实证）](#系列收束总纲--集成式-harness-架构总纲单循环收敛与-unhobbling-消融实证)
- [六、面试表达框架与深度追问（双 95 分模板 + 7 道追问）](#六面试表达框架与深度追问双-95-分模板--7-道追问)

---

## 导读：扩展生态 5 层全景与工程化六件套速查表（MECE 全局坐标）

把裸模型武装成带着团队规范、专业 SOP、外部系统连接、代码语义分析与确定性门禁的生产系统，必须沿「**从软建议到硬程序、从单点工具到大规模编排**」五层精准落位：

| 扩展架构层 | 确定性程度与本质定位 | Claude Code 核心组件`【官方公开契约/实证】` / `【泄漏源码解析】` | 本篇落位与跨模块联动 |
| :--- | :--- | :--- | :--- |
| **L1 · 声明式上下文规则层** | 概率遵循 / 入职手册 | `CLAUDE.md` 六层级、`.claude/rules/`（`paths:`）、`Magic Docs` | 详见 [模块三](./cc_module_03_memory.md)；本篇第一节给六件套选型速查 |
| **L2 · 渐进式知识与流程包层** | 按需尾插 / 书架工具书 | **Agent Skills**（`.claude/skills/<name>/SKILL.md`、三级披露、`` !`cmd` `` 预注入、`realpath()` 冲突检测） | **本篇第一节主讲** |
| **L3 · 外部工具与代码智能协议层** | 结构化协议 / 伸出去的手与语义眼 | **MCP**（Discovery Cache / Tool Search / REPL / Tasks / Elicitation）+ **LSP**（`LSPServerManager` + `LSPTool` 9 种语义操作与诊断）+ **IDE Bridge**（`claude-vscode`） | **本篇第二节主讲**；Remote Control 底层详见 [模块零](./cc_module_00_infrastructure.md) |
| **L4 · 确定性门禁与打包分发层** | 100% 程序确定性 / 门禁与收纳盒 | **Classic Hooks**（35 事件）+ **Mods**（5 层洋葱链）+ **Plugins Marketplace**（打包分发，不新增底层原语） | **本篇第三节收束分发与安全边界**；Hooks/Mods 实现详见 [模块一](./cc_module_01_core_capabilities.md) |
| **L5 · 大规模编排与目标自治层** | 确定性脚本重放 + 独立模型裁判 | **Dynamic Workflows**（纯 JS + Replay Journal + 5s 错峰）+ 原生 **`/goal`**（另附独立**系列收束总纲**） | **本篇第四、五节主讲** |

---

## 一、第一、二层 · 六件套联动、Agent Skills 渐进披露与冲突检测

### 1.1 工程化六件套一秒对号入座

| 真实工程需求 | 应该选用的组件 | 本质类比 |
| :--- | :--- | :--- |
| 每次开新会话都要重申技术栈、构建命令、核心禁区 | **`CLAUDE.md` / `.claude/rules/`** | **入职手册**（启动或命中路径必看） |
| 发布流程、Code Review 清单等专项 SOP，用时再展开 | **Skills（`SKILL.md`）** | **书架工具书**（平时只记简介，用时翻正文） |
| 全仓排查/安全审查中间噪音太大，主对话越聊越笨 | **Subagents**（见 [模块二](./cc_module_02_complex_tasks.md)） | **专项调研组员**（隔离上下文，只交精炼结论） |
| 需要直连 GitHub PR、Jira、PostgreSQL 等外部系统 | **MCP** | **统一硬件插口（USB-C）** |
| 格式化、禁改 `.env`、必过单测，绝不能靠模型自觉 | **Hooks / Mods**（见 [模块一](./cc_module_01_core_capabilities.md)） | **程序化门禁系统**（100% 确定性触发） |
| 把上述全部配置打包分发给新项目与全团队一键安装 | **Plugins（Marketplace）** | **包管理收纳盒**（只管分发，不新增底层原语） |

**一次完整 PR 审查与修复的六件套协同**：会话启动载入 `CLAUDE.md` → **MCP** 拉 PR Diff → 派只读 `code-reviewer` **Subagent** 挂 `code-review` **Skill** 清单逐条核查 → 主对话收精简清单动手修码 → `Edit` 触发 **PostToolUse Hook** 自动格式化、碰密钥被 **PreToolUse Hook** (`exit 2`) 拦截 → 修完经 **MCP** 评回 PR —— 整套配置由同事一行 `/plugin install my-review-kit@team-marketplace` 从团队 **Plugin** 市场一键装好。

### 1.2 Agent Skills 三级渐进披露、来源与 `realpath()` 冲突检测`【官方公开契约/实证】` + `【泄漏源码解析】`

- **L1（目录摘要常驻）**：启动仅注入 `name` 与精简 `description`；标 `disable-model-invocation: true` 则连简介都不占上下文，仅支持人工 `/skill-name` 显式唤起；
- **L2（触发时 Cache-Safe 尾插）**：命中任务时把 `SKILL.md` 正文追加在对话尾部，绝不改动顶部 System Prompt，100% 保护 KV Prompt Cache；
- **L3（深挖与免进上下文脚本执行）**：`references/` 按需 `Read`，`scripts/` 直接执行免源码进窗；
- **动态命令预注入（`` !`command` ``）与 `context: fork`**：正文内嵌前置命令在送给模型前先执行并内联输出（执行前触发 **`PreSkillShellCommand` Hook** 审计）；`context: fork` 在继承父前缀的缓存分身中跑完再回报；
- **目录规范与防冲突细节**`【泄漏源码解析】` + `【官方公开契约/实证】`：磁盘技能强制采用 **`.claude/skills/<skill-name>/SKILL.md`** 文件夹形态（不支持散落单 `.md` 文件，同时兼容历史 `.claude/commands/` 与 MCP Servers）；多源发现时通过 **`realpath()` 规范化真实路径检测符号链接与同名冲突**；官方支持 Enterprise / Personal / Project / 嵌套子目录懒加载 / `--add-dir` / Plugin / `claude.ai` 与 **MCP Skills**（`v2.1.353` GA）共 7 级分发。

### 1.3 本地仓库真实示例（[.claude/commands/commit-push-pr.md](../.claude/commands/commit-push-pr.md) 节选）

```markdown
---
allowed-tools: Bash(git checkout --branch:*), Bash(git add:*), Bash(git status:*), Bash(git push:*), Bash(git commit:*), Bash(gh pr create:*)
description: Commit, push, and open a PR
---

## Context

- Current git status: !`git status`
- Current git diff (staged and unstaged changes): !`git diff HEAD`
- Current branch: !`git branch --show-current`

## Your task

Based on the above changes:
1. Create a new branch if on main
2. Create a single commit with an appropriate message
3. Push the branch to origin
4. Create a pull request using `gh pr create`
<!-- 注：原文另含第 5 条单消息并行执行指令，此处略去 -->
```

---

## 二、第三层 · MCP 生态、LSP 代码智能双通道与上下文膨胀治理

### 2.1 MCP 连接、高级原语与「Skill vs MCP vs CLI」清晰边界`【官方公开契约/实证】`

- **选型红线**：Skill 给「说明书与流程」、MCP 给「可执行的手（Tools/Resources/Prompts）」；如果目标系统已有极其成熟、模型烂熟的 CLI（如 `git`/`gh`），直接走终端往往比硬包一层 MCP 更轻更快；MCP 适用于**无现成 CLI、需维持长连接/OAuth 状态或需双向结构化交互**的外部系统。
- **百工具膨胀治理与 6 大进阶原语**：
  1. **MCP Discovery Cache**（`MCP_DISCOVERY_CACHE=1`，现行边界见 `v2.1.285` [CHANGELOG.md:L6424](../CHANGELOG.md#L6424)）：在**云端会话**中通过环境变量（而非 settings 文件）设置时，重启后复用 connectors 的工具列表免等重复握手；其余普通 MCP 服务器不再缓存目录，改为启动直接建连；
  2. **Tool Search（`defer_loading`）**：首轮仅发稳定轻量存根锁死缓存前缀、消除 30K–50K Schema 膨胀，按需由 `ToolSearch` 拉完整 Schema；
  3. **Code Mode `REPL`**：单步写 JS 批量调多工具并在内存就地清洗庞大 JSON（仍受权限核查），解决多跳往返与中间数据污染；
  4. **MCP Tasks**：耗时数分钟的远端操作转为服务端异步任务，立即返句柄后台推进；
  5. **MCP Elicitation**：工具执行中途缺动态参数或需 OAuth 确认时，允许服务端**反向向宿主发起结构化表单/URL 交互**（支持 `Elicitation`/`ElicitationResult` Hook 编程应答）；
  6. **MCP Channels / Events 与 MCP Skills**：反向事件推送与随服分发最佳实践 Skill；本地 `stdio` 防僵尸三段信号升级 **`SIGINT` → 100ms → `SIGTERM` → 400ms → `SIGKILL`**；项目 `.mcp.json` 与 `headersHelper` 严格受工作区信任门控保护。

### 2.2 补齐拼图：LSP 代码智能双通道与 IDE 专享 MCP 桥接`【官方公开契约/实证】` + `【泄漏源码解析】`

纯文本 `grep`/`ripgrep` 虽然实时零索引，但在大型强类型代码库（TypeScript / Rust / Go / Java）中做「重命名符号」「查接口全部实现」「看改完有没有编译报错」时存在天然语义盲区。官方已发布 LSP 工具与诊断集成（如 [CHANGELOG.md:L1738](../CHANGELOG.md#L1738) 修复 `.gitignore` 过滤与 Windows 盘符编码、[L2559-L2560](../CHANGELOG.md#L2559-L2560) 修复 `Esc` 中断卡死语言服务器与启动期并发调用/诊断），泄漏源码进一步揭示了 `src/services/lsp/LSPServerManager.ts` 与 `LSPTool` 的 **LSP 双通道代码智能**：

1. **通道一 · 主动语义查询（`LSPTool` 9 种操作）**`【泄漏源码解析】`：模型可主动调用 `LSPTool` 发起精确语言服务查询——如 **`goToDefinition`**（跳转定义）、**`findReferences`**（查找全部精准引用，而非同名文本误匹配）等 9 类操作，由 `LSPTool` 负责协同 Git 源文件范围过滤；
2. **通道二 · 被动诊断回流（Diagnostics Feedback）**`【官方公开契约/实证】` + `【泄漏源码解析】`：文件修改后通过语言服务器实时捕获类型与语法诊断错误回馈给模型，形成「改码 → 毫秒级类型自检 → 就地修复」的紧闭环，免去每次微小改动都跑一遍漫长全量构建；
3. **IDE 专享桥接 MCP（`claude-vscode`）**`【泄漏源码解析】`：在 VS Code 集成场景下，名为 `claude-vscode` 的专用 MCP 通道享受一等双向通知——Claude 侧向 VS Code 实时推 `file_updated` 同步视图，VS Code 侧反向推 `log_event` 与工作区状态。

```mermaid
flowchart LR
    Start["会话启动"] --> Cache{"云端 MCP Discovery Cache\n(MCP_DISCOVERY_CACHE=1)"}
    Cache -->|"命中 connectors 缓存"| Stub["Tool Search (defer_loading)\n首轮仅注入轻量存根 (防膨胀 & 锁缓存前缀)"]
    Cache -->|"常规 MCP / 首次"| Conn["建立传输连接 (HTTP / SSE / WS / stdio)\n断连退避重连; stdio 防僵尸 SIGINT->SIGTERM->SIGKILL"]
    Conn --> Stub

    Stub --> Call{"模型按需调用外部与语义能力"}
    Call -->|"常规外部工具"| Search["ToolSearch 按需拉完整 Schema -> 执行"]
    Call -->|"多工具批量编排/清洗"| REPL["Code Mode: REPL 工具 (JS 批处理就地过滤)"]
    Call -->|"强类型代码精准跳转/引用"| LSP["LSPServerManager + LSPTool\n通道 1: 9 种主动语义查询 (goToDefinition / findReferences)\n通道 2: 修改后诊断错误被动回流"]
    Search & REPL --> Adv["双向高级原语: MCP Tasks / MCP Elicitation / Channels & claude-vscode 桥接"]
```

- **Hook Matcher 踩坑**：匹配 MCP 工具必须带完整前缀 `mcp__<server>__<tool>`（插件附带 MCP 须含 `mcp__plugin_<plugin>_<server>__.*`）。

---

## 三、第四层 · 确定性门禁与 Plugins 分发打包安全模型

为了保证 5 层扩展坐标系严丝合缝，第四层专门承载 **100% 程序化确定性门禁**与**跨项目标准化打包分发**：
1. **程序化门禁底座（详见 [模块一第四节](./cc_module_01_core_capabilities.md)）**：外部进程级 **Classic Hooks**（35 事件、5 种 Handler、`exit code 2` 确定性阻断）与进程内低延迟 **Mods**（64 事件、24 能力域、5 层权威洋葱链，如 `mods/hipaa-default` 与 `mods/sec-default`）。
2. **Plugins（Marketplace）的分发边界与安全红线**`【官方公开契约/实证】`：Plugin 本身**不引入任何新的底层运行时原语**，而是将团队已验证的 Skills、Subagents、Hooks、MCP Server 配置与规则集打包为可版本化、可一键安装（`/plugin install <kit>@<marketplace>`）的分发单元；企业可通过托管策略中的 `strictKnownMarketplaces`（见 [模块一 §3.3](./cc_module_01_core_capabilities.md)）锁定只允许从内部审计白名单市场安装。

> [!WARNING]
> **Plugin 安全红线**：安装来路不明的第三方 Plugin 等同于把陌生 U 盘插进开发机——其携带的 Hook 可在本机跑任意命令、MCP 可外连服务，必须仅从团队内部或可信审计源安装。

---

## 四、第五层 · 大规模工作流运行时（Dynamic Workflows 与 Replay Journal）

面对「审计全仓 300 个 API 路由」「将 120 个组件从 JS 迁到 TS」这类大规模、结构化、可重复任务，单会话装不下、3–5 人 Agent Teams 吞吐也不够。**Dynamic Workflows**`【官方公开契约/实证】` 让主模型先写一段**纯 JavaScript 编排脚本**（`agent()`、`parallel()`、`pipeline()`、`phase()`），人工审批后在隔离运行时大规模扇出（默认并发 16 / 上限 256，[CHANGELOG.md:L7507](../CHANGELOG.md#L7507)；单次最多 1,000 次 `agent()`、单 `parallel` 4,096 项），仅把最终综合报告交回主会话：

```mermaid
flowchart TD
    Req["用户需求 / 人类键入 ultracode:"] --> Gen["主模型生成纯 JS 编排脚本 (export const meta + agent/parallel/pipeline/phase)"]
    Gen --> Check{"人工方案审批 & 静态校验\n(禁 Date.now / Math.random / 无参 new Date\n静态检测 JSON Schema 自相矛盾)"}
    Check --> Run["隔离 Workflow Runtime 后台执行 (脚本自身无直接 FS/Shell 权限)"]
    Run --> Stagger["同前缀扇出 5 秒错峰 (等首个子代理写热缓存, 其余全享 Cache Read)"]
    Stagger --> Workers["大规模并行隔离 Subagents"]
    Workers --> Journal["Replay Journal 按 agentIndex 落盘结果 (v2.1.353 支持云端重启与乱序完成不重跑)"]
    Journal -->|"限额/崩溃后在 /workflows 按 p 续跑"| Run
    Journal -->|"完成"| Final["仅将最终综合报告回传主会话"]
```

**四条硬核设计约束**（[d.ts:L708-L726](../mods/types/claude-code.d.ts#L708-L726) & [CHANGELOG.md:L258](../CHANGELOG.md#L258)）：
1. **刻意禁止非确定性 API**（[CHANGELOG.md:L9861](../CHANGELOG.md#L9861)）：调用 `Date.now()`、`Math.random()`、无参 `new Date()` 直接抛错，强制经 `args` 传参，确保崩溃重跑时 `agentIndex` 序列 100% 吻合，**已完成项直接命中 Replay Journal 跳过绝不重复烧钱**；
2. **同前缀 5 秒错峰（Prefix Staggering）**（[CHANGELOG.md:L8744](../CHANGELOG.md#L8744)）：`parallel()` 扇出几十个同前缀子代理时挂起兄弟最多 5 秒（可设 `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS=0` 关闭），等首个写热缓存后其余全走便宜的 Cache Read；
3. **Schema 静态矛盾检测 + `null` 容错**：启动前拦截矛盾 JSON Schema；失败/中止的 `agent()` 返回 `null`，汇总前须 `.filter(Boolean)`；
4. **严格安全触发边界**（[CHANGELOG.md:L9212](../CHANGELOG.md#L9212)）：脚本无直接 FS/Shell 权限；Auto Mode 下脚本动态拼的 Prompt 不视作人类授权；`ultracode:` **仅对人类亲手键入生效**，对 `-p`、定时任务、Webhook 与外部 PR 评论全失效防算力盗刷。

---

## 五、第五层 · 目标自主循环（原生 `/goal` 独立评估器与四大自治原语）

原生 **`/goal`**（`v2.1.139+`）`【官方公开契约/实证】` 在架构本质上是**把目标条件封装成当前会话的 `prompt` 型 `Stop` Hook**：每轮 Turn 准备结束时，**不让主模型自评**（防既当运动员又当裁判），而是调用**独立新鲜的快速评估模型**（默认 `ANTHROPIC_DEFAULT_HAIKU_MODEL`）裁决达标与否：

```mermaid
flowchart TD
    Set["/goal {可验证终态条件}"] --> Turn["主会话执行 Turn (将测试/检查等客观输出留在转录本中)"]
    Turn --> Eval["Turn 结束触发会话级 prompt 型 Stop Hook\n独立快速评估模型 (无工具! 仅凭 Transcript 证据裁决)"]
    Eval --> Judge{"评估裁决"}
    Judge -->|"已满足 / 判定不可能完成"| Done["自动清除 /goal 并向用户交代"]
    Judge -->|"未满足"| IdleCheck{"是否连续多轮不调工具仅空口答复?"}
    IdleCheck -->|"是 (防空转)"| Pause["暂停交还人工"]
    IdleCheck -->|"否"| Turn
```

> [!IMPORTANT]
> **必须牢记的「无工具评估」边界**  
> 独立评估模型**不会调用 `Read`/`Bash` 自己查磁盘或跑测试**，只读当前 Transcript 中已呈现的客观输出！因此 `/goal` 条件必须明确要求打印验证证据（如「运行 `npm test` 且输出 0 failed」）；且因底层基于 Hook，`disableAllHooks: true` 或 `allowManagedHooksOnly` 下不可用。

| 自治原语 | 作用粒度 | 触发判据 | 典型场景 |
| :--- | :--- | :--- | :--- |
| **Auto Mode** | **Per-Tool（工具级）** | 两阶段分类器代审高危工具 | 消除 93% 人工审批疲劳 |
| **`/goal`** | **Per-Turn（回合收敛级）** | 独立小模型凭 Transcript 核验自然语言终态 | 多轮自治直到综合目标达标（与 Auto Mode 黄金搭档） |
| **`Stop` Hook** | **Per-Turn（确定性脚本级）** | 确定性脚本（连续 8 次阻断熔断） | 跨全部会话强制确定性验收（如必过 `tsc`） |
| **`/loop`** | **Time-Based（周期级）** | Cron（`*/5` 提前 15s）或 `ScheduleWakeup` | 持续盯外部异步状态（CI/PR/部署） |

---

## 系列收束总纲 · 集成式 Harness 架构总纲（单循环收敛与 Unhobbling 消融实证）

贯通全部 7 篇 Claude Code 专题的三条架构总纲`【官方公开契约/实证】`：
1. **单循环统一收敛**：Plan Mode、Skills、ToolSearch、LSPTool、Subagents、Cron、Workflows、`/goal` 全部作为标准工具、尾部 `<system-reminder>` 或洋葱中间件挂在同一主循环上，拒绝把引擎切碎成僵化静态图；
2. **Cache First（缓存优先反推一切特性）**：四块拆分、`messages[0]` 冻结数据、`EnterPlanMode`、Skill 尾插、`defer_loading`、`tengu_agent_list_attach`、Cache-Safe Forking、Workflow 5s 错峰、Cron `*/5` 提前 15s 全由一条前缀不变铁律串起；
3. **Continuous Unhobbling（随模型变强持续拆脚手架）**：用定量消融拆除针对旧模型的补偿支架，死守永远拆不掉的确定性工程护城河：

| 分类 | 具体组件与 Anthropic 官方定量消融实证 |
| :--- | :--- |
| **随模型变强须果断拆除的「补偿支架」** | ① 冗长微操 System Prompt（Opus 5 / Fable 5 裁 >80% 微操指令质量反稳）；② 强制填表 Todo/Task 与冗余搜索工具（2026 前沿模型默认关 Todo/Task、Unix 隐藏 `Glob`/`Grep` 回归内嵌 `bfs`/`ugrep`）；③ 客服基准上硬拆固定角色专家增本 **~55%**、每步强制外部审查增本 **~89%**、人为过紧 Token 倒计时致完成率从 **100% 跌至 41%**；④ CL-Bench 上强设“只记失败”记忆规则拉低强模型收益 |
| **模型再强也永不可拆的「确定性护城河」** | ① OS 级沙盒与凭据零暴露隔离；② KV Prompt Cache 工程与高吞吐传输；③ 并发副作用锁、Cgroup 防 OOM 与 Checkpointing/Replay Journal 容错；④ 确定性 Hooks 质量门控、来源审计与独立对抗评估 |

- **官方自检命令**：`/doctor prompt-audit`（审 `CLAUDE.md` 冗余冲突）与 `/claude-api harness-audit`（审过时补偿支架）。

---

## 六、面试表达框架与深度追问（双 95 分模板 + 7 道追问）

### 6.1 两大必考母题的 95 分四层逐字答题框架

#### 母题 A：面试官问「接入上百个 MCP 工具和大量技能后，启动慢、Token 暴涨还动不动炸缓存，如何系统设计扩展层？」
1. **第一层 · 自顶向下亮出「扩展形态 × 确定性 5 层坐标系」**：  
   「治理扩展膨胀不能只靠删工具，而是沿五层把需求放回正确位置：常驻规范进 L1 `CLAUDE.md`/条件规则、专项流程进 L2 Skills 渐进尾插、外部连接与代码语义进 L3 MCP + LSP、确定性红线进 L4 Hooks/Mods（Plugin 只管打包分发）、大规模批处理进 L5 Dynamic Workflows。」
2. **第二层 · 拆透百工具膨胀的三重病根**：  
   「冷启动全量握手拉垮首字延迟 + 首轮 40K Schema 上下文税且连断炸缓存 + 执行期连续 15 跳查询把大量原始 JSON 堆进历史。」
3. **第三层 · 讲清 CC 四板斧组合解法**：  
   「① **MCP Discovery Cache** 本地缓存目录、首次调用再按需建连解冷启动；② **`defer_loading` + `ToolSearch`** 锁死稳定轻量存根防 Schema 膨胀与炸缓存；③ **Code Mode `REPL`** 单步 JS 批量调多工具就地清洗聚合，配 MCP Tasks（异步长任务）与 MCP Elicitation（中途反向表单收集）；④ 强类型代码导航补上 **LSP 双通道**（`LSPTool` 9 种语义查询 + 修改后诊断回流），Skills 用三级披露 + `realpath()` 冲突检测。」
4. **第四层 · 延伸工程边界**：  
   「凡已有成熟 CLI（如 `git`/`gh`）不必硬套 MCP；本地 `stdio` 服务须落死 `SIGINT→SIGTERM→SIGKILL` 防僵尸清理。」

#### 母题 B：面试官问「大模型越来越强，以后是不是不再需要复杂的 Agent Harness 了？」
1. **一句话定性**：**不是不需要 Harness，而是重心正从「帮笨模型思考的补偿支架」彻底转向「保障强模型稳定、省钱、安全落地的确定性护城河（Unhobbling）」。**
2. **用官方定量消融数据立论**：面向前沿强模型保留冗长微操 Prompt、强制 Todo 填表、机械拆专家（+55% 成本）、每步强审查（+89% 成本）和过紧倒计时（完成率 100%→41%）都会反噬效果，必须随代际演进持续拆除。
3. **点明四条永不可拆的物理护城河**：① 不可信代码与用户钓鱼不会因模型聪明而消失 → **OS 沙盒与凭据隔离**永不可拆；② `O(N^2)` 账单物理定律不变 → **KV Prompt Cache 工程**永不可拆；③ 磁盘写盘与网络崩溃不可逆 → **并发锁 + Checkpointing + Replay Journal** 永不可拆；④ 概率模型无法给 100% 合规承诺 → **确定性 Hooks 门控与独立对抗验收**永不可拆。
4. **收口升华**：模型决定 Agent 能做到多高，Harness 决定它能否在生产环境稳定、省钱、安全地做到。

### 6.2 高频深度追问与参考回答（7 题）

1. **Q1：Skill、MCP 和 Plugin 三者到底有什么区别？实际怎么协同？**  
   **A**：Skill 是「按需尾插的操作说明书与 SOP」（知识流程），MCP 是「连接外部系统的统一插口」（可执行的手），Plugin 只是「把 Skills/Subagents/Hooks/MCP 打包分发的收纳盒」，本身不新增底层原语。
2. **Q2：既然 Claude Code 主张用 `grep`/`ripgrep` 做 Agentic Search，为什么源码里又集成了 `LSPServerManager` 与 `LSPTool`？**  
   **A**：二者互补而非互斥：`grep` 零索引毫秒级查字面与正则，但面对强类型大型代码库里的同名函数重载、接口实现追踪和改后即时编译校验存在语义盲区；`LSPTool` 补齐了 `goToDefinition`/`findReferences` 等 9 种精确语义查询，且在改码后通过诊断通道把类型错误实时回流给模型就地修复。
3. **Q3：为什么 Agent Skills 要做三级渐进披露并尾插正文，还提供 `` !`cmd` `` 预注入？**  
   **A**：L1 仅留简介压常驻税；L2 尾插正文保前段 KV Cache；L3 脚本直接跑免源码进窗；`` !`cmd` `` 在模型思考前一次性装配确定性现场（如 `git status`/`diff`）省多轮往返，并由 `PreSkillShellCommand` Hook 守安全。
4. **Q4：MCP Elicitation 解决了传统工具调用的什么死结？**  
   **A**：传统工具单向同步，执行中途缺动态参数或需 OAuth 确认只能报错退出让 LLM 猜着再问人；Elicitation 允许 MCP Server 中途反向向宿主发结构化表单/URL 收集用户回答后原地续跑，并支持 `Elicitation` Hook 编程自动应答。
5. **Q5：Dynamic Workflows 为什么要刻意让 `Date.now()` 和 `Math.random()` 抛错，还要给同前缀并发扇出加 5 秒错峰？**  
   **A**：① 禁非确定性 API 确保崩溃重跑脚本时生成的 `agentIndex` 序列 100% 一致，已完成子代理直接命中 **Replay Journal** 零重跑；② 同前缀 5 秒错峰让首个子代理先完成 Cache Write，其余几十个兄弟全享便宜的 Cache Read。
6. **Q6：原生 `/goal` 为什么另起独立模型当评估器？最容易踩什么坑？**  
   **A**：防主模型“既当运动员又当裁判”自我合理化提前交差；最大坑是**评估器不调任何工具、只读当前 Transcript 已有输出**，因此目标条件必须明确要求打印测试/检查结果。
7. **Q7：为什么 `ultracode:` 关键词在 Webhook 或外部 PR 评论里故意不生效？**  
   **A**：防止外部不可信文本借提示词注入触发千级并发子代理扇出造成巨额算力盗刷——`ultracode:` 严格校验人类亲手键入来源。
