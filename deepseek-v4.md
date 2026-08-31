## Introduction & Model Overview

DeepSeek V4 is the current generation of DeepSeek's open-weight model family, engineered for agentic coding, tool use, and long-horizon reasoning. All models ship under the MIT licence with open weights, a 1M-token context window, and thinking mode enabled by default.

### The V4 Family

```python
DEEPSEEK_V4_MODELS = {
    "deepseek-v4-pro": {
        "backend": "DeepSeek-V4-Pro-0813",
        "status": "GA 2026-08-13",
        "architecture": "MoE, 1.6T total / 49B active params",
        "role": "Flagship — hardest agentic and coding workloads",
    },
    "deepseek-v4-flash": {
        "backend": "DeepSeek-V4-Flash-0731",
        "status": "Official release 2026-07-31 (after public beta)",
        "architecture": "MoE, 284B total / 13B active params",
        "role": "Fast, high-volume daily driver",
    },
    "deepseek-v4-flash-vision-exp": {
        "status": "Experimental, 2026-08-21",
        "architecture": "Flash + multimodal image input",
        "role": "Experimental vision workloads",
    },
}
```

### Release Timeline

- **2026-04-24**: V4 Preview
- **2026-07-31**: V4-Flash official release (post-beta)
- **2026-08-13**: V4-Pro GA
- **2026-08-21**: V4-Flash-Vision-Exp (experimental)

### What Does NOT Exist (Common Confusion)

- **DeepSeek-R2 has never shipped.** The V4 family replaced the wait for R2. Do not prompt-engineer around a hypothetical R2.
- **There is no current "coder" model.** `deepseek-coder` was merged into V2.5 back in September 2024 — V4-Pro and V4-Flash *are* the coding models now.
- **Legacy aliases are gone.** `deepseek-chat` and `deepseek-reasoner` were discontinued on 2026-07-24. During the transition they pointed to V4-Flash non-thinking and thinking respectively.
- **Previous generation (legacy)**: DeepSeek-V3.2 (2025-12-01) and R1-0528 (2025-05-28).

### Architecture & Specs

```python
V4_PLATFORM_SPECS = {
    "architecture": "Mixture-of-Experts",
    "attention": "Hybrid: Compressed Sparse Attention + Heavily Compressed Attention",
    "optimizer": "Muon",
    "pretraining_tokens": "32T+",
    "context_window": "1M tokens (all three models)",
    "max_output": "384K tokens",
    "licence": "MIT, open weights",
    "thinking_mode": "Supported on both text models, ON by default (effort=high)",
}
```

### Agentic Benchmarks (GA V4-Pro)

| Benchmark | Score |
|-----------|-------|
| Terminal Bench 2.1 | 87.9 |
| DeepSWE | 62.7 |
| Toolathlon-Verified | 74.1 |
| HLE (with tools) | 60.0 |

An official **"DeepSeek Harness"** agent framework is available in developer preview.

---

## Core Configuration Parameters

### Thinking Mode

Thinking mode is **enabled by default** on both text models, with default effort `high`. It is toggleable per request.

```python
# OpenAI format — toggle via extra_body in the OpenAI SDK
THINKING_ON = {"thinking": {"type": "enabled"}}
THINKING_OFF = {"thinking": {"type": "disabled"}}

# Effort levels (three real levels; medium/xhigh map to high)
REASONING_EFFORTS = ["low", "high", "max"]

# Anthropic-compatible format
ANTHROPIC_REASONING = {"reasoning": {"effort": "none" | "low" | "high" | "max"}}
```

**Vendor guidance on effort selection:**

```python
EFFORT_GUIDE = {
    "low":  "Simple tasks — classification, lookups, routine transforms",
    "high": "Daily agent work — the default; coding, tool use, analysis",
    "max":  "Hardest scenarios — deep debugging, competition maths, novel design",
}
```

**Critical behaviour notes:**

1. In thinking mode, `temperature`, `top_p`, `presence_penalty`, and `frequency_penalty` are **accepted but silently IGNORED** — no error is returned. Do not assume your sampling settings are in effect.
2. If the request carries `tools`, you **MUST pass `reasoning_content` back** in all subsequent requests, or the API returns **400**. Without `tools`, prior chain-of-thought is ignored.
3. For **Think Max** mode, use a context window of **at least 384K tokens**.
4. **FIM completion** works in **non-thinking mode only**.

### Sampling Recommendations

```python
# Default
DEFAULT_TEMPERATURE = 1.0

# Non-thinking use-case table (official guidance)
NON_THINKING_TEMPERATURES = {
    "coding_math": 0.0,
    "data_cleaning_analysis": 1.0,
    "general_conversation": 1.3,
    "translation": 1.3,
    "creative_writing_poetry": 1.5,
}

# Local deployment
LOCAL_DEPLOYMENT = {"temperature": 1.0, "top_p": 1.0}

# DeepSeek's own benchmark harness (max effort)
BENCHMARK_HARNESS = {"temperature": 1.0, "top_p": 0.95}
```

