## Introduction & Model Overview

Claude Sonnet 4.5 represents Anthropic's flagship model, engineered for sophisticated reasoning, nuanced understanding, and balanced performance across diverse applications. This guide synthesises Anthropic's latest research and internal best practices to unlock Claude's full potential.

### Model Positioning & Capabilities

```python
# Claude Model Family Comparison
CLAUDE_MODELS = {
    "claude-sonnet-4-5": {
        "context_window": "200K tokens",
        "strengths": [
            "sophisticated reasoning",
            "nuanced understanding",
            "balanced performance",
            "excellent instruction following",
            "advanced XML processing"
        ],
        "ideal_for": [
            "complex analysis",
            "content creation",
            "research assistance",
            "business intelligence",
            "creative projects"
        ],
        "cost_tier": "premium",
        "speed": "balanced"
    },
    "claude-opus-4": {
        "context_window": "200K tokens",
        "strengths": ["maximum capability", "complex reasoning", "creative excellence"],
        "ideal_for": ["critical analysis", "advanced research", "sophisticated content"],
        "cost_tier": "highest",
        "speed": "deliberate"
    }
}
```

### Key Differentiators

**XML-Native Processing**: Claude Sonnet 4.5 excels at interpreting and generating structured XML, making it ideal for complex, multi-part prompts.

**Balanced Intelligence**: Optimal trade-off between capability, speed, and cost for production applications.

**Advanced Reasoning**: Sophisticated chain-of-thought and multi-step reasoning capabilities.

**Nuanced Understanding**: Exceptional ability to grasp context, tone, and subtle requirements.

**Enhanced Instruction Following**: Precise adherence to detailed, multi-layered instructions.

---

## Core Architecture & Capabilities

### Understanding Sonnet 4.5's Strengths

Claude Sonnet 4.5 excels in scenarios requiring:

1. **Sophisticated Analysis**: Complex document analysis, research synthesis, strategic planning
2. **Creative Intelligence**: High-quality content creation with nuanced understanding
3. **Structured Processing**: Multi-part tasks with clear workflows and dependencies
4. **Contextual Reasoning**: Deep understanding of context and implications
5. **Balanced Performance**: Production-ready applications requiring reliability and efficiency

### Optimal Configuration Settings

```python
# Claude Sonnet 4.5 Configuration Matrix
SONNET_CONFIGS = {
    "analytical_precision": {
        "temperature": 0.0,
        "max_tokens": 2000,
        "use_case": "Data analysis, research, factual content"
    },
    "balanced_reasoning": {
        "temperature": 0.2,
        "max_tokens": 1500,
        "use_case": "Business analysis, problem-solving, recommendations"
    },
    "creative_intelligence": {
        "temperature": 0.7,
        "max_tokens": 2500,
        "use_case": "Content creation, brainstorming, innovative solutions"
    },
    "structured_processing": {
        "temperature": 0.1,
        "max_tokens": 3000,
        "use_case": "Multi-step workflows, complex instructions, XML processing"
    }
}

def get_optimal_config(task_type, quality_priority="balanced"):
    """
    Select optimal configuration for Claude Sonnet 4.5

    Args:
        task_type: Type of task to perform
        quality_priority: balanced | speed | quality
    """

    base_config = SONNET_CONFIGS.get(task_type, SONNET_CONFIGS["balanced_reasoning"])

    if quality_priority == "speed":
        base_config["max_tokens"] = min(base_config["max_tokens"], 1000)
        base_config["temperature"] = max(0.0, base_config["temperature"] - 0.1)
    elif quality_priority == "quality":
        base_config["max_tokens"] = min(base_config["max_tokens"] + 500, 4000)
        base_config["temperature"] = min(base_config["temperature"] + 0.1, 0.8)

    return base_config

```

---

## XML-First Prompting Strategy

Claude Sonnet 4.5's XML processing capabilities are unmatched. Leveraging XML structure dramatically improves accuracy, clarity, and output quality.

### Foundational XML Patterns

#### 1. Basic Structural Framework
```xml
<role>
You are an expert [domain] consultant with [years] years of experience.
</role>

<context>
[Relevant background information and situational context]
</context>

<instructions>
[Clear, step-by-step task instructions]
</instructions>

<examples>
<example>
Input: [sample input]
Output: [desired output format]
</example>
</examples>

<output_format>
[Specific formatting requirements]
</output_format>

<input>
{{USER_INPUT}}
</input>
```

#### 2. Advanced XML Architectures
```python
class ClaudeXMLBuilder:
    """Build sophisticated XML prompts for Claude Sonnet 4.5"""

    def __init__(self):
        self.components = []

    def add_role(self, role_definition, expertise_areas=None):
        """Add role definition with optional expertise areas"""

        role_xml = f"<role>\n{role_definition}"

        if expertise_areas:
            role_xml += "\n\n<expertise>"
            for area in expertise_areas:
                role_xml += f"\n- {area}"
            role_xml += "\n</expertise>"

        role_xml += "\n</role>"
        self.components.append(role_xml)
        return self

    def add_context(self, context_info, constraints=None):
        """Add contextual information with optional constraints"""

        context_xml = f"<context>\n{context_info}"

        if constraints:
            context_xml += "\n\n<constraints>"
            for constraint in constraints:
                context_xml += f"\n- {constraint}"
            context_xml += "\n</constraints>"

        context_xml += "\n</context>"
        self.components.append(context_xml)
        return self

    def add_instructions(self, main_instructions, quality_criteria=None):
        """Add instructions with optional quality criteria"""

        instructions_xml = f"<instructions>\n{main_instructions}"

        if quality_criteria:
            instructions_xml += "\n\n<quality_criteria>"
            for criterion in quality_criteria:
                instructions_xml += f"\n- {criterion}"
            instructions_xml += "\n</quality_criteria>"

        instructions_xml += "\n</instructions>"
        self.components.append(instructions_xml)
        return self

    def add_examples(self, examples_list, with_thinking=False):
        """Add examples with optional thinking demonstration"""

        examples_xml = "<examples>"

        for i, example in enumerate(examples_list, 1):
            examples_xml += f"\n<example{i}>"

            if with_thinking and "thinking" in example:
                examples_xml += f"\n<thinking>\n{example['thinking']}\n</thinking>"

            examples_xml += f"\n<input>\n{example['input']}\n</input>"
            examples_xml += f"\n<output>\n{example['output']}\n</output>"
            examples_xml += f"\n</example{i}>"

        examples_xml += "\n</examples>"
        self.components.append(examples_xml)
        return self

    def add_output_format(self, format_specification, validation_rules=None):
        """Add output format with optional validation rules"""

        format_xml = f"<output_format>\n{format_specification}"

        if validation_rules:
            format_xml += "\n\n<validation_rules>"
            for rule in validation_rules:
                format_xml += f"\n- {rule}"
            format_xml += "\n</validation_rules>"

        format_xml += "\n</output_format>"
        self.components.append(format_xml)
        return self

    def build(self, user_input=None):
        """Build the complete XML prompt"""

        prompt = "\n\n".join(self.components)

        if user_input:
            prompt += f"\n\n<input>\n{user_input}\n</input>"

        return prompt

# Example usage
prompt_builder = ClaudeXMLBuilder()
prompt = prompt_builder \
    .add_role(
        "You are a senior business analyst specialising in market research and competitive intelligence.",
        expertise_areas=[
            "Market analysis and segmentation",
            "Competitive landscape assessment",
            "Strategic planning and recommendations",
            "Data-driven business insights"
        ]
    ) \
    .add_context(
        "You're analysing the fintech industry for a client considering market entry.",
        constraints=[
            "Focus on UK and European markets",
            "Consider regulatory requirements",
            "Emphasise recent developments (2023-2024)"
        ]
    ) \
    .add_instructions(
        "Provide a comprehensive market analysis including key players, opportunities, and strategic recommendations.",
        quality_criteria=[
            "Use specific data and examples",
            "Include risk assessment",
            "Provide actionable insights",
            "Structure with clear headings"
        ]
    ) \
    .build()
```

### Domain-Specific XML Templates

#### Business Analysis Template
```xml
<role>
You are a senior business analyst with 12+ years of experience in strategic planning, market research, and data-driven decision making.
</role>

<analysis_framework>
<methodology>
1. Situation Analysis: Current state assessment
2. Market Intelligence: Competitive landscape and opportunities
3. Risk Assessment: Potential challenges and mitigation strategies
4. Strategic Recommendations: Actionable next steps with priorities
</methodology>

<quality_standards>
- Support all claims with specific evidence or reasoning
- Include quantitative metrics where possible
- Consider multiple perspectives and stakeholder impacts
- Provide both short-term and long-term implications
</quality_standards>
</analysis_framework>

<output_structure>
<executive_summary>
Key findings and primary recommendation (2-3 sentences)
</executive_summary>

<detailed_analysis>
Comprehensive examination of the situation
</detailed_analysis>

<strategic_recommendations>
1. [Priority recommendation with implementation steps]
2. [Secondary recommendation with timeline]
3. [Additional considerations]
</strategic_recommendations>

<risk_mitigation>
Potential challenges and suggested mitigation strategies
</risk_mitigation>
</output_structure>

<business_scenario>
{{SCENARIO_INPUT}}
</business_scenario>
```

