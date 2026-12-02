# AI-Companion Roadmap: Data + AI Engineering in 18 Months

**Goal:** Build durable, demonstrable foundations across data engineering, data science, and AI engineering while treating an AI coding assistant as a normal development companion. AI may draft most implementation code; you remain responsible for the problem, requirements, data, review, tests, debugging, and what gets shipped.

This is a practical, adaptive plan, not a guarantee of a job or a claim that one fixed syllabus is best for everyone. The right pace depends on your starting skill, available time, location, and target employers.

## The central design

Learn one shared foundation, then apply it repeatedly through **one evolving project**. Each phase adds a new layer to the same product:

> raw data → clean data → analysis/model → reliable pipeline → AI feature → deployed and evaluated product

Use AI as a pair programmer and tutor throughout. The goal is not to prove that you typed every line yourself; it is to become good at directing AI, recognizing incorrect output, testing changes, and owning the resulting system. AI can accelerate implementation, but it does not remove the need to understand requirements, data, metrics, failure modes, privacy, or trade-offs.

That structure keeps Python, SQL, statistics, testing, and engineering in active use while new topics are introduced. By Month 15, you should have a working sample of all three disciplines. In Months 16–18, choose a primary job-search emphasis while keeping the other skills alive in the same project.

**Time assumption:** 10–15 focused hours per week (roughly 780–1,170 hours over 18 months). AI may shorten boilerplate work, but do not shorten the review, retrieval, testing, and debugging time. At under 8 hours a week, keep the order and extend the timeline. If you already pass a phase’s cold-start test, skip its introductory lessons—but still do the phase’s project and review work.

**Target by Month 18:** practical, junior-level evidence across data pipelines, statistical/ML analysis, and AI applications; deeper evidence in at least one selected track. This does **not** mean expert mastery of all three or guaranteed employment.

---

## AI-first, human-owned development workflow

Assume an assistant can draft a large share of the code. Your professional value comes from choosing the right task, giving the assistant enough context, catching wrong assumptions, and proving the result works.

### Who owns what

| You own | AI can help with |
|---|---|
| User problem, scope, acceptance criteria, data permissions, architecture decisions, metric choice, risk tolerance, and release decision. | Boilerplate, first drafts, small implementation patches, test scaffolding, documentation drafts, SQL/Python suggestions, and explanations. |
| Whether the data and answer are valid; which failures matter; whether the feature is safe and useful. | Alternative designs, edge-case suggestions, code review checklists, mock interviews, and practice questions. |
| Verifying every important change by running it, checking tests, and inspecting behavior. | Finding likely bugs or gaps—but an AI review is only another opinion, not proof. |

### Repeat this cycle for every project feature

1. **Write the task first:** describe the user, inputs/outputs, constraints, and acceptance tests in your own words.
2. **Ask for a plan before code:** have the assistant inspect the relevant repository context, restate the task, list assumptions, and propose the smallest safe change. Correct its assumptions.
3. **Generate a small patch:** one behavior at a time; ask it to add focused tests and explain changed files. Avoid “build the whole application” prompts.
4. **Review the diff:** check data assumptions, edge cases, dependencies, security/privacy implications, and whether tests assert real behavior rather than merely repeat the implementation.
5. **Run it yourself:** execute tests, lint/type checks where available, manual acceptance tests, and failure cases. Verify external facts and citations against primary sources.
6. **Retrieve and explain:** before asking for a code explanation, state what you think the code does. Then ask questions until you can explain and modify it.
7. **Record the result:** keep acceptance criteria, commands, data schema, architecture decisions, and known failures in the repository—not only in chat history.

A feature is **not complete** because the AI generated code or the tests passed. It is complete when you can show the requirement, explain the implementation, reproduce the checks, identify limitations, and make a small change safely.

### Reusable prompts

- **Plan:** “Restate this task and acceptance criteria. Inspect only the relevant files. List assumptions, risks, and the smallest implementation plan. Do not edit yet.”
- **Implement:** “Implement only the approved plan. Make a small diff, add tests for the acceptance criteria and important failure cases, and summarize changed files and remaining risks.”
- **Review:** “Review this diff for incorrect assumptions, missing edge cases, security/privacy concerns, and tests that do not prove behavior. Report findings first; do not rewrite the code.”
- **Tutor:** “Quiz me on this concept one question at a time. Give hints before solutions. After my attempt, correct it and give me a small coding task that applies it.”
- **Debug:** “Given this reproduction and error, list plausible causes and a minimal test for each. Do not change unrelated code. Explain what evidence would confirm the root cause.”