### Output Length

```python
MAX_OUTPUT_TOKENS = 384_000  # generous ceiling for full modules and long traces
CONTEXT_WINDOW = 1_000_000   # all three models
```

---

## Prompting Principles

### 1. Use the Effort Knob, Not Prompt Scaffolding

The single most important V4 behaviour change: **pick `reasoning_effort` per task complexity instead of writing elaborate "think step by step" scaffolding.** The thinking system already plans; your prompt should state the goal and constraints, not choreograph the reasoning.

**Before (V3-era habit):**
```xml
<instructions>
Let's think step by step. First analyse the problem, then break it into
sub-problems, then solve each one carefully, then verify your answer...
</instructions>
```

**After (V4 style):**
```python
# Just raise the effort and state the goal plainly
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    extra_body={"thinking": {"type": "enabled"}},
    reasoning_effort="max",
    messages=[{"role": "user", "content": GOAL_AND_CONSTRAINTS}],
)
```

### 2. Use Non-Thinking Mode for Fast, Routine, Low-Risk Work

Thinking mode costs latency and tokens. For high-volume routine tasks, disable it and tune temperature per the non-thinking table above.

```python
ROUTER = {
    "classification_extraction": {"thinking": "disabled", "temperature": 0.0},
    "daily_agent_coding":        {"thinking": "enabled",  "effort": "high"},
    "hardest_reasoning":         {"thinking": "enabled",  "effort": "max"},
}
```

### 3. Goal-Oriented Prompts Still Apply

With reasoning handled by the effort knob, the prompt itself should carry goals, constraints, and success criteria:

```xml
<goal>
Refactor the payment module to support idempotent retries.
</goal>

<constraints>
- No breaking changes to the public API
- All existing tests must pass
- Use the existing retry utility in utils/backoff.py
</constraints>

<success_criteria>
- Duplicate charge attempts are deduplicated by idempotency key
- New unit tests cover the retry paths
</success_criteria>
```

### 4. Tool-Call Loops: Echo the FULL Assistant Message

When running an agentic loop with tools, append the full assistant message — `content` + `reasoning_content` + `tool_calls` — **verbatim** to the message history. Dropping `reasoning_content` after a tool call returns a 400.

```python
messages.append({
    "role": "assistant",
    "content": msg.content,
    "reasoning_content": msg.reasoning_content,  # REQUIRED when tools are in play
    "tool_calls": msg.tool_calls,
})
```

### 5. Native JSON Output

JSON output is native on all V4 models — prefer the API-level enforcement over prompt-level pleading:

```python
response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": "Extract the invoice fields."}],
    response_format={"type": "json_object"},
)
```

---

## Practical API Integration

### 1. OpenAI-Compatible Client (with Thinking Toggle)

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url="https://api.deepseek.com",
)

# Thinking on (default), max effort
resp = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": prompt}],
    extra_body={"thinking": {"type": "enabled"}},
    reasoning_effort="max",
)

# Thinking off, deterministic coding temperature
resp = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": prompt}],
    extra_body={"thinking": {"type": "disabled"}},
    temperature=0.0,
)
```

### 2. Agentic Tool-Call Loop (Thinking Mode)

```python
def agent_loop(client, user_task, tools, max_turns=20):
    messages = [{"role": "user", "content": user_task}]

    for _ in range(max_turns):
        resp = client.chat.completions.create(
            model="deepseek-v4-pro",
            messages=messages,
            tools=tools,
            extra_body={"thinking": {"type": "enabled"}},
        )
        msg = resp.choices[0].message

        # Append the FULL assistant message verbatim — content,
        # reasoning_content AND tool_calls — or the next request 400s.
        messages.append({
            "role": "assistant",
            "content": msg.content,
            "reasoning_content": msg.reasoning_content,
            "tool_calls": msg.tool_calls,
        })

        if not msg.tool_calls:
            return msg.content

        for call in msg.tool_calls:
            result = execute_tool(call.function.name, call.function.arguments)
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result,
            })

    raise RuntimeError("Max turns exceeded")
```

### 3. Anthropic-Compatible Endpoint

```python
# For Claude-Code-style tooling; reasoning effort uses Anthropic vocabulary
client = anthropic.Anthropic(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url="https://api.deepseek.com/anthropic",
)

