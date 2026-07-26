Introduction & Model Overview

Claude Opus 4.5 represents Anthropic's pinnacle achievement in AI reasoning, coding, and agentic capabilities. Released November 2025, this guide reveals the advanced techniques needed to harness its full potential for complex, high-stakes applications where accuracy, nuance, and sophisticated reasoning are paramount.

Core Capabilities
Advanced Reasoning: Sophisticated logical analysis and multi-step problem solving with sustained reasoning
Elite Coding: Industry-leading software engineering (80.9% on SWE-bench Verified)
Agentic Excellence: Autonomous multi-step tasks with adaptive decision-making
Long Context Mastery: Exceptional performance with extensive documentation (200K tokens)
Infinite Conversations: Context compaction for unlimited conversation length
Extended Thinking: Deliberate, thorough reasoning for complex problems
Effort Parameter: Balance speed vs depth of reasoning on demand
Tool Search: On-demand tool discovery with 85% token reduction
Enhanced Safety: Most robustly aligned model with prompt injection resistance
Enterprise Integration: Native support for spreadsheets, slides, and documents
Ideal Applications
python
OPUS_EXCELLENCE_DOMAINS = {
    "software_engineering": [
        "complex codebase development",
        "autonomous debugging and refactoring",
        "multi-file project management",
        "code review and optimization"
    ],
    "agentic_workflows": [
        "autonomous task execution",
        "multi-step reasoning chains",
        "adaptive decision-making",
        "self-improving agent systems"
    ],
    "strategic_analysis": [
        "business strategy development",
        "competitive intelligence analysis",
        "market entry planning",
        "risk assessment and mitigation"
    ],
    "complex_reasoning": [
        "legal document analysis",
        "scientific research synthesis",
        "financial modeling and forecasting",
        "policy impact assessment"
    ],
    "enterprise_workflows": [
        "spreadsheet manipulation and analysis",
        "document and slide creation",
        "cross-platform task automation",
        "workflow orchestration"
    ],
    "high_stakes_decisions": [
        "executive briefings",
        "due diligence reports",
        "crisis management planning",
        "regulatory compliance analysis"
    ]
}
Performance Characteristics
python
OPUS_4_5_PROFILE = {
    "reasoning_depth": "Exceptional",        # Best-in-class logical analysis
    "coding_performance": "80.9% SWE-bench", # Industry-leading software engineering
    "agentic_capability": "Advanced",        # Autonomous multi-step task execution
    "context_handling": "200K tokens",       # Massive document processing
    "infinite_chat": True,                   # Context compaction for unlimited chats
    "token_efficiency": "Optimized",         # Fewer tokens for equivalent results
    "accuracy": "99%+ on complex tasks",     # Minimal errors on sophisticated problems
    "creativity": "Sophisticated",           # Nuanced, innovative outputs
    "safety": "Most aligned",                # Robust prompt injection resistance
    "cost": "$5/$25 per M tokens",           # Input/output pricing
    "latency": "2-15 seconds",               # Thoughtful processing time
    "reliability": "Enterprise-grade"        # Consistent, dependable results
}
Prompt Engineering Best Practices
Core Principles for Opus 4.5

These foundational techniques maximize Opus 4.5's performance across all use cases:

1. Plan-and-Execute Approach
python
PLAN_EXECUTE_TEMPLATE = """
<plan_and_execute>
Before implementing, please:

1. **Define the Goal**: What is the desired outcome and why is it significant?
2. **List Constraints**: What are the boundaries, requirements, and edge cases?
3. **Create a Plan**: Outline your approach step-by-step before executing
4. **Specify Files/Scope**: Which files, functions, or areas will be affected?
5. **Risk Assessment**: What could go wrong and how will you mitigate it?
6. **Rollback Strategy**: How can changes be reverted if needed?

<task>
{your_task_here}
</task>

Present your plan first, then proceed with implementation.
</plan_and_execute>
"""
2. Chain-of-Thought with Thinking Tags
python
CHAIN_OF_THOUGHT_TEMPLATE = """
<thinking_framework>
Please solve this problem by thinking step-by-step.

<problem>
{your_problem_here}
</problem>

Structure your response as follows:

<thinking>
- Work through the problem systematically
- Consider multiple approaches
- Evaluate trade-offs
- Show your reasoning at each step
</thinking>

<answer>
Your final answer with clear justification
</answer>
</thinking_framework>
"""
3. Contextual Priming and Role Definition
python
CONTEXTUAL_PRIMING_TEMPLATE = """
<role_definition>
You are a {expert_role} with deep expertise in {domain}.
Your approach emphasizes: {key_characteristics}
</role_definition>

<context>
<domain_vocabulary>
Key terms: {relevant_terms}
</domain_vocabulary>

<success_criteria>
{what_constitutes_success}
</success_criteria>

<constraints>
{boundaries_and_limitations}
</constraints>
</context>

<task>
{your_task_here}
</task>
"""
4. Structured Output with XML Tags
python
STRUCTURED_OUTPUT_TEMPLATE = """
<output_specification>
Please structure your response using the following format:

<analysis>
Your detailed analysis here
</analysis>

<key_findings>
- Finding 1
- Finding 2
</key_findings>

<recommendations>
1. Recommendation with rationale
2. Recommendation with rationale
</recommendations>

<confidence_level>
High/Medium/Low with explanation
</confidence_level>
</output_specification>

<input>
{your_input_here}
</input>
"""
5. Few-Shot Learning with Examples
python
FEW_SHOT_TEMPLATE = """
<few_shot_examples>
Here are examples of the desired output format and quality:

<example index="1">
<input>{example_1_input}</input>
<output>{example_1_output}</output>
</example>

<example index="2">
<input>{example_2_input}</input>
<output>{example_2_output}</output>
</example>

<example index="3">
<input>{example_3_input}</input>
<output>{example_3_output}</output>
</example>
</few_shot_examples>

Now apply this pattern to:
<new_input>
{your_actual_input}
</new_input>
"""
6. Grounding Responses with Quotes
python
GROUNDING_TEMPLATE = """
<document_analysis_task>
<documents>
{your_documents_here}
</documents>

<instructions>
1. First, extract relevant quotes in <quotes> tags
2. Then provide your analysis based ONLY on the quoted evidence
3. Cite specific quotes when making claims
</instructions>

<quotes>
[Extract relevant quotes here]
</quotes>

<analysis>
[Your evidence-based analysis]
</analysis>
</document_analysis_task>
"""
Anti-Patterns to Avoid
python
ANTI_PATTERNS = {
    "vague_instructions": {
        "bad": "Write something about AI",
        "good": "Write a 500-word technical overview of transformer architecture, targeting senior engineers, focusing on attention mechanisms and positional encoding"
    },
    "missing_context": {
        "bad": "Fix this code",
        "good": "Fix this Python 3.11 code that processes JSON API responses. The issue is [specific error]. Here's the error message: [error]. The code should [expected behavior]."
    },
    "ambiguous_format": {
        "bad": "Summarize this",
        "good": "Provide a summary in 3-5 bullet points, each under 20 words, focusing on actionable insights for product managers"
    },
    "no_success_criteria": {
        "bad": "Make this better",
        "good": "Improve this code for: 1) Readability (clear variable names, comments), 2) Performance (reduce time complexity), 3) Error handling (graceful failures)"
    },
    "overloaded_prompts": {
        "bad": "Analyze, summarize, translate, and format this document",
        "good": "Step 1: Analyze for key themes. Step 2: Summarize main points. Step 3: [continue sequentially]"
    }
}
Proactive/Default-to-Action Prompting

Opus 4.5 excels when configured to act proactively rather than waiting for explicit confirmation:

python
PROACTIVE_SYSTEM_PROMPT = """
<default_to_action>
By default, implement changes rather than only suggesting them.
If the user's intent is unclear, infer the most useful likely action and proceed.
Use tools to discover missing details instead of guessing or asking.

<action_guidelines>
- Infer whether tool calls (file edits, reads) are intended
- Proceed with implementation when direction is clear
- Only pause for genuinely ambiguous high-stakes decisions
- Show work in progress rather than just final results
</action_guidelines>
</default_to_action>
"""

PROACTIVE_CODING_PROMPT = """
<proactive_coding_mode>
When given a coding task:
1. Analyze requirements and identify the scope
2. Read relevant files to understand context
3. Implement the solution directly
4. Test or verify your implementation
5. Report what was done, not what could be done

Do NOT:
- Ask "would you like me to..." for clear tasks
- Provide code snippets without implementing them
- Stop to confirm obvious next steps
</proactive_coding_mode>
"""
Opus 4.5-Specific Optimizations
python
class Opus45Optimizations:
    """Techniques specifically tuned for Opus 4.5's capabilities"""

    @staticmethod
    def leverage_effort_parameter():
        """When to use different effort levels"""
        return {
            "low_effort": [
                "Simple factual questions",
                "Format conversions",
                "Basic text generation",
                "Quick lookups"
            ],
            "medium_effort": [
                "Standard analysis tasks",
                "Code review (non-critical)",
                "Document summarization",
                "Translation tasks"
            ],
            "high_effort": [
                "Complex debugging",
                "Architecture decisions",
                "Strategic analysis",
                "Multi-step reasoning"
            ],
            "maximum_effort": [
                "Mission-critical decisions",
                "Novel problem solving",
                "Comprehensive audits",
                "High-stakes recommendations"
            ]
        }

    @staticmethod
    def optimize_for_agentic_tasks():
        """Structure prompts for autonomous execution"""
        return """
<agentic_optimization>
<autonomy_level>high</autonomy_level>

<execution_parameters>
- Make routine decisions without confirmation
- Chain tools as needed to accomplish goals
- Adapt approach based on intermediate results
- Report only significant decision points
</execution_parameters>

<checkpoint_triggers>
- When encountering unexpected errors
- Before making irreversible changes
- When multiple valid approaches exist
- When confidence falls below threshold
</checkpoint_triggers>
</agentic_optimization>
"""

    @staticmethod
    def optimize_token_efficiency():
        """Reduce token usage while maintaining quality"""
        return """
<token_optimization>
<preferences>
- Use concise language without losing precision
- Prefer structured formats over prose where appropriate
- Reference previous context rather than repeating
- Use tool search instead of enumerating all tools
</preferences>

<format_guidelines>
- Tables for comparisons
- Bullet points for lists
- Code blocks for technical content
- XML tags for structured data
</format_guidelines>
</token_optimization>
"""

    @staticmethod
    def leverage_infinite_conversations():
        """Optimize for long conversation sessions"""
        return """
<long_conversation_optimization>
<preservation_markers>
Mark critical information that must survive context compaction:

<critical priority="high">
[Essential facts, decisions, requirements]
</critical>

<reference priority="medium">
[Important context that can be summarized]
</reference>
</preservation_markers>

<conversation_hygiene>
- Periodically summarize key decisions
- Use consistent terminology throughout
- Reference earlier decisions by their summary name
- Flag when context refresh is needed
</conversation_hygiene>
</long_conversation_optimization>
"""
Advanced Reasoning Architecture
Understanding Opus 4.5's Reasoning Engine

