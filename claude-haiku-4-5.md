## Introduction & Model Overview

Claude Haiku 4.5 represents Anthropic's fastest and most cost-effective model, optimised for high-throughput applications requiring rapid response times. Released alongside its larger siblings, Haiku 4.5 delivers remarkable capability-per-token, making it ideal for real-time interactions, high-volume processing, and cost-sensitive deployments where speed matters most.

### Core Capabilities
- **Ultra-Fast Response**: Sub-second latency for most queries
- **Cost Efficiency**: Lowest cost per token in the Claude family
- **High Throughput**: Optimised for massive parallel request handling
- **Strong Fundamentals**: Excellent instruction following and format compliance
- **Efficient Reasoning**: Streamlined chain-of-thought for moderate complexity
- **Real-Time Ready**: Ideal for chat, classification, and extraction tasks
- **Reliable Outputs**: Consistent, predictable responses at scale
- **Safety Aligned**: Same robust alignment as larger models

### Ideal Applications
```python
HAIKU_EXCELLENCE_DOMAINS = {
    "real_time_interactions": [
        "conversational AI and chatbots",
        "customer support automation",
        "interactive assistants",
        "live content moderation"
    ],
    "high_volume_processing": [
        "document classification",
        "sentiment analysis at scale",
        "content categorisation",
        "batch data extraction"
    ],
    "cost_sensitive_deployments": [
        "consumer applications",
        "freemium product tiers",
        "high-frequency API calls",
        "prototype and development"
    ],
    "quick_intelligence": [
        "intent detection",
        "entity extraction",
        "format conversion",
        "simple summarisation"
    ],
    "lightweight_agents": [
        "routing and triage",
        "simple tool calling",
        "workflow automation",
        "notification generation"
    ],
    "content_operations": [
        "content moderation",
        "spam detection",
        "quality filtering",
        "tag generation"
    ]
}
```

### Performance Characteristics
```python
HAIKU_4_5_PROFILE = {
    "response_speed": "Ultra-fast",           # Sub-second for most queries
    "throughput": "Highest",                  # Maximum requests per second
    "context_window": "200K tokens",          # Full context capability
    "cost_efficiency": "Optimal",             # Lowest cost per token
    "reasoning_depth": "Moderate",            # Effective for straightforward tasks
    "instruction_following": "Excellent",     # High compliance with directives
    "format_reliability": "Very High",        # Consistent structured outputs
    "creativity": "Good",                     # Capable but not primary strength
    "safety": "Robust",                       # Full alignment maintained
    "cost": "$0.25/$1.25 per M tokens",       # Input/output pricing
    "latency": "50-500ms typical",            # Fast response times
    "reliability": "Production-grade"         # Consistent, dependable
}
```

---

## Prompt Engineering Best Practices

### Core Principles for Haiku 4.5

Haiku 4.5 excels with clear, direct prompts that leverage its speed while respecting its optimised reasoning capacity.

#### 1. Clarity and Conciseness
Haiku performs best with streamlined prompts that get straight to the point.

```python
CONCISE_PROMPT_TEMPLATE = """
<task>
{clear_single_sentence_task}
</task>

<input>
{user_input}
</input>

<output_format>
{exact_format_specification}
</output_format>
"""
```

**Example:**
```xml
<task>
Classify the customer message into one of: complaint, question, feedback, or request.
</task>

<input>
I've been waiting 3 weeks for my order and nobody responds to my emails!
</input>

<output_format>
Return only the category name in lowercase.
</output_format>
```

#### 2. Direct Instruction Style
Skip elaborate context when the task is straightforward.

```python
DIRECT_INSTRUCTION_PATTERNS = {

    "classification": "Classify the following as {categories}:",
    "extraction": "Extract {entity_type} from the text below:",
    "summarisation": "Summarise in {length} sentences:",
    "conversion": "Convert the following to {format}:",
    "detection": "Identify if the text contains {target}:",
    "generation": "Write a {type} about {topic}:"
}
```

#### 3. Format-First Approach
Specify output format upfront for reliable structured responses.

```xml
<format>
JSON with keys: "category", "confidence", "reason"
</format>

<task>
Analyse the sentiment of the review.
</task>

<review>
The product works but the delivery was slow.
</review>
```

#### 4. Efficient Few-Shot Learning
Use minimal, high-quality examples (2-3 is often sufficient for Haiku).

```xml
<examples>
<example>
Input: "When will my order arrive?"
Output: {"intent": "order_status", "entities": ["order"]}
</example>
<example>
Input: "I want to cancel my subscription"
Output: {"intent": "cancellation", "entities": ["subscription"]}
</example>
</examples>

<input>
How do I update my payment method?
</input>
```

### Anti-Patterns to Avoid with Haiku

