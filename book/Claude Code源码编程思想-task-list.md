# 《Claude Code源码编程思想》Task List

## 项目目标

- 基于 `claude-code-best` 源码写成一本中文技术书稿。
- 结构参考《C++编程思想》：问题驱动、概念递进、源码映射、工程启示。
- 先用 team agents 做 brainstorm 与大纲，再按章节完成全书。
- 交付两份文件：完整书稿与任务清单，并复制到桌面。

## Team Agent 编组

- `Laplace`
  - 主职责：第 1-5 章主写。
  - 交叉贡献：全书学习路径、导读、分部主题句。
- `Dirac`
  - 主职责：第 6-10 章主写。
  - 交叉贡献：全书 6 条工程主线、结语强调点。
- `Hume`
  - 主职责：第 11-16 章主写。
  - 交叉贡献：写作原则、教学模板、章节统一结构建议。
- 主控 agent
  - 主职责：源码勘查、三部结构设计、统一术语、整书合成、落盘与复制。

## Brainstorm 结论

- 全书采用三部、十六章结构。
- 第一部讲系统观与运行时基础。
- 第二部讲工具、恢复、安全与扩展边界。
- 第三部讲交互、状态、渲染与工程化收束。
- 每章统一模板为：
  - 本章要回答的问题
  - 关键术语
  - 章节导言
  - 核心设计
  - 源码路径
  - 工程启示
  - 迁移检查
- 所有章节都吸收三位 agent 的全书级 brainstorm，因此不是单 agent 独立成文。

## 全书目录

1. 重新理解 Claude Code：从 CLI 工具到 Agent 操作系统
2. 薄入口与重装配：cli.tsx 和 main.tsx 的启动哲学
3. 会话先于请求：QueryEngine 的对象化设计
4. 消息是系统中的对象：Message、Context、Prompt 的建模
5. 把一次对话写成协议：query() 的异步生成器循环
6. 可恢复而非快速失败：fallback、compact、retry 与 tombstone
7. Tool 即协议：从 Tool.ts 到 tools.ts 的组合根
8. 从 Shell 到事务编辑：BashTool 与 FileEditTool 的安全设计
9. 权限不是 if-else：PermissionContext 与多阶段安全管线
10. 子代理、团队与 MCP：Claude Code 的可扩展边界
11. 命令即语言：Slash Commands、Skills 与命令系统
12. 上下文工程：CLAUDE.md、memory、git status 与 system prompt
13. REPL 作为交互操作系统：PromptInput、Messages 与布局
14. 自造终端渲染栈：Ink、Renderer、Dispatcher 与虚拟列表
15. 状态、会话与恢复：AppState、store、sessionStorage、file history
16. 工程化收束：多提供方 API、性能剖析、feature flag 与逆向工程启示

## 执行任务清单

