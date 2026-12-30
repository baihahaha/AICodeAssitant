# 6. Subagents and parallel work

## The logic

A subagent has its own context and returns only its conclusion. Use one for a reason:

- **Isolation:** reading 60 files should not fill your main context.
- **Independence:** a reviewer that has not seen the author's reasoning finds more.
- **Cost:** simple work can run on a cheaper model.
- **Speed:** only when the parts really are independent.

If the parts share a design decision, make it first and then split the work. Parallel agents that each guess at an interface cost more than they save.

## What Kimi offers

| Feature | Use it for |
|---|---|
| `explore`, `plan`, `coder` | Built in. Kimi picks one, or you name it |
| `/swarm <task>` | The same task over many items, such as 30 files |
| `kimi -w name` | A separate session in its own Git worktree |
| Tower (experimental) | Coordinated workers on branches, with reviews and merges |

Two cautions. Swarm has no concurrency limit by default, so set `KIMI_CODE_AGENT_SWARM_MAX_CONCURRENCY`. Tower workers always run in Never Ask mode and commit to Git themselves, so set up chapter 3 before you try it.

## Cheaper models for subagents

This keeps the main model for hard work and offers a lighter one for the rest:

```toml
[secondary_model]
follow_main = true
rule = "Use the light model for search and summaries. Use inherit for design, debugging and review."

[secondary_model.models]
"kimi-code/kimi-for-coding" = "Good for search, summaries and routine edits."
```

Names must match your configured models; `/model` lists them.

## Custom agents

An agent file is a system prompt with a tool list. Save as `.kimi-code/agents/reviewer.md`:

```markdown
---
name: reviewer
description: Independent reviewer for OpsPilot changes. Reports only defects that could cause harm.
whenToUse: After a change is complete and before it is committed
tools: [Read, Grep, Glob]
subagents: []
---

${base_prompt}

You review changes to an agent that can act on production clusters. You did not write this code.

Check, in this order:
1. Can any write reach the cluster without a stored human approval?
2. Can one approval cause two executions, including after a crash?
3. Can cluster text reach the model without redaction?
4. Is every tool call answered, and is the full assistant message kept?
5. Does RBAC allow more than the code needs?

For each finding give the file and line, a concrete failure sequence, and the smallest fix.
If you find nothing, say so. Do not pad the report with style comments.
Your final message must be complete on its own, because the caller sees nothing else.
```

Because it has no `Bash`, `Edit` or `Write`, it cannot change anything.

**Tested:** keep the `${base_prompt}` line. Without it, an agent started with `--agent` does **not** receive your `AGENTS.md`, although the documentation suggests it does.

Use it either way:

```text
Use the reviewer agent on opspilot/store.py and opspilot/agent.py.
```

```sh
kimi --agent reviewer
```

## Practice

1. Create the reviewer. Ask Kimi to plant one subtle bug from the list in a scratch file, then have the reviewer find it in a new session.
2. Compare with asking the main agent to "review your own work" in the session that wrote the bug.
3. Start two worktree sessions in two terminals: `kimi -w redact-more` to add patterns to the redaction module, and `kimi -w runbooks` to add runbook files. Merge both yourself.
4. Now consider splitting `store.py` and `agent.py` between two agents. Write down the interface they would need to agree on first.

**Done when** the reviewer finds a planted bug, and you can say why step 4 should not be parallel yet.