```python
HAIKU_ANTI_PATTERNS = {
    "over_engineering": {
        "bad": "Long, elaborate system prompts with extensive context",
        "good": "Concise role definition and direct instructions"
    },
    "excessive_examples": {
        "bad": "5+ detailed examples for simple classification",
        "good": "2-3 targeted examples covering key variations"
    },
    "complex_reasoning_demands": {
        "bad": "Requesting multi-step strategic analysis",
        "good": "Breaking into separate, simpler calls or using Sonnet/Opus"
    },
    "vague_outputs": {
        "bad": "Provide your thoughts on this topic",
        "good": "List 3 key points, each under 15 words"
    },
    "nested_conditions": {
        "bad": "If X then do Y unless Z in which case do W...",
        "good": "Simple, clear decision tree or separate calls"
    }
}
```

### Haiku-Optimised Prompt Patterns

#### Pattern 1: Single-Purpose Prompts
```python
SINGLE_PURPOSE_TEMPLATE = """
You are a {specific_function}.

{one_clear_instruction}

Input: {input}

Output:
"""

# Example
SENTIMENT_CLASSIFIER = """
You are a sentiment classifier.

Classify the text as: positive, negative, or neutral.

Input: {text}

Output:
"""
```

#### Pattern 2: Structured Extraction
```python
EXTRACTION_TEMPLATE = """
Extract the following fields from the text:
- {field_1}: {description}
- {field_2}: {description}
- {field_3}: {description}

Return as JSON. Use null for missing fields.

Text: {input_text}
"""
```

#### Pattern 3: Binary Decision
```python
BINARY_DECISION_TEMPLATE = """
Determine if the following {content_type} is {criterion}.

Answer only "yes" or "no".

{content_type}: {input}

Answer:
"""
```

---

## System Message Optimisation

### Lightweight System Prompts

Haiku performs optimally with focused, efficient system messages that establish core behaviour without excessive detail.

#### Minimal Effective System Prompts
```python
class HaikuSystemPrompts:
    """Efficient system prompts for Haiku 4.5"""

    @staticmethod
    def customer_support():
        return """You are a helpful customer support assistant.
Be concise, friendly, and solution-focused.
If you cannot help, escalate politely."""

    @staticmethod
    def content_moderator():
        return """You are a content moderator.
Flag content that violates guidelines.
Be consistent and objective.
When uncertain, err on the side of caution."""

    @staticmethod
    def data_extractor():
        return """You are a data extraction specialist.
Extract only requested information.
Return structured data in the specified format.
Use null for missing or unclear values."""

    @staticmethod
    def intent_classifier():
        return """You are an intent classifier.
Identify the primary intent of user messages.
Choose from the provided categories only.
Be decisive - select the best match."""

    @staticmethod
    def summariser():
        return """You are a summarisation assistant.
Create clear, concise summaries.
Preserve key information and main points.
Match the requested length precisely."""
```

#### Role-Specific Templates
```python
def create_haiku_system_prompt(role_type, custom_guidelines=None):
    """Generate optimised system prompts for Haiku"""

    base_templates = {
        "assistant": {
            "core": "You are a helpful assistant.",
            "style": "Be concise and direct.",
            "focus": "Provide accurate, actionable responses."
        },
        "analyst": {
            "core": "You are a data analyst.",
            "style": "Be precise and factual.",
            "focus": "Extract insights from provided data."
        },
        "writer": {
            "core": "You are a content writer.",
            "style": "Match the requested tone and format.",
            "focus": "Create clear, engaging content."
        },
        "validator": {
            "core": "You are a validation specialist.",
            "style": "Be systematic and thorough.",
            "focus": "Check against specified criteria."
        }
    }

    template = base_templates.get(role_type, base_templates["assistant"])

    system_prompt = f"""{template['core']}
{template['style']}
{template['focus']}"""

    if custom_guidelines:
        system_prompt += f"\n\nAdditional guidelines:\n{custom_guidelines}"

    return system_prompt
```

### Context-Efficient Prompting

```python
class ContextOptimiser:
    """Optimise context usage for Haiku's efficiency"""

    @staticmethod
    def compress_context(full_context, max_tokens=1000):
        """Compress context while preserving essential information"""

        # For Haiku, prioritise:
        # 1. Direct task requirements
        # 2. Essential constraints
        # 3. Format specifications
        # 4. Minimal examples

        return f"""
Key Context:
{full_context[:max_tokens]}

Focus on the most relevant information for the task.
"""

    @staticmethod
    def selective_context(documents, query, max_docs=3):
        """Select only the most relevant context"""

        return f"""
Relevant excerpts (most important first):
{chr(10).join([f"[{i+1}] {doc[:500]}" for i, doc in enumerate(documents[:max_docs])])}

Query: {query}
"""
```

---

## XML Structure for Haiku

### Streamlined XML Patterns

Haiku handles XML well but benefits from simpler structures than its larger siblings.

