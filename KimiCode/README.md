# Kimi Code for engineers who already use Claude Code and IBM Bob

You already know how coding agents work, so this course covers what is different in Kimi Code, how to use it well, and how to ship a real agentic product with it.

Seven short chapters each explain one idea and end with a practice. Every practice builds a piece of the same repository, `opspilot`. The final project turns that repository into a product running on OpenShift.

| Chapter | The idea | What you build |
|---|---|---|
| [1. Setup and mental model](01-setup-and-mental-model.md) | Which pieces map to what you know | A working install and an empty repo |
| [2. Plan, goal and context](02-plan-goal-context.md) | Choose how much to delegate | The log redaction module |
| [3. Permissions and safety](03-permissions-and-safety.md) | Rules are not a security boundary | A guard hook and a read-only cluster login |
| [4. AGENTS.md and skills](04-agents-md-and-skills.md) | Facts always loaded, procedures on demand | Project rules and an `add-tool` skill |
| [5. MCP](05-mcp.md) | Give the agent live knowledge | A runbook server |
| [6. Subagents and parallel work](06-subagents-and-parallel-work.md) | Spend context and models on purpose | A reviewer agent |
| [7. Headless and CI](07-headless-and-ci.md) | Kimi as a command in a pipeline | A review gate script |
| [8. Final project](08-final-project-opspilot.md) | Ship an agentic product on OpenShift | OpsPilot, deployed |
| [9. Reference code](09-reference-code.md) | Something to compare against | — |

Do the chapters in order. If time is short, do 1, 3 and 4, then the final project.

## Concept map

| You know | Claude Code | IBM Bob | Kimi Code |
|---|---|---|---|
| Project instructions | `CLAUDE.md` | `.bob/rules/` | `AGENTS.md` or `.kimi-code/AGENTS.md` |
| Skills | `.claude/skills/` | `.bob/skills/` | `.kimi-code/skills/` or `.agents/skills/` |
| Custom agents | `.claude/agents/` | Custom modes, `.bob/custom_modes.yaml` | `.kimi-code/agents/` or `.agents/agents/` |
| Plan before acting | Plan mode | Plan mode | Plan mode, `Shift+Tab` |
| Project MCP | `.mcp.json` | `.bob/mcp.json` | `.kimi-code/mcp.json` |
| Hooks and permissions | `settings.json`, user or project | Not covered here | `~/.kimi-code/config.toml`; hooks are user level only |
| Headless | `claude -p` | Bob Shell non-interactive session | `kimi -p` |
| Run until done | — | — | `/goal` |

## What was checked

Written on 30 December 2026 for Kimi Code CLI **2.11.1**. Kimi Code changes weekly, so run `kimi --version` and check the [changelog](https://moonshotai.github.io/kimi-code/en/release-notes/changelog) if something behaves differently.

- **Tested on the real CLI, with a scripted stand-in for the model:** flags, permission rules, the guard hook, skill and agent discovery, MCP trust, and headless output. Text marked **Tested** comes from those runs and sometimes contradicts the official docs.
- **Tested for the final project:** the unit tests, the container under a random UID with a read-only filesystem, and the full approval flow against a real Kubernetes API server.
- **Not tested:** answers from a live Kimi model, the interactive screens, and anything specific to OpenShift (Route, SCC, builds). No account or OpenShift cluster was used.

Search results still surface the old Python tool, `kimi-cli`. It is archived. Everything here is about its replacement, [`kimi-code`](https://github.com/MoonshotAI/kimi-code).