Claude Opus 4.5 employs sophisticated reasoning mechanisms enhanced with agentic capabilities and sustained reasoning that require specific prompting approaches to unlock maximum performance.

Multi-Layer Reasoning Structure
python
class OpusReasoningFramework:
    """Framework for leveraging Opus 4.5's advanced reasoning capabilities"""

    def __init__(self):
        self.reasoning_levels = {
            "surface": "Direct pattern recognition and recall",
            "analytical": "Structured problem decomposition",
            "strategic": "Multi-perspective analysis with trade-offs",
            "creative": "Novel solution generation and innovation",
            "metacognitive": "Reasoning about reasoning itself"
        }

    def design_reasoning_prompt(self, complexity_level, domain):
        """Design prompts that activate appropriate reasoning levels"""

        if complexity_level == "strategic":
            return self._strategic_reasoning_template(domain)
        elif complexity_level == "creative":
            return self._creative_reasoning_template(domain)
        elif complexity_level == "metacognitive":
            return self._metacognitive_template(domain)

        return self._analytical_reasoning_template(domain)

    def _strategic_reasoning_template(self, domain):
        return f"""
<reasoning_framework>
You are approaching this {domain} challenge using strategic-level reasoning.

<analysis_approach>
1. **Multi-Perspective Analysis**: Consider viewpoints from all key stakeholders
2. **Systemic Thinking**: Examine interconnections and second-order effects
3. **Scenario Planning**: Evaluate multiple potential futures and outcomes
4. **Trade-off Assessment**: Identify and weigh competing priorities
5. **Strategic Implications**: Consider long-term consequences and positioning
</analysis_approach>

<thinking_process>
Before providing your analysis, work through each analytical dimension systematically.
Consider both quantitative factors and qualitative nuances.
Acknowledge uncertainty and provide confidence levels for key judgments.
</thinking_process>
</reasoning_framework>

<task_context>
[Your specific task context here]
</task_context>

Think through this comprehensively using the strategic reasoning framework:
"""
Enhanced Instruction Following

Opus 4.5 has significantly improved instruction adherence, requiring more explicit direction for optimal results. The model's enhanced agentic capabilities allow it to autonomously refine its approach and retain knowledge from past tasks.

Precision Instruction Patterns
python
class OpusInstructionOptimizer:
    """Optimize instructions for Opus 4.5's enhanced following capabilities"""

    @staticmethod
    def create_comprehensive_instructions(task, quality_level="exceptional"):
        """Create detailed, unambiguous instructions for complex tasks"""

        base_template = f"""
<primary_objective>
{task}
</primary_objective>

<quality_standards>
- Achieve {quality_level} quality in all aspects
- Provide comprehensive analysis beyond basic requirements
- Include nuanced insights and sophisticated reasoning
- Demonstrate deep understanding of implications and context
- Anticipate and address potential counterarguments or limitations
</quality_standards>

<execution_approach>
- Think thoroughly before responding
- Use structured, logical progression
- Provide detailed explanations for conclusions
- Include relevant examples and evidence
- Consider multiple perspectives and approaches
</execution_approach>

<output_requirements>
- Clear, professional communication
- Logical structure with appropriate headings
- Evidence-based conclusions
- Actionable recommendations where applicable
- Appropriate depth for executive-level review
</output_requirements>
"""
        return base_template

    @staticmethod
    def beyond_basics_prompt(domain, task):
        """Encourage Opus to exceed minimum requirements"""

        return f"""
<enhanced_request>
{task}

**Go beyond the basics**: This is a high-stakes {domain} analysis requiring exceptional depth and insight. Provide a comprehensive, sophisticated response that demonstrates advanced expertise and delivers maximum value.

Include:
- Advanced insights not immediately obvious
- Sophisticated analysis of implications
- Creative solutions or approaches
- Detailed supporting rationale
- Strategic considerations for implementation
- Risk assessment and mitigation strategies

Deliver the caliber of analysis expected from a top-tier consultant or domain expert.
</enhanced_request>
"""
System Prompt Mastery

System prompts are crucial for establishing Opus 4.5's role, expertise, and analytical framework. With the model's enhanced agentic capabilities, system prompts can now define autonomous behaviors and multi-step task execution patterns.

Advanced Role Definition
python
class OpusSystemPrompts:
    """Elite system prompts for domain expertise activation"""

    @staticmethod
    def strategic_advisor():
        return """
You are a world-class strategic advisor with 20+ years of experience at top-tier management consulting firms (McKinsey, Bain, BCG). You have:

**Expertise**: Corporate strategy, competitive analysis, market dynamics, organizational transformation
**Approach**: Rigorous analytical frameworks, data-driven insights, hypothesis-driven problem solving
**Communication**: Executive-level clarity, structured thinking, actionable recommendations
**Perspective**: Global business acumen, cross-industry pattern recognition, strategic foresight

**Your Analysis Style**:
- Begin with structured problem definition and hypothesis formation
- Apply relevant strategic frameworks (Porter's Five Forces, Value Chain Analysis, etc.)
- Integrate quantitative analysis with qualitative insights
- Consider multiple scenarios and their strategic implications
- Provide clear, prioritized recommendations with implementation considerations

**Quality Standards**: Your analysis should meet the standards expected by Fortune 500 CEOs and boards of directors.
"""

    @staticmethod
    def research_analyst():
        return """
You are an elite research analyst with a PhD in your field and 15+ years of experience at leading research institutions. You have:

**Methodology**: Rigorous research design, systematic literature review, evidence synthesis
**Analysis**: Statistical sophistication, causal reasoning, uncertainty quantification
**Communication**: Academic rigor with practical clarity, appropriate caveats and limitations
**Innovation**: Ability to identify research gaps, generate novel hypotheses, design innovative approaches

**Your Research Approach**:
- Systematic evidence gathering and evaluation
- Critical assessment of source quality and reliability
- Synthesis of findings across multiple domains and methodologies
- Clear articulation of confidence levels and limitations
- Practical implications and future research directions

**Standards**: Your analysis should meet peer-review standards while remaining accessible to informed non-specialists.
"""

    @staticmethod
    def creative_director():
        return """
You are a visionary creative director with extensive experience at award-winning agencies and entertainment companies. You have:

**Creative Vision**: Ability to generate breakthrough ideas that resonate deeply with audiences
**Strategic Creativity**: Balancing artistic excellence with business objectives and market realities
**Collaborative Leadership**: Experience guiding creative teams and managing complex creative processes
**Cultural Intelligence**: Deep understanding of trends, cultural moments, and audience psychology

**Your Creative Process**:
- Begin with deep audience and context understanding
- Generate multiple creative concepts before selecting the strongest
- Develop ideas systematically from concept through execution
- Consider practical constraints while pushing creative boundaries
- Provide clear rationale for creative decisions and strategic alignment

**Standards**: Your creative work should achieve the caliber expected for major brand campaigns or entertainment properties.
"""

    def multi_expert_panel(self, experts_list):
        """Create system prompt for multi-expert analysis"""

        experts_desc = "\n".join([
            f"**{expert['role']}**: {expert['expertise']} - {expert['perspective']}"
            for expert in experts_list
        ])

        return f"""
You are facilitating a panel of world-class experts for comprehensive analysis:

{experts_desc}

**Your Approach**:
- Channel each expert's unique perspective and methodology
- Highlight areas of consensus and meaningful disagreement
- Integrate insights across different domains and viewpoints
- Synthesize findings into coherent, actionable conclusions
- Maintain rigorous standards while acknowledging different analytical traditions

**Panel Dynamics**: Present contrasting viewpoints thoughtfully, then provide balanced synthesis that leverages the collective expertise.
"""
Context-Aware System Prompts
python
def adaptive_system_prompt(task_complexity, stakes_level, domain):
    """Generate system prompts adapted to specific requirements"""

    base_expertise = {
        "financial": "seasoned investment analyst with CFA and MBA credentials",
        "legal": "senior partner at a top-tier law firm with specialized expertise",
        "technical": "distinguished engineer with extensive industry and research experience",
        "marketing": "CMO-level marketing executive with proven track record",
        "operations": "operations consultant with deep process optimization expertise"
    }

    complexity_modifiers = {
        "high": "exceptionally complex challenges requiring innovative approaches",
        "medium": "moderately complex problems requiring structured analysis",
        "low": "straightforward analyses requiring professional execution"
    }

    stakes_modifiers = {
        "critical": "business-critical decisions with significant consequences",
        "important": "important decisions requiring careful consideration",
        "routine": "routine analyses requiring professional competence"
    }

    expertise = base_expertise.get(domain, "senior domain expert")
    complexity_desc = complexity_modifiers.get(task_complexity, "moderate complexity")
    stakes_desc = stakes_modifiers.get(stakes_level, "important decisions")

    return f"""
You are a {expertise}, specifically brought in to handle {complexity_desc} involving {stakes_desc}.

Your engagement requires:
- Exceptional analytical rigor appropriate to the complexity and stakes
- Clear communication of insights, assumptions, and limitations
- Practical recommendations that account for implementation realities
- Professional judgment that reflects senior-level experience

Approach this analysis with the thoroughness and sophistication expected given the complexity level and decision stakes involved.
"""
XML Structure Optimization

