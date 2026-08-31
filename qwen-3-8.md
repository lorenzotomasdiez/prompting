## Introduction & Model Overview

Qwen3.8 is the newest generation of Alibaba's Qwen family (note: Qwen3.8, not "Qwen4"), headlined by `qwen3.8-max` on Alibaba Cloud Model Studio — described in the launch blog ("Qwen3.8-Max: A New Bar for Coding and Cowork") as a new bar for coding and collaborative work. It entered preview around 2026-07-19 and reached general availability on 2026-08-03. In a first for the Max class, the flagship was also open-released: **Qwen3.8-2.4T-A95B** (2026-08-12) and **Qwen3.8-27B** (2026-08-14), both on Hugging Face and ModelScope under Apache 2.0.

### The Qwen3.8 Family

```python
QWEN_3_8_LINEUP = {
    "qwen3.8-max": {
        "type": "Proprietary API flagship (Model Studio)",
        "status": "GA 2026-08-03 (preview from ~2026-07-19)",
        "context": "1M tokens",
        "modalities": "Image + text + video input",
        "thinking": "Tunable (reasoning_effort)",
    },
    "Qwen3.8-2.4T-A95B": {
        "type": "Open weights (Apache 2.0)",
        "released": "2026-08-12",
        "params": "2.4T total / 95B active (MoE)",
        "thinking": "THINKING-ONLY — cannot be disabled",
        "modalities": "Text-only",
    },
    "Qwen3.8-27B": {
        "type": "Open weights (Apache 2.0)",
        "released": "2026-08-14",
    },
}
```

### Still-Current Earlier Generations
- **Qwen3.5** (2026-02-16): 397B-A17B MoE; API tiers `qwen3.5-plus` / `qwen3.5-flash` with 1M context at sharply lower prices.
- **Qwen3.6** (April 2026).
- **Qwen3-Max** (`qwen3-max`): the previous flagship, still offered as a stable alias (currently -> `qwen3-max-2026-01-23`, whose thinking mode is also known as Qwen3-Max-Thinking).
- **Qwen3-Coder family**: open weights Qwen3-Coder-480B-A35B-Instruct, Qwen3-Coder-30B-A3B-Instruct, and the newest **Qwen3-Coder-Next** (80B total / 3B active, tech report 2026-02-03).

### Legacy Aliases to Avoid

```python
LEGACY_ALIASES = {
    "qwen-max": "Stuck at qwen-max-2025-01-25 (= Qwen2.5-Max, 32K context) — effectively superseded; do not use for new work",
    "qwen3-max-2025-09-23": "Older snapshot, non-thinking only",
    "qwen3-max-preview": "Early preview snapshot",
}
```

### When to Choose Qwen3.8
- Frontier coding and "cowork" agentic workflows needing 1M context
- Long-horizon agents that benefit from retained reasoning across turns (`preserve_thinking`)
- Multimodal pipelines (image + text + video input on the API model)
- Self-hosted frontier workloads via the open 2.4T-A95B or 27B checkpoints
- Cost-sensitive deployments: step down to Qwen3-Coder-Next, `qwen3.5-plus`, or `qwen3.5-flash`

---

## Core Configuration Parameters

### Model Specifications