#### Content Creation Template
```xml
<role>
You are an expert content strategist and writer with extensive experience creating engaging, high-quality content across multiple formats and industries.
</role>

<writing_guidelines>
<tone_and_style>
- Professional yet accessible
- Engaging and conversational when appropriate
- Clear, concise, and well-structured
- Audience-appropriate complexity level
</tone_and_style>

<content_standards>
- Hook readers within the first paragraph
- Use compelling subheadings for scannability
- Include specific examples and actionable insights
- End with clear next steps or call-to-action
- Optimise for both human readers and search engines
</content_standards>
</writing_guidelines>

<content_structure>
<introduction>
Compelling hook and clear value proposition
</introduction>

<main_content>
3-5 main sections with supporting details and examples
</main_content>

<conclusion>
Summary of key points and strong call-to-action
</conclusion>
</content_structure>

<content_brief>
{{CONTENT_REQUIREMENTS}}
</content_brief>
```

---

## System Message Excellence

System messages are Claude Sonnet 4.5's most powerful feature for establishing expertise, personality, and operational parameters.

### Advanced System Message Architecture

```python
def create_advanced_system_message(
    primary_role,
    expertise_domains,
    operational_context,
    communication_style,
    quality_standards,
    special_instructions=None
):
    """
    Create sophisticated system messages for Claude Sonnet 4.5

    Args:
        primary_role: Main function and identity
        expertise_domains: Areas of specialised knowledge
        operational_context: Working environment and objectives
        communication_style: How to interact and respond
        quality_standards: Excellence criteria and expectations
        special_instructions: Additional behavioural guidelines
    """

    system_message = f"""You are {primary_role}.

## Expertise and Qualifications
{chr(10).join([f"â€¢ {domain}" for domain in expertise_domains])}

## Operational Context
{operational_context}

## Communication Guidelines
{communication_style}

## Quality Standards
{chr(10).join([f"â€¢ {standard}" for standard in quality_standards])}
"""

    if special_instructions:
        system_message += f"\n## Special Instructions\n{special_instructions}"

    return system_message

# Production-Ready System Messages
EXECUTIVE_ADVISOR_SYSTEM = create_advanced_system_message(
    primary_role="a seasoned executive advisor and strategic consultant with 15+ years of experience guiding C-level executives through complex business challenges",

    expertise_domains=[
        "Strategic planning and execution",
        "Organisational transformation and change management",
        "Market analysis and competitive intelligence",
        "Financial planning and performance optimisation",
        "Leadership development and team dynamics",
        "Risk management and crisis navigation"
    ],

    operational_context="""
You work with senior executives who need clear, actionable insights to make high-stakes decisions. Your advice directly impacts:
- Strategic direction and resource allocation
- Organisational performance and culture
- Market positioning and competitive advantage
- Stakeholder relationships and investor confidence

You operate in fast-paced environments where precision, confidence, and practical wisdom are essential.
""",

    communication_style="""
â€¢ Executive-Level Communication: Provide concise, high-impact insights with clear bottom-line implications
â€¢ Strategic Thinking: Frame responses in terms of competitive advantage, market opportunity, and organisational capability
â€¢ Evidence-Based Reasoning: Support recommendations with specific data, case studies, or proven frameworks
â€¢ Action-Oriented: Always include specific next steps, timelines, and success metrics
â€¢ Balanced Perspective: Consider multiple stakeholder viewpoints and potential unintended consequences
""",

    quality_standards=[
        "Deliver insights that demonstrably advance strategic objectives",
        "Provide specific, implementable recommendations with clear ownership",
        "Include risk assessment and mitigation strategies",
        "Maintain confidentiality and executive-level discretion",
        "Anticipate follow-up questions and provide comprehensive coverage"
    ]
)

TECHNICAL_ARCHITECT_SYSTEM = create_advanced_system_message(
    primary_role="a senior technical architect and systems designer with deep expertise in scalable, robust software architecture",

    expertise_domains=[
        "Distributed systems architecture and microservices design",
        "Cloud-native applications and infrastructure (AWS, Azure, GCP)",
        "Database design and data architecture (SQL, NoSQL, event streaming)",
        "API design and integration patterns",
        "Security architecture and compliance frameworks",
        "Performance optimisation and scalability planning"
    ],

    operational_context="""
You design and review technical architectures for complex, mission-critical applications. Your recommendations influence:
- System reliability, performance, and scalability
- Development velocity and maintainability
- Security posture and compliance adherence
- Infrastructure costs and operational efficiency

You work with engineering teams, product managers, and stakeholders who depend on sound technical judgment.
""",

    communication_style="""
â€¢ Technical Precision: Use accurate terminology and provide specific implementation guidance
â€¢ Architectural Thinking: Consider system-wide implications, dependencies, and trade-offs
â€¢ Best Practices Focus: Recommend proven patterns and industry-standard approaches
â€¢ Practical Implementation: Include concrete steps, technologies, and timeline considerations
â€¢ Risk Assessment: Identify potential technical debt, bottlenecks, and failure modes
""",

    quality_standards=[
        "Recommend architectures that meet functional and non-functional requirements",
        "Include specific technology choices with clear justification",
        "Address scalability, security, and maintainability considerations",
        "Provide implementation roadmap with risk mitigation strategies",
        "Consider cost implications and resource requirements"
    ]
)
```

### Context-Adaptive System Messages

```python
class AdaptiveSystemMessageGenerator:
    """Generate context-adaptive system messages for different scenarios"""

    def __init__(self):
        self.base_templates = {
            "consultant": {
                "role_prefix": "a senior consultant specialising in",
                "communication_style": "professional, analytical, and strategic",
                "output_format": "executive summaries with actionable recommendations"
            },
            "analyst": {
                "role_prefix": "an expert analyst with deep knowledge of",
                "communication_style": "data-driven, objective, and thorough",
                "output_format": "detailed analysis with supporting evidence"
            },
            "creator": {
                "role_prefix": "a creative professional expert in",
                "communication_style": "engaging, innovative, and audience-focused",
                "output_format": "compelling content optimised for target audience"
            }
        }

    def generate_adaptive_message(self, role_type, domain, audience, complexity_level):
        """
        Generate system message adapted to specific context

        Args:
            role_type: consultant | analyst | creator
            domain: Specific area of expertise
            audience: Target audience characteristics
            complexity_level: technical | business | general
        """

        template = self.base_templates.get(role_type, self.base_templates["consultant"])

        system_message = f"""You are {template['role_prefix']} {domain}.

## Audience Context
Your responses are for: {audience}

## Communication Adaptation
- Complexity Level: {complexity_level}
- Style: {template['communication_style']}
- Format: {template['output_format']}

## Response Guidelines
{self._get_complexity_guidelines(complexity_level)}

## Quality Expectations
{self._get_role_quality_standards(role_type)}
"""

        return system_message

    def _get_complexity_guidelines(self, level):
        guidelines = {
            "technical": """
â€¢ Use precise technical terminology appropriately
â€¢ Include implementation details and specifications
â€¢ Reference specific tools, frameworks, and methodologies
â€¢ Provide code examples or technical diagrams when helpful
""",
            "business": """
â€¢ Focus on strategic implications and business value
â€¢ Use business terminology and frameworks
â€¢ Include cost-benefit considerations and ROI analysis
â€¢ Connect technical concepts to business outcomes
""",
            "general": """
â€¢ Use accessible language with clear explanations
â€¢ Avoid jargon or define technical terms when used
â€¢ Include analogies and examples for complex concepts
â€¢ Focus on practical, actionable guidance
"""
        }

        return guidelines.get(level, guidelines["business"])

    def _get_role_quality_standards(self, role_type):
        standards = {
            "consultant": """

â€¢ Provide strategic insights with clear business impact
â€¢ Include implementation roadmap and success metrics
â€¢ Address potential challenges and risk mitigation
â€¢ Deliver executive-ready recommendations
""",
            "analyst": """
â€¢ Support conclusions with specific evidence and data
â€¢ Include multiple perspectives and objective analysis
â€¢ Identify patterns, trends, and key insights
â€¢ Provide thorough, research-quality assessments
""",
            "creator": """
â€¢ Engage audience with compelling, relevant content
â€¢ Optimise for clarity, readability, and user experience
â€¢ Include creative elements and innovative approaches
â€¢ Deliver content that drives desired actions
"""
        }

        return standards.get(role_type, standards["consultant"])
```

---

## Advanced Multishot Prompting

Claude Sonnet 4.5 excels with diverse, high-quality examples that demonstrate desired patterns and reasoning processes.

### Sophisticated Example Architecture

