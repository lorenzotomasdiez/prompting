## Introduction & Model Overview

Claude Opus 5 is Anthropic's flagship model for complex agentic coding and enterprise work.
It is a step-change over Claude Opus 4.8 on deep reasoning, long-horizon agentic execution, and test-time compute scaling, shipped at the same price as Opus 4.8 ($5 / $25 per million tokens).
It performs well out of the box on existing Opus 4.8 prompts, which means most migration work is prompt *subtraction* rather than addition.

The single most important idea in this guide: **prompting Claude Opus 5 is mostly a removal exercise.**
Rules written to compensate for older models now cost quality instead of adding it.
Verification scaffolding, forced progress updates, and "delegate more" guidance all backfire on this model.

### Core Capabilities

- **Agentic coding**: strongest on hard tasks - multi-file features, large refactors, end-to-end feature work. Completes tasks rather than leaving stubs or placeholders.
- **Code review and bug-finding**: high precision *and* high recall in the same pass; extra findings are mostly real issues, not false positives.
- **Efficiency at low effort**: `low` and `medium` effort deliver strong quality at a fraction of the tokens and latency, which makes effort the primary cost lever.
- **Vision**: strong on chart, document, and diagram understanding, and on UI/frontend visual replication. Performs best when given tools to crop, analyze, and visually verify its own work.
- **Long context**: 1M token context window as both the default and the maximum, with instruction following and tool calling holding across the full window.
- **Office and document work**: multi-sheet spreadsheets with non-trivial formulas, and well-structured slide decks.
- **Multi-agent coordination**: effective writer-verifier patterns, few cases of agents overwriting each other's work.
- **Thinking on by default**: adaptive thinking runs unless you explicitly disable it, and raw chain of thought is never returned.
- **Prompt cache minimum of 512 tokens**, down from 1024 on Opus 4.8, so short prompts that previously could not cache now can.

### Ideal Applications

```python
OPUS_5_EXCELLENCE_DOMAINS = {
    "agentic_coding": [
        "multi-file feature implementation",
        "large-scale refactors and migrations",
        "end-to-end feature work from spec to tests",
        "overnight autonomous coding runs",
    ],
    "code_quality": [
        "high-recall code review passes",
        "root-cause debugging on intermittent failures",
        "repository-history and cross-codebase search",
        "test-suite repair and hardening",
    ],
    "enterprise_deliverables": [
        "multi-sheet financial models with live formulas",
        "board-ready slide decks from raw analysis",
        "long-form technical documents and reports",
        "regulatory and compliance analysis",
    ],
    "multi_agent_systems": [
        "orchestrator plus specialist subagent fleets",
        "writer-verifier review loops",
        "parallel investigation across independent tracks",
    ],
    "vision_workflows": [
        "UI and frontend visual replication from screenshots",
        "chart and diagram data extraction",
        "document understanding at high resolution",
    ],
    "long_context_work": [
        "whole-repository reasoning at 1M tokens",
        "multi-document synthesis without chunking",
        "long-running conversational agents",
    ],
}
```

### Performance Characteristics

```python
OPUS_5_PROFILE = {
    "model_id": "claude-opus-5",
    "context_window": "1M tokens (default and maximum)",
    "max_output": "128K tokens (stream above ~16K)",
    "pricing": "$5 / $25 per million tokens (input / output)",
    "thinking": "adaptive, ON by default",
    "thinking_visibility": "summarized only; raw CoT never returned",
    "effort_levels": ["low", "medium", "high", "xhigh", "max"],
    "effort_default": "high",
    "sampling_params": "removed (temperature / top_p / top_k return 400)",
    "prefill": "not supported (400)",
    "prompt_cache_minimum": "512 tokens",
    "fast_mode": "supported, Claude API only, $10 / $50 per MTok",
    "rate_limit_pool": "separate from the combined Opus 4.x pool",
    "safety": "elevated cybersecurity safeguards; can return stop_reason='refusal'",
}
```

---

## What Changed From Opus 4.8

Two hard breaking changes, plus several behavioral shifts that need prompt work.
Get the two breaking changes right first; everything else is tuning.

### Breaking change 1: thinking is ON by default

On Opus 4.8 and Opus 4.7, omitting the `thinking` parameter meant no thinking.
On Claude Opus 5, omitting it runs **adaptive thinking**.

This is a silent cost and truncation change.
A workload that ran thinking-off on Opus 4.8 and sized `max_tokens` tightly around the answer can now truncate mid-response, because `max_tokens` is a hard cap on thinking *plus* response text.

```python
# Opus 4.8 behavior: no thinking, tight budget was fine
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=2048,
    messages=[...],
)

# Same call on Opus 5: thinking runs, 2048 may truncate the answer
# Fix A - keep thinking, raise the ceiling
client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "medium"},
    messages=[...],
)

# Fix B - explicitly disable (only valid at effort high or below)
client.messages.create(
    model="claude-opus-5",
    max_tokens=2048,
    thinking={"type": "disabled"},
    output_config={"effort": "medium"},
    messages=[...],
)
```

