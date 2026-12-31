# 4. AGENTS.md and skills

## The logic

Both are text for the model. The difference is when it is loaded:

| | `AGENTS.md` | Skill |
|---|---|---|
| Loaded | Every session | Only when needed; until then the model sees just its name |
| Holds | Facts and limits | A procedure |
| Test | "Would every task need this?" | "Do I explain these steps repeatedly?" |

If an instruction must hold every time, neither is enough. Use a test, a hook or the sandbox.

## AGENTS.md

Codex reads one file per folder, from the repo root down to where you started, and joins them. Closer files come later and usually win. In each folder it takes the first of:

1. `AGENTS.override.md`, for a temporary or personal override. Keep it out of Git.
2. `AGENTS.md`
3. Any name in `project_doc_fallback_filenames`, such as `CLAUDE.md`

The total is limited to 32 KiB by default, and text beyond that is cut. Personal preferences for all projects go in `~/.codex/AGENTS.md`.

`/init` writes a first draft. Cut it hard: remove anything the model can see by reading the code, and keep commands, decisions and limits. This is a good starting point for the course repository:

```markdown
# OpsPilot

An incident triage agent for one OpenShift namespace. It reads freely and writes only after human approval.

## Commands
- Tests: `uv run python -m pytest -q` (needs TEST_DATABASE_URL)
- Lint: `uv run ruff check .`

## Limits
- A write tool must never execute without a stored human approval. No exceptions for tests or demos.
- All cluster text passes through `redact()` before it reaches the model.
- Call the model with the Responses API and `store=False`. Send every output item back, including encrypted reasoning.
- If a response is not `completed`, never run its tool calls.
- Never print, log or commit secrets.

## Working style
- Write the failing test first.
- Do not run commands that change a cluster, and do not commit. Print those commands for me.

## Code Review Rules
Report only defects that could cause harm, with file, line and a concrete failure sequence. Check:
1. Can any write reach the cluster without a stored human approval?
2. Can one approval cause two executions, including after a crash?
3. Can cluster text reach the model without redaction?
4. Is every tool call answered, and is every output item kept?
5. Does RBAC allow more than the code needs?
```

The last section has a fixed name for a reason. `/review`, `codex review` and Codex code review on GitHub use it, so the review criteria live in one place.

## Skills

A skill is a folder with a `SKILL.md` in `.agents/skills/`. Kimi reads the same folder, so one copy can serve both. Personal skills go in `~/.agents/skills/`.

`.agents/skills/add-tool/SKILL.md`:

```markdown
---
name: add-tool
description: Add a new tool to the OpsPilot agent, with schema, permission class, tests and RBAC. Use when the user asks to give the agent a new capability or cluster operation.
---

Add the agent tool the user named.

1. Decide: does it only read? If there is any doubt, treat it as a write.
2. Write failing tests first: the normal case, an API error, and output containing a secret.
   For a write, also test that it does not run before approval.
3. Add the schema to `SPECS`. The description must say when to use it, not only what it does.
4. Implement it with a request timeout and an output limit.
5. If it is a write, add it to `WRITE`.
6. Update `deploy/target-rbac.yaml` with the narrowest verb and resource that works.
7. Run the tests. Report the RBAC change separately, because a human must review it.
```

Run it with `$add-tool get_configmap_names`, or just ask in plain words. There are no declared arguments as in Kimi; the model reads the rest of your message.

Three details that save time:

- **The name matters more than in other tools.** **Tested:** in 0.180.0 the model first sees only skill **names**, not descriptions. Call it `add-tool`, not `helper`. To get descriptions back, set `omit_skill_descriptions = false` under `[features]`.
- **For a skill with side effects, use a separate file.** **Tested:** this hides the skill from the model, and `$name` still works. The Claude Code and Kimi settings for this are ignored.

  `.agents/skills/<name>/agents/openai.yaml`:

  ```yaml
  policy:
    allow_implicit_invocation: false
  ```

- **`$name` works in headless runs.** **Tested:** `codex exec '$add-tool …'` loads the skill, which Kimi's `/skill:` form did not do. Use single quotes, or your shell will replace `$add`.

To share skills, hooks and MCP servers as one unit, package them as a [plugin](https://learn.chatgpt.com/docs/build-plugins).

## Practice

1. Run `/init`, then replace the result with your own version of the `AGENTS.md` above. Aim for under 50 lines.
2. Start a new session and ask for a function that calls the LLM. Check that it uses `store=False` and handles an incomplete response without being told.
3. Create the `add-tool` skill. Codex cannot write to `.agents/` without approval, so create it yourself or approve that one step.
4. In a new session, say "let the agent list ConfigMap names" without naming the skill. If it does not trigger, turn on descriptions and compare.
5. Delete one line from `AGENTS.md` that you suspect does nothing, and repeat step 2.

**Done when** the skill triggers from a plain request and its output includes a test for secret redaction.
