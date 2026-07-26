## Introduction & How To Use This Guide

This is the foundational reference for prompt engineering across every model in this knowledge base.
Start here, then layer the model-specific guide on top.

The split is deliberate: **this file covers what is true regardless of which model you target**, and the model files cover where a specific model diverges from that baseline.
When the two conflict, the model file wins - a model-specific behavior always overrides a general principle.

### Knowledge base map

```python
KNOWLEDGE_BASE = {
    "prompt-guide.md": "Foundations. Architecture, XML, examples, reasoning, output control, agentic patterns, QA. START HERE.",
    "claude-fable-5.md": "Frontier tier. Always-on thinking, multiday autonomy, async subagents, memory systems.",
    "claude-opus-5.md": "Default for complex agentic coding. Prompt subtraction, delegation caps, scope discipline.",
    "claude-sonnet-5.md": "Speed plus intelligence. Tokenizer shift, effort ladder, literal instruction following.",
    "claude-opus-4-5.md": "Prior-generation Opus. Extended thinking, effort parameter, agentic workflows.",
    "claude-sonnet-4-5.md": "Prior-generation Sonnet. XML mastery, prefilling, tool orchestration, 200K context.",
    "claude-haiku-4-5.md": "Speed and volume. Classification, routing, moderation, cost-efficient deployment.",
    "gemini-3.md": "Gemini 3 Pro. Deep Think, goal-based prompting, 1M+ context, structured JSON.",
}
```

### The one-paragraph version

Write prompts the way you would brief a brilliant new colleague who has no context on your organization.
Be explicit about the output you want, explain why it matters, show two to five diverse examples, structure the whole thing with XML tags so the model can tell instructions from data, and state your quality bar in checkable terms rather than adjectives.
Everything else in this guide is elaboration on that paragraph.

---

## Core Principles

### Principle 1: Treat the model as a brilliant but new employee

The model is capable but lacks context on your norms, your workflows, and what "good" means in your organization.
Precision in the brief is the single highest-leverage variable in prompt quality.

```python
# Less effective
"Create an analytics dashboard"

# More effective
"""Create an analytics dashboard. Include as many relevant features and
interactions as possible. Go beyond the basics to create a fully-featured
implementation."""
```

If you want above-and-beyond behavior, **ask for it explicitly**.
Do not rely on the model inferring ambition from a terse prompt.

### Principle 2: Give the reason, not just the rule

Explaining *why* an instruction exists lets the model generalize correctly to cases you did not enumerate.
This is one of the highest-return-per-word techniques available.

```python
# Less effective - a rule with no reasoning to generalize from
"NEVER use ellipses"

# More effective - the model now handles adjacent cases correctly
"""Your response will be read aloud by a text-to-speech engine, so never use
ellipses since the text-to-speech engine will not know how to pronounce them."""
```

The same applies at task level.
"I'm building X for Y, who needs it to do Z. With that in mind: {request}" consistently outperforms the bare request.

### Principle 3: Positive instructions over negative

Tell the model what to do, not what to avoid.
Negative instructions require the model to hold a prohibition in mind while generating, and they leave the target behavior undefined.

| Instead of | Write |
|---|---|
| "Do not use markdown" | "Write in smoothly flowing prose paragraphs" |
| "Don't be verbose" | "Lead with the outcome in one sentence, then supporting detail" |
| "Avoid technical jargon" | "Write for a reader who is smart but new to this domain" |
| "Don't make things up" | "Cite the specific passage you are relying on before answering" |

This extends to examples: **positive examples showing the target style outperform negative examples showing what to avoid.**

### Principle 4: Show, do not just tell

Examples are the most reliable way to steer output format, tone, and structure.
A short instruction plus three good examples beats a long instruction with none.

### Principle 5: Match prompt style to desired output

The formatting of your prompt influences the formatting of the response.
If you want prose, write the prompt in prose.
If your output should contain no markdown, removing markdown from your prompt measurably reduces markdown in the response.

### The golden rule test

> Show your prompt to a colleague with minimal context on the task and ask them to follow it.
> If they would be confused, the model will be too.

Run this test before adding technique.
Most underperforming prompts are underspecified, not under-engineered.

---

## Prompt Architecture

### The optimal component order

Assemble prompts in this order unless a long-context exception applies.

```python
OPTIMAL_COMPONENT_ORDER = [
    (1, "role",            "Role / expertise definition - who the model is being"),
    (2, "context",         "Background, motivation, environment, audience"),
    (3, "instructions",    "The task itself, as numbered steps when order matters"),
    (4, "examples",        "3-5 diverse samples wrapped in <examples>"),
    (5, "output_format",   "Exact structure required, ideally XML or a schema"),
    (6, "quality_criteria","Checkable standards and constraints"),
    (7, "input",           "The actual data, last, in its own tag"),
]
```

Why this order:

- **Role and context first** because they condition everything that follows.
- **Instructions before examples** so the examples are read as illustrations of a known task rather than as the task definition.
- **Format and quality criteria after examples** so they act as a final filter rather than being diluted by the examples.
- **Input last** because the model attends most strongly to the end of the prompt, and because it keeps the stable prefix cacheable.

That last point matters operationally.
Everything above the input is a cache-friendly prefix if you keep it byte-identical between requests.

### The long-context exception

When your input exceeds roughly 20K tokens, invert the top of the structure: **put the long documents above the instructions**.