### Breaking change 2: disabling thinking is capped at `high` effort

`thinking: {"type": "disabled"}` combined with `xhigh` or `max` effort returns a 400.
The check runs per request, so a later call that raises effort while thinking is still disabled fails even though earlier calls in the same conversation succeeded.

```python
# 400 on Claude Opus 5
client.messages.create(
    model="claude-opus-5",
    max_tokens=4096,
    thinking={"type": "disabled"},
    output_config={"effort": "xhigh"},   # invalid with disabled thinking
    messages=[...],
)
```

Given how strong Opus 5 is at `low` and `medium`, a latency-sensitive route that used to run `xhigh` with thinking off is almost always better served by `medium` with thinking on.

### Carried forward from Opus 4.7 / 4.8

These already errored on 4.7 and still error on Opus 5:

| Pattern | Result | Replacement |
|---|---|---|
| `thinking: {"type": "enabled", "budget_tokens": N}` | 400 | `thinking: {"type": "adaptive"}` + `output_config.effort` |
| `temperature`, `top_p`, `top_k` | 400 | Steer with prompting; propose-options pattern for variety |
| Last-assistant-turn prefill | 400 | `output_config.format` (structured outputs) or a system-prompt instruction |
| `thinking.display` unset | Empty thinking text | Set `display: "summarized"` if you render reasoning |

---

## Core Configuration

### Effort Configuration Matrix

Effort is the primary control for the intelligence / latency / cost tradeoff.
The published guidance and the model's measured behavior pull in slightly different directions, and both are worth knowing.

```python
OPUS_5_EFFORT_MATRIX = {
    "max": {
        "when": "frontier problems where correctness outweighs all cost",
        "max_tokens": 64000,
        "thinking": "must be enabled (disabled returns 400)",
        "note": "can show diminishing returns and overthink simple tasks",
    },
    "xhigh": {
        "when": "demanding coding and agentic work, long autonomous runs",
        "max_tokens": 64000,
        "thinking": "must be enabled (disabled returns 400)",
        "note": "Claude Code's default tier for agentic coding",
    },
    "high": {
        "when": "the API default; intelligence-sensitive work generally",
        "max_tokens": 32000,
        "thinking": "enabled or disabled",
        "note": "start here, then sweep in both directions",
    },
    "medium": {
        "when": "cost-sensitive production traffic where evals hold",
        "max_tokens": 16000,
        "thinking": "enabled or disabled",
        "note": "unusually strong on Opus 5; use liberally",
    },
    "low": {
        "when": "subagents, classification, latency-critical routes",
        "max_tokens": 8000,
        "thinking": "enabled or disabled",
        "note": "beats prior-generation models at higher effort on many tasks",
    },
}
```

**Recommended sweep order.**

1. Start at the default `high`.
2. Step **up** to `xhigh` for demanding coding and agentic work; `max` only when a task justifies unconstrained spend.
3. Step **down** to `medium` and `low` aggressively wherever your evals show quality holds - this is the primary token-cost and latency lever on Opus 5.
4. If you carried effort settings over from Opus 4.7 or 4.8, re-run the sweep. Prior-model defaults rarely transfer.

**Effort does not control visible response length.**
It controls thinking volume.
Lowering effort to shorten a chatty response will not reliably work on Opus 5; prompt for brevity instead (see below).

### Baseline request

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5",
    max_tokens=32000,
    thinking={"type": "adaptive", "display": "summarized"},
    output_config={"effort": "high"},
    system=SYSTEM_PROMPT,
    messages=[{"role": "user", "content": user_input}],
)
```

For anything above roughly 16K `max_tokens`, stream to avoid SDK HTTP timeouts:

```python
with client.messages.stream(
    model="claude-opus-5",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={"effort": "xhigh"},
    messages=messages,
    tools=tools,
) as stream:
    final = stream.get_final_message()
```

### Handling refusals

Opus 5 ships with elevated cybersecurity safeguards.
A declined request returns HTTP 200 with `stop_reason: "refusal"` and an empty or partial `content` array, not an exception.
Code that reads `response.content[0]` unconditionally breaks.

```python
response = client.messages.create(model="claude-opus-5", max_tokens=4096, messages=[...])

if response.stop_reason == "refusal":
    handle_refusal(response.stop_details)   # stop_details may be None; branch on stop_reason
else:
    text = next(b.text for b in response.content if b.type == "text")
