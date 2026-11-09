**Date:** 24.10.2026
**Tags:** #RAG #agents #agenticai #agenticrag
**Source:** https://www.datacamp.com/tutorial/corrective-rag-crag

---

Corrective retrieval-augmented generation (CRAG) is an improved version of RAG that aims to make language models more accurate.

![[Pasted image 20261023155927.png]]


For normal RAG, for any given input query, a standard retriever first pulls a set of documents from a knowledge base. In CRAG, there is **retrieval evaluator**. The evaluator assigns a confidence score for each retrieved document and categorizing them into three level of confidence: 

**1. Confidence:** If at least one document scores above the upper threshold, it is considered correct.

**2. Incorrect:** If all documents fall below a lower treshold, evaluator marked as incorrect. In this case, CRAG makes web search for new knowledge.

**3. Ambigious:** When the retrieved documents contain mixed results, it will be considered ambiguous. In this case, CRAG combines both strategies: it refines information from the initially retrieved documents and incorporates additional knowledge obtained from web searches.

