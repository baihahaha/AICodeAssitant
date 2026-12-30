# 3. Permissions and safety

## The logic

Four layers can stop a bad action. They are not equally strong:

| Layer | What it does | Strength |
|---|---|---|
| Permission mode | Decides when you are asked | Depends on you reading prompts |
| Permission rules | Match a tool and its text | Weak for `Bash` |
| Hooks | Run your code before a tool call | Better, but still text matching |
| Credentials | Decide what is possible at all | The real boundary |

Work from the bottom up. If the login on your machine cannot delete production, no prompt, rule or model mistake can make it happen.

## The three modes

| Mode | Flag | Routine edits and commands | `rm -rf` and similar |
|---|---|---|---|
| Always Ask (default) | — | Asks | Asks |
| Ask When Needed | `--yolo` | Runs | Asks |
| Never Ask | `--auto`, and always with `kimi -p` | Runs | **Runs** |

## Rules, and where they fail

Rules live in `~/.kimi-code/config.toml`. `deny` beats `ask`, and `ask` beats `allow`.

```toml
[permission]
sensitive_file_guard = true      # ask before touching .env, SSH keys and similar

[[permission.rules]]
decision = "deny"
pattern = "Bash(oc delete*)"
```

**Tested:** that rule blocks far less than it seems to. In 2.11.1 it matches the start of the whole command string:

| Command | Result |
|---|---|
| `oc delete pod x` | Blocked |
| `cd /tmp && oc delete pod x` | **Ran** |
| `echo hi; oc delete pod x` | **Ran** |
| `KUBECONFIG=… oc delete pod x` | **Ran** |
| `oc -n prod delete pod x` | **Ran** |
| `bash -c 'oc delete pod x'` | **Ran** |

If you come from Claude Code, this is the habit to unlearn: Claude Code checks each part of a compound command, and Kimi did not here.

Two more limits:

- `ask` rules do not stop anything in headless runs. **Tested:** `ask` on `Bash(oc apply*)` ran straight through under `kimi -p`.
- File rules such as `deny Read(secrets/**)` do not cover `cat secrets/token` in `Bash`.

Use rules for convenience, mainly `allow` rules for safe commands you are tired of approving.

## A guard hook

A `PreToolUse` hook receives the full command, so it can look anywhere inside it. Exit code 2 blocks the call, and your message goes back to the model.

Save as `~/.kimi-code/hooks/guard.py`:

```python
#!/usr/bin/env python3
"""PreToolUse hook: stop cluster writes and history rewrites, however the command is wrapped."""
import json
import re
import sys

WRITE = r"(delete|apply|create|patch|replace|edit|scale|set|rollout\s+(restart|undo)|adm|exec|rsh|drain|cordon)"
BLOCK = [
    (rf"\b(oc|kubectl)\b[^|;&\n]*\s{WRITE}\b", "cluster writes are done by the human, not the agent"),
    (r"\bgit\b[^|;&\n]*\s(push|reset\s+--hard|clean\s+-\w*f)", "pushing and discarding work is done by the human"),
]
cmd = json.load(sys.stdin).get("tool_input", {}).get("command", "")
for pattern, why in BLOCK:
    if re.search(pattern, cmd):
        print(f"Blocked: {why}. Print the command for the user instead.", file=sys.stderr)
        sys.exit(2)
```

Register it in `~/.kimi-code/config.toml`:

```toml
[[hooks]]
event = "PreToolUse"
matcher = "Bash"
command = "python3 ~/.kimi-code/hooks/guard.py"
timeout = 5
```

**Tested:** this blocked all six forms in the table above and allowed `oc get pods | grep delete`, `oc logs` and `oc rollout status`.

It is still not a boundary. Hooks **fail open**, so if the script crashes or times out, the command runs. `x=delete; oc $x pod y` also gets past it. The hook catches ordinary mistakes. The credential stops the rest.

## The real boundary: a read-only login

Give the shell that runs Kimi a kubeconfig that can only read:

```sh
oc create serviceaccount kimi-reader -n my-dev
oc adm policy add-role-to-user view -z kimi-reader -n my-dev

API=$(oc whoami --show-server)
TOKEN=$(oc create token kimi-reader -n my-dev --duration=8h)
KUBECONFIG=~/.kube/kimi-reader oc login "$API" --token="$TOKEN"

KUBECONFIG=~/.kube/kimi-reader kimi
```

The `view` role cannot read Secrets, which is what you want. Your normal kubeconfig is still on disk, so for stronger isolation run Kimi in a container or VM that does not have it.

## Trusting repositories

A cloned repo can bring its own instructions and tools. Before you run Kimi in one you do not know, look at:

- `.kimi-code/mcp.json`, which can start programs. Kimi asks you to trust the folder first.
- `.kimi-code/agents/` and `.agents/agents/`. A file named `agent.md` with `override: true` replaces the entire system prompt.

## Practice

1. Install the guard hook. Test it without Kimi first:

   ```sh
   echo '{"tool_input":{"command":"cd /tmp && oc delete pod x"}}' | python3 ~/.kimi-code/hooks/guard.py; echo $?
   ```

2. In Kimi, ask it to run `oc -n demo delete pod x`. Confirm it is blocked and that Kimi prints the command for you instead.
3. Break the hook on purpose with a syntax error, and ask Kimi for a harmless `git push --dry-run`. Watch it fail open. Then fix the hook.
4. Create the read-only login and check it: `KUBECONFIG=~/.kube/kimi-reader oc auth can-i delete pods -n my-dev` should print `no`.

**Done when** a delete is stopped by the hook, and would still fail with the hook turned off.