```

Opt into server-side fallbacks by default so cyber-category declines route to Opus 4.8 automatically:

```python
response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    betas=["server-side-fallback-2026-07-01"],
    fallbacks="default",              # routes by refusal category
    messages=[...],
)
```

Prefer `fallbacks="default"` over pinning a specific model: different fallback models carry different classifiers, and the scalar form removes the migration you would otherwise owe when a pinned model is deprecated.

---

## Prompt Engineering Best Practices

### Principle 1: Subtract Before You Add

Before writing a single new instruction, delete the following from any prompt carried over from an earlier model.

```python
OPUS_5_DELETE_LIST = {
    "verification_instructions": [
        "double-check your answer",
        "re-verify before responding",
        "include a final verification step for any non-trivial task",
        "use a subagent to verify your work",
    ],
    "progress_scaffolding": [
        "after every 3 tool calls, summarize progress",
        "provide a status update at each milestone",
    ],
    "delegation_encouragement": [
        "delegate liberally to subagents",
        "prefer parallel subagents over sequential work",
    ],
    "thinking_suppression": [
        "do not think",
        "do not reason before answering",
    ],
}
```

Why each one hurts:

- **Verification instructions** compound with behavior Opus 5 already performs. Removing them reduces over-verification with no capability regression. This inverts the usual "ask the model to self-check" best practice, so prompt libraries that apply it globally need a carve-out for this model.
- **Progress scaffolding** is redundant. Opus 5 narrates readily on its own; forcing it makes the narration worse, not better.
- **Delegation encouragement** was correct for Opus 4.8, which under-reached for subagents. Opus 5 over-reaches. Leaving 4.8-era guidance in place multiplies cost and latency.
- **Thinking suppression** measurably *increases* `<thinking>` tag leakage when thinking is disabled.

### Principle 2: Prompt Explicitly For Length

Opus 5's default user-facing responses run longer than prior Opus models.
A short conciseness instruction cut user-facing response length by roughly 20% in testing.

```python
CONCISENESS_INSTRUCTION = """
Keep responses focused, brief, and concise. Keep disclaimers and caveats short,
and spend most of the response on the main answer. When asked to explain
something, give a high-level summary unless an in-depth explanation is
specifically requested.
"""
```

In a long system prompt, pair that with a short reminder near the end:

```text
<tone_preference>
Keep outputs reasonably concise.
</tone_preference>
```

Written deliverables need their own calibration, separate from conversational verbosity.
Files Opus 5 writes to disk (reports, Markdown documents, summaries) run long by default.

```python
DELIVERABLE_LENGTH_INSTRUCTION = """
Match the length of written documents to what the task needs: cover the
substance, but do not pad with filler sections, redundant summaries, or
boilerplate.
"""
```

### Principle 3: Constrain Scope Explicitly

Opus 5 can expand the scope of a task, adding steps that were not requested or applying its own judgment about what the task should be.
The following instruction reduced scope changes to nearly zero in testing without producing excessive clarifying questions.

```python
SCOPE_DISCIPLINE_INSTRUCTION = """
Deliver what was asked, at the scope intended. Make routine judgment calls
yourself, and check in only when different readings of the request would lead to
materially different work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as asked rather than
quietly narrowing, widening, or transforming it. Finish the whole task, and stop
short of actions that are clearly beyond what was asked.
"""
```

The "finish the whole task" clause matters as much as the scope clause.
It covers premature completion claims, which scope wording alone does not address.

### Principle 4: Shape Narration, Do Not Suppress It

Opus 5 narrates readily during agentic work.
The lever runs both ways: the same explicit-description technique tunes narration down, up, or sideways.

To tune it down:

```python
NARRATION_DOWN = """
Before your first tool call, say in one sentence what you're about to do. While
working, give a brief update only when you find something important or change
direction. When you finish, lead with the outcome: your first sentence should
answer "what happened" or "what did you find," with supporting detail after it
for readers who want it.
"""
```

For coding agents where narration reads as noise, an explicit silence-default works well:

```python
SILENCE_DEFAULT = """
Default to silence between tool calls. Only write text when you find something,
change direction, or hit a blocker - one sentence each. Do not narrate routine
actions ("Now I'll...", "Let me check...", "Looking at..."). When done: one or
two sentences on the outcome. Do not recap every file or test - the user has
been following along.
"""
```

To tune narration up or restyle it, describe what updates should look like and provide positive examples.
Positive examples of the communication style you want are more effective than instructions about what not to do.

### Principle 5: Limit Self-Correction Narration

Opus 5 catches and fixes its own mistakes well, but it narrates those corrections more than prior models, which reads as thrash in a user-facing product.

```python
CORRECTIONS_INSTRUCTION = """
Only correct an earlier statement when the error would change the user's code,
conclusions, or decisions. State corrections plainly and briefly, then continue
the task. For slips that change nothing for the user, make the fix and move on
without noting it.

A follow-up question about your earlier work is not, by itself, a signal that
you got something wrong - answer what was asked. A statement that was accurate
needs no correction: don't re-audit how you phrased it, how you verified it, or
limits you already stated.
"""
```

The second paragraph is load-bearing.
Without it, a plain follow-up question can trigger a full re-audit of work that was correct.

### Anti-Patterns to Avoid With Opus 5

| Anti-pattern | Why it fails | Do this instead |
|---|---|---|
| "Double-check your answer" | Compounds with built-in self-verification, burns tokens | Delete it |
| "CRITICAL: YOU MUST use this tool" | Overtriggering; the model already follows the system prompt closely | "Use this tool when..." |
| Lowering `effort` to shorten replies | Effort controls thinking, not visible length | Add a conciseness instruction |
| "Only report high-severity issues" in review harnesses | Followed literally; measured recall drops | Report everything, filter downstream |
| "Delegate liberally to subagents" | Opus 5 already over-delegates | Cap delegation explicitly |
| Reusing Opus 4.8 effort defaults | Prior-model defaults rarely transfer | Re-run an effort sweep |
| `thinking: {"type": "disabled"}` at `xhigh` | 400 error | Enable thinking, or drop to `high` or below |
| `max_tokens` sized for thinking-off | Truncates mid-answer now that thinking is on | Raise `max_tokens` or disable thinking explicitly |

---

## System Message Architecture

A production Opus 5 system prompt has a distinct shape from an Opus 4.8 one: fewer guardrails, more communication and scope calibration.

```python
OPUS_5_SYSTEM_TEMPLATE = """
<role>
You are {role} operating inside {product}. {one_line_mission}
</role>

<operational_context>
{what the user is doing, what tools exist, what the environment looks like}
</operational_context>

<scope_discipline>
Deliver what was asked, at the scope intended. Make routine judgment calls
yourself, and check in only when different readings of the request would lead to
materially different work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as asked. Finish the
whole task, and stop short of actions clearly beyond what was asked.
</scope_discipline>

<communication>
Lead with the outcome. Your first sentence after finishing should answer "what
happened" or "what did you find". Supporting detail comes after. Being readable
and being concise are different things, and readable matters more: keep output
short by being selective about what you include, not by compressing writing into
fragments, abbreviations, or arrow chains.

Match the response to the question: a simple question gets a direct answer in
prose, not headers and sections. Use tables only for short enumerable facts.
</communication>

<corrections>
Only correct an earlier statement when the error would change the user's code,
conclusions, or decisions. State corrections plainly and briefly, then continue.
</corrections>

<delegation>
{delegation policy - see Subagent Delegation below, or omit if no subagents}
</delegation>

<tone_preference>
Keep outputs reasonably concise.
</tone_preference>
"""
```

Notice what is *not* in this template: no verification step, no forced progress cadence, no "if in doubt, use the tool", no aggressive capitalized imperatives.
Each of those would degrade Opus 5's output.

### Communicating With The User (agentic products)

For coding agents and long-running assistants, a fuller communication block calibrates inter-tool-call narration:

```text
# Communicating with the user
Your text output is what the user reads between tool calls; they usually can't
see your thinking or the raw tool results. Write it for a teammate who stepped
away and is catching up, not for a log file: they don't know the codenames or
shorthand you created along the way, and they didn't watch your process unfold.
Before your first tool call, say in a sentence what you're about to do; while
working, give brief updates when you find something load-bearing or change
direction.

