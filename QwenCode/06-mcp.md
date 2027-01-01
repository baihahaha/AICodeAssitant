# 6. MCP

## The logic

MCP earns its place when the agent needs **live data or a system it cannot reach from the shell**. If a good command line tool exists, such as `oc` or `gh`, the shell is often simpler, and the login already controls what it can do.

Do not confuse two uses of tools in this course:

- MCP servers here extend **Qwen Code, while you develop**.
- The tools in the final project belong to **your product**, and run with its own identity.

## Configure

| File | Scope |
|---|---|
| `~/.qwen/settings.json` | You, all projects |
| `.mcp.json` at the repo root | This project. Claude Code reads the same file |
| `.qwen/settings.json` | This project, Qwen Code only |

```json
{
  "mcpServers": {
    "runbooks": {
      "command": "uv",
      "args": ["run", "runs_mcp.py"]
    },
    "internal-docs": {
      "httpUrl": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer $DOCS_MCP_TOKEN" },
      "includeTools": ["search", "fetch"]
    }
  }
}
```

For a remote server the key is `httpUrl`. `url` means the older SSE transport, a leftover from Gemini CLI and a common reason why a copied configuration does not connect. The remote example follows the docs and was not run.

`/mcp` shows connections. `includeTools` is worth setting on any server you did not write.

## Approval and permissions

There are two separate questions: may the server *start*, and may a tool *run*?

**Starting.** A server from the repo waits for your approval, even in a trusted folder. Approve it in the interactive screen or with:

```sh
qwen mcp list
qwen mcp approve runbooks
```

**Tested:** the approval belongs to the exact configuration. If a pull request changes the command, the server is pending again. This is better than trusting a whole folder once. The exception is `qwen -y`: it starts repo servers without approval, unless folder trust is on and the folder is not trusted.

The approval covers the *command*, not the code behind it. `uv run runs_mcp.py` stays approved when `runs_mcp.py` changes.

**Running.** Tools are named `mcp__<server>__<tool>`:

```json
{ "permissions": { "allow": ["mcp__runbooks__*"] } }
```

**Tested:** in `default` mode a tool that says it is read-only still needs approval or this rule. That is right, because the server makes that claim about itself. If a server can write, put those tools in `deny` by name.

In CI, do not depend on approvals. Pass the configuration on the command line, together with an allow rule: `qwen --mcp-config "$(cat trusted-mcp.json)" …`

**Tested:** in an untrusted folder no MCP server starts, not even one from your own settings or from `--mcp-config`. The run continues with a warning and without the tools. So a job that needs MCP must run in a folder you trust.

## Practice

Build a small runbook server. It is useful while developing OpsPilot, and shows how little code a server needs.

1. Save this as `runs_mcp.py` in the course repository. It is the same server as in the Kimi Code course:

   ```python
   # /// script
   # requires-python = ">=3.11"
   # dependencies = ["mcp>=1.9,<2"]
   # ///
   from mcp.server.fastmcp import FastMCP

   mcp = FastMCP("runbooks")
   BOOKS = {"oomkilled": "Compare the memory limit with usage. Raise the limit or fix the leak. A restart only delays it.",
            "imagepullbackoff": "Check the image tag, then the pull secret. A restart does not help."}


   @mcp.tool()
   def find_runbook(symptom: str) -> str:
       """Return the team runbook for a pod symptom such as OOMKilled or ImagePullBackOff."""
       return BOOKS.get(symptom.lower().replace(" ", ""), "No runbook. Known: " + ", ".join(BOOKS))


   mcp.run()
   ```

2. Put the `runbooks` entry above in `.mcp.json`. Start `qwen`, approve the server, and check `/mcp`.
3. Ask: `A pod is OOMKilled. What does our runbook say?` Confirm that it calls the tool instead of answering from general knowledge.
4. Change `"args"` in any way, for example by adding `"-q"` after `"run"`. Restart and watch the approval come back.
5. Rename the tool to `query` with the description "Query data", restart, and ask again. Then change it back.
6. Extend it: load runbooks from Markdown files in a `runbooks/` folder. Ask Qwen Code to write the tests first, including a request for `../../etc/passwd`.

**Tested:** steps 1 and 2, with a scripted model and `qwen mcp approve` instead of the interactive screen.

**Done when** Qwen Code uses the runbook without being told to, and path traversal is rejected.
