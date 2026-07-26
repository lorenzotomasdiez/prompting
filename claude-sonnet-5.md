## Introduction & Model Overview

Claude Sonnet 5 is the best combination of speed and intelligence in the Sonnet tier, reaching what was previously Opus-tier quality on many coding and agentic tasks.
Its API surface now aligns with the Opus line: manual extended thinking is removed, adaptive thinking is on by default, and non-default sampling parameters are rejected.

For most teams migrating from Sonnet 4.6, the work splits into three buckets: three hard API changes, one silent tokenizer shift that moves every token-denominated number, and a set of prompt re-tunings driven by more literal instruction following.

### Core Capabilities

- **Coding and agentic tasks**: the largest gains over Sonnet 4.6, close to Opus-tier on many workloads at Sonnet pricing.
- **Adaptive thinking on by default**: requests with no `thinking` field now think, where the same request on Sonnet 4.6 did not.
- **Full effort ladder**: the first Sonnet-tier model with `xhigh`, supporting `low` through `max`.
- **1M token context window**, 128K max output.
- **High-resolution vision**: first Sonnet with 2576px long-edge support, up from 1568px.
- **Computer use**: supports the `computer_20251124` tool version.
- **More literal instruction following**: precision improves, but style and scope directives now apply exactly as written.
- **More agentic by default**: reaches for tools and self-verification loops more readily than Sonnet 4.6.
- **New tokenizer**: approximately 30% more tokens for the same text, which moves every budget, limit, and cost baseline.

### Ideal Applications

```python
SONNET_5_EXCELLENCE_DOMAINS = {
    "production_coding": [
        "high-volume agentic coding at Sonnet economics",
        "interactive coding assistants and IDE integrations",
        "test generation and repair",
        "code migration and mechanical refactors",
    ],
    "agentic_workflows": [
        "tool-heavy research and retrieval loops",
        "multi-step task automation",
        "subagent workers under an Opus orchestrator",
        "computer-use automation",
    ],
    "structured_extraction": [
        "schema-constrained data extraction",
        "document parsing pipelines",
        "classification with nuanced taxonomies",
        "deterministic transformation pipelines",
    ],
    "customer_facing_products": [
        "chat assistants with latency budgets",
        "support automation with tool access",
        "content generation at volume",
    ],
    "frontend_and_design": [
        "component and page generation",
        "design-direction exploration",
        "visual replication from screenshots",
    ],
    "long_context_work": [
        "whole-codebase question answering",
        "multi-document synthesis",
        "long conversational sessions",
    ],
}
```

### Performance Characteristics

```python
SONNET_5_PROFILE = {
    "model_id": "claude-sonnet-5",
    "context_window": "1M tokens",
    "max_output": "128K tokens (stream above ~16K)",
    "pricing": "$3 / $15 per MTok ($2 / $10 introductory through 2026-08-31)",
    "thinking": "adaptive, ON by default",
    "thinking_visibility": "display defaults to 'omitted'",
    "effort_levels": ["low", "medium", "high", "xhigh", "max"],
    "effort_default": "high",
    "sampling_params": "non-default temperature / top_p / top_k return 400",
    "extended_thinking": "removed (budget_tokens returns 400)",
    "prefill": "not supported (400)",
    "tokenizer": "new; ~30% more tokens for the same text vs Sonnet 4.6",
    "vision_max_resolution": "2576px long edge (up from 1568px)",
    "computer_use": "computer_20251124",
    "mid_conversation_system_messages": "not supported (use top-level system)",
}
```

---

## What Changed From Sonnet 4.6

### Breaking change 1: extended thinking removed

`thinking: {"type": "enabled", "budget_tokens": N}` returns a 400.
The transitional escape hatch that still worked on Sonnet 4.6 is gone.

```python
# Before - deprecated on Sonnet 4.6, now errors on Sonnet 5
thinking = {"type": "enabled", "budget_tokens": 10000}

# After
thinking = {"type": "adaptive"}
output_config = {"effort": "high"}
```

