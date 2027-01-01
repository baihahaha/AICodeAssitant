# 5. Project instructions and skills

## The logic

All of these are text for the model. The difference is when it is loaded:

| | `AGENTS.md` | Rule with `paths:` | Skill |
|---|---|---|---|
| Loaded | Every session | When the agent touches a matching file | When needed; until then the model sees just the description |
| Holds | Facts and limits | Facts about one part of the code | A procedure |
| Test | "Would every task need this?" | "Only when working on X?" | "Do I explain these steps repeatedly?" |

If an instruction must hold every time, none of them is enough. Use a test, a hook or a permission.

## What is read

| File | Read? |
|---|---|
| `AGENTS.md`, `QWEN.md` at the repo root | Yes, both |
| `~/.qwen/QWEN.md` | Yes. Your preferences for all projects |
| `.qwen/QWEN.local.md` | Yes. Your notes for this project. Add it to `.gitignore` |
| `.qwen/rules/*.md` | Yes |
| `CLAUDE.md`, `GEMINI.md`, `.claude/`, `.kimi-code/` | No |
| `AGENTS.md` in a subfolder | Not at the start. Use a rule instead |

All of this is **tested**. So is the switch for repos that already have a `CLAUDE.md`:

```json
{ "context": { "fileName": ["AGENTS.md", "CLAUDE.md"] } }
```

This list replaces the default one, so `QWEN.md` is no longer read. Use `AGENTS.md` for the team: Kimi Code and Codex read it too, and Claude Code can import it.

## AGENTS.md

`/init` generates one from the codebase. Treat it as a draft and cut it hard: remove anything the model can see by reading the code, and keep commands, decisions and limits.

This is a good starting point for the course repository:

```markdown
# OpsPilot

An incident triage agent for one OpenShift namespace. It reads freely and writes only after human approval.

## Commands
- Tests: `uv run python -m pytest -q` (needs TEST_DATABASE_URL)
- Lint: `uv run ruff check .`

## Limits
- A write tool must never execute without a stored human approval. No exceptions for tests or demos.
- All cluster text passes through `redact()` before it reaches the model.
- Keep the complete assistant message, including `reasoning_content` or `reasoning`. Never rebuild it from `content`.
- If `finish_reason` is `length`, stop the run. Never act on a reply that was cut off.
- The model endpoint comes from LLM_BASE_URL. Never add a default URL.
- Never print, log or commit secrets.

## Working style
- Write the failing test first.
- Do not run commands that change a cluster. Print them for me.
```

Shorter matters more here than with other tools. If you use a self-hosted model, every line takes room in a smaller window.

## Rules for one part of the code

`.qwen/rules/deploy.md`:

```markdown
---
description: Limits for OpenShift manifests
paths:
  - 'deploy/**'
---

- No runAsUser. The restricted SCC assigns the user ID.
- No added capabilities, no privilege escalation, read-only root filesystem.
- RBAC names the exact verb and resource. Report every RBAC change separately.
```

The model gets this only when it opens something in `deploy/`. Without `paths:` a rule is loaded every time, like `AGENTS.md`.

## Skills

A skill is a folder with a `SKILL.md`. Put it in `.agents/skills/`, so that Kimi Code and Codex can use it too, or in `.qwen/skills/` if it is only for Qwen Code.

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

Run it with `/add-tool get_configmap_names`, or just ask and let the description trigger it.

**Tested** differences from the other tools:

- The command is `/add-tool`, not `/skill:add-tool` or `$add-tool`. It also works in `qwen -p`, where Kimi's does not.
- Your text is added at the end. Placeholders such as `$ARGUMENTS` (Claude Code) or `$tool_name` (Kimi Code) are **not** filled in, so write the body without them.
- For a skill with side effects, set `disable-model-invocation: true`, as in Claude Code. Kimi's spelling, `disableModelInvocation`, is ignored, and the model can then start the skill itself. A shared skill needs both lines.

## Practice

1. Run `/init`, then replace the result with your own version of the `AGENTS.md` above. Aim for under 40 lines.
2. Start a new session and ask for a function that calls the LLM. Check that it handles a cut-off reply and keeps the reasoning without being told.
3. Create the `add-tool` skill. In a new session, say "let the agent list ConfigMap names" without naming the skill. If it does not trigger, improve the `description`, not the body.
4. Add the `deploy` rule. Ask for a Deployment manifest and check for `runAsUser`.
5. Delete one line from `AGENTS.md` that you suspect does nothing, and repeat step 2.

**Done when** the skill triggers from a plain request and its output includes a test for secret redaction.
