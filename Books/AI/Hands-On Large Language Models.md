
# Part I. Understanding Language Models

## Chapter 1. An Introduction to Large Language Models

**Language AI** = Subfield of AI that focuses on developing technologies capable of understanding, processing, and generating human language.

**Encoder** = Embedding Models
**Decoder** = LLM Models (like GPT-4o-mini)

Encoder has can be used to look at entire sequence one in go. Compared to the encoder, decoder masks future positions. So it only attend earlier positions.

**Encoder-Only Models:** Encoder-only models are designed to read and understand text.  They use "bi-directional" attention. This means the model looks at words before and after a specific word to understand its true meaning.

**Decoder-Only Models** (Generative Models): Decoder-only models are designed to **generate new text**. They use "unidirectional" (one-way) attention. The model can only look at the words that came before it. It guesses the next logical word.

**Context Window:** AI model's "working memory".  Maximum amount of text - measured in tokens - a model can read, process, and reference in a single prompt.

**Autoregressive Trap:**  Autoregressive trap is a major flaw in Large Language Models (LLMs) where a chatbot commits to an answer too early and then hallucinates or bends facts just to justify its initial mistake.

**The 2-Step LLM Training Lifecycle:** 

Step 1 is **Pretraining (Language Modeling)**; like grammar context, next token prediction. Extremely high compute and resources. Base Model. 
Step 2 is **Fine-Tuning (Post-Training)** is adapt the base model to exhibit desired behavior or excel at a narrow task. Highly specific, high-quality dataset. Low compute compare to step 1. 

---

## Chapter 2. Tokens and Embeddings

**Token:** The basic unit of data that LLM read and generate. A token can be a whole word (mathematics), a word root (writing), a suffix (-cı, -lar), a single letter (x), or a punctuation mark (!). Every token corresponds a different integer. 

**Tokenizer:** It takes the string entered by the user, splits into units and convert each unit into unique integer from dict resulting in a sequence of integers (Token IDs).

**Tokenization (Token Optimization Problem):** The process which decide the rules for splitting string into tokens. Most efficient one is Subword Tokenization.

**Byte Pair Encoding (BPE):** The industry-standard subword tokenization algorithm used by modern models like GPT and Llama. BPE iteratively merges the most frequently occurring character pairs in the training data to create a highly optimized vocabulary of subwords, preventing the out-of-vocabulary (OOV) problem efficiently.

**Token Embeddings:** They are the numeric representation space utilized to capture the meanings and patterns in language. (N x D)

**Contextual Embeddings:** Token's (or word's) coordinates shift based on the surrounding words in that specific sentence. 

**Text Embeddings:** A single vector represent the semantic meaning of entire sentence paragraph or document. (1 x D)

----
## Chapter 3. Looking Inside Large Language Models

**Feedforward Neural Network (FNN):** While the Attention mechanism acts as the "detective" to determine which words look at each other to build context, the FNN acts as the model's memory and generalization center. After attention is calculated, the FNN uses the massive amount of knowledge the model memorized during pre-training to predict the next logical step or pattern. 

_Transformer = Self-Attention (Understanding context) + Feedforward (Applying memorized knowledge/generalization)._

**Attention Layer:** The attention layer lets words (tokens) in a sentence look at each other to gain meaning.

**Self Attention Mechanism:** It compares every words to all other words in the same sentence at the same time. This helps the model figure out true meaning of a word based on its context. To do this, the transformer turns every word into three new parts:

