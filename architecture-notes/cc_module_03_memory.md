# Claude Code 深度专题 · 模块三：六维记忆体系全景与源码级拆解

> **全局框架定位（MECE 坐标系）**：本文采用跨 Harness 通用的**「时间尺度 × 作用域」六维记忆坐标系**，自顶向下打通 Claude Code 从单轮内存态到跨天跨团队离线重塑的全部记忆模块，并与 [模块一（基础能力）](./cc_module_01_core_capabilities.md)、[模块二（复杂任务与压缩）](./cc_module_02_complex_tasks.md) 显式联动，彻底消除跨模块割裂与认知盲区。  
> **双源边界声明**：本文严格区分信息来源：
> - **`【官方公开契约/实证】`**：核验自本地官方仓库（[mods/agents-md/hooks/register.ts](../mods/agents-md/hooks/register.ts)、[CHANGELOG.md](../CHANGELOG.md)）、官方文档与 Anthropic 研究文章 *The components of agent memory*（Nov 6, 2026）；
> - **`【泄漏源码解析】`**：核验自 2026 年公开分析的 `v2.1.88` npm sourcemap 泄漏 TypeScript 客户端源码（涵盖 `src/QueryEngine.ts`、`src/utils/claudemd.ts`、`src/services/SessionMemory/`、`src/memdir/`、`src/services/extractMemories/`、`src/services/teamMemorySync/`、`src/services/magicDocs/` 与 `src/services/autoDream/`）。

---

## 目录导航

