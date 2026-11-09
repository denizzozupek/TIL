**Date:** 30.09.2026
**Tags:** #agents #agenticai #aiengineering 
**Sources:** https://www.anthropic.com/engineering/building-effective-agents# 

---

Anthropic categorizes agentic architectures into two foundational concepts:
- **Workflows:** Systems where LLMs and tools are orchestrated through predefined, deterministic code paths.
- **Agents:** Systems where the LLM dynamically directs its own processes and tool usage, maintaining autonomous control over how tasks are accomplished.

Core guiding principle: **Add complexity only when it measurably improves outcomes.** Always start with the simplest design possible.

---

## 1. Foundational Building Block: The Augmented LLM
The core baseline of agentic architectures. A standard LLM call enhanced with external system capabilities:
- **Retrieval (RAG):** Context augmentation via vector databases or search.
- **Tools / Function Calling:** Execution interfaces for external APIs and structured actions.
- **Memory:** State persistence across execution turns.

---

## 2. Common Workflow Patterns

### A. Prompt Chaining
* **Mechanism:** Decomposes a task into a sequence of steps where each LLM call processes the output of the preceding one. Optional programmatic gates/validation checks can be placed between steps.
* **When to Use:** Tasks that can be cleanly separated into fixed subtasks. Ideal for trading latency for higher accuracy by making each intermediate step simpler.
* **Example:** Generate an outline -> Draft content -> Translate -> Apply formatting.

### B. Routing
* **Mechanism:** Classifies an incoming input and directs it to a specialized downstream task, workflow, or tailored prompt.
* **When to Use:** Distinct categories of inputs require fundamentally different processing logic (separation of concerns). Prevents prompt bloat and improves task-specific accuracy.
* **Example:** Classifying user queries into "billing", "technical support", or "refunds", then routing to dedicated handlers.

### C. Parallelization
Simultaneous execution of multiple LLM calls whose outputs are aggregated programmatically. Two main variants:
1. **Sectioning:** Splitting an independent task into concurrent subtasks (e.g., generating user response while running a parallel guardrail/moderation check).
2. **Voting:** Running multiple instances of the same task to achieve consensus, diversity, or error correction.
* **When to Use:** Latency reduction for independent operations (sectioning) or higher confidence through consensus (voting).

### D. Orchestrator-Workers
* **Mechanism:** A central "orchestrator" LLM analyzes a complex objective, dynamically determines required subtasks, delegates them to "worker" LLMs, and synthesizes the final result.
* **Key Difference:** Unlike fixed chains or parallel sections, the subtasks are determined **dynamically at runtime** by the orchestrator.
* **When to Use:** Complex, multi-variable tasks where subtasks cannot be predicted in advance (e.g., multi-file software engineering tasks, dynamic multi-source research).

### E. Evaluator-Optimizer
* **Mechanism:** An iterative feedback loop between two components: a generator/optimizer produces a candidate output, and an evaluator assesses it against defined criteria, providing structured feedback until a threshold is met.
* **When to Use:** Domains with clear evaluation criteria where assessing quality is substantially easier than generating a perfect answer on the first pass (e.g., code generation validated against unit tests, iterative copy refinement).

---

## 3. Autonomous Agents

* **Mechanism:** Operates without a rigid, hardcoded graph. The model is initialized with an environment, an objective, and a set of tools. It executes an open-ended loop:
  1. Observe the current state and tool feedback.
  2. Reason, plan, and determine next steps.
  3. Select and invoke tools.
  4. Continue iterating until the objective is reached or a stop condition triggers.
* **When to Use:** Open-ended problems requiring dynamic navigation, multi-step recovery from tool errors, and deep iterative problem-solving (e.g., autonomous coding agents fixing repository bugs).

---

## Key Design Principles
1. **Simplicity First:** Avoid complex multi-agent frameworks if standard composable functions and basic workflows solve the problem.
2. **Transparency:** Maintain explicit logging and observability across reasoning steps and tool calls; prevent opaque "black-box" execution.
3. **Agent-Computer Interface (ACI):** Design tool schemas and parameter definitions with high precision and defensive ergonomics to minimize model invocation errors.