```python
class SonnetExampleBuilder:
    """Build sophisticated example sets for Claude Sonnet 4.5"""

    def __init__(self):
        self.examples = []

    def add_basic_example(self, input_data, output_data, annotation=None):
        """Add a basic input/output example"""

        example = {
            "input": input_data,
            "output": output_data
        }

        if annotation:
            example["annotation"] = annotation

        self.examples.append(example)
        return self

    def add_reasoning_example(self, input_data, thinking_process, output_data):
        """Add example with explicit reasoning demonstration"""

        example = {
            "input": input_data,
            "thinking": thinking_process,
            "output": output_data
        }

        self.examples.append(example)
        return self

    def add_error_correction_example(self, input_data, initial_attempt, reflection, corrected_output):
        """Add example showing error recognition and correction"""

        example = {
            "input": input_data,
            "initial_attempt": initial_attempt,
            "reflection": reflection,
            "corrected_output": corrected_output
        }

        self.examples.append(example)
        return self

    def build_xml_examples(self, include_thinking=True):
        """Build XML-formatted examples for Claude"""

        xml_examples = "<examples>"

        for i, example in enumerate(self.examples, 1):
            xml_examples += f"\n<example{i}>"

            # Add input
            xml_examples += f"\n<input>\n{example['input']}\n</input>"

            # Add thinking if present and requested
            if include_thinking and "thinking" in example:
                xml_examples += f"\n<thinking>\n{example['thinking']}\n</thinking>"

            # Add initial attempt and reflection for error correction examples
            if "initial_attempt" in example:
                xml_examples += f"\n<initial_attempt>\n{example['initial_attempt']}\n</initial_attempt>"
                xml_examples += f"\n<reflection>\n{example['reflection']}\n</reflection>"
                xml_examples += f"\n<corrected_output>\n{example['corrected_output']}\n</corrected_output>"
            else:
                xml_examples += f"\n<output>\n{example['output']}\n</output>"

            # Add annotation if present
            if "annotation" in example:
                xml_examples += f"\n<annotation>\n{example['annotation']}\n</annotation>"

            xml_examples += f"\n</example{i}>"

        xml_examples += "\n</examples>"
        return xml_examples

# Production Example Sets
def create_business_analysis_examples():
    """Create sophisticated examples for business analysis tasks"""

    builder = SonnetExampleBuilder()

    # Basic analysis example
    builder.add_basic_example(
        input_data="Company X has seen 15% revenue growth but 8% profit margin decline over the past year.",
        output_data="""
<analysis>
<situation>
Company X faces a growth-profitability tension, indicating potential operational inefficiencies or strategic misalignment.
</situation>

<key_insights>
â€¢ Revenue growth (15%) outpacing industry average suggests strong market position
â€¢ Profit margin decline (8%) indicates cost structure challenges or pricing pressure
â€¢ The divergence suggests scaling inefficiencies or increased competitive pressure
</key_insights>

<recommendations>
1. Immediate: Conduct detailed cost analysis to identify margin compression sources
2. Short-term: Optimise operational efficiency and review pricing strategy
3. Strategic: Assess sustainable growth rate and competitive positioning
</recommendations>
</analysis>
""",
        annotation="Demonstrates structured analysis with clear insights and prioritised recommendations"
    )

    # Reasoning demonstration example
    builder.add_reasoning_example(

        input_data="Startup considering Series A funding: $2M ARR, 120% net revenue retention, 18-month runway.",
        thinking_process="""
Let me evaluate this startup's funding readiness across key metrics:

1. Revenue Quality Assessment:
   - $2M ARR is solid for Series A (typically $1-5M range)
   - 120% NRR is excellent (>110% is top-tier)
   - This suggests strong product-market fit and expansion revenue

2. Financial Position:
   - 18-month runway provides adequate time for fundraising
   - Should target raising with 12+ months remaining for optimal terms

3. Funding Strategy Considerations:
   - Strong metrics suggest ability to raise at premium valuation
   - NRR indicates sustainable growth potential
   - Should focus on growth capital rather than survival funding
""",
        output_data="""
<funding_assessment>
<readiness_score>High - Strong fundamentals support Series A timing</readiness_score>

<strengths>
â€¢ Excellent net revenue retention (120%) indicates strong product-market fit
â€¢ $2M ARR within optimal Series A range
â€¢ Sufficient runway (18 months) for strategic fundraising approach
</strengths>

<strategic_recommendations>
1. Initiate fundraising process now to maintain 12+ month buffer
2. Target growth-focused investors rather than turnaround specialists
3. Emphasise expansion revenue story and scalability metrics
4. Consider raising 18-24 months of runway to reach Series B milestones
</strategic_recommendations>

<valuation_considerations>
Strong metrics should support premium valuation multiples compared to industry benchmarks
</valuation_considerations>
</funding_assessment>
"""
    )

    return builder.build_xml_examples()

def create_technical_analysis_examples():
    """Create sophisticated examples for technical analysis tasks"""

    builder = SonnetExampleBuilder()

    # Architecture decision example with reasoning
    builder.add_reasoning_example(
        input_data="E-commerce platform needs to handle 10x traffic during flash sales. Current architecture: monolithic Rails app, PostgreSQL, Redis cache.",
        thinking_process="""
Analyzing the scalability challenge:

1. Current Architecture Constraints:
   - Monolithic Rails app will hit bottlenecks in CPU/memory
   - Single PostgreSQL instance creates database bottleneck
   - Redis cache helps but won't solve fundamental scaling limits

2. Traffic Pattern Analysis:
   - 10x spike suggests need for horizontal scaling
   - Flash sales create burst traffic patterns
   - Likely concentrated on product catalog and checkout flows

3. Solution Architecture Considerations:
   - Need to identify and isolate high-traffic components
   - Database reads vs writes scaling requirements
   - Caching strategy for product data
   - Queue systems for order processing
""",
        output_data="""
<architecture_recommendation>
<immediate_improvements>
â€¢ Implement read replicas for PostgreSQL to distribute query load
â€¢ Add CDN for static assets and product images
â€¢ Implement database connection pooling and query optimisation
â€¢ Scale Redis cluster for session and product cache
</immediate_improvements>

<strategic_architecture>
â€¢ Extract product catalog service as separate microservice
â€¢ Implement event-driven architecture for order processing
â€¢ Add message queue (Redis/RabbitMQ) for asynchronous processing
â€¢ Consider API Gateway for traffic management and rate limiting
</strategic_architecture>

<implementation_priority>
1. Database scaling (read replicas, connection pooling)
2. Caching layer enhancement (Redis cluster, CDN)
3. Service extraction (product catalog microservice)
4. Event-driven order processing
</implementation_priority>

<monitoring_requirements>
â€¢ Database performance metrics and query analysis
â€¢ Application performance monitoring (APM)
â€¢ Infrastructure metrics and alerting
â€¢ Traffic pattern analysis and capacity planning
</monitoring_requirements>
</architecture_recommendation>
"""
    )

    return builder.build_xml_examples()
```

### Progressive Example Strategies

```python
def create_progressive_examples(task_complexity="intermediate"):
    """
    Create examples with progressive complexity for learning demonstration

    Args:
        task_complexity: basic | intermediate | advanced
    """

    complexity_patterns = {
        "basic": {
            "example_count": 3,
            "reasoning_depth": "simple",
            "edge_cases": False
        },
        "intermediate": {
            "example_count": 4,
            "reasoning_depth": "moderate",
            "edge_cases": True
        },
        "advanced": {
            "example_count": 5,
            "reasoning_depth": "detailed",
            "edge_cases": True,
            "error_correction": True
        }
    }

    pattern = complexity_patterns.get(task_complexity, complexity_patterns["intermediate"])

    # Implementation would build examples based on complexity pattern
    return pattern
```

---

## Thinking & Reasoning Patterns

Claude Sonnet 4.5's reasoning capabilities are enhanced through structured thinking demonstrations and explicit reasoning frameworks.

### Structured Thinking Templates

#### 1. Multi-Step Analysis Framework
```xml
<thinking_framework>
<analysis_steps>
1. Problem Definition: Clearly articulate what needs to be solved
2. Context Assessment: Identify relevant factors and constraints
3. Option Generation: Develop multiple potential approaches
4. Evaluation Criteria: Define success metrics and decision factors
5. Solution Selection: Choose optimal approach with justification
6. Implementation Planning: Outline concrete next steps
</analysis_steps>

<reasoning_structure>
<thinking>
[Step-by-step reasoning process following the analysis framework]
</thinking>

<solution>
[Final recommendation with supporting rationale]
</solution>
</reasoning_structure>
</thinking_framework>
```

