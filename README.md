# Awesome Gemini [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](README.zh-CN.md)

> A curated list of tools, extensions, skills, MCP servers, and GEMINI.md patterns for Gemini CLI.

[Gemini CLI](https://github.com/google-gemini/gemini-cli) is Google's open-source terminal agent. This list is the community ecosystem around that CLI, plus the official docs worth bookmarking. It is not a catalog of the Gemini API.

Gemini CLI's docs say unpaid and Google One users were moved to [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) on 2026-06-18, and that Gemini CLI has not been optimized for Gemini 4 Neon. Those limits stay in this list. They are not smoothed over.

**What makes this list different:** it is updated every week, and entries are kept alive. Dead links get removed, not archived. If a section stops being useful, it gets deleted. See [OPERATIONS.md](OPERATIONS.md) for the maintenance contract.

**Legend:** `(Official)` by Google · `(Chinese)` Chinese-language resource · `(Paid)` paid or freemium · everything else is community/open source.

## Contents

- [Official Resources](#official-resources)
- [Getting Started](#getting-started)
- [GEMINI.md](#geminimd)
- [Configuration](#configuration)
- [Extensions](#extensions)
- [Skills](#skills)
- [MCP Servers](#mcp-servers)
- [Hooks](#hooks)
- [Agents](#agents)
- [IDE Integration](#ide-integration)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

---

## Official Resources

- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — The Gemini CLI itself. TypeScript, Apache-2.0, developed in the open. `(Official)`
- [Gemini CLI Documentation](https://geminicli.com/docs/) — Entry point for install, features, and reference. `(Official)`
- [Release notes](https://geminicli.com/docs/changelogs) — Notes for every release. The CLI ships often; this is the page to check weekly. `(Official)`
- [CLI cheatsheet](https://geminicli.com/docs/cli/cli-reference) — Common commands and options. `(Official)`
- [Sandboxing](https://geminicli.com/docs/cli/sandbox) — Isolate tool execution with Docker, Podman, macOS Seatbelt, gVisor, or LXC. `(Official)`
- [Policy engine](https://geminicli.com/docs/reference/policy-engine) — Fine-grained control over what the CLI is allowed to execute. `(Official)`
- [Quotas and pricing](https://geminicli.com/docs/resources/quota-and-pricing) — Usage limits and billing. `(Official)`

## Getting Started

- [Quickstart](https://geminicli.com/docs/get-started) — Install with npm, sign in with Google, and run a first prompt. `(Official)`
- [Installation](https://geminicli.com/docs/get-started/installation) — Install Gemini CLI, run it, and find release builds. `(Official)`
- [Authentication](https://geminicli.com/docs/get-started/authentication) — Sign-in setup for personal and enterprise accounts. `(Official)`
- [google-gemini/gemini-cli — Releases](https://github.com/google-gemini/gemini-cli/releases) — Release assets and per-release notes on GitHub. `(Official)`
- [Headless mode](https://geminicli.com/docs/cli/headless) — Run the CLI from scripts with text or JSON output and no interactive UI. `(Official)`
- [Automate tasks](https://geminicli.com/docs/cli/tutorials/automation) — Scripting examples for headless mode, linked from the headless reference. `(Official)`
- [google-gemini/gemini-cli — Discussions](https://github.com/google-gemini/gemini-cli/discussions) — GitHub discussions for the CLI repository. `(Official)`
- [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) — Google's terminal client for running Antigravity coding agents, shell commands, and background subagents, which Gemini CLI's docs name as the replacement for unpaid and Google One users on 2026-06-18. `(Official)`

## GEMINI.md

> `GEMINI.md` is the context file Gemini CLI loads before it works. It layers from `~/.gemini/GEMINI.md` through ancestor directories to the project. The filename is configurable with `context.fileName`.

- [GEMINI.md](https://geminicli.com/docs/cli/gemini-md) — How the CLI discovers context files and how `@path` imports pull other files in. `(Official)`
- [Manage context and memory](https://geminicli.com/docs/cli/tutorials/memory-management) — Tutorial for persistent instructions and remembered facts. `(Official)`
- [Memory Import Processor](https://geminicli.com/docs/reference/memport) — How imported files are processed into the context the model sees. `(Official)`

## Configuration

- [Settings](https://geminicli.com/docs/cli/settings) — `~/.gemini/settings.json`, `.gemini/settings.json`, and the `/settings` command. `(Official)`
- [Configuration reference](https://geminicli.com/docs/reference/configuration) — Reference for settings files, environment variables, and command-line arguments. `(Official)`
- [Model selection](https://geminicli.com/docs/cli/model) — Choose a model with the `/model` command. `(Official)`
- [Enterprise](https://geminicli.com/docs/cli/enterprise) — System-wide settings for enforcing tool allowlists, MCP servers, sandboxing, telemetry, and authentication. `(Official)`
- [Trusted folders](https://geminicli.com/docs/cli/trusted-folders) — When enabled, asks you to trust a folder before the CLI loads that project's settings, commands, hooks, skills, and MCP servers. `(Official)`

## Extensions

> Extensions package prompts, MCP servers, custom commands, themes, hooks, sub-agents, and skills so they can be installed and shared.

- [Extensions](https://geminicli.com/docs/extensions/) — Install, list, and update extensions from a GitHub URL or a local path. `(Official)`
- [Build extensions](https://geminicli.com/docs/extensions/writing-extensions) — Create an extension and choose among MCP servers, commands, context files, hooks, skills, and sub-agents. `(Official)`
- [Extension reference](https://geminicli.com/docs/extensions/reference/) — `gemini extensions` commands and the `gemini-extension.json` manifest. `(Official)`
- [Extension gallery](https://geminicli.com/extensions/browse/) — Catalog linked from the extensions docs for finding something to install. `(Official)`

## Skills

> Skills are on-demand expertise. Context files stay in the prompt; a skill is loaded when its description matches the task.

- [Agent Skills](https://geminicli.com/docs/cli/skills) — How Gemini CLI discovers skills from built-ins, extensions, `~/.gemini/skills/`, and the project. `(Official)`
- [Creating Agent Skills](https://geminicli.com/docs/cli/creating-skills) — Scaffold a skill whose `SKILL.md` lives under `.gemini/skills/`. `(Official)`
- [Get started with Agent Skills](https://geminicli.com/docs/cli/tutorials/skills-getting-started) — Tutorial that writes a skill and checks it with `/skills list`. `(Official)`
- [Agent Skills spec](https://agentskills.io) — Open format the Gemini CLI skills docs say they follow.

## MCP Servers

> Gemini CLI speaks the Model Context Protocol, so most MCP servers need no Gemini-specific glue.

- [MCP servers with Gemini CLI](https://geminicli.com/docs/tools/mcp-server) — Register servers in `settings.json` or with `gemini mcp`. `(Official)`
- [Set up an MCP server](https://geminicli.com/docs/cli/tutorials/mcp-setup) — Walkthrough for connecting a server. `(Official)`
- [Model Context Protocol](https://modelcontextprotocol.io) — Protocol spec and SDKs.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Reference server implementations.

## Hooks

- [Hooks](https://geminicli.com/docs/hooks/) — Run a command on lifecycle events such as `SessionStart` and `BeforeTool`. `(Official)`
- [Writing hooks](https://geminicli.com/docs/hooks/writing-hooks) — Tutorial for a first hook, linked from the hooks overview. `(Official)`
- [Hooks reference](https://geminicli.com/docs/hooks/reference) — Schemas, matchers, and exit codes for hook input and output. `(Official)`

## Agents

> Plan mode is a read-only planning mode, not a subagent. It is listed here because it is the other official way to split planning from writing.

- [Subagents](https://geminicli.com/docs/core/subagents) — Built-in agents such as the codebase investigator, plus custom agents and an optional browser agent. `(Official)`
- [Remote subagents](https://geminicli.com/docs/core/remote-agents) — Call a remote agent from markdown cards in `.gemini/agents/` or `~/.gemini/agents/`. `(Official)`
- [Plan mode](https://geminicli.com/docs/cli/plan-mode) — Read-only approval mode for researching a change and agreeing on a plan file before implementation starts. `(Official)`

## IDE Integration

- [IDE integration](https://geminicli.com/docs/ide-integration/) — Companion extension for open files, cursor, selection, and in-editor diffs, plus ACP for JetBrains and Zed. `(Official)`
- [Gemini CLI Companion — VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=google.gemini-cli-vscode-ide-companion) — Companion extension for Visual Studio Code. `(Official)`
- [Gemini CLI Companion — Open VSX](https://open-vsx.org/extension/google/gemini-cli-vscode-ide-companion) — Same companion, published for VS Code forks. `(Official)`
- [ACP mode](https://geminicli.com/docs/cli/acp-mode) — Gemini CLI's Agent Client Protocol mode, which the IDE guide uses for JetBrains and Zed. `(Official)`

## Related Awesome Lists

> Listed honestly, including the ones that compete with this one. Cross-check them — they cover different slices. Push dates are from the GitHub API on 2026-12-13.

- [Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) — Broad list of Gemini CLI tools, extensions, and resources. Pushed 2026-12-12.
- [Piebald-AI/awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions) — Gemini CLI extensions only. Pushed 2026-12-12.
- [dtunai/awesome-gemini-cli](https://github.com/dtunai/awesome-gemini-cli) — Earlier resource list. Last push 2025-06-26.

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first — the quality bar is stricter than "it's a link about Gemini."

Weekly changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## License

[CC0-1.0](LICENSE) — public domain.