- [导读：六维记忆体系全景地图（MECE 全局坐标与源码映射）](#导读六维记忆体系全景地图mece-全局坐标与源码映射)
- [一、底层设计哲学：为什么不用向量数据库？（四派病根与全生命周期链路）](#一底层设计哲学为什么不用向量数据库四派病根与全生命周期链路)
- [二、第一维 · 指令记忆（CLAUDE.md 六层级、条件规则、双截断与 Magic Docs）](#二第一维--指令记忆claudemd-六层级条件规则双截断与-magic-docs)
- [三、第二、三维 · 短期记忆与工作记忆（及最易混淆的规则/数据双轨注入）](#三第二三维--短期记忆与工作记忆及最易混淆的规则数据双轨注入)
- [四、第四维 · 摘要记忆（Session Memory 后台持续记笔记与零等待压缩复用）](#四第四维--摘要记忆session-memory-后台持续记笔记与零等待压缩复用)
- [五、第五维 · 长期记忆（单机持久闭环、五层路径防御与 Team Memory 云端同步）](#五第五维--长期记忆单机持久闭环五层路径防御与-team-memory-云端同步)
- [六、第六维 · 休眠重塑记忆（AutoDream 五步门控链、四阶段整理与消融实证）](#六第六维--休眠重塑记忆autodream-五步门控链四阶段整理与消融实证)
- [七、记忆安全纵深加固（Memory Poisoning 防御与知识落位速查表）](#七记忆安全纵深加固memory-poisoning-防御与知识落位速查表)
- [八、面试表达框架与深度追问（六维视角 95 分模板 + 8 道追问）](#八面试表达框架与深度追问六维视角-95-分模板--8-道追问)

---

## 导读：六维记忆体系全景地图（MECE 全局坐标与源码映射）

大语言模型本质上是完全无状态的——每一次推理都必须把所有需要依赖的上下文从头送入模型。如果只把「记忆」狭义理解为「存一个 `MEMORY.md` 文件」，在系统设计和面试中就会天然丢掉一大半关键拼图。

沿着 **「时间尺度（毫秒级执行态 → 跨天离线重塑）× 作用域（单步 → 单会话 → 跨会话 → 团队）」** 这根 MECE 坐标轴，Claude Code 的完整记忆架构可以清晰展开为**六个递进维度**：

| 维度与层级 | 时间尺度 / 作用域 | 解决的核心问题 | 物理载体与核心源码模块`【泄漏源码解析】` / `【官方公开契约/实证】` | 在本系列文档中的归属与联动 |
| :--- | :--- | :--- | :--- | :--- |
| **第一维 · 指令记忆（规则级）** | 跨会话 / 静态硬约束 | 给 AI 制定不可违背的仓库规范、安全红线与构建命令 | `CLAUDE.md` 六层叠加、`.claude/rules/*.md`（`paths:`）、`mods/agents-md`、`magicDocs.ts`（`src/utils/claudemd.ts`） | **本篇第二节主讲** |
| **第二维 · 短期记忆（会话内存级）** | 单次会话 / 完整未压缩 | 保存当前会话的完整因果对话链与工具输入输出 | 内存 `QueryEngine.mutableMessages: Message[]` + 磁盘 UUID 链表 JSONL（含 Sidechain） | **本篇第三节概述**；完整循环详见 [模块一](./cc_module_01_core_capabilities.md) |
| **第三维 · 工作记忆（执行态级）** | 当前任务 / 瞬时运行态 | 追踪已读文件热缓存、提取游标、冻结前缀与并发状态 | `readFileState` LRU、提取游标（`hasMemoryWritesSince`）、`memoize` 冻结缓存、投机与中止控制 | **本篇第三节主讲**（重点拆解规则/数据双轨注入边界） |
| **第四维 · 摘要记忆（压缩级）** | 单次会话 / 后台持续演进 | 避免窗口触顶时前台卡死 30 秒现场临时写摘要 | `src/services/SessionMemory/`（单会话 9 段笔记文件，`0o700`/`0o600` + `wx` 原子创建） | **本篇第四节主讲**；与 [模块二](./cc_module_02_complex_tasks.md) 压缩金字塔深度联动 |
| **第五维 · 长期记忆（跨会话持久级）** | 跨会话 / 跨 Worktree / 跨团队 | 沉淀用户偏好、踩坑反馈、项目动态与外部指针并按需精准召回 | `src/memdir/`（`MEMORY.md` + 4 类主题 `.md`）、`extractMemories/`、`findRelevantMemories`、`teamMemorySync/` | **本篇第五节主讲** |
| **第六维 · 休眠重塑记忆（离线巩固级）** | 跨天跨会话 / 周期性后台整理 | 合并碎片、消除与现行代码矛盾的旧记忆、裁剪膨胀索引 | `src/services/autoDream/`（`autoDream.ts` / `consolidationLock.ts` / `consolidationPrompt.ts`）+ KAIROS 每日日志 | **本篇第六节主讲** |

> [!IMPORTANT]
> **源码级架构边界澄清（避免面试过度包装）**  
> 上述「六维体系」是极其清晰的自顶向下分析与面试坐标系，但**源码中并不存在一个名为 `MemoryLayer` 的六层继承体系**：
> - 第二维（`mutableMessages`）与第三维（`readFileState` LRU / 游标 / 中止态）在代码组织上归属于 `QueryEngine` 运行态管理；
> - 真正作为独立记忆服务落地的五大核心子系统是：**`claudemd`（含 `magicDocs`）、`SessionMemory`、`memdir` + `extractMemories`、`teamMemorySync` 以及 `autoDream`**。  
> 面试时先用「六维全景」立全局架构视野，再精准落位到这五大真实服务模块，既宏大又扎实。

---

## 一、底层设计哲学：为什么不用向量数据库？（四派病根与全生命周期链路）

### 1.1 业界四派主流记忆方案的共同病根`【泄漏源码解析】`

大厂面试聊到 Agent 记忆，绝大多数候选人的条件反射是「上向量数据库（Milvus / Qdrant / Mem0）做 Embedding 相似度召回」。而 Claude Code 偏偏走了一条**零向量库、零 Embedding、纯 Markdown 文件系统 + 小模型选择题 + 后台 Fork 复用缓存**的反直觉路线。把业界四派方案放到 Coding Agent 场景下对比，病根一目了然：

| 主流方案 | 核心思路 | 落地到 Coding Agent 的致命硬伤 |
| :--- | :--- | :--- |
| **1. 滑动窗口 Memory** | 只留最近 N 轮，旧对话直接丢弃 | 开局交代的技术栈与不可逾越的禁区，和无关寒暄一并被无差别砍掉 |
| **2. 定期对话摘要** | 每隔 N 轮调 LLM 概括历史 | 技术细节极易压糊（把「网关用 Kong 禁用 Nginx」压成「讨论了网关选型」），且每 N 轮同步摘要拖慢体验 |
| **3. 向量检索 Memory**（Mem0 / RAG） | 文本切片转 Embedding 存向量库，按余弦相似度取 Top-K | ① **相似 ≠ 相关**（问「修个登录 Bug」招回一堆历史无关 Bug 噪音）；② **换 Embedding 模型召回漂移**；③ 运维向量库+切片+更新冲突合并极重；④ **768 维浮点黑盒，人类无法直接打开审计和修改** |
| **4. 分层 OS Memory**（MemGPT / Letta） | 让模型充当 OS 自己搬运 Core/Recall/Archival | 概念与 Prompt 负担极重，底层冷层检索依然绕不开向量相似度的黑盒硬伤 |

**四大共同病根**：① 自由文本无 Schema 约束，跑三个月变成垃圾堆；② 不区分记忆类型，把用户画像、操作规则、临时动态、外部链接混为一谈；③ 缺乏时间老化验证，过期记忆沦为极具误导性的**「权威错误」**；④ 重检索、轻写入，入口不把关导致「垃圾进、垃圾出」。

### 1.2 一张图看懂六维记忆在单次会话全生命周期中的协作时序

```mermaid
flowchart TB
    Start["会话启动"] --> Boot1["1. loadMemoryPrompt(): 规则模板注入 System Prompt 动态段 (memoize)"]
    Start --> Boot2["2. getUserContext() + getMemoryFiles(): CLAUDE.md + MEMORY.md 作为首条 isMeta User Message 注入 (memoize)"]
    Start --> Boot3["3. initSessionMemory(): 注册 postSamplingHook"]
    Start --> Boot4["4. startTeamMemoryWatcher(): 拉取服务端团队记忆并监听 team/ 目录"]

    Boot1 & Boot2 & Boot3 & Boot4 --> Turn["每轮用户提问"]

    Turn --> Read["并行预取 findRelevantMemories: 扫前 30 行 frontmatter -> Sonnet 选 Top-5 -> >1 天加老化警告"]
    Turn --> Sample["主模型推理与工具执行 (QueryEngine 维护 mutableMessages 与 readFileState LRU)"]
    Read -.->|"零额外延迟注入 system-reminder"| Sample

    Sample --> PostSample["每次采样后 postSamplingHook: 检查三阈值 (10K / 5K / 3 工具)"]
    PostSample -->|"达标"| SessMem["后台 Fork 更新单一 Session Memory (9 段会话笔记, 0o600)"]

    Sample -->|"单轮无更多工具调用 -> Stop Hooks"| StopHook{"Stop Hooks 并发后台调度"}
    StopHook --> Extract["executeExtractMemories: 互斥检查 -> Fork 抽取 4 类长期记忆"]
    StopHook --> DreamGate["AutoDream 五步门控: 开关 -> 24h 时间门 -> 10m 节流 -> 5 会话门 -> 文件锁"]
    DreamGate -->|"全部通过"| DreamRun["后台 Fork 四阶段休眠重塑: Orient -> Gather -> Consolidate -> Prune"]

    Sample -->|"上下文触顶需要压缩"| CompactGate{"自动压缩双路径"}
    CompactGate -->|"优先路径"| FastCompact["trySessionMemoryCompaction: 直接复用 Session Memory + 留 10K-40K 热尾"]
    CompactGate -->|"回退路径"| FullCompact["compactConversation: 现场 Fork 生成 9 段摘要 (见模块二)"]

    Extract --> TeamGuard["若写入 team/: teamMemSecretGuard 拦截 -> 2s 防抖 -> secretScanner 扫描 -> ETag PUT 推送"]
```

核心贯穿设计模式——**`runForkedAgent()` 统一后台底座**`【泄漏源码解析】`：无论是 `SessionMemory` 实时记笔记、`extractMemories` 轮末抽取、`AutoDream` 休眠整理、`compactConversation` 全量压缩还是 `MagicDocs` 自动刷新文档，Claude Code 全部复用同一个 `runForkedAgent()` 原语——**克隆父 `readFileState`、共享父对话热 Prompt Cache（大幅降低后台推理成本）、分配独立 transcript 并严控工具权限白名单**，让后台智能与主对话零干扰并行。

---

## 二、第一维 · 指令记忆（`CLAUDE.md` 六层级、条件规则、双截断与 `Magic Docs`）

### 2.1 真实问题：为什么一个 `CLAUDE.md` 远远不够？

如果把公司强制合规红线、个人交互习惯、仓库共享架构规范、本机私有调试端口以及 AI 自主沉淀的经验全部塞进单个文件，权限归属、Git 协作边界和上下文体积都会瞬间失控。

### 2.2 六层级叠加加载、条件懒加载与防「长行炸弹」双截断

Claude Code 采用 **六层级累加加载（由低到高叠加，非简单覆盖）**`【泄漏源码解析】` + `【官方公开契约/实证】`：

1. **Managed（企业托管层）**：系统级目录，仅管理员可改，不可被低层配置排除（如「严禁提交密钥」）；
2. **User（用户全局层，`~/.claude/CLAUDE.md`）**：个人跨项目偏好；
3. **Project（项目共享层，仓库根/子目录 `CLAUDE.md`）**：签入 Git 团队共享；
4. **Local（本地私有层，`CLAUDE.local.md`）**：默认不签入 Git，个人本机专属约定；
5. **Auto（`AutoMem` 索引层，`~/.claude/projects/<repo>/memory/MEMORY.md`）**：AI 自动学习的个人项目记忆目录；
6. **Team（`TeamMem` 索引层，Auto 下 `team/` 子目录，需 Feature Flag 开启）**：经云端同步的团队共享 AI 记忆。

配套四项关键工程护栏：
- **`@include` / `@import` 复用**`【官方公开契约/实证】`：最多支持 **4 跳**外部 Markdown 引用；仓库外路径首次加载须经用户审批，加载时自动剥离 HTML 注释防隐形 Prompt 注入。
- **条件规则按需注入（`.claude/rules/*.md`）**`【官方公开契约/实证】`：在 Frontmatter 声明 `paths: ["**/*.tsx", "db/migrations/**/*.sql"]`，仅编辑匹配文件时才注入对应规范（受 **1,000 模式 / 4 MiB** 防 DoS 预算保护）。
- **行数 + 字节双维度硬截断**`【泄漏源码解析】` + `【官方公开契约/实证】`：针对第 5 层 `AutoMem` 的 **`MEMORY.md` 索引**，Anthropic 线上实测出现极端案例 `p100 observed: 197KB under 200 lines`（不到 200 行但单行极长，直接撑爆启动前缀）；自 `v2.1.83`（[CHANGELOG.md:L11717](../CHANGELOG.md#L11717)）起对 `MEMORY.md` 实施 `MAX_ENTRYPOINT_LINES = 200` 与 `MAX_ENTRYPOINT_BYTES = 25_000`（25 KB）**先触达者即截断**并追加显式告警（`v2.1.354` [L25](../CHANGELOG.md#L25) 在启动与 `/status` 呈现告警）；而对于超大的嵌套项目 `CLAUDE.md`，官方日志（[L4733](../CHANGELOG.md#L4733)）确认超限时仅加载开头部分以防反复触发压缩。
- **开源跨工具兼容层 `mods/agents-md`**`【官方公开契约/实证】`：本地仓库 [mods/agents-md/hooks/register.ts](../mods/agents-md/hooks/register.ts) 提供四种策略（`claude-md-or-agents-md` 默认、`claude-md-and-agents-md`、`claude-md`、`managed-only`），平滑兼容 Codex / Pi 生态的 `AGENTS.md`（读取子目录文件时按需挂接嵌套 `AGENTS.md`）。

### 2.3 进阶特性：`Magic Docs` 自主保鲜文档`【泄漏源码解析】`

静态 `CLAUDE.md` 和架构文档最大的痛点是「写完三个月没人改，慢慢腐烂过时」。泄漏源码 `src/services/magicDocs/magicDocs.ts` 实现了一套由 AI 自主维护的文档保鲜机制：
- 在项目文档顶部标记特定 `MAGIC DOC` 头部后，当 `FileReadTool` 读取该文件时通过 `registerFileReadListener()` 触发过期检查；
- 若检测到文档滞后于当前会话上下文，后台派发 `runForkedAgent` 子代理用 `FileEditTool` 静默更新文档，也可通过 `/magic-docs` 命令手动触发全仓托管文档审计刷新。

### 2.4 实操示例

```markdown
<!-- .claude/rules/sql-migrations.md（仅编辑 SQL 迁移文件时才按需加载） -->
---
paths:
  - "db/migrations/**/*.sql"
  - "prisma/migrations/**"
---

1. 禁止修改已有历史迁移文件，只能新增版本文件；
2. 大表加索引必须使用 `CREATE INDEX CONCURRENTLY` 避免锁表。
```

---

## 三、第二、三维 · 短期记忆与工作记忆（及最易混淆的规则/数据双轨注入）

### 3.1 第二维（短期记忆）与第三维（工作记忆）的核心组成`【泄漏源码解析】`

这两层位于 `src/QueryEngine.ts` 与主循环运行态内存中，直接决定当前任务的连续性与零成本复用：

- **第二维 · 短期记忆（会话完整对话链）**：
  - 内存态：`QueryEngine.mutableMessages: Message[]` 跨 Turn 持久化保存当前会话的未压缩完整对话历史（含用户消息、助手文本/思考、成对的 `tool_use`/`tool_result`）；
  - 落盘态：持久化为 **UUID 链表结构的 JSONL 文件**（支持 Sidechain 分支记录），作为后续压缩、恢复与 `AutoDream` 回溯核验的客观 Ground Truth（单轮驱动循环详见 [模块一](./cc_module_01_core_capabilities.md)）。
- **第三维 · 工作记忆（任务运行态现场）**：
  - **`readFileState`（LRU 文件读取缓存）**：记录本会话已读取的文件路径、版本与活跃度——既是 `runForkedAgent` 克隆上下文的核心字段，也是压缩后并发恢复最近 5 个文件附件（单文件 ≤ 5K / 总计 ≤ 50K，见 [模块二](./cc_module_02_complex_tasks.md)）的数据源；
  - **增量提取游标与互斥标记**：包括 `extractMemories` 的消息偏移游标与 `hasMemoryWritesSince`（避免主代理已手动写记忆时后台重复提取），以及 `SessionMemory` 的上次提取上下文水位与工具调用计数器；
  - **执行态控制与缓存冻结态**：`abortController`、`totalUsage` 累计计费、投机响应状态，以及会话级 `memoize` 冻结缓存。

### 3.2 最易混淆的底层真相：Memory 规则与数据到底注入在请求体的哪里？`【泄漏源码解析】`

几乎 90% 的开发者都误以为 `CLAUDE.md` 和 `MEMORY.md` 是直接拼接在 `System Prompt` 里的。源码（`src/constants/systemPromptSections.ts` 与 `src/utils/api.ts`）揭示了一套极其精妙的**双轨分离注入架构**：

| 注入轨道 | 物理位置 | 承载内容 | 体积与缓存策略 | 为什么必须拆开？ |
| :--- | :--- | :--- | :--- | :--- |
| **轨道一：Memory 行为规则** | `system[]` 数组 **动态段**（`SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 之后） | `systemPromptSection('memory', () => loadMemoryPrompt())` 返回的固定规则模板（4 类型定义、保存两步法、排除清单、核验原则——**零用户数据**） | 约 **3K Token**，通过 `memoize` 在会话内冻结不变 | 因受 `autoMemoryEnabled` / 团队记忆特性开关条件控制、并非全网无条件恒定，故不进 `Block 3` 全局块，而是放在动态段靠 `memoize` 维持会话内字节稳定 |
| **轨道二：`CLAUDE.md` + `MEMORY.md` 真实数据** | `messages[0]` —— 作为**第一条 `isMeta: true` 的 User Message** 包裹在 `<system-reminder>` 中（`prependUserContext()`） | 4 层 `CLAUDE.md`、匹配规则与 `AutoMem` (`MEMORY.md` ≤ 200 行 & ≤ 25KB) / `TeamMem` + 初始日期 | 因项目而异、可能极大，同样经 `getUserContext()` **`memoize` 冻结** | **绝对不能塞进 System Prompt**：Global 静态 System Prompt 跨全网用户共享 `cacheScope: 'global'`，塞入因人因仓而异的大块规则文本会直接破坏全局共享缓存，挪进首条消息后改吃**会话消息级缓存** |

> [!IMPORTANT]
> **关键边界澄清（`memoize` 冻结引发的「可见性延迟」现象）**  
> 因为 `getUserContext()` 与 `getMemoryFiles()` 在会话启动时就被 `memoize` 冻结（直到 `/clear` 或 `/compact` 才主动清空重算）：
> 1. **后台 `extractMemories` 在本轮刚写入的新长期记忆，本会话的 `messages[0]` 索引里并不会立刻刷新出现，而是下一次新会话生效**；
> 2. 这是刻意的缓存保护设计——哪怕中途刷新 10 个字符也会导致整条长会话的 KV Prompt Cache 100% 击穿。同理，用户在长会话中途手动频繁编辑 `CLAUDE.md` 也会在重载时击穿前缀缓存。

---

## 四、第四维 · 摘要记忆（`Session Memory` 后台持续记笔记与零等待压缩复用）

### 4.1 真实问题：为什么不能等上下文撞线了再临时调用 LLM 写摘要？

在 [模块二（复杂任务）](./cc_module_02_complex_tasks.md) 中我们拆解了上下文触顶时的全量重写压缩（`Auto-Compact`）。但如果每次触顶都要临时把 200 轮历史发给大模型从零总结，前台交互必然硬生生卡死 **20–40 秒**。

Claude Code 在 `src/services/SessionMemory/`（与官方契约中的 `'precompute'` 思路一脉相承）给出的高阶解法是：**平时像一个随行速记员一样在后台增量维护一份结构化会话笔记；真到要压缩那一刻，直接把这份现成笔记拿来当摘要用！**

### 4.2 触发三阈值、严格权限落盘与压缩优先路径`【泄漏源码解析】`

1. **挂载点与三道精准阈值**（`src/services/SessionMemory/sessionMemory.ts` & `sessionMemoryUtils.ts`）：
   - 不同于 `extractMemories` 挂在轮末 `stopHook`，`SessionMemory` 通过 `initSessionMemory()` 注册在 **`postSamplingHook`**（每次模型采样后评估），避免一个含 20 次工具调用的超长单轮拖到最后才记笔记；
   - 使用与 `autocompact` 一致的上下文总 Token 估算口径，受三道默认阈值节流：
     - **首次初始化门槛**：`minimumMessageTokensToInit = 10_000`（太短的闲聊不建档）；
     - **增量更新 Token 门槛**：`minimumTokensBetweenUpdate = 5_000`（距上次提取上下文至少增长 5K Token）；
     - **工具调用间隔门槛**：`toolCallsBetweenUpdates = 3`（且若存在超 1 分钟未完成的陈旧提取则视为过期不死等）。
2. **原子安全建档与单文件写权限锁死**（`setupSessionMemoryFile` & `createMemoryFileCanUseTool`）：
   - 创建单会话专属笔记文件时，目录权限严格设为 **`0o700`**（仅属主可进）、文件权限 **`0o600`**（仅属主可读写）、打开标志 **`flag: 'wx'`**（`O_CREAT | O_EXCL` 防止并发覆写）；
   - 通过 `runForkedAgent({ canUseTool: createMemoryFileCanUseTool(memoryPath) })` 启动后台更新——**共享主会话热 Prompt Cache 省钱，且工具白名单锁死只允许修改这一个会话笔记文件**；支持用户通过 `~/.claude/session-memory/config/{template.md, prompt.md}` 自定义 9 段模板与提示词。
3. **压缩时的优先路径与回退兜底**：
   - 当会话触发自动压缩时，引擎首先尝试 **`trySessionMemoryCompaction()`**：直接采用现成维护好的 9 段结构化 `Session Memory`（Session Title / Current State / Task Spec / Files & Functions 等）作为摘要，并保留最近约 **10K–40K Token** 的热尾消息——把压缩等待压到近乎零！
   - 仅当 `Session Memory` 尚未就绪或不可用时，才平滑回退到 `compactConversation()`（见 [模块二](./cc_module_02_complex_tasks.md#三阶段三--事后续航多级渐进压缩sessionmemory-优先复用双方向与-ptl-重试)）现场调用主模型生成 9 段全量摘要。

### 4.3 `Session Memory` vs `Auto Memory（持久记忆）` 清晰边界表

| 对比维度 | 第四维：`Session Memory`（会话摘要记忆） | 第五维：`Auto Memory`（跨会话长期记忆） |
| :--- | :--- | :--- |
| **生命周期与作用域** | 仅限**当前单一会话** | **跨会话、跨 Git Worktree** 永久保留 |
| **磁盘形态** | 单一结构化 Markdown 笔记（`0o600`） | `MEMORY.md` 顶层索引 + 多份按 4 类型组织的主题 `.md` |
| **触发钩子与频率** | **`postSamplingHook`**（每次采样后检查 10K / 5K / 3 工具三阈值） | **`stopHook`**（每轮完整结束且无工具调用时，即发即忘） |
| **核心用途** | 实时承接会话上下文状态，作为 **`trySessionMemoryCompaction` 零等待压缩基底** | 沉淀用户偏好、踩坑教训、项目动态与外部指针，供未来会话检索复用 |

---

## 五、第五维 · 长期记忆（单机持久闭环、五层路径防御与 Team Memory 云端同步）

### 5.1 写什么 & 不写什么：封闭四类型 + 严格排除清单`【泄漏源码解析】`

治好「记忆垃圾堆」的第一刀是**写入纪律**——强制归类为封闭四类型（`MEMORY_TYPES`）：

| 类型 | 记录什么 | 关键结构约束 |
| :--- | :--- | :--- |
| **`user`** | 用户画像（角色、专长、知识背景） | 决定解释深度与类比方式（如对 10 年 Go 后端讲 React 时做后端类比） |
| **`feedback`** | 行为反馈（禁止什么 / 确认有效的做法） | **强制三段结构**：规则本身 + **`Why:`**（踩过的坑）+ **`How to apply:`**（适用条件），防止盲目死守教条 |
| **`project`** | 项目动态（负责人、决策、冻结日期） | 同样要求 `Why` / `How to apply`，且**强制将相对日期（如「周四」）转为绝对日期（如 `2026-03-05`）** |
| **`reference`** | 外部指针（Linear 项目、Grafana 看板、Slack 频道） | 只记「去哪找」，不抄外部系统快照 |

**同等重要的「排除清单（绝不存什么）」**：代码架构、文件路径、函数位置（`grep`/`CLAUDE.md` 现场查更准）、Git 历史（`git log`/`git blame` 才是权威）、已合入的 Bug 修复过程、`CLAUDE.md` 已有内容与临时任务状态。**底层铁律：凡能从当前代码推导的信息一律不存**——代码是活的、记忆是死的，过期代码路径会瞬间沦为「权威错误」。

### 5.2 存储路径解析优先级与五层路径安全防御`【泄漏源码解析】`

长期记忆目录并非硬编码，而是由 `src/memdir/paths.ts` 按高到低优先级动态计算：
1. `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE`（协作/容器挂载覆盖）；
2. `settings.json` 中**可信来源**配置的 `autoMemoryDirectory`；
3. `<memoryBase>/projects/<sanitized-git-root>/memory/`（`memoryBase` 优先 `CLAUDE_CODE_REMOTE_MEMORY_DIR`，否则 `~/.claude`；通过 **Git 根路径规范化**，同一仓库的多个 Git Worktree 自动共享同一份记忆目录）。

围绕路径解析与团队记忆（`teamMemPaths.ts`），源码部署了**五道纵深路径防御**：

| 安全层 | 拦截与规范化逻辑 | 防御的真实攻击面 |
| :--- | :--- | :--- |
| **1. 排除项目级设置覆盖** | 故意将仓库内的 `.claude/settings.json`（`projectSettings`）排除在 `autoMemoryDirectory` 信任来源之外 | 防止恶意第三方仓库将记忆写入目录重定向到 `~/.ssh` 或敏感系统目录 |
| **2. UNC 网络路径拦截** | 拒绝 `\\server\share` 与 `//server/share` | 防止 Windows 下探测远程共享触发 NTLM 凭据泄露 |
| **3. Null 字节拦截** | 拒绝含 `\0` 的路径 | 防御底层 C 文件系统 API 的路径截断攻击 |
| **4. Tilde 展开限制** | 拒绝 `~`、`~/`、`~/.`、`~/..` 等宽泛展开 | 防止意外匹配或暴露整个用户 `HOME` 目录 |
| **5. Unicode NFC 规范化** | 统一执行 Unicode NFC 标准化 | 消除 macOS（NFD）与 Linux（NFC）文件系统对非 ASCII 路径不一致导致的绕过或重复目录 |

### 5.3 单机读写闭环：Fork 抽取、Sonnet 并行预取与相对天数老化警告

```mermaid
flowchart TB
    subgraph WriteLoop["写入闭环 (轮末 Stop Hook 异步抽取)"]
        TurnEnd["主循环结束 (stopHook)"] --> Mutex{"互斥检查: 本轮主代理已显式写记忆?"}
        Mutex -->|"是 (hasMemoryWritesSince)"| SkipW["跳过 (防覆写用户显式保存内容)"]
        Mutex -->|"否"| Extract["executeExtractMemories\nrunForkedAgent 复用主对话 Prompt Cache\n权限: Read/Grep/Glob + 只读 Bash + 仅写 memory 目录"]
        Extract -->|"两步保存: 写带 YAML frontmatter 主题 .md + 更新精简索引"| Store["主题文件 (*.md) + MEMORY.md (在线写入目标每条 ≤150 字符, 总 ≤200 行 & ≤25KB)"]
        Exit["会话退出"] --> Drain["drainPendingExtraction() 等待在途提取落盘"]
    end

    subgraph ReadLoop["读取闭环 (用户输入瞬间与主模型并行预取)"]
        UserMsg["用户提交新消息"] --> Scan["scanMemoryFiles: 仅读前 30 行 frontmatter\n按 mtimeMs 倒序最多扫 200 篇"]
        Scan --> Sonnet["findRelevantMemories: 调用 Sonnet 做选择题\n严苛选 Top-5 (不用 Haiku, 宁少勿错)\n过滤 alreadySurfaced + recentTools 用法文档 (保留坑点!)"]
        Sonnet --> Fresh["加载正文 + memoryFreshnessText\n(>1 天自动标 'N days ago' 老化警告, 逼模型先 grep 验证)"]
        Fresh --> Inject["包裹 system-reminder 注入上下文 (零额外延迟)"]
    end

    Store --> Scan
```

四项高含金量源码细节`【泄漏源码解析】`：
1. **互斥防覆写 + 退出排空**：若用户在当前轮次里主动要求「记住这条规则」且主代理已直接写盘，`hasMemoryWritesSince` 命中后后台 `executeExtractMemories()` 自动跳过，绝不覆盖用户手写内容；会话结束时 `drainPendingExtraction()` 等待在途提取收尾不丢数据。
2. **极低 I/O 扫头 + 并行零延迟预取**：`scanMemoryFiles` 只读每个 `.md` 文件**前 30 行**提取 YAML Frontmatter（按 `mtimeMs` 倒序最多 200 篇）；用户输入瞬间立即调用 `startRelevantMemoryPrefetch` 与主模型（Opus）并行执行，**Sonnet** 几百毫秒返回最多 **5 个文件名**，几乎零端到端延迟。不用更便宜的 Haiku 是因为记忆错召回会污染整条推理链、容错率极低。
3. **工具上下文精准过滤**：除排除本会话已出现过的 `alreadySurfaced` 外，对当前正在使用的 `recentTools` 会**过滤掉工具使用说明书（此时是噪音），但保留「已知 Bug 与坑点」类记忆（此时正是救命信号）**。
4. **为什么用 `"47 days ago"` 而不是 ISO 日期？**：源码注释指出用户曾反馈过期记忆被模型当成现行事实断言——实验表明人类化的相对天数提示（`memoryFreshnessText`，保存超过 1 天即注入）比冷冰冰的 `2026-01-12` 更能有效触发模型的「先 `grep` 核验再下结论」警觉推理。

### 5.4 团队记忆云端同步（`src/services/teamMemorySync/`）`【泄漏源码解析】`

面向多人团队共享项目经验，Claude Code 在个人记忆目录下挂载 `team/` 子目录并配套完整云端同步引擎：
- **三接口 REST 同步与 ETag 乐观并发**：
  - `GET /api/claude_code/team_memory?repo={slug}`（支持 `200`/`304`/`404` 全量或缓存命中拉取）与 `?view=hashes`（仅拉取哈希做轻量变更探测）；
  - 本地 `startTeamMemoryWatcher()` 监听文件改动后 **2 秒防抖**发起 `PUT /api/claude_code/team_memory?repo={slug}` 上传；
  - 依赖 **ETag 乐观锁**处理多人并发编辑——遇 **`412 Precondition Failed`** 自动拉取远端最新版本并合并后再推；遇到永久失败（无 OAuth、无仓库绑定、非 `409`/`429` 的 `4xx`）自动**抑制后续重试推送**，直到发生恢复性文件删除或会话重启，杜绝报错风暴。
- **双层密钥防泄露门禁（防止团队共享变全员泄密）**：
  - **第一层（写入时拦截）**：`teamMemSecretGuard.ts` 挂在 `FileWrite`/`FileEdit` 调用处，检测到疑似密钥当场拦截；
  - **第二层（上传前二次扫描）**：`secretScanner.ts` 在 `pushTeamMemory` 读盘上传前做全量扫描，覆盖 Anthropic/OpenAI/HuggingFace/云服务商/Git/支付/密码学私钥等多类模式（其中诸如 `sk-ant-api03-` 前缀在源码里采用**运行时动态拼接**，防止扫描器源代码自身被静态秘密检测误杀）。

---

## 六、第六维 · 休眠重塑记忆（`AutoDream` 五步门控链、四阶段整理与消融实证）

### 6.1 真实问题：只靠每轮 `extractMemories` 增量写入，跑一个月会怎样？

每轮 `extractMemories` 只能看到当前单轮对话的局部切片——日积月累下来，必然出现三个慢性病：**跨会话产生多个近重复主题文件、半年前被重构推翻的旧事实没人删除、以及 `MEMORY.md` 索引越长越冗长直至触发 200 行/25KB 截断丢失新记忆**。

借鉴人类睡眠期记忆巩固（*Sleep-Time Compute*），Claude Code 在 `src/services/autoDream/` 中实现了后台离线整合引擎 **`AutoDream`**（内部代号 *"Dream: Memory Consolidation"*，亦支持 `/dream` 手动触发；注：本节源码细节均属`【泄漏源码解析】`，本地官方 `CHANGELOG.md` 与 `d.ts` 中尚未公开该命令契约；官方公开消融见 §6.4）。

### 6.2 最小成本优先的五步门控链（核心三重门控 + 锁时间戳复用）`【泄漏源码解析】`

每轮 `stopHook` 都会检查是否该启动 `AutoDream`，但绝不能为了检查就每次扫全盘或起模型。`autoDream.ts` 与 `consolidationLock.ts` 按**成本从最低到最高**串起五步门控：

```mermaid
flowchart LR
    Stop["轮末 stopHook 检查"] --> G1["Gate 1: 特性开关\nisAutoDreamEnabled & 非 KAIROS & 非 remote & AutoMem 开启"]
    G1 -->|"通过"| G2["Gate 2: 时间门 (仅 1 次 stat)\n复用 .consolidate-lock 的 mtime 作为 lastConsolidatedAt\n间隔 >= 24 小时 (minHours = 24)?"]
    G2 -->|"通过"| G3["Gate 3: 扫描节流\n距上次扫描 >= 10 分钟? (防频繁扫盘)"]
    G3 -->|"通过"| G4["Gate 4: 会话门\nmtime > lastConsolidatedAt 的新会话 JSONL >= 5 个\n(minSessions = 5, 不含当前会话)?"]
    G4 -->|"通过"| G5["Gate 5: 文件锁并发互斥 (consolidationLock.ts)\ntryAcquireConsolidationLock() 写入 PID 防多进程并发\n失败时回滚 mtime 不吞待整理窗口"]
    G5 -->|"抢锁成功"| Run["启动 runForkedAgent (只读 Bash + 仅写 memory 目录)\n执行四阶段巩固整理"]
```

- **为何 Gate 1 刻意排除 `KAIROS`，而下节 Phase 2 又读取 `KAIROS` 每日日志？**：常规交互模式依赖每轮末 `stopHook` 的五步门控自动触发 `AutoDream`；而 `KAIROS` 守护模式由自身夜间定时流程直接驱动 `/dream`（见 [模块四 §3.1](./cc_module_04_long_running.md)），因此常规 `stopHook` 门控刻意排除 `KAIROS` 以防双重触发；但两套触发路径共享同一份四阶段整理提示词，故 Phase 2 会优先消费已有 `KAIROS` 每日日志。
- **极精妙的 `.consolidate-lock` `mtime` 复用设计**：既充当多进程并发互斥锁文件（内写进程 PID 做活跃竞争检测），又直接用它的文件系统 `mtime` 记录 `lastConsolidatedAt`——Gate 2 只需极廉价的 **1 次 `stat()` 系统调用**，无需额外维护状态 JSON 或数据库；如果整理中途失败，还能回滚锁文件时间戳避免白等下一个 24 小时。

### 6.3 四阶段反思整理流程（`consolidationPrompt.ts`）`【泄漏源码解析】`

抢锁成功后，受限权限的后台 Fork 子代理严格按四阶段执行自愈式整理（对比 Codex Phase 2 的无网铁笼，Claude Code 同样严格限制：**Bash 仅允许只读命令，文件写入严限 memory 目录内**）：

| 阶段 | 核心动作 | 工程意图 |
| :--- | :--- | :--- |
| **Phase 1 · Orient（定向）** | `ls` 浏览 memory 目录，通读 `MEMORY.md` 并略读现有主题文件 | 先摸清存量拓扑，避免重复造轮子 |
| **Phase 2 · Gather（采集信号）** | 按优先级采集：① KAIROS 每日追加日志 `logs/YYYY/MM/YYYY-MM-DD.md`；② 识别与当前代码库现状矛盾的漂移旧记忆；③ 仅用窄关键词 `grep` 近期会话 JSONL Transcript（严禁全量通读） | 以原始 Transcript 和现行代码为客观 Ground Truth 抓增量与纠偏信号 |
| **Phase 3 · Consolidate（合并重塑）** | 将新信号并入已有主题文件（禁止建近重复文件）；把遗留相对日期全部转为绝对日期；**在源头直接删除已被推翻的旧事实** | 从「只追加」升级为「持续编辑、去重、自愈」 |
| **Phase 4 · Prune & Index（裁剪索引）** | 更新 `MEMORY.md` 严守 `≤ 200 行` 且 `≤ 25KB`；删掉过时指针；**将超过 200 字符的冗长索引行正文下沉到主题文件**（注：在线写入目标为更紧凑的 `≤ 150` 字符，离线整理对历史累积超过 `200` 字符的条目做兜底裁剪）；解决跨文件冲突 | 贯彻「指针上提、细节下沉」，防止索引膨胀成比原代码还大的「博尔赫斯地图」 |

### 6.4 官方三大消融实证（模型变强后的反直觉规律）`【官方公开契约/实证】`

Anthropic 在 *The components of agent memory*（Nov 6, 2026）中披露了三组极具面试价值的消融数据：
1. **强模型下「硬编码写入过滤规则」反而拉低收益**：在 CL-Bench 上，对 Opus 4.7/5 硬写死「只记失败」过滤规则反而跑输自主决策；Sonnet 5 在无额外提醒下已有 **9/10** 概率主动先查记忆（Sonnet 4.6 不足一半）。
2. **多 Agent 绝不可并发写同一份共享记忆总页**：多代理同时更新单一共享页时，因覆写竞争导致 **57 条事实最终只保留 41 条（72%）**；改为「按主题单写者独立建页 + 后续统一汇总」后留存率恢复至 **100%（57/57）**。
3. **在线抽取（`extractMemories`）与离线巩固（`AutoDream`）高度互补**：前者保证次日即用、低延迟捕获上下文，后者负责全局去重、纠错与瘦身。

---

## 七、记忆安全纵深加固（Memory Poisoning 防御与知识落位速查表）

### 7.1 跨会话持久化投毒威胁与全链路防线`【官方公开契约/实证】` + `【泄漏源码解析】`

单会话 Prompt 注入随窗口关闭而消失；一旦外部恶意 PR/Issue/网页诱导模型把恶意指令写进 `MEMORY.md` 或推送进 `team/` 共享记忆，就会演变为**跨会话甚至跨全员的持久化提权后门（Memory Poisoning）**。Claude Code 联合本地 `CHANGELOG.md`（`v2.1.284`–`v2.1.352`）与源码防护构建了四道全链路防线：

```mermaid
flowchart LR
    PathSec["1. 路径防线 (teamMemPaths.ts)\n禁项目级覆写 autoMemoryDirectory\n拦 UNC / Null 字节 / 宽泛 Tilde / NFC 归一"] --> WriteSec["2. 写端防线\nv2.1.285 禁后台/子会话偷开记忆\nv2.1.347 防多窗未读覆写丢行\nv2.1.352 safe-mode 恢复不漏写\nteamMemSecretGuard + secretScanner 双层拦密钥"]
    WriteSec --> Disk[("~/.claude/projects/{repo}/memory/")]
    Disk --> ReadSec["3. 读端防线\nv2.1.284 净化零宽字符与仿冒系统标签\nv2.1.348 语义降权 MEMORY.md 为软参考\n>1 天注入老化警告强制先 grep 验证"]
    ReadSec --> ExecSec["4. 执行端兜底\nAuto Mode Reasoning-Blind 分类器\n+ OS 沙盒默认隐藏敏感凭证目录"]
```

核验自本地 `CHANGELOG.md` 的五项官方安全修复：
1. **读端净化（`v2.1.284`，[CHANGELOG.md:L6490](../CHANGELOG.md#L6490)）**：中和零宽不可见 Unicode 字符与仿冒内部 `<system-reminder>` 标签；
2. **写端防后台偷开（`v2.1.285`，[L6382](../CHANGELOG.md#L6382)）**：禁止后台或工具派生会话通过 `/memory` 擅自启用记忆；
3. **写端防多窗覆写丢行（`v2.1.347`，[L650](../CHANGELOG.md#L650)）**：阻止未读取直接覆写导致覆盖其他并发终端刚追加的新行；
4. **读端语义降权（`v2.1.348`，[L591](../CHANGELOG.md#L591)）**：明确将 `MEMORY.md` 降权为「仅供参考的历史观察」，不可压过强规则；
5. **安全模式恢复不漏写（`v2.1.352`）**：修补 `--safe-mode` 或禁用开关下恢复旧会话仍意外写盘的边界漏洞。

### 7.2 生产工程落地：不同知识到底该放哪一层？

| 知识与约束类型 | 正确落位 | 核心理由 |
| :--- | :--- | :--- |
| 禁读 `.env`、禁强推 `main`、必过单测 | **权限 `deny` / Hooks / OS 沙盒** | 零容忍安全底线，必须由确定性程序强制兜底 |
| 仓库全局规范、技术栈、模块特化规则 | **第一维：`CLAUDE.md` + `paths:` `.claude/rules/`**（可选 `MAGIC DOC` 自动保鲜） | 纳入 Git 评审、高指令权重、条件按需加载不浪费 Token |
| 单次长任务阶段进展与压缩交接基底 | **第四维：`Session Memory`（后台持续维护）** | 单会话独占、优先支撑近零等待 `trySessionMemoryCompaction` |
| 个人偏好、踩坑反馈、项目动态、外部链接 | **第五维：Auto-Memory（`MEMORY.md` + 独立 `.md`）** | 软参考上下文，受四类型约束、老化警告与第六维 `AutoDream` 周期自愈 |
| 多人共享的踩坑避雷与业务约定 | **第五维：`Team Memory`（`team/` + 云端同步）** | 经 ETag 乐观并发同步与双层密钥扫描门禁保护 |

---

## 八、面试表达框架与深度追问（六维视角 95 分模板 + 8 道追问）

### 8.1 必考母题的 95 分四层逐字答题框架

> **面试高频母题：「请系统拆解 Claude Code 的记忆架构是怎么设计的？为什么不用向量数据库？怎么解决长会话压缩、团队同步、过时腐化和投毒安全问题？」**

1. **第一层 · 自顶向下亮出「六维 MECE 坐标系」（15 秒建立架构师全局观）**：  
   「Claude Code 刻意放弃黑盒向量数据库，构建了一套按**时间尺度 × 作用域**层层递进的**六维记忆体系**：第一维是规则级指令记忆（`CLAUDE.md` 六层级与条件规则）、第二维是会话内存短期记忆（`mutableMessages` + UUID 链表 JSONL）、第三维是任务执行态工作记忆（`readFileState` LRU、游标与 `memoize` 冻结态）、第四维是压缩级摘要记忆（`Session Memory` 后台持续笔记）、第五维是跨会话长期记忆（`memdir` + `extractMemories` + `teamMemorySync`）、第六维是离线休眠重塑（`AutoDream`）。」
2. **第二层 · 一针见血点出业界四派共同病根（为什么反直觉不用向量库）**：  
   「滑动窗口丢开局全局约束、定期摘要压糊细节、向量库（Mem0/RAG）存在『相似 ≠ 相关、换模型漂移、运维重、768 维黑盒人类不可审计修改』四重硬伤——根源都是**自由文本无约束、不分类、无老化验证、重检索轻写入**。」
3. **第三层 · 按关键工程机制落地（带源码路径、量化阈值与双轨缓存亮点）**：  
   - **双轨缓存注入与双截断**：`CLAUDE.md` 与 `MEMORY.md` 真实数据并不塞进 System Prompt（防破坏全网共享的 Global 缓存），而是拼成**首条 `isMeta: true` 的 User Message** 并在会话内 `memoize` 冻结（规则模板 3K Token 放 System Prompt 动态段）；索引死守 **200 行 + 25KB 双截断**防御线上实测的 `197KB under 200 lines` 长行炸弹。
   - **统一 `runForkedAgent` 共享父缓存驱动三大后台智能**：
     - **`SessionMemory`** 挂在 `postSamplingHook`，按 **10K 初始化 / 5K 增量 / 3 工具调用** 三阈值在 `0o600` 单文件持续维护 9 段笔记，压缩时优先走 `trySessionMemoryCompaction` 实现近零等待；
     - **`extractMemories`** 挂在轮末 `stopHook`，做互斥防覆写，按封闭 4 类型（`user`/`feedback`/`project`/`reference`，强制 `Why + How to apply` 与绝对日期，禁存代码可推导信息）落盘；读端仅扫每篇**前 30 行** frontmatter，与主模型**并行调用 Sonnet**（不用 Haiku 防误召回）选 Top-5，超 1 天挂 `"N days ago"` 老化警告；
     - **`AutoDream`** 按**最小成本五步门控链（24h 锁文件 `mtime` 时间门 → 10m 节流 → 5 次新会话门 → PID 文件锁）**启动四阶段整理（`Orient → Gather → Consolidate → Prune`），合并去重、删推翻事实、细节下沉。
   - **团队同步与全链路安全**：`teamMemorySync` 走 `/api/claude_code/team_memory` + **ETag 乐观锁（412 拉取合并）** + 写/推**双层密钥扫描门禁**；叠加 `teamMemPaths` 5 层路径防线（禁项目 `.claude/settings.json` 重定向记忆目录到 `~/.ssh`）以及 `v2.1.284`–`v2.1.352` 写读五道防投毒加固。
4. **第四层 · 沉淀四条可迁移通用架构原则**：  
   「**① 规则与数据按缓存作用域双轨分离；② 写入侧强 Schema 与排除清单远比检索侧调参重要；③ 中小候选集下『小模型做选择题 + 索引常驻』优于黑盒向量相似度；④ 记忆不是真理而是带时间戳的快照，必须叠加在线提取、后台预摘要、离线巩固与老化核验四重闭环。**」

### 8.2 高频深度追问与参考回答（8 题）

1. **Q1：`CLAUDE.md` 和 `MEMORY.md` 到底是不是塞在 System Prompt 里的？为什么本会话后台刚写进磁盘的新记忆不会立刻出现在当前对话前缀里？**  
   **A**：不是塞在 System Prompt 里。System Prompt 动态段只放约 3K Token 的固定「记忆行为规则模板」；`CLAUDE.md` 与 `MEMORY.md` 的真实内容由 `getUserContext()` 读取后，通过 `prependUserContext()` 包裹在 `<system-reminder>` 中作为**第一条 `isMeta: true` 的 User Message** 注入，避免大块个性化数据污染跨用户共享的 Global System Prompt 缓存。同时 `getUserContext()` 在整个会话内被 `memoize` 冻结（直到 `/clear` 或 `/compact` 才清空），故意让本会话新写的记忆在下次会话生效，绝不为了立即可见而中途改动前缀击穿整段 KV Prompt Cache。

2. **Q2：既然已经有 Auto-Compact 压缩了，为什么 Claude Code 还要多做一个 `Session Memory`？它跟持久 `Auto Memory` 有什么本质区别？**  
   **A**：传统 Auto-Compact 等到窗口撞线才现场调用模型总结 200 轮历史，前台会卡死 20–40 秒。`Session Memory` 挂在 `postSamplingHook`，在会话过程中按 **10K 初始化 / 5K 增长 / 3 次工具调用** 三阈值用 Fork 子代理持续增量维护一份单一的 9 段会话笔记（权限 `0o600` + `wx`）；真触顶时优先走 `trySessionMemoryCompaction()` 直接拿这份现成笔记拼 10K–40K 热尾，实现近零等待压缩。它与持久 `Auto Memory` 正交：前者只活在当前单会话、服务压缩接力；后者跨会话永久保留、服务未来新会话检索。

3. **Q3：`AutoDream` 的触发门控为什么严格按「时间门 → 扫描节流 → 会话门 → 文件锁」这个顺序排列？锁文件有什么精妙复用？**  
   **A**：遵循**最小成本优先（Cheapest First）**原则：先检查内存开关，再对 `.consolidate-lock` 做仅 **1 次 `stat()`** 系统调用检查距上次整合是否 `≥ 24 小时`——99% 的轮次在这一微秒级检查就直接短路返回，根本不会去扫磁盘上的会话目录！只有时间门通过且距上次扫描 `≥ 10 分钟`，才去统计新会话 JSONL 是否 `≥ 5 个`，最后再通过 `tryAcquireConsolidationLock()` 写 PID 抢文件锁防多终端并发。精妙之处在于锁文件一物两用：内容存 PID 判并发冲突，文件系统 `mtime` 直接充当 `lastConsolidatedAt` 时间戳，且失败时可回滚 `mtime` 不吞掉待整理窗口。

4. **Q4：为什么记忆召回用 Sonnet 而不是更便宜的 Haiku，也不用向量数据库？**  
   **A**：向量数据库给出的是难定阈值的黑盒余弦分数，既容易召回关键词相同但语境无关的噪音，又无法让开发者像打开 Markdown 一样审计修改。Claude Code 仅扫每篇前 30 行 frontmatter，在用户提问瞬间并行调用 Sonnet 做自然语言「选择题」选 Top-5（几百毫秒零额外端到端延迟）；之所以不用 Haiku，是因为记忆错召回会直接带偏整条主模型推理链，容错率极低，Sonnet 的判断精度远值那点差价。

5. **Q5：为什么 `MEMORY.md` 限了 200 行还要加 25KB 上限？为什么陈旧度警告要写成 `"47 days ago"` 而不是标准 ISO 日期？**  
   **A**：① 双截断是为了防御「长行索引炸弹」——Anthropic 线上曾观测到 `p100: 197KB under 200 lines` 的极端情况，单限行数完全拦不住；② 相对天数提示源自源码注释中的实测教训：模型看到冷冰冰的 ISO 时间戳仍容易把过期行号当成现行事实断言，而明确标出 `"47 days ago"` 配合老化警告能更强力触发模型「先 `grep` 核实当前代码」的验证行为。

6. **Q6：多人团队共享 `Team Memory` 时，怎么解决并发冲突、恶意仓库路径劫持和 API Key 意外上传全员泄密？**  
   **A**：三管齐下：① **并发控制**：`/api/claude_code/team_memory` 用 **ETag 乐观锁**，推送遇 `412 Precondition Failed` 自动拉取最新合并；② **路径防劫持**：`teamMemPaths.ts` 实施五层防御，核心是把仓库里的 `.claude/settings.json` 排除在 `autoMemoryDirectory` 信任源之外（防恶意仓库重定向写入 `~/.ssh`），并拦截 UNC 路径、Null 字节、宽泛 `~` 展开和做 Unicode NFC 归一；③ **双层防泄密**：写盘瞬间由 `teamMemSecretGuard.ts` 拦截，上传前再由 `secretScanner.ts` 全量扫一遍（正则前缀运行时拼接防自误报）。

7. **Q7：外部恶意仓库诱导模型往 `MEMORY.md` 写持久化后门（Memory Poisoning），Claude Code 如何四层联防？**  
   **A**：① **路径层**：禁项目设置篡改记忆落盘路径；② **写端**：`v2.1.285` 禁后台/子会话偷开记忆、`v2.1.347` 防多窗未读覆写、`v2.1.352` 封堵 `--safe-mode` 恢复漏写、`AutoDream` 仅限读 Bash 与写 memory 目录；③ **读端**：`v2.1.284` 净化零宽字符与仿冒 `<system-reminder>` 标签、`v2.1.348` 将 `MEMORY.md` 语义降权为软参考；④ **执行端**：仍有 Auto Mode Reasoning-Blind 分类器与 OS 沙盒兜底。

8. **Q8：横向对比 Claude Code 的 `AutoDream` 和 OpenAI Codex 的 `Phase 2` 离线记忆整合，二者工程哲学有什么异同？**  
   **A**：二者殊途同归——都放弃黑盒向量库，都把原始对话 JSONL 当客观 Ground Truth，都在受限沙盒里用专门的整合子代理做去重剪枝和索引维护。差异体现了产品形态取舍：**Claude Code** 偏轻量本地闭环（`.consolidate-lock` 单文件复用 `mtime` + 24h/5 会话门控 + `runForkedAgent` 共享缓存 + 云端 `teamMemorySync`）；**OpenAI Codex** 偏重系统工程隔离（物理拆出独立 SQLite 记忆库 + `primary/secondary` 双窗口配额守卫 + 本地 Git 仓库 Diff 零 LLM 快跳 + 连 `/tmp` 与网络全封死的铁笼沙盒 + `<oai-mem-citation>` 引用正反馈淘汰）。
