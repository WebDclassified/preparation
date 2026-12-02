# The 2026–2036 AI & Systems Engineering Career Blueprint
**A Data-Driven Investigation of Top Engineers, Breakout Founders, Elite Curricula, and a 48-Week Full-Stack Execution Roadmap**

---

## Executive Summary & 2026 Reality Check

The software and data engineering landscape has undergone a structural reset. AI coding agents did not eliminate engineering jobs—they **erased the traditional junior on-ramp**.

* **The "Seniorization" of Entry-Level Roles:** Analysis of over a billion job postings (PwC Global AI Jobs Barometer) shows that high-AI-exposure entry-level roles demand traditionally senior-level systems skills **7x more often** than low-exposure roles. Pure boilerplate and CRUD openings have contracted sharply, while AI-exposed firms grew overall headcount faster (+52% vs. +36%) and pay a **62% average wage premium** for verified AI systems engineering skills.
* **"Vibe Coding" vs. Production Systems:** Generating a working prototype now takes hours, reducing the market value of demo-level coding to near zero. Companies pay for what coding agents cannot reliably own end-to-end: **evaluation harnesses, latency/cost optimization, distributed data pipelines, security guardrails, and system reliability**.
* **The Three-Track Industry Split:**
  1. **Applied AI / Agentic Systems Engineer (Highest Hiring Volume):** Builds production workflows, context engineering, hybrid retrieval pipelines, MCP tool servers, and automated evaluation suites on top of frontier and open-weight models.
  2. **Data & ML Infrastructure Engineer (Highest Defensibility):** Owns distributed storage, real-time streaming, GPU inference serving (vLLM/SGLang), and lakehouse architectures.
  3. **Frontier Research Scientist (Smallest, Most Elite Pool):** Trains foundational models, post-training RL algorithms, and novel architectures—almost exclusively requiring top-tier PhDs or exceptional open-source track records.

---

## Part 1: Top Practitioners Investigation (AI, Data Science & Data Engineering)

### Current Knowledge Baseline of Thriving Practitioners
Engineers operating at the top of the field share two non-negotiable layers of mastery:
1. **Systems & Mathematical Floor:** Multivariable calculus (matrix gradients, Jacobians), linear algebra, probability distributions, C++/Rust/Python memory models, disk/RAM/cache hierarchies, and concurrent distributed systems.
2. **Modern AI Production Stack:** Transformer internals (RoPE, GQA, SwiGLU), post-training alignment (RLHF, DPO, RLVR/GRPO), inference optimization (FP8/AWQ quantization, PagedAttention, KV-caching), hybrid retrieval with cross-encoder reranking, Model Context Protocol (MCP), and calibrated LLM-as-a-Judge evaluation pipelines.

### Practitioner Pedigree & Background Matrix