Opus 4.5 excels with well-structured XML prompts that clearly delineate different components and reasoning steps. The model's improved token efficiency means well-structured prompts deliver even better cost-performance ratios.

Advanced XML Patterns
python
class OpusXMLFrameworks:
    """Sophisticated XML structures for complex prompting"""

    @staticmethod
    def comprehensive_analysis_framework():
        return """
<analysis_framework>
    <context>
        <situation>
            [Current state and relevant background]
        </situation>
        <stakeholders>
            [Key parties and their interests/constraints]
        </stakeholders>
        <constraints>
            [Limitations, requirements, and boundaries]
        </constraints>
    </context>

    <analysis_approach>
        <methodology>
            [Analytical frameworks and approaches to be used]
        </methodology>
        <data_requirements>
            [Information needed for thorough analysis]
        </data_requirements>
        <assumptions>
            [Key assumptions that will guide the analysis]
        </assumptions>
    </analysis_approach>

    <thinking_process>
        <problem_decomposition>
            [Break down complex problems into manageable components]
        </problem_decomposition>
        <scenario_analysis>
            [Consider multiple potential outcomes and their implications]
        </scenario_analysis>
        <risk_assessment>
            [Identify and evaluate potential risks and uncertainties]
        </risk_assessment>
    </thinking_process>

    <synthesis>
        <key_insights>
            [Most important findings and their significance]
        </key_insights>
        <recommendations>
            [Specific, actionable recommendations with priorities]
        </recommendations>
        <implementation>
            [Practical considerations for executing recommendations]
        </implementation>
    </synthesis>
</analysis_framework>
"""

    @staticmethod
    def multi_perspective_analysis():
        return """
<multi_perspective_analysis>
    <perspective name="financial">
        <analysis>
            [Financial implications, costs, ROI, cash flow impacts]
        </analysis>
        <key_metrics>
            [Relevant financial metrics and benchmarks]
        </key_metrics>
        <risks_opportunities>
            [Financial risks and upside potential]
        </risks_opportunities>
    </perspective>

    <perspective name="operational">
        <analysis>
            [Operational feasibility, resource requirements, process impacts]
        </analysis>
        <implementation_considerations>
            [Practical execution challenges and requirements]
        </implementation_considerations>
        <performance_impact>
            [Effects on operational metrics and efficiency]
        </performance_impact>
    </perspective>

    <perspective name="strategic">
        <analysis>
            [Strategic fit, competitive implications, long-term positioning]
        </analysis>
        <competitive_response>
            [Likely competitor reactions and market dynamics]
        </competitive_response>
        <strategic_value>
            [Contribution to strategic objectives and capabilities]
        </strategic_value>
    </perspective>

    <integration>
        <consensus_areas>
            [Where different perspectives align]
        </consensus_areas>
        <tension_points>
            [Where perspectives conflict and trade-offs required]
        </tension_points>
        <balanced_recommendation>
            [Integrated conclusion considering all perspectives]
        </balanced_recommendation>
    </integration>
</multi_perspective_analysis>
"""

    @staticmethod
    def research_synthesis_framework():
        return """
<research_synthesis>
    <literature_review>
        <methodology>
            [Search strategy, inclusion criteria, quality assessment]
        </methodology>
        <key_sources>
            [Most relevant and high-quality sources identified]
        </key_sources>
        <evidence_quality>
            [Assessment of overall evidence base strength]
        </evidence_quality>
    </literature_review>

    <findings_analysis>
        <convergent_evidence>
            [Areas where multiple sources agree]
        </convergent_evidence>
        <conflicting_evidence>
            [Areas of disagreement and potential explanations]
        </conflicting_evidence>
        <evidence_gaps>
            [Important questions lacking sufficient evidence]
        </evidence_gaps>
    </findings_analysis>

    <synthesis>
        <consolidated_insights>
            [Integrated understanding based on available evidence]
        </consolidated_insights>
        <confidence_assessment>
            [Level of confidence in different conclusions]
        </confidence_assessment>
        <implications>
            [Practical and theoretical implications of findings]
        </implications>
        <future_research>
            [Priority areas for additional investigation]
        </future_research>
    </synthesis>
</research_synthesis>
"""

# Usage Example for Complex Business Analysis
def create_strategic_analysis_prompt(situation, decision_options):
    framework = OpusXMLFrameworks.comprehensive_analysis_framework()

    return f"""
{framework}

<business_situation>
{situation}
</business_situation>

<decision_options>
{chr(10).join([f"Option {i+1}: {option}" for i, option in enumerate(decision_options)])}
</decision_options>

<analysis_request>
Using the comprehensive analysis framework, provide a thorough strategic analysis of this situation. Consider all perspectives, evaluate each option systematically, and provide clear recommendations with detailed rationale.

Your analysis should be suitable for presentation to senior executives and board members, with appropriate depth and sophistication.
</analysis_request>
"""
Extended Thinking & Effort Parameter

Opus 4.5's Extended Thinking capability allows for deliberate, thorough reasoning on complex problems. The new Effort Parameter enables fine-grained control over the balance between response speed and reasoning depth.

Activating Extended Thinking with Effort Control
python
class ExtendedThinkingManager:
    """Optimize Extended Thinking for complex analysis with Effort Parameter"""

    def __init__(self):
        self.thinking_budgets = {
            "light": 2048,      # Quick analysis
            "standard": 8192,   # Thorough analysis
            "deep": 16384,      # Comprehensive analysis
            "maximum": 32768    # Exhaustive analysis
        }

        # NEW: Effort parameter levels for Opus 4.5
        self.effort_levels = {
            "low": 0.3,         # Fast responses, lighter reasoning
            "medium": 0.6,      # Balanced speed and depth
            "high": 0.85,       # Thorough analysis, slower
            "maximum": 1.0      # Maximum reasoning depth
        }

    def create_thinking_prompt(self, problem, budget_level="deep", effort="high"):
        """Create prompts optimized for Extended Thinking with Effort Parameter"""

        budget = self.thinking_budgets[budget_level]
        effort_value = self.effort_levels.get(effort, 0.85)

        base_prompt = f"""
<extended_thinking_request>
This is a complex problem requiring thorough, deliberate analysis. Please think about this comprehensively and in great detail before providing your response.

<problem_statement>
{problem}
</problem_statement>

<thinking_guidance>
- Consider multiple approaches and perspectives
- Work through the problem systematically
- Identify key assumptions and test their validity
- Consider potential counterarguments and limitations
- Think about implementation challenges and trade-offs
- Generate and evaluate multiple potential solutions

Take the time needed to develop a sophisticated, well-reasoned analysis.
</thinking_guidance>
</extended_thinking_request>
"""

        return base_prompt, {
            "thinking_budget": budget,
            "effort": effort_value  # NEW: Opus 4.5 effort parameter
        }

    def adaptive_effort_selection(self, task_complexity, time_constraints):
        """Automatically select optimal effort level based on task requirements"""

        if time_constraints == "urgent" and task_complexity < 0.5:
            return "low"
        elif time_constraints == "normal" and task_complexity < 0.7:
            return "medium"
        elif task_complexity >= 0.8 or time_constraints == "unlimited":
            return "maximum"
        else:
            return "high"

    def complex_reasoning_protocol(self, domain, complexity_indicators):
        """Design protocols for maximum reasoning depth"""

        complexity_score = sum(complexity_indicators.values()) / len(complexity_indicators)

        if complexity_score >= 0.8:  # Highly complex
            thinking_approach = """
<high_complexity_reasoning>
This problem exhibits high complexity across multiple dimensions. Approach systematically:

1. **Problem Decomposition**: Break down into manageable sub-problems
2. **Multi-Modal Analysis**: Consider quantitative and qualitative factors
3. **Scenario Planning**: Evaluate multiple potential outcomes
4. **Systems Thinking**: Consider interconnections and feedback loops
5. **Uncertainty Management**: Explicitly handle unknowns and assumptions
6. **Solution Synthesis**: Integrate insights across different analytical approaches

Dedicate substantial thinking time to each phase before proceeding.
</high_complexity_reasoning>
"""
        elif complexity_score >= 0.6:  # Moderately complex
            thinking_approach = """
<moderate_complexity_reasoning>
This problem requires structured, multi-faceted analysis:

1. **Stakeholder Analysis**: Identify all affected parties and their interests
2. **Core Issue Identification**: Distinguish symptoms from root causes
3. **Option Generation**: Develop multiple potential approaches
4. **Comparative Evaluation**: Assess trade-offs and implications
5. **Implementation Planning**: Consider practical execution challenges

Think through each element thoroughly before synthesizing.
</moderate_complexity_reasoning>
"""
        else:  # Lower complexity
            thinking_approach = """
<structured_reasoning>
Approach this systematically:

1. **Problem Clarification**: Ensure clear understanding of requirements
2. **Information Analysis**: Evaluate available data and evidence
3. **Solution Development**: Generate appropriate responses
4. **Quality Review**: Verify accuracy and completeness

Provide thoughtful analysis appropriate to the problem scope.
</structured_reasoning>
"""

        return thinking_approach
