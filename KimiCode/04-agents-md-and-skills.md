# 4. AGENTS.md and skills

## The logic

Both are text for the model. The difference is when it is loaded:

| | `AGENTS.md` | Skill |
|---|---|---|
| Loaded | Every session | Only when needed; until then the model sees just the description |
| Holds | Facts and limits | A procedure |
| Test | "Would every task need this?" | "Do I explain these steps repeatedly?" |

If an instruction must hold every time, neither is enough. Use a test, a hook or a permission.

## AGENTS.md

`/init` generates one from the codebase. Treat it as a draft and cut it hard: remove anything the model can see by reading the code, and keep commands, decisions and limits.

This is a good starting point for the course repository:

```markdown
# OpsPilot

An incident triage agent for one OpenShift namespace. It reads freely and writes only after human approval.

## Commands
- Tests: `uv run pytest -q` (needs TEST_DATABASE_URL)
- Lint: `uv run ruff check .`

## Limits
- A write tool must never execute without a stored human approval. No exceptions for tests or demos.
- All cluster text passes through `redact()` before it reaches the model.
- Keep the complete assistant message, including `reasoning_content`. Never rebuild it from `content`.
- Never set `temperature`; Kimi K3 models fix it.
- Never print, log or commit secrets.

## Working style
- Write the failing test first.
- Do not run commands that change a cluster. Print them for me.
```

Personal preferences for all projects go in `~/.kimi-code/AGENTS.md`.

## Skills

A skill is a folder with a `SKILL.md`. Put it in `.kimi-code/skills/`, or in `.agents/skills/` if other tools should share it.

`.kimi-code/skills/add-tool/SKILL.md`:

```markdown
---
name: add-tool
description: Add a new tool to the OpsPilot agent, with schema, permission class, tests and RBAC
whenToUse: When the user asks to give the agent a new capability or cluster operation
arguments:
  - tool_name
---

Add the agent tool `$tool_name`.

1. Decide: does it only read? If there is any doubt, treat it as a write.
2. Write failing tests first: the normal case, an API error, and output containing a secret.
   For a write, also test that it does not run before approval.
3. Add the schema to `SPECS`. The description must say when to use it, not only what it does.
4. Implement it with a request timeout and an output limit.
5. If it is a write, add it to `WRITE`.
6. Update `deploy/target-rbac.yaml` with the narrowest verb and resource that works.
7. Run the tests. Report the RBAC change separately, because a human must review it.
```

Run it with `/skill:add-tool get_configmap_names`, or just ask and let the description trigger it.

Three details that save time:

- `name` and `description` are both required in a `SKILL.md`. Without them the skill does not load.
- For a skill with side effects, set `disableModelInvocation: true` so that only you can start it.
- **Tested:** `kimi -p "/skill:add-tool x"` does not expand the skill. In headless runs, ask for it in words.

To share skills, agents, hooks and MCP servers as one unit, package them as a [plugin](https://moonshotai.github.io/kimi-code/en/customization/plugins). This is also the way to distribute hooks to a team.

## Practice

1. Run `/init`, then replace the result with your own version of the `AGENTS.md` above. Aim for under 40 lines.
2. Start a new session and ask for a function that calls the LLM. Check that it respects the `temperature` and `reasoning_content` limits without being told.
3. Create the `add-tool` skill. In a new session, say "let the agent list ConfigMap names" without naming the skill. If it does not trigger, improve the `description`, not the body.
4. Delete one line from `AGENTS.md` that you suspect does nothing, and repeat step 2.

**Done when** the skill triggers from a plain request and its output includes a test for secret redaction.