| Practitioner | Role & Industry Impact | Alma Mater & Degree | Core Coursework & Specialization |
| :--- | :--- | :--- | :--- |
| **Andrej Karpathy** | Pre-training Lead at Anthropic (joined May 2026); former OpenAI co-founder & Tesla AI Director; creator of `nanochat` & CS231n | **U of Toronto** (BSc CS & Physics)<br>**UBC** (MSc)<br>**Stanford** (PhD CS under Fei-Fei Li) | Geoff Hinton's neural net reading groups; Stanford CS231n (CNNs/backprop from scratch); multimodal vision-language |
| **Soumith Chintala** | CTO of Thinking Machines Lab; co-creator of **PyTorch** (former Meta VP/Fellow) | **VIT Vellore** (B.Tech)<br>**NYU** (MS CS under Yann LeCun) | Deep learning systems, GPU kernel programming, tensor autograd engines, open-source infrastructure |
| **Oriol Vinyals** | VP of Research & Gemini Co-Lead at Google DeepMind (AlphaFold, AlphaStar, WaveNet) | **UPC Barcelona** (BSc)<br>**UC San Diego** (MS)<br>**UC Berkeley** (PhD EECS) | Sequence-to-sequence learning, reinforcement learning, multimodal architectures |
| **Noam Brown** | OpenAI Reasoning Lead (architected o1/o3 and IMO gold-medal reasoning systems) | **Lafayette College** (BS)<br>**Carnegie Mellon** (PhD CS) | Game theory, self-play reinforcement learning, test-time compute scaling |
| **Shreya Shankar** | ML Systems Researcher (UC Berkeley PhD; incoming CMU CS Assistant Professor 2027); creator of DocETL & SPADE | **Stanford** (BS CS)<br>**UC Berkeley** (PhD CS) | Full-stack data management, LLM pipeline observability, criteria-drift evaluation frameworks |
| **Hamel Husain** | Independent AI Evals & LLM Engineering Leader (formerly GitHub CodeSearchNet & Airbnb) | **U of Michigan** (BS)<br>**Georgia Tech** (MS) | Error analysis, golden dataset curation, CI/CD regression testing for non-deterministic systems |
| **Chip Huyen** | Author of *AI Engineering* & *Designing ML Systems*; former NVIDIA, Snorkel AI & Netflix | **Stanford** (BS & MS CS) | Created & taught Stanford CS 329S (Machine Learning Systems Design); real-time streaming & feature stores |
| **Matei Zaharia** | Co-founder & CTO of Databricks; creator of **Apache Spark** & MLflow | **U of Waterloo** (BMath CS)<br>**UC Berkeley** (PhD CS) | Distributed fault-tolerant computing, cluster scheduling, in-memory data processing |

---

## Part 2: Elite Curriculum Deep-Dive & Comparison

The practitioners above did not succeed because of university brand names alone—they succeeded because specific foundational courses forced them to implement complex systems **from raw primitives without high-level abstractions**.

| Course | Institution | Core Curriculum & Labs | What Made It Special (The "Secret Sauce") |
| :--- | :--- | :--- | :--- |
| **CS231n & CS224n** | Stanford | Backpropagation in pure NumPy, CNNs, Attention/Transformers from scratch, LLM post-training & RL (DAPO/DeepSeek-R1 papers) | Bans high-level frameworks early; students derive tensor gradients by hand before touching PyTorch. |
| **EECS 189 / CS C182** | UC Berkeley | Vector calculus optimization, probabilistic graphical models, network visualization, formal guarantees | Heavy mathematical rigor bridging statistical theory directly to modern deep architectures. |
| **15-445 / 645 (Database Systems)** | Carnegie Mellon (Andy Pavlo) | Building a disk-oriented storage manager, B+ trees, buffer pool manager, concurrency control, and query execution in C++ | Teaches how data actually moves across disk, RAM, and CPU caches—critical for vector DBs and data engineering. |
| **11-785 (Intro to Deep Learning)** | Carnegie Mellon | Weekly Kaggle leaderboard competitions implementing RNNs, Transformers, and speech/vision models from scratch | Relentless engineering cadence; grades are tied directly to empirical model performance on unseen benchmarks. |
| **CS 329S (ML Systems Design)** | Stanford | Data engineering, continual learning, edge vs. cloud deployment, data drift, latency-cost trade-offs | Focuses on the 90% of production AI that happens *after* model training. |

### The 3 Universal Principles of Elite Technical Curricula
1. **Mathematical First Principles:** Understanding *why* gradients vanish/explode or *why* an HNSW index trades recall for latency.
2. **Zero-Abstraction Implementation:** Writing autograd engines, B+ trees, BPE tokenizers, and attention blocks from scratch before using libraries.
3. **Empirical Benchmarking:** Every system is measured against strict latency, throughput, memory, and accuracy targets.

---

## Part 3: Breakout AI Founders & CEOs Investigation

Analyzing breakout founders—including **Tanay Kothari** (Wispr Flow) and peers building category-defining AI companies—reveals two winning archetypes: **Deep Research Spinouts** and **Hyper-Velocity Product Builders**.