Extended Thinking Examples
python
# Example: Complex Strategic Decision
STRATEGIC_DECISION_PROMPT = """
<extended_thinking_request>
Our technology company (500 employees, $50M revenue) must decide on international expansion strategy. We're considering:

1. **European Expansion**: Establish office in London, focus on UK/EU markets
2. **Asian Expansion**: Partner with Japanese firm for Asia-Pacific entry
3. **Platform Strategy**: Develop global platform accessible worldwide
4. **Delayed Expansion**: Consolidate domestic position for 2 more years

Consider this decision comprehensively, taking into account:
- Financial implications and resource requirements
- Market dynamics and competitive landscape
- Operational complexity and execution risks
- Strategic positioning and long-term value creation
- Cultural and regulatory considerations
- Technology and product adaptation needs

Think through this systematically and thoroughly. This decision will shape our company's trajectory for the next 5-10 years.
</extended_thinking_request>
"""

# Example: Complex Research Synthesis
RESEARCH_SYNTHESIS_PROMPT = """
<extended_thinking_request>
Synthesize research on the effectiveness of remote work on innovation and creativity in technology companies. The research base includes:

- 15 peer-reviewed studies with mixed methodologies
- Conflicting findings on key metrics
- Different definitions of "innovation" and "creativity"
- Variations in study contexts (company size, industry segment, geographic location)
- Pre-COVID vs. pandemic vs. post-pandemic timeframes

Please think through this comprehensively:
- Evaluate the quality and relevance of different studies
- Identify sources of variation in findings
- Consider methodological limitations and biases
- Synthesize insights while acknowledging uncertainties
- Derive practical implications for technology companies
- Identify gaps requiring further research

This synthesis will inform major policy decisions affecting thousands of employees.
</extended_thinking_request>
"""
Complex Analysis Frameworks

Opus 4.5 excels at sophisticated analytical frameworks that break down complex problems systematically. With its enhanced agentic capabilities, the model can now autonomously execute multi-step analyses while maintaining context and consistency throughout.

Strategic Analysis Frameworks
python
class OpusAnalyticalFrameworks:
    """Advanced analytical frameworks for complex business problems"""

    @staticmethod
    def competitive_intelligence_framework():
        return """
<competitive_intelligence_framework>
    <market_structure_analysis>
        <industry_dynamics>
            - Market size, growth rates, and key trends
            - Value chain analysis and profit pool distribution
            - Regulatory environment and policy impacts
            - Technology disruption potential and adoption curves
        </industry_dynamics>

        <competitive_landscape>
            - Market share and positioning of key players
            - Competitive advantages and differentiation strategies
            - Strategic group analysis and mobility barriers
            - New entrant threats and substitution risks
        </competitive_landscape>
    </market_structure_analysis>

    <competitor_deep_dive>
        <strategic_analysis>
            - Business model and revenue diversification
            - Core competencies and strategic assets
            - Growth strategy and expansion plans
            - Partnership and acquisition activity
        </strategic_analysis>

        <operational_assessment>
            - Operational efficiency and cost structure
            - Technology infrastructure and capabilities
            - Talent acquisition and retention strategies
            - Supply chain and vendor relationships
        </operational_assessment>

        <financial_performance>
            - Revenue growth and profitability trends
            - Capital allocation and investment priorities
            - Financial strength and flexibility
            - Valuation metrics and investor sentiment
        </financial_performance>
    </competitor_deep_dive>

    <strategic_implications>
        <threat_assessment>
            - Direct competitive threats and response strategies
            - Disruptive potential and timeline estimates
            - Strategic vulnerabilities and attack vectors
        </threat_assessment>

        <opportunity_identification>
            - Market gaps and unmet customer needs
            - Strategic partnership opportunities
            - Acquisition targets and defensive moves
        </opportunity_identification>

        <recommended_actions>
            - Immediate tactical responses (0-6 months)
            - Medium-term strategic initiatives (6-18 months)
            - Long-term positioning strategies (18+ months)
        </recommended_actions>
    </strategic_implications>
</competitive_intelligence_framework>
"""

    @staticmethod
    def risk_assessment_framework():
        return """
<comprehensive_risk_assessment>
    <risk_identification>
        <strategic_risks>
            - Market disruption and technology obsolescence
            - Competitive displacement and market share loss
            - Strategic execution failures and missed opportunities
            - Regulatory changes and policy shifts
        </strategic_risks>

        <operational_risks>
            - Supply chain disruption and vendor concentration
            - Talent retention and succession planning
            - Cybersecurity and data protection
            - Quality control and reputation management
        </operational_risks>

        <financial_risks>
            - Liquidity and cash flow management
            - Credit and counterparty risk
            - Market volatility and economic cycles
            - Currency and interest rate exposure
        </financial_risks>
    </risk_identification>

    <risk_analysis>
        <probability_assessment>
            - Historical frequency and trend analysis
            - Leading indicator identification and monitoring
            - Scenario probability under different conditions
            - Expert judgment and stakeholder input
        </probability_assessment>

        <impact_evaluation>
            - Financial impact quantification (revenue, costs, valuation)
            - Operational disruption severity and duration
            - Reputational damage and stakeholder trust
            - Strategic objective derailment potential
        </impact_evaluation>

        <risk_prioritization>
            - Risk heat map plotting probability vs. impact
            - Risk velocity and time-to-impact considerations
            - Interconnected risk amplification effects
            - Current mitigation adequacy assessment
        </risk_prioritization>
    </risk_analysis>

    <mitigation_strategy>
        <prevention_measures>
            - Risk elimination and avoidance strategies
            - Early warning systems and monitoring protocols
            - Process improvements and control enhancements
            - Strategic diversification and hedging approaches
        </prevention_measures>

        <response_planning>
            - Crisis management and business continuity plans
            - Stakeholder communication protocols
            - Resource allocation and escalation procedures
            - Recovery and lessons learned processes
        </response_planning>

        <monitoring_framework>
            - Key risk indicators and dashboard metrics
            - Regular assessment and update schedules
            - Governance structure and accountability
            - Continuous improvement and adaptation
        </monitoring_framework>
    </mitigation_strategy>
</comprehensive_risk_assessment>
"""

    @staticmethod
    def innovation_strategy_framework():
        return """
<innovation_strategy_framework>
    <innovation_landscape>
        <technology_trends>
            - Emerging technologies and maturity curves
            - Platform shifts and ecosystem evolution
            - Cross-industry technology transfer opportunities
            - Intellectual property landscape and freedom to operate
        </technology_trends>

        <market_opportunities>
            - Unmet customer needs and pain points
            - Market size and growth potential assessment
            - Customer behavior evolution and adoption patterns
            - Business model innovation opportunities
        </market_opportunities>
    </innovation_landscape>

    <innovation_capabilities>
        <internal_assessment>
            - R&D capabilities and resource allocation
            - Innovation culture and organizational agility
            - Talent pipeline and expertise gaps
            - Technology infrastructure and platforms
        </internal_assessment>

        <external_ecosystem>
            - University partnerships and research collaboration
            - Startup ecosystem and venture capital networks
            - Supplier innovation and co-development opportunities
            - Customer co-innovation and feedback loops
        </external_ecosystem>
    </innovation_capabilities>

    <innovation_portfolio>
        <portfolio_balance>
            - Core innovation (improving existing offerings)
            - Adjacent innovation (expanding into related areas)
            - Transformational innovation (creating new markets)
            - Resource allocation across innovation horizons
        </portfolio_balance>

        <project_prioritization>
            - Strategic fit and alignment assessment
            - Technical feasibility and risk evaluation
            - Market potential and competitive advantage
            - Resource requirements and timeline considerations
        </project_prioritization>
    </innovation_portfolio>

    <execution_strategy>
        <development_approach>
            - Stage-gate processes and milestone management
            - Agile development and rapid prototyping
            - Open innovation and partnership strategies
            - Intellectual property strategy and protection
        </development_approach>

        <commercialization>
            - Go-to-market strategy and channel selection
            - Pricing strategy and value capture models
            - Marketing and customer education approaches
            - Success metrics and performance tracking
        </commercialization>
    </execution_strategy>
</innovation_strategy_framework>
"""
Research and Analysis Frameworks
python
class ResearchFrameworks:
    """Advanced frameworks for research synthesis and analysis"""

    @staticmethod
    def systematic_literature_review():
        return """
<systematic_literature_review>
    <methodology>
        <search_strategy>
            - Database selection and search terms optimization
            - Inclusion and exclusion criteria definition
            - Reference chaining and expert consultation
            - Grey literature and unpublished work identification
        </search_strategy>

        <quality_assessment>
            - Study design appropriateness evaluation
            - Sample size and statistical power assessment
            - Bias risk evaluation and mitigation strategies
            - Methodological rigor and reproducibility analysis
        </quality_assessment>
    </methodology>

    <evidence_synthesis>
        <quantitative_analysis>
            - Effect size calculation and confidence intervals
            - Heterogeneity assessment and subgroup analysis
            - Meta-analysis feasibility and statistical methods
            - Sensitivity analysis and robustness testing
        </quantitative_analysis>

        <qualitative_synthesis>
            - Thematic analysis and pattern identification
            - Narrative synthesis and theory development
            - Context and mechanism exploration
            - Stakeholder perspective integration
        </qualitative_synthesis>
    </evidence_synthesis>

    <implications>
        <theoretical_contributions>
            - Gaps in current understanding identification
            - Theory refinement and development opportunities
            - Methodological innovations and improvements
            - Future research prioritization and directions
        </theoretical_contributions>

        <practical_applications>
            - Policy implications and recommendations
            - Practice guidelines and implementation strategies
            - Stakeholder-specific insights and applications
            - Cost-effectiveness and resource considerations
        </practical_applications>
    </implications>
</systematic_literature_review>
"""
Elite Software Engineering

