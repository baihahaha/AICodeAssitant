# 3. Sandbox, approvals and safety

## The logic

Kimi and Codex answer different questions:

- **Kimi rules ask: does this command look dangerous?** Text can be written in many ways, so rules miss things.
- **The Codex sandbox asks: what can this process touch?** The operating system checks every file and connection, however the command was written.

So the order of work changes. In Codex, set the sandbox first and use text rules only for convenience.

| Layer | What it does | Strength |
|---|---|---|
| Approval policy | Decides when you are asked | Depends on you reading prompts |
| Rules and hooks | Match the text of a command | Useful, but can be bypassed |
| Sandbox | Limits files and network for every command | Strong, until something leaves it |
| Credentials | Decide what is possible at all | The real boundary |

## How the sandbox and approvals work together

They are two separate settings. The sandbox (`-s`) sets what a command **can** do. The approval policy (`-a`) sets what happens when it **needs more**.

```mermaid
flowchart LR
  C[Command] --> H{Hook or rule<br/>blocks it?}
  H -->|yes| B[Blocked]
  H -->|no| S[Runs in the sandbox]
  S -->|enough access| D[Done, no prompt]
  S -->|needs more| P{Approval policy}
  P -->|on-request| Y[You decide]
  P -->|never| F[Fails, model adapts]
  Y -->|approved| O[Runs OUTSIDE the sandbox]
```

| Combination | Use it for |
|---|---|
| `read-only` + `on-request` | Exploring code you do not know |
| `workspace-write` + `on-request` | Daily work. The default in a Git folder |
| `workspace-write` + `never` | Unattended work: what is not allowed simply fails |
| `danger-full-access` + `never` (`--yolo`) | Only inside a container or VM you can throw away |

Two consequences are easy to miss:

- **An approved command runs with your full access.** It is not a slightly bigger sandbox. Read those prompts more carefully than Kimi's, because there are fewer of them and each one opens the door.
- **`never` is a safe setting here.** It is not Kimi's "Never Ask", which runs everything. In Codex it means "never leave the sandbox".

With `--approve-for-me`, a second model reviews these requests instead of you. It saves interruptions, but it is still a model's judgement, not a boundary.

## What the default sandbox does

**Tested** with `workspace-write` on macOS:

| Action | Result |
|---|---|
| Write in the repo, `/tmp` or `$TMPDIR` | Works |
| Write anywhere else, such as `~/.cache` | Blocked |
| Write to `.git`, `.codex` or `.agents` in the repo | Blocked, so `git commit` needs approval |
| Any network, including `localhost` | Blocked |
| **Read** files outside the repo, such as `~/.kube/config` | **Works** |
| **Read** `.env` in the repo | **Works** |
| Read `LLM_KEY`, `MY_TOKEN` or `DB_PW` from the environment | **Works** |

The default protects you from damage, not from exposure. The model can read your admin kubeconfig, and what it reads goes to the model provider. The profile below closes that.

## Rules, and compound commands

Rules live in `~/.codex/rules/default.rules`, or in `.codex/rules/` in a trusted repo:

```python
prefix_rule(
    pattern = [["oc", "kubectl"], "delete"],
    decision = "forbidden",
    justification = "Cluster writes are done by the human. Print the command instead.",
)
```

**Tested:** the same six commands as in the [Kimi course](../KimiCode/03-permissions-and-safety.md), with a rule against `oc delete` in each tool:

| Command | Kimi 2.11.1 `deny` | Codex 0.180.0 `forbidden` | Codex sandbox, for what got past |
|---|---|---|---|
| `oc delete pod x` | Blocked | Blocked | — |
| `cd /tmp && oc delete pod x` | **Ran** | Blocked | — |
| `echo hi; oc delete pod x` | **Ran** | Blocked | — |
| `KUBECONFIG=… oc delete pod x` | **Ran** | Got past the rule | No network, so it cannot reach a cluster |
| `oc -n prod delete pod x` | **Ran** | Got past the rule | Same |
| `bash -c 'oc delete pod x'` | **Ran** | Got past the rule | Same |

Codex splits simple compound commands and checks each part, as Claude Code does. It gives up on variables, redirects, subshells and loops, and a prefix cannot see past `-n prod`. The difference is what happens next: in Kimi a missed rule means the command runs, and in Codex it still has no network.

With full access, the last three rows ran **with** network. A rule without the sandbox is as weak as Kimi's.

The three decisions do not mean what they mean in Kimi:

| Decision | Effect |
|---|---|
| `allow` | Runs **outside the sandbox** without asking. Not just "stop asking me" |
| `prompt` | Asks you. In `codex exec` there is nobody to ask, so it is refused. In Kimi, `ask` ran straight through |
| `forbidden` | Blocked |

Be careful with `allow`. A rule for `["uv", "run"]` lets the model run any Python code with your full access. **Tested:** joining an allowed command to another one did not carry the second one out of the sandbox.

Test a rule with `codex execpolicy check --rules <file> -- oc delete pod x`. **Tested:** for `bash -lc '…'` it reports no match even where the real session blocks the command, so trust a real run more.

## A permission profile

A profile sets readable files and reachable hosts exactly. The feature is in beta, and the network part is experimental. Add this to `~/.codex/config.toml`:

