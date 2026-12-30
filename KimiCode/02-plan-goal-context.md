# 2. Plan, goal and context

## The logic

The main decision for each task is how much to hand over. Kimi gives you three levels:

| Use | When | You review |
|---|---|---|
| A normal prompt | The change is small and clear | The diff |
| Plan mode | The design is the risky part | The plan, then the diff |
| `/goal` | "Done" can be checked by a command | The evidence at the end |

A prompt says what to do next. A goal says what must become true, and Kimi keeps taking turns until it is true, blocked or paused.

## Plan mode

Turn it on with `Shift+Tab`, `/plan`, or `kimi --plan`. The agent cannot turn it on itself, even if you ask in chat. You always approve the plan, even in Never Ask mode.

**Plan mode is not read-only.** It limits only the main agent's `Write` and `Edit`. Shell commands, MCP tools and subagents can still change things. If you want a safe exploration, stay in Always Ask mode while planning.

Ask for decisions in the plan, not a list of files:

```text
Plan a module that redacts secrets from log text before it reaches an LLM.
Cover: which patterns, what we will miss, and how false positives affect debugging.
Give two approaches and recommend one. No code yet.
```

## Goals

A good goal has a finish line, a command that proves it, limits and a stop condition:

```text
/goal Every test in tests/test_redact.py passes and `ruff check .` is clean.
Do not edit the tests. Do not add dependencies. Stop if still blocked after 10 turns.
```

"Do not edit the tests" matters. Without it, changing the test is a valid way to reach the goal.

| Command | Effect |
|---|---|
| `/goal` | Show progress |
| `/goal pause`, `/goal resume` | Stop and continue |
| `/goal next <objective>` | Queue the next goal |

In Always Ask mode a goal stops at each approval. Use `/yolo` for goals, after you have done chapter 3.

## Context

Kimi compacts automatically at 85% of the context window. The large window (1M tokens on K3 models) does not make old context useful, so the usual habits still apply:

- `/new` between unrelated tasks.
- `/compact Keep the API contract and the failing test names` before a long second phase.
- `/fork` to try another approach. You stay in the original session, and the fork opens with the command it prints.
- `/undo` removes prompts from the context but **does not revert code**. Use Git for that.

## Practice

Build `opspilot/redact.py`, which the final project uses on every pod log.

1. In Plan mode, use the planning prompt above. Reject the first plan once with a specific objection, and see how the second one changes.
2. Approve it, but ask for **tests only**. Read them. Add one case yourself that you expect to be hard, such as `{"api_key": "abc"}` or a multi-line private key.
3. Commit, then run the goal above in `/yolo` mode.
4. Check the diff. Did it meet the goal honestly, or special-case your tests?

**Done when** the tests pass, the test file is unchanged since your commit, and you can name one kind of secret the module still misses.
