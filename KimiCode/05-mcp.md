# 5. MCP

## The logic

MCP earns its place when the agent needs **live data or a system it cannot reach from the shell**. If a good command line tool exists, such as `oc` or `gh`, `Bash` is often simpler, and the login already controls what it can do.

Kimi loads MCP tools on demand. The model sees tool names first and fetches the full definition when it needs one, so adding a server costs little context. This makes tool names important: `find_runbook` can be found, `query` cannot.

Do not confuse two uses of tools in this course:

- MCP servers here extend **Kimi, while you develop**.
- The tools in the final project belong to **your product**, and run with its own identity.

## Configure

| File | Scope |
|---|---|
| `~/.kimi-code/mcp.json` | You, all projects |
| `.kimi-code/mcp.json` at the repo root | This project |

```json
{
  "mcpServers": {
    "runbooks": {
      "command": "uv",
      "args": ["run", "runs_mcp.py"]
    },
    "internal-docs": {
      "url": "https://mcp.example.com/mcp",
      "bearerTokenEnvVar": "DOCS_MCP_TOKEN",
      "enabledTools": ["search", "fetch"]
    }
  }
}
```

Use `/mcp` to check connections and `/mcp-config` to edit them. `enabledTools` is worth setting on any server you did not write.

## Permissions

Tools are named `mcp__<server>__<tool>`, and rules match on the name only, not the arguments:

```toml
[[permission.rules]]
decision = "allow"
pattern = "mcp__runbooks__*"
```

In `--yolo` mode every MCP call is approved automatically. If a server can write, deny those tools by name.

**Tested:** in a folder you have not trusted, `kimi -p` skips project MCP servers with only a warning. In CI, set `KIMI_CODE_TRUST_WORKSPACE=1` for repositories you control. Without it, the run succeeds but lacks your tools.

## Practice

Build a small runbook server. It is useful while developing OpsPilot, and shows how little code a server needs.

1. Save this as `runs_mcp.py` in the course repository:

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

2. Add the `runbooks` entry above to `.kimi-code/mcp.json`. Start `kimi`, trust the folder, and check `/mcp`.
3. Ask: `A pod is OOMKilled. What does our runbook say?` Confirm that it calls the tool instead of answering from general knowledge.
4. Rename the tool to `query` with the description "Query data", restart, and ask again. Then change it back.
5. Extend it: load runbooks from Markdown files in a `runbooks/` folder. Ask Kimi to write the tests first, including a request for `../../etc/passwd`.

**Done when** Kimi uses the runbook without being told to, and path traversal is rejected.