```python
MODEL_SPECS = {
    "qwen3.8-max (API)": {
        "context_window": 1_000_000,
        "max_input": 991_808,          # 983,616 in thinking mode
        "max_output": 131_072,         # Max CoT: 262,144
        "thinking": "Tunable via reasoning_effort",
        "input_modalities": ["text", "image", "video"],
        "features": [
            "function calling", "structured outputs", "web search",
            "partial mode", "context cache",
        ],
        "fine_tuning": "Not supported",
    },
    "Qwen3.8-2.4T-A95B (open)": {
        "native_context": 262_144,     # extensible to ~1,010,000
        "architecture": "Hybrid Gated DeltaNet + Gated Attention + MoE",
        "experts": "512 experts (10 routed + 1 shared)",
        "layers": 92,
        "thinking": "THINKING-ONLY — cannot be disabled",
        "modalities": "Text-only",
    },
    "qwen3-max": {
        "context_window": 262_144,
        "max_input": 258_048,
        "max_output_thinking": 32_768,   # Max CoT: 81,920
        "max_output_non_thinking": 65_536,
        "thinking": "Switchable",
        "built_in_tools": ["web search", "web extractor", "code interpreter (thinking mode)"],
        "notes": "Native search-agent support",
    },
    "Qwen3-Coder-Next": {
        "native_context": 262_144,       # 1M via YaRN
        "recommended_max_output": 65_536,
        "thinking": "NON-THINKING only — no <think> blocks; enable_thinking=False no longer required",
        "params": "80B total / 3B active (on Qwen3-Next-80B-A3B-Base)",
        "languages": 358,
        "features": ["agentic coding", "FIM", "qwen3_coder tool parser (SGLang/vLLM)"],
    },
}
```

### Recommended Sampling Parameters

```python
# Qwen3.8 (official recommendations)
QWEN_3_8_SAMPLING = {
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 20,
    "min_p": 0.0,
    "presence_penalty": 0.0,
    "repetition_penalty": 1.0,
}
# Note: presence_penalty may be raised (0–2) against endless repetition,
# but high values can cause language mixing and slight quality loss.

# Qwen3-Coder-Next
CODER_NEXT_SAMPLING = {
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 40,
}

# Original Qwen3 thinking mode (2504-era models, still relevant for qwen3-max thinking)
QWEN3_THINKING_SAMPLING = {
    "temperature": 0.6,
    "top_p": 0.95,
    "top_k": 20,
    "min_p": 0,
}
```

### Reasoning Control: `reasoning_effort` and `preserve_thinking`

Qwen3.8 replaces `thinking_budget`-style control with **`reasoning_effort`**, and adds **`preserve_thinking`** for multi-turn and agent loops.

```python
REASONING_EFFORT_LEVELS = {
    "xhigh": "Default — maximum accuracy for hard problems",
    "medium": "Balanced accuracy vs cost/latency",
    "low": "Fastest and cheapest; use for simple tasks",
}

PRESERVE_THINKING = True  # Default ON — retains reasoning context
                          # from historical messages across turns
```

**Agentic output budgeting:** reasoning may consume up to 262,144 tokens, with the final response up to 131,072 tokens. Budget `max_tokens` accordingly for long agent runs.

```python
# Qwen Cloud (OpenAI-compatible client): pass thinking controls via extra_body
extra_body = {
    "enable_thinking": True,
    "preserve_thinking": True,
}
```

### Thinking Mode Across the Family

```python
THINKING_CONTROL_BY_MODEL = {
    "qwen3.8-max": "reasoning_effort = xhigh | medium | low",
    "Qwen3.8-2.4T-A95B": "Always thinking — no disable switch",
    "qwen3-max-2026-01-23": "Switchable thinking; integrates thinking + non-thinking in one snapshot",
    "Qwen3-2504 models": "enable_thinking in chat template, or /think and /no_think in the prompt",
    "Qwen3-2507 refresh": "Split into separate Instruct (non-thinking) and Thinking checkpoints",
    "Qwen3-Coder-Next": "Non-thinking only; enable_thinking=False no longer required",
}
```

---

## Prompt Engineering Principles (Official Model Studio Guidance)

Alibaba's Model Studio Prompt Engineering Guide puts **clarity first** — it calls writing a clear prompt "the most important step" in prompt engineering.

### 1. The Prompt Framework

Structure prompts around six elements:

```xml
<context>
You are a senior backend engineer reviewing a payment service migration.
</context>

<objective>
Identify the three highest-risk failure modes in the proposed cutover plan.
</objective>

<style>
Technical, precise, reference specific components by name.
</style>

<tone>
Direct and risk-averse.
</tone>

<audience>
Staff engineers preparing a go/no-go review.
</audience>

<response_format>
A numbered list; each item has: risk, blast radius, mitigation (one line each).
</response_format>
```