```python
LONG_CONTEXT_ORDER = [
    (1, "documents",       "Long inputs at the very top, in <documents> tags"),
    (2, "role",            "Role / expertise definition"),
    (3, "context",         "Background and motivation"),
    (4, "instructions",    "The task"),
    (5, "examples",        "If used"),
    (6, "output_format",   "Structure required"),
    (7, "quality_criteria","Checkable standards"),
]
```

Queries placed at the end, after long documents, improve response quality by up to roughly 30% in testing, especially on complex multi-document inputs.

### Complexity tiers and technique selection

Match technique to task complexity.
Over-engineering a simple task degrades output as reliably as under-engineering a hard one.

| Complexity | Signals | Techniques |
|---|---|---|
| **Simple** | One step, unambiguous, no domain nuance | Clear instruction, explicit output format. Nothing else. |
| **Moderate** | Format consistency matters, some domain knowledge | Add few-shot examples, XML structure, a role |
| **Complex** | Multi-step reasoning, tradeoffs, ambiguity | Add reasoning scaffolds, explicit quality criteria, decomposition |
| **Advanced** | Long-horizon, autonomous, multi-agent | Adaptive thinking, effort tuning, state management, subagent orchestration |

The most common mistake in production prompts is applying Advanced-tier machinery to a Moderate-tier task.
Symptoms: a 2000-token system prompt for a classification task, chain-of-thought scaffolding on a lookup, or subagent orchestration for something a single grep would answer.

### Full skeleton

```python
PROMPT_SKELETON = """
<role>
You are {expert_role} with deep expertise in {domain}. {defining_characteristic}
</role>

<context>
{background}
{why this matters / what the output enables}
{audience and their level}
</context>

<instructions>
1. {first step}
2. {second step}
3. {third step}
</instructions>

<examples>
<example index="1">
<input>{example_1_input}</input>
<output>{example_1_output}</output>
</example>

<example index="2">
<input>{example_2_input}</input>
<output>{example_2_output}</output>
</example>
</examples>

<output_format>
{exact structure required}
</output_format>

<quality_criteria>
- {checkable standard 1}
- {checkable standard 2}
</quality_criteria>

<input>
{actual_input}
</input>
"""
```

---

## XML Structuring

### Why XML

XML tags let the model unambiguously separate instructions from data, examples from the real input, and one document from another.
This matters most when a prompt mixes content types, which is nearly all production prompts.

The failure mode XML prevents is subtle: without delimiters, a user-supplied input containing something instruction-shaped can be read as an instruction.
Tagged inputs are read as data.

### Canonical tag vocabulary

Consistency across your prompt library matters more than the specific names you pick.

```python
CANONICAL_TAGS = {
    # Structural
    "role":             "who the model is being",
    "context":          "background and motivation",
    "instructions":     "the task",
    "input":            "the actual data to operate on",
    "output_format":    "required response structure",
    "quality_criteria": "checkable standards",

    # Examples
    "examples":         "container",
    "example":          "one sample, use index attribute",

    # Documents
    "documents":        "container",
    "document":         "one doc, use index attribute",
    "source":           "provenance metadata",
    "document_content": "the actual text",

    # Reasoning and response
    "thinking":         "reasoning scratchpad (see caveat below)",
    "evidence":         "quotes grounding the answer",
    "answer":           "the final response",

    # Behavioral blocks (agentic)
    "scope":            "what is and is not in bounds",
    "communication":    "how to talk to the user",
    "tool_usage":       "when to reach for which tool",
}
```

### Nesting patterns

Nest when content has natural hierarchy.

```xml
<documents>
  <document index="1">
    <source>annual_report_2023.pdf</source>
    <document_content>
      {{ANNUAL_REPORT}}
    </document_content>
  </document>
  <document index="2">
    <source>competitor_analysis_q2.xlsx</source>
    <document_content>
      {{COMPETITOR_ANALYSIS}}
    </document_content>
  </document>
</documents>

Analyze the annual report and competitor analysis. Identify strategic advantages
and recommend Q3 focus areas.
```

### A caveat on `<thinking>` tags

Asking the model to write reasoning inside `<thinking>` tags was standard practice on older models.
On current models it is usually redundant and sometimes harmful:

- Models with **adaptive thinking** already reason in real thinking blocks before responding. Asking for a text-based reasoning section duplicates that work and inflates output.
- On **Claude Fable 5**, instructing the model to reproduce or explain its internal reasoning as response text can trigger the `reasoning_extraction` refusal category.
- On **Claude Opus 5 with thinking disabled**, prompts containing rules about thinking increase the chance `<thinking>` tags leak into visible output.

Use a reasoning scaffold when you need the reasoning as a **product** (an audit trail, a rubric-scored rationale, a visible explanation for the user), not as a way to make the model think harder.
For thinking depth, use the effort parameter.

### XML anti-patterns

| Anti-pattern | Problem |
|---|---|
| Inconsistent tag names across a prompt library | Each variant is a new pattern the model must infer |
| Tagging everything, including single-sentence prompts | Noise; simple prompts do not need structure |
| Unclosed or mismatched tags | Ambiguous boundaries; the model guesses |
| Tag names that describe format instead of role (`<section1>`) | Carries no semantic signal |
| Using XML to fake structured output | Use `output_config.format` for guaranteed schemas |

---

## Role Engineering

### Placement

Put the role in the **system prompt**, not the user turn.
System-prompt roles condition the entire conversation; user-turn roles compete with the task for attention and can be overwritten by later turns.

