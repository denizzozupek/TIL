**Date:** 09.09.2026
**Tags:** #aiengineering #production-llm

---

- **Async-First Architecture:** Always use asynchronous execution (`async`/`await`) for LLM orchestrations, database calls, and HTTP endpoints. Synchronous blocking calls choke the FastAPI event loop during long inference waits.
    
- **Strict Layer Separation:** Decouple application routes from model orchestration. Structure the backend into Routers (API transport), Orchestrators/Services (LangGraph workflows, business logic), and Model Adapters (provider API abstractions).
    
- **Resilience Patterns (Backoff & Fallbacks):**
    
    - Wrap provider API calls in exponential backoff with jitter to handle intermittent rate limits (`429`) and server errors (`5xx`).
        
    - Implement active model fallback: if the primary provider times out or fails consecutively, automatically reroute the payload to a secondary provider (e.g., fallback from OpenAI to Anthropic).
        
    - Enforce strict request timeouts (e.g., 15–30s) to prevent hanging connections.
        
- **Real-Time Streaming with SSE:** Avoid buffering entire responses for interactive apps. Stream generation chunks using Server-Sent Events (`StreamingResponse` with `text/event-stream`) to minimize Time-to-First-Token (TTFT) and improve user perception.
    
- **End-to-End Distributed Tracing:** Generate a unique `trace_id` (correlation ID) in a custom FastAPI middleware for every incoming request. Propagate this ID through application logs, vector DB queries, LangGraph node executions, and observability platforms (e.g., OpenTelemetry, Langfuse).
    
- **Defensive Rate Limiting & Denial-of-Wallet Protection:** Implement Redis-backed token bucket rate limiters per user/API key. Set hard token usage ceilings per session to protect backend infrastructure and API budgets against abuse or runaway agent loops.
    
- **Zero-Trust Input Sanitization:** Never trust incoming payloads directly. Validate structure and types via Pydantic models, strip known control delimiters, and isolate user content inside strict XML-like boundary tags before passing it to downstream orchestrators.
    
- **Deep Healthchecks (Liveness vs. Readiness):** Separate basic liveness probes (`/healthz` returning 200 OK) from deep readiness probes that ping critical dependencies (PostgreSQL pool, Redis connection, LLM provider reachability). Do not route traffic to containers with failed upstream connections.
    
- **Stateless Deployment & Graceful Shutdown:** Design backend containers to be completely stateless, persisting all session data in external stores (Postgres checkpointer, Redis). Handle `SIGTERM` signals properly to allow in-flight streaming responses to complete cleanly before terminating processes during rolling deployments.