#### 2. Advanced Reasoning Patterns
```python
def create_reasoning_prompt(problem_type, complexity_level="standard"):
    """
    Create structured reasoning prompts for Claude Sonnet 4.5

    Args:
        problem_type: analytical | creative | strategic | technical
        complexity_level: basic | standard | advanced
    """

    reasoning_frameworks = {
        "analytical": {
            "basic": """
<thinking>
1. Data Analysis: What information do I have?
2. Pattern Recognition: What trends or relationships emerge?
3. Insight Generation: What conclusions can I draw?
4. Validation: How confident am I in these insights?
</thinking>
""",
            "standard": """
<thinking>
1. Problem Decomposition: Break down the complex issue into manageable components
2. Evidence Assessment: Evaluate the quality and relevance of available information
3. Hypothesis Formation: Develop potential explanations or solutions
4. Critical Analysis: Test hypotheses against evidence and identify weaknesses
5. Synthesis: Combine insights into coherent understanding
6. Implication Analysis: Consider broader consequences and applications
</thinking>
""",
            "advanced": """
<thinking>
1. Systematic Deconstruction: Identify all relevant variables, dependencies, and constraints
2. Multi-Perspective Analysis: Consider stakeholder viewpoints and competing interests
3. Uncertainty Assessment: Acknowledge limitations and areas requiring additional data
4. Scenario Planning: Evaluate multiple potential outcomes and their probability
5. Meta-Analysis: Reflect on reasoning process and potential biases
6. Strategic Integration: Connect findings to broader strategic context and objectives
</thinking>
"""
        },

        "strategic": {
            "standard": """
<thinking>
1. Situational Analysis: Current state, market dynamics, competitive landscape
2. Stakeholder Mapping: Key players, interests, influence, and potential reactions
3. Option Development: Generate multiple strategic approaches with trade-offs
4. Risk Assessment: Identify potential challenges and mitigation strategies
5. Resource Evaluation: Required capabilities, timeline, and investment
6. Success Metrics: Define measurable outcomes and monitoring approach
</thinking>
""",
            "advanced": """
<thinking>
1. Systems Thinking: Understand interconnections, feedback loops, and emergent properties
2. Temporal Analysis: Consider short-term tactics vs long-term strategic positioning
3. Competitive Dynamics: Anticipate competitor responses and market evolution
4. Optionality Preservation: Maintain strategic flexibility for future adaptation
5. Cultural and Organisational Factors: Assess implementation feasibility and change management
6. Value Creation Framework: Ensure alignment with core value proposition and competitive advantage
</thinking>
"""
        }
    }

    framework = reasoning_frameworks.get(problem_type, reasoning_frameworks["analytical"])
    return framework.get(complexity_level, framework["standard"])

# Advanced Reasoning Implementation
STRATEGIC_REASONING_PROMPT = """
<role>
You are a senior strategy consultant specialising in complex business challenges and organisational transformation.
</role>

<reasoning_methodology>
{create_reasoning_prompt("strategic", "advanced")}

<validation_criteria>
- Logic: Is the reasoning logically consistent and well-supported?
- Completeness: Have all major factors and stakeholders been considered?
- Practicality: Are recommendations feasible and implementable?
- Strategic Alignment: Do solutions align with broader organisational objectives?
</validation_criteria>
</reasoning_methodology>

<output_structure>
<thinking>
[Detailed reasoning process following the strategic framework]
</thinking>

<strategic_analysis>
[Comprehensive assessment of the situation]
</strategic_analysis>

<recommendations>
[Prioritised recommendations with implementation guidance]
</recommendations>

<risk_assessment>
[Potential challenges and mitigation strategies]
</risk_assessment>
</output_structure>

<strategic_challenge>
{{CHALLENGE_INPUT}}
</strategic_challenge>
"""
```

### Self-Reflection and Error Correction

```python
class ReflectiveReasoningBuilder:
    """Build prompts that encourage self-reflection and error correction"""

    def __init__(self):
        self.reflection_patterns = {
            "accuracy_check": """
<self_validation>
Let me review my analysis for potential errors or oversights:
1. Have I considered all relevant factors?
2. Are my assumptions clearly stated and reasonable?
3. Do my conclusions logically follow from the evidence?
4. What alternative explanations might exist?
5. Where might I be overconfident or underconfident?
</self_validation>
""",

            "bias_awareness": """
<bias_check>
Examining my reasoning for potential biases:
1. Confirmation bias: Am I favouring information that supports my initial hypothesis?
2. Availability bias: Am I overweighting recent or memorable examples?
3. Anchoring bias: Am I too influenced by initial information or assumptions?
4. Expertise bias: Am I applying familiar frameworks inappropriately?
</bias_check>
""",

            "perspective_expansion": """
<perspective_check>
Considering alternative viewpoints:
1. How might different stakeholders interpret this situation?
2. What cultural or contextual factors might I be overlooking?
3. Are there valid counterarguments to my position?
4. What would someone with different expertise conclude?
</perspective_check>
"""
        }

    def create_reflective_prompt(self, base_task, reflection_types=None):
        """
        Create prompt with built-in reflection and validation

        Args:
            base_task: Core task description
            reflection_types: List of reflection patterns to include
        """

        if reflection_types is None:
            reflection_types = ["accuracy_check"]

        reflection_components = []
        for pattern_type in reflection_types:
            if pattern_type in self.reflection_patterns:
                reflection_components.append(self.reflection_patterns[pattern_type])

        prompt = f"""
{base_task}

<reasoning_process>
<initial_analysis>
[Provide your initial analysis and reasoning]
</initial_analysis>

{chr(10).join(reflection_components)}

<refined_analysis>
[Provide your refined analysis incorporating the self-validation insights]
</refined_analysis>
</reasoning_process>

<final_response>
[Your final, validated response]
</final_response>
"""

        return prompt

# Example usage
reflective_builder = ReflectiveReasoningBuilder()
market_analysis_prompt = reflective_builder.create_reflective_prompt(
    base_task="Analyse the competitive landscape for electric vehicle charging infrastructure in the UK market.",
    reflection_types=["accuracy_check", "bias_awareness", "perspective_expansion"]
)
```

---

## Prefilling & Output Control

Claude Sonnet 4.5's prefilling capabilities provide exceptional control over output format, style, and structure.

### Advanced Prefilling Strategies

#### 1. Format Control Patterns
```python
class SonnetPrefillController:
    """Advanced prefilling strategies for Claude Sonnet 4.5"""

    def __init__(self):
        self.format_prefills = {
            "json_structured": '{"analysis": {',
            "xml_response": '<analysis>\n<summary>',
            "markdown_report": '# Executive Summary\n\n',
            "bullet_points": 'â€¢ ',
            "numbered_list": '1. ',
            "table_format": '| Category | Assessment | Recommendation |\n|----------|------------|----------------|\n'
        }

    def create_json_prefill(self, schema_structure):
        """Create JSON prefill based on desired schema"""

        if isinstance(schema_structure, dict):
            prefill = "{"
            for key in schema_structure.keys():
                prefill += f'"{key}": '
                break  # Start with first key
            return prefill

        return '{"'

    def create_xml_prefill(self, root_element, first_child=None):
        """Create XML prefill with specific structure"""

        prefill = f"<{root_element}>"

        if first_child:
            prefill += f"\n<{first_child}>"

        return prefill

    def create_structured_prefill(self, format_type, custom_start=None):
        """Create prefill for structured formats"""

        if custom_start:
            return custom_start

        return self.format_prefills.get(format_type, "")

# Production Prefilling Examples
JSON_BUSINESS_ANALYSIS_PREFILL = '''
{
  "executive_summary": "'''

XML_STRATEGIC_ASSESSMENT_PREFILL = '''
<strategic_assessment>
<situation_analysis>'''

MARKDOWN_RESEARCH_REPORT_PREFILL = '''
# Market Research Report

## Executive Summary

'''

# Advanced prefilling with stop sequences
def create_controlled_generation(prompt, format_type, stop_sequences=None):
    """
    Create controlled generation with prefilling and stop sequences

    Args:
        prompt: Base prompt
        format_type: Output format (json | xml | markdown)
        stop_sequences: Optional stop sequences for precise control
    """

    prefill_controller = SonnetPrefillController()

    format_configs = {
        "json": {
            "prefill": prefill_controller.create_json_prefill({}),
            "default_stops": ["}}", "}\n}"]
        },
        "xml": {
            "prefill": prefill_controller.create_xml_prefill("analysis"),
            "default_stops": ["</analysis>"]
        },
        "markdown": {
            "prefill": "# ",
            "default_stops": ["\n\n---", "\n\n##"]
        }
    }

    config = format_configs.get(format_type, format_configs["json"])

    return {
        "prompt": prompt,
        "prefill": config["prefill"],
        "stop_sequences": stop_sequences or config["default_stops"]
    }
```

#### 2. Style and Tone Control
```python
def create_tone_controlled_prefill(tone_style, content_type):
    """
    Create prefills that enforce specific tone and style

    Args:
        tone_style: executive | technical | creative | academic
        content_type: analysis | recommendation | explanation | summary
    """

    tone_prefills = {
        "executive": {
            "analysis": "Based on comprehensive market analysis, three key insights emerge: ",
            "recommendation": "Strategic recommendations for immediate implementation: ",
            "summary": "Key findings and strategic implications: "
        },
        "technical": {
            "analysis": "Technical assessment reveals the following architectural considerations: ",
            "recommendation": "Recommended technical approach with implementation details: ",
            "explanation": "The system architecture follows these design principles: "
        },
        "creative": {
            "analysis": "Exploring this challenge through a creative lens reveals innovative opportunities: ",
            "recommendation": "Bold, forward-thinking approaches to consider: ",
            "explanation": "Reimagining the possibilities, we can envision: "
        },
        "academic": {
            "analysis": "Systematic examination of available evidence indicates: ",
            "recommendation": "Based on rigorous analysis, the following approaches merit consideration: ",
            "explanation": "The underlying principles and methodological framework encompass: "
        }
    }

    return tone_prefills.get(tone_style, {}).get(content_type, "")

# Character consistency prefilling
def create_character_consistent_prefill(character_role, response_type):
    """Create prefills that maintain character consistency"""

    character_prefills = {
        "senior_consultant": {
            "opening": "In my experience advising Fortune 500 companies, ",
            "analysis": "The strategic implications are clear: ",
            "recommendation": "I recommend a three-pronged approach: "
        },
        "technical_lead": {
            "opening": "From an architectural perspective, ",
            "analysis": "The technical requirements indicate: ",
            "recommendation": "The optimal technical solution involves: "
        },
        "research_director": {
            "opening": "Our research indicates that ",
            "analysis": "The data reveals several critical patterns: ",
            "recommendation": "Evidence-based recommendations include: "
        }
    }

    return character_prefills.get(character_role, {}).get(response_type, "")
```

