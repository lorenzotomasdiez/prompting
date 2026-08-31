## Introduction & Model Overview

Kimi Code (also marketed as "Kimi for Coding") is Moonshot AI's coding **subscription/membership** — a flat-rate plan designed for agentic coding workloads, distinct from the metered pay-as-you-go Kimi API. It exposes both OpenAI-compatible and Anthropic-compatible endpoints, so it plugs directly into Claude Code, OpenCode, Codex, Cline, and other coding agents. Moonshot also ships the official open-source **Kimi Code CLI** (MIT licence, Node.js since mid-2026) as its reference terminal agent.

### Key Characteristics
- **Subscription, not metered**: usage is governed by request quotas per rolling window rather than per-token billing
- **Dual API compatibility**: OpenAI-compatible (`/coding/v1`) and Anthropic-compatible (`/coding/`) endpoints
- **Agent-first design**: tuned for multi-turn tool-call loops, long-horizon coding tasks, and prefix caching
- **Auto-upgrading alias**: `kimi-for-coding` tracks the best available coding model (currently Kimi K2.7 Code)
- **Preserved Thinking**: the underlying K2.7 Code model requires its reasoning content to be returned on every turn of a tool-call loop
- **Tiered plans**: free tier up to paid tiers (Adagio, Andante, Moderato, Allegretto) unlocking faster models and larger context

### Model Line-up

```python
KIMI_CODE_MODELS = {
    "kimi-for-coding": {
        "description": "Default coding model; alias auto-upgrades as models improve",
        "currently_maps_to": "Kimi K2.7 Code",
        "availability": "All tiers",
        "best_for": "General agentic coding, default choice"
    },
    "kimi-for-coding-highspeed": {
        "description": "Speed-optimised variant of the coding model",
        "speed": "~5-6x output speed (approximate)",
        "cost": "~3x credit burn (approximate)",
        "availability": "Allegretto tier or above",
        "best_for": "Interactive iteration loops where latency dominates"
    },
    "k3-256k": {
        "description": "Frontier model with 256K context",
        "availability": "Moderato tier or above",
        "best_for": "Hardest long-horizon tasks"
    },
    "k3": {
        "description": "Frontier model with 1M context",
        "cost": "~2x the quota cost of k3-256k (approximate)",
        "availability": "Allegretto tier or above",
        "best_for": "Hardest long-horizon tasks needing whole-repository context"
    }
}
```

### Membership Tiers

```python
KIMI_CODE_TIERS = {
    "Adagio":     "Free tier",
    "Andante":    "Entry paid tier",
    "Moderato":   "Unlocks k3-256k",
    "Allegretto": "Unlocks kimi-for-coding-highspeed and k3 (1M context); "
                  "~$39/month per third-party reporting (approximate)"
}
```

### Usage Limits (Approximate)

```python
USAGE_LIMITS = {
    "requests_per_window": "~300-1,200 per 5-hour rolling window (tier-dependent)",
    "concurrency": "Up to 30 concurrent requests",
    "output_speed": "~100 tok/s on the standard coding model"
}
```

> **Compliance note**: spoofing the client `User-Agent` header is a bannable violation. Always let your agent or SDK identify itself honestly.

---

## Core Configuration Parameters

### Endpoints

```python
ENDPOINTS = {
    "openai_compatible": "https://api.kimi.com/coding/v1",  # OpenAI SDK, Codex, Cline, OpenCode
    "anthropic_compatible": "https://api.kimi.com/coding/"  # Claude Code and Anthropic SDK-style agents
}
```

### Request Essentials

Beyond the standard OpenAI/Anthropic parameters, three configuration choices matter most on Kimi Code:

```python
KIMI_CODE_REQUEST_DEFAULTS = {
    "model": "kimi-for-coding",            # Or highspeed / k3 variants per tier
    "prompt_cache_key": "session-or-task-id",  # REQUIRED for Kimi Code Plan integrations
    "tool_choice": "required",             # On the FIRST agent turn, to force tool use
}
```

