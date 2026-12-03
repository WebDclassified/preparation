# Essential Skills for Becoming an AI Engineer (IBM Technology)

A structured breakdown of Cedric Clyburn's 3-tier AI engineering skill stack, core role distinctions, and high-impact portfolio projects.

---

## 1. The Shifting Role & Judgment Over Syntax
* **Degrees vs. Practical Judgment:** You no longer strictly need a computer science degree to become an AI engineer. Because AI coding tools easily generate syntax, the real differentiator is engineering judgment—knowing how to structure applications, what to build, and why one architectural approach beats another.
* **ML Researcher vs. AI Engineer:**
  * **ML Researcher:** Uses advanced math and graduate degrees to train foundation models from scratch ("building the engine").
  * **AI Engineer:** Wires existing frontier or open-source models into real-world products using data, external tools, memory loops, and guardrails ("building the car").

---

## 2. The 3-Tier AI Engineering Skill Stack

### Tier 1: Core Software Foundations
Skipping the basics leads to constant rework when handling data and infrastructure.
* **Python:** You don't need to be a Python wizard, but you must be fluent enough to read and audit agent-generated code and work with underlying libraries like PyTorch and TensorFlow.
* **Git, CLIs & Linux:** Most AI tooling and production deployments run on Linux, making version control and command-line fluency essential.
* **APIs:** Every AI product relies on structured API calls—programmatically querying models, parsing responses, and handling rate limits.

### Tier 2: Applied AI Systems
* **Embeddings & Vector Search:** Converting text (such as PDFs) into numerical vectors allows systems to search by semantic meaning rather than rigid keywords.
* **Retrieval-Augmented Generation (RAG):** Documents are chunked, embedded, and stored in a vector database. At query time, relevant chunks are retrieved and injected into the LLM's context window so it answers using private company or legal data rather than hallucinating.
* **AI Agents & Tool Use:** Unlike static workflows that follow a fixed `Step A → B → C` path, agents dynamically choose tools, observe outputs, and iterate in a reasoning loop to execute actions.

### Tier 3: Production Deployment & Operations
* **Containerization & Kubernetes:** Packaging agents (and occasionally models) into containers to deploy reliably across hybrid cloud or bare-metal environments.
* **Observability:** Tracing multi-step agent calls across databases and tools to audit why an agent reached a specific decision.
* **Monitoring:** Tracking token consumption, controlling API spend, and enforcing security guardrails in production.

---

## 3. Three High-Impact Portfolio Projects
To stand out to employers, build projects around the most common enterprise use cases:
1. **Grounded RAG Knowledge Systems:** Internal Q&A assistants for HR policies, hospital protocols, or customer support.
2. **Database & Analytics Agents:** Tool-equipped agents that query live databases and generate visualizations normally requiring a subject-matter expert.
3. **Developer Velocity & Deployment Tooling:** AI-assisted workflows that help engineering teams ship production code in hours instead of weeks.

---

## Roadmap Summary Matrix

| Tier | Core Focus | Key Tools & Concepts | Concrete Milestone |
| :--- | :--- | :--- | :--- |
| **Tier 1: Foundations** | Core software & OS plumbing | Python, Git, CLIs, Linux, REST APIs | Read/audit Python code, manage repos, and handle API calls + rate limits |
| **Tier 2: Applied AI** | Grounded data & autonomous loops | Embeddings, Vector Search, RAG, AI Agents, Tool Use | Build a chunked RAG pipeline and a tool-calling reasoning agent |
| **Tier 3: Deployment & Ops** | Production reliability & scale | Docker, Kubernetes, Observability, Token/Security Monitoring | Containerize, deploy, and trace an agent in cloud/hybrid environments |