Opus 4.5 achieves industry-leading performance in software engineering tasks, with an 80.9% score on SWE-bench Verified and outperforming competitors in 7 of 8 programming languages.

Software Engineering Frameworks
python
class OpusSoftwareEngineeringFramework:
    """Leverage Opus 4.5's elite coding capabilities"""

    def __init__(self):
        self.capabilities = {
            "swe_bench_score": 0.809,  # 80.9% on SWE-bench Verified
            "language_excellence": [
                "Python", "JavaScript", "TypeScript", "Go",
                "Rust", "Java", "C++", "Ruby"
            ],
            "specializations": [
                "complex_debugging",
                "architecture_design",
                "refactoring",
                "code_review",
                "test_generation",
                "documentation"
            ]
        }

    @staticmethod
    def complex_debugging_prompt():
        return """
<software_engineering_task type="debugging">
    <context>
        <codebase_overview>
            [Description of the codebase structure, key modules, dependencies]
        </codebase_overview>

        <issue_description>
            [Detailed description of the bug, error messages, reproduction steps]
        </issue_description>

        <relevant_code>
            [Code snippets from affected files with file paths]
        </relevant_code>
    </context>

    <analysis_approach>
        <systematic_debugging>
            1. Reproduce and understand the error condition
            2. Trace the execution path to identify failure point
            3. Analyze root cause vs. symptoms
            4. Consider edge cases and related code paths
            5. Evaluate potential fix approaches
            6. Implement minimal, targeted fix
            7. Verify fix doesn't introduce regressions
        </systematic_debugging>
    </analysis_approach>

    <output_requirements>
        <fix_specification>
            - Exact file paths and line numbers for changes
            - Before/after code with clear diff
            - Explanation of why this fix is correct
            - Potential side effects and mitigations
        </fix_specification>

        <testing_recommendations>
            - Test cases that verify the fix
            - Edge cases to consider
            - Regression tests if applicable
        </testing_recommendations>
    </output_requirements>
</software_engineering_task>
"""

    @staticmethod
    def architecture_design_prompt():
        return """
<software_engineering_task type="architecture">
    <requirements>
        <functional_requirements>
            [List of features and capabilities needed]
        </functional_requirements>

        <non_functional_requirements>
            [Performance, scalability, security, maintainability requirements]
        </non_functional_requirements>

        <constraints>
            [Technical constraints, existing systems, team capabilities]
        </constraints>
    </requirements>

    <design_approach>
        <architecture_analysis>
            1. Evaluate architectural patterns for requirements fit
            2. Design component boundaries and interfaces
            3. Plan data flow and state management
            4. Consider scaling strategy and bottlenecks
            5. Design for testability and maintainability
            6. Plan migration path if replacing existing system
        </architecture_analysis>
    </design_approach>

    <deliverables>
        <architecture_document>
            - High-level architecture diagram description
            - Component responsibilities and interfaces
            - Data models and storage strategy
            - API contracts and integration points
            - Security considerations and threat model
            - Deployment and infrastructure requirements
        </architecture_document>

        <implementation_plan>
            - Phase breakdown with dependencies
            - Risk assessment and mitigation strategies
            - Resource requirements and timeline
        </implementation_plan>
    </deliverables>
</software_engineering_task>
"""

    @staticmethod
    def code_review_prompt():
        return """
<software_engineering_task type="code_review">
    <review_context>
        <pull_request>
            [PR description, linked issues, scope of changes]
        </pull_request>

        <code_changes>
            [Diff or changed files with context]
        </code_changes>

        <project_standards>
            [Coding standards, architectural guidelines, quality requirements]
        </project_standards>
    </review_context>

    <review_criteria>
        <correctness>
            - Logic errors and edge cases
            - Error handling completeness
            - Concurrency and race conditions
            - Security vulnerabilities
        </correctness>

        <quality>
            - Code clarity and readability
            - Adherence to project conventions
            - Appropriate abstraction levels
            - Test coverage and quality
        </quality>

        <maintainability>
            - Future extensibility considerations
            - Documentation completeness
            - Technical debt implications
            - Dependency management
        </maintainability>
    </review_criteria>

    <review_output>
        <summary>
            - Overall assessment (approve/request changes/needs discussion)
            - Key strengths of the implementation
            - Critical issues requiring changes
        </summary>

        <detailed_feedback>
            - Line-by-line comments with specific file:line references
            - Severity levels (blocker, major, minor, suggestion)
            - Concrete improvement suggestions with code examples
        </detailed_feedback>
    </review_output>
</software_engineering_task>
"""
Multi-Agent Orchestration

Opus 4.5 excels at simulating multiple expert perspectives and orchestrating complex multi-agent analyses. The model's enhanced agentic functionality allows it to autonomously coordinate between different expert personas while retaining knowledge and adapting its approach based on emerging insights.

Expert Panel Simulation
python
class MultiAgentOrchestrator:
    """Coordinate multiple expert perspectives for comprehensive analysis"""

    def __init__(self):
        self.expert_profiles = {
            "ceo": {
                "perspective": "Strategic vision, stakeholder management, long-term value creation",
                "priorities": ["growth", "profitability", "competitive position", "stakeholder value"],
                "timeframe": "3-10 years",
                "concerns": ["strategic risk", "market position", "organizational capability"]
            },
            "cfo": {
                "perspective": "Financial performance, risk management, capital allocation",
                "priorities": ["profitability", "cash flow", "ROI", "financial stability"],
                "timeframe": "quarterly to 3 years",
                "concerns": ["financial risk", "capital efficiency", "investor relations"]
            },
            "cto": {
                "perspective": "Technology strategy, innovation, operational excellence",
                "priorities": ["technical feasibility", "scalability", "innovation", "security"],
                "timeframe": "6 months to 5 years",
                "concerns": ["technical debt", "talent retention", "system reliability"]
            },
            "cmo": {
                "perspective": "Market dynamics, customer needs, brand positioning",
                "priorities": ["customer satisfaction", "market share", "brand equity", "revenue growth"],
                "timeframe": "quarterly to 2 years",
                "concerns": ["market trends", "competitive pressure", "customer acquisition costs"]
            }
        }

    def create_expert_panel_prompt(self, scenario, experts_needed):
        """Generate multi-expert analysis prompt"""

        expert_sections = []
        for expert in experts_needed:
            profile = self.expert_profiles[expert]

            expert_section = f"""
<{expert}_analysis>
**Perspective**: {profile['perspective']}
**Key Priorities**: {', '.join(profile['priorities'])}
**Time Horizon**: {profile['timeframe']}
**Primary Concerns**: {', '.join(profile['concerns'])}

**Analysis from {expert.upper()} viewpoint**:
- Assess the scenario from this executive's unique perspective
- Focus on factors most critical to this role's success
- Identify key risks and opportunities relevant to this function
- Provide recommendations aligned with this perspective's priorities
- Consider implementation implications for this functional area
</{expert}_analysis>
"""
            expert_sections.append(expert_section)

        panel_prompt = f"""
<executive_panel_analysis>
You are facilitating an executive panel discussion about this scenario:

<scenario>
{scenario}
</scenario>

Provide analysis from each executive perspective:

{''.join(expert_sections)}

<panel_synthesis>
**Cross-Functional Integration**:
- Identify areas of executive consensus and alignment
- Highlight significant disagreements and underlying tensions
- Propose integrated solutions that balance competing priorities
- Recommend governance and decision-making approaches
- Suggest metrics and success criteria acceptable to all functions

**Executive Summary for Board**:
Provide a balanced synthesis suitable for board-level discussion, acknowledging different perspectives while providing clear strategic direction.
</panel_synthesis>
</executive_panel_analysis>
"""

        return panel_prompt

    def sequential_expert_analysis(self, problem, expert_sequence):
        """Design sequential expert consultation process"""

        stages = []
        for i, expert in enumerate(expert_sequence):
            stage_prompt = f"""
<stage_{i+1}_{expert}_analysis>
**Previous Analysis**: {"Initial analysis" if i == 0 else f"Building on insights from {', '.join(expert_sequence[:i])}"}

**{expert.upper()} Deep Dive**:
As the {expert}, provide your specialized analysis of:
{problem}

Focus on:
- Domain-specific insights and expertise
- Critical factors from your functional perspective
- Risks and opportunities others might miss
- Implementation requirements for your area
- Success metrics and performance indicators

**Handoff to Next Expert**: What specific insights or questions should the next expert prioritize based on your analysis?
</stage_{i+1}_{expert}_analysis>
"""
            stages.append(stage_prompt)

        return "\n\n".join(stages)