| Founder & Company | Scale / Valuation (2026) | Education & Where They Learned | What They Learned & Built Before Breakout | Strategic Edge & Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Tanay Kothari**<br>*Wispr Flow* | Cross-platform voice OS (Mac, Windows, iOS, Android); 150x ARR surge | **DPS R.K. Puram** (New Delhi)<br>**Stanford** (BS CS, MS AI) | Taught Stanford Deep Learning; built & sold FeatherX (e-commerce personalization) in 2020; Head of Eng/Product at Cerebra | Combined ultra-low-latency ASR + context-aware editing with consumer UX to replace keyboard input. |
| **Aravind Srinivas**<br>*Perplexity AI* | ~$21B valuation (early 2026) | **IIT Madras** (Dual Degree EE)<br>**UC Berkeley** (PhD CS under Pieter Abbeel) | Interned at OpenAI, DeepMind, and Google Brain; co-taught Berkeley CS294 (Deep Unsupervised Learning) | Turned academic citation rigor into a real-time grounded answer engine challenging traditional search. |
| **Ali Ghodsi**<br>*Databricks* | $190B valuation (Aug 2026); $1.5B+ warehousing run-rate | **Mid-Sweden U** (MSc & MBA)<br>**KTH Sweden** (PhD Distributed Systems)<br>**UC Berkeley** scholar | Co-created Apache Mesos & Apache Spark; invented Dominant Resource Fairness scheduling | Unified enterprise data lakes, warehouses, and governance into the core data layer for enterprise AI agents. |
| **Michael Truell & Sualeh Asif**<br>*Cursor (Anysphere)* | $60B valuation; $2B+ ARR (2026); SpaceX enterprise deal | **MIT** (Math & CS; Truell dropped out, Asif was 3x IMO competitor from Karachi) | Built custom autocomplete/diff-prediction models and low-latency code indexing engines | Proved that custom small models + tight UI loops beat raw frontier chat wrappers in developer workflows. |
| **Alexandr Wang**<br>*Scale AI / Meta* | Meta bought 49% of Scale for $14.3B (2025); Wang became Meta Chief AI Officer | **MIT** (1 year CS/ML, dropped out); USACO Finalist & US Physics Team | Early engineer at Addepar & Quora; spotted the bottleneck in RLHF/evaluation data pipelines at age 19 | Built the "picks and shovels" data/eval infrastructure powering frontier labs and defense AI. |
| **Brendan Foody & Adarsh Hiremath**<br>*Mercor* | $10B valuation; $500M+ ARR run-rate | **Georgetown** (Foody, dropped out) & **Harvard** (Hiremath, BS/MS CS, dropped out); Thiel Fellows | High school policy debaters; pivoted from remote engineering hiring to domain-expert RLHF & APEX-Agents benchmarks | Captured the human-expertise training bottleneck (doctors, lawyers, engineers teaching frontier models). |
| **Dario Amodei**<br>*Anthropic* | Publicly traded on Nasdaq (Nov 2026 IPO) | **Stanford** (BS Physics)<br>**Princeton** (PhD Biophysics)<br>Stanford Med postdoc | Neural circuit electrophysiology; Google Brain; VP of Research at OpenAI (led GPT-2, GPT-3, RLHF) | Applied empirical scaling laws and mechanistic interpretability to build enterprise-dominant models (Claude). |
| **Liang Wenfeng**<br>*DeepSeek* | Frontier open-weight disruptor | **Zhejiang University** (BEng & MEng Electronic/Information Engineering) | Founded High-Flyer quantitative hedge fund; built massive GPU clusters for financial time-series modeling | Used quantitative systems efficiency (MoE, MLA, GRPO) to match frontier performance at a fraction of compute cost. |

### Key Takeaways from Breakout Founders
1. **Cross-Disciplinary Depth:** Physics + CS (Amodei, Karpathy), Math + CS (Asif, Wang), EE + RL (Srinivas), Quant Finance + Compute (Wenfeng).
2. **Bottleneck Obsession:** None built generic chat wrappers. They attacked specific, painful bottlenecks: **voice latency** (Wispr Flow), **citation hallucination** (Perplexity), **editor diff prediction** (Cursor), **expert RLHF data** (Scale/Mercor), or **compute efficiency** (DeepSeek).

---

## Part 4: Decade Forecast (2026–2036) & Outcome Probabilities

