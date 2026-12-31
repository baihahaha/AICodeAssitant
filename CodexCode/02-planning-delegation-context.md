# 2. Planning, delegation and context

## The logic

The main decision for each task is how much to hand over. Codex gives you four levels:

| Use | When | You review |
|---|---|---|
| A normal prompt | The change is small and clear | The diff |
| `/plan` | The design is the risky part | The plan, then the diff |
| `/goal` | "Done" can be checked by a command | The evidence at the end |
| A cloud task (chapter 6) | It needs only the repo, and you want your laptop back | A finished branch |

The further down you go, the more the task description matters, because you correct less on the way.

## Plan mode

Turn it on with `/plan`, or `/plan <task>`. Codex explores, asks questions and proposes a plan. You can then implement it in the same context or in a fresh one. Choose the fresh one after a long exploration: the plan carries the decisions, and the dead ends stay behind.

**Plan mode is an instruction, not a lock.** The model is told not to change files. The sandbox does not change. If you want a guarantee, choose read-only in `/permissions` while you plan. Kimi has a similar gap: there, plan mode limits the edit tools but not the shell.

Ask for decisions in the plan, not a list of files:

```text
/plan Design a module that redacts secrets from log text before it reaches an LLM.
Cover: which patterns, what we will miss, and how false positives affect debugging.
Give two approaches and recommend one. No code yet.
```

## Goals

A good goal has a finish line, a command that proves it, limits and a stop condition:

```text
/goal Every test in tests/test_redact.py passes and `uv run ruff check .` is clean.
Do not edit the tests. Do not add dependencies.
Stop and report if the same test still fails after 5 attempts.
```

"Do not edit the tests" matters. Without it, changing the test is a valid way to reach the goal.

| Command | Effect |
|---|---|
| `/goal` | Show the current goal |
| `/goal edit` | Change it |
| `/goal pause`, `/goal resume` | Stop and continue |
| `/goal clear` | Remove it |

A goal keeps the same sandbox and approval settings, so it stops when it needs your approval. In Kimi the usual answer is `/yolo`. **In Codex, fix the sandbox instead:** let the profile in chapter 3 allow what the task needs, so there is nothing to ask. `--yolo` would remove the protection just when nobody is watching.

## Context

Codex compacts automatically when the context is nearly full. Do it yourself at better moments:

- `/new` between unrelated tasks.
- `/compact` after a phase ends and before the next begins.
- `/fork` to try another approach. The original chat stays as it was.
- `/side` for a question whose answer the main task does not need.

`Esc` twice goes back to an earlier message. It edits the conversation, so check `/diff` and use Git to restore code.

## Practice

Build `opspilot/redact.py`, which the final project uses on every pod log.

1. Use the `/plan` prompt above. Reject the first plan once with a specific objection, and see how the second one changes.
2. Accept it with a clear context, but ask for **tests only**. Read them. Add one case yourself that you expect to be hard, such as `{"api_key": "abc"}` or a multi-line private key.
3. Commit the tests yourself. Then run the goal above, without `--yolo`. Note every approval it asks for; you will use the list in chapter 3.
4. Check `/diff`. Did it meet the goal honestly, or special-case your tests?

**Done when** the tests pass, the test file is unchanged since your commit, and you can name one kind of secret the module still misses.