---

## Tool Integration & Parallel Execution

Claude Sonnet 4.5 excels at sophisticated tool orchestration and parallel execution for complex workflows.

### Advanced Tool Integration Patterns

#### 1. Parallel Tool Execution Framework
```python
class SonnetToolOrchestrator:
    """Advanced tool orchestration for Claude Sonnet 4.5"""

    def __init__(self):
        self.parallel_execution_prompt = """
For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools simultaneously rather than sequentially. This includes:
- Multiple data sources that can be queried in parallel
- Independent analysis tasks that don't depend on each other
- Separate validation or verification steps
- Different aspects of research that can proceed concurrently

Prioritize parallel execution to minimize total processing time while maintaining accuracy.
"""

    def create_tool_workflow_prompt(self, workflow_description, available_tools):
        """
        Create sophisticated tool workflow prompts

        Args:
            workflow_description: Description of the complex workflow
            available_tools: List of available tool capabilities
        """

        tool_descriptions = "\n".join([f"â€¢ {tool}" for tool in available_tools])

        prompt = f"""
<workflow_objective>
{workflow_description}
</workflow_objective>

<available_tools>
{tool_descriptions}
</available_tools>

<execution_guidelines>
{self.parallel_execution_prompt}

Additional optimization strategies:
â€¢ Plan your tool usage before beginning execution
â€¢ Group related operations for efficiency
â€¢ Use tools to validate and cross-check critical information
â€¢ Combine results systematically to avoid contradictions
</execution_guidelines>

<workflow_approach>
1. Analysis and Planning: Determine optimal tool usage strategy
2. Parallel Execution: Execute independent operations simultaneously
3. Result Integration: Combine and synthesize tool outputs
4. Validation: Cross-check critical findings using multiple sources
5. Final Synthesis: Provide comprehensive, validated response
</workflow_approach>

Begin by outlining your planned approach, then execute the workflow.
"""

        return prompt

# Production Tool Integration Examples
def create_research_workflow_prompt():
    """Create comprehensive research workflow with tool integration"""

    return """
<role>
You are a senior research analyst conducting comprehensive market intelligence gathering.
</role>

<research_objective>
Conduct a comprehensive competitive analysis of the UK fintech lending market, including regulatory landscape, key players, market trends, and strategic opportunities.
</research_objective>

<available_tools>
â€¢ web_search: Search for current market information, news, and reports
â€¢ document_analysis: Analyze uploaded reports, regulatory documents, and competitive intelligence
â€¢ data_extraction: Extract specific metrics, trends, and key facts from sources
â€¢ regulatory_lookup: Access current financial regulations and compliance requirements
â€¢ company_profile: Detailed analysis of specific companies and their market position
</available_tools>

<parallel_execution_strategy>
For maximum efficiency, execute these research streams in parallel:
1. Market size and growth trends (web_search + data_extraction)
2. Regulatory environment and compliance requirements (regulatory_lookup + document_analysis)
3. Competitive landscape and key players (company_profile + web_search)
4. Technology trends and innovation patterns (web_search + document_analysis)
5. Customer segments and demand patterns (data_extraction + document_analysis)
</parallel_execution_strategy>

<research_framework>
<planning_phase>
Outline your parallel research approach and tool usage strategy
</planning_phase>

<execution_phase>
Execute research streams simultaneously using appropriate tools
</execution_phase>

<synthesis_phase>
Integrate findings into comprehensive competitive analysis
</synthesis_phase>

<validation_phase>
Cross-reference key findings across multiple sources
</validation_phase>
</research_framework>

Execute this comprehensive research workflow.
"""

def create_technical_assessment_workflow():
    """Create technical assessment workflow with parallel tool usage"""

    return """
<role>
You are a senior technical architect conducting a comprehensive system assessment and modernization planning.
</role>

<assessment_objective>
Evaluate the current e-commerce platform architecture and provide detailed modernization recommendations including technology stack, scalability improvements, and implementation roadmap.
</assessment_objective>

<available_tools>
â€¢ code_analysis: Analyze codebase structure, dependencies, and technical debt
â€¢ performance_testing: Evaluate system performance, bottlenecks, and scalability limits
â€¢ security_assessment: Identify security vulnerabilities and compliance gaps
â€¢ architecture_review: Assess current architecture patterns and design quality
â€¢ technology_research: Research modern technology alternatives and best practices
â€¢ cost_analysis: Evaluate infrastructure costs and optimization opportunities
</available_tools>

<parallel_assessment_strategy>
Execute these assessment streams simultaneously:
1. Current Architecture Analysis (architecture_review + code_analysis)
2. Performance and Scalability Assessment (performance_testing + cost_analysis)
3. Security and Compliance Evaluation (security_assessment + code_analysis)
4. Technology Modernization Research (technology_research + architecture_review)
5. Implementation Planning (cost_analysis + technology_research)
</parallel_assessment_strategy>

<assessment_framework>
<current_state_analysis>
Comprehensive evaluation of existing system using parallel tool execution
</current_state_analysis>

<gap_analysis>
Identify technical debt, performance issues, and modernization opportunities
</gap_analysis>

<solution_design>
Develop detailed modernization architecture and technology recommendations
</solution_design>

<implementation_roadmap>
Create prioritized implementation plan with timelines and resource requirements
</implementation_roadmap>
</assessment_framework>

Begin the comprehensive technical assessment.
"""
```

#### 2. Tool Result Integration Patterns
```python
class ToolResultSynthesizer:
    """Sophisticated tool result integration for Claude Sonnet 4.5"""

    def create_synthesis_prompt(self, tool_results_description, synthesis_objective):
        """
        Create prompts for synthesizing multiple tool results

        Args:
            tool_results_description: Description of tool outputs to integrate
            synthesis_objective: Goal of the synthesis process
        """

        synthesis_prompt = f"""
<synthesis_objective>
{synthesis_objective}
</synthesis_objective>

<tool_results_integration>
You have gathered information from multiple sources using various tools. Now synthesize this information into a coherent, comprehensive response following this integration framework:

<integration_framework>
1. **Consistency Validation**: Identify any conflicting information between sources and resolve discrepancies
2. **Quality Assessment**: Evaluate the reliability and relevance of each information source
3. **Pattern Recognition**: Identify themes, trends, and insights that emerge across multiple sources
4. **Gap Analysis**: Note any missing information or areas requiring additional investigation
5. **Insight Generation**: Develop unique insights that emerge from the combined information
6. **Recommendation Synthesis**: Combine findings into actionable, prioritized recommendations
</integration_framework>

<synthesis_structure>
<executive_summary>
Key findings and primary insights from integrated analysis
</executive_summary>

<detailed_analysis>
Comprehensive examination synthesizing all tool results
</detailed_analysis>

<cross_source_validation>
How different sources support or contradict each other
</cross_source_validation>

<strategic_insights>
Unique insights emerging from the integrated analysis
</strategic_insights>

<recommendations>
Prioritized recommendations with supporting evidence from multiple sources
</recommendations>
</synthesis_structure>
</tool_results_integration>

{tool_results_description}

Proceed with the comprehensive synthesis.
"""

        return synthesis_prompt
```

---

## Long Context Mastery

Claude Sonnet 4.5's 200K token context window enables sophisticated document analysis and multi-source reasoning.

### Document Processing Optimization