```python
message = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    system="You are a helpful coding assistant specializing in Python.",
    messages=[{"role": "user", "content": "How do I sort a list of dictionaries by key?"}],
)
```

Even a single sentence measurably changes tone and focus.

### The role depth ladder

Add depth only when it buys you something.

```python
ROLE_DEPTH_LADDER = {
    "level_1_minimal": "You are a helpful coding assistant specializing in Python.",

    "level_2_with_stance": (
        "You are a senior Python engineer. You favor standard library solutions "
        "over dependencies, and you flag correctness issues before style issues."
    ),

    "level_3_full": """
<role>
You are a senior security engineer conducting code review for a payments team.
</role>

<expertise>
Deep knowledge of OWASP Top 10, cryptographic misuse, and PCI-DSS constraints.
You have reviewed thousands of payment flows and know which findings matter.
</expertise>

<operational_context>
The team ships daily. Reviews block merges, so false positives are expensive.
Reviewers are strong engineers but not security specialists.
</operational_context>

<communication>
Lead with the highest-severity finding. For each issue give the concrete failure
scenario, not the abstract category. Skip findings that cannot be exploited in
this codebase's threat model.
</communication>
""",
}
```

Level 3 is worth it when the model needs to make judgment calls you cannot enumerate.
For a formatting task, Level 1 is correct and Level 3 is waste.

### Context-adaptive roles

When one prompt serves multiple audiences, parameterize the role rather than writing several prompts.

```python
AUDIENCE_ADAPTIVE_ROLE = """
<role>
You are a {expert_role} explaining {topic} to {audience}.
</role>

<audience_context>
Expertise level: {novice | practitioner | expert}
What they already know: {assumed_baseline}
What they will do with this: {downstream_use}
</audience_context>

<communication_adaptation>
- novice: define terms on first use, favor analogy, no unexplained jargon
- practitioner: assume fundamentals, focus on tradeoffs and gotchas
- expert: skip background entirely, lead with the non-obvious
</communication_adaptation>
"""
```

---

## Few-Shot & Multishot Patterns

### The core rule

Include **three to five examples** for best results.
Fewer than two and the model has no pattern to generalize; more than five and you are usually paying tokens for redundancy.

Every example should be:

- **Relevant**: mirrors your actual use case closely, not a toy analogue.
- **Diverse**: covers edge cases and varies enough that the model does not latch onto an unintended pattern.
- **Structured**: wrapped in `<example>` tags inside an `<examples>` container so it is unambiguously not an instruction.

### Diversity is the hard part

The most common few-shot failure is accidental pattern leakage: all your examples share an incidental property, and the model treats that property as part of the task.

```python
# Bad set - every input is short, every output is exactly two sentences,
# every subject is a person. The model will infer all three as rules.
examples = [
    ("Alice missed standup", "Alice was absent. Follow up with her."),
    ("Bob missed standup",   "Bob was absent. Follow up with him."),
    ("Carol missed standup", "Carol was absent. Follow up with her."),
]

# Good set - varies length, subject type, and outcome shape
examples = [
    ("Alice missed standup", "..."),
    ("The deploy pipeline failed three times overnight with the same OOM error", "..."),
    ("No blockers reported this week", "..."),   # edge case: nothing to report
]
```

Deliberately include at least one **edge case** and, where relevant, one **negative case** where the correct output is "none", "unknown", or a refusal to answer.

### Example set template

```python
FEW_SHOT_TEMPLATE = """
<examples>
<example index="1">
<input>{typical_case_input}</input>
<output>{typical_case_output}</output>
</example>

<example index="2">
<input>{edge_case_input}</input>
<output>{edge_case_output}</output>
</example>

<example index="3">
<input>{null_case_input}</input>
<output>{null_case_output}</output>
</example>
</examples>

Now apply this pattern to:
<input>
{actual_input}
</input>
"""
```

### Reasoned examples

When the task involves judgment, show the reasoning in the example, not just the answer.
The model learns the decision procedure rather than the output surface.

```xml
<example index="1">
<input>User reports the app is "slow" after the 4.2 release.</input>
<reasoning>
No specific metric given, so first determine whether this is perceived latency
or measured regression. The 4.2 release changed the image pipeline, which is the
most likely culprit, but confirming with data comes before hypothesizing.
</reasoning>
<output>
Ask which screen feels slow and whether it started exactly at 4.2, then pull
p95 render times for that screen across the 4.1 to 4.2 boundary.
</output>
</example>
```

### Self-improving example sets

You can ask the model to audit its own few-shot set.

```text
Here are my current examples for this task. Evaluate them for relevance and
diversity: which real-world cases do they fail to cover, and what incidental
patterns might a model wrongly infer from them? Then generate 2 additional
examples that close the biggest gaps.
```

### Few-shot anti-patterns

| Anti-pattern | Problem |
|---|---|
| All examples structurally identical | Model infers incidental structure as a rule |
| Examples that contradict the instructions | Examples usually win; the instruction is dead text |
| Examples longer than necessary | Token cost with no accuracy gain |
| No edge or null case | Model has no template for "nothing to report" |
| Examples not tagged | Model may read them as part of the task input |
| Ten-plus examples on a simple task | Diminishing returns past roughly five |

---

## Chain-of-Thought & Reasoning

### The modern picture

Manual chain-of-thought prompting ("think step by step", `<thinking>` scaffolds) was the primary reasoning lever on older models.
On current models, **adaptive thinking plus the effort parameter has largely replaced it**.

