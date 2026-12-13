# Changelog

Weekly updates to this list. Newest first.

Format: additions grouped by section, then removals/fixes, then one line on what was learned that week.

---

## 2026-W50 (2026-12-13)

### Added

Initial list. 48 entries across 11 sections. Every README URL returned HTTP 200 on 2026-12-13 when requested with the link checker's user agent. No community tool was added.

- **Official** — `google-gemini/gemini-cli`, docs home, release notes, CLI cheatsheet, sandboxing, policy engine, quotas and pricing.
- **Getting Started** — quickstart, installation, authentication, GitHub releases, headless mode, the headless automation tutorial, GitHub discussions, and Antigravity CLI.
- **GEMINI.md** — context-file hierarchy, the memory tutorial, and the memory import processor.
- **Configuration** — `settings.json`, the configuration reference, `/model`, enterprise controls, trusted folders.
- **Extensions** — overview, authoring guide, manifest reference, extension gallery.
- **Skills** — skills overview, authoring guide, tutorial, and the Agent Skills spec.
- **MCP** — Gemini CLI MCP docs, setup tutorial, protocol site, reference servers.
- **Hooks** — overview, writing guide, reference.
- **Agents** — subagents, remote subagents, and plan mode.
- **IDE** — IDE integration, VS Code Marketplace companion, Open VSX companion, ACP mode.
- **Related lists** — `Piebald-AI/awesome-gemini-cli`, `Piebald-AI/awesome-gemini-cli-extensions`, `dtunai/awesome-gemini-cli`.

### Notes

- Seeded entries were verified for liveness against the pages that describe them. They were not road-tested as a user workflow. The "someone used it" bar in [CONTRIBUTING.md](CONTRIBUTING.md) applies from the next update onward.
- `https://geminicli.com/docs/cli/model` failed one fetch and returned 200 on the immediate retry. It is included.
- Plan mode is a read-only planning mode, not a subagent. It is the third entry that makes an Agents section legal under the three-entry rule.
- Gemini CLI's docs say unpaid and Google One users were moved to Antigravity CLI on 2026-06-18, and that Gemini CLI is not optimized for Gemini 4 Neon. The Antigravity CLI product page is listed for that reason. This is not an Antigravity awesome list.
- Competitor star counts and push dates in [OPERATIONS.md](OPERATIONS.md) came from the GitHub API on 2026-12-13. Those three repos had no `README.zh-CN.md`, `README_zh.md`, or `README-zh.md`.