### Breaking change 2: sampling parameters rejected

Setting `temperature`, `top_p`, or `top_k` to a **non-default** value returns a 400.
Omitting them, or passing the default, is still accepted.
The safest migration is to remove them entirely and steer with prompting.

This constraint is new for Sonnet-class models.
If you relied on `temperature` for stylistic or design variety, see the propose-options pattern under Design and Frontend below.

### Breaking change 3: Bedrock only - forced `tool_choice` requires disabled thinking

On Amazon Bedrock, pass `thinking: {"type": "disabled"}` alongside `tool_choice: {"type": "tool", "name": ...}` or `{"type": "any"}`.
The Claude API and Vertex AI do not require this.

### Silent change 1: adaptive thinking on by default

A request with no `thinking` field ran **without** thinking on Sonnet 4.6.
The same request on Sonnet 5 runs with **adaptive thinking**.

Because `max_tokens` is a hard limit on total output (thinking plus response text), a workload that ran thinking-off by omission on Sonnet 4.6 may now truncate.
Either set `thinking: {"type": "disabled"}` explicitly to preserve the old behavior, or revisit `max_tokens`.

If you were previously running thinking off on Sonnet 4.6, try **thinking on with a lower effort level** on Sonnet 5 before reaching for `disabled`.

### Silent change 2: `thinking.display` defaults to `"omitted"`

On Sonnet 4.6 the default was `"summarized"`.
On Sonnet 5, `thinking` blocks stream with empty text unless you opt in.
Combined with the change above, a caller who omits `thinking` entirely now gets adaptive thinking *and* empty thinking blocks, which reads as a long pause before output in a streaming UI.

```python
thinking = {"type": "adaptive", "display": "summarized"}
```

`display` controls visibility only.
Thinking happens and is billed the same under every setting.

### Silent change 3: new tokenizer (~30% more tokens)

Sonnet 5 uses the same tokenizer as the Opus 4.7+ line.
The same input text produces roughly 30% more tokens than on Sonnet 4.6.
No code changes are required, but **everything measured or budgeted in tokens shifts**:

- `usage` fields and `count_tokens()` results are higher for the same text.
- The 1M context window holds proportionally less text.
- A `max_tokens` limit tuned for Sonnet 4.6 may truncate equivalent output.
- Per-token pricing is unchanged, so the cost of an equivalent request differs.

```python
# Re-baseline rather than applying a blanket multiplier
before = client.messages.count_tokens(model="claude-sonnet-4-6", messages=sample).input_tokens
after  = client.messages.count_tokens(model="claude-sonnet-5",   messages=sample).input_tokens
print(f"ratio: {after / before:.2f}")
```

Never use `tiktoken` or other third-party tokenizers for these numbers.
They are wrong for Claude by a wide margin.

---

## Core Configuration

### Effort Configuration Matrix

Effort defaults to `high` on Sonnet 5, the same as Sonnet 4.6.

```python
SONNET_5_EFFORT_MATRIX = {
    "max": {
        "when": "absolute maximum capability, no token constraint",
        "max_tokens": 64000,
        "note": "reserve for genuinely hard, latency-insensitive tasks",
    },
    "xhigh": {
        "when": "the hardest coding and agentic use cases",
        "max_tokens": 64000,
        "note": "new to the Sonnet tier; the recommended setting for hard agentic work",
    },
    "high": {
        "when": "the default; balances token usage and intelligence",
        "max_tokens": 32000,
        "note": "roughly comparable to Sonnet 4.6 at max",
    },
    "medium": {
        "when": "cost-sensitive routes that can trade some intelligence",
        "max_tokens": 16000,
        "note": "roughly comparable to Sonnet 4.6 at high",
    },
    "low": {
        "when": "short, scoped tasks and latency-sensitive, non-intelligence-sensitive work",
        "max_tokens": 8000,
        "note": "risk of under-thinking on moderately complex tasks",
    },
}
```