Not every prompt needs all six — but for ambiguous or high-stakes tasks, spelling them out removes guesswork.

### 2. The Four Optimisation Tips

```python
OFFICIAL_OPTIMISATION_TIPS = {
    1: "Provide output examples (few-shot) — showing beats telling for formats",
    2: "Spell out the task steps explicitly",
    3: "Use distinctive separators (###, ===, >>>) between content units",
    4: "Guide thinking via Chain-of-Thought or Prompt Chaining",
}
# Note: for decomposable tasks, Prompt Chaining is more accurate than CoT.
```

**Separators in practice:**

```
Task: Summarise each incident report in one sentence.

###
Report 1: Database connections exhausted at 14:02 UTC during the deploy...
###
Report 2: CDN cache invalidation loop caused a 12-minute outage...
###

Summaries:
```

**Prompt Chaining vs Chain-of-Thought:**

```python
# CoT (single prompt): "Think step by step before answering."
# Prompt Chaining (multiple calls): decompose into subtasks, feed each
# output into the next prompt. Preferred for decomposable work:
CHAIN = [
    "Step 1: Extract all requirements from the spec -> requirements list",
    "Step 2: For each requirement, draft a test case -> test cases",
    "Step 3: Cross-check coverage; report gaps -> coverage report",
]
```

### 3. Structured Output (Hallucination Reduction)

The official guide calls this combination **"the most effective optimisation approach"** for reducing hallucination: explicit task instructions + a JSON format template + constraints + a conforming example.

```json
{
  "task": "Extract invoice fields from the document. Prioritise accuracy. Do not modify original text.",
  "format_template": {
    "invoice_number": "string",
    "date": "YYYY-MM-DD",
    "total": "number",
    "line_items": [{"description": "string", "amount": "number"}]
  },
  "constraints": [
    "Use null for fields not present in the document",
    "Copy values verbatim — do not normalise or translate"
  ],
  "example": {
    "input": "Invoice INV-1042 dated 2026-03-04, total $1,250.00",
    "output": {
      "invoice_number": "INV-1042",
      "date": "2026-03-04",
      "total": 1250.00,
      "line_items": []
    }
  }
}
```

### 4. Iterate with Testing and Feedback

Treat prompts as code: version them, test against representative inputs, and fold user feedback into revisions. The guide frames prompt engineering as an iterative loop, not a one-shot authoring task.

---

## Practical API Integration

### 1. Basic Call with Thinking Control (Qwen Cloud, OpenAI-compatible)

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_MODEL_STUDIO_KEY",
    base_url="https://dashscope-intl.aliyuncs.com/compatible-mode/v1",
)

response = client.chat.completions.create(
    model="qwen3.8-max",
    messages=[
        {"role": "system", "content": "You are a precise senior engineer."},
        {"role": "user", "content": "Design a rate limiter for a public API."},
    ],
    temperature=1.0,
    top_p=0.95,
    max_tokens=131_072,
    extra_body={
        "enable_thinking": True,
        "preserve_thinking": True,   # keep reasoning context across turns
        "reasoning_effort": "xhigh", # xhigh (default) | medium | low
    },
)
print(response.choices[0].message.content)
```

### 2. Multi-Turn Agent Loop with `preserve_thinking`

```python
def run_agent_turns(client, turns):
    messages = [{"role": "system", "content": SYSTEM_PROMPT}]
    for user_input in turns:
        messages.append({"role": "user", "content": user_input})
        resp = client.chat.completions.create(
            model="qwen3.8-max",
            messages=messages,
            extra_body={
                "enable_thinking": True,
                # Reasoning from earlier turns is retained — do NOT disable
                # this in agent loops; it preserves continuity of thought.
                "preserve_thinking": True,
            },
        )
        reply = resp.choices[0].message
        messages.append({"role": "assistant", "content": reply.content})
    return messages