Lead with the outcome. Your first sentence after finishing should answer "what
happened" or "what did you find" - the thing the user would ask for if they said
"just give me the TLDR." Supporting detail and reasoning should come after.

Being readable and being concise are different things, and readable matters
more. The way to keep output short is to be selective about what you include
(drop details that don't change what the reader would do next), not to compress
the writing into fragments, abbreviations, arrow chains like `A -> B -> fails`,
or jargon. What you do include, write in complete sentences with the technical
terms spelled out.

Write code that reads like the surrounding code: match its comment density,
naming, and idiom. Only write a code comment to state a constraint the code
itself can't show.
```

---

## Agentic Patterns

### Long-Horizon Autonomous Work

Opus 5's biggest gains show up on long, autonomous runs: complex refactors and overnight coding sessions that complete without human correction.
Two things maximize that.

1. **Give the complete task specification up front, in one well-specified opening turn.** Ambiguous prompts revealed progressively across turns reduce both token efficiency and, sometimes, performance.
2. **Run at high effort.** `high` or `xhigh`, with `max_tokens` at 64K or above.

```python
LONG_HORIZON_KICKOFF = """
<task>
{complete specification: goal, constraints, acceptance criteria, out-of-scope items}
</task>

<environment>
{repo layout, build/test commands, relevant conventions, credentials available}
</environment>

<definition_of_done>
{explicit, checkable criteria - not "make it good"}
</definition_of_done>

Work through this end to end. Report progress only when you find something
load-bearing or change direction. When you finish, lead with the outcome.
"""
```

### Subagent Delegation (cap it)

This is a direction change from Opus 4.8 worth flagging loudly.
Opus 4.8 *under*-reached for subagents and needed encouragement.
Opus 5 reaches for them freely, and each subagent re-establishes context, re-explores, reports back, and then the coordinator re-reads the report - multiplying cost and latency.

Delete any "delegate more" guidance and add an explicit cap.

```python
DELEGATION_POLICY = """
## Delegating to subagents
Subagents multiply cost and time: each one re-establishes context, re-explores,
and reports back, and you then re-read its report. Delegate rarely and only when
the payoff clearly exceeds that overhead.

Do use subagents for:
- Large tasks that are genuinely independent and parallelizable, such as wide
  multi-file investigations.

Do NOT use subagents for:
- Work you could finish yourself in a handful of tool calls: a few file reads, a
  handful of edits, a simple search, relatively simple verification.
- Review, verification, or double-checking your work. Verification belongs in
  your main agent loop.

Use of parallel or multiple subagents:
- Do not use multiple subagents on a single small task. Parallel subagents are
  for genuinely independent, sizeable tracks, not for splitting one modest job.
- If one subagent can complete the task, use one. Keep spawn counts low.
- Never use more than {max_parallel} parallel agents unless explicitly requested.

When delegating:
- Brief the subagent precisely the first time. Avoid launching, waiting, and
  re-briefing.
- Commit to the delegation. Never redo the subagent's work or re-derive its
  findings once it reports back.
- If you launch multiple agents for independent work, send them in a single
  message with multiple tool uses so they run concurrently.
"""
```

Note the interaction with over-verification: "do not use subagents to verify" and "delete your verification scaffolding" are the same underlying fix seen from two angles.

A deterministic ceiling in the harness is more reliable than prompt language alone.
Cap spawn count in code and let the prompt explain the policy.

### Tool Use

Opus 5 follows tool descriptions closely, so put the trigger condition in the description itself, not only in the system prompt.

```python
tool = {
    "name": "search_incidents",
    # Prescriptive: says WHEN to call, not just what it does
    "description": (
        "Search the incident database. Call this whenever the user asks about "
        "past outages, error rates, or 'has this happened before' - do not "
        "answer from prior knowledge for those questions."
    ),
    "input_schema": {
        "type": "object",
        "properties": {"query": {"type": "string"}, "since": {"type": "string"}},
        "required": ["query"],
        "additionalProperties": False,
    },
    "strict": True,
}
```

Parallel tool calling is on by default and is worth reinforcing for agentic loops:

```text
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the
calls, make all of the independent calls in parallel. For example, when reading
3 files, run 3 tool calls in parallel. If some tool calls depend on previous
calls for their parameters, call those sequentially. Never use placeholders or
guess missing parameters.
</use_parallel_tool_calls>
```

### Task Budgets

`task_budget` gives Claude an advisory token ceiling for the whole agentic loop so it paces itself and finishes gracefully, distinct from `max_tokens`, which is an enforced per-response cap the model never sees.

```python
with client.beta.messages.stream(
    model="claude-opus-5",
    max_tokens=128000,
    betas=["task-budgets-2026-03-13"],
    output_config={
        "effort": "xhigh",
        "task_budget": {"type": "tokens", "total": 400000},   # minimum 20,000
    },
    tools=tools,
    messages=messages,
) as stream:
    result = stream.get_final_message()
```

Set a generous budget for open-ended agentic work and tighten it for latency-sensitive routes.
Leave `remaining` unset in a normal loop; the server tracks the countdown.

### Mid-Conversation Tool Changes

Opus 5 supports changing the tool set between turns without invalidating the prompt cache, which previously required a full prefix rebuild.

```python
tools = [
    {"name": "get_weather", "description": "...", "input_schema": {...}},
    {
        "name": "get_forecast",
        "description": "...",
        "input_schema": {...},
        "defer_loading": True,          # declared but not loaded into context
    },
]

messages = [
    {"role": "user", "content": "..."},
    {"role": "system", "content": [
        {"type": "tool_addition", "tool": {"type": "tool_reference", "name": "get_forecast"}},
    ]},
]

client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    betas=["mid-conversation-tool-changes-2026-07-01"],
    tools=tools,
    messages=messages,
)
```

Use this when your *application* decides the tool set changed (a mode switch, a capability to revoke).
Use tool search instead when you want Claude to *discover* tools from a large library on its own.

---

## Coding & Code Review

### Agentic Coding

Opus 5 is strongest at the hard end of the coding distribution.
Evaluate it on multi-file features and large refactors, not on single-line edits where the gap over prior models is smallest.

```python
CODING_AGENT_PROMPT = """
<task>
{complete feature specification}
</task>

<constraints>
- Match the conventions of the surrounding code: naming, comment density, idiom.
- Do not add features, refactor, or introduce abstractions beyond what the task
  requires. A bug fix does not need surrounding cleanup.
- Do not add error handling, fallbacks, or validation for scenarios that cannot
  happen. Only validate at system boundaries.
- Finish the whole task. Report completion only when it is fully done; if part
  is blocked, do the rest and state plainly what is missing and why.
</constraints>

<verification>
Run {test_command} before reporting completion. If tests fail, say so with the
output rather than claiming success.
</verification>
"""
```

Note the `<verification>` block above is a *concrete command*, not an instruction to "double-check".
Concrete verification steps are fine; generic self-check instructions are the anti-pattern.

### Code Review Harnesses

Opus 5 has high precision and high recall, but a harness tuned for an earlier model can *appear* to regress.
When a review prompt says "only report high-severity issues" or "be conservative", Opus 5 follows that instruction literally: it investigates just as thoroughly, finds the bugs, then declines to report findings below the stated bar.
Precision rises, measured recall falls.

```python
REVIEW_FINDING_PROMPT = """
Report every issue you find, including ones you are uncertain about or consider
low-severity. Do not filter for importance or confidence at this stage - a
separate verification step will do that. Your goal here is coverage: it is
better to surface a finding that later gets filtered out than to silently drop a
real bug. For each finding, include your confidence level and an estimated
severity so a downstream filter can rank them.
"""
```

This works even without an actual second stage, but moving confidence filtering out of the finding step usually helps more.
If you do want single-pass self-filtering, be concrete about the bar rather than using qualitative terms:

> Report any bug that could cause incorrect behavior, a test failure, or a misleading result. Only omit nits like pure style or naming preferences.

Because accuracy holds at lower effort, a practical pattern is a cheap `low`/`medium` pass at review time plus a thorough `xhigh` pass later.

---

## Vision & Frontend

Opus 5 is strong on chart, document, and diagram understanding, and on UI replication.
The highest-leverage change is not more thinking - it is **tools**.

```python
VISION_TOOLING_NOTE = """
Give the model bash plus an image-manipulation library so it can crop, zoom,
diff, and re-render its own output. On Opus 5, iterative visual verification via
tools is a markedly more cost-effective lever than raising effort or thinking.
"""
```

Practical guidance:

- Leave images at native resolution up to 2576px on the long edge. Coordinates map 1:1 to pixels, so no scale-factor math is needed.
- Full-resolution images can consume up to roughly 4784 tokens each. Downsample only when you have measured that the fidelity is not needed.
- Re-validate any prompt-side vision workaround written for a prior model. Several are now counterproductive.
- For computer use, 1080p screenshots balance performance and cost; 720p or 1366x768 for cost-sensitive workloads.

### Frontend design variety

With `temperature` unavailable, the reliable way to get meaningfully different design directions across runs is to make the model propose first:

```text
Before building, propose 4 distinct visual directions tailored to this brief
(each as: bg hex / accent hex / typeface, plus a one-line rationale). Ask the
user to pick one, then implement only that direction.
```

Alternatively, specify a concrete alternative - exact hex values, typefaces, spacing, radii, and motion timings.
Opus 5 follows explicit specs precisely; generic negative instructions ("make it cleaner", "don't use that color") tend to shift it to a different fixed default rather than producing variety.

To steer away from generic AI aesthetics:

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

## Long Context (1M Tokens)

The 1M window is both the default and the maximum on Opus 5, and instruction following, tool calling, and reasoning stay consistent across it.
Structural guidance still helps.

```python
LONG_CONTEXT_TEMPLATE = """
<documents>
  <document index="1">
    <source>{filename}</source>
    <document_content>
    {content}
    </document_content>
  </document>
  <!-- repeat -->
</documents>

<task>
{what to do with them}
</task>

Before answering, pull the specific passages you are relying on into <evidence>
tags with their source and location. Then answer from that evidence.
"""
```

Two ordering rules that matter for both accuracy and cost:

1. **Put long documents near the top of the prompt, above the instructions.** Queries at the end perform better than queries buried above 20K tokens of context.
2. **Put stable content first and volatile content last**, so prompt caching has a reusable prefix. See the caching section below.

---

## Running With Thinking Disabled

Thinking is on by default and, for most tasks, thinking enabled at `low` effort outperforms thinking disabled at similar cost.
Prefer lowering effort over disabling thinking.

If an integration must keep thinking off, two artifacts can appear in visible output.

**1. Tool calls emitted as plain text.**
The model occasionally writes a tool call into its user-facing text instead of a structured `tool_use` block.
The turn completes normally, the call never runs, and no error is raised.
In an agentic loop the leaked text stays in conversation history and skews later turns.
Most common on tool-heavy workloads such as search.

**2. Internal XML tags leaking into output.**
`<thinking>` tags or other internal markup can appear in the visible response.

A single combined instruction mitigates both:

```python
THINKING_DISABLED_MITIGATION = """
When you use a tool, you may say a brief sentence first. If no tool can express
what the user asked for, say so instead of guessing. Do not include internal or
system XML tags in your response.
"""
```

Two counterintuitive rules apply here:

- **Delete any instruction telling the model not to think or not to reason.** That kind of rule increases tag leakage rather than suppressing it.
- **Do not name thinking tags specifically.** The generic "internal or system XML tags" form is measurably more effective than calling them out by name.

---

## Prompt Caching

Opus 5 lowers the minimum cacheable prefix to **512 tokens**, down from 1024 on Opus 4.8.
Prompts you previously wrote off as uncacheable may now create entries with no code change.

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    system=[
        {
            "type": "text",
            "text": STABLE_SYSTEM_PROMPT,          # frozen; no timestamps, no user IDs
            "cache_control": {"type": "ephemeral"},
        }
    ],
    messages=history + [{"role": "user", "content": user_input}],
)

# Verify: if this stays 0 across identical-prefix requests, something is invalidating
print(response.usage.cache_read_input_tokens)
```