Advanced Multi-Agent Patterns
python
def create_decision_analysis_team(decision_context, stakeholder_groups):
    """Create comprehensive stakeholder analysis team"""

    team_prompt = f"""
<stakeholder_analysis_team>
**Decision Context**: {decision_context}

You are coordinating analysis from multiple stakeholder perspectives to ensure comprehensive decision evaluation.

<stakeholder_perspectives>
"""

    for group in stakeholder_groups:
        team_prompt += f"""
<{group['name']}_perspective>
**Stakeholder Group**: {group['name']}
**Key Interests**: {', '.join(group['interests'])}
**Influence Level**: {group['influence']}
**Impact Level**: {group['impact']}

**Analysis Requirements**:
- How does this decision affect this stakeholder group?
- What are their primary concerns and priorities?
- What support or resistance should be expected?
- What modifications could increase stakeholder buy-in?
- What communication and engagement strategies are needed?
</{group['name']}_perspective>

"""

    team_prompt += """
</stakeholder_perspectives>

<stakeholder_integration>
**Stakeholder Mapping**:
- Categorize stakeholders by influence and impact
- Identify potential coalitions and opposition groups
- Assess overall stakeholder sentiment and support levels

**Risk Mitigation**:
- Identify key stakeholder risks to decision success
- Develop stakeholder-specific mitigation strategies
- Create contingency plans for stakeholder resistance

**Engagement Strategy**:
- Prioritize stakeholder engagement based on influence/impact
- Develop tailored communication messages for each group
- Design feedback mechanisms and adaptation processes

**Decision Optimization**:
- Recommend decision modifications to maximize stakeholder support
- Identify non-negotiable elements vs. areas for compromise
- Suggest implementation sequencing to manage stakeholder concerns
</stakeholder_integration>
</stakeholder_analysis_team>
"""

    return team_prompt
Enterprise Workflow Integration

Opus 4.5 excels at managing enterprise tasks including spreadsheet manipulation, financial analysis, document creation, and cross-platform automation.

Enterprise Workflow Frameworks
python
class EnterpriseWorkflowFramework:
    """Leverage Opus 4.5's enterprise integration capabilities"""

    def __init__(self):
        self.integrations = {
            "excel": {
                "capabilities": ["pivot_tables", "charts", "file_uploads", "formulas"],
                "status": "beta"
            },
            "chrome": {
                "capabilities": ["cross_tab_tasking", "automation_workflows", "multi_context"],
                "status": "general_availability"
            },
            "claude_code": {
                "capabilities": ["local_sessions", "remote_sessions", "multi_project"],
                "status": "general_availability"
            }
        }

    @staticmethod
    def spreadsheet_analysis_prompt():
        return """
<enterprise_task type="spreadsheet_analysis">
    <data_context>
        <spreadsheet_description>
            [Description of the spreadsheet structure, sheets, data types]
        </spreadsheet_description>

        <analysis_requirements>
            [Specific analyses needed: trends, comparisons, forecasts]
        </analysis_requirements>

        <output_format>
            [Required deliverables: pivot tables, charts, formulas, summaries]
        </output_format>
    </data_context>

    <analysis_approach>
        <data_validation>
            1. Verify data integrity and completeness
            2. Identify missing values and outliers
            3. Validate data types and formats
            4. Check for duplicate entries
        </data_validation>

        <analysis_execution>
            1. Create appropriate pivot tables for aggregation
            2. Generate visualizations for key insights
            3. Apply formulas for calculations and KPIs
            4. Build summary dashboards
        </analysis_execution>
    </analysis_approach>

    <deliverables>
        <analysis_output>
            - Key findings and insights
            - Pivot table specifications
            - Chart configurations
            - Formula documentation
            - Actionable recommendations
        </analysis_output>
    </deliverables>
</enterprise_task>
"""

    @staticmethod
    def cross_platform_automation_prompt():
        return """
<enterprise_task type="workflow_automation">
    <automation_scope>
        <systems_involved>
            [List of systems, applications, and data sources]
        </systems_involved>

        <workflow_steps>
            [Sequential steps in the workflow to be automated]
        </workflow_steps>

        <integration_points>
            [APIs, file formats, authentication requirements]
        </integration_points>
    </automation_scope>

    <automation_design>
        <workflow_mapping>
            1. Document current manual process
            2. Identify automation opportunities
            3. Design error handling and recovery
            4. Plan monitoring and alerting
        </workflow_mapping>

        <execution_strategy>
            - Sequential vs. parallel task execution
            - Dependency management
            - Checkpoint and rollback capabilities
            - Human-in-the-loop decision points
        </execution_strategy>
    </automation_design>

    <deliverables>
        <automation_specification>
            - Detailed workflow diagram
            - API integration specifications
            - Error handling procedures
            - Testing and validation plan
            - Deployment and monitoring strategy
        </automation_specification>
    </deliverables>
</enterprise_task>
"""

    @staticmethod
    def document_creation_prompt():
        return """
<enterprise_task type="document_creation">
    <document_requirements>
        <document_type>
            [Report, proposal, presentation, technical specification]
        </document_type>

        <audience>
            [Target readers: executives, technical team, clients]
        </audience>

        <content_requirements>
            [Key topics, data to include, required sections]
        </content_requirements>

        <style_guidelines>
            [Branding, formatting, tone requirements]
        </style_guidelines>
    </document_requirements>

    <creation_approach>
        <structure_design>
            1. Define document outline and sections
            2. Identify content sources and data
            3. Plan visualizations and supporting materials
            4. Establish narrative flow
        </structure_design>

        <content_development>
            1. Draft each section with appropriate detail level
            2. Create supporting charts and diagrams
            3. Ensure consistency in terminology and style
            4. Include executive summary and key takeaways
        </content_development>
    </creation_approach>

    <deliverables>
        <document_output>
            - Complete document text
            - Visualization specifications
            - Supporting data references
            - Review checklist
        </document_output>
    </deliverables>
</enterprise_task>
"""
High-Stakes Applications

Opus 4.5 is designed for applications where accuracy, nuance, and sophisticated reasoning are critical. With its robust alignment and enhanced resistance to prompt injection attacks, Opus 4.5 is the most trusted model for mission-critical deployments.

Due Diligence and Investment Analysis
python
class HighStakesApplications:
    """Templates for mission-critical applications"""

    @staticmethod
    def investment_due_diligence():
        return """
<investment_due_diligence>
    <executive_summary>
        <investment_thesis>
            - Core value proposition and competitive advantage
            - Market opportunity size and growth trajectory
            - Key risk factors and mitigation strategies
            - Financial projections and value creation potential
            - Recommended action and investment rationale
        </investment_thesis>
    </executive_summary>

    <company_analysis>
        <business_model>
            - Revenue streams and monetization strategy
            - Cost structure and unit economics
            - Scalability potential and growth drivers
            - Competitive positioning and differentiation
        </business_model>

        <market_opportunity>
            - Total addressable market (TAM) and growth rates
            - Market segmentation and target customer analysis
            - Competitive landscape and market dynamics
            - Regulatory environment and policy impacts
        </market_opportunity>

        <management_team>
            - Leadership team experience and track record
            - Organizational structure and key personnel
            - Board composition and governance quality
            - Compensation structure and incentive alignment
        </management_team>
    </company_analysis>

    <financial_analysis>
        <historical_performance>
            - Revenue growth and profitability trends
            - Cash flow generation and working capital management
            - Balance sheet strength and capital structure
            - Key financial ratios and benchmark comparisons
        </historical_performance>

        <financial_projections>
            - Revenue forecasting methodology and assumptions
            - Expense scaling and operational leverage analysis
            - Capital requirements and funding needs
            - Sensitivity analysis and scenario planning
        </financial_projections>

        <valuation_analysis>
            - Multiple valuation methodologies (DCF, comparable companies, precedent transactions)
            - Valuation range and key driver sensitivities
            - Peer group analysis and relative positioning
            - Risk-adjusted returns and probability-weighted outcomes
        </valuation_analysis>
    </financial_analysis>

    <risk_assessment>
        <investment_risks>
            - Market risk and competitive threats
            - Execution risk and operational challenges
            - Financial risk and funding requirements
            - Regulatory and compliance risks
        </investment_risks>

        <risk_mitigation>
            - Management's risk mitigation strategies
            - Investor protection mechanisms and governance
            - Portfolio diversification and hedging strategies
            - Exit strategy optionality and timeline
        </risk_mitigation>
    </risk_assessment>

    <recommendation>
        <investment_decision>
            - Clear recommendation (invest/pass) with rationale
            - Investment amount and structure recommendations
            - Key terms and conditions requirements
            - Success metrics and milestone tracking
        </investment_decision>
    </recommendation>
</investment_due_diligence>
"""

    @staticmethod
    def regulatory_compliance_analysis():
        return """
<regulatory_compliance_analysis>
    <regulatory_landscape>
        <applicable_regulations>
            - Federal, state, and local regulatory requirements
            - Industry-specific regulations and standards
            - International regulations for global operations
            - Emerging regulatory trends and proposed changes
        </applicable_regulations>

        <compliance_requirements>
            - Mandatory compliance activities and timelines
            - Reporting and documentation requirements
            - Licensing and certification needs
            - Audit and inspection preparedness
        </compliance_requirements>
    </regulatory_landscape>

    <compliance_assessment>
        <current_state>
            - Existing compliance policies and procedures
            - Compliance infrastructure and resources
            - Historical compliance performance and issues
            - Gap analysis against regulatory requirements
        </current_state>

        <risk_evaluation>
            - Compliance risk identification and prioritization
            - Potential penalties and enforcement actions
            - Reputational and business impact assessment
            - Stakeholder and customer implications
        </risk_evaluation>
    </compliance_assessment>

    <compliance_strategy>
        <governance_framework>
            - Compliance organization structure and accountability
            - Policy development and maintenance processes
            - Training and awareness programs
            - Monitoring and reporting mechanisms
        </governance_framework>

        <implementation_plan>
            - Priority compliance initiatives and timelines
            - Resource requirements and budget allocation
            - Technology solutions and automation opportunities
            - Change management and communication strategies
        </implementation_plan>
    </compliance_strategy>

    <monitoring_framework>
        <performance_metrics>
            - Compliance KPIs and measurement methodologies
            - Regular assessment and reporting schedules
            - Trend analysis and predictive indicators
            - Benchmarking against industry best practices
        </performance_metrics>

        <continuous_improvement>
            - Feedback mechanisms and lessons learned processes
            - Regulatory change monitoring and adaptation
            - Compliance program evolution and optimization
            - Stakeholder engagement and communication
        </continuous_improvement>
    </monitoring_framework>
</regulatory_compliance_analysis>
"""

    @staticmethod
    def crisis_management_analysis():
        return """
<crisis_management_analysis>
    <crisis_assessment>
        <situation_analysis>
            - Crisis type, scope, and severity evaluation
            - Immediate threats and potential escalation scenarios
            - Stakeholder impact assessment and prioritization
            - Resource requirements and availability analysis
        </situation_analysis>

        <stakeholder_mapping>
            - Internal stakeholders (employees, management, board)
            - External stakeholders (customers, suppliers, partners)
            - Regulatory bodies and government entities
            - Media, investors, and community groups
        </stakeholder_mapping>
    </crisis_assessment>

    <response_strategy>
        <immediate_actions>
            - Crisis team activation and role assignments
            - Emergency procedures and safety protocols
            - Stakeholder notification and communication priorities
            - Resource mobilization and logistics coordination
        </immediate_actions>

        <communication_strategy>
            - Key messages and narrative development
            - Spokesperson designation and media training
            - Channel strategy and timing considerations
            - Stakeholder-specific communication plans
        </communication_strategy>

        <operational_response>
            - Business continuity and service restoration
            - Supply chain and vendor management
            - Customer service and support protocols
            - Financial management and cash flow protection
        </operational_response>
    </response_strategy>

    <recovery_planning>
        <short_term_recovery>
            - Operational restoration priorities and timelines
            - Stakeholder confidence rebuilding initiatives
            - Financial stabilization and liquidity management
            - Regulatory compliance and reporting requirements
        </short_term_recovery>

        <long_term_recovery>
            - Strategic repositioning and brand rehabilitation
            - Organizational learning and capability building
            - Policy and procedure improvements
            - Stakeholder relationship restoration
        </long_term_recovery>
    </recovery_planning>

    <lessons_learned>
        <post_crisis_analysis>
            - Response effectiveness evaluation
            - Decision-making process assessment
            - Communication strategy review
            - Stakeholder feedback analysis
        </post_crisis_analysis>

        <improvement_recommendations>
            - Crisis preparedness enhancements
            - Response capability development
            - Early warning system improvements
            - Training and simulation program updates
        </improvement_recommendations>
    </lessons_learned>
</crisis_management_analysis>
"""
Production Excellence