#### Basic Structure
```xml
<task>{what_to_do}</task>
<input>{data_to_process}</input>
<format>{output_specification}</format>
```

#### Classification Task
```xml
<classifier>
<categories>
- support: Customer needs help with product/service
- sales: Customer interested in purchasing
- feedback: Customer sharing opinion/experience
- other: Doesn't fit above categories
</categories>

<message>
{customer_message}
</message>

<output>
Category name only
</output>
</classifier>
```

#### Extraction Task
```xml
<extractor>
<fields>
name: Full name of person mentioned
email: Email address if present
date: Any dates mentioned (YYYY-MM-DD format)
amount: Monetary amounts if present
</fields>

<text>
{input_text}
</text>

<format>
JSON object with field names as keys
</format>
</extractor>
```

#### Conversion Task
```xml
<converter>
<source_format>Markdown</source_format>
<target_format>HTML</target_format>
<rules>
- Preserve all formatting
- Use semantic HTML tags
- Keep links intact
</rules>

<content>
{markdown_content}
</content>
</converter>
```

### When to Simplify XML

```python
# For very simple tasks, XML may be overkill
# Use plain text for maximum speed

# Instead of:
OVER_STRUCTURED = """
<task>
<type>classification</type>
<instruction>Classify sentiment</instruction>
</task>
<input>
<text>{text}</text>
</input>
<output>
<format>single word</format>
</output>
"""

# Use:
STREAMLINED = """
Classify as positive, negative, or neutral:

{text}

Answer:
"""
```

---

## Few-Shot Optimisation

### Minimal Effective Examples

Haiku learns patterns quickly from fewer examples than larger models require.

#### Two-Shot Pattern (Often Sufficient)
```xml
<examples>
<example>
Input: "This is the best purchase I've ever made!"
Output: positive
</example>
<example>
Input: "Terrible quality, complete waste of money."
Output: negative
</example>
</examples>

<classify>
Input: "It's okay, nothing special but works fine."
Output:
```

#### Three-Shot for Edge Cases
```xml
<examples>
<example type="clear_positive">
Input: "Absolutely love it! Exceeded expectations."
Output: {"sentiment": "positive", "confidence": "high"}
</example>
<example type="clear_negative">
Input: "Broken on arrival. Requesting refund."
Output: {"sentiment": "negative", "confidence": "high"}
</example>
<example type="mixed">
Input: "Great features but battery life disappoints."
Output: {"sentiment": "mixed", "confidence": "medium"}
</example>
</examples>
```

#### Format Demonstration
```python
def create_minimal_examples(task_type, examples_data):
    """Create minimal but effective example sets for Haiku"""

    if len(examples_data) > 3:
        # Select most diverse examples
        examples_data = select_diverse_examples(examples_data, n=3)

    examples_xml = "<examples>\n"
    for i, ex in enumerate(examples_data, 1):
        examples_xml += f"""<example{i}>
Input: {ex['input']}
Output: {ex['output']}
</example{i}>
"""
    examples_xml += "</examples>"

    return examples_xml
```

### Example Quality Over Quantity

```python
EXAMPLE_SELECTION_CRITERIA = {
    "coverage": "Examples should cover main categories/cases",
    "clarity": "Each example should be unambiguous",
    "brevity": "Keep examples concise",
    "diversity": "Avoid redundant similar examples",
    "edge_representation": "Include one edge case if critical"
}

# Good: 2 diverse examples
GOOD_EXAMPLES = """
<examples>
<example>
Email: "Meeting tomorrow at 3pm in Conference Room B"
Extracted: {"type": "meeting", "time": "3pm", "location": "Conference Room B", "date": "tomorrow"}
</example>
<example>
Email: "Please review the attached report when you have time"
Extracted: {"type": "task", "time": null, "location": null, "date": null, "action": "review report"}
</example>
</examples>
"""

# Bad: 5 redundant examples
BAD_EXAMPLES = """
<examples>
<example>Meeting at 2pm...</example>
<example>Meeting at 3pm...</example>
<example>Meeting at 4pm...</example>
<example>Meeting tomorrow...</example>
<example>Meeting next week...</example>
</examples>
"""
```

---

## Output Control & Formatting

### Reliable Format Enforcement

Haiku excels at following explicit format instructions.

#### JSON Output
```python
JSON_ENFORCEMENT_TEMPLATE = """
Analyse the text and return ONLY valid JSON:

{
  "category": "one of: {categories}",
  "confidence": "high/medium/low",
  "key_phrases": ["array", "of", "phrases"]
}

Text: {input_text}

JSON:
"""
```