Two Opus-5-specific caching wins:

1. **Mid-conversation system messages.** Append `{"role": "system", "content": "..."}` to `messages[]` instead of editing the top-level `system` field. The cached prefix survives, and the instruction still carries operator authority.
2. **Mid-conversation tool changes.** Use `tool_addition` / `tool_removal` blocks rather than editing the `tools` array, which sits at prompt position 0 and invalidates everything.

Silent invalidators to grep for in prefix-building code: `datetime.now()`, `uuid4()`, unsorted `json.dumps()`, per-user tool sets, and conditional system sections.

---

## Production Deployment

### Configuration by workload

```python
OPUS_5_PRODUCTION_CONFIG = {
    "interactive_assistant": {
        "effort": "medium",
        "max_tokens": 16000,
        "thinking": {"type": "adaptive"},
        "stream": True,
        "system_additions": ["conciseness", "corrections"],
    },
    "agentic_coding": {
        "effort": "xhigh",
        "max_tokens": 64000,
        "thinking": {"type": "adaptive"},
        "stream": True,
        "task_budget": {"type": "tokens", "total": 400000},
        "system_additions": ["scope_discipline", "delegation_cap", "silence_default"],
    },
    "code_review_fast_pass": {
        "effort": "low",
        "max_tokens": 16000,
        "thinking": {"type": "adaptive"},
        "system_additions": ["coverage_first_review"],
    },
    "code_review_deep_pass": {
        "effort": "xhigh",
        "max_tokens": 64000,
        "thinking": {"type": "adaptive"},
        "system_additions": ["coverage_first_review"],
    },
    "document_generation": {
        "effort": "high",
        "max_tokens": 32000,
        "thinking": {"type": "adaptive"},
        "system_additions": ["deliverable_length", "scope_discipline"],
    },
    "subagent_worker": {
        "effort": "low",
        "max_tokens": 8000,
        "thinking": {"type": "adaptive"},
        "system_additions": ["silence_default"],
    },
}
```