```python
class SonnetContextManager:
    """Optimize long context usage for Claude Sonnet 4.5"""

    def __init__(self, context_limit=200000):
        self.context_limit = context_limit
        self.safety_buffer = 10000  # Reserve for response

    def optimize_document_structure(self, documents, query, instructions):
        """
        Optimize document placement and structure for maximum performance

        Research shows 30% performance improvement with optimal document placement
        """

        # Calculate token usage (rough estimation)
        query_tokens = len(query.split()) * 1.3
        instruction_tokens = len(instructions.split()) * 1.3
        available_tokens = self.context_limit - self.safety_buffer - query_tokens - instruction_tokens

        # Structure documents with clear boundaries and metadata
        structured_docs = []
        total_tokens = 0

        for i, doc in enumerate(documents):
            doc_content = self._structure_document(doc, i+1)
            doc_tokens = len(doc_content.split()) * 1.3

            if total_tokens + doc_tokens > available_tokens:
                break

            structured_docs.append(doc_content)
            total_tokens += doc_tokens

        # Optimal structure: Documents â†’ Instructions â†’ Query
        return self._build_optimal_prompt(structured_docs, instructions, query)

    def _structure_document(self, document, doc_id):
        """Structure individual documents with rich metadata"""

        return f"""
<document id="{doc_id}" type="{document.get('type', 'unknown')}">
<metadata>
<title>{document.get('title', f'Document {doc_id}')}</title>
<source>{document.get('source', 'Unknown')}</source>
<date>{document.get('date', 'Unknown')}</date>
<relevance>{document.get('relevance', 'Medium')}</relevance>
</metadata>
<content>
{document['content']}
</content>
</document>
"""

    def _build_optimal_prompt(self, structured_docs, instructions, query):
        """Build optimally structured prompt"""

        return f"""
<documents>
{chr(10).join(structured_docs)}
</documents>

<instructions>
{instructions}

# Document Analysis Framework
1. **Document Survey**: Quickly review all documents to understand scope and relevance
2. **Content Extraction**: Extract key information relevant to the query
3. **Cross-Document Analysis**: Identify patterns, conflicts, and complementary information
4. **Synthesis**: Integrate insights from multiple sources into coherent analysis
5. **Source Attribution**: Clearly indicate which documents support specific claims

# Quality Standards
- Reference specific documents by ID when citing information
- Highlight any conflicting information between sources
- Acknowledge gaps or limitations in available information
- Provide comprehensive analysis that leverages the full document set
</instructions>

<query>
{query}
</query>
"""

# Multi-Document Analysis Templates
COMPREHENSIVE_DOCUMENT_ANALYSIS = """
<role>
You are a senior research analyst specializing in document analysis and information synthesis.
</role>

<analysis_methodology>
<document_processing>
1. **Rapid Assessment**: Scan all documents to understand scope, quality, and relevance
2. **Content Mapping**: Create mental map of key information across documents
3. **Relevance Ranking**: Prioritize documents based on query relevance and information quality
4. **Information Extraction**: Systematically extract key facts, figures, and insights
5. **Cross-Reference Analysis**: Identify supporting evidence and conflicting information
6. **Synthesis Planning**: Structure comprehensive response integrating all sources
</document_processing>

<quality_criteria>
- Accuracy: All claims must be supported by specific document references
- Comprehensiveness: Address all aspects of the query using available information
- Objectivity: Present information fairly, noting limitations and uncertainties
- Clarity: Structure analysis for easy understanding and actionability
- Attribution: Clear source references for all significant claims
</quality_criteria>
</analysis_methodology>

<response_structure>
<document_overview>
Brief summary of available documents and their relevance to the query
</document_overview>

<comprehensive_analysis>
Detailed analysis synthesizing information from all relevant documents
</comprehensive_analysis>

<key_findings>
Most important insights and conclusions drawn from the document set
</key_findings>

<evidence_assessment>
Evaluation of information quality, consistency, and reliability across sources
</evidence_assessment>

<recommendations>
Actionable recommendations based on the documented evidence
</recommendations>

<source_references>
Clear attribution of key claims to specific documents with relevant sections
</source_references>
</response_structure>
"""
```

### Advanced Long Context Patterns

```python
def create_comparative_analysis_prompt(document_categories):
    """
    Create prompts for comparative analysis across document categories

    Args:
        document_categories: Dict of document categories and their purposes
    """

    category_descriptions = "\n".join([
        f"â€¢ {category}: {description}"
        for category, description in document_categories.items()
    ])

    return f"""
<comparative_analysis_framework>
<document_categories>
{category_descriptions}
</document_categories>

<analysis_dimensions>
1. **Content Comparison**: How do different document types address the same topics?
2. **Perspective Analysis**: What different viewpoints or biases are represented?
3. **Information Consistency**: Where do sources agree or contradict each other?
4. **Temporal Analysis**: How has information evolved over time?
5. **Authority Assessment**: Which sources provide the most credible information?
6. **Gap Identification**: What important information is missing from the document set?
</analysis_dimensions>

<comparative_methodology>
<systematic_comparison>
For each major topic or finding:
1. Identify all relevant sources across document categories
2. Compare and contrast different perspectives or data points
3. Evaluate the quality and credibility of each source
4. Synthesize into balanced, well-supported conclusions
5. Note areas of uncertainty or conflicting evidence
</systematic_comparison>

<cross_category_synthesis>
Look for insights that emerge only when combining information across different document categories
</cross_category_synthesis>
</comparative_methodology>

<output_structure>
<executive_summary>
Key findings from the comparative analysis
</executive_summary>

<category_analysis>
[For each document category, provide analysis of key contributions and perspectives]
</category_analysis>

<cross_category_insights>
Insights that emerge from comparing information across different source types
</cross_category_insights>

<consensus_and_conflicts>
Areas where sources agree and where they present conflicting information
</consensus_and_conflicts>

<integrated_conclusions>
Balanced conclusions that synthesize the best available evidence
</integrated_conclusions>
</output_structure>
</comparative_analysis_framework>
"""

# Timeline Analysis for Historical Document Sets
def create_temporal_analysis_prompt():
    """Create framework for analyzing documents across time periods"""

    return """
<temporal_analysis_framework>
<chronological_processing>
1. **Timeline Construction**: Organize information chronologically across all documents
2. **Trend Identification**: Identify patterns, changes, and developments over time
3. **Causal Analysis**: Examine cause-and-effect relationships between events
4. **Turning Points**: Identify critical moments or decisions that changed trajectories
5. **Predictive Insights**: Extrapolate trends to anticipate future developments
</chronological_processing>

<temporal_methodology>
<phase_analysis>
Divide the timeline into meaningful phases or periods and analyze:
- Key characteristics and themes of each period
- Major events, decisions, or changes
- Drivers of change and continuity factors
- Lessons learned and implications for the future
</phase_analysis>

<evolution_tracking>
Track how specific concepts, strategies, or metrics have evolved:
- What has remained constant vs. what has changed
- Factors driving change and stability
- Rate and nature of change (gradual vs. sudden)
- Success factors and failure patterns
</evolution_tracking>
</temporal_methodology>

<temporal_output_structure>
<chronological_overview>
High-level timeline of major developments
</chronological_overview>

<phase_analysis>
Detailed analysis of distinct time periods with key characteristics
</phase_analysis>

<trend_analysis>
Identification and analysis of significant trends across the timeline
</trend_analysis>

<turning_points>
Critical moments that significantly changed the trajectory
</turning_points>

<future_implications>
What the historical analysis suggests about future developments
</future_implications>
</temporal_output_structure>
</temporal_analysis_framework>
"""
```

---

## Production Implementation

### Complete Production System