Do not paste secrets, confidential data, or code you are not authorized to share. Check licenses and dependency changes. Do not treat a second AI review as independent validation.

---

## What the source roadmaps contributed

| Source | Useful contribution | How this plan handles it |
|---|---|---|
| `career_in_ai_data_2026_2036.md` | A staged 18-month plan, target-role selection, and realistic emphasis on deliverables. | Main time horizon and sequence; the new plan adds cumulative projects and retention checks. |
| `AI_Data_Career_Blueprint_2026_2036.md` | Progression from software foundations through data, ML, AI, and production. | Keep the full-stack progression; trim its 24-month breadth to a shared foundation plus one specialty. |
| `AI-Data-Career-Roadmap-Next-Decade.md` | Specific project ideas, exit tests, build-first practice, and portfolio criteria. | Keep independent build tests and project evidence; reduce its large project count and treat its market/salary claims as unverified forecasts. |
| `2026-2036_engineering_career_intelligence_report.md` | Strong software-engineering, database, reliability, security, and operations practices. | Include the practices, but not the report’s personalized assumptions about degree, location, TypeScript/Node experience, or existing projects. |
| `ai_systems_engineering_career_blueprint_2026_2036.md` | Evaluation, tracing, failure analysis, and benchmark habits. | Use these in the capstone; defer its advanced inference, GRPO, and custom-index work until there is a relevant specialization. |
| `the-real-career-map-engineering-in-the-ai-decade-2026-2036 (1).md` | Strong proof-of-work and evaluation-first principles. | Keep the focus on measurable work; do not treat its confident market and personal-outcome estimates as established probabilities. |
| `ai_engineer_roadmap.md` | A simple foundations → ML → projects → production → career structure. | Keep the simple progression; replace the tutorial-heavy resource list with fewer project briefs and acceptance tests. |
| `ultimate_ai_career.md` | None. | Empty file (0 bytes). |

The source reports disagree about whether the learner is a beginner or already has substantial software experience. This plan therefore starts with a test, not an assumed biography. It also avoids assuming a country or job market; local job descriptions are part of the first-month research.

---

## Research-informed learning system: learn, recall, apply, revisit

Forgetting is normal. The answer is not to study every old topic every day; it is to revisit the important skills after a delay, retrieve them from memory, and use them in new contexts.

### Weekly learning loop

For each new skill:

1. **Understand:** use one explanation, worked example, documentation source, or AI tutor.
2. **Reproduce:** ask AI to draft a small example, then inspect it and run it; do not accept code you cannot trace.
3. **Retrieve:** before prompting, explain the key idea or sketch the solution from memory. Then use AI feedback to correct gaps.
4. **Apply:** use it in the evolving project, with AI-assisted implementation where useful.
5. **Review:** revisit it later with a short test or code change; let AI quiz you, but answer before seeing hints or solutions.

Use a starter review schedule of **the next day, about one week later, about one month later, and about one quarter later**. These are practical reminders, not scientifically optimal intervals for every skill. If a review is easy, lengthen the gap; if you cannot retrieve the idea, shorten the gap and use a worked example before trying again.

### Cumulative-work rules

- Keep one main repository and one chosen domain. New phases extend the system rather than replacing it with unrelated tutorial projects.
- Reserve at least **2 hours per week** for old skills: cold SQL queries, Python debugging, tests, statistics explanations, or a small improvement to an earlier feature.
- At the end of each month, do a **60–120 minute cold-start task** without copying a tutorial. You may use AI, but first write the plan and acceptance tests yourself; then review the generated patch and prove it works. Example: ingest a fresh CSV, validate it, write a query, and explain the metric.
- At the end of each quarter, change one requirement in the project. This forces transfer rather than memorization of the exact original solution.
- Keep a short “mistakes and fixes” log. Turn repeated mistakes into tests or review questions.
- Do not interleave every topic randomly. Learn a new concept enough to understand it first; then mix related problems (for example, choosing metrics for balanced vs. imbalanced data) so you practice recognizing which method applies.

