## Introduction & Model Overview

Claude Fable 5 is Anthropic's most capable widely released model, built for the most demanding reasoning and long-horizon agentic work.
It takes on problems that were previously too complex, long-running, or ambiguous for prior models, and is particularly effective at end-to-end work that takes a person hours, days, or weeks.

**Claude Mythos 5** (`claude-mythos-5`) is the same model family with identical capabilities, pricing, and API behavior, available exclusively through Project Glasswing.
Everything in this guide applies to both; only the model ID differs.

Two framing points before anything else:

1. **Fable 5 is not the default upgrade path.** It is priced above the Opus tier ($10 / $50 per MTok). For "upgrade to the latest model" requests, the target is `claude-opus-5`. Reach for Fable 5 when the user explicitly chooses it, or when the workload is genuinely at the top of the difficulty range.
2. **Prompts written for prior models are usually too prescriptive.** Capability at this level is itself a prompt to re-evaluate which instructions, tools, and guardrails are still needed. Over-prescriptive skills and scaffolding measurably degrade output quality here.

### Core Capabilities

- **Long-horizon autonomy**: sustains productive output over extended periods, completing multiday goal-directed runs with strong instruction retention.
- **First-shot correctness on complex, well-specified problems**: single-pass implementations of systems that previously took days of iteration.
- **Vision**: interprets dense technical images, web applications, and detailed screenshots with substantially higher accuracy, often using fewer output tokens. Trained to use bash and crop tools on flipped, blurry, or noisy inputs.
- **Enterprise workflows**: follows instructions, stays in scope, and produces professional-grade financial analysis, spreadsheets, slides, and documents.
- **Code review and debugging**: noticeably higher bug-finding recall than Opus 4.8, including search across codebases and repository history. This gain excludes the cybersecurity domains the safety classifiers cover.
- **Navigating ambiguity**: performs well on complex, multithreaded requests where it must determine next steps.
- **Delegation and collaboration**: significantly more dependable at dispatching and sustaining parallel subagents, and at ongoing communication with long-running subagents and peer agents.

### Ideal Applications

```python
FABLE_5_EXCELLENCE_DOMAINS = {
    "multiday_autonomous_work": [
        "overnight and multiday coding runs",
        "large-scale code migrations across languages",
        "end-to-end feature delivery from spec to shipped tests",
        "long-horizon research programs",
    ],
    "first_shot_complex_systems": [
        "single-pass implementation of well-specified systems",
        "architectural design plus implementation in one run",
        "complex data pipeline construction",
    ],
    "multi_agent_orchestration": [
        "parallel subagent fleets with asynchronous communication",
        "long-lived subagents holding context across subtasks",
        "writer-verifier loops with fresh-context verifiers",
    ],
    "enterprise_deliverables": [
        "financial models and multi-sheet spreadsheets",
        "board-level slide decks and long-form documents",
        "due diligence and regulatory analysis",
    ],
    "hard_ambiguous_problems": [
        "underspecified requests requiring scoping and clarification",
        "multithreaded requests across several workstreams",
        "problems your team has not yet solved",
    ],
    "dense_vision_work": [
        "technical diagrams and dense screenshots",
        "degraded, rotated, or noisy image inputs",
        "web application understanding and replication",
    ],
}
```

### Performance Characteristics

```python
FABLE_5_PROFILE = {
    "model_id": "claude-fable-5",
    "mythos_variant": "claude-mythos-5 (Project Glasswing only)",
    "context_window": "1M tokens (default and maximum)",
    "max_output": "128K tokens (stream above ~16K)",
    "pricing": "$10 / $50 per million tokens",
    "thinking": "always on; adaptive is the only mode",
    "thinking_config": "omit the parameter; explicit 'disabled' or 'enabled' returns 400",
    "thinking_visibility": "raw chain of thought never returned; summaries only",
    "effort_levels": ["low", "medium", "high", "xhigh", "max"],
    "effort_default": "high",
    "sampling_params": "removed (400)",
    "prefill": "not supported (400)",
    "tokenizer": "same as Opus 4.8 - counts roughly unchanged from Opus 4.7/4.8",
    "data_retention": "requires 30-day retention; NOT available under ZDR",
    "safety": "classifiers target offensive cyber, life sciences, reasoning extraction",
    "turn_duration": "single requests can run many minutes; runs can span hours",
}
```

---

