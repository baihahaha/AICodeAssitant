# 1. Setup and mental model

## The logic

Codex is the same kind of loop as Claude Code and Kimi Code: a model, tools, and a check before each action. Four differences matter from day one:

1. **The operating system enforces the limits.** Commands run in a sandbox that blocks network access and most writes outside the repo. An approval prompt mostly means "may I leave the sandbox?", not "may I run this?".
2. **Codex runs in several places.** The CLI and IDE extension work on your machine. Codex Cloud works on OpenAI's. They see different code and different secrets.
3. **There are two ways to pay.** A ChatGPT plan and an API key cover different things. The final project needs an API key.
4. **`--yolo` means what it says.** In Kimi, `--yolo` still asks before `rm -rf`. In Codex it removes both the sandbox and the approvals. Do not carry that habit over.

## Install

```sh
npm install -g @openai/codex@0.180.0     # the version this course was tested with
codex --version
```

Or use the installer, which gives you the latest version: `curl -fsSL https://chatgpt.com/codex/install.sh | sh`.

Then sign in and check:

```sh
codex login            # opens a browser for ChatGPT
codex login status
codex doctor           # checks install, config and sign-in
```

To use an API key instead: `printenv OPENAI_API_KEY | codex login --with-api-key`.

Inside a session, `/status` shows the model, directory and permissions, and `/debug-config` shows which file each setting came from.

Your login is saved in `~/.codex/auth.json` as plain text, and the CLI and IDE extension share it. On a laptop, set `cli_auth_credentials_store = "keyring"` in `~/.codex/config.toml` to use the system keychain.

## ChatGPT plan or API key

| | ChatGPT plan | API key |
|---|---|---|
| Codex CLI and IDE extension | Yes, within the plan's limits | Yes, billed per token |
| Codex Cloud, GitHub code review | Yes, on plans that include it | No |
| CI jobs | Possible, but not the simple path | Yes, the usual choice |
| **Your own application calling a model** | **No** | **Yes** |
| Where you see the cost | Plan allowance | API usage page, with a budget you set |

For this course:

- **Chapters 1 to 7:** either works. Plus is enough. The Free and Go plans include Codex only in the desktop app.
- **Final project:** OpsPilot is your own application, so it needs an API key with a balance, even if you have a ChatGPT plan. Use a separate key for it, so you can limit and revoke it alone.

This is the same split as a Kimi Code plan and a Kimi Platform key. Check the current [plans](https://learn.chatgpt.com/docs/pricing) and [API prices](https://developers.openai.com/api/docs/pricing).

## Bring your existing setup

| You have | In Codex |
|---|---|
| `AGENTS.md` (Kimi, Bob) | Works as is |
| `.agents/skills/` (Kimi) | Works as is, except the switch that stops automatic use |
| `CLAUDE.md` | Not read. Add `project_doc_fallback_filenames = ["CLAUDE.md"]` to your config, or rename it |
| `.claude/skills/`, `.kimi-code/skills/` | Not read. Link them: `mkdir -p .agents && ln -s ../.claude/skills .agents/skills` |
| `PreToolUse` hook scripts | The script works as is. Register it again (chapter 3) |
| MCP servers | Same servers, but the config is TOML (chapter 5) |
| Agent files (`.md`) | Rewrite as TOML (chapter 6) |
| Permission rules | Do not translate. Start from the sandbox (chapter 3) |

**Tested:** every row except the last.

`/import` in the CLI converts most of this from **Claude Code or Cursor**, including up to 50 recent chats, and leaves the originals unchanged. Kimi and Bob are not on its list, so use the table for those.

Check one thing by hand after any move. **Tested:** Codex ignores `disable-model-invocation: true` from Claude Code and `disableModelInvocation: true` from Kimi without a warning. A deploy skill that only you could start can now be started by the model. Chapter 4 has the Codex setting.

## Using a different model provider

Codex can use another endpoint only if it speaks the OpenAI **Responses** API. Chat Completions is no longer supported here, so many "OpenAI-compatible" gateways that work with Kimi do not work with Codex.

```toml
model = "model-id-on-the-gateway"
model_provider = "gateway"

[model_providers.gateway]
name = "Company gateway"
base_url = "https://your-gateway.example/v1"
env_key = "GATEWAY_API_KEY"
wire_api = "responses"
```

**Before using it on company code:** your prompts and the files Codex reads go to OpenAI or to the provider you configure. Check that this is allowed for the repository.

## Keys worth learning now

| Key | Effect |
|---|---|
| `Enter` | Send your message **into the running turn**. This is the opposite of Kimi |
| `Tab` | Queue the message for the next turn |
| `Esc` | Interrupt. Twice: edit your previous message |
| `!` | Run a shell command, under the current sandbox |
| `@` | Reference a file |
| `/side` | Ask a side question without disturbing the main task |
| `/diff` | Show the changes, including untracked files |

## Practice

1. Create the course repository. Keep it outside this one.

   ```sh
   mkdir -p ~/codex-lab/opspilot && cd ~/codex-lab/opspilot
   git init
   codex
   ```

2. Run `/status`. In a Git folder you should see that it can write to the workspace and asks when it needs more. Outside a Git folder it starts read-only.
3. Ask it to create a Python 3.12 project managed by `uv`, with an `opspilot` package, `pytest`, and one passing test. Installing packages needs the network, so watch how it asks.
4. Ask it to commit the result. In the default sandbox this needs approval, because `.git` is protected. Say no, and commit it yourself.
5. While it works on something, type a correction and press `Enter`. Next time, press `Tab` and compare.
6. Exit, then run `codex resume --last`.

**Done when** `uv run python -m pytest` passes, and you can say which of your two accounts would pay for this session and which for OpsPilot.