| ID | 阶段 | 任务 | 主要负责人 | 协同 agent | 结果 |
| --- | --- | --- | --- | --- | --- |
| T01 | 勘查 | 读取 `README.md`、`CLAUDE.md`、核心入口与运行时文件 | 主控 agent | - | 已完成 |
| T02 | 大纲 | 设计三部、十六章总目录 | 主控 agent | Laplace / Dirac / Hume brainstorm | 已完成 |
| T03 | 方法 | 确定写作风格参考《C++编程思想》 | 主控 agent | Hume | 已完成 |
| T04 | 路线 | 确定全书学习路径、阅读路线与章节依赖 | Laplace | 主控 agent / Dirac / Hume | 已完成 |
| T05 | 主线 | 提炼全书工程主线：会话、协议、恢复、权限、事务、扩展 | Dirac | 主控 agent / Laplace / Hume | 已完成 |
| T06 | 模板 | 确定每章统一模板与迁移检查形式 | Hume | 主控 agent / Laplace / Dirac | 已完成 |
| T07 | 第一部 | 第 1 章主写与整合 | Laplace | Dirac / Hume / 主控 agent | 已完成 |
| T08 | 第一部 | 第 2 章主写与整合 | Laplace | Dirac / Hume / 主控 agent | 已完成 |
| T09 | 第一部 | 第 3 章主写与整合 | Laplace | Dirac / Hume / 主控 agent | 已完成 |
| T10 | 第一部 | 第 4 章主写与整合 | Laplace | Dirac / Hume / 主控 agent | 已完成 |
| T11 | 第一部 | 第 5 章主写与整合 | Laplace | Dirac / Hume / 主控 agent | 已完成 |
| T12 | 第二部 | 第 6 章主写与整合 | Dirac | Laplace / Hume / 主控 agent | 已完成 |
| T13 | 第二部 | 第 7 章主写与整合 | Dirac | Laplace / Hume / 主控 agent | 已完成 |
| T14 | 第二部 | 第 8 章主写与整合 | Dirac | Laplace / Hume / 主控 agent | 已完成 |
| T15 | 第二部 | 第 9 章主写与整合 | Dirac | Laplace / Hume / 主控 agent | 已完成 |
| T16 | 第二部 | 第 10 章主写与整合 | Dirac | Laplace / Hume / 主控 agent | 已完成 |
| T17 | 第三部 | 第 11 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T18 | 第三部 | 第 12 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T19 | 第三部 | 第 13 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T20 | 第三部 | 第 14 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T21 | 第三部 | 第 15 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T22 | 第三部 | 第 16 章主写与整合 | Hume | Laplace / Dirac / 主控 agent | 已完成 |
| T23 | 合成 | 统一术语、补写序言、导读、结语 | 主控 agent | 全体 brainstorm 结果 | 已完成 |
| T24 | 校对 | 核对源码路径与章节落点 | 主控 agent | - | 已完成 |
| T25 | 交付 | 保存至工作区 `book/` | 主控 agent | - | 已完成 |
| T26 | 交付 | 复制到桌面 | 主控 agent | - | 已完成 |

## 章节与源码对应焦点

| 章节 | 重点源码路径 |
| --- | --- |
| 第 1 章 | `src/QueryEngine.ts`, `src/query.ts`, `src/context.ts` |
| 第 2 章 | `src/entrypoints/cli.tsx`, `src/main.tsx`, `src/utils/earlyInput.ts` |
| 第 3 章 | `src/QueryEngine.ts`, `src/query.ts` |
| 第 4 章 | `src/types/message.ts`, `src/context.ts` |
| 第 5 章 | `src/query.ts`, `src/query/config.ts`, `src/query/deps.ts` |
| 第 6 章 | `src/query.ts`, `src/QueryEngine.ts` |
| 第 7 章 | `src/Tool.ts`, `src/tools.ts`, `src/tools/AgentTool/AgentTool.tsx` |
| 第 8 章 | `src/tools/BashTool/bashPermissions.ts`, `src/tools/FileEditTool/FileEditTool.ts`, `src/components/permissions/PermissionRequest.tsx` |
| 第 9 章 | `src/hooks/toolPermission/PermissionContext.ts`, `src/tools/BashTool/bashPermissions.ts`, `src/components/permissions/PermissionRequest.tsx` |
| 第 10 章 | `src/tools/AgentTool/AgentTool.tsx`, `src/tools.ts`, `src/query.ts` |
| 第 11 章 | `src/commands.ts`, `src/screens/REPL.tsx` |
| 第 12 章 | `src/context.ts`, `src/state/AppState.tsx`, `src/services/api/claude.ts` |
| 第 13 章 | `src/screens/REPL.tsx`, `src/main.tsx`, `src/state/AppState.tsx` |
| 第 14 章 | `src/ink/ink.tsx`, `src/ink/reconciler.ts`, `src/ink/renderer.ts`, `src/ink/events/dispatcher.ts` |
| 第 15 章 | `src/state/AppState.tsx`, `src/context.ts`, `src/commands.ts` |
| 第 16 章 | `src/services/api/claude.ts`, `src/main.tsx`, `src/context.ts`, `src/screens/REPL.tsx` |

## 输出文件

- `book/Claude Code源码编程思想.md`
- `book/Claude Code源码编程思想-task-list.md`

## 最终状态

- 书稿：已完成
- task list：已完成
- Desktop 复制：已完成