```

### 3. Function Calling

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "search_docs",
            "description": "Search internal documentation",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "top_k": {"type": "integer"},
                },
                "required": ["query"],
            },
        },
    }
]

response = client.chat.completions.create(
    model="qwen3.8-max",
    messages=[{"role": "user", "content": "Find our retry policy for payment webhooks."}],
    tools=tools,
    tool_choice="auto",
)
```

### 4. Self-Hosting Qwen3-Coder-Next (SGLang / vLLM)

```python
# CRITICAL: use the NEW Qwen3-Coder tokenizer — special-token IDs changed
# vs older Qwen models. Function calling requires the new `qwen3_coder`
# tool parser in SGLang/vLLM.

# vLLM OpenAI-compatible server (concept):
# vllm serve Qwen/Qwen3-Coder-Next \
#   --tool-parser qwen3_coder \
#   --max-model-len 262144        # extend to 1M via YaRN if needed

CODER_NEXT_CONFIG = {
    "model": "Qwen/Qwen3-Coder-Next",
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 40,
    "max_tokens": 65_536,        # recommended max output
    # Non-thinking model: no enable_thinking flag needed, no <think> blocks
}
```

Qwen3-Coder-Next is built for agentic coding and works with **Claude Code, Qwen Code, and Cline**; it supports **FIM** (fill-in-the-middle) and 358 languages.

### 5. Prompt Template for Agentic Coding

```
GOAL: Implement the feature described in the spec and make the test suite pass.

###
SPEC:
{specification}
###
REPOSITORY CONTEXT:
{relevant_files}
###
CONSTRAINTS:
- Follow existing code style; no new dependencies
- Add tests for new behaviour
- Do not modify files outside {allowed_paths}
###
SUCCESS CRITERIA:
- All existing tests pass
- New tests cover the acceptance criteria in the spec
```

---

## Optimisation & Migration Guidance

### Cost Optimisation

```python
COST_LEVERS = {
    "context_cache": {
        # qwen3.8-max (CN regions, per 1M tokens, CNY)
        "implicit_cache_input": 1.5,   # vs 12 standard input
        "explicit_cache_create": 15,
        "explicit_cache_read": 1,
        "note": "Cache hits on coder models billed at 20% (implicit) / 10% (explicit)",
    },
    "batch_api": "Half price (CN only for qwen3.8-max; also for qwen3-max)",
    "reasoning_effort": "Drop from xhigh to medium/low for simple turns",
    "model_tiering": [
        "qwen3.8-max for frontier tasks",
        "qwen3-coder-plus / coder-next for coding",
        "qwen3.5-plus (from $0.4/$2.4, 1M context) for general work",
        "qwen3.5-flash (from $0.1/$0.4) for high-volume tasks",
    ],
}
```

### Pricing Reference (per 1M tokens, input/output)

```python
PRICING = {
    "qwen3.8-max": {
        "Beijing/US/Japan/Germany": "CNY12 / CNY36 (~$1.7 / ~$5)",
        "Singapore": "CNY14.988 / CNY44.965",
        "third_party_estimate": "$2 / $6 USD",
        "note": "Listed in CNY; USD figures approximate",
    },
    "qwen3-max (International, tiered by request input size)": {
        "0-32K": "$1.2 / $6",
        "32-128K": "$2.4 / $12",
        "128-252K": "$3 / $15",
        "older snapshot (Global/Virginia)": "$0.359 / $1.434 base tier",
    },
    "qwen3-coder-plus": "$1 / $5 (0-32K) scaling to $6 / $60 (256K-1M)",
    "qwen3-coder-flash": "from $0.30 / $1.50",
    "qwen3-coder-next (hosted)": "from $0.30 / $1.50",
}
```

### Migration Notes