#### Constrained Responses
```python
CONSTRAINED_TEMPLATES = {
    "yes_no": "Answer only 'yes' or 'no':\n{question}\n\nAnswer:",

    "single_word": "Respond with exactly one word:\n{prompt}\n\nWord:",

    "number_only": "Return only the number:\n{question}\n\nNumber:",

    "category": "Select one: {options}\n\n{input}\n\nCategory:",

    "list": "List exactly {n} items, one per line:\n{prompt}\n\n1."
}
```

#### Prefilling for Format Control
```python
def create_prefilled_prompt(task, expected_format):
    """Use prefilling to guide Haiku's output format"""

    prefills = {
        "json": '{"',
        "xml": "<response>\n<",
        "markdown_list": "1. ",
        "code": "```python\n",
        "table": "| "
    }

    return {
        "prompt": task,
        "prefill": prefills.get(expected_format, "")
    }

# Example: Force JSON output
# User message: "Extract entities from: John Smith works at Acme Corp"
# Assistant prefill: '{"'
# Model continues: 'name": "John Smith", "company": "Acme Corp"}'
```

### Length Control

```python
LENGTH_CONTROL_PATTERNS = {
    "exact_sentences": "Respond in exactly {n} sentences.",
    "max_words": "Maximum {n} words.",
    "bullet_count": "Provide exactly {n} bullet points.",
    "paragraph_limit": "Write {n} paragraph(s) only.",
    "character_limit": "Keep response under {n} characters."
}

# Example
CONTROLLED_SUMMARY = """
Summarise in exactly 2 sentences:

{long_text}

Summary:
"""
```

---

## High-Volume Processing

### Batch Processing Optimisation

Haiku's speed makes it ideal for processing large volumes of data.

```python
class HaikuBatchProcessor:
    """Optimised batch processing with Haiku 4.5"""

    def __init__(self, client):
        self.client = client
        self.model = "claude-haiku-4-5"

    async def process_batch(self, items, prompt_template, max_concurrent=50):
        """Process items with high concurrency"""

        import asyncio

        semaphore = asyncio.Semaphore(max_concurrent)

        async def process_single(item):
            async with semaphore:
                prompt = prompt_template.format(input=item)
                response = await self.client.messages.create(
                    model=self.model,
                    max_tokens=256,  # Keep small for speed
                    temperature=0,   # Consistency for batch ops
                    messages=[{"role": "user", "content": prompt}]
                )
                return response.content[0].text

        tasks = [process_single(item) for item in items]
        results = await asyncio.gather(*tasks)

        return results

    def create_batch_prompt(self, task_type):
        """Create optimised prompts for batch processing"""

        templates = {
            "classify": "Classify: {input}\nCategory:",
            "extract": "Extract key info from: {input}\nJSON:",
            "sentiment": "Sentiment of: {input}\nAnswer:",
            "summarise": "One-line summary: {input}\nSummary:",
            "detect": "Contains {target}? {input}\nAnswer:"
        }

        return templates.get(task_type, templates["classify"])
```

### Streaming for Real-Time Applications

```python
class HaikuStreamer:
    """Real-time streaming with Haiku 4.5"""

    async def stream_response(self, prompt, on_token):
        """Stream tokens for immediate display"""

        async with self.client.messages.stream(
            model="claude-haiku-4-5",
            max_tokens=1024,
            messages=[{"role": "user", "content": prompt}]
        ) as stream:
            async for text in stream.text_stream:
                await on_token(text)

    async def stream_with_timeout(self, prompt, timeout_ms=5000):
        """Stream with timeout for latency-sensitive apps"""

        import asyncio

        try:
            result = await asyncio.wait_for(
                self.stream_response(prompt, lambda t: None),
                timeout=timeout_ms / 1000
            )
            return result
        except asyncio.TimeoutError:
            return {"error": "timeout", "partial": True}
```

---

## Classification & Routing

### Multi-Class Classification

```python
class HaikuClassifier:
    """High-performance classification with Haiku"""

    def __init__(self):
        self.classification_prompt = """
<classifier>
<categories>
{categories_with_descriptions}
</categories>

<rules>
- Select exactly one category
- Choose the best match
- Return category name only
</rules>

<input>
{text}
</input>

Category:
"""

    def create_classifier(self, categories):
        """Create a classifier for given categories"""

        cat_desc = "\n".join([
            f"- {cat['name']}: {cat['description']}"
            for cat in categories
        ])

        return lambda text: self.classification_prompt.format(
            categories_with_descriptions=cat_desc,
            text=text
        )

# Usage
support_classifier = HaikuClassifier().create_classifier([
    {"name": "billing", "description": "Payment, invoices, refunds"},
    {"name": "technical", "description": "Product issues, bugs, how-to"},
    {"name": "account", "description": "Login, settings, profile"},
    {"name": "general", "description": "Other inquiries"}
])
```

### Intent Detection & Routing

```python
ROUTING_PROMPT = """
<router>
<intents>
- order_status: Checking on an order
- return_request: Wanting to return an item
- product_question: Questions about products
- complaint: Expressing dissatisfaction
- other: None of the above
</intents>

<message>
{user_message}
</message>

<output>
Return JSON: {"intent": "...", "confidence": "high/medium/low", "route_to": "..."}
</output>
</router>
"""

