# Awesome Gemini [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | **简体中文**

> Gemini CLI 的精选资源清单：工具、Extensions、Skills、MCP 服务器、GEMINI.md 实践。

[Gemini CLI](https://github.com/google-gemini/gemini-cli) 是 Google 的开源终端 agent。本清单收的是围绕这个 CLI 的社区生态，加上值得长期收藏的官方文档。它不是 Gemini API 目录。

Gemini CLI 文档写明：2026-06-18 起，非付费和 Google One 用户被转到 [Antigravity CLI](https://antigravity.google/product/antigravity-cli/)，而且 Gemini CLI 没有为 Gemini 4 Neon 做优化。这些限制留在清单里，不改写成「都支持」。

**这份清单和别的不一样在哪：**每周更新，条目保持存活。链接死了就删，不做归档。分区没用了就砍掉。维护约定见 [OPERATIONS.md](OPERATIONS.md)。

**标记说明：**`(Official)` Google 官方 · `(Chinese)` 中文资源 · `(Paid)` 付费或 freemium · 其余为社区/开源项目。

## 目录

- [官方资源](#官方资源)
- [快速上手](#快速上手)
- [GEMINI.md](#geminimd)
- [配置](#配置)
- [Extensions](#extensions)
- [Skills](#skills)
- [MCP 服务器](#mcp-服务器)
- [Hooks](#hooks)
- [Agents](#agents)
- [IDE 集成](#ide-集成)
- [相关 Awesome 清单](#相关-awesome-清单)
- [参与贡献](#参与贡献)

---

## 官方资源

- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — Gemini CLI 本体。TypeScript 编写，Apache-2.0，公开开发。 `(Official)`
- [Gemini CLI 文档](https://geminicli.com/docs/) — 安装、功能与参考的入口。 `(Official)`
- [Release notes](https://geminicli.com/docs/changelogs) — 各版本更新说明。CLI 发版频繁，这是每周最值得看的一页。 `(Official)`
- [CLI 速查](https://geminicli.com/docs/cli/cli-reference) — 常用命令与选项。 `(Official)`
- [沙箱](https://geminicli.com/docs/cli/sandbox) — 用 Docker、Podman、macOS Seatbelt、gVisor 或 LXC 隔离工具执行。 `(Official)`
- [Policy engine](https://geminicli.com/docs/reference/policy-engine) — 细粒度控制 CLI 允许执行什么。 `(Official)`
- [配额与定价](https://geminicli.com/docs/resources/quota-and-pricing) — 用量限制和计费。 `(Official)`

## 快速上手

- [Quickstart](https://geminicli.com/docs/get-started) — 用 npm 安装、用 Google 账号登录、跑第一条提示。 `(Official)`
- [安装](https://geminicli.com/docs/get-started/installation) — 安装 Gemini CLI、启动它，以及找到发布构建。 `(Official)`
- [认证](https://geminicli.com/docs/get-started/authentication) — 个人账号与企业账号的登录设置。 `(Official)`
- [google-gemini/gemini-cli Releases](https://github.com/google-gemini/gemini-cli/releases) — GitHub 上的发布文件和逐版本说明。 `(Official)`
- [Headless 模式](https://geminicli.com/docs/cli/headless) — 在脚本里运行 CLI，输出文本或 JSON，不进入交互界面。 `(Official)`
- [自动化任务](https://geminicli.com/docs/cli/tutorials/automation) — Headless 参考文档指向的脚本示例。 `(Official)`
- [google-gemini/gemini-cli Discussions](https://github.com/google-gemini/gemini-cli/discussions) — CLI 仓库的 GitHub Discussions。 `(Official)`
- [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) — Google 的终端客户端，用来运行 Antigravity 编码 agent、shell 命令和后台 subagent；Gemini CLI 文档把 2026-06-18 起的非付费和 Google One 用户指到这里。 `(Official)`

## GEMINI.md

> `GEMINI.md` 是 Gemini CLI 动手前加载的上下文文件。它从 `~/.gemini/GEMINI.md` 经上级目录叠到项目。文件名可用 `context.fileName` 配置。

- [GEMINI.md](https://geminicli.com/docs/cli/gemini-md) — CLI 如何发现上下文文件，以及 `@path` 如何把其他文件引进来。 `(Official)`
- [管理上下文与记忆](https://geminicli.com/docs/cli/tutorials/memory-management) — 持久指令和记住的事实的教程。 `(Official)`
- [Memory Import Processor](https://geminicli.com/docs/reference/memport) — 被导入的文件如何被处理成模型看到的上下文。 `(Official)`

## 配置

- [Settings](https://geminicli.com/docs/cli/settings) — `~/.gemini/settings.json`、`.gemini/settings.json`，以及 `/settings` 命令。 `(Official)`
- [配置参考](https://geminicli.com/docs/reference/configuration) — 设置文件、环境变量和命令行参数的参考。 `(Official)`
- [模型选择](https://geminicli.com/docs/cli/model) — 用 `/model` 命令选择模型。 `(Official)`
- [Enterprise](https://geminicli.com/docs/cli/enterprise) — 用系统级设置强制工具白名单、MCP 服务器、沙箱、遥测和认证。 `(Official)`
- [Trusted folders](https://geminicli.com/docs/cli/trusted-folders) — 开启后，CLI 会先请你信任一个目录，再加载该项目的设置、命令、hooks、skills 和 MCP 服务器。 `(Official)`

## Extensions

> Extensions 把提示词、MCP 服务器、自定义命令、主题、hooks、sub-agent 和 skills 打成可安装、可分享的包。

- [Extensions](https://geminicli.com/docs/extensions/) — 从 GitHub URL 或本地路径安装、列出和更新扩展。 `(Official)`
- [编写 Extensions](https://geminicli.com/docs/extensions/writing-extensions) — 创建扩展，并在 MCP 服务器、命令、上下文文件、hooks、skills 和 sub-agent 之间做选择。 `(Official)`
- [Extension 参考](https://geminicli.com/docs/extensions/reference/) — `gemini extensions` 命令和 `gemini-extension.json` 清单。 `(Official)`
- [Extension 目录](https://geminicli.com/extensions/browse/) — 扩展文档指向的安装目录。 `(Official)`

## Skills

> Skills 是按需加载的专长。上下文文件一直留在提示里；skill 在描述匹配当前任务时才加载。

- [Agent Skills](https://geminicli.com/docs/cli/skills) — CLI 如何从内置、扩展、`~/.gemini/skills/` 和项目里发现 skills。 `(Official)`
- [创建 Agent Skills](https://geminicli.com/docs/cli/creating-skills) — 在 `.gemini/skills/` 下搭一个带 `SKILL.md` 的 skill。 `(Official)`
- [Agent Skills 入门](https://geminicli.com/docs/cli/tutorials/skills-getting-started) — 写一个 skill 并用 `/skills list` 检查它的教程。 `(Official)`
- [Agent Skills 规范](https://agentskills.io) — Gemini CLI 的 skills 文档写明自己遵循的开放格式。

## MCP 服务器

> Gemini CLI 说 Model Context Protocol，多数 MCP 服务器不需要 Gemini 专属适配。

- [Gemini CLI 中的 MCP](https://geminicli.com/docs/tools/mcp-server) — 在 `settings.json` 里注册服务器，或用 `gemini mcp`。 `(Official)`
- [接入一个 MCP 服务器](https://geminicli.com/docs/cli/tutorials/mcp-setup) — 把一台服务器接进来的步骤。 `(Official)`
- [Model Context Protocol](https://modelcontextprotocol.io) — 协议规范与 SDK。
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — 参考服务器实现。

## Hooks

- [Hooks](https://geminicli.com/docs/hooks/) — 在 `SessionStart`、`BeforeTool` 这类生命周期事件上跑命令。 `(Official)`
- [编写 Hooks](https://geminicli.com/docs/hooks/writing-hooks) — Hooks 总览指向的第一个 hook 教程。 `(Official)`
- [Hooks 参考](https://geminicli.com/docs/hooks/reference) — hook 输入输出的 schema、matcher 和退出码。 `(Official)`

## Agents

> Plan mode 是只读的计划模式，不是 subagent。放在这里，是因为它是另一份把「先计划」和「再写入」分开的官方文档。

- [Subagents](https://geminicli.com/docs/core/subagents) — 内置 agent（例如 codebase investigator）、自定义 agent，以及可选的浏览器 agent。 `(Official)`
- [远程 Subagents](https://geminicli.com/docs/core/remote-agents) — 用 `.gemini/agents/` 或 `~/.gemini/agents/` 里的 markdown 卡片调用远程 agent。 `(Official)`
- [Plan mode](https://geminicli.com/docs/cli/plan-mode) — 只读审批模式，用来在动手实现之前调查改动并确认一份计划文件。 `(Official)`

## IDE 集成

- [IDE 集成](https://geminicli.com/docs/ide-integration/) — 伴侣扩展提供打开的文件、光标、选区和编辑器内 diff；JetBrains 和 Zed 走 ACP。 `(Official)`
- [Gemini CLI Companion — VS Code 插件市场](https://marketplace.visualstudio.com/items?itemName=google.gemini-cli-vscode-ide-companion) — Visual Studio Code 的伴侣扩展。 `(Official)`
- [Gemini CLI Companion — Open VSX](https://open-vsx.org/extension/google/gemini-cli-vscode-ide-companion) — 同一扩展，发布给 VS Code 分支编辑器。 `(Official)`
- [ACP 模式](https://geminicli.com/docs/cli/acp-mode) — Gemini CLI 的 Agent Client Protocol 模式，IDE 指南里 JetBrains 和 Zed 用的就是它。 `(Official)`

## 相关 Awesome 清单

> 如实列出，包括和本清单竞争的那几个。它们覆盖的切面不同，值得交叉查阅。推送日期来自 2026-12-13 的 GitHub API。

- [Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) — Gemini CLI 工具、扩展和资源的宽清单。最近推送 2026-12-12。
- [Piebald-AI/awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions) — 只收 Gemini CLI 扩展。最近推送 2026-12-12。
- [dtunai/awesome-gemini-cli](https://github.com/dtunai/awesome-gemini-cli) — 更早的资源清单。最后推送 2025-06-26。

## 参与贡献

欢迎 PR，先读 [CONTRIBUTING.md](CONTRIBUTING.md)——收录标准比「这是个和 Gemini 有关的链接」要严。

每周变更记录在 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[CC0-1.0](LICENSE)，公共领域。