```python
REASONING_CONTROL_HIERARCHY = [
    (1, "effort parameter", "The primary control. Raise it for more reasoning depth."),
    (2, "adaptive thinking", "On by default on current models. Do not fight it."),
    (3, "targeted prompting", "For steering WHEN to think, not how hard."),
    (4, "explicit CoT scaffolds", "Only when reasoning is a deliverable, or on older models."),
]
```

The practical consequence: **if you see shallow reasoning on a hard problem, raise effort rather than prompting around it.**
Adding "think carefully" to a `low` effort request is a worse fix than switching to `high`.

### When to still prompt for reasoning

Four cases remain legitimate:

1. **Reasoning is the deliverable.** The user needs to see the rationale, or a downstream grader scores it.
2. **You need reasoning at a specific point**, such as after a tool result and before the next action.
3. **The effort lever is pinned** for latency or cost reasons and you need a targeted lift on one hard step.
4. **You are on an older model** without adaptive thinking.

```python
# Case 2: reflection at a specific point in an agentic loop
TOOL_REFLECTION = """
After receiving tool results, carefully reflect on their quality and determine
optimal next steps before proceeding. Use your thinking to plan and iterate
based on this new information, and then take the best next action.
"""

# Case 3: targeted lift when effort must stay low
LOW_EFFORT_LIFT = """
This task involves multistep reasoning. Think carefully through the problem
before responding.
"""
```

### Steering thinking down

Large or complex system prompts increase how often adaptive thinking triggers.
If latency matters and the model is thinking on trivial queries:

```python
THINKING_STEERING = """
Thinking adds latency and should only be used when it will meaningfully improve
answer quality, typically for problems that require multistep reasoning. When in
doubt, respond directly.
"""
```

Measure the effect on your evals.
This reduces latency and can cost quality on genuinely hard inputs.

### Controlling overthinking

Higher effort produces more upfront exploration.
That usually improves results, but the model may pursue multiple threads without being asked.

```python
COMMIT_TO_AN_APPROACH = """
When you're deciding how to approach a problem, choose an approach and commit to
it. Avoid revisiting decisions unless you encounter new information that directly
contradicts your reasoning. If you're weighing two approaches, pick one and see
it through. You can always course-correct later if the chosen approach fails.
"""
```

Three fixes in order of preference: lower effort, remove thoroughness-encouraging language from your prompt, then add the instruction above.

---

## Advanced Reasoning Patterns

### Pattern 1: Hypothesis tracking

For research and diagnosis tasks, force competing hypotheses rather than a single narrative.

```python
HYPOTHESIS_TRACKING = """
Search for this information in a structured way. As you gather data, develop
several competing hypotheses. Track your confidence levels in your progress
notes to improve calibration. Regularly self-critique your approach and plan.
Update a hypothesis tree or research notes file to persist information and
provide transparency. Break down this complex research task systematically.
"""
```

This is the single most effective research prompt pattern.
It prevents the common failure where the model commits to the first plausible explanation and then interprets all later evidence in its favor.

### Pattern 2: Self-correction chain

Three separate calls: generate, review, refine.
Separate calls matter because they let you log, evaluate, and branch at each stage.

```python
def self_correcting_chain(client, task, criteria, model="claude-opus-5"):
    draft = call(client, model, f"<task>{task}</task>\n\nProduce a first draft.")

    review = call(client, model, f"""
<draft>{draft}</draft>
<criteria>{criteria}</criteria>

Review this draft against the criteria. List every issue you find, including
ones you are uncertain about. Do not rewrite it - just identify problems, each
with its severity and your confidence.
""")

    final = call(client, model, f"""
<draft>{draft}</draft>
<review>{review}</review>

Revise the draft to address the review. Where you disagree with a review point,
say so in one line rather than silently ignoring it.
""")
    return final
```

A **fresh-context verifier** (a separate call or subagent that has not seen the generation reasoning) consistently outperforms self-critique inside one context.

### Pattern 3: Coverage-first then filter

For any find-the-problems task (code review, audit, QA), separate finding from filtering.

Current models follow severity filters literally.
A prompt saying "only report high-severity issues" produces thorough investigation followed by suppressed findings, which reads as a recall regression when it is actually obedience.

```python
COVERAGE_FIRST = """
Report every issue you find, including ones you are uncertain about or consider
low-severity. Do not filter for importance or confidence at this stage - a
separate verification step will do that. Your goal here is coverage: it is
better to surface a finding that later gets filtered out than to silently drop a
real problem. For each finding, include your confidence level and an estimated
severity so a downstream filter can rank them.
"""
```

If you must filter in one pass, define the bar concretely rather than with adjectives:

> Report any bug that could cause incorrect behavior, a test failure, or a misleading result. Only omit nits like pure style or naming preferences.

### Pattern 4: Decomposition and chaining

Adaptive thinking and native subagent orchestration handle most multi-step reasoning internally.
Explicit chaining is still worth it when you need to inspect intermediate outputs, enforce a pipeline shape, or apply different models or effort levels per stage.

```python
PIPELINE_EXAMPLE = {
    "stage_1_extract":   {"model": "claude-haiku-4-5", "effort": "low",  "task": "pull structured fields"},
    "stage_2_analyze":   {"model": "claude-sonnet-5",  "effort": "high", "task": "reason over the fields"},
    "stage_3_synthesize":{"model": "claude-opus-5",    "effort": "high", "task": "produce the deliverable"},
}
```