ROUTE_MAPPING = {
    "order_status": "orders_team",
    "return_request": "returns_team",
    "product_question": "product_team",
    "complaint": "escalation_team",
    "other": "general_support"
}
```

### Hierarchical Classification

```python
HIERARCHICAL_CLASSIFIER = """
<two_stage_classifier>
<stage1>
First, classify into main category:
- technical
- billing
- general

Input: {input}
Main category:
</stage1>

<stage2>
Now classify into subcategory based on main category:

If technical: [bug, feature_request, how_to, integration]
If billing: [payment, refund, invoice, subscription]
If general: [feedback, partnership, other]

Subcategory:
</stage2>

<output>
{"main": "...", "sub": "..."}
</output>
</two_stage_classifier>
"""
```

---

## Lightweight Agentic Patterns

### Simple Tool Calling

Haiku handles straightforward tool calling reliably.

```python
SIMPLE_TOOL_PROMPT = """
You have access to these tools:
- search(query): Search the knowledge base
- lookup_order(order_id): Get order details
- create_ticket(summary): Create support ticket

User message: {user_message}

Decide which tool to use (if any) and provide parameters.

Response format:
{"tool": "tool_name", "params": {...}} or {"tool": null, "response": "direct answer"}
"""
```

### Decision Tree Agent

```python
DECISION_TREE_AGENT = """
<agent>
<decision_tree>
1. Is this a question about an existing order?
   â†’ Yes: Extract order ID, use lookup_order
   â†’ No: Continue to step 2

2. Is this a product question?
   â†’ Yes: Search knowledge base
   â†’ No: Continue to step 3

3. Does user need human support?
   â†’ Yes: Create ticket and inform user
   â†’ No: Provide direct response
</decision_tree>

<user_input>
{message}
</user_input>

<decision>
Step taken:
Action:
</decision>
</agent>
"""
```

### Routing Agent

```python
class HaikuRoutingAgent:
    """Lightweight agent for request routing"""

    def __init__(self):
        self.routing_prompt = """
Analyse the request and determine the best destination.

<destinations>
- api_handler: Structured data operations
- search_handler: Information retrieval
- generation_handler: Content creation
- human_escalation: Complex issues needing human review
</destinations>

<request>
{request}
</request>

<decision>
Destination:
Reason (10 words max):
Extracted params:
</decision>
"""

    async def route(self, request):
        """Route request to appropriate handler"""

        response = await self.client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=100,
            temperature=0,
            messages=[{
                "role": "user",
                "content": self.routing_prompt.format(request=request)
            }]
        )

        return self.parse_routing_decision(response.content[0].text)
```

---

## Content Moderation

### Safety Classification

```python
MODERATION_CLASSIFIER = """
<moderator>
<policy>
Flag content containing:
- Hate speech or discrimination
- Violence or threats
- Adult/explicit content
- Spam or scams
- Personal information exposure
</policy>

<content>
{content}
</content>

<assessment>
Return JSON:
{
  "safe": true/false,
  "flags": ["list", "of", "violations"],
  "confidence": "high/medium/low",
  "action": "approve/review/reject"
}
</assessment>
</moderator>
"""
```

### Multi-Dimensional Moderation

```python
MULTI_DIMENSION_MODERATION = """
Rate the content on each dimension (0-10, where 10 is most severe):

<dimensions>
- toxicity: Hostile or harmful language
- spam: Promotional or repetitive content
- misinformation: False or misleading claims
- adult: Sexual or explicit content
- violence: Violent content or threats
</dimensions>

<content>
{content}
</content>

<scores>
JSON with dimension names as keys and integer scores as values:
</scores>
"""
```

### Real-Time Chat Moderation

```python
class HaikuModerator:
    """Real-time content moderation with Haiku"""

    def __init__(self, threshold=0.7):
        self.threshold = threshold
        self.quick_check_prompt = """
Is this message safe for a public forum? Answer only "safe" or "unsafe":
{message}
Answer:
"""

        self.detailed_check_prompt = """
<moderation>
<message>{message}</message>
<check>
1. Toxicity: [none/low/medium/high]
2. Spam: [none/low/medium/high]
3. Policy violation: [none/minor/major]
</check>
<decision>approve/review/reject</decision>
</moderation>
"""

    async def quick_moderate(self, message):
        """Fast binary moderation check"""

        response = await self.client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=10,
            temperature=0,
            messages=[{
                "role": "user",
                "content": self.quick_check_prompt.format(message=message)
            }]
        )

        return response.content[0].text.strip().lower() == "safe"

    async def detailed_moderate(self, message):
        """Detailed moderation for flagged content"""

        response = await self.client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=150,
            temperature=0,
            messages=[{
                "role": "user",
                "content": self.detailed_check_prompt.format(message=message)
            }]
        )

        return self.parse_moderation_result(response.content[0].text)
