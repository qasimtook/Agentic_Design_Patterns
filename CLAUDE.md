# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

This repository contains companion code examples for the book **"Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems"** by Antonio Gulli.

The codebase demonstrates practical implementations of 21+ agentic AI design patterns using various frameworks and LLM providers.

## Repository Structure

```
Agentic_Design_Patterns/
├── Agentic_Design_Patterns.pdf    # The full book in PDF format
├── README.md                       # Brief repository description
├── CLAUDE.md                       # This file - AI assistant guidance
└── notebooks/                      # Code examples organized by chapter
    ├── Chapter 1_*                 # Prompt Chaining examples
    ├── Chapter 2_*                 # Routing examples
    ├── Chapter 3_*                 # Parallelization examples
    ├── ...
    ├── Chapter 21_*                # Exploration and Discovery
    └── Appendix*                   # Supplementary materials (Pydantic, etc.)
```

## Design Patterns Covered

| Chapter | Pattern | Description |
|---------|---------|-------------|
| 1 | **Prompt Chaining** | Sequencing multiple prompts where output feeds into next input |
| 2 | **Routing** | Directing requests to specialized agents/tools based on intent |
| 3 | **Parallelization** | Executing multiple agent tasks concurrently |
| 4 | **Reflection** | Self-evaluation and iterative improvement loops |
| 5 | **Tool Use** | Function calling, web search, code execution |
| 6 | **Planning** | Multi-step task decomposition and execution |
| 7 | **Multi-Agent Collaboration** | Coordinator, sequential, parallel, and loop agent patterns |
| 8 | **Memory Management** | Session state, conversation history, persistent storage |
| 9 | **Adaptation** | Dynamic behavior adjustment (OpenEvolve) |
| 10 | **Model Context Protocol (MCP)** | Standardized tool/context sharing via FastMCP |
| 11 | **Goal Setting and Monitoring** | Iterative goal refinement and progress tracking |
| 12 | **Exception Handling** | Fallback strategies and recovery mechanisms |
| 13 | **Human-in-the-Loop** | Escalation, personalization, and human oversight |
| 14 | **Knowledge Retrieval (RAG)** | Retrieval-augmented generation with various backends |
| 15 | **Inter-Agent Communication (A2A)** | Agent-to-Agent protocol, AgentCards, streaming |
| 16 | **Resource-Aware Optimization** | Cost, latency, and resource management |
| 17 | **Reasoning Techniques** | Chain-of-Thought, self-correction, DeepSearch |
| 18 | **Guardrails/Safety** | Input validation, output validation, content moderation |
| 19 | **Evaluation and Monitoring** | LLM-as-judge, correctness/relevance metrics |
| 20 | **Prioritization** | Task prioritization strategies |
| 21 | **Exploration and Discovery** | Agent Laboratory patterns |

## Frameworks and Technologies

### Primary Frameworks
- **LangChain/LangGraph** - Chain composition, memory, agents
- **Google ADK** - Google's Agent Development Kit with Gemini models
- **CrewAI** - Multi-agent orchestration framework
- **FastMCP** - Model Context Protocol server implementation

### LLM Providers
- **OpenAI** - GPT models via `langchain_openai`
- **Google Gemini** - Via `langchain_google_genai` and `google.adk`
- **OpenRouter** - Multi-model routing

### Supporting Libraries
- **Pydantic** - Structured output validation and parsing
- **asyncio** - Async/concurrent execution patterns
- **nest_asyncio** - Jupyter notebook async compatibility

## Code Conventions

### File Naming
- Files are named with chapter prefix: `Chapter X_ Pattern Name (Framework/Variant)`
- Notebooks use `.ipynb` extension for Jupyter notebooks
- Some files lack extension but contain notebook JSON

### Common Patterns in Code

**Environment Setup:**
```python
import os
from dotenv import load_dotenv
load_dotenv()
# API keys: GOOGLE_API_KEY, OPENAI_API_KEY, SERPER_API_KEY
```

**LangChain Agent Pattern:**
```python
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain.agents import create_tool_calling_agent, AgentExecutor

llm = ChatGoogleGenerativeAI(model="gemini-2.0-flash", temperature=0)
agent = create_tool_calling_agent(llm, tools, prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
```

