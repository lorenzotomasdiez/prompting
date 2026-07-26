## Introduction & Model Overview

Gemini 3 Pro represents Google's next-generation multimodal model, engineered for agentic reasoning, autonomous coding, and complex problem-solving. It introduces "Deep Think" capabilities and "Agentic Coding," allowing it to plan, learn, and execute multi-step tasks with unprecedented reliability.

### Key Capabilities
- **Agentic Reasoning**: Native ability to plan, critique, and execute complex workflows
- **Deep Think Mode**: Enhanced reasoning for solving intricate logic and math problems (Humanity's Last Exam: 37.5% | GPQA Diamond: 91.9%)
- **Context Mastery**: 1M+ token context window with high-fidelity recall
- **Agentic Coding**: Autonomous planning, learning, and execution of software engineering tasks
- **Full Multimodal**: Native understanding of text, images, audio, video, and PDFs
- **Structured Output**: Native JSON enforcement and function calling reliability

### When to Choose Gemini 3 Pro
- Autonomous agentic workflows requiring planning and self-correction
- Complex coding tasks involving entire repositories or frameworks
- Large-scale document analysis (1M+ context)
- Multimodal data extraction from video and complex PDFs
- Production systems requiring high-reliability structured outputs

---

## Core Configuration Parameters

Understanding Gemini 3 Pro's parameters is vital for controlling its advanced reasoning modes and agentic behaviors.

### Temperature & Reasoning
Gemini 3 Pro is highly sensitive to temperature for its reasoning capabilities.

```python
# Temperature Guidelines for Gemini 3 Pro
TEMPERATURE_SETTINGS = {
    "analytical_reasoning": 0.0,  # Strict logic, math, code
    "agentic_planning": 0.1,      # Consistent plan generation
    "extraction": 0.0,            # JSON/Data extraction
    "content_generation": 0.7,    # Creative writing
    "brainstorming": 0.9,         # Divergent thinking
}
```

### Top-K and Top-P
Standard nucleus sampling applies, but Gemini 3 Pro's "Deep Think" capabilities often perform best with tighter controls for logical tasks.

```python
REASONING_CONFIG = {
    "temperature": 0.1,
    "top_p": 0.95,
    "top_k": 40
}

CREATIVE_CONFIG = {
    "temperature": 0.85,
    "top_p": 0.99,
    "top_k": 40
}
```

### Output Length Control
Gemini 3 Pro supports significantly longer output generation, enabling full document creation and extensive code files.

```python
# Token Management
MAX_OUTPUT_TOKENS = 64000  # Significantly increased from previous generations

def get_generation_config(task_type):
    if task_type == "full_code_module":
        return {"max_output_tokens": 32000}
    elif task_type == "creative_writing":
        return {"max_output_tokens": 8192}
    return {"max_output_tokens": 2048}
```

---

## Agentic Prompting Principles

Gemini 3 Pro shifts from simple "instruction following" to "goal-oriented execution".

### 1. Goal-Based Prompting
Instead of micro-managing steps, define the ultimate goal and success criteria. Gemini 3 Pro excels at formulating the plan.

**Excellent Example:**
```
GOAL: Create a production-ready Python script to scrape 'example.com', parse the product data, and save it to a PostgreSQL database.

CONSTRAINTS:
- Use asyncio for concurrency
- Handle rate limiting and retries
- Use SQLAlchemy for ORM
- Include logging and error handling

SUCCESS CRITERIA:
- Script runs without errors
- Data is correctly normalized
- Database schema is automatically created
- 99% data integrity
```

### 2. The "Deep Think" Trigger
To leverage enhanced reasoning, explicitly request the model to "think" or "plan" before executing.

```
Context: We need to optimize our React application's rendering performance.

Task: Analyze the attached performance profile and recommend 3 high-impact changes.

Instruction: First, perform a Deep Think analysis of the render cycles and component dependencies. Outline your reasoning process before providing the final recommendations.
```

### 3. Multimodal Context Injection
Gemini 3 Pro can "read" video and complex PDFs. Use this for rich context.

```
[Uploaded Video: User interacting with the UI bug]
[Uploaded PDF: API Documentation]

Task: Based on the video showing the bug and the API docs, write a fix for the frontend component.
```

---

## Advanced Prompt Engineering Patterns

While Agentic prompting is new, established engineering patterns remain critical for precision.

### 1. Role-Based Prompting (Persona Adoption)
Even with advanced reasoning, defining a persona anchors the model's domain knowledge and tone.

```
You are a Senior Security Architect specializing in OAuth 2.0 flows.
Your communication style is technical, precise, and risk-averse.

Review the following authentication flow for potential vulnerabilities:
...
```

### 2. Few-Shot Prompting (For Strict Formats)
Despite high intelligence, "showing" is often better than "telling" for complex formats.

```
Task: Convert the unstructured logs into the standard incident JSON format.

EXAMPLE 1:
Log: "System crash at 14:00. Error code 503."
Output: {"timestamp": "14:00", "severity": "CRITICAL", "code": 503, "type": "crash"}

EXAMPLE 2:
Log: "Warning: High memory usage detected."
Output: {"timestamp": "UNKNOWN", "severity": "WARNING", "code": null, "type": "resource"}

INPUT:
Log: "Connection timeout on port 8080."
Output:
```

### 3. XML Delimiters for Context
For the 1M+ token window, use XML tags to clearly separate different parts of the prompt. Gemini 3 Pro respects these boundaries well.

```
<documents>
    <doc id="1">...</doc>
    <doc id="2">...</doc>
</documents>

<instructions>
    Analyze the documents above and extract...
</instructions>

<output_format>
    Return the result as a Markdown table.
</output_format>
```

### 4. Self-Correction / Reflexion Loop
Manually implementing the "Agentic" loop within a single prompt for complex reasoning.

```
Question: Calculate the total trajectory of the projectile...

Instruction:
1. First, draft a preliminary solution.
2. Then, critique your own solution, checking for physics errors or calculation mistakes.
3. Finally, provide the corrected, final answer.
```

---

## Essential Techniques

### 1. Agentic Chain-of-Thought
Gemini 3 Pro can generate its own chain of thought. You can structure this for agents.

```
Role: You are a Senior DevOps Engineer.

Task: Design a CI/CD pipeline for a microservices architecture.

Process:
1. PLANNING: List all necessary stages and security checks.
2. CRITIQUE: Review the plan for bottlenecks or security gaps.
3. REFINEMENT: Adjust the plan based on the critique.
4. EXECUTION: Generate the GitHub Actions YAML files.

Execute this process now.
```

### 2. Structured Output & Function Calling
Gemini 3 Pro has native support for strict JSON schemas, making it ideal for tool use.

```python
# Function Definition for Tool Use
tools = [
    {
        "name": "search_database",
        "description": "Searches the product database",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {"type": "string"},
                "limit": {"type": "integer"}
            },
            "required": ["query"]
        }
    }
]

# Prompt
"""
User: Find the top 5 distinct red t-shirts under $20.
"""
# Model will reliably call search_database(query="red t-shirt price<20", limit=5)
```

### 3. Long-Context Retrieval (Needle in a Haystack)
Utilize the 1M+ token window effectively.

```
Context: [Entire Codebase or 500-page Manual]

Query: "Identify all inconsistencies between the authentication implementation in 'auth.py' and the security requirements listed in Chapter 4 of the manual."
```

---

## Practical Implementation

### 1. API Integration (Gemini 3 Pro)

```python
import os
import google.generativeai as genai
from google.generativeai.types import HarmCategory, HarmBlockThreshold

class Gemini3Agent:
    def __init__(self, api_key):
        genai.configure(api_key=api_key)

        # Configuration for Gemini 3 Pro
        self.generation_config = {
            "temperature": 0.1,
            "top_p": 0.95,
            "top_k": 40,
            "max_output_tokens": 64000,
            "response_mime_type": "application/json" # For structured output
        }

        self.model = genai.GenerativeModel(
            model_name="gemini-3-pro", # Update to exact model ID upon release
            generation_config=self.generation_config
        )

    def generate_plan(self, goal):
        prompt = f"""
        GOAL: {goal}

        Create a detailed execution plan.
        """
        response = self.model.generate_content(prompt)
        return response.text

    def execute_code_task(self, plan):
        # Gemini 3 Pro can generate robust code
        pass
```

### 2. Monitoring & Observability
With agentic workflows, monitoring the *process* is as important as the output.

```python
def monitor_agent_thought(response):
    """
    Extracts and logs the reasoning trace (if available in metadata or output)
    """
    if hasattr(response, 'candidates'):
        for candidate in response.candidates:
             # Log safety ratings and finish reasons
             print(f"Finish Reason: {candidate.finish_reason}")
             print(f"Safety Ratings: {candidate.safety_ratings}")
```

---

## Performance Optimisation

### 1. Context Caching
For repeated queries against large documents (e.g., a codebase or manual), use Context Caching to save costs and reduce latency.

```python
# Concept: Cache the large context once
cached_content = genai.caching.CachedContent.create(
    model='gemini-3-pro',
    contents=[large_document],
    ttl=3600 # Cache for 1 hour
)

# Use cached content for subsequent requests
response = model.generate_content(
    [prompt],
    tool_config={'function_calling_config': 'auto'},
    cached_content=cached_content
)
```

### 2. Latency vs. Reasoning
Gemini 3 Pro's "Deep Think" or complex reasoning takes longer.
- **Low Latency**: Use standard prompts, temperature 0.0, disabled Deep Think.
- **High Quality**: Enable Deep Think, allow longer generation times for reasoning traces.

---

## Conclusion

Gemini 3 Pro marks the transition from "Chatbot" to "Agent". By mastering its **Agentic Reasoning**, **Deep Think** capabilities, and **1M+ Context Window**, you can build systems that don't just answer questions but actively solve problems and execute work.

### Checklist for Success
1. **Goal-Oriented**: Prompt for outcomes, not just steps.
2. **Context-Heavy**: Don't be afraid to dump full docs/code (up to 1M tokens).
3. **Structured**: Enforce JSON for reliable system integration.
4. **Iterative**: Allow the model to plan -> critique -> execute.