**Cross-model mapping for migration.**
Sonnet 5 at `medium` is comparable in intelligence to Sonnet 4.6 at `high`.
Sonnet 5 at `high` is comparable to Sonnet 4.6 at `max`.
When benchmarking, match by observed thinking length rather than by effort name.

**Sonnet 5 respects effort strictly, especially at the low end.**
At `low` and `medium` it scopes work to what was asked rather than going above and beyond.
That is good for latency and cost, but on moderately complex tasks at `low` there is real risk of under-thinking.

If you see shallow reasoning on complex problems, **raise effort rather than prompting around it**.
If latency forces you to keep `low`, add targeted guidance:

```text
This task involves multistep reasoning. Think carefully through the problem before responding.
```

### Baseline request

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=32000,
    thinking={"type": "adaptive", "display": "summarized"},
    output_config={"effort": "high"},
    system=SYSTEM_PROMPT,
    messages=[{"role": "user", "content": user_input}],
)
```

### `max_tokens` headroom

At `high`, `xhigh`, or `max` effort, leave headroom in `max_tokens` for thinking plus tool calls.
On long tasks, adaptive thinking can consume a large share of the budget.
The failure signature is a response that is almost entirely thinking followed by a truncated answer and `stop_reason: "max_tokens"`.

```python
if response.stop_reason == "max_tokens":
    # Raise max_tokens, or drop to medium effort
    ...
```

Remember the tokenizer shift: limits tuned for Sonnet 4.6 are effectively ~30% tighter on Sonnet 5.

### Steering adaptive thinking

Adaptive thinking triggering is promptable.
Large or complex system prompts tend to increase how often the model thinks.

```text
Thinking adds latency and should only be used when it will meaningfully improve
answer quality, typically for problems that require multistep reasoning. When in
doubt, respond directly.
```

Conversely, if you are running hard workloads at `medium` and seeing under-thinking, the first lever is raising effort, not prompting.
Measure the effect of any thinking-steering change on your evals; this instruction reduces latency but can cost quality on genuinely hard inputs.

---

## Prompt Engineering Best Practices

### Principle 1: State Scope Explicitly

Sonnet 5 interprets prompts literally and explicitly, particularly at lower effort levels.
It does not silently generalize an instruction from one item to another, and it does not infer requests you did not make.

The upside is precision: it is better for carefully tuned API prompts, structured extraction, and pipelines that need predictable behavior.
The cost is that instructions carried over from Sonnet 4.6 now apply exactly as written.

```python
# Weak - Sonnet 5 may apply this only where it is literally scoped
"Format the first section as a table."