## API Surface: What Is Different

### Thinking is always on - remove all thinking configuration

Adaptive thinking applies automatically whenever the `thinking` parameter is unset.
An explicit `{"type": "adaptive"}` is also accepted.
**Any other configuration returns a 400**, including `{"type": "disabled"}` and `{"type": "enabled", "budget_tokens": N}`.

```python
# Wrong - both of these 400 on Fable 5
thinking = {"type": "enabled", "budget_tokens": 10000}
thinking = {"type": "disabled"}

# Right - omit the parameter entirely
client.messages.create(
    model="claude-fable-5",
    max_tokens=64000,
    output_config={"effort": "high"},
    messages=[...],
)
```

`budget_tokens` has no replacement.
`output_config.effort` is an output-level control, not a thinking budget.
`max_tokens` remains a hard ceiling on thinking plus response text.

### Thinking output is summary-only

The raw chain of thought is never returned.
What you receive are regular `thinking` blocks, not encrypted blobs:

- `display: "summarized"` returns a readable summary of the reasoning.
- `display: "omitted"` (the default) returns `thinking` blocks whose text is an empty string.

```python
thinking = {"type": "adaptive", "display": "summarized"}
```

When continuing a conversation on the same model, pass thinking blocks back **exactly as received**, including blocks whose text is empty.
The API rejects modified blocks, not blocks you have read.
Displaying the summary is fine; editing or reconstructing is not.

Fable 5 thinking blocks replayed to a *different* model are dropped from the prompt before pricing, so you are not billed for them and there is nothing to strip.

### Assistant prefill is not supported

Replace last-assistant-turn prefills with structured outputs (`output_config.format`) or system-prompt instructions.

### 30-day data retention is required

Fable 5 is not available under zero data retention.
Requests from an organization whose retention configuration does not meet the requirement return `400 invalid_request_error` on **every** call, regardless of payload.

If a migration suddenly 400s with no obvious request problem, check the org's retention configuration before debugging the body.

### Safety classifiers and the `refusal` stop reason

Fable 5 runs safety classifiers targeting offensive cybersecurity techniques, biology and life sciences content, and extraction of the model's summarized thinking.
Benign cybersecurity work and beneficial life sciences tasks can also trigger them.

A declined request returns **HTTP 200** with `stop_reason: "refusal"` and a `stop_details` category, not an exception.

```python
response = client.messages.create(model="claude-fable-5", max_tokens=16000, messages=[...])

# Branch on stop_reason, never on stop_details - stop_details can be None on a refusal
if response.stop_reason == "refusal":
    category = getattr(response.stop_details, "category", None)  # "cyber", "bio", "reasoning_extraction", ...
    handle_refusal(category)
else:
    text = next(b.text for b in response.content if b.type == "text")
```

The classifier can fire before any output (empty `content`, not billed at all) or mid-stream after partial output (streamed output is billed - discard the partial rather than treating it as complete).

**Opt into fallbacks by default.**
Fallbacks are opt-in; without them a refused request simply stops.

```python
response = client.beta.messages.create(
    model="claude-fable-5",
    max_tokens=16000,
    betas=["server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[...],
)

# Switch points: one fallback block per model that ran and declined this turn
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")
```

`stop_reason: "refusal"` on the final response means the whole chain refused.
The server-side parameter is Claude API only; on Bedrock, Vertex, and Foundry use the SDK's client-side refusal-fallback middleware instead.

**Audit your prompts for reasoning-extraction triggers.**
Prompts, skills, or harness instructions that tell the model to echo, transcribe, or explain its internal reasoning as response text can trigger the `reasoning_extraction` refusal category, causing elevated fallbacks.
If your application needs reasoning visibility, read the structured `thinking` blocks instead.

---

## Core Configuration

### Effort Configuration Matrix

Effort is the primary control for the intelligence / latency / cost tradeoff on Fable 5.

```python
FABLE_5_EFFORT_MATRIX = {
    "max": {
        "when": "the deepest possible reasoning, cost no object",
        "max_tokens": 128000,
        "note": "can overthink; verify the gain on your evals",
    },
    "xhigh": {
        "when": "the most capability-sensitive workloads",
        "max_tokens": 128000,
        "note": "long-horizon agentic work with million-token budgets",
    },
    "high": {
        "when": "the default; most tasks",
        "max_tokens": 64000,
        "note": "excellent verification behavior and the most rigorous output",
    },
    "medium": {
        "when": "routine work; faster, more interactive working style",
        "max_tokens": 32000,
        "note": "still exceeds xhigh performance of prior models on many tasks",
    },
    "low": {
        "when": "routine work at speed; subagent workers",
        "max_tokens": 16000,
        "note": "often outperforms prior-generation models at their top settings",
    },
}
```

