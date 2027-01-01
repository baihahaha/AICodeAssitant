# 2. Models, accounts and self-hosting

## The logic

With most coding agents you choose a plan. Here you choose three things separately:

1. **The model**, which decides quality.
2. **Who runs it and where**, which decides who sees your code.
3. **How you pay**, which decides what you may use it for.

Start with the second one. If your code may not leave the company, only self-hosting or an approved provider remains, and the other choices get simple.

## Accounts

`/auth` offers these. The Qwen Account login and the subscriptions were not tested here.

| Option | Good for | Watch out |
|---|---|---|
| Qwen Account | Personal use with a Plus or Pro subscription | Not for your own applications |
| Token Plan or Coding Plan | Regular interactive use at a fixed price | **For interactive coding tools only.** The terms do not allow scripts, CI or application backends |
| Standard API key, pay as you go | Everything in this course | Costs follow use, so set a budget |
| Custom provider | Another vendor, a company gateway or your own server | You must check that tool calls work |

**For this course you need a standard key or your own server.** Chapter 8 runs in a pipeline and chapter 9 is an application, so a plan does not cover them.

There are also two separate platforms: [QwenCloud](https://docs.qwencloud.com/) for international customers and a Chinese one. Accounts and keys do not move between them.

## Where your code goes

Each prompt contains the files the agent has read. On QwenCloud, two settings decide where it is processed:

- **Region:** Singapore, Frankfurt, Tokyo, Virginia, Hong Kong or Beijing. The region is part of the URL, and a key works in one region only.
- **Scope:** which data centers may do the work. `Global` may use any of them, including mainland China. `EU`, `US`, `Japan` or `International` (outside mainland China) are narrower.

**The trap:** a default workspace in Frankfurt, Hong Kong, Tokyo or Virginia has `Global` scope. Choosing Frankfurt does not by itself keep the data in the EU. Create a workspace with the narrow scope, because [the scope cannot be changed later](https://docs.qwencloud.com/developer-guides/getting-started/regions).

Alibaba Cloud [states](https://www.alibabacloud.com/help/en/model-studio/privacy-notice) that it does not train on API data, and that prompts are kept for up to 30 days by default. Zero retention is [possible for some models](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy). For a model that is not on that list, normal retention applies without a warning. The terms for individual subscriptions are different, so read them separately.

This is a summary, not legal advice. Get approval for the exact combination: platform, region, scope and model.

## Choosing a model

International prices per million tokens, input / output:

| Model | Price | Use it for |
|---|---|---|
| `qwen4-max` | $1.50 / $4.50 | Design, debugging, the main session |
| `qwen3.8-flash` | $0.15 / $0.47 | Search, summaries, routine work |
| `qwen4-35b-a3b` | $0.06 / $0.36 | Routine work, and the app in chapter 9. **The same model is open-weight** |

Prices change, so check the [current list](https://docs.qwencloud.com/developer-guides/getting-started/model-prices). Do not choose from benchmarks. The evals in chapter 9 tell you more about your own task.

Set a main model and a fast one in `~/.qwen/settings.json`. Merge this with what you have from chapter 1:

```json
{
  "security": { "auth": { "selectedType": "openai" } },
  "model": { "name": "qwen4-max" },
  "fastModel": "qwen3.8-flash",
  "modelProviders": {
    "openai": [
      {
        "id": "qwen4-max",
        "envKey": "QWENCLOUD_API_KEY",
        "baseUrl": "https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1"
      },
      {
        "id": "qwen3.8-flash",
        "envKey": "QWENCLOUD_API_KEY",
        "baseUrl": "https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1"
      }
    ]
  }
}
```

`envKey` is the *name* of an environment variable, never the key itself. This example uses Singapore, so change the region to yours.

`/model` switches the main model, `/model --fast` the fast one, and `/effort` how long the model thinks. Remember that the fast model also reads your code, so it needs the same approval.

**Tested:** commands the agent runs can read your environment, including this key. Use a separate key with a low budget for the agent.

## Self-hosting

The reason to self-host is **control, not price**. A GPU at $2 per hour costs about $1,440 a month. At $0.36 per million, that buys about 4 billion output tokens from the hosted version of the same model.

It is worth it when:

- the code or the logs may not go to any outside provider, or
- you already have idle GPUs, or a whole team keeps one busy.

It is not worth it for one developer who wants to save money, or if you need the quality of `qwen4-max`, which is not open.

What it realistically needs:

| Model | Licence | Hardware |
|---|---|---|
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Apache 2.0 | One data center GPU such as an H100. The 8-bit version takes about 40 GB of GPU memory and 20 GB of system memory for the weights, plus room for the context |
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 | About 31 GB for the 8-bit weights, so two 32 GB consumer cards |
| The largest open Qwen models | Qwen's own licence, read it | A multi-GPU server or several |

A coding agent is a hard case for a small server. Each request carries tool definitions, instructions and file contents, so plan for long contexts, and for several requests at once when subagents run. A model that fits only with a short context will load, then fail in real sessions.

Start it with vLLM, following the [official recipe](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B):

```sh
vllm serve Qwen/Qwen4-35B-A3B-FP8 \
  --served-model-name qwen4-35b-a3b --trust-remote-code \
  --max-model-len auto --enable-prefix-caching \
  --enable-auto-tool-choice --tool-call-parser qwen4 --reasoning-parser qwen4 \
  --api-key "$VLLM_API_KEY"
```

This is a shortened version, and **it was not run**: no GPU was available. The recipe has more flags for speed and memory. At the time of writing Qwen4 needs a nightly vLLM or the `vllm/vllm-openai:qwen4` image.

`--trust-remote-code` runs Python code from the model repository. Pin a revision you have reviewed, and do not give this server access to anything else.

The two parser flags are the ones people forget. Without them the model writes its tool calls as plain text, and the agent does nothing.

Then add the server as another entry in `modelProviders`:

```json
{
  "id": "qwen4-35b-a3b",
  "envKey": "VLLM_API_KEY",
  "baseUrl": "http://localhost:8000/v1",
  "capabilities": { "reasoning": { "profile": "qwen-chat-template" } },
  "generationConfig": { "contextWindowSize": 262144 }
}
```

Set `contextWindowSize` to the `max_model_len` that your server reports at `/v1/models`. If it is too high, long sessions fail before Qwen Code compacts them.

**Tested:** `capabilities` belongs at the top level of the entry. Inside `generationConfig` it is ignored without an error.

**Self-hosting is only private if everything uses it.** Check that `fastModel` is not still a hosted model, turn usage statistics off, and look for MCP servers that call outside services.

## Can this endpoint drive an agent?

"OpenAI-compatible" often means that chat works. An agent needs more. Save this as `scripts/check_endpoint.py`:

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["openai>=1.60,<3"]
# ///
"""Can this endpoint drive an agent? Needs LLM_BASE_URL, LLM_API_KEY and LLM_MODEL."""
import json
import os
import sys

from openai import OpenAI

llm = OpenAI(base_url=os.environ["LLM_BASE_URL"], api_key=os.environ["LLM_API_KEY"], timeout=180, max_retries=0)
TOOLS = [{"type": "function", "function": {
    "name": "get_pod_logs", "description": "Read the log of one pod. previous=true reads the crashed container.",
    "parameters": {"type": "object", "additionalProperties": False, "required": ["pod", "previous"],
                   "properties": {"pod": {"type": "string"}, "previous": {"type": "boolean"}}}}}]
ASK = [{"role": "user", "content": "Use the tool to read the log of the crashed container in pod shop-1."}]


def ask(messages, **kw):
    kw = {"max_completion_tokens": 4000, "tools": TOOLS, **kw}
    return llm.chat.completions.create(model=os.environ["LLM_MODEL"], messages=messages, **kw)


def check_call(name, arguments, finish, text):
    assert name == "get_pod_logs", f"no tool call. The text was: {text[:120]!r}"
    args = json.loads(arguments)
    assert args == {"pod": "shop-1", "previous": True}, f"wrong arguments or types: {args}"
    assert finish == "tool_calls", f"finish_reason is {finish!r}"
    assert "<tool_call" not in text and "<think" not in text, "raw tags in the text: wrong parser"


def plain():
    c = ask(ASK).choices[0]
    f = c.message.tool_calls[0].function if c.message.tool_calls else None
    check_call(f and f.name, f and f.arguments, c.finish_reason, c.message.content or "")


def streamed():
    name, arguments, finish, text = "", "", None, ""
    for chunk in ask(ASK, stream=True):
        for c in chunk.choices:
            finish, text = c.finish_reason or finish, text + (c.delta.content or "")
            for t in c.delta.tool_calls or []:
                name, arguments = name + (t.function.name or ""), arguments + (t.function.arguments or "")
    check_call(name, arguments, finish, text)


def round_trip():
    m = ask(ASK).choices[0].message.model_dump(exclude_none=True)
    assert m.get("tool_calls"), "no tool call to answer"
    kept = [k for k in ("reasoning_content", "reasoning") if m.get(k)]
    answers = [{"role": "tool", "tool_call_id": c["id"], "content": "FATAL: cannot reach db-7:5432"}
               for c in m["tool_calls"]]
    c = ask([*ASK, m, *answers]).choices[0]
    assert "db-7" in (c.message.content or ""), f"the tool result was not used: {(c.message.content or '')[:120]!r}"
    return f"reasoning field: {kept[0] if kept else 'none'}"


def cut_off():
    c = ask([{"role": "user", "content": "Count from 1 to 500 in words."}], max_completion_tokens=30).choices[0]
    assert c.finish_reason == "length", f"a cut-off reply says finish_reason={c.finish_reason!r}"


failed = 0
for check in (plain, streamed, round_trip, cut_off):
    try:
        print(f"ok    {check.__name__}  {check() or ''}".rstrip())
    except Exception as e:
        failed += 1
        print(f"FAIL  {check.__name__}  {type(e).__name__}: {str(e)[:300]}")
sys.exit(failed > 0)
```

| Check | If it fails |
|---|---|
| `plain` | No or wrong tool parser, or arguments of the wrong type |
| `streamed` | The parser works only without streaming. OpsPilot would work, but Qwen Code always streams |
| `round_trip` | The server rejects its own reasoning field, or the model ignores tool results |
| `cut_off` | You cannot tell a finished answer from half of one |

**Tested** against scripted servers: a correct one passes, and a server with no parser, a streaming bug, text instead of booleans, or a wrong finish reason each fails the right check. It has not been run against a live Qwen model.

A few notes about vLLM:

- It returns the reasoning as [`reasoning`](https://docs.vllm.ai/en/latest/features/reasoning_outputs/), while QwenCloud uses `reasoning_content`. Code that looks for only one of them loses it silently.
- It does not force arguments to match your schema unless a tool sets `strict: true` or the server uses `--tool-strict-level`. See [tool calling](https://docs.vllm.ai/en/latest/features/tool_calling/).

## Practice

1. Write down, in two lines, which provider, region, scope and model you may use for this course, and who approved it. A throwaway repo makes this easy.
2. Configure your main and fast models. Start `qwen` and check `/model`.
3. Save the script and run it against your endpoint:

   ```sh
   export LLM_BASE_URL=https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1
   export LLM_MODEL=qwen4-35b-a3b
   read -rs LLM_API_KEY && export LLM_API_KEY
   uv run scripts/check_endpoint.py
   ```

4. If you have another server, such as a gateway or a local model, run it there too. Compare which checks fail, not only whether one does.
5. Run it five times. An endpoint that passes four out of five will interrupt you all day.

**Done when** the script passes five times in a row, and you can name every company whose servers see your code.
