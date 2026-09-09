**Date:** 07.09.2026
**Tags:** #aiengineering #pydantic #production-llm

---
- **Beyond Free-Text Prompting:** Never rely on simple prompts like "return JSON" for backend systems. Use provider-level schema enforcement (`strict: true`) or constrained decoding (e.g., Outlines) to mathematically guarantee valid JSON syntax.

- **Forbid Extra Properties:** Strict schema enforcement requires setting `extra = "forbid"` in Pydantic (`additionalProperties: false` in JSON Schema). Providers will reject the schema if arbitrary keys are permitted.

- **Syntax vs. Semantics:** Constrained decoding only ensures valid format (valid JSON), not true data. A model can produce a perfectly formatted schema that still contains hallucinations or invalid business logic.

- **Pydantic as the Ground Truth:** Always validate model outputs using Pydantic models in application code. Use custom field validators to check business rules (e.g., date formats, valid IDs, numeric limits).

- **Add a Reasoning Field:** For complex extraction tasks, add a `thought` or `reasoning` string field at the start of your schema. This allows the model to think step by step before generating the final strict values.

- **Self-Correction with Validation Errors:** When Pydantic validation fails, catch the `ValidationError` and feed the exact error message back into the model for an automatic, bounded retry (2–3 attempts max).

- **Handle Missing Data with Optional Fields:** If target information might not exist in the source, define fields as `Optional` and instruct the model to return `null` instead of forcing a hallucinated guess.

- **Streaming Structured Data:** When streaming JSON outputs, use partial JSON parsers (e.g., `jiter` or `partial-json-parser`) to extract and render completed fields before the entire payload finishes generating.