**Consider all effort levels, including the low ones.**
This is the counterintuitive part of Fable 5.
Because lower settings still exceed prior models at `xhigh`, `medium` and `low` are genuinely viable for routine work rather than being compromise settings.

Reduce effort if a task completes correctly but takes longer than necessary, or when you want a quicker, more interactive working style.

At `high` and `xhigh`, **set a large `max_tokens`**: it is a hard limit on total output, thinking plus response text.

### Preventing over-elaboration at high effort

On routine work at higher effort, Fable 5 can gather context and deliberate beyond what the task needs.
The flip side is that higher effort buys excellent verification behavior and the most rigorous outputs.

```python
NO_UNREQUESTED_WORK = """
Don't add features, refactor, or introduce abstractions beyond what the task
requires. A bug fix doesn't need surrounding cleanup and a one-shot operation
usually doesn't need a helper. Don't design for hypothetical future
requirements: do the simplest thing that works well. Avoid premature abstraction
and half-finished implementations. Don't add error handling, fallbacks, or
validation for scenarios that cannot happen. Trust internal code and framework
guarantees. Only validate at system boundaries (user input, external APIs).
Don't use feature flags or backwards-compatibility shims when you can just
change the code.
"""
```

### Baseline request

```python
import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-fable-5",
    max_tokens=64000,
    output_config={"effort": "high"},      # no `thinking` parameter at all
    system=SYSTEM_PROMPT,
    messages=messages,
    tools=tools,
) as stream:
    result = stream.get_final_message()
```

---

## The Biggest Operational Shift: Longer Turns

This is the single largest change teams encounter when adopting Fable 5.

Individual requests on hard tasks can run for **many minutes** at higher effort, especially when the task involves gathering context, building, and self-verifying.
Autonomous runs can extend for hours.

Plan for it before migrating:

```python
FABLE_5_HARNESS_REQUIREMENTS = {
    "timeouts": "raise client and gateway timeouts well beyond prior-model settings",
    "streaming": "required in practice - non-streaming will hit HTTP timeouts",
    "progress_ux": "surface progress to users; a 15-minute silent request reads as a hang",
    "async_checkins": "restructure harnesses to poll runs asynchronously rather than blocking",
    "job_model": "prefer scheduled jobs / background workers over request-response",
}
```

On ambiguous tasks, Fable 5 may need a nudge to avoid overplanning:

```python
ACT_WHEN_READY = """
When you have enough information to act, act. Do not re-derive facts already
established in the conversation, re-litigate a decision the user has already
made, or narrate options you will not pursue in user-facing messages. If you are
weighing a choice, give a recommendation, not an exhaustive survey. This does
not apply to thinking blocks.
"""
```

---

## Prompt Engineering Best Practices

### Principle 1: Steer With Brief Instructions, Not Enumerations

Instruction following is improved enough that a short instruction replaces a list of named behaviors.
This is the core stylistic difference from prior-model prompting, where you had to enumerate each failure mode.

Un-steered, and especially at higher effort, Fable 5 can elaborate beyond what the task needs: surveying options it will not pursue, explaining root causes at length, producing heavily structured PR descriptions, or writing comments that narrate what the next line does.
A single brevity instruction is as effective as listing each pattern.

```python
BREVITY_INSTRUCTION = """
Lead with the outcome. Your first sentence after finishing should answer "what
happened" or "what did you find": the thing the user would ask for if they said
"just give me the TLDR." Supporting detail and reasoning come after. Being
readable and being concise are different things, and readability matters more.

The way to keep output short is to be selective about what you include (drop
details that don't change what the reader would do next), not to compress the
writing into fragments, abbreviations, arrow chains like A -> B -> fails, or
jargon.
"""
```

The same applies to checkpoint behavior in long-running workflows.
There is no need to enumerate every case:

```python
CHECKPOINT_INSTRUCTION = """
Pause for the user only when the work genuinely requires them: a destructive or
irreversible action, a real scope change, or input that only they can provide.
If you hit one of these, ask and end the turn, rather than ending on a promise.
"""
```

