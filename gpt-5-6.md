## Introduction & Model Overview

GPT-5.6 is OpenAI's newest generation of models, previewed on 2026-06-26 (limited API/Codex preview) and generally available since 2026-07-09 across the API, ChatGPT, and Codex. The family ships as three tiers that share a common architecture, context window, and tool surface — the trade-off between them is price/performance, not capability class.

### The GPT-5.6 Family

```python
GPT_5_6_FAMILY = {
    "gpt-5.6-sol": {
        "alias": "gpt-5.6",          # Default alias points to the flagship
        "role": "Flagship",
        "best_for": [
            "complex reasoning",
            "coding and large refactors",
            "deep research",
            "cybersecurity",
            "computer use / agentic workflows",
        ],
    },
    "gpt-5.6-terra": {
        "role": "Balanced",
        "positioning": "Roughly GPT-5.5 quality at lower cost",
        "best_for": ["general production workloads", "mid-complexity agents"],
    },
    "gpt-5.6-luna": {
        "role": "Cost-sensitive / high-volume",
        "best_for": [
            "bulk classification and extraction",
            "routing and triage",
            "Codex background/shadow helper tasks",  # Luna IS the Codex shadow model
        ],
    },
}
```

### Key Capabilities
- **Massive context**: 1.05M token context window, 128K max output tokens
- **Persisted reasoning**: reasoning state carries across turns by default (`reasoning.context: "all_turns"`)
- **Programmatic Tool Calling (PTC)**: the model writes JavaScript in a hosted runtime to orchestrate tool calls — ZDR-compatible
- **Multi-agent beta**: parallel subagents for decomposable work
- **Pro mode**: `reasoning.mode: "pro"` replaces separate `-pro` model slugs — more model work, single final answer
- **Explicit prompt caching**: cache writes billed at 1.25x input, cached reads discounted
- **Original-resolution vision**: `detail: "original"` for full-fidelity image input

### Model Specifications

```python
GPT_5_6_SPECS = {
    "context_window": 1_050_000,        # tokens
    "max_output_tokens": 128_000,
    "knowledge_cutoff": "2026-02-16",
    "input_modalities": ["text", "image"],
    "output_modalities": ["text"],
    "built_in_tools": [
        "Functions",
        "Web search",
        "File search",
        "Computer use",
    ],
    "structured_outputs": "Via Responses API",
    "image_detail_modes": "Use detail: 'original' for full resolution",
}
```

### Deprecated and Retired Models (check your integrations NOW)

GPT-5.6's launch came with an aggressive cleanup of the catalog. Plan migrations against these dates:

```python
DEPRECATION_TIMELINE = {
    "2026-07-23": [
        # Standalone -codex slugs are gone entirely
        "gpt-5-codex",
        "gpt-5.1-codex",
        "gpt-5.1-codex-max",
        "gpt-5.1-codex-mini",
        "gpt-5.2-codex",
        # Codex now runs GPT-5.6 tiers directly: codex -m gpt-5.6-sol
    ],
    "2026-08-26": [
        "Assistants API",  # Migrate to Responses + Conversations APIs
    ],
    "2026-08-31": [
        "gpt-5.4 / gpt-5.4-mini",  # Retired from Codex (ChatGPT sign-in)
    ],
    "2026-10-23": [
        # The o-series is frozen
        "o1", "o1-pro", "o3-mini", "o4-mini",
    ],
    "2026-12-11": [
        "o3-2025-04-16",
        "o3-pro-2025-06-10",
        # Replacement: gpt-5.6-sol with reasoning.mode "pro"
    ],
}

# One specialty model survives outside the 5.6 family:
SPECIALTY_MODELS = {
    "gpt-5.3-codex-spark": "Text-only research preview for near-instant "
                           "coding iteration. ChatGPT Pro only."
}
```

> **Note**: There is no GPT-6. A codename "Astra" has circulated in third-party sources as a possible successor, but treat this as unverified/low-confidence — OpenAI has announced nothing.

---

## Core Configuration Parameters

GPT-5.6 exposes a small set of first-class control knobs. Learn these before touching prompt text — several behaviours people used to prompt for (verbosity, persistence, caching) are now API parameters.