#### `prompt_cache_key` (Critical)
- **Required** for Kimi Code Plan integrations; strongly recommended for any multi-turn agent.
- Set it to a stable identifier for the session or task (e.g. a conversation UUID, ticket ID, or repository + branch pair).
- It routes requests sharing the same prefix to the same cache, maximising prefix cache hits and cutting both latency and quota burn.

#### `tool_choice="required"` on the First Turn
- Agentic loops that let the model answer in plain text on turn one tend to derail: the model narrates instead of acting.
- Forcing a tool call on the opening turn anchors the session in execution mode; subsequent turns can relax to `auto`.

#### Structured Output over JSON Mode
- Prefer **Structured Output** (schema-constrained responses) over free-form JSON mode wherever the client supports it — schema enforcement is materially more reliable for downstream parsing in agent pipelines.

---

## Prompting Principles for Agentic Coding

Kimi Code serves a model built for multi-turn tool loops. The prompting discipline below reflects how the quota and caching systems reward well-behaved agents.

### 1. Keep Long Prompt Prefixes Stable

Prefix caching only pays off when the head of the prompt is byte-identical across turns. Structure every request as **static prefix → dynamic tail**:

```xml
<system_prompt>
  <!-- STATIC: role, repo conventions, tool usage rules. Never edited mid-session. -->
</system_prompt>

<repo_context>
  <!-- STATIC within a session: file tree, key docs, style guide. -->
</repo_context>

<task>
  <!-- DYNAMIC: the current instruction. Goes at the END. -->
</task>
```

Anti-patterns that silently destroy cache hits:

```python
CACHE_KILLERS = {
    "timestamps_in_system_prompt": "An injected 'current time' changes the prefix every turn",
    "reordered_history": "Reordering earlier messages invalidates the shared prefix",
    "mid_prompt_mutations": "Editing repo context in place instead of appending a delta",
    "random_ids_in_headers": "Per-request UUIDs embedded in the prompt body"
}
```

### 2. Return Complete Assistant Messages with `reasoning_content`

**Preserved Thinking is mandatory** on the underlying K2.7 Code model. In a tool-call loop, every assistant message you send back must be the *complete* message the API returned — including its `reasoning_content` field — not a reconstructed summary.

```python
# WRONG: dropping the reasoning trace between turns
messages.append({
    "role": "assistant",
    "content": response.choices[0].message.content,   # reasoning_content lost
    "tool_calls": response.choices[0].message.tool_calls,
})

# RIGHT: pass the assistant message back verbatim
assistant_msg = response.choices[0].message
messages.append({
    "role": "assistant",
    "content": assistant_msg.content,
    "reasoning_content": assistant_msg.reasoning_content,  # MUST be preserved
    "tool_calls": assistant_msg.tool_calls,
})
```

Truncating or regenerating the reasoning degrades the model's continuity across long tool chains — treat the reasoning trace as part of the message contract.

### 3. Pick the Model for the Loop, Not the Task in the Abstract

```python
MODEL_SELECTION = {
    "interactive_iteration": {
        "model": "kimi-for-coding-highspeed",
        "why": "~5-6x output speed keeps human-in-the-loop edits snappy",
        "tradeoff": "~3x credit burn — budget accordingly"
    },
    "default_agentic_coding": {
        "model": "kimi-for-coding",
        "why": "Best balance of quality and quota; alias auto-upgrades"
    },
    "hardest_long_horizon": {
        "model": "k3 / k3-256k",
        "why": "Frontier capability for sprawling, multi-file refactors",
        "tradeoff": "k3 (1M context) costs ~2x the quota of k3-256k; "
                    "Moderato+ / Allegretto+ required"
    }
}
```

### 4. Goal-Oriented Task Framing

As with other frontier coding models, specify outcomes and constraints rather than micro-managing steps:

```text
GOAL: Migrate the payments module from Stripe SDK v7 to v9.

CONSTRAINTS:
- Preserve all existing public function signatures
- Update webhook signature verification to the new scheme
- Keep the test suite green throughout

SUCCESS CRITERIA:
- All tests in tests/payments/ pass
- No remaining imports of the legacy `stripe.v7` namespace
- Migration is split into reviewable commits
```

### 5. Structured Output for Machine-Read Answers

When the agent must return data (plans, classifications, patch manifests), declare a schema rather than asking for "valid JSON":

```json
{
  "type": "json_schema",
  "json_schema": {
    "name": "refactor_plan",
    "schema": {
      "type": "object",
      "properties": {
        "steps": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "file": { "type": "string" },
              "action": { "type": "string" },
              "risk": { "type": "string", "enum": ["low", "medium", "high"] }
            },
            "required": ["file", "action", "risk"]
          }
        }
      },
      "required": ["steps"]
    }
  }
}
```

---

## Practical API Integration

### 1. Claude Code via the Anthropic-Compatible Endpoint

Point Claude Code at Kimi Code with two environment variables:

```bash
export ANTHROPIC_BASE_URL="https://api.kimi.com/coding/"
export ANTHROPIC_AUTH_TOKEN="<your-kimi-code-api-key>"
```

Do **not** override `User-Agent` or spoof Claude Code's identity — that is a bannable violation. The subscription is explicitly intended for this integration.

### 2. OpenAI-Compatible Client (Python)

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.kimi.com/coding/v1",
    api_key=os.environ["KIMI_CODE_API_KEY"],
)

response = client.chat.completions.create(
    model="kimi-for-coding",
    messages=[
        {"role": "system", "content": "You are an expert Python engineer."},
        {"role": "user", "content": "Add retry logic with exponential backoff to the fetch_user() function."},
    ],
    extra_body={
        # REQUIRED for Kimi Code Plan integrations: stable session/task id
        "prompt_cache_key": "project-ares-issue-4821",
    },
)

print(response.choices[0].message.content)
```

### 3. Agentic Tool-Call Loop with Preserved Thinking

A minimal but correct loop honouring the three rules above (stable cache key, first-turn `tool_choice="required"`, verbatim assistant messages):

```python
import json
import os
import uuid
from openai import OpenAI

client = OpenAI(
    base_url="https://api.kimi.com/coding/v1",
    api_key=os.environ["KIMI_CODE_API_KEY"],
)

TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read a file from the repository",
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
            "name": "write_file",
            "description": "Write content to a file",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {"type": "string"},
                    "content": {"type": "string"},
                },
                "required": ["path", "content"],
            },
        },
    },
]

def run_agent(goal: str, dispatch_tool) -> str:
    session_id = str(uuid.uuid4())  # One stable key per agent session

    # Static prefix first, dynamic task last — keep the head cacheable.
    messages = [
        {
            "role": "system",
            "content": (
                "You are a senior software engineer. Work through the task "
                "using the provided tools. Never guess file contents; read them."
            ),
        },
        {"role": "user", "content": goal},
    ]

    first_turn = True
    while True:
        response = client.chat.completions.create(
            model="kimi-for-coding",
            messages=messages,
            tools=TOOLS,
            # Force tool use on the opening turn; relax afterwards.
            tool_choice="required" if first_turn else "auto",
            extra_body={"prompt_cache_key": session_id},
        )
        first_turn = False

        assistant_msg = response.choices[0].message

        # Preserved Thinking is mandatory: return the assistant message
        # verbatim, including reasoning_content.
        messages.append(
            {
                "role": "assistant",
                "content": assistant_msg.content,
                "reasoning_content": getattr(assistant_msg, "reasoning_content", None),
                "tool_calls": assistant_msg.tool_calls,
            }
        )

        if not assistant_msg.tool_calls:
            return assistant_msg.content  # Agent finished

        for call in assistant_msg.tool_calls:
            result = dispatch_tool(
                call.function.name,
                json.loads(call.function.arguments),
            )
            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": result,
                }
            )