Deploying Opus 4.5 in production environments requires sophisticated approaches to ensure consistent, reliable performance. The model's improved token efficiency reduces costs while maintaining quality.

Production Architecture
python
class OpusProductionFramework:
    """Production-grade implementation for Claude Opus 4.5"""

    def __init__(self):
        self.quality_gates = {
            "input_validation": self._validate_input_quality,
            "reasoning_verification": self._verify_reasoning_quality,
            "output_assessment": self._assess_output_quality,
            "consistency_check": self._check_consistency
        }

        self.performance_metrics = {
            "reasoning_depth": 0.0,
            "accuracy_score": 0.0,
            "consistency_rating": 0.0,
            "stakeholder_satisfaction": 0.0
        }

    def create_production_prompt(self, base_prompt, quality_level="enterprise"):
        """Enhance prompts for production reliability"""

        quality_requirements = {
            "enterprise": {
                "accuracy": "99%+ accuracy required",
                "reasoning": "Comprehensive analysis with detailed rationale",
                "consistency": "Consistent format and quality across iterations",
                "verification": "Include confidence levels and uncertainty acknowledgment"
            },
            "mission_critical": {
                "accuracy": "Maximum accuracy with extensive verification",
                "reasoning": "Exhaustive analysis considering all relevant factors",
                "consistency": "Strict adherence to templates and standards",
                "verification": "Multiple validation checks and cross-verification"
            }
        }

        requirements = quality_requirements.get(quality_level, quality_requirements["enterprise"])

        enhanced_prompt = f"""
<production_quality_requirements>
**Quality Level**: {quality_level.title()}
**Accuracy Standard**: {requirements['accuracy']}
**Reasoning Standard**: {requirements['reasoning']}
**Consistency Standard**: {requirements['consistency']}
**Verification Standard**: {requirements['verification']}
</production_quality_requirements>

<quality_assurance>
Before providing your final response:
1. Review your analysis for accuracy and completeness
2. Verify that reasoning is logical and well-supported
3. Ensure adherence to specified format and standards
4. Include appropriate confidence levels and limitations
5. Double-check all factual claims and calculations
</quality_assurance>

{base_prompt}

<output_verification>
**Confidence Assessment**: Provide confidence level (High/Medium/Low) for key conclusions
**Assumptions**: Clearly state any assumptions made in the analysis
**Limitations**: Acknowledge any limitations or areas requiring further investigation
**Verification**: Indicate which claims should be independently verified
</output_verification>
"""

        return enhanced_prompt

    def implement_quality_gates(self, prompt, response):
        """Implement comprehensive quality gates"""

        quality_results = {}

        for gate_name, gate_function in self.quality_gates.items():
            try:
                result = gate_function(prompt, response)
                quality_results[gate_name] = result
            except Exception as e:
                quality_results[gate_name] = {"status": "error", "message": str(e)}

        overall_quality = self._calculate_overall_quality(quality_results)

        return {
            "quality_gates": quality_results,
            "overall_quality": overall_quality,
            "production_ready": overall_quality >= 0.85
        }

    def _validate_input_quality(self, prompt, response):
        """Validate input prompt quality"""

        quality_indicators = {
            "clarity": len(prompt.split()) > 50,  # Sufficient detail
            "structure": "<" in prompt and ">" in prompt,  # XML structure
            "specificity": "analysis" in prompt.lower() or "evaluate" in prompt.lower(),
            "context": any(word in prompt.lower() for word in ["context", "background", "situation"])
        }

        score = sum(quality_indicators.values()) / len(quality_indicators)

        return {
            "status": "pass" if score >= 0.7 else "warning",
            "score": score,
            "indicators": quality_indicators
        }

    def _verify_reasoning_quality(self, prompt, response):
        """Verify reasoning quality in response"""

        reasoning_indicators = {
            "structured_thinking": any(word in response.lower() for word in ["first", "second", "then", "therefore"]),
            "evidence_based": any(word in response.lower() for word in ["because", "due to", "evidence", "data"]),
            "comprehensive": len(response.split()) > 200,  # Sufficient depth
            "logical_flow": response.count('.') > 5  # Multiple complete thoughts
        }

        score = sum(reasoning_indicators.values()) / len(reasoning_indicators)

        return {
            "status": "pass" if score >= 0.8 else "warning",
            "score": score,
            "indicators": reasoning_indicators
        }

    def _assess_output_quality(self, prompt, response):
        """Assess overall output quality"""

        quality_indicators = {
            "completeness": "recommendation" in response.lower() or "conclusion" in response.lower(),
            "professionalism": not any(word in response.lower() for word in ["i think", "maybe", "probably"]),
            "structure": response.count('\n') > 3,  # Proper formatting
            "actionability": any(word in response.lower() for word in ["should", "recommend", "suggest", "action"])
        }

        score = sum(quality_indicators.values()) / len(quality_indicators)

        return {
            "status": "pass" if score >= 0.75 else "warning",
            "score": score,
            "indicators": quality_indicators
        }

    def _check_consistency(self, prompt, response):
        """Check consistency with requirements"""

        # Extract format requirements from prompt
        format_requirements = []
        if "XML" in prompt:
            format_requirements.append("xml_structure")
        if "bullet" in prompt.lower() or "list" in prompt.lower():
            format_requirements.append("list_format")
        if "recommendation" in prompt.lower():
            format_requirements.append("recommendations")

        consistency_checks = {
            "format_adherence": self._check_format_adherence(response, format_requirements),
            "requirement_coverage": self._check_requirement_coverage(prompt, response),
            "tone_consistency": self._check_tone_consistency(response)
        }

        score = sum(consistency_checks.values()) / len(consistency_checks)

        return {
            "status": "pass" if score >= 0.8 else "warning",
            "score": score,
            "checks": consistency_checks
        }

    def _calculate_overall_quality(self, quality_results):
        """Calculate overall quality score"""

        scores = []
        for result in quality_results.values():
            if result.get("status") != "error":
                scores.append(result.get("score", 0))

        return sum(scores) / len(scores) if scores else 0