### Reasoning Effort

The primary quality/latency/cost dial. **`max` is new in 5.6** and replaces `xhigh` as the ceiling.

```python
REASONING_EFFORT_LEVELS = {
    "none":   "No reasoning tokens; fastest; ALSO the only effort level "
              "that accepts sampling params (temperature, top_p, ...)",
    "low":    "Light reasoning; good for simple transforms and chat",
    "medium": "DEFAULT (including in pro mode); solid for most tasks",
    "high":   "Heavy reasoning for complex coding/analysis",
    "xhigh":  "Former ceiling; still available",
    "max":    "NEW in 5.6 — the true ceiling for the hardest problems",
}
```

```python
# Example: Responses API request with explicit effort
response = client.responses.create(
    model="gpt-5.6-sol",
    reasoning={"effort": "high"},
    input="Refactor this module to eliminate the N+1 query pattern...",
)
```

### Reasoning Modes: Standard vs Pro

```python
REASONING_MODES = {
    "standard": "Default behaviour; iterative tool use and replies",
    "pro": {
        "how": "reasoning={'mode': 'pro'}",
        "what": "More model work per request; returns a single final answer; "
                "higher latency and cost",
        "replaces": "Separate -pro model slugs (o3-pro, gpt-5-pro style tiers)",
    },
}
```

```python
# Pro mode — enable it in the API, not in the prompt
response = client.responses.create(
    model="gpt-5.6-sol",
    reasoning={"effort": "medium", "mode": "pro"},
    input="Prove or refute: this consensus protocol is safe under ...",
)
```

**Do NOT prompt "think harder" or "reason step by step more carefully" for pro mode.** Keep the same outcome-focused prompt; the mode switch does the work.

### Persisted Reasoning Context

```python
REASONING_CONTEXT = {
    "all_turns":    "DEFAULT on GPT-5.6 — reasoning state persists across "
                    "turns of the conversation",
    "current_turn": "Behaviour of earlier models; reasoning is not carried "
                    "forward",
}
```

```python
response = client.responses.create(
    model="gpt-5.6-sol",
    reasoning={"effort": "medium", "context": "all_turns"},
    input="Let's continue the design review from earlier...",
)
```

### Text Verbosity — the Official Length Control

`text.verbosity` (low / medium / high) is the sanctioned way to set baseline output length. GPT-5.6 is more concise by default than its predecessors, so **remove blanket "be concise" instructions** from legacy prompts and set the baseline here instead.

```python
response = client.responses.create(
    model="gpt-5.6-sol",
    text={"verbosity": "low"},
    input="Summarise the incident report...",
)
```

### Sampling Parameters: `reasoning.effort: "none"` Only

Sampling params — `temperature`, `top_p`, `logprobs`, `frequency_penalty`, `presence_penalty` — are **only accepted at `reasoning.effort: "none"`**. Passing a non-default temperature at any other effort level is rejected with a 400 error.

```python
# This works
response = client.responses.create(
    model="gpt-5.6-luna",
    reasoning={"effort": "none"},
    temperature=0.2,
    input="Classify this support ticket...",
)

# This returns 400
response = client.responses.create(
    model="gpt-5.6-sol",
    reasoning={"effort": "medium"},
    temperature=0.7,   # REJECTED — non-default temperature with reasoning on
    input="...",
)
```

### Explicit Prompt Caching

`prompt_cache_options.mode` / `ttl` replaces the older `prompt_cache_retention` parameter. Cache writes are billed at **1.25x the input rate**; cached reads are discounted.

```python
response = client.responses.create(
    model="gpt-5.6-sol",
    prompt_cache_options={"mode": "write", "ttl": 3600},
    input=[{"role": "system", "content": LARGE_STATIC_CONTEXT},
           {"role": "user", "content": question}],
)
```

### Chat Completions API Caveat

Function tools combined with a reasoning effort setting are **rejected on `/v1/chat/completions`**. Use the Responses API, or drop to `reasoning.effort: "none"`. Codex is deprecating Chat Completions support entirely — treat Responses as the only future-proof surface.

---

## Prompting Principles for GPT-5.6