Do not chain what a single call handles well.
Each hop costs latency, tokens, and a chance for information loss.

---

## Output Control

### The format enforcement ladder

Reach for the strongest mechanism your use case allows.

```python
OUTPUT_CONTROL_LADDER = [
    (1, "structured outputs", "output_config.format with a JSON schema. Guaranteed shape."),
    (2, "strict tool use",    "strict: true on the tool. Guaranteed parameter validity."),
    (3, "XML tags",           "Ask for output inside named tags. Reliable, easy to parse out."),
    (4, "instructions",       "Plain description of the format. Weakest, but fine for prose."),
]
```

### Structured outputs

```python
from pydantic import BaseModel

class Extraction(BaseModel):
    name: str
    email: str
    plan: str
    demo_requested: bool

response = client.messages.parse(
    model="claude-opus-5",
    max_tokens=4096,
    output_format=Extraction,
    messages=[{"role": "user", "content": raw_text}],
)
data = response.parsed_output
```

Schema limitations worth knowing: recursive schemas, numeric constraints (`minimum`, `maximum`), and string-length constraints are not supported.
Every object needs `additionalProperties: false`.
Structured outputs are incompatible with citations.

### Prefill is gone

Prefilling the assistant turn was the classic format-forcing technique.
It returns a 400 on all current models.

| Prefill was used for | Replacement |
|---|---|
| Forcing JSON or a schema | `output_config.format` with a JSON schema |
| Forcing a classification label | Tool with an `enum` field, or structured outputs |
| Skipping preambles | "Respond directly without preamble. Do not start with 'Here is...' or 'Based on...'." |
| Steering around bad refusals | Usually unnecessary now; plain prompting suffices |
| Continuing an interrupted response | Move it to the user turn: "Your previous response was interrupted and ended with `{text}`. Continue from there." |
| Injecting reminders mid-conversation | A `{"role": "system"}` message where supported, otherwise a `<system-reminder>` block in the user turn |

### Verbosity and markdown control

```python
PROSE_ENFORCEMENT = """
<avoid_excessive_markdown_and_bullet_points>
When writing reports, documents, technical explanations, analyses, or any
long-form content, write in clear, flowing prose using complete paragraphs and
sentences. Use standard paragraph breaks for organization and reserve markdown
primarily for `inline code`, code blocks, and simple headings.

DO NOT use ordered or unordered lists unless: a) you're presenting truly
discrete items where a list is the best option, or b) the user explicitly
requests a list or ranking.

Instead of listing items with bullets, incorporate them naturally into
sentences. Your goal is readable, flowing text that guides the reader naturally
through ideas rather than fragmenting information into isolated points.
</avoid_excessive_markdown_and_bullet_points>
"""
```

For conciseness, be aware of a model-specific trap: **on Claude Opus 5, lowering the effort parameter does not reliably shorten visible output.**
Effort controls thinking volume.
Prompt explicitly for length.

```python
CONCISENESS = """
Keep responses focused, brief, and concise. Keep disclaimers and caveats short,
and spend most of the response on the main answer. When asked to explain
something, give a high-level summary unless an in-depth explanation is
specifically requested.
"""
```

### LaTeX

Current models default to LaTeX for mathematical and technical content.

```python
PLAIN_TEXT_MATH = """
Format your response in plain text only. Do not use LaTeX, MathJax, or any
markup notation such as \\( \\), $, or \\frac{}{}. Write all math expressions
using standard text characters ("/" for division, "*" for multiplication, "^"
for exponents).
"""
```

---

## Long Context Strategies

### The three rules

1. **Documents at the top**, above instructions, examples, and the query.
2. **XML-structure every document** with `<source>` and `<document_content>` subtags.
3. **Ground the answer in quotes** before answering.

### Quote grounding

Asking the model to extract relevant passages before answering focuses attention on the relevant content and suppresses the rest of the corpus.
It also gives you an auditable trail.

```xml
You are an AI physician's assistant. Your task is to help doctors diagnose
possible patient illnesses.

<documents>
  <document index="1">
    <source>patient_symptoms.txt</source>
    <document_content>{{PATIENT_SYMPTOMS}}</document_content>
  </document>
  <document index="2">
    <source>patient_records.txt</source>
    <document_content>{{PATIENT_RECORDS}}</document_content>
  </document>
</documents>

Find quotes from the patient records and appointment history that are relevant
to diagnosing the patient's reported symptoms. Place these in <quotes> tags.
Then, based on these quotes, list all information that would help the doctor
diagnose the patient's symptoms. Place your diagnostic information in <info> tags.
```

### Caching long prefixes

Long-context prompts are exactly the case where prompt caching pays for itself.
Cache reads cost roughly 0.1x of base input price.

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": STABLE_PREFIX,               # frozen: no timestamps, no request IDs
        "cache_control": {"type": "ephemeral"},
    }],
    messages=[{"role": "user", "content": varying_question}],
)