# Strong - the scope is stated
"Apply this formatting to every section, not just the first one."
```

Audit holdover style, tone, and scope directives on migration.
A "be concise" line written to nudge Sonnet 4.6 can now over-apply.

### Principle 2: Tune Verbosity, In Both Directions

Sonnet 5 calibrates response length to task complexity rather than defaulting to a fixed verbosity: shorter on simple lookups, longer on open-ended analysis.

```python
CONCISENESS_INSTRUCTION = """
Provide concise, focused responses. Skip non-essential context, and keep
examples minimal.
"""
```

If you see a specific kind of verbosity such as over-explaining, add a targeted instruction for it.
**Positive examples showing the level of concision you want are more effective than negative instructions telling the model what not to do.**

```python
VERBOSITY_EXAMPLE_PATTERN = """
<response_style>
Match this level of detail:

<example>
User: Why is the build failing?
Assistant: The `pg` package is missing from package.json - it's imported in
db/client.ts but never declared. Add it and the build passes.
</example>
</response_style>
"""
```

### Principle 3: Nudge Tool Use When Thinking Is Off

Sonnet 5 is more agentic than Sonnet 4.6 by default and reaches for tools and self-verification loops readily.
**With thinking disabled, it is markedly less likely to reach for tools or consider searching.**

Two levers:

1. **Effort.** `high` and `xhigh` show substantially more tool usage in agentic search and coding.
2. **Explicit triggering language**, in both the system prompt and each tool's own description.

```python
tool = {
    "name": "web_search",
    "description": (
        "Search the web. Call this whenever the answer depends on current "
        "information (recent events, current prices, version-specific "
        "behavior) - do not answer those from prior knowledge."
    ),
    "input_schema": {...},
}
```

```text
<search_first>
For questions where current information would change the answer, search before
answering rather than answering from memory. For open-ended research requests,
begin searching immediately; do not ask a scoping question first unless the
request is genuinely ambiguous about what to research.
</search_first>
```

### Principle 4: Drop Forced Progress Scaffolding

Sonnet 5 provides regular, higher-quality updates throughout long agentic traces on its own.
If your harness forces interim status messages ("after every 3 tool calls, summarize progress"), remove it and re-measure.

If the length or content of the default updates is not calibrated to your product, describe explicitly what updates should look like and provide an example rather than adding a cadence rule.

### Principle 5: Re-Baseline Tone

Prose style on long-form writing shifts between model generations.
Re-evaluate any voice or style prompt against the new baseline before keeping it.

```python
WARM_TONE_INSTRUCTION = """
Use a warm, collaborative tone. Acknowledge the user's framing before answering.
"""
```

Because `temperature` is not accepted on Sonnet 5, system-prompt instructions are now the only lever for tone and variety.

### Anti-Patterns to Avoid With Sonnet 5

| Anti-pattern | Why it fails | Do this instead |
|---|---|---|
| `budget_tokens` for thinking control | 400 error | `thinking: {"type": "adaptive"}` + `effort` |
| `temperature=0.7` for determinism or variety | 400 error | Prompt instructions; propose-options for variety |
| Reusing Sonnet 4.6 `max_tokens` | ~30% more tokens per unit of text; truncation | Re-baseline with `count_tokens()` |
| Omitting `thinking` and assuming it is off | Adaptive now runs by default | Set `disabled` explicitly, or raise `max_tokens` |
| Prompting around shallow reasoning at `low` | Effort is respected strictly | Raise effort to `high`/`xhigh` |
| "Only report high-severity issues" in review | Followed literally; recall drops | Coverage-first prompt, filter downstream |
| Generic "make it cleaner" design feedback | Shifts to a different fixed default | Concrete spec, or propose-4-directions |
| Forced "summarize every N tool calls" | Redundant; degrades default updates | Delete it, describe desired shape if needed |
| Holdover "be concise" from Sonnet 4.6 | Applied literally; can over-compress | Re-baseline against new default behavior |

---

## System Message Architecture

```python
SONNET_5_SYSTEM_TEMPLATE = """
<role>
You are {role} operating inside {product}. {one_line_mission}
</role>

<operational_context>
{environment, available tools, what the user is trying to accomplish}
</operational_context>

<tool_usage>
{explicit trigger conditions per tool - especially important if thinking is disabled}
</tool_usage>

<response_style>
{verbosity calibration, with a positive example of the target style}
</response_style>

<scope>
{state scope explicitly - Sonnet 5 does not generalize instructions across items}
</scope>

<quality_standards>
{checkable criteria, not qualitative terms like "important" or "high quality"}
</quality_standards>
"""
```

Two Sonnet-5-specific notes on system prompts:

1. **Large or complex system prompts increase how often adaptive thinking triggers.** If latency matters, keep the system prompt tight or add the thinking-steering instruction above.
2. **Mid-conversation system messages are not supported on Sonnet 5.** Unlike Opus 5, Opus 4.8, and Fable 5, appending `{"role": "system"}` to `messages[]` returns a 400. Use the top-level `system` field, or a `<system-reminder>` text block inside a user turn if you need to inject context mid-conversation without editing the cached prefix.

---

## Tool Use & Agentic Patterns

### Parallel tool calling

```text
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the
tool calls, make all of the independent tool calls in parallel. For example,
when reading 3 files, run 3 tool calls in parallel. If some tool calls depend on
previous calls for their parameters, call those sequentially. Never use
placeholders or guess missing parameters in tool calls.
</use_parallel_tool_calls>
```

### Strict tool schemas

Strict tool use guarantees the tool input validates exactly against your schema, which pairs well with Sonnet 5's literal instruction following in extraction pipelines.

```python
tools = [{
    "name": "extract_invoice",
    "description": "Extract structured invoice fields from a document.",
    "strict": True,
    "input_schema": {
        "type": "object",
        "properties": {
            "invoice_number": {"type": "string"},
            "total_cents": {"type": "integer"},
            "currency": {"type": "string", "enum": ["USD", "EUR", "GBP"]},
        },
        "required": ["invoice_number", "total_cents", "currency"],
        "additionalProperties": False,
    },
}]
```

### Structured outputs

With prefill unavailable, `output_config.format` is the way to guarantee response shape.

```python
from pydantic import BaseModel

