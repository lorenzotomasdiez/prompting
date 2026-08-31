## Introduction & Model Overview

Kimi K3 (API ID `kimi-k3`) is Moonshot AI's flagship open-weight model, released on 2026-07-16 with open weights landing on Hugging Face around July 27. It is the world's first open 3T-class model — 2.8 trillion total parameters built on a Stable LatentMoE architecture (16 of 896 experts active, ~104B activated parameters), using Kimi Delta Attention (KDA) plus Attention Residuals, with MXFP4-quantised weights. K3 is positioned squarely at long-horizon coding and Claude Code-style agentic workloads, and ships as the default model on the Moonshot AI platform.

### Key Capabilities
- **Long-Horizon Agentic Coding**: Designed for multi-step, tool-driven coding agents that hold state over many turns
- **1M Token Context**: 1,048,576-token context window for entire repositories and long agent trajectories
- **Always-On Thinking**: Reasoning is permanently enabled and cannot be disabled; controlled via `reasoning_effort` (`low` / `high` / `max`, default `max`)
- **Multimodal Input**: Text, image, and video input (images up to 4K, video up to 1080p)
- **Massive Output Budget**: 131,072 output tokens by default, up to the full 1M window via `max_completion_tokens`
- **Agent-Native API**: Dynamic tool loading, Predicted Outputs, Partial Mode (assistant prefill), Structured Output, and automatic prompt caching

### When to Choose Kimi K3
- Claude Code-style autonomous coding agents with long tool-call loops
- Repository-scale analysis and refactoring (up to 1M tokens of context)
- Very long single-response generation (large file rewrites, full document synthesis)
- Agent sessions that benefit from prompt caching keyed by session/task ID
- Cost-sensitive deployments of a frontier-class open model

```python
KIMI_K3_MODEL_CARD = {
    "model_id": "kimi-k3",                 # Default model on Moonshot AI platform
    "released": "2026-07-16",              # Open weights on HF ~2026-07-27
    "architecture": "Stable LatentMoE",    # 16 of 896 experts active
    "total_params": "2.8T",                # First open 3T-class model
    "activated_params": "~104B",           # Per forward pass
    "attention": "Kimi Delta Attention (KDA) + Attention Residuals",
    "weights": "MXFP4",
    "context_window": 1_048_576,           # 1M tokens
    "max_output_default": 131_072,         # Up to 1M via max_completion_tokens
    "thinking": "always-on",               # Cannot be disabled
    "input_modalities": ["text", "image", "video"],
    "pricing_input_cached": "$0.30 / 1M tokens",
    "pricing_input_uncached": "$3.00 / 1M tokens",
    "pricing_output": "$15.00 / 1M tokens",
}
```

---

## Core Configuration Parameters

K3 breaks from the usual chat-completion conventions: the sampling parameters are **fixed**, thinking is **always on**, and the old `max_tokens` field is deprecated. Getting these right is the difference between a working integration and a stream of API errors.

### Fixed Sampling Parameters — Do NOT Send

The following parameters are pinned by the platform. Sending any of them produces an **error** — omit them entirely from your requests.

```python
FIXED_SAMPLING_PARAMS = {
    "temperature": 1.0,        # FIXED — omit (error if sent)
    "top_p": 0.95,             # FIXED — omit (error if sent)
    "n": 1,                    # FIXED — omit (error if sent)
    "presence_penalty": 0,     # FIXED — omit (error if sent)
    "frequency_penalty": 0,    # FIXED — omit (error if sent)
}

# WRONG — will error:
# client.chat.completions.create(model="kimi-k3", temperature=0.2, ...)

# RIGHT — no sampling params at all:
# client.chat.completions.create(model="kimi-k3", messages=messages, ...)
```

### Reasoning Effort (Always-On Thinking)

Thinking cannot be disabled on K3. Instead of a per-model thinking toggle, `reasoning_effort` is a **top-level request field** that controls how much the model thinks.

