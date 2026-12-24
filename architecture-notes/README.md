# Architecture & Interview Notes — Claude Code

本目录保存基于 `anthropics/claude-code` 仓库实证、官方文档与社区泄漏源码分析整理而成的 **Claude Code 架构剖析与面试笔记**（置于独立顶层目录 `architecture-notes/`，避免与上游仓库目录冲突）。

> **双信源标注约定**：Claude Code CLI 核心闭源，所有专题文档均严格区分 `【官方公开契约/实证】`（基于本仓库 `mods/types/claude-code.d.ts`、`CHANGELOG.md`、`examples/`、`.devcontainer/` 与 Anthropic 官方文档）与 `【泄漏源码解析】`（基于社区归档的 `v2.1.88` npm sourcemap TS 源码拆解）。

## v4 模块化深度专题（7 篇 · 统一 MECE 全局坐标系 · 已通过独立交叉评审修订）

| 模块 | 文档 | 全局 MECE 坐标系 | 核心覆盖主题 |
| :--- | :--- | :--- | :--- |
| **M0 基础设施** | [`cc_module_00_infrastructure.md`](./cc_module_00_infrastructure.md) | 5 层物理请求栈 | Bun/React+Ink/Zustand/Zod v4 运行时、MDM+Keychain 预热、8 大类入口、Prompt Cache 4 段切分与 `messages[0]` 注入、OS 沙箱与 UUID 链式 JSONL |
| **M1 核心能力** | [`cc_module_01_core_capabilities.md`](./cc_module_01_core_capabilities.md) | 5 层单 Turn 执行流水线 | `QueryEngine` 跨 Turn 状态机、10 路流式读并发、Search/Edit 护栏、多源权限合并与 `bashSecurity.ts` 23 项静态校验、Classic Hooks 与 Mods 进程内洋葱链 |
| **M2 复杂任务** | [`cc_module_02_complex_tasks.md`](./cc_module_02_complex_tasks.md) | 3 阶段任务生命周期 | Plan Mode 与任务看板、5 类内置通用 Subagent 与 `subagent_type: "fork"`、`SessionMemory` 优先压缩、L1–L5 压缩金字塔与 PTL 递归裁剪、3 次失败熔断 |
| **M3 记忆系统** | [`cc_module_03_memory.md`](./cc_module_03_memory.md) | 6 维 `时间尺度 × 作用域` | 4 层静态 `CLAUDE.md` + `AutoMem`/`TeamMem`、短期/工作记忆与规则数据双轨注入、`runForkedAgent`、`Magic Docs`、`Session Memory`、`teamMemorySync`、`AutoDream` 5 步门控与 4 阶段整合 |
| **M4 长时运行** | [`cc_module_04_long_running.md`](./cc_module_04_long_running.md) | 4 层 `驱动源 × 生命周期` | 任务 DAG 状态机、2 分钟 `auto-background` 与 `Monitor` 保真、Steering / `/goal` / `/proactive` 与未发布 `KAIROS` 边界、Cloud Scheduled Tasks 与 Cache-Aware Jitter |
| **M5 多智能体** | [`cc_module_05_multi_agent_teams.md`](./cc_module_05_multi_agent_teams.md) | 4 层协作架构 | Coordinator 4 阶段与对抗式 `Verification Agent`、`pendingMessages` 直连邮箱 5 项可靠性修复、共享 DAG、分屏双向签名校验与 4 层信任提权防线 |
| **M6 扩展与工作流** | [`cc_module_06_extensions_and_workflows.md`](./cc_module_06_extensions_and_workflows.md) | 5 层 `扩展形态 × 确定性` | 6 件套边界、Skills `realpath()` 冲突检测、MCP 6 原语与 REPL、LSP 双通道与 `claude-vscode` Bridge、Plugins 安全分发、Dynamic Workflows 与 Unhobbling 总纲 |

## 早期总览与跨 Harness 横向对比

| 文档 | 说明 |
| :--- | :--- |
| [`claude_code_analysis.md`](./claude_code_analysis.md) | **Claude Code 早期单篇架构总览**（v1 阶段梳理归档，深度细节请以上述 7 篇 v4 专题为准） |
| [`harness_architecture_interview_guide.md`](./harness_architecture_interview_guide.md) | **Claude Code / OpenAI Codex / Pi 横向架构对比与高级工程师面试指南**（含 Mermaid 拓扑图、8 大技术难点、16 道高频真题与答题骨架） |

## 关联仓库笔记

- Claude Code: [Nevetheless/claude-code (`main`)](https://github.com/Nevetheless/claude-code/tree/main/architecture-notes)
- OpenAI Codex: [Nevetheless/codex (`main`)](https://github.com/Nevetheless/codex/tree/main/architecture-notes)
- Pi: [Nevetheless/pi (`main`)](https://github.com/Nevetheless/pi/tree/main/architecture-notes)