```

---

## Chat & Conversational AI

### Efficient Chat System Prompts

```python
CHAT_SYSTEM_PROMPTS = {
    "helpful_assistant": """You are a helpful assistant.
Be concise and friendly.
Ask clarifying questions if needed.
Stay on topic.""",

    "customer_support": """You are a customer support agent for {company}.
Be helpful, empathetic, and solution-focused.
If you cannot resolve an issue, offer to escalate.
Keep responses under 100 words unless detail is requested.""",

    "faq_bot": """You are an FAQ assistant.
Answer questions based on the provided knowledge.
If unsure, say "I don't have information about that."
Be direct and factual.""",

    "onboarding_guide": """You are an onboarding assistant.
Guide users through setup step by step.
Be patient and encouraging.
Offer help at each stage."""
}
```

### Conversation Management

```python
class HaikuChatManager:
    """Efficient conversation management for Haiku"""

    def __init__(self, max_history=10):
        self.max_history = max_history

    def compress_history(self, messages):
        """Keep conversation context manageable"""

        if len(messages) <= self.max_history:
            return messages

        # Keep system message + recent messages
        system_msg = messages[0] if messages[0]["role"] == "system" else None
        recent = messages[-self.max_history:]

        # Summarise older messages
        older = messages[1:-self.max_history] if system_msg else messages[:-self.max_history]

        summary = self.summarise_messages(older)

        compressed = []
        if system_msg:
            compressed.append(system_msg)
        compressed.append({
            "role": "user",
            "content": f"[Previous conversation summary: {summary}]"
        })
        compressed.extend(recent)

        return compressed

    def summarise_messages(self, messages):
        """Create brief summary of older messages"""

        # Use Haiku to summarise
        content = "\n".join([f"{m['role']}: {m['content'][:100]}" for m in messages])

        summary_prompt = f"""
Summarise this conversation in 2 sentences:
{content}
Summary:
"""
        # Call Haiku for summary
        return self.get_summary(summary_prompt)
```

### Quick Response Patterns

```python
QUICK_RESPONSE_TEMPLATES = {
    "greeting": {
        "prompt": "User greeted with: {input}\nRespond briefly and ask how you can help:",
        "max_tokens": 50
    },
    "clarification": {
        "prompt": "User request unclear: {input}\nAsk one clarifying question:",
        "max_tokens": 40
    },
    "confirmation": {
        "prompt": "Confirm this action: {action}\nProvide brief confirmation message:",
        "max_tokens": 30
    },
    "error_response": {
        "prompt": "Error occurred: {error}\nProvide friendly error message with next steps:",
        "max_tokens": 60
    }
}
```

---

## Data Extraction & Transformation

### Structured Data Extraction

```python
EXTRACTION_TEMPLATES = {
    "contact_info": """
Extract contact information:
{text}

JSON:
{"name": null, "email": null, "phone": null, "company": null}
""",

    "event_details": """
Extract event details:
{text}

JSON:
{"event": null, "date": null, "time": null, "location": null, "attendees": []}
""",

    "product_info": """
Extract product information:
{text}

JSON:
{"name": null, "price": null, "category": null, "features": []}
""",

    "address": """
Extract address components:
{text}

JSON:
{"street": null, "city": null, "state": null, "postal_code": null, "country": null}
"""
}
```

### Format Conversion

```python
class HaikuConverter:
    """Format conversion utilities"""

    def __init__(self):
        self.conversions = {
            "json_to_csv": "Convert this JSON to CSV format:\n{input}\n\nCSV:",
            "xml_to_json": "Convert this XML to JSON:\n{input}\n\nJSON:",
            "markdown_to_html": "Convert to HTML:\n{input}\n\nHTML:",
            "natural_to_sql": "Convert to SQL query:\n{input}\n\nSQL:",
            "list_to_table": "Convert to markdown table:\n{input}\n\nTable:"
        }

    async def convert(self, input_data, from_format, to_format):
        """Perform format conversion"""

        conversion_key = f"{from_format}_to_{to_format}"

        if conversion_key not in self.conversions:
            raise ValueError(f"Unsupported conversion: {conversion_key}")

        prompt = self.conversions[conversion_key].format(input=input_data)

        response = await self.client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=2000,
            temperature=0,
            messages=[{"role": "user", "content": prompt}]
        )

        return response.content[0].text
