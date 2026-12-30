# 1. Setup and mental model

## The logic

Kimi Code is the same kind of loop as Claude Code: a model, a set of tools (`Read`, `Edit`, `Bash`, `Agent` and so on) and a permission check before each tool call. Your existing habits mostly transfer. Four differences matter from day one:

1. **Hooks and most settings are per user, not per repo.** `~/.kimi-code/config.toml` holds models, permissions and hooks. A repo can carry instructions, skills, agents and MCP servers, but not hooks, so teammates must install those themselves.
2. **The mode names mislead.** `--yolo` is "Ask When Needed": it still stops for commands such as `rm -rf`. `--auto` is "Never Ask" and is the more dangerous one.
3. **The model is swappable.** Kimi models are the default, but Anthropic, OpenAI-compatible, Bedrock and Gemini providers also work.
4. **There are two kinds of Kimi account.** A Kimi Code plan logs in with OAuth and is for the coding tool. A Kimi Platform API key is pay-as-you-go and is what your own applications use. The final project needs the second.

## Install

```sh
curl -fsSL https://code.kimi.ai/kimi-code/install.sh | bash
# open a new terminal
kimi --version
```

With Node.js 24.15 or later you can use `npm install -g @moonshot-ai/kimi-code` instead.

Then start it in a project and log in:

```sh
cd your-project
kimi
```

```text
/login
/status
```

`/status` shows the model, directory and permission mode. `kimi doctor` checks your config files without starting a session.

## Bring your Claude Code setup

| Command | What it imports |
|---|---|
| `/import-from-cc-codex` | Instructions, skills and MCP settings |
| `kimi import-sessions` | Recent Claude Code sessions, so you can continue them. The originals are not changed |

Agent files written for Claude Code also load. Kimi ignores fields it does not know, such as `model`.

## Using a different model provider

Kimi does not read exported API keys by default. Name the variable in `~/.kimi-code/config.toml`:

```toml
default_model = "gateway-model"

[providers.gateway]
type = "openai"
base_url = "https://your-gateway.example/v1"
api_key_env = "GATEWAY_API_KEY"

[models.gateway-model]
provider = "gateway"
model = "model-id-on-the-gateway"
max_context_size = 200000
capabilities = ["tool_use"]
```

**Before using it on company code:** your prompts and the files Kimi reads go to whichever provider you configure. Check that this is allowed for the repository, or point it at an approved gateway.

## Keys worth learning now

| Key | Effect |
|---|---|
| `Shift+Tab` | Plan mode on or off |
| `Ctrl+S` | Send your message into the running turn. `Enter` only queues it |
| `Esc` | Interrupt |
| `!` | Run a shell command and put its output in the context |
| `@` | Reference a file |
| `/btw` | Ask a side question without disturbing the main task |

## Practice

1. Create the course repository. Keep it outside this one, because Kimi treats the nearest `.git` as the project root.

   ```sh
   mkdir -p ~/kimi-lab/opspilot && cd ~/kimi-lab/opspilot
   git init
   kimi
   ```

2. Ask: `Which tools do you have, and which of them need my approval?`
3. Ask it to create a Python 3.12 project with an `opspilot` package, `pytest`, and one passing test. Watch which actions prompt you.
4. While it works, type a correction and press `Ctrl+S`. Next time, press `Enter` and compare.
5. Exit, then run `kimi -c` to resume.

**Done when** `pytest` passes and you can say which of the three permission modes you were in.