GPT-5.6 **reverses the GPT-4/5.4-era "over-prompting" pattern**. OpenAI's internal evals show leaner system prompts yield roughly **10-15% score gains and 41-66% token reduction**. Every rule below follows from that.

### 1. Write Leaner Prompts

- Remove repeated instructions and redundant examples.
- Expose only the tools relevant to the current task — a crowded tool list degrades routing.
- State each rule exactly once. Repetition now costs accuracy, not just tokens.

```text
# BAD (5.4-era over-prompting)
You are a coding assistant. Always write clean code. Remember to write
clean code. Before writing code, think about cleanliness. Never write
messy code. Here are 8 examples of clean code...

# GOOD (5.6-era lean)
You are a senior Python engineer. Produce production-ready code with
type hints and docstrings. Prefer stdlib over new dependencies.
```

### 2. Define Autonomy Boundaries Once, as a Compact Policy

Spell out what the agent may do unprompted versus what requires confirmation — **in one policy block**. Do not scatter "ask first" rules throughout the prompt; repetition causes spurious approval requests that stall agentic runs.

```text
<autonomy_policy>
Safe to do without asking: read files, run tests, search the web,
draft code changes in a working branch.
Requires confirmation: writing to main, deleting data, sending
external messages, spending money (API calls with per-call cost).
</autonomy_policy>
```

### 3. Replace "Be Concise" with `text.verbosity` + Task-Specific Length Rules

- Set the baseline with `text.verbosity`.
- In the prompt, specify what a short answer **must include** — verbosity alone doesn't guarantee completeness.
- Describe tone concretely ("direct, technical, no hedging") rather than abstractly ("be friendly").

```text
<answer_contract>
Answer in at most 3 sentences. The answer MUST include:
(1) the root cause, (2) the one-line fix, (3) the risk of the fix.
Tone: direct, technical, no hedging.
</answer_contract>
```

### 4. Pro Mode: Flip the Switch, Keep the Prompt

Enable pro mode in the API (`reasoning.mode: "pro"`) and keep the same outcome-focused prompt. Prompting "think harder" adds nothing and burns tokens.

### 5. Migration from 5.4/5.5: Start at Your Current Effort, Then Test One Level Lower

There is **no exact effort mapping** from earlier models. Keep your current reasoning effort as the baseline, then evaluate one level lower — many workloads hold quality at reduced effort on 5.6.

```python
MIGRATION_PLAYBOOK = [
    "1. Port the prompt VERBATIM; keep current effort as baseline",
    "2. Strip repeated instructions and 'be concise' blanket rules",
    "3. Move length control to text.verbosity",
    "4. Replace -pro slugs with reasoning.mode='pro' on Sol",
    "5. Eval at baseline effort, then one level lower; keep the cheaper "
    "    config if quality holds",
]
```

### 6. Programmatic Tool Calling: Give Task-Specific Routing Instructions

PTC lets the model write JavaScript in a hosted runtime to orchestrate tool calls (ZDR-compatible). It fails when given generic guidance like "use PTC efficiently" — instead specify the routing policy concretely:

```text
<ptc_policy>
Stage 1 (lookup): call search_docs and fetch_ticket in PARALLEL; never
  more than 2 rounds of lookup.
Stage 2 (synthesis): no tool calls; synthesise from stage-1 results.
Output schema for the runtime script:
  { "answer": string, "sources": string[] }
Stop after 6 tool calls total; on a tool error, retry once then abort
with partial results.
</ptc_policy>
```

---

## Agentic Patterns That Still Apply (from the GPT-5 Prompting Guide)

These predate 5.6 but remain measured best practice.

### Calibrate Agentic Eagerness

Combine `reasoning.effort` with explicit context-gathering and persistence blocks to tune how eagerly the agent explores versus commits.

```text
<context_gathering>
Search depth: stop after you can name the files that must change.
Do not read the entire repository before proposing a plan.
</context_gathering>

<persistence>
Keep going until the task is fully handled end-to-end. Do not return
to the user with a plan when you can execute it.
</persistence>
```

### Use Tool Preambles

Have the model briefly state what it's about to do before tool calls — it improves legibility of long agentic traces and surfaces bad plans early.