| Scenario (2026–2036) | Probability | Industry & Market Reality | Who Thrives vs. Who Gets Displaced |
| :--- | :---: | :--- | :--- |
| **1. Agentic Orchestration & Verification Economy (Base Case)** | **55%** | Routine code generation, tier-1 support, and basic SQL/BI reporting become 90%+ automated. Software shifts from writing imperative logic to specifying constraints, tools, and verification suites. | **Thrives:** Full-stack AI systems engineers, data architects, domain experts who build evals.<br>**Displaced:** Pure CRUD developers, basic data analysts, "prompt-only" wrapper builders. |
| **2. Physical AI, Edge Compute & Vertical Specialization** | **25%** | Frontier text models commoditize; value shifts to embodied robotics, voice-first interfaces, local/on-device inference, and proprietary scientific/industrial data flywheels. | **Thrives:** Engineers skilled in C++/Rust, CUDA/kernels, multimodal streaming, and edge optimization.<br>**Displaced:** Cloud-only API integrators without domain or hardware depth. |
| **3. Compute / Energy Plateau & ROI Contraction** | **15%** | Pre-training scaling hits severe diminishing returns or energy bottlenecks; enterprises slash experimental AI budgets and demand strict financial ROI and smaller, cheaper models. | **Thrives:** Cost-optimization engineers, classical ML/data engineers, post-training specialists.<br>**Displaced:** Bloated AI teams burning GPU credits without measurable revenue impact. |
| **4. Rapid Recursive Self-Improvement (Singularity Shock)** | **5%** | Autonomous R&D agents compress decades of software and algorithmic progress into months, radically disrupting white-collar knowledge work and forcing heavy state regulation. | **Thrives:** AI safety/interpretability researchers, founders owning distribution and physical infrastructure. |

---

## Part 5: Crucial Blind Spots Most Engineers Miss

1. **Distribution & Domain Taste Beat Pure Technical Skill:** Tanay Kothari (voice UX), Michael Truell (editor latency), and Aravind Srinivas (cited answers) won not just because of model weights, but because they obsessed over **millisecond interaction loops** and user psychology. Pair full-stack engineering skills with a specific vertical (e.g., e-commerce logistics, healthcare, developer tools, or agri-tech).
2. **Own Your Code Under Scrutiny:** Top CS programs (such as CMU 15-445) and senior hiring loops now explicitly test **"Code Reasoning & Debugging"** without AI assistance. Use AI coding tools to move 5x faster, but never commit architecture you cannot explain and debug cold.
3. **Public Proof-of-Work Replaces Resumes:** A GitHub repository featuring a clean RAG/agent architecture with an automated **evaluation benchmark**, latency numbers, and a technical write-up carries far more weight than a generic resume line.

---

## Part 6: The 48-Week Full-Stack AI & Systems Roadmap (TypeScript + Python)

### Execution Rules
* **The Dual-Language Split:** **TypeScript** owns the surface (streaming UIs, MCP servers/clients, edge routing, type-safe state machines, and developer tools). **Python** owns the brain (model internals, PyTorch/Unsloth post-training, vLLM/SGLang inference engines, and statistical evaluation pipelines).
* **Weekly Commitment:** 15–20 hours/week (~2 hours on weekdays + 6–8 hours on weekends).
* **The Non-Negotiable Deliverable:** Every 4-week block ends with a deployed GitHub repository containing a `BENCHMARKS.md` file with measured latency, throughput, or accuracy metrics.

---

### Quarter 1: Systems, Data & Mathematical Foundations (Weeks 1–12)

#### Block 1: Neural Math & Autograd from Scratch (Weeks 1–4)
* **Week 1:** Linear algebra & matrix calculus refresher (Jacobians, chain rule over tensors, broadcasting). Study Andrej Karpathy's *Micrograd* and implement scalar + tensor automatic differentiation in pure Python/NumPy.
* **Week 2:** Loss functions (cross-entropy, KL divergence), optimizers (SGD with momentum, AdamW weight decay math), and initialization schemes (Xavier/Kaiming). Complete Stanford CS231n Assignment 1 (two-layer neural net & softmax classifier in pure NumPy).
* **Week 3:** Convolutional and normalization layers from scratch—implement BatchNorm, LayerNorm, RMSNorm, and backward passes without PyTorch `autograd`. Verify numerical gradients against analytical gradients.
* **Week 4 (Ship Project 1):** Build **`tinygrad-ts-viz`** — a pure NumPy neural network training engine in Python paired with a Next.js + TypeScript real-time visualization dashboard streaming loss curves, gradient norms, and weight histograms over WebSockets.
* **Real-Life Outcome:** You stop treating neural networks as black boxes and can diagnose *why* a gradient exploded or loss plateaued rather than blindly tweaking hyperparameters.