```python
MIGRATION_CHECKLIST = {
    "from_older_qwen_to_qwen3_coder": [
        "MUST switch to the new tokenizer — special-token IDs changed",
        "Use the new `qwen3_coder` tool parser in SGLang/vLLM for function calling",
        "Qwen3-Coder-Next: drop enable_thinking=False; the model never emits <think> blocks",
    ],
    "qwen3_max_snapshots": [
        "qwen3-max-2026-01-23 integrates thinking + non-thinking in one snapshot",
        "It adds three built-in tools during reasoning (web search, web extractor, code interpreter)",
        "vs qwen3-max-2025-09-23 which is non-thinking only",
    ],
    "to_qwen3_8": [
        "Move from thinking_budget-style control to `reasoning_effort`",
        "Keep `preserve_thinking` ON for multi-turn / agent loops",
        "Re-budget max_tokens: reasoning up to 262,144 + final response up to 131,072",
    ],
    "avoid": [
        "Legacy `qwen-max` alias — frozen at Qwen2.5-Max (2025-01-25), 32K context",
    ],
}
```

### Latency vs Quality Trade-offs
- **`reasoning_effort: low`** — cheapest and fastest; suitable for classification, extraction, routing.
- **`reasoning_effort: medium`** — default choice for most production tasks.
- **`reasoning_effort: xhigh`** — reserve for genuinely hard reasoning, debugging, and architecture work.
- **Open 2.4T-A95B** — thinking cannot be disabled; plan serving latency accordingly.

---

## Conclusion

Qwen3.8 pairs a frontier proprietary flagship (`qwen3.8-max`, 1M context, multimodal input, tunable thinking) with the first open release of a Max-class model (Qwen3.8-2.4T-A95B, thinking-only). The prompting craft remains the official guidance: clarity first, a structured framework (Context/Objective/Style/Tone/Audience/Response format), few-shot examples, distinctive separators, Prompt Chaining for decomposable tasks, and the instructions + JSON template + constraints + example pattern for hallucination-resistant structured output. The operational craft is new: `reasoning_effort` instead of thinking budgets, `preserve_thinking` for agent loops, the new Qwen3-Coder tokenizer and `qwen3_coder` tool parser, and aggressive use of context caching to control cost.

### Checklist for Success
1. **Right model**: `qwen3.8-max` for frontier/multimodal, Qwen3-Coder-Next for agentic coding, `qwen3.5-plus/flash` for cost-sensitive volume — never the legacy `qwen-max` alias.
2. **Right sampling**: temperature 1.0 / top_p 0.95 / top_k 20 for Qwen3.8 (top_k 40 for Coder-Next); only raise `presence_penalty` if repetition appears.
3. **Right reasoning level**: default `reasoning_effort: xhigh` for hard tasks, `medium`/`low` for the rest; keep `preserve_thinking` on in multi-turn loops.
4. **Clear prompts**: apply the six-element framework; use `###`/`===`/`>>>` separators; prefer Prompt Chaining over CoT for decomposable tasks.
5. **Structured output**: combine instructions + JSON template + constraints + a conforming example to minimise hallucination.
6. **Correct infra**: new Qwen3-Coder tokenizer, `qwen3_coder` tool parser, context caching and batch mode for cost, and token budgets that account for up to 262K reasoning tokens.
7. **Iterate**: test prompts against real inputs and fold feedback into revisions.

---

## Sources

- https://help.aliyun.com/en/model-studio/qwen3-8-max — qwen3.8-max API reference (specs, pricing, `reasoning_effort`, `preserve_thinking`)
- https://github.com/QwenLM/Qwen3.8 — Qwen3.8 open releases
- https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B — open flagship model card (architecture, thinking-only, sampling)
- https://huggingface.co/Qwen/Qwen3-Coder-Next — Qwen3-Coder-Next model card (non-thinking, agentic coding, tool parser)
- https://github.com/QwenLM/Qwen3-Coder — Qwen3-Coder family repository
- https://alibabacloud.com/help/en/model-studio — Model Studio models documentation and Prompt Engineering Guide
- https://qwen.ai — Qwen blog ("Qwen3.8-Max: A New Bar for Coding and Cowork")
