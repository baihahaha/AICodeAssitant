# OpenAI Codex for engineers who already use Claude Code, IBM Bob and Kimi Code

You already know how coding agents work, so this course covers what is different in Codex, how to use it well, and how to ship a real agentic product with it.

Seven short chapters each explain one idea and end with a practice. Every practice builds a piece of the same repository, `opspilot`. The final project turns that repository into a product running on OpenShift. It is the same product as in the [Kimi Code course](../KimiCode/README.md), so you can compare the tools fairly.

| Chapter | The idea | What you build |
|---|---|---|
| [1. Setup and mental model](01-setup-and-mental-model.md) | Which pieces map to what you know, and which account pays | A working install and an empty repo |
| [2. Planning, delegation and context](02-planning-delegation-context.md) | Choose how much to delegate | The log redaction module |
| [3. Sandbox, approvals and safety](03-sandbox-approvals-safety.md) | The operating system enforces the limits, not the prompt | A permission profile, a guard hook and a read-only cluster login |
| [4. AGENTS.md and skills](04-agents-md-and-skills.md) | Facts always loaded, procedures on demand | Project rules and an `add-tool` skill |
| [5. MCP](05-mcp.md) | Give the agent live knowledge | A runbook server |
| [6. Subagents, worktrees and cloud](06-subagents-worktrees-cloud.md) | Choose where each piece of work runs | A reviewer agent |
| [7. Headless and CI](07-headless-and-ci.md) | Codex as a command in a pipeline | A review gate script |
| [8. Final project](08-final-project-opspilot.md) | Ship an agentic product on OpenShift | OpsPilot, deployed |
| [9. Reference code](09-reference-code.md) | Something to compare against | — |

Chapter 6 adds "worktrees and cloud" to its title because in Codex the main question is not only who does the work, but on which machine, with which code and secrets.

Do the chapters in order. If time is short, do 1, 3 and 4, then the final project.

## Concept map

| You know | Claude Code | IBM Bob | Kimi Code | Codex |
|---|---|---|---|---|
| Project instructions | `CLAUDE.md` | `.bob/rules/`, also `AGENTS.md` | `AGENTS.md` or `.kimi-code/AGENTS.md` | `AGENTS.md`, one per folder |
| Skills | `.claude/skills/` | `.bob/skills/` | `.kimi-code/skills/` or `.agents/skills/` | `.agents/skills/` |
| Custom agents | `.claude/agents/*.md` | Custom modes, `.bob/custom_modes.yaml` | `.kimi-code/agents/*.md` | `.codex/agents/*.toml` |
| Plan before acting | Plan mode | Plan mode | Plan mode, `Shift+Tab` | `/plan` |
| Project MCP | `.mcp.json` | `.bob/mcp.json` | `.kimi-code/mcp.json` | `.codex/config.toml` |
| Permissions | `settings.json` rules | [Auto-approve settings](https://bob.ibm.com/docs/ide/features/auto-approving-actions) | Rules in `~/.kimi-code/config.toml` | OS sandbox, approval policy and `.rules` files |
| Hooks | `settings.json`, user or project | Not covered here | User level only | `hooks.json` or `config.toml`, user or project |
| Headless | `claude -p` | Bob Shell non-interactive session | `kimi -p` | `codex exec` |
| Run until done | — | — | `/goal` | `/goal` |
| Hosted runs | Not covered here | Not covered here | Not covered here | Codex Cloud |

## What was checked

Written on 31 December 2026 for Codex CLI **0.180.0**, on macOS. Codex changes weekly, so run `codex --version` and check the [changelog](https://learn.chatgpt.com/docs/changelog) if something behaves differently.

- **Tested on the real CLI, with a scripted stand-in for the model:** the sandbox, rules, permission profile, guard hook, project trust, AGENTS.md and skill loading, MCP, custom agents, and headless output. Text marked **Tested** comes from those runs and sometimes contradicts the official docs.
- **Tested for the final project:** the unit tests, the container under an arbitrary UID with a read-only filesystem, and the full approval flow against a real Kubernetes API server.
- **Not tested:** answers from a live OpenAI model, signing in with ChatGPT, the interactive screens (`/plan`, `/goal`, `/hooks`, `/import`, approval prompts), the IDE extension, Codex Cloud, the GitHub Action, the Linux and Windows sandboxes, and anything specific to OpenShift (Route, SCC, builds). Those parts follow the official docs.

The official docs moved to [learn.chatgpt.com/docs](https://learn.chatgpt.com/docs/codex/cli). Older articles describe options that are gone, such as `--full-auto`, the `untrusted` approval policy and `wire_api = "chat"`.