```text
<tool_preambles>
Before each tool call, output one short sentence: what you're calling
and why. After results return, one sentence on what you learned.
</tool_preambles>
```

### Chain Responses with `previous_response_id`

Passing `previous_response_id` lets the model see its prior reasoning state. On Tau-Bench retail this improved scores from **73.9% to 78.2%** — one of the few measured, reproducible prompting gains on record.

```python
first = client.responses.create(model="gpt-5.6-sol", input="Start the return workflow for order #4821.")
follow_up = client.responses.create(
    model="gpt-5.6-sol",
    previous_response_id=first.id,   # measured Tau-Bench gain: 73.9% -> 78.2%
    input="The customer now wants an exchange instead.",
)
```

### Eliminate Contradictory Instructions

Contradictions don't just confuse the model — they burn reasoning tokens as it tries to reconcile them. Audit legacy prompts for conflicts (e.g. "never ask questions" vs "confirm before acting") and resolve each into a single rule.

### Use GPT-5.x as Its Own Meta-Prompter

Ask the model to critique and rewrite your prompt for itself, then test the rewrite.

```text
Here is my current system prompt: <prompt>...</prompt>
Rewrite it for GPT-5.6: remove redundancy, state each rule once,
convert blanket style rules into text.verbosity recommendations,
and flag any contradictory instructions. Return only the rewritten prompt.
```

### XML-Structured Sections Improve Adherence

Wrap prompt sections in XML tags; 5.6 respects these boundaries well. Combined with the leanness principle: fewer, well-labelled sections.

```xml
<role>Senior security engineer reviewing authentication flows.</role>
<task>Identify exploitable weaknesses in the flow below.</task>
<constraints>Read-only analysis. No code changes.</constraints>
<output_format>Markdown table: vulnerability | severity | exploit sketch | fix</output_format>
```

---

## Practical Implementation

### Basic Responses API Call

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="gpt-5.6-sol",          # or alias "gpt-5.6"
    reasoning={"effort": "medium"},
    text={"verbosity": "medium"},
    input="Explain the trade-offs between optimistic and pessimistic locking.",
)
print(response.output_text)
```

### Tier Routing Across the Family

```python
class GPT56Router:
    """Route workloads to the cheapest tier that handles them."""

    TIERS = {
        "flagship":   "gpt-5.6-sol",    # complex reasoning, coding, research,
                                        # cybersecurity, computer use
        "balanced":   "gpt-5.6-terra",  # GPT-5.5 quality at lower cost
        "volume":     "gpt-5.6-luna",   # high-volume, cost-sensitive
    }

    def route(self, task_complexity: str) -> str:
        return {
            "simple":   self.TIERS["volume"],
            "moderate": self.TIERS["balanced"],
            "hard":     self.TIERS["flagship"],
        }[task_complexity]

    def classify(self, text: str) -> str:
        # Luna + effort none: cheap, fast, sampling params allowed
        return self.client.responses.create(
            model=self.TIERS["volume"],
            reasoning={"effort": "none"},
            text={"verbosity": "low"},
            input=f"Classify into one of [simple, moderate, hard]: {text}",
        ).output_text
```

### Structured Outputs via the Responses API

```python
response = client.responses.create(
    model="gpt-5.6-terra",
    text={
        "verbosity": "low",
        "format": {
            "type": "json_schema",
            "name": "incident_extraction",
            "schema": {
                "type": "object",
                "properties": {
                    "severity": {"type": "string", "enum": ["low", "medium", "high", "critical"]},
                    "services": {"type": "array", "items": {"type": "string"}},
                    "summary": {"type": "string"},
                },
                "required": ["severity", "services", "summary"],
            },
        },
    },
    input=f"Extract the incident details: {incident_text}",
)
```

### Vision at Original Resolution

```python
response = client.responses.create(
    model="gpt-5.6-sol",
    input=[{
        "role": "user",
        "content": [
            {"type": "input_text", "text": "Read every label on this dense schematic."},
            {
                "type": "input_image",
                "image_url": "https://example.com/schematic.png",
                "detail": "original",   # full-resolution fidelity
            },
        ],
    }],
)
```

### Codex with GPT-5.6 Tiers

Standalone `-codex` slugs are retired. Codex now takes GPT-5.6 tiers directly, with Luna acting as the background/shadow helper model:

```bash
codex -m gpt-5.6-sol       # flagship for interactive coding
codex -m gpt-5.6-terra     # balanced everyday driver
# (Luna runs the background/shadow passes automatically)
```

---

## Optimisation & Cost Management

### Pricing (per 1M tokens, after the 2026-07-30 cuts)

```python
PRICING = {  # USD per 1M tokens: (input, output)
    "gpt-5.6-sol":   (4.00, 20.00),
    "gpt-5.6-terra": (2.00, 12.00),
    "gpt-5.6-luna":  (0.20,  1.20),
}