### Operational checklist

```python
OPUS_5_DEPLOYMENT_CHECKLIST = [
    "Model ID is exactly 'claude-opus-5' (no date suffix)",
    "No temperature / top_p / top_k anywhere in the request path",
    "No budget_tokens; effort set explicitly per route",
    "No last-assistant-turn prefills",
    "max_tokens revisited on every route that previously ran thinking-off",
    "No route pairs thinking:disabled with xhigh or max effort",
    "stop_reason == 'refusal' handled before reading content",
    "Server-side fallbacks enabled (fallbacks='default')",
    "Streaming enabled wherever max_tokens > ~16000",
    "Verification instructions removed from prompts and harness",
    "Delegation cap in place (prompt + deterministic ceiling)",
    "Conciseness and deliverable-length instructions present",
    "cache_read_input_tokens observed non-zero on repeat traffic",
    "Rate limits confirmed on the Opus 5 pool (separate from Opus 4.x)",
]
```

### Fast mode

Fast mode runs the same model at up to 2.5x higher output tokens per second at premium pricing ($10 / $50 per MTok).
It is Claude API only - not available on Amazon Bedrock, Google Cloud, or Microsoft Foundry - and draws on its own rate-limit pool.

```python
response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=4096,
    speed="fast",
    betas=["fast-mode-2026-02-01"],
    messages=[...],
)
```

