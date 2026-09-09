**Date:** 07.09.2026
**Tags:** #aiengineering #production-llm

----
- **Prompts as Interfaces:** Treat prompts like software functions, not creative writing. They take dynamic variables as inputs and must return predictable, schema-compliant outputs.

- **Separation with Delimiters:** Always wrap untrusted inputs (user queries, retrieved RAG context) in clear delimiters or XML tags (e.g., `<context>...</context>`). This prevents prompt injection and helps the model separate instructions from raw data.
    
- **Core Prompt Patterns:**

    - **Zero-Shot:** Direct instruction for simple, unambiguous tasks.

    - **Few-Shot:** Providing 2–3 concrete input-output examples, especially to clarify edge cases and output formatting.

    - **Chain-of-Thought (CoT):** Asking the model to "think step by step" or write reasoning before the final answer to reduce reasoning errors and hallucinations.

- **Explicit Exit Conditions:** Never rely on negative rules alone (e.g., "don't guess"). Always provide an explicit fallback behavior when information is missing (e.g., "If the answer is not in the text, return `null` or `NOT_FOUND`").

- **Prompt Templating and Versioning:** Avoid hardcoding prompts as raw strings across the codebase. Use template engines (like Jinja2) and track prompt changes in Git alongside regular application code.

- **Token Efficiency & Latency:** Keep instructions dense and minimal. Extra conversational fluff increases latency, burns token budget, and dilutes the model's attention.

- **Deterministic Prefix for Prompt Caching:** Keep the start of the prompt 100% static (identical system instructions, schemas, static rules). Never inject dynamic variables (like timestamps) at the very beginning; placing dynamic content at the end ensures cache hits.

- **Strict Role Boundaries:** Use the `system` role strictly for persistent persona, guardrails, and output constraints; reserve the `user` role exclusively for the dynamic payload and runtime context.