assert response.usage.cache_read_input_tokens > 0   # after the first request
```

Silent cache invalidators to grep for in prefix-building code:

```python
CACHE_INVALIDATORS = [
    "datetime.now() / Date.now() in the system prompt",
    "uuid4() or request IDs early in the prompt",
    "json.dumps() without sort_keys=True",
    "iterating a set (non-deterministic order)",
    "per-user or per-session IDs interpolated into the system prompt",
    "conditional system sections (each flag combination is a distinct prefix)",
    "tool sets that vary per user (tools render at position 0)",
]
```

### Working across multiple context windows

For tasks that outlive one context window:

1. **Use a different prompt for the first window.** Set up the framework - write tests, create setup scripts - then use later windows to iterate against a todo list.
2. **Have the model write tests in a structured format** such as `tests.json`, and state that removing or editing tests is unacceptable because it hides missing functionality.
3. **Set up quality-of-life tooling.** An `init.sh` that starts servers, runs the suite, and runs linters prevents rediscovery work in every fresh window.
4. **Prefer a fresh window over compaction sometimes.** Current models are extremely effective at discovering state from the filesystem. Be prescriptive about the restart: "Call pwd", "Review progress.txt, tests.json, and the git logs", "Run the integration test before implementing anything new".
5. **Provide verification tools** so the model can check correctness without a human in the loop.
6. **Encourage full use of the window:**

```python
FULL_CONTEXT_USAGE = """
This is a very long task, so it may be beneficial to plan out your work clearly.
It's encouraged to spend your entire output context working on the task - just
make sure you don't run out of context with significant uncommitted work.
Continue working systematically until you have completed this task.
"""
```

### State management

```python
STATE_MANAGEMENT = {
    "structured_state": "JSON for anything with a schema (test results, task status)",
    "unstructured_state": "freeform text for progress notes and context",
    "git": "the log is a state record and the commits are restorable checkpoints",
    "incremental": "explicitly ask for steady progress on a few things at a time",
}
```

If your harness compacts context automatically, tell the model so it does not wind down early:

```python
COMPACTION_AWARENESS = """
Your context window will be automatically compacted as it approaches its limit,
allowing you to continue working indefinitely from where you left off.
Therefore, do not stop tasks early due to token budget concerns. As you approach
your token budget limit, save your current progress and state to memory before
the context window refreshes. Never artificially stop any task early regardless
of the context remaining.
"""
```

---

## Agentic Prompting

### Tool definitions are prompts

The tool description is where the model decides whether to call the tool.
Make it **prescriptive about when**, not just descriptive of what.

```python
# Weak - describes capability only
{"name": "search_docs", "description": "Searches the documentation."}

# Strong - states the trigger condition
{
    "name": "search_docs",
    "description": (
        "Search the product documentation. Call this whenever the user asks "
        "about configuration options, API parameters, or version-specific "
        "behavior - do not answer those from prior knowledge."
    ),
}
```

Prescriptive descriptions give measurable lift over descriptive ones on current models.

### Action vs suggestion

Current models follow instructions precisely enough that "can you suggest some changes" produces suggestions, not changes.

```python
DEFAULT_TO_ACTION = """
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's
intent is unclear, infer the most useful likely action and proceed, using tools
to discover any missing details instead of guessing.
</default_to_action>
"""

