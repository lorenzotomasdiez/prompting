## Introduction & Model Overview

Kimi K2.7 Code is Moonshot AI's coding-specialised refresh of the K2 family, released on 2026-06-12. It is a 1T-parameter Mixture-of-Experts model with 32B active parameters, open weights (Modified MIT licence), and a 256K context window. It improves on K2.6 by +21.8% on Moonshot's internal Kimi Code Bench v2 while consuming roughly 30% fewer thinking tokens.

**Important:** there is no general-purpose "Kimi K2.7". The only K2.7 model that exists is this coding-specialised variant. For general multimodal work, `kimi-k2.6` remains the current general-purpose model; K2.7 Code supersedes it for software engineering tasks.

### Key Capabilities
- **Agentic Coding**: Tuned for multi-step tool-use loops: reading files, running tests, editing code
- **Always-On Thinking**: Reasoning is permanently enabled; Preserved Thinking is mandatory and fixed to `"all"`
- **Efficient Reasoning**: ~30% fewer thinking tokens than K2.6 for equivalent tasks
- **Multimodal Input**: Accepts text, images, and video (e.g. screenshots of bugs, recordings of UI behaviour)
- **256K Context**: Large enough for substantial codebases and long agent trajectories
- **Open Weights**: Modified MIT licence; also served via Moonshot's API and third-party providers such as OpenRouter

### Model Identifiers
```python
MODEL_IDS = {
    "flagship": "kimi-k2.7-code",            # Peak coding capability
    "highspeed": "kimi-k2.7-code-highspeed", # Higher speed tier; trade peak capability for output speed
}
```

### When to Choose K2.7 Code
- Autonomous coding agents (edit → run → test → fix loops)
- Repository-scale refactoring and code comprehension
- Bug fixing from multimodal evidence (stack traces, screenshots, screen recordings)
- High-volume structured code generation and transformation
- Any workload previously on `kimi-k2.6` that is primarily coding

### Pricing (Approximate)
```python
PRICING_APPROX = {
    "input": "$0.66 per 1M tokens",   # OpenRouter listing
    "output": "$3.40 per 1M tokens",  # OpenRouter listing
    # Moonshot's official pricing table was mid-migration at time of writing;
    # treat these figures as approximate and verify before budgeting.
}
```

---

## Core Configuration Parameters

K2.7 Code differs from most models in that several parameters are **fixed** and must not be overridden.

### Fixed Thinking Configuration
Thinking is always on. Do not attempt to disable it.

```json
{
  "model": "kimi-k2.7-code",
  "thinking": { "type": "enabled" },
  "thinking.keep": "all"
}
```

- `thinking.type` is fixed to `"enabled"` — unlike K2.6, there is no `"disabled"` option.
- Preserved Thinking (`thinking.keep`) is fixed to `"all"` — every assistant message's `reasoning_content` must be returned to the model in multi-turn conversations (see the Preserved Thinking section below).

### Locked Sampling Parameters
Sampling parameters are locked by the provider. Sending `temperature`, `top_p`, or similar sampling controls will produce an API **error**.

```python
# DO NOT send these — the request will fail:
FORBIDDEN_PARAMS = ["temperature", "top_p"]  # sampling is fixed server-side

# You steer output via prompting and tool/schema design, not sampling knobs.
```

### Token Limits
`max_tokens` is deprecated across the Moonshot API. Use `max_completion_tokens`.

```python
response = client.chat.completions.create(
    model="kimi-k2.7-code",
    messages=messages,
    max_completion_tokens=16384,  # NOT max_tokens
)
```

### Configuration Reference
```python
K27_CODE_CONFIG = {
    "model": "kimi-k2.7-code",
    "context_window": 256_000,
    "thinking": {"type": "enabled"},   # fixed; cannot be disabled
    "thinking_keep": "all",            # fixed; Preserved Thinking mandatory
    "sampling": "locked (do not send temperature/top_p)",
    "token_limit_param": "max_completion_tokens",
    "input_modalities": ["text", "image", "video"],
    "streaming": True,
    "tool_calling": True,
    "structured_output": True,         # json_schema with strict: true
    "json_mode": True,                 # prefer Structured Output
    "partial_mode": True,              # assistant-message prefill
    "prompt_caching": "automatic (>256 token prefixes)",
    "prompt_cache_key": "supported (set for agent sessions)",
}
```

---

## Preserved Thinking (Mandatory)

This is the single most important integration rule for K2.7 Code. Because Preserved Thinking is fixed to `"all"`, you **must** return complete assistant messages — including their `reasoning_content` — in every subsequent request of a multi-turn tool-call loop. If you strip reasoning, the model loses its working context and agent quality degrades sharply.

### The Rule
```python
# WRONG — reasoning stripped, model loses context:
messages.append({
    "role": "assistant",
    "content": msg.content,
    "tool_calls": msg.tool_calls,
})

# CORRECT — return the message object verbatim, reasoning included:
messages.append(msg)  # includes reasoning_content + tool_calls + content
```