```python
REASONING_EFFORT_LEVELS = {
    "low": "Fastest responses; still reasons, but lightly. Use when "
           "always-on thinking is too slow for your latency budget.",
    "high": "Substantial reasoning; middle ground for non-trivial tasks.",
    "max": "DEFAULT. Deepest reasoning; best for long-horizon coding "
           "and agentic planning. Highest latency and output-token cost.",
}

# Chain-of-thought CANNOT be turned off — the only lever is effort.
```

```python
response = client.chat.completions.create(
    model="kimi-k3",
    reasoning_effort="low",   # top-level field: "low" | "high" | "max"
    messages=messages,
    max_completion_tokens=8192,
)
```

### Output Length Control

`max_tokens` is **deprecated** — use `max_completion_tokens`. Rate limits are computed from `max_completion_tokens`, not from actual usage, so size it honestly rather than padding it.

```python
OUTPUT_TOKEN_BUDGETS = {
    "quick_answer": 2_048,
    "code_function": 8_192,
    "full_module": 32_768,
    "long_document": 131_072,       # Platform default ceiling
    "extreme_generation": 1_048_576, # Maximum — whole-window output
}
```

### Stop Sequences and Logprobs

```python
STOP_AND_LOGPROBS = {
    "stop": "Up to 5 strings, each <= 32 bytes",   # e.g. stop=["```", "<END>"]
    "logprobs": True,          # Available
    "top_logprobs": "0-20",    # Integer range
}
```

### Access and Rate Limits
- A minimum **$1 top-up** is required before API access.
- Rate limits scale with your **cumulative top-up tier**.
- Rate-limit consumption is calculated from **`max_completion_tokens`, not actual usage** — an oversized budget burns quota even on short responses.

---

## Prompting Principles for Always-On Thinking

Because K3 always reasons before it answers, the core prompting discipline is managing `reasoning_content` correctly — Moonshot calls this **Preserved Thinking**.

### 1. Preserved Thinking: Return COMPLETE Assistant Messages

In multi-turn and tool-call loops, you must append the **entire** assistant message — including `reasoning_content` — back into the conversation history. If you keep only `content`, the model loses its reasoning context and quality degrades on subsequent turns.

```python
# WRONG — strips the reasoning trace:
messages.append({"role": "assistant", "content": response.choices[0].message.content})

# RIGHT — preserve the complete message object:
assistant_message = response.choices[0].message
messages.append(assistant_message)  # includes reasoning_content + tool_calls
```

### 2. Parse `content`, Never `reasoning_content`

`reasoning_content` is context for the model, not output for your application. Structured data, user-facing text, and tool arguments all live in `message.content`.

```python
def extract_answer(message):
    """Only message.content is parseable output."""
    return message.content  # NEVER parse message.reasoning_content
```

### 3. Clear Instructions Plus Representative Examples

The official guidance is blunt: *clear instructions plus representative examples are the most effective way to get stable outputs.* Even with always-on thinking, show the model the shape you want.

```xml
<task>
Classify the pull request as: feature, bugfix, refactor, or docs.
</task>

<examples>
<example>
Input: "Fix null pointer in auth middleware when token expires"
Output: {"category": "bugfix", "confidence": 0.98}
</example>
<example>
Input: "Add dark mode toggle to settings page"
Output: {"category": "feature", "confidence": 0.97}
</example>
</examples>

<input>
Migrate database layer from raw SQL to SQLAlchemy ORM
</input>
```

### 4. Set Effort to Match the Turn

Within one agent, different turns deserve different effort. Deep planning turns want `max`; simple formatting or routing turns want `low`.

```python
def call_k3(messages, effort="max", **kwargs):
    return client.chat.completions.create(
        model="kimi-k3",
        messages=messages,
        reasoning_effort=effort,   # "low" for fast routing, "max" for planning
        **kwargs,
    )
