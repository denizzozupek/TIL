**Date:** 28.09.2026
**Tags:** #agents #agenticai #aiengineering 
**Sources:** https://learn.deeplearning.ai/courses/agentic-ai/lesson/pu5xbv/welcome!?utm_source=home&utm_medium=course-landing-page&utm_campaign=summary-cta-button
https://brightlume.ai/blog/task-decomposition-ai-agents-break-down-work

---

### What is Agent?

An Agent is a system that **leverages an LLM** to achieve pre-determined goals **through** reasoning, planning, and executing actions.

## What is Agentic AI?

**Agentic AI** refers to AI systems designed to act as autonomous or semi-autonomous agents: they can set or interpret goals, plan and sequence actions, use tools (like web browsers, code, or APIs), make decisions based on feedback, and adapt over time to complete tasks. 


### Building Blocks

1. Model (LLMs, Other AI models)
2. Planning & Reasoning ( ReAct)
3. Tools & Capabilities
4. Memory
5. Reflection & Self-Correction
6. Guardrails & Auth
### Agentic AI Workflows 

An agentic AI workflow is a process where an LLM-based app executes multiple steps to complete task. Agentic AI workflows are dynamic and iterative.

**Core Pattern: The Action Loop**

Most agentic frameworks rely on a repetitive cycle:

- **Perceive / Observe:** The agent gathers real-time data from documents, APIs, databases, or user prompts.

- **Think / Plan:** The large language model (LLM) breaks down the primary objective into smaller sub-tasks and maps dependencies.

- **Act / Execute:** The system selects and triggers appropriate tools (such as executing code, calling an API, or updating a record).

- **Reflect & Iterate:** The agent evaluates the output, updates its working memory, and adjusts its next steps if errors occur.

**Key Benefits of agentic workflows:** 
- Much better performance
- Faster than humans because of paralellization
- Modular: can add or update tools, swap out models

**Compare easy vs. hard Agentic Workflows and Modalities**

|Feature|Easy Agentic Workflows|Hard Agentic Workflows|
|---|---|---|
|**Complexity & Logic**|**Linear or low-branching logic**. Follows a predictable, step-by-step path.|**Highly non-linear logic**. Requires dynamic planning, loop handling, and error correction.|
|**Autonomy Level**|**Low**. Mostly deterministic script execution disguised as an agent.|**High**. Self-directing agent that decides _how_ to achieve a high-level goal.|
|**Tool Usage**|**Few, well-defined tools** (e.g., calling a single API, searching a single database).|**Ensembles of diverse tools** (e.g., browsing the web, executing code, writing to a database).|
|**Error Correction**|**Fails fast**. If a step fails, the workflow typically stops or alerts a human.|**Self-reflection**. Inspects its own mistakes, adjusts its strategy, and tries again.|
|**Context Window**|**Short to medium**. Information stays within a localized, single-session scope.|**Long or managed**. Requires long-term memory retrieval (RAG) and state persistence.|

Easy Modalities: Text and Structured Data

- **Data Types:** Plain text, JSON, CSV files, and fixed database tables.

Hard Modalities: Vision, Audio, Code Execution, and Spatial Environments

- **Data Types:** Images, video streams, live audio, UI interactions (web browsing/GUI automation), and physical environments (robotics).

#### Static vs Dynamic Workflows

| Feature            | Static Workflows                                                                            | Dynamic Workflows                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Definition**     | Pre-defined, rigid paths where every step is determined during design time.                 | Flexible, adaptive paths where the agent determines the next step at runtime.             |
| **Predictability** | **Highly predictable**; follows a strict deterministic logic (if/else, DAGs).               | **Unpredictable**; path varies based on data inputs, tool outputs, and LLM reasoning.     |
| **Reliability**    | Extremely high; low risk of hallucination or looping behavior.                              | Variable; depends on the reasoning capability of the underlying LLM.                      |
| **Flexibility**    | Low; cannot handle edge cases or unexpected inputs without manual updates.                  | **High**; automatically adjusts to new discoveries, changing conditions, or failed steps. |
| **Best Used For**  | Structured, repetitive tasks (e.g., data ingestion pipelines, standard invoice processing). | Open-ended, complex tasks (e.g., automated software engineering, deep market research).   |
| **Cost & Latency** | Lower and consistent; requires fewer LLM calls for orchestrating steps.                     | Higher and variable; requires frequent LLM reasoning cycles to decide next actions.       |
### Degrees of autonomy

A code can be more or less agentic. There are different degrees to which system can be agentic. Degrees of autonomy defines the system how much agentic.

- **Level 0: No automation**
- **Level 1: Driver Assistance (Less Automation)**
- **Level 2: Partial Automation (Task Based)**
- **Level 3: Conditional Automation**
- **Level 4: High Automation (Self-directed backlog execution and multi-agent planning.)**
- **Level 5: Full Automation (Decentralized software systems operating without human loops.)**


### [Task Decomposition](<Task Decomposition.md>)

---
### [Agentic Design Patterns](<Agentic Design Patterns.md>)