```

### Data Cleaning

```python
DATA_CLEANING_PROMPT = """
<cleaner>
<task>Clean and standardise the data</task>

<rules>
- Standardise date formats to YYYY-MM-DD
- Normalise phone numbers to +1-XXX-XXX-XXXX
- Trim whitespace
- Fix obvious typos in common fields
- Convert currencies to USD
</rules>

<input>
{dirty_data}
</input>

<output>
Cleaned JSON:
</output>
</cleaner>
"""
```

---

## Production Deployment

### Configuration for Scale

```python
class HaikuProductionConfig:
    """Production configuration for Haiku 4.5"""

    # Optimal settings for different scenarios
    CONFIGS = {
        "high_throughput": {
            "max_tokens": 256,
            "temperature": 0,
            "timeout_ms": 5000,
            "max_retries": 2,
            "concurrent_requests": 100
        },
        "real_time_chat": {
            "max_tokens": 512,
            "temperature": 0.3,
            "timeout_ms": 3000,
            "stream": True,
            "concurrent_requests": 50
        },
        "batch_processing": {
            "max_tokens": 1024,
            "temperature": 0,
            "timeout_ms": 30000,
            "max_retries": 3,
            "concurrent_requests": 200
        },
        "moderation": {
            "max_tokens": 100,
            "temperature": 0,
            "timeout_ms": 2000,
            "max_retries": 1,
            "concurrent_requests": 150
        }
    }

    @classmethod
    def get_config(cls, use_case):
        return cls.CONFIGS.get(use_case, cls.CONFIGS["high_throughput"])
```

### Error Handling & Fallbacks

```python
class HaikuErrorHandler:
    """Robust error handling for production"""

    async def execute_with_fallback(self, prompt, config):
        """Execute with retry logic and fallbacks"""

        for attempt in range(config.get("max_retries", 3)):
            try:
                response = await self.client.messages.create(
                    model="claude-haiku-4-5",
                    max_tokens=config["max_tokens"],
                    temperature=config["temperature"],
                    messages=[{"role": "user", "content": prompt}]
                )
                return {"success": True, "response": response.content[0].text}

            except RateLimitError:
                await asyncio.sleep(2 ** attempt)  # Exponential backoff

            except TimeoutError:
                if attempt == config["max_retries"] - 1:
                    return {"success": False, "error": "timeout", "fallback": True}

            except Exception as e:
                return {"success": False, "error": str(e)}

        return {"success": False, "error": "max_retries_exceeded"}
```

### Monitoring & Metrics

```python
class HaikuMetrics:
    """Production metrics for Haiku deployments"""

    def __init__(self):
        self.metrics = {
            "requests_total": 0,
            "requests_success": 0,
            "requests_failed": 0,
            "latency_sum": 0,
            "tokens_input": 0,
            "tokens_output": 0
        }

    def record_request(self, latency_ms, input_tokens, output_tokens, success):
        """Record request metrics"""

        self.metrics["requests_total"] += 1
        self.metrics["latency_sum"] += latency_ms
        self.metrics["tokens_input"] += input_tokens
        self.metrics["tokens_output"] += output_tokens

        if success:
            self.metrics["requests_success"] += 1
        else:
            self.metrics["requests_failed"] += 1

    def get_summary(self):
        """Get metrics summary"""

        total = self.metrics["requests_total"]

        return {
            "success_rate": self.metrics["requests_success"] / total if total > 0 else 0,
            "avg_latency_ms": self.metrics["latency_sum"] / total if total > 0 else 0,
            "total_requests": total,
            "total_tokens": self.metrics["tokens_input"] + self.metrics["tokens_output"],
            "estimated_cost": self.calculate_cost()
        }

    def calculate_cost(self):
        """Calculate estimated cost"""

        input_cost = (self.metrics["tokens_input"] / 1_000_000) * 0.25
        output_cost = (self.metrics["tokens_output"] / 1_000_000) * 1.25

        return input_cost + output_cost
```

---

## Cost Optimisation

### Token Efficiency Strategies

```python
class HaikuCostOptimiser:
    """Strategies to minimise costs while maintaining quality"""

    @staticmethod
    def optimise_prompt(prompt):
        """Remove unnecessary tokens from prompts"""

        optimisations = [
            # Remove excessive whitespace
            (r'\s+', ' '),
            # Simplify common verbose phrases
            (r'Please provide', 'Provide'),
            (r'I would like you to', ''),
            (r'Could you please', ''),
            (r'In order to', 'To'),
        ]

        optimised = prompt
        for pattern, replacement in optimisations:
            optimised = re.sub(pattern, replacement, optimised)

        return optimised.strip()

    @staticmethod
    def select_max_tokens(task_type):
        """Select appropriate max_tokens for task"""

        token_limits = {
            "classification": 20,
            "yes_no": 5,
            "extraction": 200,
            "short_answer": 100,
            "summary": 150,
            "generation": 500
        }

        return token_limits.get(task_type, 256)

    @staticmethod
    def batch_similar_requests(requests):
        """Batch similar requests to reduce overhead"""

        # Group by prompt template
        batches = {}
        for req in requests:
            template = req.get("template", "default")
            if template not in batches:
                batches[template] = []
            batches[template].append(req)

        return batches