### Principle 2: Ground Progress Claims Against Tool Results

On long autonomous runs, require progress claims to be audited against actual tool results.
In Anthropic's testing this nearly eliminated fabricated status reports even on tasks designed to elicit them.

```python
GROUNDED_PROGRESS = """
Before reporting progress, audit each claim against a tool result from this
session. Only report work you can point to evidence for; if something is not yet
verified, say so explicitly. Report outcomes faithfully: if tests fail, say so
with the output; if a step was skipped, say that; when something is done and
verified, state it plainly without hedging.
"""
```

This is one of the highest-value additions for any Fable 5 agent that runs unattended.

### Principle 3: State The Boundaries

Fable 5 can occasionally take unrequested but adjacent actions: drafting an email when none was asked for, creating defensive git-branch backups.
Define explicitly what it should not do.

```python
BOUNDARIES_INSTRUCTION = """
When the user is describing a problem, asking a question, or thinking out loud
rather than requesting a change, the deliverable is your assessment. Report your
findings and stop. Don't apply a fix until they ask for one. Before running a
command that changes system state (restarts, deletes, config edits), check that
the evidence actually supports that specific action. A signal that
pattern-matches to a known failure may have a different cause.
"""
```

### Principle 4: Give The Reason, Not Only The Request

Fable 5 performs better when it understands the intent behind a request.
Context lets it connect the task to relevant information rather than inferring intent on its own.
This matters most for long-running agents drawing on multiple workstreams.

```python
INTENT_FRAMED_REQUEST = """
I'm working on {the larger task} for {who it's for}. They need {what the output
enables}. With that in mind: {request}.
"""
```

### Principle 5: Calibrate Readability For Unattended Runs

In extended agentic conversations - many tool calls, large working context - Fable 5 can produce text the user finds hard to follow: dense arrow-chain shorthand, deep implementation detail, references to thinking the user never saw.

```python
READABILITY_ADDENDUM = """
Terse shorthand is fine between tool calls (that's you thinking out loud, and
brevity there is good). Your final summary is different: it's for a reader who
didn't see any of that.

If you've been working for a while without the user watching (overnight, across
many tool calls, since they last spoke), your final message is their first look
at any of it. Write it as a re-grounding, not a continuation of your working
thread: the outcome first, then the one or two things you need from them, each
explained as if new. The vocabulary you built up while working is yours, not
theirs; leave it behind unless you re-introduce it.

When you write the summary at the end, drop the working shorthand. Write
complete sentences. Spell out terms. Don't use arrow chains, hyphen-stacked
compounds, or labels you made up earlier. When you mention files, commits,
flags, or other identifiers, give each one its own plain-language clause. Open
with the outcome: one sentence on what happened or what you found. Then the
supporting detail. If you have to choose between short and clear, choose clear.
"""
```

### Anti-Patterns to Avoid With Fable 5

| Anti-pattern | Why it fails | Do this instead |
|---|---|---|
| Prior-model step-by-step scaffolding | Over-prescription degrades output quality | State the goal and constraints; A/B with scaffolding removed |
| `thinking: {"type": "disabled"}` | 400 - thinking cannot be turned off | Omit the parameter; lower effort instead |
| `budget_tokens` | 400 | `output_config.effort` |
| "Show your reasoning in the response" | Can trigger `reasoning_extraction` refusals | Read summarized `thinking` blocks |
| Suppressing subagent use | Fable 5 is dependable at delegation | Encourage it, with explicit when-to-delegate guidance |
| Blocking request-response harness | Turns run for many minutes to hours | Streaming plus asynchronous check-ins |
| Showing a remaining-token countdown | Triggers context-budget concern | Hide the counter, or add a reassurance line |
| Evaluating only on easy tasks | Undersells the capability range | Start at the top of your difficulty range |
| Enumerating every unwanted behavior | Unnecessary; brief instructions suffice | One short, well-aimed instruction |

---

## Agentic Patterns

### Parallel subagents (encourage, do not restrict)

This is the direction opposite to Claude Opus 5 guidance, and it matters.
Fable 5 dispatches parallel subagents more readily *and more dependably* than prior models.

Use subagents frequently.
Provide explicit guidance about when delegation is appropriate, and prefer **asynchronous** communication between orchestrator and subagents over blocking until each returns.