#### Block 2: Storage Engines, Vector Indexing & Data Pipelines (Weeks 5–8)
* **Week 5:** Watch CMU 15-445 (Lectures 1–6) on disk-oriented storage, slotted pages, buffer pool managers, and B+ tree indexing. Inspect actual PostgreSQL query execution plans (`EXPLAIN ANALYZE`) on 1M+ rows.
* **Week 6:** High-dimensional vector math & indexing internals. Implement exact k-NN, Product Quantization (PQ), and an **HNSW (Hierarchical Navigable Small World)** graph index from scratch in Python/TypeScript to understand recall vs. latency trade-offs.
* **Week 7:** Production hybrid storage with PostgreSQL + `pgvector`. Combine dense embeddings with sparse lexical search (`tsvector` / BM25) using Reciprocal Rank Fusion (RRF).
* **Week 8 (Ship Project 2):** Build **`hybrid-search-bench`** — a containerized ingestion and retrieval service (FastAPI + PostgreSQL/`pgvector`) that indexes 100k technical documents and benchmarks p50/p95 query latency and Recall@10 across HNSW `ef_search` parameters.
* **Real-Life Outcome:** You can diagnose *why* a vector query spiked to 800ms in production and fix index recall bottlenecks without paying for overpriced managed vector databases.

#### Block 3: Async Concurrency, Profiling & Typed Infrastructure (Weeks 9–12)
* **Week 9:** Python concurrency internals (`asyncio` event loops, multiprocessing vs. free-threaded Python, memory profiling with `tracemalloc`) vs. Node.js/TypeScript worker threads and streams.
* **Week 10:** End-to-end type safety across the boundary. Define strict schemas using **Zod** (TypeScript) and **Pydantic v2** (Python), enforcing deterministic JSON contracts for structured LLM outputs.
* **Week 11:** Network & I/O optimization: Server-Sent Events (SSE) backpressure handling, connection pooling (`pgbouncer` / `asyncpg`), and Redis semantic caching.
* **Week 12 (Ship Project 3):** Build **`stream-gateway`** — a high-concurrency TypeScript API gateway (Node/Bun) fronting a Python worker pool with rate limiting, token-bucket budgeting, semantic caching, and zero-drop SSE token streaming.
* **Real-Life Outcome:** Your AI backend handles concurrent bursts cleanly without event-loop blocking, dropped streams, or runaway API bills.

---

### Quarter 2: Model Internals, Post-Training & Inference Engineering (Weeks 13–24)