**Google ADK Agent Pattern:**
```python
from google.adk.agents import Agent, LlmAgent
from google.adk.runners import InMemoryRunner
from google.adk.tools import FunctionTool

agent = Agent(
    name="AgentName",
    model="gemini-2.0-flash",
    instruction="...",
    tools=[tool],
    sub_agents=[sub_agent]  # For delegation
)
runner = InMemoryRunner(agent)
```

**CrewAI Pattern:**
```python
from crewai import Agent, Task, Crew, Process

researcher = Agent(role='...', goal='...', backstory='...', tools=[])
task = Task(description='...', expected_output='...', agent=researcher)
crew = Crew(agents=[researcher], tasks=[task], process=Process.sequential)
result = crew.kickoff()
```

**Pydantic Validation:**
```python
from pydantic import BaseModel, Field

class OutputSchema(BaseModel):
    field: str = Field(description="...")

# Parse LLM output
result = OutputSchema.model_validate_json(llm_output)
```

## Development Workflow

### Running Examples

1. **Install dependencies** (typically shown in notebook cells):
   ```bash
   pip install langchain langchain-google-genai crewai google-adk fastmcp pydantic
   ```

2. **Set environment variables:**
   ```bash
   export GOOGLE_API_KEY="your-key"
   export OPENAI_API_KEY="your-key"
   export SERPER_API_KEY="your-key"  # For web search examples
   ```

3. **Run notebooks:**
   - Open in Google Colab (recommended - many examples are Colab-ready)
   - Or run locally with Jupyter

### Key Dependencies by Chapter

| Chapters | Required Packages |
|----------|------------------|
| 1-4 | `langchain`, `langchain-openai` or `langchain-google-genai` |
| 5 | Above + `crewai`, `crewai_tools` |
| 7 | `crewai`, `google-adk` |
| 8 | `langchain`, `langgraph` |
| 10 | `fastmcp`, `google-adk` |
| 14 | `langchain`, RAG dependencies |
| 15 | `google-adk`, A2A protocol libraries |
| 18 | `pydantic`, `crewai` |

## Important Notes for AI Assistants

### When Modifying Code
- Most files are Jupyter notebook JSON - preserve the cell structure
- Examples use simulated tools for demonstration - real implementations need actual API integrations
- Check for deprecated LangChain imports (e.g., `ConversationBufferMemory` deprecation warnings)

### Common Issues
1. **Import errors** - Many examples require specific package versions
2. **API key requirements** - Examples won't run without valid API keys
3. **Async compatibility** - Use `nest_asyncio.apply()` in notebooks

### Framework-Specific Guidance

**LangChain:**
- Prefer `create_tool_calling_agent` over deprecated patterns
- Use `ChatPromptTemplate` with `MessagesPlaceholder` for chat memory

**Google ADK:**
- Use `InMemoryRunner` for local testing
- Sub-agents enable automatic delegation via "Auto-Flow"

**CrewAI:**
- Set `verbose=True` or `verbose=2` for debugging
- Use `context=[previous_task]` for task dependencies
- Apply guardrails via the `guardrail` parameter on Tasks

### Model Recommendations
- **Development/Testing:** `gemini-2.0-flash` (fast, cost-effective)
- **Production:** `gemini-2.0-flash` or `gpt-4o`
- **Preview features:** `gemini-2.5-flash`

## Quick Reference

### Finding Examples by Topic
- **Basic agent patterns:** Chapters 1-4
- **Tool integration:** Chapter 5
- **Complex workflows:** Chapters 6-7
- **State management:** Chapter 8
- **External integrations:** Chapters 10, 14, 15
- **Production concerns:** Chapters 12, 16, 18, 19

### Common Tasks

**Add a new tool to an agent:**
```python
@tool
def my_tool(param: str) -> str:
    """Tool description for LLM."""
    return f"Result for {param}"

tools = [my_tool]
```

**Implement input validation:**
```python
def validate_input(text: str) -> tuple[bool, str]:
    if forbidden_content(text):
        return False, "Content rejected"
    return True, "Input is clean"
```

**Add memory to conversation:**
```python
from langchain.memory import ConversationBufferMemory
memory = ConversationBufferMemory(memory_key="chat_history", return_messages=True)
```