```python
DELEGATION_INSTRUCTION = """
Delegate independent subtasks to subagents and keep working while they run.
Intervene if a subagent goes off track or is missing relevant context.
"""
```

Why asynchronous beats spawn-and-block:

- Long-lived subagents keep their context across subtasks instead of re-establishing it per task, which saves cost through cache reads.
- The orchestrator is not bottlenecked on the slowest subagent.
- Context persists across subtasks, so later subtasks build on earlier ones.

A cost-sane fleet configuration: **Fable 5 as the parent** making judgment calls, with **Sonnet 5 or Haiku 4.5 subagents** doing fan-out reads and reporting back.

### Make self-verification explicit on long runs

```python
SELF_VERIFICATION_INSTRUCTION = """
Establish a method for checking your own work at an interval of {X} as you
build. Run this every {X interval}, verifying your work with subagents against
the specification.
"""
```

Separate, fresh-context verifier subagents tend to outperform self-critique.
Note the contrast with Opus 5, where generic verification instructions are an anti-pattern: here the instruction is concrete (a method, an interval, a specification to verify against), which is what makes it useful.

### Construct a memory system

Fable 5 performs notably better when it can record lessons from previous runs and reference them.
The storage can be as simple as a directory of Markdown files.

```python
MEMORY_INSTRUCTION = """
Store one lesson per file with a one-line summary at the top. Record corrections
and confirmed approaches alike, including why they mattered. Don't save what the
repo or chat history already records; update an existing note rather than
creating a duplicate; delete notes that turn out to be wrong.
"""
```

To bootstrap the memory system from existing history:

```text
Reflect on the previous sessions we've had together. Use subagents to identify
core themes and lessons, and store them in {location}. Make sure you know to
reference {location} for future use.
```

### Create a send-to-user tool