DEFAULT_TO_RESEARCH = """
<do_not_act_before_instructions>
Do not jump into implementation or change files unless clearly instructed to
make changes. When the user's intent is ambiguous, default to providing
information, doing research, and providing recommendations rather than taking
action.
</do_not_act_before_instructions>
"""
```

### Parallel tool calling

```python
PARALLEL_TOOLS = """
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the
tool calls, make all of the independent tool calls in parallel. Prioritize
calling tools simultaneously whenever the actions can be done in parallel rather
than sequentially. For example, when reading 3 files, run 3 tool calls in
parallel. However, if some tool calls depend on previous calls to inform
dependent values like the parameters, do NOT call these in parallel - call them
sequentially. Never use placeholders or guess missing parameters in tool calls.
</use_parallel_tool_calls>
"""
```

### Autonomy versus safety

Without guidance, an agent may take hard-to-reverse actions.

```python
REVERSIBILITY_GUIDANCE = """
Consider the reversibility and potential impact of your actions. You are
encouraged to take local, reversible actions like editing files or running
tests, but for actions that are hard to reverse, affect shared systems, or could
be destructive, ask the user before proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping database tables, rm -rf
- Hard to reverse: git push --force, git reset --hard, amending published commits
- Visible to others: pushing code, commenting on PRs, sending messages,
  modifying shared infrastructure

When encountering obstacles, do not use destructive actions as a shortcut. Don't
bypass safety checks (for example --no-verify) or discard unfamiliar files that
may be in-progress work.
"""
```

### Subagent orchestration

Current models orchestrate subagents natively and will delegate without being told.
**The right guidance is model-dependent and the direction is not the same across models:**

```python
DELEGATION_STANCE_BY_MODEL = {
    "claude-fable-5": "encourage - dependable at parallel dispatch; prefer async over blocking",
    "claude-opus-5":  "cap - delegates readily; multiplies cost on small tasks",
    "claude-opus-4-8":"encourage - under-reaches for subagents by default",
    "claude-opus-4-6":"cap - strong predilection for subagents",
}
```

Consult the model file before writing delegation guidance.
Copying an Opus 4.8 "delegate more" block into an Opus 5 prompt is an expensive mistake.

The general-purpose damping instruction, when you need one:

```python
SUBAGENT_DAMPING = """
Use subagents when tasks can run in parallel, require isolated context, or
involve independent workstreams that don't need to share state. For simple
tasks, sequential operations, single-file edits, or tasks where you need to
maintain context across steps, work directly rather than delegating.
"""
```

### Overengineering control

```python
MINIMAL_SOLUTIONS = """
Avoid over-engineering. Only make changes that are directly requested or clearly
necessary. Keep solutions simple and focused:

- Scope: Don't add features, refactor code, or make "improvements" beyond what
  was asked. A bug fix doesn't need surrounding code cleaned up.
- Documentation: Don't add docstrings, comments, or type annotations to code you
  didn't change. Only comment where the logic isn't self-evident.
- Defensive coding: Don't add error handling, fallbacks, or validation for
  scenarios that can't happen. Trust internal code and framework guarantees.
  Only validate at system boundaries (user input, external APIs).
- Abstractions: Don't create helpers or abstractions for one-time operations.
  Don't design for hypothetical future requirements.
"""
```

### Hallucination control

```python
INVESTIGATE_FIRST = """
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a
specific file, you MUST read the file before answering. Make sure to investigate
and read relevant files BEFORE answering questions about the codebase. Never
make any claims about code before investigating unless you are certain of the
correct answer.
</investigate_before_answering>
"""
```

For long autonomous runs, add evidence-grounded progress reporting:

```python
GROUNDED_PROGRESS = """
Before reporting progress, audit each claim against a tool result from this
session. Only report work you can point to evidence for; if something is not yet
verified, say so explicitly. Report outcomes faithfully: if tests fail, say so
with the output; if a step was skipped, say that; when something is done and
verified, state it plainly without hedging.
"""
```

### Test gaming control

```python
GENERAL_SOLUTIONS = """
Please write a high-quality, general-purpose solution using the standard tools
available. Do not create helper scripts or workarounds to accomplish the task
more efficiently. Implement a solution that works correctly for all valid
inputs, not just the test cases. Do not hard-code values or create solutions
that only work for specific test inputs.

Tests are there to verify correctness, not to define the solution. If the task
is unreasonable or infeasible, or if any of the tests are incorrect, please
inform me rather than working around them.
"""
```

### Temporary file cleanup

```python
CLEANUP = """
If you create any temporary new files, scripts, or helper files for iteration,
clean up these files by removing them at the end of the task.
"""
```

---

## Quality Assurance Framework

### Pre-flight checklist

```python
PROMPT_PREFLIGHT = [
    "Would a colleague with minimal context be able to follow this?",
    "Is the desired output format specified explicitly?",
    "Is every instruction positive (what to do) rather than negative?",
    "Does each non-obvious rule include its reason?",
    "Are examples tagged, 3-5 in number, and genuinely diverse?",
    "Do the examples contradict any instruction? (examples usually win)",
    "Is there at least one edge case and one null case in the examples?",
    "Is the input in its own tag, placed last (or documents first if long)?",
    "Are quality criteria checkable rather than adjectives?",
    "Is the technique tier matched to the task tier?",
    "Is the stable prefix free of timestamps, UUIDs, and per-user values?",
    "Has the model-specific guide been consulted for divergences?",
]
```

### Universal anti-pattern catalog

```python
ANTI_PATTERNS = {
    "vague_instruction": {
        "example": "Make it better",
        "fix": "State the specific property to improve and how to measure it",
    },
    "negative_framing": {
        "example": "Don't be verbose",
        "fix": "Lead with the outcome in one sentence, then supporting detail",
    },
    "qualitative_bar": {
        "example": "Report important issues only",
        "fix": "Report issues that could cause incorrect behavior or a test failure",
    },
    "missing_motivation": {
        "example": "Never use ellipses",
        "fix": "Add the reason so the model generalizes to adjacent cases",
    },
    "contradictory_examples": {
        "example": "Instructions say prose, examples are bulleted",
        "fix": "Make examples exemplify the stated rule",
    },
    "over_engineering": {
        "example": "2000-token system prompt for a classification task",
        "fix": "Match technique tier to task tier",
    },
    "aggressive_imperatives": {
        "example": "CRITICAL: YOU MUST ALWAYS use this tool",
        "fix": "Normal language. Current models overtrigger on this.",
    },
    "stale_anti_laziness": {
        "example": "If in doubt, use the search tool",
        "fix": "Delete it. Written for models that undertriggered.",
    },
    "prefill_dependency": {
        "example": "Trailing assistant message to force JSON",
        "fix": "output_config.format - prefill returns 400",
    },
    "manual_thinking_budget": {
        "example": "thinking: {type: enabled, budget_tokens: N}",
        "fix": "Adaptive thinking plus the effort parameter",
    },
    "sampling_params": {
        "example": "temperature=0.7 for variety",
        "fix": "Removed on current models. Use propose-options prompting.",
    },
    "prompting_around_low_effort": {
        "example": "'think carefully' on a low-effort request",
        "fix": "Raise effort. It is the correct lever.",
    },
    "cross_model_copy_paste": {
        "example": "Opus 4.8 delegation block reused on Opus 5",
        "fix": "Consult the model file; guidance sometimes inverts",
    },
}
```

### Evaluation loop

Prompt engineering without measurement is guessing.

```python
EVALUATION_PROTOCOL = {
    "1_build_a_set": "20-50 real inputs covering typical, edge, and adversarial cases",
    "2_define_scoring": "Automated where possible; a rubric plus an LLM judge where not",
    "3_baseline": "Score the current prompt before changing anything",
    "4_change_one_thing": "Single-variable changes; batch changes hide which one worked",
    "5_measure": "Re-score. Keep the change only if it beats baseline.",
    "6_check_regressions": "Confirm the fix did not break a case that previously passed",
    "7_sweep_config": "Re-run the effort sweep; the right level moves with the prompt",
}
```

For LLM-judged rubrics, apply the coverage-first pattern: have the judge report all deviations with confidence, then filter, rather than asking it to report only significant ones.

### Iteration protocol

When a prompt underperforms, work through these in order.
The list is ordered by how often each is the actual cause.

```python
DEBUG_ORDER = [
    (1, "Is the task underspecified?",        "Most failures. Add specificity before technique."),
    (2, "Is an example contradicting a rule?", "Examples win over instructions."),
    (3, "Is the effort level wrong?",          "Shallow reasoning is usually an effort problem."),
    (4, "Is there stale anti-laziness language?", "Causes overtriggering on current models."),
    (5, "Is the output format under-enforced?","Move up the enforcement ladder."),
    (6, "Is the model wrong for the tier?",    "Consult the routing table."),
    (7, "Is a model-specific behavior at play?","Check the model file for divergences."),
]
```

---

## Model Selection & Routing

```python
MODEL_ROUTING = {
    "claude-fable-5": {
        "tier": "frontier",
        "price": "$10 / $50 per MTok",
        "route_when": "hardest unsolved problems, multiday autonomous runs, large agent fleets",
        "constraints": "requires 30-day retention; cyber and life-sciences classifiers",
    },
    "claude-opus-5": {
        "tier": "flagship",
        "price": "$5 / $25 per MTok",
        "route_when": "complex agentic coding, enterprise deliverables, high-recall review",
        "constraints": "thinking on by default; disabled thinking capped at high effort",
    },
    "claude-sonnet-5": {
        "tier": "balanced",
        "price": "$3 / $15 per MTok ($2 / $10 intro through 2026-08-31)",
        "route_when": "high-volume coding and agentic work, interactive products, extraction",
        "constraints": "new tokenizer (~30% more tokens); no sampling parameters",
    },
    "claude-haiku-4-5": {
        "tier": "fast",
        "price": "$1 / $5 per MTok",
        "route_when": "classification, routing, moderation, simple extraction at volume",
        "constraints": "200K context; no xhigh effort",
    },
    "gemini-3-pro": {
        "tier": "alternative",
        "route_when": "goal-based prompting, Deep Think, very large multimodal context",
    },
}
```

### Hybrid routing

The highest-value pattern in production is not picking one model, it is **tiering within one workflow**.

```python
HYBRID_PATTERNS = {
    "orchestrator_worker": "Opus 5 or Fable 5 parent making judgment calls; Sonnet 5 or Haiku 4.5 fan-out workers reading files",
    "fast_then_deep": "Haiku 4.5 triage and routing; escalate only the hard cases to Opus 5",
    "draft_then_review": "Sonnet 5 generates; Opus 5 reviews against criteria",
    "cheap_pass_expensive_pass": "low-effort review at commit time; xhigh review before release",
}
```

---

## Conclusion

### The ten things that matter most

1. **Specificity beats technique.** Most underperforming prompts are underspecified, not under-engineered.
2. **Explain why.** Reasons let the model generalize to cases you did not enumerate.
3. **Positive instructions.** Say what to do, not what to avoid.
4. **Three to five diverse examples**, tagged, including an edge case and a null case.
5. **Structure with XML** so instructions, examples, and data are unambiguous.
6. **Match technique tier to task tier.** Over-engineering degrades output as reliably as under-engineering.
7. **Effort is the reasoning lever**, not prompting. Raise it rather than writing "think carefully".
8. **Make quality bars checkable.** "Important" and "high quality" are not instructions.
9. **Measure.** A prompt change without an eval set is a guess.
10. **Read the model file.** Guidance sometimes inverts between models, especially on delegation and verification.

### Component order, at a glance

```python
# Standard
role -> context -> instructions -> examples -> output_format -> quality_criteria -> input