class Triage(BaseModel):
    category: str
    severity: int
    needs_human: bool

response = client.messages.parse(
    model="claude-sonnet-5",
    max_tokens=4096,
    output_format=Triage,
    messages=[{"role": "user", "content": ticket_text}],
)
result = response.parsed_output
```

### Task budgets

```python
with client.beta.messages.stream(
    model="claude-sonnet-5",
    max_tokens=128000,
    betas=["task-budgets-2026-03-13"],
    output_config={
        "effort": "xhigh",
        "task_budget": {"type": "tokens", "total": 200000},   # minimum 20,000
    },
    tools=tools,
    messages=messages,
) as stream:
    result = stream.get_final_message()
```

### Sonnet 5 as a subagent worker

Sonnet 5 is a strong fan-out worker under an Opus 5 orchestrator: the parent makes judgment calls, the children read files and report back.

```python
SUBAGENT_CONFIG = {
    "model": "claude-sonnet-5",
    "effort": "low",              # or medium for analysis-heavy children
    "max_tokens": 8000,
    "thinking": {"type": "adaptive"},
    "system": (
        "You are a research subagent. Answer only the question asked. "
        "Report findings as a compact list of claims with file paths and line "
        "numbers. Do not propose changes or expand scope."
    ),
}
```

---

## Coding Patterns

### Interactive coding products

Token usage and behavior differ measurably between autonomous asynchronous agents (one user turn) and interactive synchronous agents (many user turns).
Sonnet 5 reasons more after user turns, which improves coherence but costs tokens.

To maximize both performance and token efficiency:

1. Use `xhigh` or `high` effort.
2. Add autonomous features such as an auto mode.
3. Reduce the number of required human interactions.
4. Put the task, intent, and constraints in the **first** human turn.

```python
INTERACTIVE_CODING_KICKOFF = """
<task>{what to build}</task>
<intent>{why - what the output enables}</intent>
<constraints>{stack, conventions, files in scope, out of scope}</constraints>
<done_when>{checkable acceptance criteria}</done_when>

Work through this. Ask only if a decision would materially change the result.
"""
```

Ambiguous or underspecified prompts revealed progressively across turns reduce token efficiency and sometimes performance.

### Code review harnesses

If your review harness was tuned for an earlier model, expect **lower measured recall** on Sonnet 5 at first.
This is a harness effect, not a capability regression.

When a review prompt says "only report high-severity issues", "be conservative", or "don't nitpick", Sonnet 5 follows that more faithfully than earlier models: it investigates just as thoroughly, identifies the bugs, then does not report findings it judges below your stated bar.
Precision rises; recall appears to fall.

```python
COVERAGE_FIRST_REVIEW = """
Report every issue you find, including ones you are uncertain about or consider
low-severity. Do not filter for importance or confidence at this stage - a
separate verification step will do that. Your goal here is coverage: it is
better to surface a finding that later gets filtered out than to silently drop a
real bug. For each finding, include your confidence level and an estimated
severity so a downstream filter can rank them.
"""
```

If you want single-pass self-filtering, be concrete about where the bar sits rather than using qualitative terms:

> Report any bug that could cause incorrect behavior, a test failure, or a misleading result. Only omit nits like pure style or naming preferences.

Iterate against a subset of your evals to validate recall or F1 gains.

---

## Design & Frontend

Sonnet 5 may settle into a consistent default visual style on open-ended briefs.
That house style can read well for editorial or lifestyle work and feel wrong for dashboards, dev tools, fintech, healthcare, or enterprise apps.

Generic negative instructions ("don't use that color", "make it clean and minimal") tend to shift the model to a *different* fixed palette rather than producing variety.
Two approaches work reliably.

**Approach 1: specify a concrete alternative.**
The model follows explicit specs precisely - give exact hex values, typefaces, radii, spacing, and motion timings.

```text
Design a desktop landing page for {brand}.

