# The 4-Level AI Engineer Roadmap

A structured, four-stage progression from core software foundations to shipping production AI systems and landing an AI engineering role (based on Sajad's roadmap).

---

## Level 1: Python, SQL & API Foundations
Build reliable software and data plumbing before diving into model orchestration.

* **Python:** Focus on building real scripts rather than getting stuck in passive tutorials. Major AI tooling—PyTorch, the OpenAI SDK, Hugging Face, and LangChain—is Python-first.
* **SQL:** Master data retrieval and shaping using core commands—specifically `SELECT`, `WHERE`, and `JOIN`s across tables.
* **API Architecture:** Understand the request-response lifecycle (comparing an API to a bank ATM window rather than direct vault access) so you can reliably interact with external model endpoints.

---

## Level 2: Harnessing AI Models (The CAM Framework)
Learn how to control, integrate, and run AI models directly in your code.

* **C — Context Engineering:** Go beyond single-turn prompt wording by designing persistent system prompts and "master prompts" that define role, constraints, and environment context.
* **A — AI APIs:** Build hands-on scripts using the OpenAI and Anthropic APIs (e.g., a Python script that ingests a local text file, parses it, and outputs a three-sentence summary, translation, or action-item list).
* **M — Models (Open-Source):** Download and run pre-trained models locally via **Hugging Face** across modalities (text classification, image generation, 3D modeling).
* **Structured Practice:** Follow an end-to-end developer curriculum (such as DataCamp's *Associate AI Engineer for Developers* track alongside Python and SQL fundamentals) to tie APIs, Hugging Face, LangChain, and vector databases into resume-ready projects.

---

## Level 3: Shipping Real AI Systems
Move from local prototypes to reliable, cost-controlled production applications.

* **Retrieval-Augmented Generation (RAG):** Connect LLMs to private company data by splitting documents into chunks, generating embeddings, storing them in a vector database, and retrieving relevant chunks at query time.
* **Agents & MCP:** Build multi-step autonomous workflows where specialized agents read docs, write/review code, generate tests, and execute actions across external tools (e.g., pushing code to GitHub, opening pull requests, and messaging on Slack via Model Context Protocol).
* **Deployment:** Containerize applications and dependencies with **Docker** and deploy them to cloud infrastructure (**AWS** or **GCP**).
* **Evaluation & Governance:**
  * **Evaluation:** Measure reliability and hallucinations using **DeepEval**, and track user behavior and drop-offs with **PostHog** or **Amplitude**.
  * **Governance & Cost Control:** Implement **model routing**—sending simple queries to lightweight, low-cost models and reserving expensive frontier models for complex reasoning.

---

## Level 4: Landing the AI Engineer Job
Turn technical skills into undeniable proof of work and recruiter visibility.

* **Build Standout Capstone Projects:** Skip basic tutorial clones and build complex systems:
  * An **autonomous multi-agent system** that plans, coordinates, and completes complex multi-step tasks independently.
  * A **Large Language Model (LLM) built from scratch** to demonstrate deep understanding of transformers, agent orchestration, and model optimization.
* **Build in Public & Network:**
  * Post ongoing progress and unfinished builds consistently on **LinkedIn** to build a public trail that attracts inbound recruiter outreach.
  * Attend local tech meetups and conferences, and proactively reach out for connections and referrals.

---

## Roadmap Summary Matrix

| Level | Core Focus | Key Tools & Concepts | Concrete Milestone |
| :--- | :--- | :--- | :--- |
| **1. Foundations** | Core data & code plumbing | Python, SQL (`SELECT`, `WHERE`, `JOIN`), REST APIs | Query databases and call external APIs cleanly |
| **2. Harnessing Models** | **CAM** (Context, APIs, Models) | System/master prompts, OpenAI/Anthropic APIs, Hugging Face | Text-summarization/translation CLI + local open-weight model runs |
| **3. Shipping Systems** | Production architecture & ops | Vector DBs (RAG), Agents, MCP, Docker, AWS/GCP, DeepEval, PostHog, Model Routing | Containerized, evaluated cloud app with cost routing |
| **4. Getting Hired** | Proof of work & visibility | Multi-agent capstone, LLM from scratch, LinkedIn posts, meetups | Public portfolio trail + outbound referrals |