#### Block 4: Transformer Architecture & Pre-Training Mechanics (Weeks 13–16)
* **Week 13:** Tokenization internals. Implement a Byte-Pair Encoding (BPE) tokenizer from scratch (following Karpathy's `minbpe`) and analyze token fertility across English, code, and Indic/multilingual text.
* **Week 14:** Implement a decoder-only Transformer (GPT/Llama-3 architecture) from scratch in PyTorch: RoPE (Rotary Position Embeddings), Grouped-Query Attention (GQA), SwiGLU, and pre-normalization.
* **Week 15:** Master **KV-Cache memory math** ($2 \times \text{layers} \times \text{heads} \times \text{head\_dim} \times \text{seq\_len} \times \text{bytes}$) and implement a working KV-cache generation loop that cuts autoregressive token latency.
* **Week 16 (Ship Project 4):** Train and release **`nano-domain-lm`** — a custom 125M–350M parameter Transformer trained on a curated code/domain dataset (via cloud GPU / Colab), complete with a benchmark report comparing validation loss and tokens/sec with and without KV-caching.

#### Block 5: Fine-Tuning & RL Post-Training with GRPO (Weeks 17–20)
* **Week 17:** Supervised Fine-Tuning (SFT) vs. Parameter-Efficient Fine-Tuning (**LoRA & QLoRA**). Learn rank selection, target module projection (`q_proj`, `v_proj`, `gate_proj`), and catastrophic forgetting mitigation using **Unsloth**.
* **Week 18:** Preference alignment & reasoning post-training. Study **DPO (Direct Preference Optimization)** and **GRPO (Group Relative Policy Optimization)**—how verifiable reward functions train models to reason without a separate critic network.
* **Week 19:** Dataset curation & synthetic data distillation. Generate, filter, and deduplicate a 5,000-example verifiable reasoning/extraction dataset using a frontier teacher model.
* **Week 20 (Ship Project 5):** Fine-tune an open-weight 7B/8B model (e.g., Qwen or Llama) using **Unsloth + GRPO** for a strict deterministic task (e.g., complex SQL generation or structured JSON extraction), proving accuracy gains over the base model and a prompt-engineered frontier baseline.

#### Block 6: High-Throughput Inference Serving & Quantization (Weeks 21–24)
* **Week 21:** Serving engine architectures: Continuous batching, **PagedAttention** in **vLLM**, and **RadixAttention** (prefix-tree KV reuse) in **SGLang**.
* **Week 22:** Weight & KV quantization (FP8, AWQ, GPTQ, NVFP4) and constrained decoding (`xgrammar` / JSON schema FSMs) to guarantee 100% valid JSON output with near-zero overhead.
* **Week 23:** Speculative decoding (draft-target model pairing) and multi-LoRA adapter hot-swapping on a single GPU instance.
* **Week 24 (Ship Project 6):** Deploy **`infer-bench-stack`** — self-host your fine-tuned model via **SGLang** or **vLLM**, build a TypeScript load-testing harness, and publish a benchmark comparing TTFT (Time to First Token), ITL (Inter-Token Latency), and cost per 1M tokens across FP16 vs. FP8/AWQ.
* **Quarter 2 Real-Life Outcome:** Instead of paying $15,000/month in frontier API calls for a specialized task, you fine-tune and quantize an open-weight 8B–32B model running at sub-200ms latency on a single GPU node with higher domain accuracy.

---

### Quarter 3: Production Agentic Architecture & Context Engineering (Weeks 25–36)

#### Block 7: Context Engineering & Advanced Retrieval (Weeks 25–28)
* **Week 25:** Context rot and the "lost-in-the-middle" phenomenon. Design token-budgeted context assemblers that prioritize high-signal state over raw chat history dumps.
* **Week 26:** Multi-stage retrieval pipelines: AST-aware code chunking / semantic document chunking, query decomposition, hybrid retrieval, and cross-encoder reranking (e.g., BGE-Reranker / Cohere).
* **Week 27:** Episodic vs. semantic agent memory. Build a PostgreSQL-backed memory store that extracts, updates, and invalidates user/entity facts asynchronously.
* **Week 28 (Ship Project 7):** Build **`context-engine-rag`** — a technical documentation and codebase Q&A system featuring AST chunking, hybrid search + reranking, inline citation verification, and a Next.js split-pane source inspector.

#### Block 8: MCP Servers & Deterministic Tool Execution (Weeks 29–32)
* **Week 29:** Master the **Model Context Protocol (MCP)** specification using the official `@modelcontextprotocol/sdk` (TypeScript) and `mcp` (Python) SDKs.
* **Week 30:** Build production MCP servers exposing typed **Tools**, dynamic **Resources**, and reusable **Prompts** over `stdio` and Streamable HTTP transports.
* **Week 31:** Idempotency, retries, and sandboxing. Ensure every mutating tool call uses idempotency keys, transactional rollbacks, and isolated execution sandboxes (Docker / E2B).
* **Week 32 (Ship Project 8):** Build **`ops-mcp-suite`** — a production TypeScript MCP server connecting an AI agent to PostgreSQL, GitHub, and a payment/order database with read/write role separation and strict schema validation.

#### Block 9: Stateful Multi-Agent Workflows & Security Guardrails (Weeks 33–36)
* **Week 33:** Replace fragile "while-loop agents" with explicit **state machines** (LangGraph or a custom TypeScript finite-state orchestrator) featuring durable checkpointing and crash recovery.
* **Week 34:** Human-in-the-loop (HITL) interrupts: Pause graph execution on high-risk actions (e.g., refunds > ₹5,000 or database writes), persist state, and resume cleanly via webhook/UI approval.
* **Week 35:** Adversarial security: Defend against indirect prompt injection (taint-tracking untrusted retrieved text vs. system instructions), PII redaction, and row-level security in retrieval.
* **Week 36 (Ship Project 9 — Flagship Vertical Agent):** Build an end-to-end vertical agent (e.g., an **E-Commerce Return/RTO Triage & Resolution Agent** or **Automated PR Security & Bug Reviewer**) with Next.js approval dashboards, deterministic state transitions, and full audit trails.
* **Quarter 3 Real-Life Outcome:** You build autonomous enterprise workflows that safely execute real database mutations with audit logs, human approval gates, and zero unauthorized data leaks.

---

### Quarter 4: Evaluation Engineering, Observability & Capstone (Weeks 37–48)

#### Block 10: Error Analysis & Golden Datasets (Weeks 37–40)
* **Week 37:** Adopt the Hamel Husain / Shreya Shankar evaluation workflow: Collect 100+ real failure traces from Project 9 and perform **open coding** to build a domain-specific failure taxonomy (retrieval miss, tool argument error, hallucinated policy, refusal).
* **Week 38:** Curate a version-controlled **Golden Dataset** (inputs, retrieved context, expected tool trajectories, and reference outputs) stored in Git/Langfuse.
* **Week 39:** Deterministic assertions first: Write fast Python/TypeScript code evaluators for schema validity, citation grounding, tool call order, and latency budgets.
* **Week 40 (Ship Project 10):** Release **`agent-eval-harness`** — a CLI and Python/TS test runner that executes your golden dataset against any model/prompt change and outputs a diff report of pass/fail rates by failure category.

#### Block 11: LLM-as-a-Judge Calibration & OpenTelemetry Tracing (Weeks 41–44)
* **Week 41:** Build binary (Pass/Fail) **LLM-as-a-Judge** evaluators for subjective criteria (tone, policy adherence) and calibrate them against human labels using **Cohen's Kappa ($\kappa > 0.80$)** to prevent judge drift.
* **Week 42:** Full-stack distributed tracing with **OpenTelemetry** + **Langfuse**, linking Next.js frontend user actions to backend agent spans, token counts, and dollar/INR cost per trace.
* **Week 43:** Model routing & fallback cascades: Route simple queries to fast, cheap quantized models and escalate low-confidence or complex reasoning traces to frontier models automatically.
* **Week 44 (Ship Project 11):** Integrate a **GitHub Actions CI/CD Evaluation Gate** into Project 9 that automatically blocks pull requests if prompt or retrieval edits regress golden-set accuracy by >2% or spike p95 latency.

#### Block 12: Capstone Production Launch & Public Proof-of-Work (Weeks 45–48)
* **Week 45:** Harden your flagship system (Project 9 + Project 11) for multi-tenant production: tenant isolation, per-org rate limits, billing/token metering, and graceful degradation.
* **Week 46:** Run chaos & adversarial red-team benchmarks (prompt injection suites, malformed tool responses, upstream API timeouts) and document recovery behavior.
* **Week 47:** Write a deep-dive engineering blog post (with architecture diagrams, latency histograms, cost-per-task breakdowns, and GRPO/eval trade-offs) and record a 3-minute technical walkthrough.
* **Week 48 (Capstone Launch):** Publish the complete open-source monorepo (TypeScript frontend/MCP + Python inference/evals) with reproducible Docker Compose setup and live benchmark dashboards.
* **Quarter 4 Real-Life Outcome:** You become the engineer leadership trusts to ship AI to production—proving with statistical rigor that a prompt or model change improved task completion from 78% to 94% while cutting inference spend by 40%.