### Full Multi-Turn Tool-Call Loop
```python
from openai import OpenAI

client = OpenAI(
    api_key=MOONSHOT_API_KEY,
    base_url="https://api.moonshot.ai/v1",
)

def run_coding_agent(user_task, tools, tool_impls, max_turns=25):
    messages = [
        {"role": "system", "content": "You are an expert coding agent."},
        {"role": "user", "content": user_task},
    ]

    for turn in range(max_turns):
        response = client.chat.completions.create(
            model="kimi-k2.7-code",
            messages=messages,
            tools=tools,
            # Force a tool call on the FIRST agent turn so the model
            # starts by gathering information rather than guessing:
            tool_choice="required" if turn == 0 else "auto",
            max_completion_tokens=16384,
            prompt_cache_key="my-agent-session",  # see caching section
        )
        msg = response.choices[0].message

        # Preserved Thinking: append the COMPLETE message, verbatim.
        messages.append(msg)

        if not msg.tool_calls:
            return msg.content

        # One role="tool" message per tool_call_id — never batch results.
        for call in msg.tool_calls:
            result = tool_impls[call.function.name](
                **json.loads(call.function.arguments)
            )
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": str(result),
            })
```

### Why It Matters
```python
PRESERVED_THINKING_FAILURE_MODES = {
    "stripped_reasoning": "Model re-derives (or forgets) earlier analysis; loops or contradicts itself",
    "merged_tool_results": "Multiple results in one tool message breaks the call/result pairing",
    "first_turn_without_required": "Model may answer from assumption instead of inspecting the code first",
}
```

---

## Prompt Engineering Principles for Coding

### 1. Goal-Oriented Task Specification
K2.7 Code plans well; give it the goal, constraints, and acceptance criteria rather than a step list.

```
GOAL: Migrate the authentication module from Flask-Login to JWT.

CONSTRAINTS:
- Keep the public API of auth.py unchanged
- All existing tests must pass without modification
- No new third-party dependencies

SUCCESS CRITERIA:
- pytest suite green
- Token expiry and refresh handled
- README updated with the new flow
```

### 2. Multimodal Debugging
Use image/video input for UI and runtime evidence.

```
[Image: screenshot of the broken layout]
[Video: 15s recording of the crash on button click]

The attached screenshot shows the expected layout; the video shows the actual
behaviour. Diagnose the root cause in the frontend code and propose a fix.
```

### 3. XML Delimiters for Large Contexts
Within the 256K window, separate artefacts clearly.

```xml
<codebase>
    <file path="src/auth.py">...</file>
    <file path="src/middleware.py">...</file>
</codebase>

<requirements>
    Add rate limiting to the login endpoint.
</requirements>

<output_format>
    Return a unified diff for each modified file.
</output_format>
```

### 4. Output Contract Up Front
Coding agents benefit from an explicit contract on how results are returned (diffs, full files, or structured edits).

```python
OUTPUT_CONTRACT = """
<output_rules>
- Return complete files, not fragments, when more than 5 lines change
- Use unified diff format for smaller edits
- Never invent file paths; only reference files you have read via tools
- After editing, run the test suite and report the result verbatim
</output_rules>
"""
```

### Anti-Patterns
```python
K27_ANTI_PATTERNS = {
    "sampling_tuning": {
        "bad": "Trying temperature=0.0 for 'deterministic code'",
        "good": "Sampling is locked; get determinism from schemas and explicit contracts",
    },
    "thinking_disabled_habit": {
        "bad": "Reusing K2.6 configs with thinking disabled for speed",
        "good": "Thinking is always on; use kimi-k2.7-code-highspeed if latency matters",
    },
    "reasoning_stripping": {
        "bad": "Dropping reasoning_content to save input tokens",
        "good": "Return full assistant messages; rely on prompt caching for cost",
    },
    "guessing_over_tools": {
        "bad": "Letting the model answer about a codebase it hasn't read",
        "good": "tool_choice='required' on turn 1 forces inspection first",
    },
}
```

---

## Structured Output & Tool Calling

### Structured Output (Preferred)
Prefer Structured Output over legacy JSON mode. Define a `json_schema` with `strict: true`, and parse only `message.content` — the reasoning lives in `reasoning_content`, the answer in `content`.

```python
response = client.chat.completions.create(
    model="kimi-k2.7-code",
    messages=messages,
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "code_review",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "summary": {"type": "string"},
                    "issues": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "file": {"type": "string"},
                                "line": {"type": "integer"},
                                "severity": {"type": "string", "enum": ["low", "medium", "high"]},
                                "description": {"type": "string"},
                            },
                            "required": ["file", "severity", "description"],
                        },
                    },
                },
                "required": ["summary", "issues"],
            },
        },
    },
)

review = json.loads(response.choices[0].message.content)  # parse content only
```