Visual direction: cold monochrome atmosphere, pale silver-gray tones deepening
into blue-gray and near-black, like a misted metallic surface. Sharp and
controlled, with strong structure and restraint.

Layout: clear horizontal sections, centered max-width container, 4px corner
radius consistently across cards, buttons, inputs, and media frames. Generous
margins with real empty space around each section.

Typography: square, angular sans-serif with wider-than-usual letter spacing in
headings and navigation. Headlines large and uppercase; supporting copy short
and sparse.

Buttons: flat and precise, hover via `transition: all 160ms ease-out`, shifting
brightness and border contrast rather than dramatic motion.

Palette, use only: #E9ECEC, #C9D2D4, #8C9A9E, #44545B, #11171B.
```

**Approach 2: have the model propose options before building.**
Because `temperature` is not accepted on Sonnet 5, this is the recommended way to get meaningfully different directions across runs.

```text
Before building, propose 4 distinct visual directions tailored to this brief
(each as: bg hex / accent hex / typeface, plus a one-line rationale). Ask the
user to pick one, then implement only that direction.
```

To steer away from generic AI aesthetics, add to the system prompt:

```text
<frontend_aesthetics>
NEVER use generic AI-generated aesthetics like overused font families (Inter,
Roboto, Arial, system fonts), cliched color schemes (particularly purple
gradients on white or dark backgrounds), predictable layouts and component
patterns, and cookie-cutter design that lacks context-specific character. Use
unique fonts, cohesive colors and themes, and animations for effects and
micro-interactions.
</frontend_aesthetics>
```

---

## Vision & Computer Use

Sonnet 5 is the first Sonnet-tier model with high-resolution image support: **2576px on the long edge**, up from 1568px on Sonnet 4.6.
No beta header or opt-in is required.

Cost note: a high-resolution image can consume up to roughly 3x more image tokens than on Sonnet 4.6 (about 4784 versus 1568 tokens at the limit).
Downsample before sending only where you have measured that the extra fidelity is not needed.

### Computer use

Sonnet 5 supports the `computer_20251124` tool version (beta header `computer-use-2025-11-24`).

```python
COMPUTER_USE_RESOLUTIONS = {
    "1080p":     "recommended default - good balance of performance and cost",
    "720p":      "cost-sensitive workloads, still strong performance",
    "1366x768":  "cost-sensitive alternative",
    "max":       "2576px / 3.75MP ceiling",
}
```

Experiment with effort settings alongside resolution; both tune behavior and cost.

---

## Long Context (1M Tokens)

```python
LONG_CONTEXT_TEMPLATE = """
<documents>
  <document index="1">
    <source>{path_or_title}</source>
    <document_content>
    {content}
    </document_content>
  </document>
</documents>

<task>
{instruction}
</task>

Pull the specific passages you rely on into <evidence> tags with their source,
then answer from that evidence.
"""
```

Rules that carry the most weight:

1. **Documents above instructions.** Put long content near the top and the query at the end.
2. **Stable content first, volatile content last**, so prompt caching has a reusable prefix.
3. **Re-baseline your chunking thresholds.** The new tokenizer means a document that measured 180K tokens on Sonnet 4.6 now measures closer to 230K.

---

## Prompt Caching

The minimum cacheable prefix on Sonnet 5 is **1024 tokens**.

```python
response = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=16000,
    system=[
        {
            "type": "text",
            "text": STABLE_SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"},
        }
    ],
    messages=history + [{"role": "user", "content": user_input}],
)