resp = client.messages.create(
    model="deepseek-v4-pro",
    max_tokens=8192,
    reasoning={"effort": "high"},  # none | low | high | max
    messages=[{"role": "user", "content": prompt}],
)
```

### 4. Responses API

The OpenAI **Responses API** is supported (adapted for Codex), including the thinking toggle and effort levels — useful when porting Codex-style harnesses to DeepSeek.

### 5. Prefix & FIM Completion

```python
PREFIX_AND_FIM = {
    "chat_prefix_completion": "Supported — steer the start of the assistant turn",
    "fim_completion": "Supported — NON-THINKING MODE ONLY (fill-in-the-middle)",
}
```

---

## Pricing, Limits & Cost Optimisation

Per 1M tokens, effective 2026-08-16. **Off-peak is 50% of peak.** Peak hours: **01:00–04:00 and 06:00–10:00 UTC, Mon–Fri**.

| Model | Input (cache hit) | Input (cache miss) | Output |
|-------|-------------------|--------------------|--------|
| V4-Flash | $0.014 / $0.007 | $0.44 / $0.22 | $1.32 / $0.66 |
| V4-Pro | $0.044 / $0.022 | $1.32 / $0.66 | $3.96 / $1.98 |
| V4-Flash-Vision-Exp | same as Flash | same as Flash | same as Flash |

*(Values shown as peak / off-peak.)*

```python
CONCURRENCY_LIMITS = {
    "deepseek-v4-flash": 2500,
    "deepseek-v4-pro": 500,
    "deepseek-v4-flash-vision-exp": 2500,
}
```

**Cost optimisation levers:**

1. **Cache hits are ~30× cheaper** than misses on Flash ($0.014 vs $0.44 peak) — keep stable prefixes (system prompts, tool definitions) identical across requests.
2. **Batch at off-peak** for 50% off — schedule bulk jobs outside 01:00–04:00 / 06:00–10:00 UTC Mon–Fri.
3. **Route by effort and model**: Flash at `low`/`disabled` thinking for routine volume; Pro at `max` only where benchmarks justify it.
4. **Ignore stale pricing articles**: third-party quotes of "Flash $0.14/$0.28" reflect the earlier flat launch price, not current rates.

---

## Migration & Deployment Guidance

### Migrating from Legacy Aliases

```python
MODEL_MIGRATION = {
    "deepseek-chat":     "deepseek-v4-flash (thinking disabled)",
    "deepseek-reasoner": "deepseek-v4-flash (thinking enabled) — or deepseek-v4-pro",
}
```

**Behaviour changes to audit when migrating:**

1. **Parameter suppression**: in thinking mode, `temperature` / `top_p` / penalty parameters no longer apply. Code that relied on them for determinism must switch to non-thinking mode.
2. **Thinking is now the default** — requests that previously hit `deepseek-chat` will now think (and bill reasoning tokens) unless you explicitly disable it.
3. **Tool loops must round-trip `reasoning_content`** or fail with 400.

### Self-Hosting (Open Weights)

- Weights are MIT-licensed and downloadable (see the DeepSeek-V4-Pro Hugging Face model card).
- **No Jinja chat template is shipped.** Use the provided `encoding` Python scripts to serialise messages — hand-rolled or wrong serialisation measurably degrades output quality.
- Local sampling: `temperature=1.0, top_p=1.0`; benchmark harness: `temperature=1.0, top_p=0.95` at max effort.

---

## Conclusion

DeepSeek V4 consolidates the chat/reasoner/coder split into a single family where **the effort knob replaces prompt scaffolding** and thinking mode is the default. Master three things — per-task effort selection, verbatim `reasoning_content` round-trips in tool loops, and cache/off-peak cost discipline — and the family covers everything from high-volume Flash workloads to Pro's max-effort agentic coding.

### Checklist for Success

1. **Right model**: Flash for volume, Pro for the hardest agentic work, Vision-Exp only experimentally.
2. **Right effort**: `low` simple, `high` daily agents, `max` hardest — instead of "think step by step" prompting.
3. **Disable thinking deliberately** for fast, routine, low-risk work — and only then tune temperature.
4. **Round-trip `reasoning_content`** verbatim in every tool-call loop iteration.
5. **Don't trust sampling params in thinking mode** — they're silently ignored.
6. **Exploit caching and off-peak** — cache hits and off-peak hours are the biggest cost levers.
7. **Serialise correctly when self-hosting** — use the official `encoding` scripts, not a hand-written template.
8. **Migrate off legacy aliases** — `deepseek-chat` and `deepseek-reasoner` are discontinued; there is no R2 and no separate coder model.

## Sources

- https://api-docs.deepseek.com/ (docs home)
- https://api-docs.deepseek.com/quick_start/pricing
- https://api-docs.deepseek.com/guides/thinking_mode
- https://api-docs.deepseek.com/quick_start/parameter_settings
- https://api-docs.deepseek.com/updates/
- https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro (model card)