### Tool Definitions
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
    },
    {
        "type": "function",
        "function": {
            "name": "run_tests",
            "description": "Run the test suite, optionally filtered by pattern",
            "parameters": {
                "type": "object",
                "properties": {"pattern": {"type": "string"}},
            },
        },
    },
]
```

### Partial Mode (Prefill)
Use an assistant-message prefill to force the response to begin in a specific shape (e.g. opening a JSON object or a code fence).

```python
messages.append({"role": "assistant", "content": "```python\n", "partial": True})
```

---

## Performance & Cost Optimisation

### 1. Automatic Prompt Caching
Prefixes longer than 256 tokens are cached automatically. Structure prompts so the stable, expensive content (system prompt, repository context, tool definitions) comes first and the variable turn content comes last.

```python
# Cache-friendly ordering:
# [system prompt] [tool definitions] [repo context] ... [latest user/tool message]
```

### 2. prompt_cache_key for Agent Sessions
Always set `prompt_cache_key` for coding-agent sessions so the trajectory of a session hits the same cache.

```python
client.chat.completions.create(
    model="kimi-k2.7-code",
    messages=messages,
    prompt_cache_key=f"agent-session-{session_id}",
)
```

### 3. Choosing the Highspeed Variant
Use `kimi-k2.7-code-highspeed` when output speed matters more than peak capability — interactive pair-programming, autocomplete-style workloads, or latency-sensitive CI checks. Use the flagship `kimi-k2.7-code` for hard, multi-step agentic tasks.

```python
VARIANT_SELECTION = {
    "kimi-k2.7-code": "Deep refactors, multi-step debugging, peak-quality generation",
    "kimi-k2.7-code-highspeed": "Interactive loops, quick edits, latency-sensitive tooling",
}
```

### 4. Streaming
Stream for interactive tools so reasoning and output surface progressively.

```python
stream = client.chat.completions.create(
    model="kimi-k2.7-code",
    messages=messages,
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta
    # delta.reasoning_content carries the thinking stream;
    # delta.content carries the visible answer.
```

### 5. Predicted Outputs
When you already know most of the response (e.g. a file being lightly edited), pass the expected content as a prediction to cut output latency and cost.

### 6. kimi-for-coding Alias
K2.7 Code is the engine behind the `kimi-for-coding` model alias used by the Kimi Code subscription; the alias auto-upgrades as new coding models ship. For subscription and CLI details, see the dedicated `kimi-code.md` guide in this repository.

---

## Migration Guide

### From `kimi-k2.6`
K2.6 (2026-04-21) is the 1T MoE general multimodal model with *optional* thinking (`thinking: {"type": "enabled"/"disabled"}`) and Preserved Thinking via `thinking.keep: "all"`. For coding workloads, migrate to K2.7 Code:

```python
MIGRATION_K26_TO_K27 = [
    "Remove any thinking.type='disabled' usage — thinking is always on",
    "thinking.keep is fixed to 'all'; stop sending it explicitly if you configured it",
    "Remove temperature/top_p from requests — sampling is now locked and errors",
    "Rename max_tokens → max_completion_tokens (applies API-wide)",
    "Keep returning reasoning_content in multi-turn loops — now mandatory, not optional",
]
```

### From `kimi-k2.5`
K2.5 (2026-01-27) was the first natively multimodal K2 model. It still exists but is superseded for coding; the same migration steps as above apply.

### From `moonshot-v1`
The legacy `moonshot-v1` series (8k/32k/128k context) sunsets on 2026-08-31. Any remaining traffic should move to `kimi-k2.7-code` (coding) or `kimi-k2.6` (general).

```python
LEGACY_SUNSET = {
    "moonshot-v1-8k": "sunsets 2026-08-31",
    "moonshot-v1-32k": "sunsets 2026-08-31",
    "moonshot-v1-128k": "sunsets 2026-08-31",
}
```

---

## Conclusion

Kimi K2.7 Code is a purpose-built coding engine: always-on thinking, mandatory Preserved Thinking, locked sampling, and a 256K window. Success with it is less about tuning parameters — most are fixed — and more about disciplined agent-loop engineering: preserve reasoning verbatim, force tool use on turn one, one tool message per call, cache aggressively, and pick the right speed variant.

### Checklist for Success
1. **Never send sampling parameters** — temperature/top_p are locked and will error.
2. **Return complete assistant messages** — `reasoning_content` included, every turn.
3. **Use `tool_choice="required"` on the first agent turn** — inspect before answering.
4. **Emit one `role="tool"` message per `tool_call_id`** — never merge results.
5. **Use `max_completion_tokens`, not `max_tokens`** — the latter is deprecated.
6. **Prefer Structured Output (`json_schema`, `strict: true`)** over JSON mode; parse only `message.content`.
7. **Set `prompt_cache_key` on every coding-agent session** — cache hits drive cost down.
8. **Choose the variant deliberately** — `kimi-k2.7-code` for depth, `-highspeed` for speed.
9. **Migrate off K2.6/K2.5 for coding, and off `moonshot-v1` entirely before its 2026-08-31 sunset.**

---

## Sources

- Moonshot AI Platform — Model list: https://platform.moonshot.ai/docs/guide/model-list
- Moonshot AI Platform — Chat API reference: https://platform.moonshot.ai/docs/api/chat
- MarkTechPost — Kimi K2.7 Code launch coverage (2026-06-12): https://www.marktechpost.com
- Vertu — K2.7 Code coverage: https://www.vertu.com
- OpenRouter — Moonshot AI model listings (approximate pricing): https://openrouter.ai/moonshotai
