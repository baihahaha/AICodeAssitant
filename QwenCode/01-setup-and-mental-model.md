# 1. Setup and mental model

## The logic

Qwen Code is the same kind of loop as Claude Code: a model, a set of tools and a permission check before each tool call. Its files and settings also look a lot like Claude Code's. Five differences matter from day one:

1. **It starts in Auto mode.** A second model call decides whether a risky action may run without asking you. Claude Code and Kimi Code ask you by default. Chapter 4 changes this.
2. **A repository can change your settings.** Until you turn on folder trust, a cloned repo can switch on YOLO mode, turn off your hooks, or send your prompts and API key to another server. All three were tested. Turn it on now, as shown below.
3. **The model is yours to choose.** Hosted Qwen, another provider, or an open-weight model on your own GPU. Chapter 2 covers this.
4. **The names look familiar but are not always the same.** The shell tool is `run_shell_command`, not `Bash`. Some places accept both names and some silently ignore the Claude one.
5. **It sends usage statistics by default,** to an Alibaba Cloud address. According to the docs they do not include your prompts or code.

## The Gemini CLI connection

Qwen Code began as a fork of Gemini CLI 0.8.2. It stopped following it soon after and is now a separate product.

| Inherited, still recognizable | Changed since |
|---|---|
| `.qwen/settings.json` looks like `.gemini/settings.json` | Permission rules follow Claude Code's style. Gemini's policy engine does not exist here |
| Tool names such as `run_shell_command` and `read_file` | Auto mode, skills, subagents and `/goal` were added |
| macOS sandbox profiles, checkpoints and `/restore` | Its own providers and login |
| Extensions. Gemini extensions are converted when you install them | `AGENTS.md` and `QWEN.md` are read. `GEMINI.md` is not |

So ignore old advice about a free Google login, `GEMINI.md` or policy files. Google also moved free and personal Gemini CLI users to its new Antigravity CLI [in June 2026](https://github.com/google-gemini/gemini-cli/discussions/27274), so many Gemini articles are out of date even for Gemini.

The same goes for older Qwen articles that promise free daily requests: the free Qwen login ended on 15 April 2026.

## Install

You need Node.js 22 or later:

```sh
npm install -g @qwen-code/qwen-code@0.35.0
qwen --version
```

Before the first start, save this as `~/.qwen/settings.json`:

```json
{
  "security": { "folderTrust": { "enabled": true } },
  "privacy": { "usageStatisticsEnabled": false },
  "tools": { "approvalMode": "default" }
}
```

This makes Qwen Code ignore a repo's settings until you trust the folder, stops usage statistics, and asks you before edits and commands. Chapter 4 adds to this file.

Then start it in a project:

```sh
cd your-project
qwen
```

Trust the folder if it is your own. To connect a model, use `/auth`, or read chapter 2 first. `/model` shows and changes the model.

## Bring your setup

**From Claude Code**

| You have | What to do |
|---|---|
| `CLAUDE.md` | Not read by default. Rename it to `AGENTS.md`, or set `"context": {"fileName": ["AGENTS.md", "CLAUDE.md"]}` |
| `.mcp.json` | Works as is, after you approve each server |
| `~/.claude/skills/` | Set `"skills": {"directories": ["~/.claude/skills"]}`, or copy to `.qwen/skills/` |
| `.claude/agents/*.md` | Copy to `.qwen/agents/`, then **rewrite the tools and model lines**. See below |
| Hooks in `.claude/settings.json` | Not read. Copy them to `~/.qwen/settings.json`. The format is close, and exit code 2 still blocks |
| Permission rules | `Bash(...)` works in `deny`. For `allow` in headless runs, write `run_shell_command(...)` |

`/import-config claude-code` can do part of this for you. In our tests it ran but found nothing to import, so check its result.

**From Kimi Code**

| You have | What to do |
|---|---|
| `AGENTS.md` at the repo root | Works as is |
| `.agents/skills/` | Works as is. Two fields differ, see chapter 5 |
| `.kimi-code/` (skills, agents, MCP) | Not read. Copy the files over |
| `.agents/agents/` | Not read. Copy to `.qwen/agents/` and rewrite the tools line |
| Guard hook script | Works unchanged. Only its registration is different |

**Tested:** agent files are the trap. `tools: Read, Grep, Glob` loads without an error, but the agent gets only `grep_search` and `glob`. `Read`, `Bash` and `Write` are dropped silently. Use `read_file`, `run_shell_command` and `write_file`. Also, `model: sonnet` is sent to your provider exactly like that, and the call then fails.

## Keys worth learning now

| Key | Effect |
|---|---|
| `Shift+Tab` | Change the approval mode |
| `Enter` during a turn | Steer the running turn. In Kimi Code it queues instead |
| `Ctrl+Q` | Queue the message for later |
| `Esc` | Interrupt. Press twice to go back to an earlier point |
| `!` | Run a shell command and put its output in the context |
| `@` | Reference a file |
| `/btw` | Ask a side question without disturbing the main task |

## Practice

1. Create the course repository, outside this one:

   ```sh
   mkdir -p ~/qwen-lab/opspilot && cd ~/qwen-lab/opspilot
   git init
   git commit --allow-empty -m "Start"
   ```

   The empty commit matters: worktrees in chapter 7 need at least one.
2. Save the settings above, connect a model (chapter 2) and start `qwen`. Trust the folder.
3. Ask: `Which tools do you have, and which of them need my approval?`
4. Ask it to create a Python 3.12 project with an `opspilot` package, `pytest`, and one passing test. Watch what prompts you. When it offers "Always allow run 'python *'", read the pattern first: it allows any Python code.
5. While it works, type a correction and press `Enter`. Next time, press `Ctrl+Q` and compare.
6. Exit, then run `qwen --continue`.

**Done when** `pytest` passes and you can say which approval mode you were in, and which one you would have been in without your settings file.
