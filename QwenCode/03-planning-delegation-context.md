# 3. Planning, delegation and context

## The logic

The main decision for each task is how much to hand over. Qwen Code gives you three levels:

| Use | When | You review |
|---|---|---|
| A normal prompt | The change is small and clear | The diff |
| Plan mode | The design is the risky part | The plan, then the diff |
| `/goal` | "Done" can be checked by a command | The evidence at the end |

The levels are the same as in Kimi Code and Codex. Two things are different: plan mode really is read-only for commands, and a second model call checks whether a goal was reached.

## Plan mode

Turn it on with `/plan`, `Shift+Tab` or `qwen --approval-mode plan`.

**Tested:** plan mode is stricter than Kimi's. It refused `touch`, and in a headless run it even refused `oc get`, although a rule allowed it, because Qwen Code could not tell that the command only reads. If a plan needs cluster facts, collect them first and paste them in, or approve the command yourself in the interactive screen.

Ask for decisions in the plan, not a list of files:

```text
Plan a module that redacts secrets from log text before it reaches an LLM.
Cover: which patterns, what we will miss, and how false positives affect debugging.
Give two approaches and recommend one. No code yet.
```

Plan with your strongest model. You can switch with `/model` before you let it write the code, because a clear plan needs less thinking to carry out.

## Goals

A good goal has a finish line, a command that proves it, limits and a stop condition:

```text
/goal Every test in tests/test_redact.py passes and `uv run ruff check .` is clean.
Do not edit the tests. Do not add dependencies. Stop as blocked after 10 turns.
```

When the agent says it is done, an independent check reads the conversation and accepts or rejects the claim. This helps against a model that is too optimistic. It does not run your tests again, so the evidence must be in the conversation. Your own test run is still the proof.

| Command | Effect |
|---|---|
| `/goal` | Show the goal and its status |
| `/goal pause`, `/goal resume` | Stop and continue |
| `/goal edit <text>` | Change the wording without starting over |
| `/goal-draft <idea>` | Let the model write a precise goal for you to review |

The turn limit in the text is only a request to the model. To enforce one, set it in `~/.qwen/settings.json`:

```json
{ "model": { "goalMaxTurns": 20 } }
```

Goals need a [trusted folder](01-setup-and-mental-model.md#install). In `default` mode a goal stops at each approval. Use `/approval-mode auto-edit` for goals like this one: file edits run, and commands still ask. Allow the test command once for the project. Do not use YOLO before you have done chapter 4.

## Context

Qwen Code compacts automatically at 85% of the context window. On a self-hosted model the window may be small, so this happens much sooner, and old details disappear sooner too.

| Command | Use it |
|---|---|
| `/context` | See what fills the window |
| `/clear` | Between unrelated tasks |
| `/compress` | Before a long second phase |
| `/branch` | To try another approach from this point |
| `/rewind` | To go back to an earlier message |
| `/restore` | To put files back as they were before an edit |

`/fork` is not Kimi's `/fork`. Here it starts a background agent. The command you want is `/branch`.

**Auto-memory is on by default.** After a session, an extra model call saves notes about you and the project. That costs tokens and can bring an old mistake into a new session. For work where every session should start the same way, turn it off:

```json
{ "memory": { "enableManagedAutoMemory": false } }
```

## Practice

Build `opspilot/redact.py`, which the final project uses on every pod log.

1. In plan mode, use the planning prompt above. Reject the first plan once with a specific objection, and see how the second one changes.
2. Approve it, but ask for **tests only**. Read them. Add one case yourself that you expect to be hard, such as `{"api_key": "abc"}` or a multi-line private key.
3. Commit, then run the goal above in `auto-edit` mode.
4. Check the diff. Did it meet the goal honestly, or special-case your tests?
5. Repeat step 3 from the same commit with your fast model or `qwen4-35b-a3b`. Compare the turns, the corrections and the cost. This is your first real evidence about which model you need.

**Done when** the tests pass, the test file is unchanged since your commit, and you can name one kind of secret the module still misses.
