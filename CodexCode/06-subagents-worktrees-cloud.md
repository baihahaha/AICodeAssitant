# 6. Subagents, worktrees and cloud

## The logic

A subagent has its own context and returns only its conclusion. A worktree is a second checkout of the same repo. A cloud task runs on another computer. They solve different problems:

| You need | Use |
|---|---|
| Your main context kept clean, or a second opinion | A subagent |
| Two changes to the same repo at once | A worktree |
| Work that continues while your laptop is closed | A cloud task |

If the parts share a design decision, make it first and then split the work. Parallel agents that each guess at an interface cost more than they save.

## Subagents

Codex has three built in: `explorer` for reading, `worker` for changes, and `default`. **Codex starts them only when you ask,** or when `AGENTS.md` or a skill asks. In Claude Code and Kimi, the agent also decides this itself.

```text
Use two explorer subagents: one maps how state is saved, one maps how tools are called.
Wait for both, then summarize where they touch.
```

Use `/agents` to see and open them. Limit their number, and give them a cheaper model, in `~/.codex/config.toml`:

```toml
[agents]
max_concurrent_threads_per_session = 3
default_subagent_model = "gpt-6-luna"
```

## Custom agents

An agent file is TOML with instructions. Save as `.codex/agents/reviewer.toml`:

```toml
name = "reviewer"
description = "Independent reviewer for OpsPilot changes. Reports only defects that could cause harm."
developer_instructions = """
You review changes to an agent that can act on production clusters. You did not write this code.
Do not change any file.

Apply every check under "Code Review Rules" in AGENTS.md, in order.
For each finding give the file and line, a concrete failure sequence, and the smallest fix.
If you find nothing, say so. Do not pad the report with style comments.
Your final message must be complete on its own, because the caller sees nothing else.
"""
```

The checks stay in `AGENTS.md`, because custom agents receive it automatically. In Kimi you need the `${base_prompt}` line for that.

**Tested: a custom agent is not a safe reviewer by itself.** We added `sandbox_mode = "read-only"` to this file and started the agent from a `workspace-write` session. The setting was ignored without a warning, and the reviewer wrote a file. The agent gets the permissions of the session that starts it. Kimi can give a reviewer only `Read`, `Grep` and `Glob`; Codex has no direct equivalent, because it reads files through the shell.

When "cannot change anything" matters, limit the whole session:

| Use | When |
|---|---|
| `Use the reviewer agent on opspilot/store.py` | A quick check while you work |
| `/review` | A review of your branch or uncommitted changes, in the same session |
| `codex exec -s read-only "…"` | A review that cannot write. Chapter 7 builds on this |

## Worktrees

`codex --worktree` starts a session in a new checkout, and `/worktree` does it from inside one. Codex keeps these under `~/.codex/worktrees/`.

**Tested:** `codex exec --worktree` left the original checkout untouched. The new one is not on a branch, so create a branch there before you commit. Files that Git ignores, such as `.venv`, may be missing.

Worktrees separate files, not everything else. Two sessions that use the same local Postgres will still break each other's tests.

## Local or cloud

This is the choice that matters most for safety. The question is what each place can reach:

| | CLI and IDE extension | Codex Cloud |
|---|---|---|
| Runs on | Your machine | A separate workspace at OpenAI for each task |
| Code it sees | Your files, including uncommitted ones | Repositories you connect from GitHub or GitLab. Not your uncommitted work |
| Secrets it can reach | Anything your user can read, unless the profile denies it | Only what you put in the environment |
| Network | Blocked until you allow it | Set per environment |
| Your cluster or VPN | Yes, if you allow it | No, unless you connect it |
| Sign-in | ChatGPT or API key | ChatGPT only |

The CLI and the IDE extension are the same engine with the same config, login and sandbox. Use the extension when the selected code is the context, and the CLI for longer tasks, scripts and anything with a terminal.

A simple way to choose:

- **It needs your cluster, local database or uncommitted work:** local.
- **It needs only the repo and public packages, and tests can prove it:** cloud.
- **The code may not leave your company's machines:** neither changes that. Both send code to the model. In the cloud, the whole repo is also copied to OpenAI's workspace.

### Secrets in the cloud

A cloud environment has two kinds of value:

| Kind | What the agent can see |
|---|---|
| Environment variable | The real value. Any program there can read it |
| Network secret | A placeholder. A proxy puts in the real value, only for HTTPS requests to the domains you listed |

Use network secrets for tokens. Never give a cloud environment a cluster login that can write. For OpsPilot, the cloud needs no secret at all: the tests use a scripted model and a throwaway Postgres.

There are two generations of the product. The older one is now called **Codex Cloud (Legacy)**. It still serves GitHub code review and the Linear integration, and OpenAI plans to retire it. Its rules differ: secrets exist only during setup and are removed before the agent starts. If an article says "cloud secrets are never visible to the agent", it describes this one.

Start a task from the web, the desktop app, or the CLI with `codex --cloud`. Read the docs on [cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments) first. Nothing in this cloud section was tested, because it needs an account.

## Practice

1. Create the reviewer. Ask Codex to plant one subtle bug from the review rules in a scratch file, then have the reviewer find it in a new session.
2. Compare with asking the main agent to "review your own work" in the session that wrote the bug.
3. Start two worktree sessions in two terminals: one to add patterns to the redaction module, one to add runbook files. Merge both yourself.
4. If your plan includes Codex Cloud and the repo may be on GitHub, give the redaction task to the cloud as well. Set up the environment with **no secrets** and only package domains. Compare the branch with your local one.
5. Now consider splitting `store.py` and `agent.py` between two agents. Write down the interface they would need to agree on first.

**Done when** the reviewer finds a planted bug, you can say why step 5 should not be parallel yet, and you can name which phases of the final project must stay local. (Hint: which ones need the cluster?)