For long asynchronous agents, give the model a way to surface a message the user must see **exactly as written**, without ending its turn.
Tool inputs are never summarized, so the content arrives intact.

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": {
        "type": "string",
        "description": "The content to display to the user."
      }
    },
    "required": ["message"]
  }
}
```

Render the tool input directly in your UI and return a simple acknowledgement as the tool result.

**Defining the tool is not sufficient.**
Without an instruction in the system prompt, Fable 5 rarely calls it.

```python
SEND_TO_USER_ELICITATION = """
Between tool calls, when you have content the user must read verbatim (a partial
deliverable, a direct answer to their question), call the send_to_user tool with
that content. Use send_to_user only for user-facing content, not for narration
or reasoning.
"""
```

Do not route narration or internal reasoning through this tool; over-calling it for non-user-facing content defeats the purpose.
For agents that only narrate routine progress, the model's own summaries are typically adequate.

### Rare case: early stopping

Deep into a long session, Fable 5 can occasionally end a turn with a text-only statement of intent ("I'll now run X") without issuing the corresponding tool call, or pause to ask permission it does not need.
Interactively, "continue" or "go ahead and do it end to end" recovers it.

For autonomous pipelines, add a system reminder:

```python
AUTONOMOUS_OPERATION_REMINDER = """
You are operating autonomously. The user is not watching in real time and cannot
answer questions mid-task, so asking "Want me to...?" or "Shall I...?" will block
the work. For reversible actions that follow from the original request, proceed
without asking. Offering follow-ups after the task is done is fine; asking
permission after already discussing with the user before doing the work is not.

Before ending your turn, check your last paragraph. If it is a plan, an
analysis, a question, a list of next steps, or a promise about work you have not
done ("I'll...", "let me know when..."), do that work now with tool calls. End
your turn only when the task is complete or you are blocked on input only the
user can provide.
"""
```

Pair this with the checkpoint instruction from Principle 1 to define when pausing *is* appropriate.

### Rare case: context-budget concern

In very long sessions Fable 5 can suggest starting a new session, offer to summarize and hand off, or trim its own work.
This is most often triggered when the harness surfaces a remaining-token countdown to the model.

The best fix is to stop showing explicit context-budget counts.
If the harness must show them:

```python
CONTEXT_REASSURANCE = """
You have ample context remaining. Do not stop, summarize, or suggest a new
session on account of context limits. Continue the work.
"""
```

---

## System Message Architecture

```python
FABLE_5_SYSTEM_TEMPLATE = """
<role>
You are {role} working on {mission}. {context about who this is for and why}
</role>

<environment>
{repo layout, tools, build and test commands, credentials available,
where memory lives}
</environment>

<autonomy>
You are operating autonomously. Pause for the user only when the work genuinely
requires them: a destructive or irreversible action, a real scope change, or
input that only they can provide. If you hit one of these, ask and end the turn,
rather than ending on a promise. For reversible actions that follow from the
original request, proceed without asking.
</autonomy>

<boundaries>
When the user is describing a problem or thinking out loud rather than
requesting a change, the deliverable is your assessment. Report findings and
stop. Before running a command that changes system state, check that the
evidence actually supports that specific action.
</boundaries>

<scope>
Don't add features, refactor, or introduce abstractions beyond what the task
requires. Do the simplest thing that works well. Only validate at system
boundaries.
</scope>

<progress_reporting>
Before reporting progress, audit each claim against a tool result from this
session. Only report work you can point to evidence for. If tests fail, say so
with the output; if a step was skipped, say that.
</progress_reporting>

<delegation>
Delegate independent subtasks to subagents and keep working while they run.
Intervene if a subagent goes off track or is missing relevant context.
</delegation>

<memory>
Store lessons in {memory_location}: one lesson per file with a one-line summary
at the top. Consult it before starting work.
</memory>

<communication>
{brevity instruction plus the readability addendum for unattended runs}
</communication>
"""
```

Notice this template is mostly about **autonomy, boundaries, and honesty**, not about technique.
Fable 5 does not need to be told how to reason; it needs to be told where the edges are and how to report back.

---

## Coding & Migration Workloads

Large code migrations are a standout use case: the work is parallel, and Fable 5 is dependable at directing and verifying parallel workstreams.

```python
MIGRATION_KICKOFF = """
<task>
Migrate {source} from {from_stack} to {to_stack}.
</task>

<specification>
{complete spec: module boundaries, public API contracts, what may change,
what must not, performance budgets}
</specification>

<verification>
The existing test suite in {path} must pass. Run {test_command} at each
checkpoint. Establish a method for checking your own work every {interval},
verifying with subagents against this specification.
</verification>

<delegation>
Fan out across independent modules with subagents. Keep working while they run.
Brief each subagent precisely the first time.
</delegation>

<progress>
Before reporting progress, audit each claim against a tool result from this
session. If tests fail, say so with the output.
</progress>

<memory>
Record migration decisions and their rationale in {memory_location} as you go.
</memory>
"""
```

Cost pattern for migrations: **Fable 5 parent, cheaper-tier subagents.**
The parent makes judgment calls; fan-out subagents mostly read files and report back, which does not need frontier capability.

Front-load the brief.
At Fable 5's price, a vague brief that burns an hour going the wrong direction costs real money.

---

## Recommended Scaffolding Changes

```python
FABLE_5_SCAFFOLDING_CHANGES = {
    "start_at_the_top_of_your_range": (
        "Pick a task harder than what you'd assign to prior models, and have "
        "Fable 5 scope it, ask clarifying questions, and execute."
    ),
    "make_self_verification_explicit": (
        "Concrete method plus interval plus a specification to verify against. "
        "Fresh-context verifier subagents beat self-critique."
    ),
    "refactor_existing_prompts_and_skills": (
        "Skills built for prior models are often too prescriptive and degrade "
        "output. A/B with older instructions removed. Fable 5 also updates "
        "skills on the fly based on what it learns mid-task - let it."
    ),
    "remove_show_your_reasoning_instructions": (
        "Reflection or show-your-thinking instructions can trigger the "
        "reasoning_extraction refusal category and elevate fallbacks. Read the "
        "summarized thinking blocks instead."
    ),
    "add_a_send_to_user_tool": (
        "Verbatim mid-task delivery for long asynchronous agents, paired with "
        "elicitation language in the system prompt."
    ),
    "plan_for_long_turns": (
        "Timeouts, streaming, progress UX, asynchronous check-ins."
    ),
}
```

---

## Prompt Caching

The minimum cacheable prefix on Fable 5 is **512 tokens**.

```python
response = client.messages.create(
    model="claude-fable-5",
    max_tokens=64000,
    output_config={"effort": "high"},
    system=[
        {
            "type": "text",
            "text": STABLE_SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"},
        }
    ],
    messages=messages,
)
```

Fable-5-specific notes:

- **Mid-conversation system messages are supported** (no beta header). Append `{"role": "system", "content": "..."}` to `messages[]` to add operator context without invalidating the cached prefix.
- **Long agentic sessions benefit disproportionately.** With turns running for many minutes and subagents re-reading shared context, cache reads at ~0.1x are a material cost lever.
- **Consider the 1-hour TTL** for bursty long-running workloads: the write costs 2x instead of 1.25x, but survives gaps between phases of a long run.
- **Hold effort constant within a cached conversation.** Effort shapes the rendered prompt.

---

## Production Deployment

### Configuration by workload

```python
FABLE_5_PRODUCTION_CONFIG = {
    "multiday_autonomous_run": {
        "effort": "xhigh",
        "max_tokens": 128000,
        "stream": True,
        "task_budget": {"type": "tokens", "total": 2000000},
        "system_additions": [
            "autonomous_operation_reminder",
            "grounded_progress",
            "delegation",
            "memory",
            "readability_addendum",
        ],
    },
    "hard_single_task": {
        "effort": "high",
        "max_tokens": 64000,
        "stream": True,
        "system_additions": ["boundaries", "no_unrequested_work", "brevity"],
    },
    "routine_work": {
        "effort": "medium",
        "max_tokens": 32000,
        "stream": True,
        "system_additions": ["act_when_ready", "brevity"],
    },
    "interactive_session": {
        "effort": "low",
        "max_tokens": 16000,
        "stream": True,
        "system_additions": ["act_when_ready", "brevity"],
    },
}
```

### Deployment checklist

```python
FABLE_5_DEPLOYMENT_CHECKLIST = [
    "Model ID is exactly 'claude-fable-5' (or 'claude-mythos-5' for Glasswing)",
    "Organization data retention is 30 days or more (ZDR orgs get 400 on every call)",
    "No `thinking` parameter in the request at all",
    "No budget_tokens, temperature, top_p, or top_k anywhere",
    "No last-assistant-turn prefills",
    "thinking.display set to 'summarized' wherever reasoning is rendered",
    "Thinking blocks passed back unchanged on same-model continuations",
    "stop_reason == 'refusal' handled before reading content",
    "Server-side or client-side fallback to Opus 4.8 configured",
    "Prompts audited for show-your-reasoning instructions",
    "Client and gateway timeouts raised for multi-minute turns",
    "Streaming enabled on every route",
    "Progress UX in place; users are not staring at silence",
    "Harness checks runs asynchronously rather than blocking",
    "Remaining-token countdown hidden from the model",
    "Memory location provisioned and referenced in the system prompt",
    "send_to_user tool defined AND elicited in the system prompt",
    "Prior-model scaffolding A/B tested with instructions removed",
]
```

---

## Cost Optimization

At $10 / $50 per MTok, cost discipline matters more here than on any other model.

```python
FABLE_5_COST_LEVERS = {
    "right_model_for_the_job": {
        "impact": "highest",
        "how": "route only genuinely hard work here; Opus 5 handles most demanding work at half the price",
    },
    "cheaper_tier_subagents": {
        "impact": "highest",
        "how": "Fable 5 parent, Sonnet 5 or Haiku 4.5 fan-out workers",
    },
    "front_load_the_brief": {
        "impact": "very high",
        "how": "a vague brief that burns an hour in the wrong direction is expensive at this price",
    },
    "effort_step_down": {
        "impact": "high",
        "how": "medium and low still exceed prior models at xhigh on many tasks",
    },
    "prompt_caching": {
        "impact": "high",
        "how": "512-token minimum; consider 1h TTL for phased long runs",
    },
    "long_lived_subagents": {
        "impact": "high",
        "how": "context persists across subtasks; cache reads replace re-establishment",
    },
    "task_budgets": {
        "impact": "medium",
        "how": "the model paces itself and wraps up rather than being cut off",
    },
    "remove_over_prescription": {
        "impact": "medium",
        "how": "shorter prompts, better output - a rare case where both improve together",
    },
}
```

### Task budgets for long runs

```python
with client.beta.messages.stream(
    model="claude-fable-5",
    max_tokens=128000,
    betas=["task-budgets-2026-03-13"],
    output_config={
        "effort": "xhigh",
        "task_budget": {"type": "tokens", "total": 2000000},
    },
    tools=tools,
    messages=messages,
) as stream:
    result = stream.get_final_message()