1. **Query (Q):** What the word is "looking for" or asking about.
2. **Key (K):** What the word "contains" or offers to others.
3. **Value (V):** The actual meaning or information of the word.

 **Multi-Head Self-Attention:** Multi-Head Attention extends the self attention mechanism by using multiple attention heads in parallel. This mean transformer repeat self attention mechanism multiple times in parallel. Every head lets the model look at different things at the same time. [More Source For This Topic](https://www.geeksforgeeks.org/nlp/self-attention-in-nlp/)

Performance and Efficiency Comparison

| **Attention Variant**             | **Primary Benefit**                    | **How It Works**                                                                                                          | **Hardware Efficiency**                                                                            |
| --------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Multi-Head Attention (MHA)**    | High accuracy & reasoning              | Every token looks at every other token; unique Queries (Q), Keys (K), and Values (V) per attention head.                  | **Poor** (Slow speed, extremely high memory usage for long texts).                                 |
| **Local / Windowed Attention**    | Reduces math operations                | Tokens only look at nearby tokens within a fixed "window" instead of scanning the whole document.                         | **Good** (Cuts computational complexity from $O(N^2)$ to $O(N)$).                                  |
| **Multi-Query Attention (MQA)**   | Drastically cuts memory                | All attention heads share the exact same Key (K) and Value (V) vectors; only Queries (Q) remain unique.                   | **Great** (Massively reduces data loading bottlenecks during text generation, but drops accuracy). |
| **Grouped-Query Attention (GQA)** | Best of both worlds (Speed + Accuracy) | Instead of sharing 1 K/V across _all_ heads, it groups them (e.g., 8 Q heads share 1 K/V). Standard in Llama 3 & Mistral. | **Excellent** (Almost as fast as MQA, but retains the high accuracy of MHA).                       |
| **Ring Attention**                | Massive Context Windows (1M+ tokens)   | Splits the attention computation into blocks and passes them in a "ring" across multiple GPUs.                            | **Exceptional** (Allows processing entire books by overcoming single-GPU memory limits).           |
| **FlashAttention (V2/V3)**        | Raw hardware optimization              | Re-engineers the math steps to fit strictly into fast GPU memory (SRAM), minimizing slow read/write cycles.               | **State-of-the-Art** (2x to 4x speedups with zero loss in model accuracy).                         |

**KV Cache (Key-Value Cache):** KV cache is optimization in LLMs used to generate faster. It stores previously computed attentions for text. But when material gets longer, it RAM usage run high. 

**Greedy Decoding:** At each step, the model guesses all possible next words, gives each a mathematical probability, and picks the single most likely word.

**Generation Control Parameters (Beyond Greedy Decoding):** In production, we rarely use pure greedy decoding. We use parameters to control the model's output determinism and creativity:

- **Temperature:** Adjusts the probability distribution of the next token. A low temperature (e.g., 0.1) makes the model more deterministic and robotic (closer to greedy decoding). A high temperature (e.g., 0.8) flattens the distribution, making the model choose less likely words, increasing creativity but also the risk of hallucination.
    
- **Top-K Sampling:** The model only considers the _K_ most likely next tokens, ignoring the long tail of low-probability words.
    
- **Top-P (Nucleus) Sampling:** The model considers a dynamic pool of tokens whose cumulative probability reaches a defined threshold _P_ (e.g., 0.9).

**Why we chunking materials?** 

Because of **"Parallel Token Processing"**, and **Multi-Head Self-Attention** (explanation in above) we multiply all words by each other. Hardware needs more RAM when text, material, document when it gets longer, because RAM usage increasing $N^2$ geometrically. This is the answer of why we can't give 10000 page document into the model at once.

---
---

# Part II. Using Pretrained Language Models

## Chapter 4. Text Classification

Text classification is classification process in NLP that automatically assigns raw text to a category ,tag or class. Like ***f(text)=category.*** Some use cases are Sentiment Analysis, Category/Tag Detection, Spam Detection, Language Detection, etc.

**Evaluation Metrics (Model Performance):**

Accuracy alone is often insufficient for evaluating text classification models, especially with imbalanced datasets.

- **Confusion Matrix:** Evaluates predictions using True Positives (TP), False Positives (FP), True Negatives (TN), and False Negatives (FN).
    
- **Precision:** Measures how many of the positively predicted instances were actually correct ($\frac{\text{TP}}{\text{TP} + \text{FP}}$).
    
- **Recall:** Measures how many of the actual positive instances were successfully captured ($\frac{\text{TP}}{\text{TP} + \text{FN}}$).
    
- **F1 Score:** The harmonic mean of Precision and Recall. It provides a balanced measurement for class imbalance.

### Text Classification with Representation Models

A task-specific model is a representation model, such as BERT, trained for a specific task like sentiment analysis.

- ### Task-Specific Model
	 Directly calling a model (Like CardiffNLP's Twitter-RoBERTa via Hugging Face pipeline("sentimental analysis")) to categorize input as 0 or 1. 

- ### Embedding + Lightweight Classifier (More Practical)
	Using a frozen embedding model, convert texts into 768-dimension vectors, then adding   
	a classifier like Logistic Regression or Random Forest on this vectors . 

#### Without Labeled Data → Zero-Shot Classification

If there is no labeled data, we can describe our labels based on what they should represent.

Then using an embedding model, we convert both the document and the labels into vectors and calculate the cosine similarity between them .The label with the highest similarity (or smallest angle) is assigned as the prediction.


### Text Classification with Generation Models

Generation models don't knows what to do whit our data. We write prompt for classification and taking output data and parsing into labels. 

**Data Contamination & Evaluation Risk:** Because of potential data contamination, we should approach $90\%+$ F1 scores from closed LLMs with suspicion, as they might be memorizing the data rather than generalizing. (For closed source LLMs)

**Handling Rate Limits (API Constraints):** When making frequent API calls to closed-source LLMs (e.g., OpenAI), you may hit **Rate Limit errors (HTTP 429)**. To handling this we implement Exponential Backoff.

---
## Chapter 5. Text Clustering and Topic Modeling

#### 1. Text Clustering and Embeddings

- **Main Purpose:** Grouping unstructured text data based on semantic similarity to explore and make sense of large datasets.

- **Transformer Embeddings:** Unlike classic bag-of-words methods, Transformer-based embedding models convert the context and semantic meaning of text into vector space.

- **Model Selection:** For clustering and RAG pipelines, pick fast models with high clustering and semantic similarity scores from leaderboards like MTEB (e.g., `gte-small`).

#### 2. Curse of Dimensionality and Dimensionality Reduction

- **The Problem (Curse of Dimensionality):** As vector dimensions grow (e.g., 384, 1536), the data space grows exponentially. Classic clustering algorithms struggle to calculate distances and relationships accurately in this space.

- **The Solution (Dimensionality Reduction):** Compress high-dimensional data into a lower-dimensional space (e.g., 5–10 dimensions) while preserving the global semantic structure.

**Key Algorithms:**

 - **PCA:** A classic method that captures linear relationships.
    
    - **UMAP:** The modern standard method; better than PCA at preserving non-linear relationships and local/global structure.

- **Distance Metric Note:** Euclidean distance fails in high-dimensional spaces, so Cosine Similarity is usually preferred during the UMAP step.

#### 3. Clustering Models

- **Centroid-Based (K-Means):** Forces you to define the number of clusters in advance and assigns every single data point to a cluster.

- **Density-Based (HDBSCAN):**

   - Automatically calculates the number of clusters based on dense areas without requiring a fixed cluster count.
   
    - **Outlier (Noise) Detection:** Identifies outlier data points that do not belong anywhere and marks them with a `-1` label instead of forcing them into a cluster. Ideal for cleaning noise in real-world data.

#### 4. BERTopic and Modular Architecture (The Lego Principle)

BERTopic is a modular framework that combines text clustering and topic modeling. It works in two main steps:

1. **Clustering Step:** `SBERT (Embeddings) -> UMAP (Dimensionality Reduction) -> HDBSCAN (Clustering)`.

2. **Topic Representation Step:** Extracting keywords and labels from the clustered text.

- **Modularity:** Every component in this pipeline acts like a Lego block; you can swap HDBSCAN for K-Means or SBERT for OpenAI Embeddings.
#### 5. Improving Topic Representation and Reranking (Crucial for RAG)

Representing a cluster or search result using only word frequency is not enough. The optimization techniques used here are directly applied in RAG systems:

- **c-TF-IDF (Class-based TF-IDF):** Calculates word frequency across an entire **cluster (class)** instead of individual documents. It weights how representative a word is for that specific cluster.

- **MMR (Maximal Marginal Relevance):**
   
    - Selects keywords or documents that are relevant to the query/cluster while making sure they are **diverse** and non-redundant.

    - _RAG Use Case:_ Prevents the retriever from returning duplicate or identical documents.

- **KeyBERTInspired:** Compares the average vector of a cluster with individual word vectors using Cosine Similarity to extract the most semantically relevant words.

- **LLM Labeling (Text Generation Block):**

    - Instead of sending millions of documents to an LLM, c-TF-IDF selects the top 3–4 most representative documents and keywords.
    
    - The LLM (GPT-3.5/4 or an open-source model) receives only this short summary to generate a clean topic label, saving significant time and API costs.


#### 6.  Topic Modeling Fundamentals

- **Core Concept:** Goes beyond text clustering by automatically discovering latent themes across large collections of text (a corpus).

- **The Evolution:**

    - **Traditional Methods (LDA):** Relies on statistical word counts (Bag-of-Words) and completely misses word context and semantic meaning.

    - **Transition from Clustering to Topic Modeling:** Grouping documents (e.g., sign language papers) is **Clustering**; identifying that cluster's topic as _"Sign Language Translation"_ and extracting top keywords is **Topic Modeling**.

    - **Modern Approach (BERTopic):** Combines Transformer embeddings for semantic clustering, c-TF-IDF for key term weighting, and LLMs for clean topic labeling.

- **Why It Matters for RAG:**

    - **Automatic Vector DB Tagging:** Automatically categorizes thousands of stored documents without human effort.

    - **Cost-Effective LLM Calls:** Instead of calling an LLM millions of times for every document, you run c-TF-IDF first and call the LLM only once per topic (e.g., 50 times) to generate clean labels.

---
## Chapter 6: Prompt Engineering

### Sampling Parameters and Output Control

Controlling LLM outputs begins with properly adjusting sampling parameters. **Temperature** regulates output randomness and creativity; while `temperature = 0` is used for tasks requiring high consistency such as RAG systems or JSON generation, higher values (`0.7+`) are preferred for creative tasks. **Top_p (Nucleus Sampling)** dynamically selects a pool of tokens whose cumulative probability reaches a defined threshold $p$ (e.g., 90%), whereas **Top_k** restricts the selection strictly to the top $k$ most probable tokens.

### Modular Prompt Construction

Breaking complex prompts into distinct modular components significantly improves the model's instruction-following accuracy. An effective prompt structure includes the following elements:

- **Persona:** The identity or expertise the model should assume (e.g., _"You are an expert in astrophysics"_).

- **Instruction:** The primary core task the model must execute.

- **Context:** Background information clarifying the boundaries and reasoning of the task.

- **Format Constraints:** The exact structural layout expected for the output (e.g., JSON, Pydantic schema, bullet points).

- **Audience & Tone:** The target audience and intended style of the text (e.g., formal, clear, ELI5).
- 
### In-Context Learning

A technique where the model is guided using explicit demonstrations rather than written rules alone. It is applied across three levels: **Zero-Shot** (no examples), **One-Shot** (a single example), and **Few-Shot** (multiple examples provided to guarantee formatting and reasoning patterns).

  

### Reasoning Strategies (System 1 vs. System 2 Thinking)

Techniques designed to emulate logical, step-by-step human reasoning (System 2) to prevent the model from making fast but incorrect guesses (System 1):

- **Chain-of-Thought (CoT):** Forces the model to output intermediate reasoning steps before returning the final answer. This can be triggered via Few-Shot examples or simple phrases like _"Let's think step-by-step"_ (Zero-Shot CoT).

- **Self-Consistency:** Generates $n$ independent answers for the same prompt using varied sampling paths and selects the most frequent final result through majority voting.

- **Tree-of-Thought (ToT):** Explores multiple alternative reasoning branches for a problem, rates these branches, and prunes invalid paths to arrive at the optimal solution.

### Output Verification and Constrained Sampling

Validation methods used to prevent LLM outputs from breaking downstream application logic in production. This can be achieved through prompt-based validation (using few-shot examples or secondary LLM validator calls) or directly during inference via **Grammar-Constrained Sampling** (e.g., enforcing a JSON Schema), which guarantees 100% valid, syntax-error-free JSON outputs.

---
## Chapter 7: Advanced Text Generation Techniques and Tools

#### Model I/O

This is the first layer where the model is transformed from a mere text generator and integrated into the software architecture. It consists of three fundamental components: **Prompt Templates** , **Model Abstraction** and **Output Parsers**. 

#### Chains

An LLM Chain is a structured sequence of connected components that use large language models (LLMs) alongside other tools and data sources to perform complex tasks more effectively. It enhances the capabilities of standalone LLMs by integrating prompt templates, memory, retrieval systems and external APIs into a single workflow.

- Modular chaining of multiple LLM calls and processing steps
- Integration with external knowledge databases or vector stores
- Dynamic routing and decision-making through agents
- Memory management for context retention in conversations
- Improved accuracy and relevance through retrieval-augmented generation

#### Memory

Because LLMs are inherently stateless—meaning each API request is treated as a completely isolated event—memory systems are used to pass previous parts of the chat back into the model so it can maintain continuity.

- **Buffer Memory:** Stores the exact chat history verbatim. It passes the entire conversation transcript into the prompt with every new turn until the model hits its context limit.
- **Summary Memory:** Uses an LLM to continuously summarize the conversation into a rolling narrative. This saves space in the context window for long conversations.
- **Vector-Based (Long-Term) Memory:** Embeds past interactions into a vector database. It dynamically retrieves only the most relevant past memories based on semantic similarity to the user's current query.
- **Window Memory:** Keeps a strict, rolling queue of only the last N interactions (e.g., the last 5 questions and answers), discarding older messages to control costs and token limits.

#### Agents

**An LLM agent** is a system that uses a Large Language Model as its **central reasoning engine to autonomously make decisions, use tools, and take actions** to achieve a specific goal.

While a standard LLM simply predicts the next word, an agent operates within a loop: it perceives an input, plans a sequence of actions, executes those actions using external tools, and evaluates the results until the task is complete.

**Core Architecture of an LLM Agent**

- Profile / Persona: Defines the agent's role, behavioral boundaries, target goals, and constraints via system-level instructions (e.g., domain expertise, output tone, execution policies).

- Planning: Decomposes complex, multi-step goals into smaller, manageable sub-tasks. It utilizes cognitive frameworks like Chain of Thought (CoT) or Tree of Thoughts (ToT) for upfront task decomposition, and execution loops like ReAct (Reason + Act) to dynamically adjust decisions based on environment feedback.

- Memory:

	- Short-term memory: Tracks in-context conversation history, intermediate tool results, and the current task state.
	
	- Long-term memory: Retains historical data, past execution logs, and cross-session user context, typically backed by external storage such as vector databases or key-value stores.

Tools: External interfaces and APIs that extend the model's capabilities beyond static training data. These allow the agent to execute code, run deterministic mathematical calculations, query databases, interact with third-party software, or search live web sources.

---
## Chapter 8: Semantic Search and Retrieval-Augmented Generation

#### Overview of Semantic Search and RAG

Transitions from exact keyword matching (lexical/BM25) to capturing context and meaning in a shared vector space. Retrieval-Augmented Generation (RAG) pairs this semantic search with an LLM: it dynamically fetches relevant, proprietary, or real-time external data and injects it into the prompt context, mitigating hallucinations and grounding model answers in factual reference material.

#### Semantic Search with Language Models

The information retrieval stage focused on ranking text passages by semantic closeness to the user query rather than lexical overlap.

* Dense Retrieval: Uses bi-encoder models to transform chunks of text into dense mathematical embeddings. Nearest-neighbor search algorithms (Cosine Similarity, Dot Product) across vector databases retrieve top candidates at low latency.

* Reranking: Takes the top $K$ documents from the initial dense retrieval phase and scores them through a cross-encoder model. Because the query and candidate documents are processed simultaneously, it delivers significantly higher precision ranking at the expense of higher compute cost.

* Retrieval Evaluation Metrics: Standard information retrieval metrics used to validate retrieval quality:

* **MRR (Mean Reciprocal Rank):** Evaluates where the first relevant chunk appears in the ranked results.
* **Hit Rate / Recall@K:** Measures the proportion of times the correct target information is present anywhere in the top $K$ results.
* **NDCG (Normalized Discounted Cumulative Gain):** Rewards systems when highly relevant passages appear at higher ranks versus lower ranks.

#### Retrieval-Augmented Generation (RAG)

The complete pipeline connecting the retrieved factual documents directly into the text generation workflow of an LLM.

* From Search to RAG: Structuring the bridge between raw query hits and LLM input by formatting retrieved chunks into clear, bounded "grounding context" within the system prompt.

* Example: Grounded Generation with an LLM API: Practical implementation using hosted model APIs (e.g., OpenAI, Cohere) where the model is constrained to generate answers strictly from the provided context and output explicit source citations.

* Example: RAG with Local Models: Deploying end-to-end RAG on private infrastructure using open-weight models (e.g., Llama, Mistral) alongside self-hosted vector stores (e.g., Chroma, FAISS, pgvector) to meet data privacy and offline constraints.

* Advanced RAG Techniques: Optimizations designed to resolve context window pollution and retrieval failure modes:

* *Chunking Strategies:* Moving beyond fixed-size splitting to semantic boundaries, sentence splitting, and parent-child/hierarchical indexing.
* *Query Transformation:* Rewriting, expanding, or decomposing complex user questions into targeted sub-queries (e.g., HyDE, Multi-Query).
* *Context Compression:* Filtering out noise from retrieved passages so only the precise, relevant sentences are fed into the LLM context window.

* RAG Evaluation: Frameworks (e.g., RAG Triad) for assessing end-to-end system quality:

* **Context Relevance:** How well the retrieved chunks relate specifically to the user question.
* **Groundedness (Faithfulness):** How strictly the model's generated answer relies on the retrieved context without hallucination.
* **Answer Relevance:** How directly the final generation answers the user's initial query.


---

### Chapter 9: Multimodal Large Language Models

#### Transformers for Vision

Adapts the standard Transformer architecture from natural language processing to visual data (Vision Transformer / ViT). Images are split into fixed-size patches, linearly projected into patch embeddings, and treated like a sequence of text tokens, allowing Self-Attention to capture global relationships across pixels.

#### Multimodal Embedding Models

Architectures designed to project disparate modalities—such as text and images—into a single, shared embedding space.

* **CLIP: Connecting Text and Images:** A contrastive learning framework developed by OpenAI that jointly trains an image encoder and a text encoder. It maximizes the cosine similarity of matching image-text pairs while penalizing mismatched pairs.
* **How Can CLIP Generate Multimodal Embeddings?:** Encodes raw images and textual descriptions separately into normalized vectors of identical dimensionality. This unified representation enables zero-shot classification and cross-modal retrieval (text-to-image or image-to-text) via direct vector distance calculations.
* **OpenCLIP:** An open-source replication and training effort of the CLIP architecture trained on public datasets such as LAION, providing accessible weights across diverse model sizes for private and research environments.

#### Making Text Generation Models Multimodal

Techniques for equipping text-only LLMs with the capability to interpret visual inputs alongside textual context.

* **BLIP-2: Bridging the Modality Gap:** A compute-efficient architecture that links a frozen image encoder to a frozen LLM via a lightweight querying transformer (**Q-Former**). The Q-Former extracts visual features into soft prefix tokens that the LLM natively processes as language prompts.
* **Preprocessing Multimodal Inputs:** The data preparation steps required before inference, including resizing, center-cropping, tensor normalization, and positional alignment of image tokens relative to the text sequence.
* **Use Case 1: Image Captioning:** Feeding an image into the pipeline to generate descriptive, context-aware text labels, titles, or paragraphs.
* **Use Case 2: Multimodal Chat-Based Prompting:** Enabling conversational interfaces where users prompt the system with both text instructions and visual references (e.g., charts, screenshots, diagrams) to perform Visual Question Answering (VQA) and multi-turn reasoning.

---
---
# Part III. Training and Fine-Tuning Language Models

### Chapter 10. Creating Text Embedding Models