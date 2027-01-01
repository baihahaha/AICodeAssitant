# 7. Subagents and parallel work

## The logic

A subagent has its own context and returns only its conclusion. Use one for a reason:

- **Isolation:** reading 60 files should not fill your main context.
- **Independence:** a reviewer that has not seen the author's reasoning finds more.
- **Cost:** simple work can run on a cheaper model.
- **Speed:** only when the parts really are independent.

If the parts share a design decision, make it first and then split the work. Parallel agents that each guess at an interface cost more than they save.

With a self-hosted model there is one more limit: subagents share your GPU. Five of them on one card can be slower than one after another. Measure before you assume.

## What Qwen Code offers

| Feature | Use it for |
|---|---|
| `Explore`, `general-purpose` | Built in. Qwen Code picks one, or you name it. They run in the background by default |
| `/fork <task>` | A background agent that already knows this conversation |
| `qwen --worktree=name` | A separate session in its own Git worktree |
| `/arena` | The same task on several models, side by side |
| `/review` | A ready-made review of your changes |
| Agents `claude-code` and `codex` | Hand a task to one of those tools, if you have it installed |
| Agent teams and workflows | Experimental or opt-in. Skip them for now |

`/arena` is unusual and useful: it lets you choose a model by its work on *your* code. It multiplies the cost by the number of models. The interactive features in this table follow the docs and were not tested.

**Tested:** `qwen --worktree=wt1` creates `.qwen/worktrees/wt1` on the branch `worktree-wt1` and leaves your files alone. The folder is *inside* the repository, unlike with Kimi Code, so add `.qwen/worktrees/` to `.gitignore`. The repository needs at least one commit.

## Cheaper models for subagents

The built-in Explore agent can use your fast model:

```json
{ "agents": { "builtin": { "exploreModel": "fast" } } }
```

In your own agents, add `model: fast` or a model ID from your `modelProviders`. Keep the main model for design, debugging and review.

## Custom agents

An agent file is a system prompt with a tool list. Save as `.qwen/agents/reviewer.md`:

```markdown
---
name: reviewer
description: Independent reviewer for OpsPilot changes. Reports only defects that could cause harm. Use after a change is complete and before it is committed.
tools: [read_file, grep_search, glob]
---

You review changes to an agent that can act on production clusters. You did not write this code.

Check, in this order:
1. Can any write reach the cluster without a stored human approval?
2. Can one approval cause two executions, including after a crash?
3. Can cluster text reach the model without redaction?
4. Is every tool call answered, and is `reasoning_content` kept?
5. Does RBAC allow more than the code needs?

For each finding give the file and line, a concrete failure sequence, and the smallest fix.
If you find nothing, say so. Do not pad the report with style comments.
Your final message must be complete on its own, because the caller sees nothing else.
```

**Tested:** this agent really has only those three tools. Calls to the shell or to `write_file` fail with "not found". It also receives your `AGENTS.md`, so you do not need Kimi's `${base_prompt}` line, which would stay in the prompt as plain text.

Check the tools line of every agent you copy from elsewhere:

| You write | The agent gets |
|---|---|
| `[read_file, grep_search, glob]` | All three |
| `Read, Grep, Glob` | Only `grep_search` and `glob` |
| `[Bash, Edit, Write, Read]` | Only `edit` |

There is no error or warning, so a reviewer copied from Claude Code cannot open a file, and will still write you a review.

Use it by asking:

```text
Use the reviewer agent on opspilot/store.py and opspilot/agent.py.
```

There is no `--agent` option to start a whole session as this agent, as Kimi Code and Claude Code have. Chapter 8 shows the way around it.

## A second opinion from another model

A model often misses its own mistakes. Because the model is just a setting here, a reviewer from another family costs one line: `model: <id>` in the agent file, with that model added to `modelProviders`. Check first that this provider may also see the code.

## Practice

1. Create the reviewer. Ask Qwen Code to plant one subtle bug from the list in a scratch file, then have the reviewer find it in a new session.
2. Compare with asking the main agent to "review your own work" in the session that wrote the bug.
3. Run the reviewer again with your fast model. Does it still find the bug? That tells you where you can save money.
4. Start two worktree sessions in two terminals: `qwen --worktree=redact-more` to add patterns to the redaction module, and `qwen --worktree=runbooks` to add runbook files. Merge both yourself.
5. Now consider splitting `store.py` and `agent.py` between two agents. Write down the interface they would need to agree on first.

**Done when** the reviewer finds a planted bug, and you can say why step 5 should not be parallel yet.