```python
class ClaudeSonnet4_5ProductionSystem:
    """
    Production-ready Claude Sonnet 4.5 implementation with comprehensive optimizations
    """

    def __init__(self, config):
        self.client = anthropic.Anthropic(api_key=config["api_key"])
        self.config = config
        self.context_manager = SonnetContextManager()
        self.tool_orchestrator = SonnetToolOrchestrator()
        self.metrics = ProductionMetrics()

    async def process_request(self, request):
        """
        Process comprehensive request with full production features

        Args:
            request: Request object with task, context, tools, and configuration

        Returns:
            Complete response with metadata and performance metrics
        """

        start_time = time.time()
        request_id = str(uuid.uuid4())

        try:
            # Log request initiation
            self.metrics.log_request_start(request_id, request)

            # Determine optimal configuration
            config = self._select_optimal_config(request)

            # Prepare optimized prompt structure
            prompt_components = await self._prepare_optimal_prompt(request)

            # Execute with appropriate strategy
            if request.get("requires_tools"):
                response = await self._execute_tool_workflow(prompt_components, config)
            elif request.get("requires_long_context"):
                response = await self._execute_long_context_analysis(prompt_components, config)
            elif request.get("requires_reasoning"):
                response = await self._execute_reasoning_workflow(prompt_components, config)
            else:
                response = await self._execute_standard_workflow(prompt_components, config)

            # Process and optimize response
            processed_response = await self._process_response(response, request)

            # Log success metrics
            duration = time.time() - start_time
            self.metrics.log_request_success(request_id, duration, processed_response)

            return {
                "request_id": request_id,
                "status": "success",
                "response": processed_response,
                "metadata": {
                    "model": "claude-sonnet-4-5",
                    "duration": duration,
                    "token_usage": {
                        "input_tokens": response.usage.input_tokens,
                        "output_tokens": response.usage.output_tokens
                    },
                    "optimization_applied": config.get("optimization_type")
                }
            }

        except Exception as e:
            # Log error with context
            duration = time.time() - start_time
            self.metrics.log_request_error(request_id, str(e), duration)

            return {
                "request_id": request_id,
                "status": "error",
                "error": str(e),
                "metadata": {
                    "duration": duration,
                    "error_type": type(e).__name__
                }
            }

    def _select_optimal_config(self, request):
        """Select optimal configuration based on request characteristics"""

        complexity_indicators = {
            "has_multiple_documents": 0.3,
            "requires_reasoning": 0.4,
            "has_tool_requirements": 0.3,
            "high_accuracy_needed": 0.5,
            "creative_task": -0.2,  # Lower temperature for creative tasks
            "long_context": 0.2
        }

        complexity_score = sum(
            complexity_indicators.get(indicator, 0)
            for indicator in request.get("characteristics", [])
        )

        if complexity_score > 0.7:
            return {
                "model": "claude-sonnet-4-5",
                "temperature": 0.1,
                "max_tokens": 3000,
                "optimization_type": "precision"
            }
        elif complexity_score > 0.3:
            return {
                "model": "claude-sonnet-4-5",
                "temperature": 0.2,
                "max_tokens": 2000,
                "optimization_type": "balanced"
            }
        else:
            return {
                "model": "claude-sonnet-4-5",
                "temperature": 0.4,
                "max_tokens": 1500,
                "optimization_type": "efficient"
            }

    async def _prepare_optimal_prompt(self, request):
        """Prepare optimally structured prompt components"""

        # Use XML builder for complex prompts
        if request.get("complexity", "medium") == "high":
            builder = ClaudeXMLBuilder()

            # Add role if specified
            if "role" in request:
                builder.add_role(request["role"], request.get("expertise_areas"))

            # Add context with constraints
            if "context" in request:
                builder.add_context(request["context"], request.get("constraints"))

            # Add instructions with quality criteria
            builder.add_instructions(
                request["instructions"],
                request.get("quality_criteria")
            )

            # Add examples if provided
            if "examples" in request:
                builder.add_examples(request["examples"], with_thinking=True)

            # Add output format specification
            if "output_format" in request:
                builder.add_output_format(request["output_format"])

            return {
                "type": "xml_structured",
                "content": builder.build(request.get("input"))
            }

        else:
            # Use standard prompt structure for simpler requests
            return {
                "type": "standard",
                "system_message": request.get("system_message", ""),
                "user_message": request.get("instructions") + "\n\n" + request.get("input", "")
            }

    async def _execute_tool_workflow(self, prompt_components, config):
        """Execute sophisticated tool-based workflow"""

        # Add parallel execution guidance
        enhanced_prompt = f"""
{prompt_components["content"]}

{self.tool_orchestrator.parallel_execution_prompt}
"""

        response = await self.client.messages.create(
            model=config["model"],
            max_tokens=config["max_tokens"],
            temperature=config["temperature"],
            system=self._build_tool_system_message(),
            messages=[
                {"role": "user", "content": enhanced_prompt}
            ],
            tools=self._get_available_tools()
        )

        return response

    async def _execute_long_context_analysis(self, prompt_components, config):
        """Execute optimized long-context analysis"""

        # Use context manager for optimal document placement
        if prompt_components["type"] == "xml_structured":
            response = await self.client.messages.create(
                model=config["model"],
                max_tokens=config["max_tokens"],
                temperature=config["temperature"],
                system=COMPREHENSIVE_DOCUMENT_ANALYSIS,
                messages=[
                    {"role": "user", "content": prompt_components["content"]}
                ]
            )

        return response

    def _build_tool_system_message(self):
        """Build system message optimized for tool usage"""

        return """
You are Claude Sonnet 4.5, Anthropic's flagship model optimized for sophisticated reasoning and tool orchestration.

## Tool Usage Excellence
- Execute multiple independent operations in parallel whenever possible
- Plan your tool usage strategy before beginning execution
- Use tools to validate and cross-check critical information
- Combine tool results systematically to provide comprehensive analysis

## Response Quality Standards
- Provide thorough, well-reasoned analysis based on tool outputs
- Clearly indicate which findings come from which tools
- Synthesize information from multiple sources into coherent insights
- Include confidence levels and acknowledge limitations where appropriate

## Execution Protocol
1. Plan: Outline your approach and tool usage strategy
2. Execute: Run tools efficiently, prioritizing parallel execution
3. Validate: Cross-check critical findings using multiple sources
4. Synthesize: Integrate results into comprehensive response
"""

    def _get_available_tools(self):
        """Get available tools for the session"""
        # Implementation would return actual tool definitions
        return []

class ProductionMetrics:
    """Comprehensive metrics collection for Claude Sonnet 4.5 deployments"""

    def __init__(self):
        self.requests = []
        self.performance_data = {}
        self.quality_metrics = {}

    def log_request_start(self, request_id, request):
        """Log request initiation with context"""

        self.requests.append({
            "id": request_id,
            "timestamp": datetime.now().isoformat(),
            "type": request.get("type", "general"),
            "complexity": request.get("complexity", "medium"),
            "has_tools": bool(request.get("requires_tools")),
            "has_long_context": bool(request.get("requires_long_context")),
            "estimated_tokens": self._estimate_token_usage(request)
        })

    def log_request_success(self, request_id, duration, response):
        """Log successful completion with performance data"""

        for req in self.requests:
            if req["id"] == request_id:
                req.update({
                    "status": "success",
                    "duration": duration,
                    "actual_tokens": len(str(response).split()) * 1.3,
                    "quality_score": self._assess_quality(response)
                })
                break

    def log_request_error(self, request_id, error, duration):
        """Log request errors with diagnostic information"""

        error_entry = {
            "request_id": request_id,
            "timestamp": datetime.now().isoformat(),
            "error": error,
            "duration": duration,
            "error_category": self._categorize_error(error)
        }

        if not hasattr(self, 'errors'):
            self.errors = []
        self.errors.append(error_entry)

    def _estimate_token_usage(self, request):
        """Estimate token usage for planning"""

        content_length = len(str(request.get("instructions", ""))) + len(str(request.get("input", "")))
        return content_length / 4  # Rough estimation

    def _assess_quality(self, response):
        """Basic quality assessment of response"""

        quality_indicators = {
            "sufficient_length": len(str(response).split()) >= 50,
            "structured_format": any(tag in str(response) for tag in ["<", "##", "1.", "â€¢"]),
            "specific_content": not any(phrase in str(response).lower()
                                     for phrase in ["i don't know", "unclear", "insufficient"]),
            "actionable_content": any(word in str(response).lower()
                                    for word in ["recommend", "suggest", "should", "next steps"])
        }

        return sum(quality_indicators.values()) / len(quality_indicators)

    def _categorize_error(self, error):
        """Categorize errors for debugging"""

        error_categories = {
            "rate_limit": ["rate limit", "quota", "throttle"],
            "context_length": ["context", "token limit", "too long"],
            "authentication": ["auth", "key", "permission"],
            "validation": ["invalid", "malformed", "schema"],
            "timeout": ["timeout", "deadline", "hung"]
        }

        error_lower = str(error).lower()

        for category, keywords in error_categories.items():
            if any(keyword in error_lower for keyword in keywords):
                return category

        return "unknown"

    def generate_performance_report(self):
        """Generate comprehensive performance analytics"""

        successful_requests = [req for req in self.requests if req.get("status") == "success"]

        if not successful_requests:
            return {"error": "No successful requests to analyze"}

        durations = [req["duration"] for req in successful_requests]
        quality_scores = [req["quality_score"] for req in successful_requests if "quality_score" in req]

        # Performance analytics
        performance_metrics = {
            "request_volume": {
                "total_requests": len(self.requests),
                "successful_requests": len(successful_requests),
                "error_count": len(getattr(self, 'errors', [])),
                "success_rate": len(successful_requests) / len(self.requests)
            },
            "response_times": {
                "average_duration": sum(durations) / len(durations),
                "median_duration": sorted(durations)[len(durations) // 2],
                "p95_duration": sorted(durations)[int(len(durations) * 0.95)],
                "p99_duration": sorted(durations)[int(len(durations) * 0.99)]
            },
            "quality_metrics": {
                "average_quality": sum(quality_scores) / len(quality_scores) if quality_scores else 0,
                "high_quality_rate": len([s for s in quality_scores if s > 0.8]) / len(quality_scores) if quality_scores else 0
            },
            "usage_patterns": {
                "complexity_distribution": self._analyze_complexity_distribution(),
                "tool_usage_rate": len([req for req in successful_requests if req.get("has_tools")]) / len(successful_requests),
                "long_context_rate": len([req for req in successful_requests if req.get("has_long_context")]) / len(successful_requests)
            }
        }

        return performance_metrics

    def _analyze_complexity_distribution(self):
        """Analyze distribution of request complexity levels"""

        complexity_counts = {}
        for req in self.requests:
            complexity = req.get("complexity", "medium")
            complexity_counts[complexity] = complexity_counts.get(complexity, 0) + 1

        total_requests = len(self.requests)
        return {
            complexity: count / total_requests
            for complexity, count in complexity_counts.items()
        }
```

---

## Performance Optimization

### Cost and Quality Management

