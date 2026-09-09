**Date:** 09.09.2026
**Tags:** #aiengineering #production-llm

---
- **HTTP 200 is Not Health:** Traditional APM metrics fail for LLMs. A 200 OK response can still deliver hallucinations, empty JSON schemas, or prompt leakages. Observability must track semantic validity alongside latency and uptime.
    
- **Hierarchical Distributed Tracing:** Model application flow using OpenTelemetry / OpenInference standards:
    
    - **Traces:** The complete end-to-end user request lifecycle.
        
    - **Spans:** Individual operational units (vector database lookups, Python data munging, tool executions).
        
    - **Generations:** Specialized LLM spans capturing input prompts, outputs, exact model versions, temperature, and token usage.
        
- **Token & Latency Diagnostics:** Instrument telemetry to isolate Time-to-First-Token (TTFT) from inter-token latency, while continuously capturing input/output token counts, provider-level cache hits, and calculated dollar costs per trace.
    
- **Trace ID Propagation Across State:** Generate a unique `trace_id` at the API boundary (FastAPI middleware) and thread it explicitly through application state, LangGraph nodes, database calls, and tool executions to prevent orphaned spans in async execution loops.
    
- **User Feedback Anchoring:** Directly bind explicit client-side signals (thumbs up/down, copy action, text regeneration) to the specific `generation_id` and `trace_id`. Unlinked feedback is unusable for dataset curation or regression tracking.
    
- **Asynchronous Online Evals:** Run lightweight evaluation models (e.g., faithfulness, toxicity, schema integrity) out-of-band via async task queues (e.g., Redis/Celery) on a sampled slice of production traffic without adding latency to the critical path.
    
- **PII Redaction at the Boundary:** Strip or mask Personally Identifiable Information (PII) using regex or lightweight NER filters before writing prompts and completions to third-party tracing platforms (e.g., Langfuse, Phoenix).
    
- **Intelligent Tail Sampling:** Capture 100% of anomalous traces (validation failures, 4xx/5xx errors, high-latency spikes) while sampling only 5–10% of successful, nominal traces to prevent storage bloat and reduce tracing egress costs.
    
- **Non-Blocking Telemetry Egress:** Export spans and metric payloads asynchronously in memory-batched background threads; logging infrastructure must never block or degrade the primary inference event loop.