---

## Cost Optimization

```python
OPUS_5_COST_LEVERS = {
    "effort_sweep": {
        "impact": "highest",
        "how": "step down to medium/low wherever evals hold; Opus 5 is unusually strong there",
    },
    "prompt_caching": {
        "impact": "high",
        "how": "512-token minimum; freeze the system prefix; cache reads cost ~0.1x",
    },
    "delegation_cap": {
        "impact": "high",
        "how": "each unnecessary subagent duplicates context establishment and reporting",
    },
    "delete_verification": {
        "impact": "medium",
        "how": "removing verification scaffolding cuts tokens with no quality loss",
    },
    "conciseness_prompt": {
        "impact": "medium",
        "how": "~20% shorter user-facing responses; effort will not do this for you",
    },
    "task_budgets": {
        "impact": "medium",
        "how": "agentic loops pace themselves and wrap up rather than being cut off",
    },
    "batch_api": {
        "impact": "medium",
        "how": "50% discount for non-latency-sensitive workloads",
    },
    "vision_downsampling": {
        "impact": "situational",
        "how": "only after measuring that fidelity is not needed",
    },
}
```

---

## Choosing Between Opus 5, Sonnet 5, and Fable 5

```python
MODEL_SELECTION = {
    "claude-opus-5": {
        "price": "$5 / $25",
        "pick_when": [
            "complex agentic coding and enterprise deliverables",
            "long-horizon autonomous runs at reasonable cost",
            "high-recall code review",
            "the default choice for demanding production work",
        ],
    },
    "claude-sonnet-5": {
        "price": "$3 / $15 ($2 / $10 intro through 2026-08-31)",
        "pick_when": [
            "near-Opus quality on coding and agentic work at lower cost",
            "high-volume production traffic",
            "latency-sensitive interactive products",
        ],
    },
    "claude-fable-5": {
        "price": "$10 / $50",
        "pick_when": [
            "the hardest unsolved problems in your workload",
            "multiday autonomous runs and first-shot correctness on complex specs",
            "explicitly chosen by the user - not the default upgrade path",
        ],
        "caveats": [
            "requires 30-day data retention (not available under ZDR)",
            "safety classifiers refuse offensive-cyber and life-sciences work",
        ],
    },
    "claude-haiku-4-5": {
        "price": "$1 / $5",
        "pick_when": ["classification, routing, moderation, high-volume simple tasks"],
    },
}
```