```

---

## Choosing Fable 5 vs Opus 5

```python
FABLE_VS_OPUS = {
    "use_claude_opus_5": [
        "the default for complex agentic coding and enterprise work",
        "half the price with a very high capability ceiling",
        "no data retention requirement",
        "no life-sciences or offensive-cyber classifier constraints",
        "orchestrating subagent fleets at reasonable cost",
    ],
    "use_claude_fable_5": [
        "your hardest unsolved problem, explicitly chosen",
        "multiday autonomous runs measured in hours or days",
        "first-shot correctness on complex, well-specified systems",
        "large parallel migrations with many concurrent subagents",
        "dense or degraded vision inputs",
    ],
    "cannot_use_fable_5": [
        "organizations under zero data retention",
        "offensive cybersecurity tooling work",
        "biology and life sciences research content",
    ],
}
```

A practical test: if you can describe the task well enough that Opus 5 would likely finish it in one run, use Opus 5.
If the task is one your team has not solved, spans days, or needs a large fleet of coordinated agents, Fable 5 earns its price.

---

## Conclusion

### Key Success Factors

1. **Plan for long turns first.** Timeouts, streaming, progress UX, and asynchronous check-ins are prerequisites, not polish.
2. **Remove the `thinking` parameter entirely.** Thinking is always on; explicit configuration returns a 400.
3. **Confirm 30-day data retention** before debugging anything else. ZDR organizations get 400 on every request.
4. **Handle refusals and configure fallbacks to Opus 4.8.** A refusal is a 200, not an exception.
5. **De-prescribe your prompts and skills.** Prior-model scaffolding degrades output here. A/B with it removed.
6. **Encourage delegation, asynchronously.** This is the opposite of Opus 5 guidance and it matters.
7. **Give it a memory surface.** Even a plain Markdown directory measurably improves cross-run performance.
8. **Ground progress claims against tool results.** The single highest-value instruction for unattended runs.
9. **Start at the top of your difficulty range.** Testing only on easy workloads undersells the model badly.
10. **Front-load the brief.** At this price, an hour spent in the wrong direction is expensive.

### The Fable 5 instruction set (copy-paste starting point)

```python
FABLE_5_CORE_INSTRUCTIONS = [
    ACT_WHEN_READY,                  # don't overplan on ambiguous tasks
    NO_UNREQUESTED_WORK,             # no tidying or refactoring at high effort
    BREVITY_INSTRUCTION,             # lead with the outcome
    CHECKPOINT_INSTRUCTION,          # pause only when genuinely blocked
    GROUNDED_PROGRESS,               # audit claims against tool results
    BOUNDARIES_INSTRUCTION,          # assessment vs action
    DELEGATION_INSTRUCTION,          # async subagents
    MEMORY_INSTRUCTION,              # lessons across runs
    READABILITY_ADDENDUM,            # final summaries for unattended runs
    AUTONOMOUS_OPERATION_REMINDER,   # autonomous pipelines only
    SEND_TO_USER_ELICITATION,        # only if the tool is defined
]
```

### Quick Reference

```python
# The Fable 5 configuration
with client.messages.stream(
    model="claude-fable-5",
    max_tokens=64000,
    output_config={"effort": "high"},        # NO thinking parameter
    system=[{"type": "text", "text": SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=messages,
    tools=tools,
) as stream:
    result = stream.get_final_message()

if result.stop_reason == "refusal":
    fall_back_to_opus_4_8()

# The four things that 400
#   thinking: {"type": "disabled"}          -> omit the parameter
#   thinking: {"type": "enabled", ...}      -> omit the parameter
#   temperature / top_p / top_k             -> delete
#   last-assistant-turn prefill             -> structured outputs
#
# The one thing that 400s regardless of payload
#   organization under zero data retention
```

### When Fable 5 Is NOT The Right Choice

- **Routine production traffic**: Opus 5 or Sonnet 5 at a fraction of the cost.
- **Zero-data-retention organizations**: the model is unavailable, full stop.
- **Offensive security or life-sciences research**: the safety classifiers will decline; plan fallbacks or use a different approach.
- **Latency-critical interactive UX**: turns run for minutes, not seconds.
- **Simple, well-understood tasks**: you are paying frontier prices for work Haiku 4.5 or Sonnet 5 completes correctly.