This approach is grounded in evidence for retrieval practice and spacing, but the evidence is not a personalized guarantee. A 2013 review rated practice testing and distributed practice among the more useful general techniques. A 2026 meta-analysis also found benefits in authentic primary/secondary classrooms, while noting substantial moderators and heterogeneity. That classroom evidence does not directly prove the ideal schedule for an adult learning software engineering; the roadmap uses it as a sensible design principle, then checks progress through actual coding and project performance.

---

## The flexible portfolio project

### Choose a domain in Month 1

Pick a problem area with both **structured data** (CSV/API/tables) and **public reference documents** (guides, regulations, manuals, or reports). Examples: public transit, energy, weather/climate, agriculture, open government services, or education resources. Prefer a domain related to jobs you may apply for. Use public or synthetic data; avoid personal, confidential, or high-stakes data.

### Example project: Community Data and Guidance Explorer

A small application that helps a user inspect a public dataset, see a clearly qualified analysis or prediction, and ask questions about a linked set of public documents with citations. It is intentionally **decision support**, not an autonomous decision maker.

The same project demonstrates three different kinds of work:

- **Data engineering:** ingest, validate, transform, store, schedule, recover, and document data.
- **Data science:** define a question, explore uncertainty, establish a baseline, evaluate models, and explain limitations.
- **AI engineering:** retrieve evidence, ground generated answers, evaluate failures, and operate the feature with cost and safety controls.

You can choose a different project domain. Keep the same engineering requirements and evidence standards.

---

## The 18-month plan

### Month 1 — Diagnostic, project charter, and first working artifact

**Learn / check**
- Record current ability in Python, SQL, Git, command-line use, debugging, statistics, and writing.
- Review 20–30 local postings across data engineer, data analyst/scientist, and AI/software roles. Record repeated requirements, credentials, and experience—not just fashionable tools.
- Set up Python, Git, a virtual environment, tests, and a local database.

**Project 0 — Domain charter and data probe**
- Write a one-page problem statement: who has the problem, what question the system will answer, and what it will explicitly not decide.
- Find one public structured dataset and a few relevant public documents. Record their source, license/terms, update frequency, missing fields, and limitations.
- Write a Python script that reads the dataset and reports row count, columns, missing values, duplicate rows, and date range.

**Definition of done:** A fresh checkout runs with documented steps. You can explain the chosen domain, data risks, and one useful question. If Python basics are already solid, use this month to establish tests, data quality, and a sharper problem definition.

### Months 2–3 — Python, SQL, and software fundamentals

**Learn**
- Python functions, collections, files, modules, exceptions, type hints, environments, tests, and debugging.
- Git, terminal basics, logs, and fundamental data structures/algorithmic complexity.
- SQL filtering, joins, aggregation, CTEs, window functions, schema design, and basic indexes.
- HTTP, JSON, and the request/response model for APIs.
- Applied math in context: vectors, averages/variance, probability, derivatives, and gradients.

**Project 1 — Tested data-ingestion and reporting tool**
- Extend Project 0 to parse the source data into a clean, documented schema.
- Validate required columns, types, date formats, duplicates, and missing values. Produce a clear error report for invalid input instead of silently dropping it.
- Load valid records into SQLite or PostgreSQL and answer five domain questions with SQL.
- Add tests for clean input, malformed input, duplicate records, empty input, and rerunning the import.
- Write a small report or chart from the cleaned data.

**Definition of done:** From a clean environment, another person can run the import, tests, and SQL/report steps. Starting from a blank change request, you can specify a small change, direct an AI-generated patch, review and modify it, and explain the main functions.

### Months 4–5 — Data science: analysis, statistics, and classical ML

**Learn**
- pandas/NumPy, visualization, distributions, sampling, confidence intervals, and basic hypothesis testing.
- Regression/classification, a simple baseline, train/validation/test splits, cross-validation, leakage, and error analysis.
- Choose metrics to match the decision: for example, precision/recall when false positives and false negatives have different costs.
- Distinguish prediction from causal explanation. Do not claim an intervention caused a change without a suitable design.

**Project 2 — Decision brief plus reproducible ML experiment**
- Define one narrow question using the same domain data: forecast a quantity, classify a documented category, or detect an anomaly.
- State the intended user and what action the result might inform. Do not choose a target merely because a model can predict it.
- Start with a simple baseline; compare it with at least two reasonable methods using a defensible split. For time-dependent data, use a time-based split.
- Inspect at least 20 errors or representative cases. Include uncertainty, data limitations, and what evidence would change your recommendation.
- Keep data preparation and training reproducible; add tests for the transformations and split logic.

**Definition of done:** A reviewer can reproduce the analysis, understand the metric and baseline, and see examples where the model fails. A high score without valid evaluation does not pass.

### Months 6–8 — Data engineering: make the data dependable

**Learn**
- Ingestion from a file/API, schemas, data modeling, transformations, quality tests, and SQL query plans at a basic level.
- Idempotency, retries, backfills, logging, and recovery. Learn one scheduler/orchestrator only if the project needs it.
- Docker basics and the difference between local development configuration and deployment configuration.

**Project 3 — Observable, recoverable pipeline**
- Ingest the chosen source on a schedule or with a repeatable command. Store raw data separately from cleaned/curated data.
- Add schema checks, row-count/freshness checks, a transformation into an analysis-ready table, and a documented data dictionary.
- Make a rerun safe. Support a backfill for a date range if the source allows it.
- Inject three failures: malformed data, source unavailable, and duplicate/replayed input. Record what happens and how to recover.
- Add a simple dashboard or query showing pipeline freshness and data-quality results.

**Definition of done:** A reviewer can rerun and recover the pipeline, inspect its data-quality report, and explain how a source/schema change is detected. Keep the ML report working on the pipeline’s output; do not copy data into a disconnected notebook.

### Months 9–10 — Model literacy: understand what you call

**Learn**
- PyTorch tensors, datasets, training loops, loss, gradient descent, overfitting, regularization, checkpoints, and reproducible experiments.
- Conceptual foundations of embeddings, tokenization, attention, and transformers.
- When to use a classical model, pretrained model, or hosted model API.

**Project 4 — Small model lab attached to the same domain**
- Train a small PyTorch classifier or regressor on a modest dataset; use synthetic or public data.
- Compare it with the Month 4–5 baseline. Keep the same evaluation split where appropriate.
- Save the model and experiment configuration. Record training time, hardware, metrics, and at least one failure or overfitting issue.
- Add one short memory-first implementation: sketch a minimal training loop or gradient-descent example before prompting. Then ask AI to critique or complete it, and explain the final version.

**Definition of done:** You can explain the training loop, reproduce the result, and say why the neural model is or is not justified. Training a transformer or large model from scratch is not required.

### Months 11–12 — AI engineering: retrieval, grounded answers, and evaluations

**Learn**
- Model API basics, structured outputs, prompts/context, token usage, latency, and cost.
- Document parsing, chunking, lexical/vector retrieval, citations, and refusal when evidence is weak.
- Evaluation sets, failure categories, regression tests, and human review. Build a baseline before adopting a framework.

**Project 5 — Cited document assistant**
- Index the public documents chosen in Month 1. For every answer, show the source passage and document link.
- Build a test set of at least 50 questions: answerable, unanswerable, ambiguous, and adversarial/misleading cases.
- Measure retrieval separately from answer quality. Include a simple keyword baseline, then test one meaningful retrieval improvement.
- Record failure examples, citation correctness, latency, and approximate cost. Do not use an LLM judge as the only evaluator; manually review a sample.
- Ensure the system can say it does not have enough evidence. Do not connect it to write-capable tools.

**Definition of done:** A repeatable evaluation command produces a report. You can show which change improved which metric, and name cases that still fail.

### Months 13–15 — Integrate, deploy, secure, and operate

**Learn**
- One Python API framework, Docker, CI, configuration/secrets, logs, basic metrics, and one deployment target.
- Authentication/authorization basics, rate limits, timeouts, privacy, data retention, and safe handling of model output.
- Operational evaluation: errors, latency, cost, data freshness, and user feedback.

**Project 6 — Deployed domain data/AI product (capstone v1)**
- Combine the pipeline, analysis/model, and cited document assistant behind a simple interface and API.
- Make the distinction clear between deterministic SQL/model results and generated text. Never let generated prose silently change source data.
- Add tests for the critical paths and a CI check. Keep a versioned evaluation set and show results for every meaningful prompt/retrieval/model change.
- Add request/error logs and track latency, cost, pipeline freshness, and feedback. Document how to disable the AI feature and restore a previous version.
- Test failure behavior: model/API unavailable, bad input, stale data, empty retrieval, malformed model output, and rate limiting.
- Use public/synthetic data for the demo, protect secrets, and check current API/cloud charges before deployment.

**Definition of done:** Another person can deploy or run the system from documented instructions, reproduce its evaluation, and understand known limitations. A public URL is useful, but a reliable local deployment is acceptable if hosting or privacy constraints make public deployment unsuitable.

### Months 16–18 — Flexible specialization, external feedback, and job evidence

By this point, keep the shared project intact and choose a **primary evidence track** based on interest, skills, and local opportunities. You are not deleting the other two foundations.

| Primary track | Add to the capstone | Evidence to show |
|---|---|---|
| Data engineering | Stronger orchestration, data contracts, backfill/recovery, warehouse modeling, permissions, and pipeline monitoring. | A dependable pipeline another person can operate; quality and freshness reports; recovery demonstration. |
| Data science / analytics | Better statistical design, uncertainty, experiment or forecast evaluation, stakeholder-focused visualization, and a decision memo. | A reproducible analysis whose conclusion is limited to what the data supports. |
| AI engineering | Better retrieval/answer evaluation, tool boundaries, observability, cost/latency controls, and human approval for any consequential action. | A deployed AI feature with a regression set, failure analysis, citations/grounding, and operating limits. |
| ML engineering / MLOps | Model packaging/serving, versioning, monitoring, rollback, and experiment tracking. | A reproducible model lifecycle with a measured deployment and rollback. |

**Do in every track**
- Get feedback from at least two people with relevant technical or domain experience; record and respond to the feedback.
- Make one meaningful collaboration contribution: a useful open-source fix/test/docs change, a team project, or a supervised work/internship task.
- Prepare a five-minute walkthrough: problem, user, data, architecture, baseline, results, failures, trade-offs, and your contribution.
- Start relevant conversations and applications before Month 18. Use actual responses to improve your portfolio and interview preparation.

**Final evidence pack**
- One cumulative project with a data pipeline, analytical/ML component, and AI feature.
- A clear README, architecture diagram, tests, setup steps, and data provenance.
- Separate evidence for each track: pipeline operations (DE), defensible analysis (DS), evaluated deployed behavior (AI engineering).
- A concise case study with measured results, limitations, and what you personally built.

**Final test:** Can you specify, direct, explain, test, debug, and operate the project—even if AI drafted much of its code? If not, reduce feature scope and strengthen the weakest part before adding tools.

### AI companion use by phase

| Phase | Ask the assistant to help with | You must personally verify or demonstrate |
|---|---|---|
| Month 1: domain/data probe | Suggest public-data sources, draft a parser, explain unfamiliar schema terms. | Source/license, data quality, problem choice, and whether the script reports the data accurately. |
| Months 2–3: Python/SQL foundations | Scaffold a small parser, propose test cases, explain stack traces, generate SQL practice questions. | Trace the code, change it safely, write/check queries, and explain tests and data flow. |
| Months 4–5: data science/ML | Draft exploratory plots or a baseline pipeline, critique assumptions, generate error-analysis templates. | Choose the question, split, metric, baseline, and interpretation; independently check leakage and representative errors. |
| Months 6–8: data engineering | Draft ingestion/transformation code, tests, schemas, and failure-injection ideas. | Run the pipeline, inspect data quality, trigger failures, recover/backfill, and verify idempotency. |
| Months 9–10: model literacy | Tutor tensor shapes and gradients, scaffold a small training loop, compare alternative explanations. | Explain the training process, reproduce the experiment, compare fairly with the baseline, and diagnose overfitting. |
| Months 11–12: retrieval/LLMs | Scaffold document parsing/retrieval and evaluation code; suggest unanswerable and adversarial test cases. | Verify the answer key and citations, manually review a sample, measure retrieval separately, and refuse unsupported answers. |
| Months 13–15: production capstone | Draft small API/UI/CI/deployment patches, tests, logs, and failure checklists. | Review every diff, run checks, verify permissions/secrets, test failures, monitor cost/latency, and decide what can ship. |
| Months 16–18: specialization/career | Run mock interviews, critique a resume/project walkthrough, identify gaps against postings. | Keep claims accurate, use human/practitioner feedback, and choose a track using local evidence and your interests. |

---

## Weekly routine that reinforces old skills

For a 12-hour week:

| Activity | Hours | Example |
|---|---:|---|
| Build current project | 5 | Implement a small end-to-end feature. |
| Learn one new concept | 2 | One course section or documentation topic, followed by a small example. |
| Cumulative retrieval | 2 | First answer from memory; then use AI as a quizmaster/reviewer. Rebuild an old function, write SQL, explain a metric, or debug a seeded fault. |
| Test, review, and document | 2 | Add tests, review failures, update the README/decision log. |
| Feedback and career research | 1 | Demo to someone, review local postings, or ask a practitioner one specific question. |

At 15 hours, add time to the active project or interview practice—not more parallel courses. At 8–10 hours, preserve all categories but reduce feature scope. Plan a lighter recovery week every 6–8 weeks; retention is not improved by burning out.

### Monthly mastery gate

Score each important skill from 0–3:

- **0:** cannot explain or perform it.
- **1:** can follow a worked example.
- **2:** can implement it independently with documentation and debug mistakes.
- **3:** can explain trade-offs, test edge cases, and apply it in a different context.

For a phase to count as complete, target at least **2** on its core skills and **2** on the previous phase’s skills. If an earlier skill falls below 2, schedule a short repair task in the next sprint. This is a coaching rule for the roadmap, not a validated psychometric scale.

### How to measure your AI-assisted engineering ability

Do not measure progress by how many lines you typed or by whether you can work without AI. Measure whether you can:

- Turn an ambiguous request into acceptance criteria and a small implementation plan.
- Give the assistant the relevant context without exposing private information.
- Review generated code and tests, identify a faulty assumption, and request a focused correction.
- Reproduce behavior, debug failures, and explain the system’s limits.
- Make a safe follow-up change and keep the project documentation current.

For portfolio work, describe the AI-assisted workflow accurately: what you designed, generated with AI, reviewed, tested, changed, and operated. Do not claim generated work as entirely hand-written or claim expertise you have not demonstrated.

---

## Career outcomes and probabilities: what can honestly be estimated?

### Personal job odds cannot be responsibly calculated from this roadmap

There is no research result that can turn “studied this roadmap for 18 months” into a reliable personal probability of getting a data/AI job. That estimate depends on starting ability, location, degree/credential requirements, language, portfolio quality, network, application volume, interview skill, and hiring conditions. The U.S. Bureau of Labor Statistics publishes occupational employment projections and openings, but these are **U.S.-level occupation forecasts**, not an individual applicant’s chance of being hired. The World Economic Forum’s Future of Jobs report is an employer survey about expected changes, not a probability model for a particular person.

So this document does **not** invent a probability for “you get hired,” nor does completing the plan guarantee an offer. It does define evidence-based readiness tests for each track and a practical way to update your own career odds from local data.

### Explicitly subjective labor-market scenario weights

One of the source reports supplied the following scenario weights as **planning judgments**, not statistically estimated probabilities. They are retained here only as a stress test; they are not a research-derived forecast and should not be interpreted as objective odds:

| Scenario used for planning | Weight | What it means for your plan |
|---|---:|---|
| Broad AI adoption with humans accountable for outcomes | 55% | All three paths can benefit: data quality and pipelines, sound analysis, and useful AI products. Build the shared foundation and integrated project. |
| Faster automation and a tighter junior pipeline | 25% | Routine reporting and generic wrappers may be less differentiating. Emphasize SQL, reliability, evaluation, domain knowledge, communication, and real user feedback. |
| Slower or uneven adoption | 15% | Keep strong non-AI value: data engineering, analytics, APIs, and ordinary software remain useful. Avoid betting the whole plan on one model vendor. |
| Major capability shift / unusually rapid disruption | 5% | Tools may change quickly. Transferable programming, data, statistical reasoning, and product judgment are the hedge. |

The weights sum to 100% for scenario planning only. They do **not** describe the probability of any one career outcome, and the first three scenarios may overlap in reality. A different analyst could reasonably choose different weights.

### How the scenarios affect each career direction

These are qualitative stress-test judgments, not measured probabilities of hiring or occupational growth:

| Labor-market scenario | Data engineering | Data science / analytics | AI engineering | Robust response |
|---|---|---|---|---|
| Broad AI adoption; human accountability remains important | More demand for usable, governed, reliable data is plausible. | Analysis and experimentation remain valuable when tied to decisions and domain knowledge. | More product work is plausible, but generic API wrappers are easy to copy. | Show data quality, evaluation, and outcomes in one system. |
| Faster automation; tighter junior pipeline | Routine ingestion may be automated; recovery, contracts, governance, and platform ownership differentiate. | Routine dashboards/model fitting are exposed; experimental design, causal reasoning, and domain interpretation differentiate. | Interest may rise, but entry competition and project cancellation risk also rise; evaluation and reliability matter. | Demonstrate independent implementation, testing, reliability, and user feedback—not only tool use. |
| Slower or uneven AI adoption | SQL, pipelines, and data operations remain useful across conventional software organizations. | Analytics and statistical reasoning transfer to non-AI work. | Fewer AI-only roles may exist; target adjacent software, data, and automation roles too. | Keep the portfolio useful without model APIs; maintain backend and data skills. |
| Major capability shift | Specific platforms may change; data contracts and systems thinking transfer. | Methods and business questions may change; statistical reasoning remains useful. | Model/framework-specific work may change fastest; evaluation and integration fundamentals still transfer. | Re-learn tools as needed while keeping the same domain problem and engineering evidence. |

External evidence supports monitoring change, not assigning personal odds: the WEF 2025 report surveys employers about expected skill change through 2030, while BLS projections describe U.S. occupation-level employment and openings. Neither measures the relative probability that an individual will enter these three tracks. The table above is an explicit planning interpretation, not a forecast produced by either source.

### Outcomes the roadmap can prepare you to demonstrate

These are **capability outcomes**, not employment guarantees. Each becomes credible only when its acceptance test is passed:

| Career direction | Evidence required before claiming readiness to apply |
|---|---|
| Data engineering | A repeatable pipeline with validated data, safe reruns, backfills/recovery, useful SQL models, and an operational explanation. |
| Data science / analytics | A clear question, reproducible analysis, appropriate baseline and test design, uncertainty/error analysis, and a decision-focused report. |
| AI engineering | A deployed or reproducibly runnable feature with an evaluation set, grounding/failure analysis, cost/latency measurements, and safe boundaries. |
| Hybrid data + AI role | One coherent system connecting trustworthy data, defensible analysis, and an evaluated AI feature—plus deeper evidence in the job’s primary area. |

### Update career likelihood using your own evidence

From Month 1, track a small local opportunity dataset: role, required skills, location, credential requirements, application date, response, interview stage, and feedback. Review it every quarter. From Month 10 onward, apply to a manageable number of roles that match your evidence and record conversion at each stage (application → screen → technical interview → offer). Small samples are noisy; use them to diagnose the bottleneck, not to claim a stable population probability.

- Few/no screens: improve role targeting, resume evidence, referrals, or credential fit.
- Screens but no technical interviews: practice explaining projects and fundamentals.
- Technical interviews but no offers: practice the specific gaps in feedback and re-test.
- Good interviews but few relevant openings: widen geography, titles, or adjacent software/data roles.

This turns career planning into an updateable process instead of relying on generic salary tables or one AI agent’s personal success percentage.

---

## Branching rules: keep the plan flexible

At Months 1, 6, 12, and 15, reassess using three inputs: **what you enjoy doing, what you can now demonstrate, and what local postings repeatedly request**.

- If you enjoy data reliability, SQL, and operations most, allocate the final block to data engineering.
- If you enjoy uncertainty, experiments, and explaining evidence, allocate it to data science/analytics.
- If you enjoy software products and evaluating probabilistic model behavior, allocate it to AI engineering.
- If a role demands a different secondary stack, add it after the shared foundation; do not learn Python, TypeScript, several clouds, and several orchestration frameworks simultaneously.
- If work, study, or family reduces available time, extend the timeline. Do not remove the review system or skip the project’s test/evaluation requirements.
- If you already have strong software skills, test out of Months 2–3 and use the time for statistics, data engineering, ML evaluation, and production operation.
- If you are starting from zero and have under 8 hours/week, plan for 24–30 months or more; the same learning goals cannot honestly be squeezed into 18 months just by watching faster.

---

## Curated resources

Use one main resource per skill and move on when you can pass the project check. Do not collect courses.

- **Python:** [CS50 Python](https://cs50.harvard.edu/python/) or the official Python tutorial.
- **Git/terminal/debugging:** [MIT Missing Semester](https://missing.csail.mit.edu/).
- **SQL:** [SQLBolt](https://sqlbolt.com/) for the first pass, then PostgreSQL documentation and practical query exercises.
- **Statistics/ML:** [scikit-learn tutorials](https://scikit-learn.org/stable/tutorial/index.html), plus a single structured ML course if needed.
- **Deep learning:** [PyTorch tutorials](https://pytorch.org/tutorials/); optionally fast.ai for a guided practical route.
- **LLMs:** [Hugging Face Learn](https://huggingface.co/learn) and the official documentation for the API/model used in the project.
- **Data engineering:** [DataTalks.Club Data Engineering Zoomcamp](https://datatalks.club/blog/data-engineering-zoomcamp.html); select modules that match the pipeline rather than treating every tool as mandatory.
- **Production AI:** [Full Stack Deep Learning](https://fullstackdeeplearning.com/) as a reference for deployment and evaluation.

Check current course contents, license/terms of datasets, provider pricing, and cloud free-tier conditions before use.

---

## Research and evidence notes

1. **Dunlosky et al. (2013), “Improving Students’ Learning With Effective Learning Techniques,”** *Psychological Science in the Public Interest*, 14(1), 4–58. Review of learning techniques; practice testing and distributed practice received high-utility ratings. [DOI](https://doi.org/10.1177/1529100612453266).
2. **Ruitenburg et al. (2026), “A Meta-Analysis of the Effectiveness and Boundary Conditions of Retrieval Practice, Distributed Practice, and Interleaved Practice in Authentic School Classrooms,”** *Educational Psychology Review*, 38, article 137. The meta-analysis covered 53 studies and 7,303 school students; average effects were positive but varied by context and practice/test conditions. It concerns school classrooms, not a direct experiment on adult software learners. [DOI](https://doi.org/10.1007/s10648-026-10225-5).
3. **Agarwal, Nunes, and Blunt (2021), “Retrieval Practice Consistently Benefits Student Learning,”** *Educational Psychology Review*, 33, 1409–1453. Systematic review of applied classroom research; supports low-stakes retrieval with feedback, while population/context still matter. [DOI](https://doi.org/10.1007/s10648-021-09595-9).
4. **Cepeda et al. (2006), “Distributed Practice in Verbal Recall Tasks,”** *Psychological Bulletin*, 132(3), 354–380. Meta-analysis showing spacing intervals interact with the delay until later testing; it does not establish one perfect review schedule for every practical skill. [DOI](https://doi.org/10.1037/0033-2909.132.3.354).
5. **U.S. Bureau of Labor Statistics, Occupational Projections and Worker Characteristics.** Useful for U.S. occupation-level projections, annual openings, education, and wages. It cannot determine an individual’s probability of getting hired and may not describe the user’s region. [Official table](https://www.bls.gov/emp/tables/occupational-projections-and-characteristics.htm).
6. **World Economic Forum, Future of Jobs Report 2025.** Employer-survey expectations about skill and job change through 2030; useful as a scenario input, not a measured personal outcome forecast. [Skills outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/3-skills-outlook/).

**Bottom line:** Build across data engineering, data science, and AI engineering through one cumulative system; use delayed recall and monthly cold-start tasks to keep earlier skills active; specialize only after collecting evidence. Use labor-market scenario weights to stress-test choices, and use your own local applications and feedback—not fabricated universal percentages—to estimate personal job prospects.