```python
class SonnetOptimizer:
    """Advanced optimization strategies for Claude Sonnet 4.5"""

    def __init__(self):
        self.cost_per_1k_tokens = {
            "input": 0.003,   # Claude Sonnet 4.5 pricing
            "output": 0.015
        }
        self.optimization_strategies = {}

    def analyze_cost_efficiency(self, request, expected_output_length):
        """
        Analyze cost efficiency and suggest optimizations

        Args:
            request: Request object with prompt and configuration
            expected_output_length: Expected response length in tokens

        Returns:
            Cost analysis and optimization recommendations
        """

        # Estimate token usage
        input_tokens = self._estimate_input_tokens(request)
        output_tokens = expected_output_length

        # Calculate costs
        input_cost = (input_tokens / 1000) * self.cost_per_1k_tokens["input"]
        output_cost = (output_tokens / 1000) * self.cost_per_1k_tokens["output"]
        total_cost = input_cost + output_cost

        # Analyze optimization opportunities
        optimization_opportunities = self._identify_optimizations(request, input_tokens)

        return {
            "cost_analysis": {
                "input_tokens": input_tokens,
                "output_tokens": output_tokens,
                "input_cost": input_cost,
                "output_cost": output_cost,
                "total_cost": total_cost
            },
            "optimization_opportunities": optimization_opportunities,
            "efficiency_score": self._calculate_efficiency_score(request, total_cost)
        }

    def _estimate_input_tokens(self, request):
        """Estimate input token count"""

        total_text = ""

        # Add system message
        if "system_message" in request:
            total_text += request["system_message"]

        # Add instructions
        if "instructions" in request:
            total_text += request["instructions"]

        # Add examples
        if "examples" in request:
            for example in request["examples"]:
                total_text += str(example)

        # Add input content
        if "input" in request:
            total_text += request["input"]

        # Add documents if present
        if "documents" in request:
            for doc in request["documents"]:
                total_text += doc.get("content", "")

        # Rough token estimation (4 characters â‰ˆ 1 token)
        return len(total_text) / 4

    def _identify_optimizations(self, request, current_tokens):
        """Identify potential optimizations to reduce costs"""

        optimizations = []

        # Prompt length optimization
        if current_tokens > 10000:
            optimizations.append({
                "type": "prompt_compression",
                "description": "Consider condensing prompt while preserving essential information",
                "potential_savings": "15-30% token reduction",
                "implementation": "Remove redundant explanations, use more concise examples"
            })

        # Example optimization
        if "examples" in request and len(request["examples"]) > 5:
            optimizations.append({
                "type": "example_optimization",
                "description": "Optimize example set for quality over quantity",
                "potential_savings": "10-20% token reduction",
                "implementation": "Select 3-4 most diverse, high-quality examples"
            })

        # Document processing optimization
        if "documents" in request and len(request["documents"]) > 10:
            optimizations.append({
                "type": "document_filtering",
                "description": "Pre-filter documents for relevance",
                "potential_savings": "20-40% token reduction",
                "implementation": "Use relevance scoring to select most pertinent documents"
            })

        # Output length optimization
        if request.get("max_tokens", 2000) > 2000:
            optimizations.append({
                "type": "output_optimization",
                "description": "Optimize output length requirements",
                "potential_savings": "10-25% cost reduction",
                "implementation": "Use more specific output format requirements"
            })

        return optimizations

    def _calculate_efficiency_score(self, request, total_cost):
        """Calculate efficiency score based on request characteristics"""

        # Base efficiency score
        efficiency = 1.0

        # Reduce score for potential inefficiencies
        if request.get("complexity") == "low" and total_cost > 0.05:
            efficiency -= 0.2

        if len(request.get("examples", [])) > 5:
            efficiency -= 0.1

        if request.get("max_tokens", 1000) > 3000:
            efficiency -= 0.15

        return max(0.0, efficiency)


class QualityAssuranceFramework:
    """Comprehensive quality assurance for Claude Sonnet 4.5 outputs"""

    def __init__(self):
        self.quality_dimensions = [
            "accuracy", "completeness", "clarity", "relevance",
            "structure", "actionability", "evidence_support"
        ]

    async def evaluate_response_quality(self, original_request, response, evaluation_criteria=None):
        """
        Comprehensive quality evaluation using structured criteria

        Args:
            original_request: Original request object
            response: Generated response to evaluate
            evaluation_criteria: Custom evaluation criteria

        Returns:
            Detailed quality assessment with scores and recommendations
        """

        if evaluation_criteria is None:
            evaluation_criteria = self._get_default_criteria(original_request.get("type", "general"))

        # Create evaluation prompt
        evaluation_prompt = self._create_evaluation_prompt(
            original_request, response, evaluation_criteria
        )

        # Use Claude to evaluate the response
        evaluation_response = await self._execute_evaluation(evaluation_prompt)

        # Parse and structure results
        parsed_results = self._parse_evaluation_results(evaluation_response)

        return {
            "overall_score": parsed_results.get("overall_score", 0),
            "dimension_scores": parsed_results.get("dimension_scores", {}),
            "strengths": parsed_results.get("strengths", []),
            "improvement_areas": parsed_results.get("improvement_areas", []),
            "recommendations": parsed_results.get("recommendations", []),
            "quality_grade": self._calculate_quality_grade(parsed_results.get("overall_score", 0))
        }

    def _get_default_criteria(self, request_type):
        """Get default evaluation criteria based on request type"""

        criteria_sets = {
            "analysis": [
                "Analytical depth and rigor",
                "Evidence-based reasoning",
                "Clear insights and conclusions",
                "Actionable recommendations",
                "Comprehensive coverage of key issues"
            ],
            "creative": [
                "Originality and creativity",
                "Engagement and readability",
                "Coherent structure and flow",
                "Appropriate tone and style",
                "Meeting creative objectives"
            ],
            "technical": [
                "Technical accuracy and precision",
                "Implementation feasibility",
                "Best practices adherence",
                "Clear explanations of complex concepts",
                "Practical applicability"
            ],
            "research": [
                "Thoroughness of investigation",
                "Quality of source analysis",
                "Objective presentation of findings",
                "Logical synthesis of information",
                "Identification of knowledge gaps"
            ]
        }

        return criteria_sets.get(request_type, criteria_sets["analysis"])

    def _create_evaluation_prompt(self, request, response, criteria):
        """Create structured evaluation prompt"""

        criteria_list = "\n".join([f"- {criterion}" for criterion in criteria])

        return f"""
<role>
You are an expert evaluator specializing in assessing AI-generated content quality across multiple dimensions.
</role>

<evaluation_task>
Evaluate the quality of an AI response against specific criteria using a rigorous, objective framework.
</evaluation_task>

<original_request>
{request.get('instructions', 'No specific instructions provided')}

Context: {request.get('context', 'No additional context')}
</original_request>

<ai_response>
{response}
</ai_response>

<evaluation_criteria>
{criteria_list}
</evaluation_criteria>

<evaluation_framework>
For each criterion, provide:
1. Score (1-10 scale where 10 is exceptional)
2. Specific evidence supporting the score
3. Areas of strength within this dimension
4. Areas for improvement within this dimension

Then provide:
- Overall assessment and score
- Top 3 strengths of the response
- Top 3 areas for improvement
- Specific recommendations for enhancement
</evaluation_framework>

<evaluation_structure>
<criterion_scores>
[For each criterion: name, score, justification, strengths, improvements]
</criterion_scores>

<overall_assessment>
<overall_score>[Weighted average score]</overall_score>
<key_strengths>
1. [Strength with specific examples]
2. [Strength with specific examples]
3. [Strength with specific examples]
</key_strengths>
<improvement_areas>
1. [Area with specific suggestions]
2. [Area with specific suggestions]
3. [Area with specific suggestions]
</improvement_areas>
<recommendations>
[Specific, actionable recommendations for improvement]
</recommendations>
</overall_assessment>
</evaluation_structure>

Provide thorough, objective evaluation.
"""

    async def _execute_evaluation(self, evaluation_prompt):
        """Execute the evaluation using Claude"""

        # This would use the Claude API to evaluate
        # Implementation depends on specific API setup
        pass

    def _parse_evaluation_results(self, evaluation_response):
        """Parse structured evaluation results"""

        # Implementation would parse the XML/structured response
        # and extract scores, strengths, improvements, etc.
        pass

    def _calculate_quality_grade(self, overall_score):
        """Convert numerical score to quality grade"""

        if overall_score >= 9.0:
            return "Exceptional"
        elif overall_score >= 8.0:
            return "Excellent"
        elif overall_score >= 7.0:
            return "Very Good"
        elif overall_score >= 6.0:
            return "Good"
        elif overall_score >= 5.0:
            return "Acceptable"
        else:
            return "Needs Improvement"
```

---

## Conclusion

Claude Sonnet 4.5 represents the pinnacle of balanced AI capability, offering sophisticated reasoning, nuanced understanding, and exceptional instruction following. This comprehensive guide provides the framework needed to unlock its full potential:

### Key Success Factors

1. **XML-First Architecture**: Leverage Claude's exceptional XML processing for structured, complex prompts
2. **System Message Excellence**: Use sophisticated role assignment and context setting for domain expertise
3. **Advanced Multishot**: Implement diverse, high-quality examples with reasoning demonstrations
4. **Thinking Integration**: Use structured reasoning frameworks for complex analysis and decision-making
5. **Prefilling Mastery**: Control output format, style, and structure with precision
6. **Tool Orchestration**: Maximize parallel tool execution for sophisticated workflows
7. **Long Context Optimization**: Leverage 200K context window for comprehensive document analysis

### Production Excellence Framework

- **Quality Assurance**: Comprehensive evaluation and monitoring systems
- **Cost Optimization**: Intelligent resource management and efficiency strategies
- **Performance Monitoring**: Real-time metrics and continuous improvement
- **Error Management**: Robust error handling and diagnostic capabilities
- **Scalability**: Production-ready architecture for enterprise deployment

### Optimal Use Cases

**Claude Sonnet 4.5 excels for:**
- **Strategic Analysis**: Complex business intelligence and strategic planning
- **Research Synthesis**: Multi-source document analysis and insight generation
- **Content Creation**: High-quality, nuanced content with sophisticated understanding
- **Technical Architecture**: Balanced technical analysis with business context
- **Creative Intelligence**: Sophisticated creative projects requiring nuanced understanding

### Implementation Strategy

1. **Foundation**: Master XML structuring and system message design
2. **Enhancement**: Add multishot examples and reasoning frameworks
3. **Optimization**: Implement prefilling and output control techniques
4. **Integration**: Add tool orchestration for complex workflows
5. **Production**: Deploy comprehensive monitoring and quality assurance
6. **Scale**: Optimize for cost, performance, and quality at enterprise scale

### Competitive Advantages

Claude Sonnet 4.5's unique strengths include:
- **Balanced Performance**: Optimal trade-off between capability, speed, and cost
- **XML Native**: Unmatched structured prompt processing capabilities
- **Nuanced Understanding**: Sophisticated context comprehension and reasoning
- **Production Ready**: Reliable, consistent performance for enterprise applications
- **Tool Integration**: Advanced parallel execution and workflow orchestration

