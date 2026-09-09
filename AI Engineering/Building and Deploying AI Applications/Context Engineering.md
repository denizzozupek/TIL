**Date:** 07.09.2026
**Tags:** #aiengineering #production-llm

---
- **Context Size vs. Model Focus:** A large context window does not eliminate the need for smart retrieval. Stuffing raw data increases latency, costs, and reasoning degradation.

- **Beware of "Lost in the Middle":** LLMs recall information best from the absolute beginning and the very end of the prompt. Place the most critical evidence near the top or directly before the user query—never buried in the center.

- **Compress and Prune Before Sending:** Never inject raw search outputs directly. Strip HTML, boilerplate, and duplicate chunks; filter context down to sentences strictly relevant to the query.

- **Structured Context Tagging:** Enclose retrieved chunks in clean structural tags (e.g., `<document id="doc_1">...</document>`). This prevents cross-document confusion and enables verifiable citations.

- **Strict Token Budget Allocation:** Define hard token limits in your application code for each section (system prompt, context, user query, generation headroom). Count tokens programmatically to truncate low-ranked chunks before the API call fails.

- **Citation-Based Grounding:** Instruct the model to cite the exact document ID for every factual claim. If an answer cannot be mapped to an injected ID, force an explicit fallback instead of allowing a guess.

- **Design for Prompt Caching:** Always structure prompts deterministically: keep large, static blocks (system prompt, schemas, base documents) at the exact beginning. Place dynamic variables at the very end to maximize cache hit rates and lower cost.


