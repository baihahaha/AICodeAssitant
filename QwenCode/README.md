# Qwen Code for engineers who already use Claude Code, IBM Bob and Kimi Code

You already know how coding agents work, so this course covers what is different in Qwen Code, how to use it well, and how to ship a real agentic product with it.

Eight short chapters each explain one idea and end with a practice. Every practice builds a piece of the same repository, `opspilot`. The final project turns that repository into a product running on OpenShift. It is the same product as in the [Kimi Code](../KimiCode/README.md) and [Codex](../CodexCode/README.md) courses, so you can compare the tools fairly.

| Chapter | The idea | What you build |
|---|---|---|
| [1. Setup and mental model](01-setup-and-mental-model.md) | A Gemini CLI fork that went its own way, and what you can bring with you | A working install and an empty repo |
| [2. Models, accounts and self-hosting](02-models-accounts-self-hosting.md) | You choose the model, the region and who sees your code | A script that checks whether an endpoint can drive an agent |
| [3. Planning, delegation and context](03-planning-delegation-context.md) | Choose how much to delegate | The log redaction module |
| [4. Permissions, sandbox and safety](04-permissions-sandbox-safety.md) | The defaults trust too much, so change them first | Safe user settings, a guard hook and a read-only cluster login |
| [5. Project instructions and skills](05-instructions-and-skills.md) | Facts always loaded, procedures on demand | Project rules and an `add-tool` skill |
| [6. MCP](06-mcp.md) | Give the agent live knowledge | A runbook server |
| [7. Subagents and parallel work](07-subagents-and-parallel-work.md) | Spend context and models on purpose | A reviewer agent |
| [8. Headless and CI](08-headless-and-ci.md) | Qwen Code as a command in a pipeline | A review gate script |
| [9. Final project](09-final-project-opspilot.md) | Ship an agentic product on OpenShift | OpsPilot, deployed |
| [10. Reference code](10-reference-code.md) | Something to compare against | — |

**Why one more chapter than the other courses?** With Kimi Code and Codex, picking an account is one step of the setup. Here it is a real decision: several kinds of account with different rules, six regions, and open-weight models you can run yourself. That got its own chapter 2, so later numbers move up by one. Chapter 8 in the other courses is chapter 9 here.

Do the chapters in order. If time is short, do 1, 2, 4 and 5, then the final project. Do not skip 4: the default settings are looser than you are used to.

## Concept map

| You know | Claude Code | IBM Bob | Kimi Code | Codex | Qwen Code |
|---|---|---|---|---|---|
| Project instructions | `CLAUDE.md` | `.bob/rules/`, also `AGENTS.md` | `AGENTS.md` or `.kimi-code/AGENTS.md` | `AGENTS.md`, one per folder | `AGENTS.md` and `QWEN.md`; `.qwen/rules/` for some paths only |
| Skills | `.claude/skills/` | `.bob/skills/` | `.kimi-code/skills/` or `.agents/skills/` | `.agents/skills/` | `.qwen/skills/` or `.agents/skills/` |
| Custom agents | `.claude/agents/*.md` | Custom modes, `.bob/custom_modes.yaml` | `.kimi-code/agents/*.md` | `.codex/agents/*.toml` | `.qwen/agents/*.md` |
| Plan before acting | Plan mode | Plan mode | Plan mode, `Shift+Tab` | `/plan` | `/plan` or `Shift+Tab` |
| Project MCP | `.mcp.json` | `.bob/mcp.json` | `.kimi-code/mcp.json` | `.codex/config.toml` | `.mcp.json` or `.qwen/settings.json` |
| Permissions | `settings.json` rules | [Auto-approve settings](https://bob.ibm.com/docs/ide/features/auto-approving-actions) | Rules in `~/.kimi-code/config.toml` | OS sandbox, approval policy and `.rules` files | `settings.json` rules, plus a model that approves calls in Auto mode |
| Hooks | `settings.json`, user or project | Not covered here | User level only | `hooks.json` or `config.toml`, user or project | `settings.json`, user or project |
| Headless | `claude -p` | Bob Shell non-interactive session | `kimi -p` | `codex exec` | `qwen -p` |
| Run until done | — | — | `/goal` | `/goal` | `/goal`, checked by a second model call |
| Own model server | Not covered here | Not covered here | Any OpenAI-compatible provider | Responses API only | Any OpenAI-compatible server, and Qwen's weights are open |

## What was checked

Written on 31 December 2026 for Qwen Code CLI **0.35.0**, on macOS. Qwen Code changes weekly, so run `qwen --version` and check the [releases](https://github.com/QwenLM/qwen-code/releases) if something behaves differently. A 1.0 Preview exists. Its configuration may still change, so this course uses the stable version.

- **Tested on the real CLI, with a scripted stand-in for the model:** approval modes, permission rules, the guard hook, folder trust, hostile repositories, the macOS sandbox, MCP approval, skill and agent loading, worktrees, and headless output. The Linux sandbox was tested in a container. Text marked **Tested** comes from those runs and sometimes contradicts the official docs.
- **Tested for the final project:** the unit tests, the container under an arbitrary UID with a read-only filesystem, and the full approval flow against a real Kubernetes API server.
- **Not tested:** answers from a live Qwen model, any login or subscription, a self-hosted model on a GPU, `/import-config` with a successful import, the GitHub workflow, the Linux Landlock backend, Windows, and anything specific to OpenShift (Route, SCC, builds). Those parts follow the official docs. Prices, plans and regions come from the provider's pages on the date above.

### Where the docs and the CLI differ

| The docs say or suggest | What 0.35.0 did |
|---|---|
| `Bash(...)` allow rules work everywhere | In headless runs they did not switch the shell on. `run_shell_command(...)` did |
| `--yolo` skips the approval of project hooks | They still did not run |
| Ordinary workspace edits are approved in Auto mode | Not in headless runs, unless you allow `write_file` |
| A missing login exits with 41 | It exited with 1 |

Three names are easy to confuse. **Qwen Code** is the open source CLI in this course. **Qoder** is Alibaba's separate commercial coding product. **Lingma**, its older IDE assistant, was renamed Qoder CN in May 2026. Advice for one does not apply to the others, although the 1.0 Preview says it will bring Qoder features into Qwen Code.