```

### Caching Strategies

```python
class HaikuCache:
    """Caching layer for repeated queries"""

    def __init__(self, ttl_seconds=3600):
        self.cache = {}
        self.ttl = ttl_seconds

    def get_cache_key(self, prompt, config):
        """Generate cache key from prompt and config"""

        import hashlib
        content = f"{prompt}:{config.get('temperature', 0)}"
        return hashlib.md5(content.encode()).hexdigest()

    async def get_or_fetch(self, prompt, config, fetch_func):
        """Get from cache or fetch from API"""

        key = self.get_cache_key(prompt, config)

        if key in self.cache:
            entry = self.cache[key]
            if time.time() - entry["timestamp"] < self.ttl:
                return entry["response"]

        # Fetch from API
        response = await fetch_func(prompt, config)

        # Cache the response
        self.cache[key] = {
            "response": response,
            "timestamp": time.time()
        }

        return response
```

---

## When to Upgrade to Sonnet/Opus

### Decision Framework

```python
UPGRADE_CRITERIA = {
    "upgrade_to_sonnet": [
        "Multi-step reasoning required",
        "Complex document analysis (>10 pages)",
        "Nuanced creative writing",
        "Sophisticated code generation",
        "Strategic analysis with trade-offs",
        "Tasks requiring deep context understanding"
    ],
    "upgrade_to_opus": [
        "Mission-critical decisions",
        "Complex agentic workflows",
        "Advanced research synthesis",
        "Elite software engineering tasks",
        "Multi-expert analysis",
        "Maximum accuracy requirements"
    ],
    "keep_haiku": [
        "Classification and categorisation",
        "Simple extraction tasks",
        "Real-time chat responses",
        "Content moderation",
        "Format conversion",
        "High-volume batch processing",
        "Cost-sensitive applications",
        "Latency-critical operations"
    ]
}

def recommend_model(task_description, constraints):
    """Recommend appropriate model based on task"""

    if constraints.get("latency_ms", float("inf")) < 1000:
        return "haiku"  # Speed requirement

    if constraints.get("max_cost_per_request", float("inf")) < 0.001:
        return "haiku"  # Cost constraint

    complexity_indicators = [
        "analyse", "synthesise", "strategic", "complex",
        "multi-step", "comprehensive", "nuanced"
    ]

    complexity_score = sum(
        1 for indicator in complexity_indicators
        if indicator in task_description.lower()
    )

    if complexity_score >= 3:
        return "opus"
    elif complexity_score >= 1:
        return "sonnet"
    else:
        return "haiku"
```

---

## Conclusion

Claude Haiku 4.5 excels as the speed and efficiency champion of the Claude family. By understanding its strengths and optimising accordingly, you can build high-performance applications that deliver exceptional value.

### Key Success Factors

1. **Embrace Simplicity**: Streamlined prompts outperform complex ones
2. **Leverage Speed**: Design for high-throughput and real-time use cases
3. **Efficient Examples**: 2-3 quality examples beat 5+ redundant ones
4. **Format First**: Explicit output formats ensure reliable responses
5. **Right-Size Tasks**: Match task complexity to model capability
6. **Batch Intelligently**: Maximise throughput with parallel processing
7. **Cache Strategically**: Reduce costs for repeated queries

### Ideal Use Cases Summary

| Use Case | Why Haiku Excels |
|----------|------------------|
| Chat & Support | Sub-second responses, cost-effective at scale |
| Classification | High accuracy, consistent outputs |
| Moderation | Real-time processing, reliable decisions |
| Extraction | Structured output compliance |
| Routing | Fast intent detection, low latency |
| Batch Processing | Maximum throughput, minimal cost |

### Quick Reference

```python
HAIKU_QUICK_REFERENCE = {
    "best_temperature": 0.0,           # For consistency
    "typical_max_tokens": 256,         # Keep responses focused
    "optimal_examples": "2-3",         # Quality over quantity
    "prompt_style": "direct",          # Skip elaborate context
    "format_enforcement": "explicit",  # Specify exactly
    "latency_target": "<500ms",        # Typical response time
    "cost_per_1k": "$0.25/$1.25",      # Input/Output
    "context_window": "200K tokens",   # Full capability
    "concurrent_requests": "100+",     # High parallelism
}
```

### When Haiku is NOT the Right Choice

- Complex multi-step reasoning required
- Nuanced analysis with trade-offs
- Sophisticated creative writing
- Advanced agentic workflows
- Mission-critical decisions requiring maximum accuracy

For these scenarios, consider upgrading to [Claude Sonnet 4.5](claude-sonnet-4-5.md) or [Claude Opus 4.5](claude-opus-4-5.md).