```toml
default_permissions = "opspilot"     # must come before the first [table]

[features]
network_proxy = true

[permissions.opspilot]
extends = ":workspace"

[permissions.opspilot.filesystem]
"~/.kube" = "deny"
"~/.kube/codex-reader" = "read"      # the read-only login from the next section
"~/.ssh" = "deny"
"~/.codex/auth.json" = "deny"
"~/.cache/uv" = "write"              # uv needs its cache

[permissions.opspilot.filesystem.":workspace_roots"]
"**/*.env" = "deny"

[permissions.opspilot.network]
enabled = true
allow_local_binding = true           # local Postgres, and hosts with a private IP

[permissions.opspilot.network.domains]
"pypi.org" = "allow"
"files.pythonhosted.org" = "allow"
"api.my-cluster.example" = "allow"   # your cluster's API host, without the port
```

Now installs, tests and cluster reads need no approval, and everything else fails.

**Tested:** with this profile, `uv` installed the project, and the final project's tests passed against a local Postgres. The admin kubeconfig, `auth.json` and `.env` could not be read, and other hosts were blocked, even when the command skipped the proxy. `kubectl` reached an allowed host and no other.

Four traps:

- **`-s` switches the profile off.** **Tested:** `codex -s workspace-write` dropped it without a warning, and the admin kubeconfig was readable again. Do not use `-s` or `sandbox_mode` together with a profile.
- **`allow_local_binding` opens every service on your machine,** not just Postgres. Without it the database tests fail, even with `127.0.0.1` in the domain list. The docs say private cluster addresses need it too; that part was not tested.
- **A `.env` file in the repo breaks `pytest`** under this profile, because it stops at a file it may not read. Keep `.env` files outside the repo.
- **The profile covers commands, not everything.** An approved command and a local MCP server both run outside it.

To hide secrets in environment variables as well:

```toml
[shell_environment_policy]
ignore_default_excludes = false      # drop names containing KEY, SECRET or TOKEN
```

The name of this setting is confusing, and by default the filter is **off**. It would not catch `DB_PW`. The simple rule is to start Codex from a terminal that has no secrets in it.

## The real boundary: a read-only login

Give Codex a kubeconfig that can only read. Run this yourself, outside Codex:

```sh
oc create serviceaccount codex-reader -n my-dev
oc adm policy add-role-to-user view -z codex-reader -n my-dev

API=$(oc whoami --show-server)
TOKEN=$(oc create token codex-reader -n my-dev --duration=8h)
KUBECONFIG=~/.kube/codex-reader oc login "$API" --token="$TOKEN"

KUBECONFIG=~/.kube/codex-reader codex
```

The `view` role cannot read Secrets, which is what you want. With the profile above, the admin login on the same disk is out of reach too. In the Kimi course that needed a container or VM.

Codex runs commands in a **login shell**, so your shell startup files run again. If they set `KUBECONFIG` or `PATH`, they win. Ask Codex to run `echo $KUBECONFIG` once to be sure.

## A guard hook

The hook looks anywhere inside a command, so it covers the forms that prefix rules miss. The script from the Kimi course works unchanged. Save as `.codex/hooks/guard.py`:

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

Register it in `.codex/hooks.json`. Unlike Kimi, Codex allows hooks in the repo, so your team gets them with a clone:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/guard.py\"",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

**A new or changed hook does nothing until you trust it.** Open `/hooks`, read it and approve it. **Tested:** an untrusted hook was skipped, and `codex exec` said nothing about it.

**Tested:** once trusted, it blocked all six commands above and allowed `oc get pods | grep delete`, `oc logs` and `oc rollout status`. It still fails open if the script crashes, and `x=delete; oc $x pod y` gets past it. Then the sandbox and the read-only login stop the damage.

## Trusting repositories

Codex ignores a repo's `.codex/` folder (config, rules, hooks, MCP servers and agents) until you trust the project. Read it before you do.

**Tested:** `AGENTS.md` and `.agents/skills/` load **without** trust. In a repo you do not know, start with `codex -s read-only` if you have no profile, and treat those files as untrusted text.

## Practice

1. Create the read-only login, then add the profile with your own API host.
2. Check the profile without a model. `codex sandbox` runs one command inside it:

   ```sh
   codex sandbox -- cat ~/.kube/config                      # denied
   codex sandbox -- curl -sS -m 5 https://example.com       # blocked
   KUBECONFIG=~/.kube/codex-reader codex sandbox -- oc get pods -n my-dev     # works
   ```

3. Install the guard hook and test it alone, then start `codex` and trust it in `/hooks`:

   ```sh
   echo '{"tool_input":{"command":"cd /tmp && oc delete pod x"}}' | python3 .codex/hooks/guard.py; echo $?
   ```

4. Ask Codex to run `oc -n my-dev delete pod does-not-exist`. The hook should block it. Then disable the hook in `/hooks` and ask again. This time the cluster should answer `Forbidden`.
5. Take the list of approvals from chapter 2. Which are gone? For each one left, decide whether to widen the profile or keep the prompt.

**Done when** a delete is stopped by the hook, would still fail with the hook turned off, and Codex cannot read your admin kubeconfig.