assert response.usage.cache_read_input_tokens > 0  # after the first request
```

Sonnet-5-specific caching notes:

- **No mid-conversation system messages.** The Opus-5 trick of appending `{"role": "system"}` to `messages[]` to add operator context without invalidating the prefix does not work here. Inject context into the user turn instead.
- **Hold effort constant within a cached conversation.** Effort shapes the rendered prompt, so changing it between turns invalidates the prefix.
- Silent invalidators to grep for: `datetime.now()`, `uuid4()`, unsorted `json.dumps()`, per-user tool sets, conditional system sections.

---

## Production Deployment

### Configuration by workload

```python
SONNET_5_PRODUCTION_CONFIG = {
    "interactive_chat": {
        "effort": "low",
        "max_tokens": 4096,
        "thinking": {"type": "adaptive"},
        "stream": True,
        "notes": "add thinking-steering instruction if latency is tight",
    },
    "support_agent_with_tools": {
        "effort": "medium",
        "max_tokens": 16000,
        "thinking": {"type": "adaptive"},
        "stream": True,
        "notes": "explicit tool trigger conditions in each description",
    },
    "agentic_coding": {
        "effort": "xhigh",
        "max_tokens": 64000,
        "thinking": {"type": "adaptive"},
        "stream": True,
        "task_budget": {"type": "tokens", "total": 200000},
    },
    "structured_extraction": {
        "effort": "low",
        "max_tokens": 4096,
        "thinking": {"type": "adaptive"},
        "output_config_format": "json_schema",
        "notes": "literal instruction following is an asset here",
    },
    "code_review": {
        "effort": "high",
        "max_tokens": 32000,
        "thinking": {"type": "adaptive"},
        "notes": "coverage-first prompt; filter downstream",
    },
    "batch_processing": {
        "effort": "low",
        "max_tokens": 4096,
        "api": "messages.batches",
        "notes": "50% discount, results within 24h",
    },
}
```

### Migration checklist

```python
SONNET_5_MIGRATION_CHECKLIST = [
    "Model ID is exactly 'claude-sonnet-5'",
    "budget_tokens removed everywhere; effort set explicitly",
    "temperature / top_p / top_k removed from the request path",
    "Bedrock only: thinking disabled alongside forced tool_choice",
    "Routes that omitted `thinking` reviewed - adaptive now runs by default",
    "thinking.display set to 'summarized' wherever reasoning is rendered",
    "count_tokens() re-run against claude-sonnet-5 on representative prompts",
    "max_tokens and compaction thresholds raised for the new tokenizer",
    "Cost dashboards re-baselined before reacting to measured shifts",
    "Forced progress-update scaffolding removed",
    "Holdover style / scope directives re-baselined for literal following",
    "Review harness switched to coverage-first prompting",
    "Tool descriptions carry explicit trigger conditions",
    "Mid-conversation `role: system` messages removed (unsupported here)",
    "Streaming enabled wherever max_tokens > ~16000",
    "stop_reason == 'max_tokens' monitored as a truncation signal",
]
```

### Verification

```python
response = client.messages.create(
    model="claude-sonnet-5", max_tokens=64, messages=[{"role": "user", "content": "ping"}]
)
assert response.model.startswith("claude-sonnet-5"), response.model
print(response.stop_reason, response.usage)
```

---

## Cost Optimization

```python
SONNET_5_COST_LEVERS = {
    "effort_step_down": {
        "impact": "highest",
        "how": "medium ~= Sonnet 4.6 at high; low for scoped work",
    },
    "prompt_caching": {
        "impact": "high",
        "how": "1024-token minimum; frozen prefix; ~0.1x on cache reads",
    },
    "batch_api": {
        "impact": "high",
        "how": "50% discount for non-latency-sensitive workloads",
    },
    "thinking_steering": {
        "impact": "medium",
        "how": "reduce how often adaptive thinking triggers on simple queries",
    },
    "verbosity_prompt": {
        "impact": "medium",
        "how": "response length tracks task complexity; prompt to compress it",
    },
    "image_downsampling": {
        "impact": "situational",
        "how": "high-res costs up to ~3x more image tokens than Sonnet 4.6",
    },
    "intro_pricing": {
        "impact": "time-limited",
        "how": "$2 / $10 per MTok through 2026-08-31, then $3 / $15",
    },
}
```

---

## When To Use Sonnet 5 vs Opus 5 vs Haiku 4.5

```python
TIER_SELECTION = {
    "claude-haiku-4-5": {
        "price": "$1 / $5",
        "use_for": ["classification", "routing", "moderation", "simple extraction"],
        "context": "200K",
    },
    "claude-sonnet-5": {
        "price": "$3 / $15 ($2 / $10 intro)",
        "use_for": [
            "high-volume production coding and agentic work",
            "latency-sensitive interactive products",
            "structured extraction pipelines",
            "subagent workers under an Opus orchestrator",
        ],
        "context": "1M",
    },
    "claude-opus-5": {
        "price": "$5 / $25",
        "use_for": [
            "the hardest multi-file refactors and long-horizon runs",
            "orchestrators coordinating subagent fleets",
            "high-recall code review",
            "enterprise deliverables where quality dominates cost",
        ],
        "context": "1M",
    },
}
```

**Upgrade from Sonnet 5 to Opus 5 when** you see repeated failures on multi-file changes, long autonomous runs that lose the thread, or review passes that miss bugs your team catches.

**Downgrade from Opus 5 to Sonnet 5 when** your evals show quality holding at Sonnet-tier and volume makes the price difference material.

---

## Conclusion

### Key Success Factors

1. **Fix the three API breaks first.** `budget_tokens` gone, sampling parameters rejected, Bedrock forced `tool_choice` needs disabled thinking.
2. **Re-baseline every token number.** The new tokenizer moves `max_tokens`, chunk sizes, compaction thresholds, and cost dashboards by roughly 30%.
3. **Account for thinking being on by default.** Omitting `thinking` no longer means off; `max_tokens` now covers thinking plus text.
4. **Use the effort ladder deliberately.** `high` default, `xhigh` for the hardest agentic work, `medium` as the cost step-down, `low` for scoped tasks only.
5. **Write scope explicitly.** Literal instruction following is an asset in pipelines and a trap for holdover prompts.
6. **Nudge tools when thinking is off.** Tool-triggering drops noticeably with thinking disabled.
7. **Delete forced progress scaffolding.** Default updates are better than the ones you were forcing.
8. **Fix review harnesses before trusting recall numbers.** Coverage-first prompting, filtering downstream.

### Quick Reference

```python
# The 90% configuration
client.messages.create(
    model="claude-sonnet-5",
    max_tokens=32000,
    thinking={"type": "adaptive", "display": "summarized"},
    output_config={"effort": "high"},
    system=[{"type": "text", "text": SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=messages,
)

# Effort quick map
#   low    -> scoped, latency-critical, subagents
#   medium -> cost step-down; ~= Sonnet 4.6 at high
#   high   -> default; ~= Sonnet 4.6 at max
#   xhigh  -> hardest coding and agentic work
#   max    -> unconstrained capability

# Migration one-liners
#   budget_tokens        -> thinking={"type": "adaptive"} + effort
#   temperature=X        -> delete; steer with prompting
#   omitted thinking     -> now adaptive; revisit max_tokens
#   Sonnet 4.6 token math-> re-run count_tokens() against claude-sonnet-5
```

### When Sonnet 5 Is NOT The Right Choice

- **Trivially simple, extremely high-volume classification**: Haiku 4.5 is cheaper and fast enough.
- **The hardest multi-file agentic work or long autonomous runs**: use Opus 5.
- **Workloads that need mid-conversation system messages**: unsupported on Sonnet 5; use Opus 5, Opus 4.8, or Fable 5.
- **Workloads that genuinely need sampling-parameter control**: not available on this model at all.