```

### 4. Highspeed Variant for Interactive Loops

```python
response = client.chat.completions.create(
    model="kimi-for-coding-highspeed",  # Allegretto tier or above
    messages=messages,
    extra_body={"prompt_cache_key": session_id},
)
# ~5-6x faster output, ~3x credit burn (approximate):
# use for rapid edit-run-debug cycles, not bulk generation.
```

---

## Optimisation & Migration Guidance

### Squeezing the Most from the Quota

With ~300-1,200 requests per 5-hour rolling window (approximate, tier-dependent), each request is a budgeted resource:

```python
QUOTA_HYGIENE = {
    "batch_small_edits": "Group related micro-edits into one instruction instead of one request each",
    "cache_prefixes": "Stable prefix + prompt_cache_key turns repeated context into near-free turns",
    "right_size_context": "Send the files the task needs, not the whole repo, unless on k3 (1M)",
    "reserve_highspeed": "Highspeed burns ~3x credits — restrict it to interactive loops",
    "watch_concurrency": "Up to 30 concurrent requests allowed; parallelise independent subtasks deliberately"
}
```

### Migration Checklist (from a Metered Coding API)

1. **Swap the base URL** to the compatible endpoint for your client (`/coding/v1` or `/coding/`).
2. **Replace the model ID** with `kimi-for-coding` (or a tier-appropriate variant).
3. **Add `prompt_cache_key`** — required for Plan integrations; without it you lose prefix-cache economics.
4. **Preserve `reasoning_content`** in tool loops if your framework reconstructs assistant messages (many strip unknown fields — audit this).
5. **Force first-turn tool use** (`tool_choice="required"`) if your agent previously relied on prompts to coax tool calling.
6. **Re-budget**: quota windows and concurrency caps replace per-token cost math; measure requests-per-task, not tokens-per-task.
7. **Remove any `User-Agent` spoofing** your stack may have added to mimic other clients.

---

## Conclusion

Kimi Code is a subscription-shaped, agent-first offering: dual-compatible endpoints, an auto-upgrading coding alias, and quota mechanics that reward disciplined prompt engineering. The winning habits are stable cacheable prefixes keyed by `prompt_cache_key`, verbatim assistant turns carrying `reasoning_content` (Preserved Thinking is mandatory, not optional), forced tool use on the first turn, Structured Output for machine-read results, and deliberate model selection — highspeed for interactive loops, K3 for the hardest long-horizon work.

### Checklist for Success

1. **Set `prompt_cache_key`** on every request — required for Plan integrations, and the single biggest lever for latency and quota efficiency.
2. **Keep prompt prefixes byte-stable**; push dynamic content to the tail and never inject timestamps into the system prompt.
3. **Return complete assistant messages** including `reasoning_content` on every turn of a tool-call loop.
4. **Use `tool_choice="required"` on the first agent turn**, then relax to `auto`.
5. **Prefer Structured Output** (schema-constrained) over free-form JSON mode.
6. **Match model to loop**: `kimi-for-coding` by default, `-highspeed` for interactive iteration (Allegretto+, ~3x burn), `k3`/`k3-256k` for the hardest tasks (Moderato+/Allegretto+; 1M-context `k3` at ~2x quota).
7. **Budget the 5-hour rolling window** (~300-1,200 requests, approximate) and exploit the 30-request concurrency for independent subtasks.
8. **Never spoof the client `User-Agent`** — it is a bannable violation.

## Sources

- Kimi Code documentation: https://kimi.com/code/docs/en/
- Kimi Code membership guide: https://kimi.com/en/help/kimi-code/membership-guide
- Third-party tier pricing report: https://felloai.com/kimi-pricing