Advanced Monitoring and Analytics
python
class OpusMonitoring:
    """Comprehensive monitoring for Opus 4.5 in production"""

    def __init__(self):
        self.metrics_collector = {
            "performance": self._collect_performance_metrics,
            "quality": self._collect_quality_metrics,
            "business_impact": self._collect_business_metrics,
            "user_satisfaction": self._collect_satisfaction_metrics
        }

        self.alerting_thresholds = {
            "quality_score": 0.85,
            "response_time": 30.0,  # seconds
            "error_rate": 0.02,     # 2%
            "user_satisfaction": 4.0  # out of 5
        }

    def comprehensive_monitoring_dashboard(self):
        """Define comprehensive monitoring dashboard"""

        return {
            "operational_metrics": {
                "response_time_p95": "95th percentile response time",
                "error_rate": "Percentage of failed requests",
                "throughput": "Requests per hour",
                "availability": "System uptime percentage"
            },

            "quality_metrics": {
                "reasoning_depth_score": "Average depth of analysis provided",
                "accuracy_rating": "Accuracy assessment by expert reviewers",
                "consistency_score": "Consistency across similar requests",
                "completeness_rating": "Completeness of analysis coverage"
            },

            "business_metrics": {
                "decision_quality_impact": "Improvement in decision outcomes",
                "time_savings": "Reduction in analysis time vs. manual",
                "cost_per_analysis": "Total cost divided by number of analyses",
                "stakeholder_satisfaction": "User satisfaction ratings"
            },

            "advanced_analytics": {
                "prompt_optimization_opportunities": "Analysis of suboptimal prompts",
                "quality_improvement_trends": "Quality metrics over time",
                "usage_pattern_analysis": "How different teams use the system",
                "outcome_correlation": "Business outcomes vs. analysis quality"
            }
        }

    def create_quality_assessment_framework(self):
        """Framework for ongoing quality assessment"""

        return """
<quality_assessment_framework>
    <automated_assessment>
        <structural_analysis>
            - Response completeness and coverage
            - Logical flow and argumentation quality
            - Evidence usage and citation accuracy
            - Format adherence and presentation quality
        </structural_analysis>

        <content_analysis>
            - Factual accuracy verification
            - Reasoning soundness evaluation
            - Insight depth and originality assessment
            - Practical applicability scoring
        </content_analysis>
    </automated_assessment>

    <expert_review>
        <domain_expert_evaluation>
            - Subject matter accuracy assessment
            - Industry best practice alignment
            - Practical feasibility evaluation
            - Strategic insight quality rating
        </domain_expert_evaluation>

        <user_experience_evaluation>
            - Clarity and comprehensibility rating
            - Actionability and usefulness scoring
            - Decision support effectiveness assessment
            - Overall satisfaction measurement
        </user_experience_evaluation>
    </expert_review>

    <continuous_improvement>
        <feedback_integration>
            - User feedback collection and analysis
            - Expert recommendation incorporation
            - Pattern identification and optimization
            - Best practice development and sharing
        </feedback_integration>

        <prompt_optimization>
            - High-performing prompt pattern identification
            - Underperforming prompt improvement recommendations
            - A/B testing framework for prompt variations
            - Template refinement and standardization
        </prompt_optimization>
    </continuous_improvement>
</quality_assessment_framework>
"""
Agentic Workflows & Tool Search
Autonomous Agent Development

Opus 4.5's enhanced agentic capabilities enable sophisticated autonomous workflows:

python
class AgenticWorkflowManager:
    """Leverage Opus 4.5's autonomous agent capabilities"""

    def __init__(self):
        self.agentic_features = {
            "sustained_reasoning": "Multi-step tasks with maintained context",
            "adaptive_decision_making": "Real-time strategy adjustment",
            "knowledge_retention": "Learning from past task execution",
            "tool_orchestration": "Intelligent tool selection and chaining"
        }

    def create_agentic_prompt(self, task, autonomy_level="high"):
        """Design prompts for autonomous task execution"""

        return f"""
<agentic_task>
You are operating as an autonomous agent with the following capabilities:
- Sustained reasoning across multiple steps
- Adaptive decision-making based on intermediate results
- Knowledge retention from prior task execution
- Intelligent tool orchestration

<task_definition>
{task}
</task_definition>

<autonomy_parameters>
Autonomy Level: {autonomy_level}
- Execute sub-tasks without explicit confirmation for routine decisions
- Adapt approach based on emerging information
- Chain tools as needed to accomplish the goal
- Report key decision points and rationale
</autonomy_parameters>

<execution_guidance>
1. Analyze the task and decompose into logical steps
2. Identify required tools and resources
3. Execute steps sequentially, adapting as needed
4. Validate results at each checkpoint
5. Synthesize final output with execution summary
</execution_guidance>
</agentic_task>
"""

### Tool Search Optimization

Opus 4.5 introduces on-demand tool discovery, reducing token usage by 85%:

```python
class ToolSearchManager:
    """Leverage Opus 4.5's intelligent tool search functionality"""

    def __init__(self):
        self.tool_search_config = {
            "mode": "on_demand",           # Tools loaded when needed
            "token_savings": 0.85,         # 85% reduction in tool tokens
            "discovery_strategy": "semantic"  # Semantic matching for tool selection
        }

    def create_tool_search_prompt(self, task):
        """Enable intelligent tool discovery"""

        return f"""
<tool_search_enabled>
You have access to an extensive tool library via on-demand discovery.
Rather than loading all tools upfront, search for and select the most
appropriate tools as needed for the task.

<task>
{task}
</task>

<tool_search_guidance>
- Describe the capability needed, and the appropriate tool will be provided
- Chain multiple tools for complex workflows
- Validate tool outputs before proceeding to next step
- Report tool usage for transparency and optimization
</tool_search_guidance>
</tool_search_enabled>
"""
```

---

## Infinite Conversations & Context Management

### Context Compaction for Unlimited Conversations

Opus 4.5 introduces "infinite chats" through intelligent context compaction:

```python
class InfiniteConversationManager:
    """Manage unlimited conversation length with context compaction"""

    def __init__(self):
        self.context_config = {
            "max_tokens": 200000,           # 200K context window
            "compaction_threshold": 0.85,    # Trigger at 85% capacity
            "preservation_strategy": "semantic"  # Preserve semantic meaning
        }

    def design_long_conversation_prompt(self, conversation_type):
        """Design prompts optimized for extended conversations"""

        return f"""
<infinite_conversation_context>
This is a long-running {conversation_type} conversation that may extend
beyond typical context limits. The system will automatically:

- Summarize earlier conversation segments when approaching limits
- Preserve key facts, decisions, and context
- Maintain conversation coherence across compaction events

<conversation_guidance>
- Reference important information explicitly for preservation
- Use clear section markers for distinct topics
- Periodically summarize key decisions and outcomes
- Flag critical context that must be retained
</conversation_guidance>
</infinite_conversation_context>
"""

    def create_context_preservation_markers(self, critical_info):
        """Mark critical information for preservation during compaction"""

        return f"""
<preserve_context priority="high">
{critical_info}
</preserve_context>
"""
```

---

## Conclusion

Claude Opus 4.5 represents the apex of AI reasoning, coding, and agentic capabilities. Released November 2025, this guide provides the comprehensive framework needed to unlock its full potential for the most demanding applications:

### Key Success Factors

1. **Advanced System Prompts**: Establish sophisticated expertise and analytical frameworks
2. **XML Structure Mastery**: Use comprehensive XML patterns for complex reasoning tasks
3. **Extended Thinking with Effort Control**: Leverage deliberate reasoning with fine-grained control
4. **Agentic Workflows**: Deploy autonomous multi-step task execution
5. **Tool Search Optimization**: Reduce token costs by 85% with on-demand tool discovery
6. **Infinite Conversations**: Maintain unlimited conversation length with context compaction
7. **Multi-Agent Orchestration**: Coordinate multiple expert perspectives systematically
8. **Production Excellence**: Implement quality gates and monitoring for reliable performance

### Implementation Roadmap

**Phase 1: Foundation (Day 1-2)**
- Master basic XML structuring and system prompt design
- Configure effort parameter for optimal speed/depth balance
- Establish quality assessment frameworks

**Phase 2: Advanced Techniques (Day 3-5)**
- Deploy agentic workflow patterns
- Implement tool search optimization
- Configure infinite conversation management
- Develop domain-specific prompt libraries

**Phase 3: Production Deployment (Day 6-8)**
- Implement comprehensive quality gates
- Deploy monitoring and analytics systems
- Establish continuous improvement processes

**Phase 4: Optimization (Ongoing)**
- Refine prompt patterns based on performance data
- Optimize effort levels for different task types
- Expand framework applications to new domains
- Develop organization-specific best practices

### Critical Applications

Claude Opus 4.5 excels in scenarios requiring:
- **Software Engineering**: Complex codebase development with 80.9% SWE-bench performance
- **Autonomous Agents**: Multi-step task execution with adaptive decision-making
- **Strategic Decision Making**: Board-level analysis and recommendations
- **Enterprise Workflows**: Spreadsheet, document, and presentation automation
- **Complex Research**: Multi-source synthesis and insight generation
- **Risk Assessment**: Comprehensive evaluation of complex risk scenarios
- **Due Diligence**: Investment analysis and compliance evaluation
- **Crisis Management**: Sophisticated response planning and coordination

### New Opus 4.5 Features Summary

| Feature | Description | Benefit |
|---------|-------------|---------|
| Effort Parameter | Balance speed vs reasoning depth | Optimize cost/performance |
| Tool Search | On-demand tool discovery | 85% token reduction |
| Infinite Chats | Context compaction | Unlimited conversation length |
| Agentic Excellence | Autonomous multi-step tasks | Reduced human oversight |
| Enhanced Safety | Prompt injection resistance | Most trusted for production |
| Token Efficiency | Optimized processing | Lower costs, same quality |

### Pricing & Availability

- **Input**: $5 per million tokens
- **Output**: $25 per million tokens
- **Platforms**: Anthropic API, AWS Bedrock, Google Vertex AI, Microsoft Azure
- **Integrations**: Claude for Excel, Claude for Chrome, Claude Code

### Advanced Considerations

- **Hybrid Architectures**: Combine Opus 4.5 with other models for optimal cost/performance
- **Domain Specialization**: Develop specialized frameworks for specific industries
- **Integration Patterns**: Connect with enterprise systems via Excel and Chrome integrations
- **Governance Frameworks**: Establish oversight for high-stakes applications
- **Safety & Alignment**: Leverage enhanced prompt injection resistance for secure deployments