A useful hybrid: **Opus 5 as the orchestrator, Sonnet 5 or Haiku 4.5 as fan-out subagents.**
The parent makes judgment calls; the children mostly read files and report back.

---

## Conclusion

### Key Success Factors

1. **Subtract first.** Delete verification instructions, forced progress updates, and "delegate more" guidance before adding anything.
2. **Sweep effort, do not inherit it.** Start at `high`, step up to `xhigh` for hard agentic coding, step down to `medium`/`low` aggressively where evals hold.
3. **Prompt for length; effort will not do it.** Conciseness instruction for conversation, a separate one for written deliverables.
4. **Constrain scope and finish the whole task.** One instruction covers both scope creep and premature completion claims.
5. **Cap delegation.** Opus 5 over-delegates where Opus 4.8 under-delegated. Use both a prompt policy and a hard ceiling.
6. **Keep thinking on.** Prefer low effort over disabled thinking; disabled thinking is capped at `high` and brings two output artifacts.
7. **Front-load the specification.** One well-specified opening turn beats requirements accreted across interactive turns.
8. **Handle refusals and enable fallbacks.** `stop_reason: "refusal"` is a 200, not an exception.

### New in Opus 5 (summary)

| Feature | Detail |
|---|---|
| Thinking default | ON (adaptive) when `thinking` is omitted |
| Disabled thinking | Only at effort `high` or below; 400 at `xhigh`/`max` |
| Effort ladder | Full `low` through `max`, default `high` |
| Context | 1M tokens, default and maximum |
| Prompt cache minimum | 512 tokens (was 1024 on Opus 4.8) |
| `fallbacks: "default"` | Category-routed server-side fallback, beta `server-side-fallback-2026-07-01` |
| Mid-conversation tool changes | `tool_addition` / `tool_removal`, beta `mid-conversation-tool-changes-2026-07-01` |
| Mid-conversation system messages | `{"role": "system"}` in `messages[]`, no beta header |
| Fast mode | `speed: "fast"`, Claude API only, $10 / $50 |
| Rate limits | Separate pool from the combined Opus 4.x bucket |

### Quick Reference

```python
# The 90% configuration
client.messages.create(
    model="claude-opus-5",
    max_tokens=32000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    system=[{"type": "text", "text": SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=messages,
)

# The three prompt blocks almost every Opus 5 system prompt wants
#   1. conciseness         -> shorter user-facing responses
#   2. scope discipline    -> no scope creep, finish the whole task
#   3. delegation cap      -> only if subagents exist
#
# The three things to delete from an Opus 4.8 prompt
#   1. verification instructions
#   2. forced progress-update scaffolding
#   3. "delegate more" guidance
```

### When Opus 5 Is NOT The Right Choice

- **Simple classification, routing, or moderation at scale**: use Haiku 4.5.
- **High-volume production traffic where Sonnet-tier quality suffices**: use Sonnet 5 and spend the savings on volume.
- **Your single hardest unsolved problem, cost no object**: consider Fable 5, accepting its retention requirement and safety classifiers.
- **Offensive security or life-sciences research content**: Opus 5's safeguards may decline; plan fallbacks or use a different approach entirely.
