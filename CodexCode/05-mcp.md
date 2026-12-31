# 5. MCP

## The logic

MCP earns its place when the agent needs **live data or a system it cannot reach from the shell**. If a good command line tool exists, such as `oc` or `gh`, the shell is often simpler, and it stays inside the sandbox.

That last point is special to Codex. **A local MCP server runs outside the sandbox.** **Tested:** with Codex in `read-only` mode, a tool in a local server still wrote a file. An MCP server is therefore a deliberate hole in the wall: useful when you want one narrow, reviewed way out, and risky if you did not read its code.

Do not confuse two uses of tools in this course:

- MCP servers here extend **Codex, while you develop**.
- The tools in the final project belong to **your product**, and run with its own identity.

## Configure

| File | Scope |
|---|---|
| `~/.codex/config.toml` | You, all projects |
| `.codex/config.toml` in the repo | This project, once you trust it |

It is TOML in the main config file, not a separate JSON file:

```toml
[mcp_servers.runbooks]
command = "uv"
args = ["run", "runs_mcp.py"]

[mcp_servers.internal-docs]
url = "https://mcp.example.com/mcp"
bearer_token_env_var = "DOCS_MCP_TOKEN"
enabled_tools = ["search", "fetch"]
```

`codex mcp add` writes the same entries for your user config, and `/mcp` shows what is connected. `enabled_tools` is worth setting on any server you did not write.

## Permissions

Codex decides whether to ask from what the tool says about itself. A tool marked `readOnlyHint` runs without a prompt. One marked destructive always needs approval. You can set the default for a server:

```toml
[mcp_servers.runbooks]
default_tools_approval_mode = "approve"     # never ask for this server's tools
```

The hint is a claim by the server's author, not a check. Trust it only for servers you wrote or read.

**Tested:** what happens in `codex exec`, where nobody can answer a prompt:

| Situation | Result |
|---|---|
| Project not trusted | The server is skipped with a warning, and the run continues without your tool |
| Trusted, tool has no hint | The call is cancelled |
| Trusted, `readOnlyHint` or `approve` | Works |

So an MCP tool can work on your laptop and fail in CI. For a repository you control, add `--trust`, and mark read-only tools as such.

## Practice

Build a small runbook server. It is useful while developing OpsPilot, and shows how little code a server needs.

1. Save this as `runs_mcp.py` in the course repository. The only change from the Kimi version is the annotation:

   ```python
   # /// script
   # requires-python = ">=3.11"
   # dependencies = ["mcp>=1.9,<2"]
   # ///
   from mcp.server.fastmcp import FastMCP

   mcp = FastMCP("runbooks")
   BOOKS = {"oomkilled": "Compare the memory limit with usage. Raise the limit or fix the leak. A restart only delays it.",
            "imagepullbackoff": "Check the image tag, then the pull secret. A restart does not help."}


   @mcp.tool(annotations={"readOnlyHint": True})
   def find_runbook(symptom: str) -> str:
       """Return the team runbook for a pod symptom such as OOMKilled or ImagePullBackOff."""
       return BOOKS.get(symptom.lower().replace(" ", ""), "No runbook. Known: " + ", ".join(BOOKS))


   mcp.run()
   ```

2. Add the `runbooks` entry above to `.codex/config.toml`. Start `codex`, trust the project, and check `/mcp`.
3. Ask: `A pod is OOMKilled. What does our runbook say?` Confirm that it calls the tool instead of answering from general knowledge.
4. Remove the annotation, restart, and ask again. Note the difference. Then put it back.
5. Extend it: load runbooks from Markdown files in a `runbooks/` folder. Ask Codex to write the tests first, including a request for `../../etc/passwd`. This matters more here than in Kimi, because the sandbox does not limit the server.

**Done when** Codex uses the runbook without being told to, and path traversal is rejected.