```

---

## Structured Output and JSON

K3 offers three levels of output structuring. Prefer the strictest one that fits.

### 1. Structured Output (Preferred): `json_schema` with `strict: true`

```python
response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": "Extract the invoice details."}],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "invoice",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "vendor": {"type": "string"},
                    "total": {"type": "number"},
                    "currency": {"type": "string"},
                    "line_items": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "description": {"type": "string"},
                                "amount": {"type": "number"},
                            },
                            "required": ["description", "amount"],
                        },
                    },
                },
                "required": ["vendor", "total", "currency", "line_items"],
            },
        },
    },
)
invoice = json.loads(response.choices[0].message.content)  # parse content only
```

### 2. JSON Mode: `json_object` (Describe the Schema Yourself)

With plain `json_object` the model guarantees valid JSON but knows nothing about your schema — you **must** describe it in the prompt.

```python
response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{
        "role": "user",
        "content": (
            "Extract the invoice details. Return JSON with exactly these keys: "
            "vendor (string), total (number), currency (string), "
            "line_items (array of {description: string, amount: number})."
        ),
    }],
    response_format={"type": "json_object"},
)
```

### 3. Partial Mode (Assistant Prefill)

Partial Mode continues from an assistant prefill (`partial: true`). Do **not** combine Partial Mode with `json_object` — if you need JSON, either prefill the opening `{` or use Structured Output instead.

```python
# Prefill the opening brace to steer the model into JSON output:
response = client.chat.completions.create(
    model="kimi-k3",
    messages=[
        {"role": "user", "content": "Extract the invoice as JSON."},
        {"role": "assistant", "content": "{", "partial": True},
    ],
)
raw = "{" + response.choices[0].message.content
```

---

## Tool Calling and Agentic Patterns

K3 is built for agent loops, and the API encodes several conventions you should follow exactly.

### 1. Force a Tool Call on the First Turn

Set `tool_choice="required"` on the first agent turn to guarantee at least one tool call; afterwards, `auto` lets the model decide.

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read the contents of a file in the repository",
            "parameters": {
                "type": "object",
                "properties": {"path": {"type": "string"}},
                "required": ["path"],
            },
        },
    }
]

response = client.chat.completions.create(
    model="kimi-k3",
    messages=messages,
    tools=tools,
    tool_choice="required",   # First turn: force >= 1 tool call
    # tool_choice accepts: "auto" | "none" | "required" | a specific tool
)
```

### 2. Append One `tool` Message per `tool_call_id`

Each tool call in the assistant message must be answered by exactly one `role="tool"` message carrying the matching `tool_call_id`.

```python
assistant_message = response.choices[0].message
messages.append(assistant_message)  # complete message — Preserved Thinking

for tool_call in assistant_message.tool_calls:
    result = dispatch_tool(tool_call.function.name,
                           json.loads(tool_call.function.arguments))
    messages.append({
        "role": "tool",
        "tool_call_id": tool_call.id,   # one tool message per tool_call_id
        "content": result,
    })
```

### 3. Dynamic Tool Loading (New in K3)

K3 can receive tools **mid-conversation** via a `system` message carrying `tools`. Use this to load capabilities on demand instead of front-loading every schema into the initial prompt — it keeps the stable prefix small and cache-friendly.

```python
# Mid-conversation: inject a new tool set as a system message
messages.append({
    "role": "system",
    "content": "Additional tools are now available for the test-writing phase.",
    "tools": [TEST_RUNNER_TOOL, COVERAGE_TOOL],
})
```

### 4. A Complete Agent Loop

```python
def run_agent(goal, tools, max_turns=40):
    messages = [
        {"role": "system", "content": "You are an autonomous coding agent."},
        {"role": "user", "content": goal},
    ]
    for turn in range(max_turns):
        response = client.chat.completions.create(
            model="kimi-k3",
            messages=messages,
            tools=tools,
            tool_choice="required" if turn == 0 else "auto",
            reasoning_effort="max",
            max_completion_tokens=32768,
            prompt_cache_key=SESSION_ID,   # see caching section
        )
        msg = response.choices[0].message
        messages.append(msg)  # COMPLETE message: content + reasoning_content + tool_calls

        if not msg.tool_calls:
            return msg.content  # agent finished

        for tc in msg.tool_calls:
            result = dispatch_tool(tc.function.name, json.loads(tc.function.arguments))
            messages.append({"role": "tool", "tool_call_id": tc.id, "content": result})
    raise RuntimeError("Agent exceeded max turns")
```

---

## Context Caching and Cost Optimisation

Caching is where K3's economics are won or lost: cached input is **$0.30/1M** versus **$3.00/1M** uncached — a 10x difference. Pricing is flat, with no context-length tiers.

### 1. Keep Long Prefixes Stable

Automatic prompt caching kicks in for any prompt prefix longer than **256 tokens**. Caching is prefix-based, so anything that mutates early in the prompt (timestamps, random IDs, reordered docs) invalidates the cache for everything after it.

```python
# Cache-friendly: static system prompt + docs FIRST, volatile turn data LAST
messages = [
    {"role": "system", "content": LONG_STATIC_AGENT_INSTRUCTIONS},  # stable prefix
    {"role": "user", "content": f"{REPO_CONTEXT}\n\n{current_question}"},
]
```

### 2. Always Set `prompt_cache_key` for Agents

`prompt_cache_key` ties cache reuse to a session or task ID. It is **required for Kimi Code Plan integrations** and recommended for any multi-turn agent.

```python
response = client.chat.completions.create(
    model="kimi-k3",
    messages=messages,
    prompt_cache_key=session_id,   # session/task id — required for Kimi Code Plan
    max_completion_tokens=16384,
)
```

### 3. Predicted Outputs for Small Edits

When the response largely repeats known text (e.g. a file with a small patch), pass the expected content as `prediction` to cut latency and output cost.

```python
response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": f"Rename `getData` to `fetchData`:\n\n{file_text}"}],
    prediction={"type": "content", "content": file_text},
)
```

### 4. Cost Awareness

```python
K3_PRICING = {
    "cached_input": 0.30,     # $ per 1M tokens — 10x cheaper
    "uncached_input": 3.00,   # $ per 1M tokens
    "output": 15.00,          # $ per 1M tokens — includes thinking tokens
}

# Always-on thinking means output bills include reasoning tokens.
# Lower reasoning_effort where possible, and remember rate limits are
# computed from max_completion_tokens — do not over-provision it.
```

---

## Practical API Integration

### Minimal Setup

```python
from openai import OpenAI

client = OpenAI(
    api_key=MOONSHOT_API_KEY,        # min $1 top-up required for access
    base_url="https://api.moonshot.ai/v1",
)

response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": "Explain Kimi Delta Attention in one paragraph."}],
    reasoning_effort="low",          # top-level field, default "max"
    max_completion_tokens=4096,      # NOT max_tokens (deprecated)
    # NO temperature / top_p / penalties — they are fixed and rejected if sent
)
print(response.choices[0].message.content)
```

### Streaming (SSE)

```python
stream = client.chat.completions.create(
    model="kimi-k3",
    messages=messages,
    stream=True,
    max_completion_tokens=8192,
)
for chunk in stream:
    delta = chunk.choices[0].delta
    # delta.reasoning_content streams the thinking trace (log, don't parse)
    if getattr(delta, "content", None):
        print(delta.content, end="", flush=True)
```

### Multimodal Input (Images and Video)

Vision input has one hard constraint: **no public image URLs**. Provide images as base64 data or upload them first and reference `ms://<file_id>`. Images are supported up to 4K resolution, video up to 1080p.

```python
import base64

image_b64 = base64.b64encode(open("screenshot.png", "rb").read()).decode()

response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Describe the UI bug visible in this screenshot."},
            {"type": "image_url",
             "image_url": {"url": f"data:image/png;base64,{image_b64}"}},
            # Or, after a file upload: {"url": "ms://<file_id>"}
            # Public https:// image URLs are NOT supported.
        ],
    }],
    max_completion_tokens=4096,
)
```

---

## Migration Guide

### From Kimi K2 (or standard chat models) to K3

```python
MIGRATION_RULES = {
    "sampling_params": "REMOVE temperature, top_p, n, presence_penalty, "
                       "frequency_penalty — fixed on K3, error if sent",
    "max_tokens": "DEPRECATED — rename to max_completion_tokens",
    "thinking": "Cannot be disabled. Replace old thinking toggles with "
                "reasoning_effort: 'low' | 'high' | 'max' (default 'max')",
    "latency": "If always-on thinking is too slow, first try "
               "reasoning_effort='low'; do NOT try to disable CoT",
    "speed_critical": "Use kimi-k2.7-code-highspeed when speed matters "
                      "more than K3 capability",
    "history": "Return COMPLETE assistant messages incl. reasoning_content "
               "— stripping it breaks multi-turn reasoning",
    "vision": "No public image URLs — base64 or ms://<file_id> only",
    "json": "Prefer json_schema (strict: true) over json_object; never "
            "combine json_object with Partial Mode",
    "caching": "Set prompt_cache_key per agent session (required for "
               "Kimi Code Plan integrations)",
    "web_search": "The built-in web_search tool is being revamped — "
                  "not recommended; bring your own retrieval tool",
}
```

### Common Integration Errors

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Sending `temperature=0` | API error | Omit all sampling params |
| Sending `max_tokens` | Deprecated field | Use `max_completion_tokens` |
| Stripping `reasoning_content` from history | Degraded multi-turn quality | Append complete assistant messages |
| Parsing `reasoning_content` as output | Broken JSON / wrong data | Parse `message.content` only |
| `json_object` + Partial Mode | Unreliable output | Prefill `{` or use `json_schema` |
| Public image URL | Input rejection | Base64 or `ms://<file_id>` |
| Oversized `max_completion_tokens` | Quota burn | Rate limits meter the budget, not usage |

---

## Conclusion

Kimi K3 is an agent-first model: always-on thinking, a 1M-token window, dynamic tool loading, and a fixed sampling surface mean the prompting craft shifts away from parameter tuning toward **context hygiene** — preserved reasoning, stable prefixes, keyed caching, and strict structured outputs. Build your loop around those four habits and K3's 3T-class capability does the rest.

### Checklist for Success
1. **Omit fixed params**: Never send `temperature`, `top_p`, `n`, or penalties — K3 rejects them.
2. **Control effort, not on/off**: Use `reasoning_effort` (`low` for speed, `max` for hard turns); CoT cannot be disabled.
3. **Preserve thinking**: Always append complete assistant messages including `reasoning_content` in multi-turn loops.
4. **Structure strictly**: Prefer `json_schema` with `strict: true`; parse `message.content` only; never mix Partial Mode with `json_object`.
5. **Force the first tool call**: `tool_choice="required"` on turn one; one `role="tool"` message per `tool_call_id`.
6. **Cache deliberately**: Stable long prefixes (>256 tokens) and a `prompt_cache_key` per agent session.
7. **Budget honestly**: Rate limits and cost scale with `max_completion_tokens` — request what you need, not the ceiling.
8. **Feed vision correctly**: Base64 or `ms://<file_id>` — never public image URLs.
9. **Fall back for speed**: Use `kimi-k2.7-code-highspeed` when latency outranks capability.

## Sources

- https://platform.kimi.ai/docs/guide/kimi-k3-quickstart
- https://platform.moonshot.ai/docs/api/chat
- https://platform.moonshot.ai/docs/pricing/chat-k3
- https://platform.moonshot.ai/docs/introduction