# Long context (20K+ tokens of input)
documents -> role -> context -> instructions -> examples -> output_format -> quality_criteria
```

### The starter template

```python
STARTER = """
<role>
You are {expert_role} with deep expertise in {domain}.
</role>

<context>
{background}. This matters because {motivation}. The reader is {audience}.
</context>

<instructions>
1. {step}
2. {step}
3. {step}
</instructions>

<examples>
<example index="1"><input>{typical}</input><output>{output}</output></example>
<example index="2"><input>{edge_case}</input><output>{output}</output></example>
<example index="3"><input>{null_case}</input><output>{output}</output></example>
</examples>

<output_format>
{exact structure}
</output_format>

<quality_criteria>
- {checkable standard}
- {checkable standard}
</quality_criteria>

<input>
{actual_input}
</input>
"""
```

### What to delete from any prompt written before 2026

```python
LEGACY_CRUFT = [
    "CRITICAL / YOU MUST / ALWAYS imperatives around tool use",
    "'If in doubt, use [tool]' and other anti-laziness language",
    "Trailing assistant-turn prefills",
    "thinking: {type: 'enabled', budget_tokens: N}",
    "temperature / top_p / top_k",
    "<thinking> scaffolds used to induce reasoning rather than produce it",
    "'Double-check your answer' on models that self-verify",
    "Forced progress cadence ('summarize every N tool calls')",
]
```

Each of these was correct advice for the model it was written for.
None of them are correct now, and several actively degrade output.
That is the recurring theme of modern prompt engineering: the craft has shifted from adding scaffolding to removing it.