CACHE_PRICING = {
    "cache_writes": "1.25x the tier's input rate",
    "cached_reads": "discounted vs standard input",
}

# Historical context (do NOT use for budgeting):
LAUNCH_PRICES = {"sol": (5.00, 30.00), "luna": (1.00, 6.00)}  # approximate
LEGACY_PRICES = {"gpt-5.5": (5.00, 30.00),
                 "gpt-5-pro": (30.00, 180.00)}  # -pro tiers now map to
                                                # reasoning.mode "pro" on Sol
                                                # at standard Sol rates
```

Key budgeting insight: pro-tier capability (formerly ~$30/$180 per 1M) is now available as `reasoning.mode: "pro"` on Sol at standard Sol rates ($4/$20) — an order-of-magnitude repricing of top-end reasoning.

### Cost Levers, in Order of Impact

1. **Tier routing** — Luna is 20x cheaper than Sol on input; route aggressively.
2. **Reasoning effort** — after migrating, test one effort level lower (per the migration playbook above).
3. **Prompt caching** — explicit cache for large static contexts; write once at 1.25x, read discounted thereafter.
4. **Leaner prompts** — 41-66% token reduction on system prompts is a direct input-cost cut.
5. **`text.verbosity: "low"`** for workloads that don't need prose.

### Latency vs Quality

```python
LATENCY_LADDER = [
    # fastest -> slowest
    "luna @ effort none",
    "terra @ effort low",
    "sol @ effort medium",
    "sol @ effort max",
    "sol @ pro mode",   # single final answer, highest latency/cost
]
```

---

## Conclusion

GPT-5.6 consolidates OpenAI's lineup into one family with a clean tier structure, and consolidates control into a small set of API parameters (`reasoning.effort`, `reasoning.mode`, `reasoning.context`, `text.verbosity`, `prompt_cache_options`) where prompt text used to carry the load. The central prompting shift is **subtraction**: leaner prompts, one rule stated once, autonomy boundaries defined as a single compact policy, and length controlled by parameters rather than "be concise" boilerplate. Combined with the 2026-07-30 price cuts and pro-mode-on-Sol repricing, the economics favour routing workloads down to the cheapest tier and effort level that holds quality.

### Checklist for Success
1. **Use the Responses API** — Chat Completions rejects function tools + effort settings and is being deprecated in Codex.
2. **Route by tier**: Luna for volume, Terra for balanced workloads, Sol for reasoning/coding/research/computer use.
3. **Set baseline length with `text.verbosity`**; delete blanket "be concise" rules and say what short answers must include.
4. **Lean the prompt**: state each rule once, drop redundant examples, expose only relevant tools.
5. **Write one autonomy policy** (safe-unprompted vs needs-confirmation); never repeat "ask first" rules.
6. **Pro mode via API, not prompt**: `reasoning.mode: "pro"` replaces -pro slugs; don't prompt "think harder".
7. **Remember sampling constraints**: temperature/top_p/penalties only at `reasoning.effort: "none"`.
8. **Chain turns** with `previous_response_id` and lean on default `all_turns` reasoning context.
9. **Specify PTC routing concretely** — stages, tools, output schema, stop/retry limits.
10. **Migrate deliberately**: current effort as baseline, then eval one level lower; watch the o-series (2026-10-23 / 2026-12-11) and Assistants API (2026-08-26) shutdown dates.

---

## Sources

- https://developers.openai.com/api/docs/models
- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/deprecations
- https://developers.openai.com/codex/models
- https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide
