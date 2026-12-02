# The Real Career Map: Engineering in the AI Decade

**What this is.** Not a motivational post. This is an evidence-based map built from three things I actually went and checked:

1. The educational backgrounds of **~40 people who are currently winning** — AI founders, research engineers, data engineers.
2. The **actual curricula** of the degree programs they came out of, course by course.
3. **Hard 2026 labour-market data** — postings, salaries, graduate counts, layoffs, junior-hiring collapse.

Then a roadmap with real outcomes attached to each step, and honest probabilities.

**How to read it.** Part 0 is the reality check and it is the most important part. Everything after it is only useful if you accept Part 0 first. If you read nothing else, read Parts 0, 3 and 4.

**One rule I've applied throughout:** where the evidence is thin, I say so instead of making it sound certain. There is a lot of confident nonsense circulating about AI careers; a report that never admits uncertainty is a report you shouldn't trust.

---

## Part 0 — The Reality Check

### 0.1 The single most important fact: the bottom rung of the ladder is being removed

This is not vibes. It is measured, in payroll microdata.

The Stanford Digital Economy Lab (Erik Brynjolfsson and co-authors, "Canaries in the Coal Mine?", updated August 2026) studied millions of ADP payroll records. Their finding: employment of **22–25 year olds in the most AI-exposed occupations is about 19% below** where it would have been had they tracked their less-exposed peers. There is **no comparable gap for experienced workers**. The mechanism is not firing — it is **not hiring**. Companies stopped posting the entry-level job.

Corroboration from the same ADP series: US software developers aged 22–25 are **down ~19% since November 2022**. Ages 26–30 are down 4%. Every age band over 30 is *up* — the 41–49 group by about 20%.

Read that again, because it reframes the entire question. **The danger is not that AI replaces you at 40. It is that AI removes the first job that would have made you competent by 40.**

### 0.2 The graduate pipeline vs. the opening pipeline

| Measure | Number | Source |
|---|---|---|
| US bachelor's degrees in computing, 2023–24 | ~121,800 | NCES/IPEDS provisional |
| Record CS bachelor's awarded by PhD-granting depts, 2024–25 | 32,266 (**+12.8% YoY**, +48.5% over 5 yrs) | CRA Taulbee 2025 |
| Annual US software-developer openings (2025–35 BLS vintage) | **95,300** (only 25,600 from growth) | BLS |
| Annual data-scientist openings | 24,800 | BLS |
| New-grad share of Big Tech hires | **7%** | SignalFire 2025 |
| Entry-level hiring at top tech firms vs 2019 | **−65%** | SignalFire 2026 |
| Entry-level hiring at early-stage startups vs 2019 | **−76%** | SignalFire 2026 |
| Recent CS grads unemployed | **7.0%** (vs 4.2% all recent grads) | NY Fed, Feb 2026 |

That last row is the tell. Recent CS grads have **high unemployment but low underemployment** (19.1%). A mismatch problem would show the reverse — lots of people in jobs below their level. Instead they are simply *outside* the door, not pushed down. The bottleneck is entry, not fit.

### 0.3 But demand for actual AI capability is genuinely exploding

The sceptics and the hype are both wrong in a specific way. Here is the real growth:

- Generative-AI skill postings in the US: **55 (Jan 2021) → ~10,000 (May 2025)**, a roughly 180× increase.
- Agentic-AI postings: **86,000+ in 2025**, skill mentions up 280% year on year, median salary **$153,000**.
- PwC's 2026 AI Jobs Barometer: US postings requiring AI skills rose **~66% in 2025** to over 1 million, 2.8% of all US postings.
- BLS revised data-scientist growth *up* (to +34.6% over 2024–34) while revising software-developer growth *down* (to +10.2%). Direction of travel: **less generic coding, more data/model work**.

So the shape of the market is: **a collapsing market for generic junior code production, and a booming market for people who can build and own AI systems end to end.**

### 0.4 The premium is real — but it is concentrated, not universal

Levels.fyi data (2,400+ US data points, late 2025 to mid 2026):

| Level | AI Engineer median total comp |
|---|---|
| Entry (L1) | $176,000 |
| Mid (L2) | $268,000 |
| Senior (L3) | **$382,000** |
| Staff (L4) | $509,000 |
| Principal (L5) | $633,000 |

An AI engineer at senior level earns roughly **+24% over a general software engineer** ($383K vs $310K).

**The caveat that nobody mentions.** One analysis of 832 US postings with published ranges (Oct 2026) found AI-native firms pay a median midpoint of **$295.5K vs $238K** elsewhere — but that 24% premium **falls to 9% once you exclude Anthropic and OpenAI**. The eye-watering numbers are two companies. Everywhere else, "AI engineer" is a 9–15% bump on a good software salary, not a different planet.

### 0.5 The capex-vs-revenue question nobody has answered

This matters for your planning because a correction would hit hiring.

- Sequoia's "$600B question": to justify one year of AI data-centre capex you need ~$600B of annual AI revenue; actual AI revenue was maybe $100B. (2024 back-of-envelope; directionally still live.)
- Goldman Sachs (Sept 2026): hyperscalers need roughly **$300B of annual AI revenue within a few years** just to break even on 2026–27 capex.
- MIT NANDA's famous "95% of AI pilots fail" (July 2025) — **treat this number with suspicion.** The same 95% figure is attached to four different denominators in different parts of the report, the numerator is never published, and the PDF was pulled from MIT's site. Its defensible core is narrower: about 5% of *custom enterprise* AI tools reach production.
- Counterweight: Anthropic's S-1 (Oct 2026) shows quarterly revenue going from $197M (Q4 2024) to **$17.0B (Q3 2026)**. That is real revenue, not a projection.

**Honest read:** the technology is real and the revenue at the frontier is real. The *valuation and capex* are running far ahead of the *diffuse enterprise revenue*. A correction in 2027–2029 is plausible. A correction does not delete the field; it deletes the marginal companies and the people who only learned to prompt.

### 0.6 The brutal base rates you should hold in your head

- 5-year business survival, all US businesses: **~49%** (SBA). 10-year: **~34%**.
- AI-specific businesses: ~**3 percentage points higher annual exit rate** than comparable non-AI businesses (Census Bureau working paper, 2024) — i.e. the field is *more* fragile than average, not less.
- Only ~**26.7%** of 2022 seed-stage companies reached a priced Series A after 15 quarters (Carta).
- Rate of new entrepreneurs: **0.36% of adults per month** — so "become a founder" is the rare branch, not the default.

### 0.7 Four sentences that summarise the reality check

1. **A degree is now a screening ticket, not a differentiator.** 121,000 people a year get one.
2. **The junior job that used to teach you the craft is disappearing** — so you must manufacture your own competence and your own proof.
3. **AI capability is genuinely scarce and genuinely paid** — but the premium is 10–25%, not 10×, outside two labs.
4. **The people winning are not winning because of their course.** Part 1 shows what they are actually winning because of.

---

## Part 1 — Stage 1: Who is actually winning, and what did they actually study?

I pulled ~40 profiles. Below is the raw evidence, then the pattern. Degrees are as reported by the person, their employer, or their university; where sources conflict I flag it.

### 1.1 AI founders and CEOs

| Person | Company | University | Degree | Dropped out? | What they did *before* founding |
|---|---|---|---|---|---|
| **Tanay Kothari** | Wispr Flow | Stanford | BS Computer Science (2016–20); MS Artificial Intelligence (2020–21) | No — one podcast account says he left the master's early to start FeatherX; his own bio claims the MS | Taught **CS230 Deep Learning as TA under Andrew Ng**; published first-author medical-AI paper (pulmonary embolism detection) in *npj Digital Medicine*; teen founder of Convert (2.5M monthly users); FeatherX → acquired by Cerebra; **IOI bronze medalist 2015** |
| **Amjad Masad** | Replit | Princess Sumaya University for Technology (Jordan) | Computer Science | No | Built open-source repl.it as a student → Yahoo → **founding engineer #1 at Codecademy** → Facebook (React tooling) |
| **Michael Truell** | Cursor / Anysphere | MIT | BS Computer Science + Mathematics (2022) | No | Co-created the **Halite AI competition** at 16; Google intern (language models); Two Sigma; computational-chemistry startup |
| **Scott Wu** | Cognition (Devin) | Harvard | — | **Yes, after ~2 years** (left high school a year early too) | Engineer at Addepar → co-founded Lunchclub |
| **Guillermo Rauch** | Vercel | **None** | — | **Dropped out of high school** | MooTools core dev at 16 → first frontend job at 18 → LearnBoost → Cloudup (acquired by Automattic) → ZEIT |
| **Tobi Lütke** | Shopify | **None** | German *Fachinformatiker* apprenticeship | High-school dropout | Siemens apprentice programmer → built a snowboard shop that became Shopify |
| **Dylan Field** | Figma | Brown | CS (unfinished) | **Yes** — Thiel Fellowship, 2012 | O'Reilly intern → Microsoft research assistant → LinkedIn analytics intern → Flipboard intern |
| **Harrison Chase** | LangChain | Harvard | Statistics + Computer Science (2017) | No | ML engineer at **Kensho** → **Robust Intelligence**; built LangChain as a side project in 2022 |
| **Jerry Liu** | LlamaIndex | Princeton | BSE Computer Science (2017), summa cum laude | No | ML engineer **Quora** (feed ranking) → AI resident → research scientist **Uber ATG** → ML eng manager **Robust Intelligence** |
| **Aravind Srinivas** | Perplexity | IIT Madras → UC Berkeley | B.Tech+M.Tech Electrical Engineering; **PhD Computer Science** | No | Research internships at OpenAI, DeepMind, Google Brain → **OpenAI research scientist** |
| **Alexandr Wang** | Scale AI | MIT | Coursework in maths/CS | **Yes, after 1 year** | Gap-year internship at Addepar → **tech lead at Quora** at 18 → Hudson River Trading |
| **Bret Taylor** | Sierra | Stanford | BS + MS Computer Science | No | Google APM intern → **co-created Google Maps** → FriendFeed → **Facebook CTO** → Quip |
| **Winston Weinberg** | Harvey | Kenyon College → USC Gould | BA → **JD** | No | First-year associate at O'Melveny & Myers; left after a year |
| **Mati Staniszewski** | ElevenLabs | Imperial College London | BSc Mathematics | No | Opera (BI) → **BlackRock** (Aladdin Wealth) → **Palantir** deployment strategist |
| **Sam Altman** | OpenAI | Stanford | CS | **Yes, after 2 years** | Co-founded Loopt (YC batch 1) → YC president |
| **Dario Amodei** | Anthropic | Stanford → Princeton | BS Physics → **PhD biophysics** | No | Geophysicist at Schlumberger → Stanford postdoc → **Baidu (with Andrew Ng)** → Google Brain → OpenAI VP Research |
| **Ilya Sutskever** | SSI | University of Toronto | BSc Maths → MSc CS → **PhD CS (Hinton)** | No | Stanford postdoc with Andrew Ng → DNNResearch → Google Brain → OpenAI co-founder |
| **Mira Murati** | Thinking Machines | Colby → Dartmouth | BA → BE Mechanical Engineering | No | Goldman Sachs analyst → **Tesla (Model X PM)** → Leap Motion → OpenAI CTO |
| **Arthur Mensch** | Mistral | École Polytechnique / Télécom Paris / ENS | MVA master's → **PhD machine learning** | No | **Google DeepMind Paris** — co-author of Chinchilla, Flamingo, RETRO |
| **Aidan Gomez** | Cohere | U. Toronto → Oxford | BSc CS → DPhil (paused 2019, awarded 2024) | Paused, not abandoned | **Google Brain intern — co-author of "Attention Is All You Need"** |
| **Noam Shazeer** | Character.AI | Duke | BS Maths + CS | Left a Berkeley grad program | **Google engineer from 2000** — spelling correction, AdSense, Transformer co-author, LaMDA |
| **Mikey Shulman** | Suno | Columbia → Harvard | BS Applied Physics → **PhD Physics** | No | **First ML hire at Kensho**, built the Bark audio model |
| **David Holz** | Midjourney | UNC Chapel Hill | Applied maths (PhD unfinished) | Left PhD | Contracted for **NASA Langley**, Max Planck Institute → co-founded Leap Motion |
| **Karol Hausman** | Physical Intelligence | Warsaw UT → TUM → USC | BSc/MSc Mechatronics, MSc Robotics, **PhD CS** | No | Internships at Bosch, **NASA JPL**, Qualcomm, DeepMind → Google Brain/DeepMind research scientist |
| **Deepak Pathak** | Skild AI | IIT Kanpur → UC Berkeley | B.Tech CSE (gold medal) → **PhD CS** | No | Meta FAIR → CMU associate professor |
| **Brett Adcock** | Figure AI | University of Florida | **BS Business Administration** | No | Serial founder from 16 → Vettery (sold $110M) → Archer Aviation |

### 1.2 Research and applied engineers (not founders)

| Person | University / degree | What actually made them known |
|---|---|---|
| **Andrej Karpathy** | U. Toronto BSc → UBC MSc → **Stanford PhD** (Fei-Fei Li) | Created and taught **CS231n**, the first Stanford deep-learning course; OpenAI founding member; Tesla Director of AI; nanoGPT |
| **Ian Goodfellow** | Stanford BSc → **PhD U. Montréal** (Bengio) | **Invented GANs**; adversarial examples; lead author of the *Deep Learning* textbook |
| **François Chollet** | ENSTA Paris, engineering diploma (no PhD) | Created **Keras**; created the **ARC-AGI benchmark**; *Deep Learning with Python* |
| **Jeremy Howard** | **BA Philosophy, Melbourne — no technical degree** | **ULMFiT** (the transfer-learning recipe behind modern fine-tuning); co-founded fast.ai; Kaggle's founding president |
| **Chip Huyen** | Stanford BS + MS CS | Wrote the *Designing Machine Learning Systems* and *AI Engineering* books; created Stanford's **CS329S ML Systems** course |
| **Eugene Yan** | **BS Psychology**, Singapore Management Univ. | His writing — "Patterns for Building LLM Systems & Products"; applied scientist at Amazon, then Anthropic |
| **Jason Wei** | Dartmouth, BA Computer Science | **Chain-of-thought prompting**; FLAN instruction tuning; "Emergent Abilities of LLMs" |
| **Hyung Won Chung** | **PhD MIT** | T5X training system, PaLM, Flan-T5, OpenAI o1 reasoning |
| **Shreya Shankar** | Stanford BS + MS CS → **PhD EECS Berkeley** | **DocETL**; ML observability research; co-created the *AI Evals* course |
| **Maxime Beauchemin** | No verified university engineering degree (cégep-level IT) | **Created Apache Airflow and Apache Superset** at Airbnb; founder of Preset |
| **Barr Moses** | Stanford, BSc Mathematical & Computational Science | Co-founded **Monte Carlo** — invented the "data observability" category |
| **Claire Carroll** | Engineering-mathematics degree (UTS, per data-broker record only) | Wrote "What is analytics engineering?", the essay that **created a job title**; first dbt community manager |
| **Swyx (Shawn Wang)** | **No CS degree** — finance undergrad, then freeCodeCamp + a bootcamp | "**Learn in Public**" (2018); "**The Rise of the AI Engineer**" (2023); Latent Space; AI Engineer conference |
| **Hamel Husain** | BA maths → **JD Michigan** → **MS CS Georgia Tech** | **CodeSearchNet** at GitHub; fast.ai core contributor; co-created the *AI Evals* course |
| **Goku Mohandas** | Georgia Tech (CS/ML) + Johns Hopkins (Chem/Bioeng) | **Made With ML** — one of the most-used MLOps curricula; acquired by Anyscale |
| **Vicki Boykis** | **BS Economics** → MBA | Her blog and the "**What are embeddings?**" paper; founded Normconf |
| **Josh Wills** | Duke BS Maths → UT Austin MSE Operations Research | Created **Apache Crunch**; the canonical "data scientist" definition; Director of Data Science at Cloudera, first Director of Data Engineering at Slack |
| **Joe Reis** | University of Utah, mathematics | Co-author **Fundamentals of Data Engineering** — the field's standard text |

### 1.3 What the data actually shows

I expected the tables above to prove "go to a top school." They don't. Here is what they show instead.

**Finding 1 — The degree is nearly universal; the *specific course* is nearly irrelevant.**
Of ~40 people, roughly 25 have a CS/maths/physics degree from a strong school. But look at the majors: **physics** (Amodei, Shulman), **biophysics** (Amodei's PhD), **mechanical engineering** (Murati), **mathematics** (Staniszewski), **economics** (Boykis), **psychology** (Yan), **philosophy** (Howard), **business** (Adcock), **law** (Weinberg), **no degree at all** (Rauch, Lütke). Not one of them credits a syllabus. The syllabus got them *into the room*; nothing in the syllabus made them good.

**Finding 2 — The real differentiator is: they built a thing publicly, before anyone asked them to.**
Every single non-traditional entry in these tables follows the same shape:
- Karpathy **built the course** that didn't exist (CS231n) and then **built nanoGPT** in public.
- Chollet **built Keras** at 21, then built ARC-AGI to prove a point.
- Howard, with no CS degree, **built fast.ai** and published ULMFiT.
- Swyx, with no CS degree, **wrote a blog post that named a profession** and now runs its conference.
- Beauchemin, with no engineering degree, **wrote Airflow** — arguably the most-installed piece of data infrastructure on earth.
- Claire Carroll **wrote one essay** and accidentally created the analytics-engineer job title.
- Kothari was shipping apps at 11 and had 30,000 downloads across 7 apps *before* Stanford, then taught Ng's deep-learning class as an undergrad TA.
- Rauch dropped out of high school and was a core dev on MooTools at 16.

In every case, **the artefact came first and the credential came second — or never.**

**Finding 3 — The "research pedigree" path is real but narrow.**
Amodei, Sutskever, Mensch, Gomez, Goodfellow, Chung, Pathak and Hausman all have PhDs, and their PhDs are directly load-bearing — Mensch co-authored Chinchilla, Gomez co-authored the Transformer paper. If your goal is *frontier model training*, a research PhD at a strong lab is close to mandatory. If your goal is *anything else* — building products, data infrastructure, applied AI, founding a company — it is optional.

**Finding 4 — The single most repeated stepping stone is "be early at a company that becomes important."**
Masad: founding engineer at Codecademy. Kothari: TA to Andrew Ng, research at Stanford AIMI. Liu: Uber ATG. Chase: Robust Intelligence. Wang: tech lead at Quora at 18. Trent AI founders came out of Kensho. **Kensho alone produced the CEOs of Suno and (via Robust Intelligence) the founders of LangChain and LlamaIndex.** Proximity to a serious lab or a serious early team beats any course.

**Finding 5 — Dropouts succeed, but almost never by skipping work.**
Of the dropouts, every one had already built something substantial: Field had Figma's idea and a Thiel Fellowship; Altman had Loopt; Wang was a tech lead at Quora; Wu had shipped at Addepar. **The dropout is a symptom of already having momentum, not a cause of it.** Copying the dropout is copying the least important part.

### 1.4 The one case study worth memorising (because he is the closest to a "normal" path)

Tanay Kothari, since you asked about him specifically. His actual sequence:

1. Age 11: viral moment online → asks seniors how to code → teaches himself, ships **7 apps** by age 15 (~30,000 downloads, 17 countries).
2. Age 15: **IOI bronze medal** (competitive programming — this is a real, checkable signal).
3. Delhi Public School R.K. Puram, salutatorian, 98% in science. Turns down the IIT track to go abroad.
4. Stanford CS. **TA for CS230 Deep Learning under Andrew Ng** — as an undergraduate.
5. First-author research paper on pulmonary-embolism detection in *npj Digital Medicine*.
6. Founder of FeatherX during college → acquired → Head of Product, then Head of Engineering at the acquirer.
7. President of the Stanford Venture Capital Club for three years — i.e. he spent college building a *network*, deliberately.
8. 2021: starts Wispr. Forbes 30 Under 30 in 2023. $81M raised.

**What to copy:** started at 11, shipped publicly, got the hardest credential available (IOI medal), used the university for *access* (Ng's lab, the VC club), built a company before graduating, sold it, ran engineering at the buyer, then founded.

**What not to copy:** the timeline. He had 10 years of compounding before Stanford.

---

## Part 2 — Stage 2: What the top curricula actually contain, and what makes them work

I read the actual program requirements — not marketing pages. Here is what each program *actually* forces you to take, and the one structural idea that makes it distinctive.

### 2.1 Stanford CS, AI track

- **Systems spine (mandatory):** CS 107 Computer Organization and Systems, CS 111 Operating Systems Principles, CS 161 Design and Analysis of Algorithms.
- **Math (26 units minimum):** MATH 19/20/21 calculus, **CS 103 Mathematical Foundations of Computing**, **CS 109 Introduction to Probability for Computer Scientists**, plus two more from linear algebra, numerical methods, optimisation.
- **AI depth:** CS 221 AI Principles, then at least **two courses from *different* subfields** — NLP (CS 224N), vision (CS 231N), robotics (CS 237A), AI methods (CS 229, CS 224R) — then a third, plus a senior project.
- **What makes it work:** AI is a *track inside CS*, not a separate degree. Every AI student still takes an operating-systems class. The enforced subfield breadth stops people from becoming one-note.

### 2.2 MIT 6-3 (CS) and 6-4 (AI and Decision Making)

- **6-3 core:** 6.100A/6.1010 programming, **6.1020 Software Construction** (i.e. how to write *large* programs), **6.1200 Mathematics for Computer Science**, **6.1210 Algorithms**, **6.1400 Computability and Complexity**, **6.1800 Computer Systems Engineering**, 6.1910 Computation Structures.
- **Math:** 6.1200 plus probability (6.3700/18.05) or inference (6.3800) or linear algebra (18.06).
- **6-4 core:** the same maths spine plus a breadth requirement of one course each in **data-centric, model-centric, decision-centric, computation-centric and human-centric** AI, plus two application courses.
- **What makes it work:** 6.1020 *Software Construction* is the course nobody else makes mandatory and the one that matters most in practice — it is specifically about writing code that other humans can maintain at scale. 6-4's five-way breadth (including **human-centric**, i.e. cognitive science) is unique.

### 2.3 CMU BS in Artificial Intelligence (the world's first AI bachelor's, 2018)

- **Math/statistics core — seven courses:** 15-151 Mathematical Foundations for CS, 21-120/21-122 calculus, 21-241 Matrices and Linear Transformations, 21-259 Calculus in 3D, 36-218 Probability for Computer Scientists, **36-401 Modern Regression**.
- **CS core:** 15-122 Imperative Computation, 15-150 Functional Programming, 15-210 Data Structures and Algorithms, **15-213 Introduction to Computer Systems**, 15-251 Great Theoretical Ideas.
- **AI core:** 07-280 AI and Machine Learning I, 07-380 AI and ML II, plus Intro NLP (11-411) or Intro Computer Vision (16-385). **Plus a required ethics course** and a required cognitive-science/psychology course.
- **What makes it work:** it swaps one algorithm-design course for a **full statistics course (Modern Regression)** — the single most practically useful change. And it is the only program that hard-wires ethics *and* cognitive science into the AI core.

### 2.4 UC Berkeley (EECS BS and Data Science BA)

- **EECS:** CS 61A/61B/61C, **CS 70 Discrete Mathematics and Probability Theory**, Math 51/52/53/54. Upper division = 20 units of technical electives, one design course, one ethics course. No mandated AI core.
- **Data Science BA (the more interesting one):** Data 8 → **Data C100 Principles and Techniques of Data Science** → required probability (C140), required **Data C101 Data Engineering**, required modelling course (CS 189 or C102), required **Human Contexts and Ethics (C104)**, plus a declared **three-course application domain** (e.g. biology, economics, public policy).
- **What makes it work:** the Data Science BA forces you to pair statistics with a *real domain*. That combination — statistics plus a field where you know what the numbers mean — is exactly what most "I did a data science bootcamp" candidates lack.

### 2.5 Georgia Tech OMSCS, Machine Learning specialisation — the value outlier

- **30 credits.** Core 6: **CS 6515 Graduate Algorithms + CS 7641 Machine Learning**. Then 9 credits of ML electives (CS 7643 Deep Learning, CS 7642 RL, CS 7650 NLP, CS 6476 Computer Vision, CS 6601 AI, CS 7646 ML for Trading, CS 7545 ML Theory).
- **Cost: $227 per credit hour** for 2026–27 → roughly **$6,800 tuition, under $8,000 all-in**. Compare $40k+ residential.
- **Admission:** no GRE, holistic; **over 11,000 applications for 2025–26**; ~17,000 students enrolled. GT does not publish a headline acceptance rate; the founder's own figure was ~70.7% cumulatively, third-party trackers report higher. Treat the exact number as unverified.
- **What makes it work:** an actual accredited Georgia Tech master's, online, for the price of a used car. If you need a credential and cannot move countries, **this is the single highest-return formal option that exists.**

### 2.6 University of Toronto CS Specialist

- Year 1: CSC110 + CSC111, MAT137/157. Year 2: CSC207 Software Design, CSC209 Systems Programming, CSC236 Theory of Computation, CSC258 Computer Organization, CSC263 Data Structures, MAT223 Linear Algebra, one statistics course. Later: **CSC369 Operating Systems, CSC373 Algorithm Design**.
- **What makes it work:** admission to the specialist is **post-first-year and grade-gated** (70% in CSC110, 77% in CSC111). You have to prove yourself in actual university CS before you're allowed in. It filters for people who can already do the work.

### 2.7 ETH Zürich MSc Computer Science

- 120 ECTS: major 26 (16 of them core), **minor 18 outside your major**, seminar, **30-ECTS master's thesis**, 8 practical, 12 free electives. Machine Intelligence is one of five specialisations.
- Admission assumes you already have Analysis I & II, **Discrete Maths (7 credits), Linear Algebra (7), Probability and Statistics (5)** — if not, you take make-up courses.
- **What makes it work:** a mandatory minor *outside* computer science, and a thesis worth a quarter of the degree. It produces people who can do original work, not people who have completed courses.

### 2.8 Cambridge Computer Science Tripos

- Year 1 is **75% CS / 25% mathematics** (including a Natural Sciences maths paper). Part IA: Foundations of CS (OCaml), OOP (Java), Algorithms, Discrete Maths, Continuous Maths, Digital Electronics, **Machine Learning**, Software and Security Engineering, Interaction Design. Part IB includes **Data Science**, plus an industry-client group project. Part II: 50% exams, 25% individual dissertation, 25% modules.
- **What makes it work:** the **supervision system** — two students, one supervisor, weekly, arguing about problems. Plus a mandatory dissertation, and functional programming (OCaml) in year one, which permanently changes how you think about code.

### 2.9 IIT Bombay B.Tech CSE

- Semester by semester, it is remarkably fixed: CS 101 Programming, CS 105 Discrete Structures, MA 105 Calculus / MA 110 Linear Algebra, **CS 217 Artificial Intelligence and Machine Learning in semester 4 — compulsory for every CS student**, CS 213 Data Structures, CS 218 Design and Analysis of Algorithms, CS 219 Operating Systems, CS 228 Logic, CS 317 Databases, CS 348 Networks, CS 320 Programming Languages. **Plus an 18-credit B.Tech project across two semesters.**
- **What makes it work:** AI/ML is a *departmental core requirement in year two*, not an elective. And the mandatory two-semester project forces original work.

### 2.10 The newer "AI degrees"

- **Purdue BS in Artificial Intelligence:** CS 18200 Foundations of CS, CS 24300 AI Basics, CS 37300 Data Mining and ML, CS 47100 Intro AI; **maths: calculus I–II, multivariate calculus, linear algebra, MA 41600 Probability**; and — unusually — **required cognitive psychology and philosophy of science/ethics**.
- **UT Austin:** no standalone AI *bachelor's* I could verify for 2025–26. What exists is a **100% online MS in AI** (12 hours of ML/DL/RL/planning + 18 hours electives, required AI Ethics, ~$10k+) and a 12-credit ML/AI concentration inside the CS BS.
- **ASU:** an AI *concentration* inside the CS BS — CSE 471 Intro AI, CSE 475 Foundations of ML, 9 credits of AI electives. Applied, elective-light, accessible online.

### 2.11 So what do all the good ones agree on?

Strip away the branding and seven things are universal:

| # | Requirement | Why it's there |
|---|---|---|
| 1 | **Calculus + linear algebra + probability** | You cannot reason about a model without them. CS 109, 18.06, 36-218, MA 41600 — every program has an equivalent |
| 2 | **Discrete maths and algorithms** | Complexity is the only defence against an agent-generated system that dies at scale |
| 3 | **A systems course (OS / computer architecture)** | Knowing what a process, a cache miss and a memory limit are is *more* valuable now, not less — you're debugging machine output |
| 4 | **An ML/AI core of 2–3 courses** | Concepts, not frameworks |
| 5 | **A statistics or regression course** | The single best predictor of whether your evaluation is meaningful |
| 6 | **A substantial original project/thesis** | The only part that produces evidence you exist |
| 7 | **Ethics / human context** | Increasingly required; also the thing that stops you shipping something harmful |

### 2.12 What no curriculum has — and this is the point

Not one of these programs teaches: **agent design, context engineering, evals, RAG vs long-context trade-offs, inference cost optimisation, or how to direct a coding agent.** Those are 2023-onward skills and no four-year degree has caught up. Every credential in the world is currently 2–4 years stale on the thing that pays the most.

That gap is your opportunity. It is also why Part 4's roadmap is built around **artefacts, not courses.**

### 2.13 The credential hierarchy (honest version, for 2026)

| Credential | What it's actually worth in hiring |
|---|---|
| PhD from a strong lab, relevant topic | Near-mandatory for frontier training/research; strong for everything else |
| BS/MS CS from a top-50 school | Clears the screen. Necessary for big-company pipelines, not sufficient |
| Georgia Tech OMSCS | Real accredited master's at ~$8k. Best credential-per-dollar available |
| A degree in something else (physics, maths, economics) + strong portfolio | Works. Physics and maths are actively respected |
| Coursera / DeepLearning.AI / fast.ai certificates | AAC&U data: 81% of hiring managers call microcredentials somewhat/very valuable, but **only 22% see them as a substitute for a degree**. Additive signal, never a substitute |
| MIT OpenCourseWare | **Issues no certificate at all.** Pure learning resource. Its value is the knowledge and the story |
| A public portfolio of shipped work | The strongest signal that exists. Beats every row above except a relevant PhD, and sometimes beats that too |

---

## Part 3 — "Where is my knowledge right now?" A five-level self-audit

You asked what the current status of knowledge should be. Rather than a vague answer, here is a ladder with **a concrete test at each level**. Be honest — most people are one level below where they think.

### Level 0 — Consumer (most people who "know AI")
**You can:** use ChatGPT/Claude/Cursor, prompt reasonably, explain transformers loosely from a YouTube video.
**You cannot:** read a paper, write a training loop, or tell whether an answer is wrong beyond vibes.
**Test:** *Build a program that calls an LLM API, handles a 10,000-token document, and refuses to answer when the answer isn't in the document.* If you can't, you're here.
**Market value:** zero premium. This is table stakes, like knowing email.

### Level 1 — Competent builder
**You can:** write real software in one language (Python or TypeScript), use git, debug, design a schema, call APIs, structure a project so someone else can read it.
**You know:** variables→data structures→complexity, HTTP, databases, basic statistics (mean/variance/confidence interval).
**Test:** *Ship a web app with a database, auth, and one LLM feature, deployed, that a stranger can use without you explaining it.*
**Market value:** a normal junior/mid engineering job. In 2026, **this is not enough on its own** — this is exactly the rung that is being automated away. But it is a non-negotiable prerequisite for Level 2.

### Level 2 — AI product engineer (the actual in-demand role)
**You can:** build a system where the model is one component among many. You handle retries, streaming, rate limits, cost per request, fallbacks, and prompt injection.
**You know:** how context windows actually behave, how to chunk and retrieve (and when *not* to — see the LaRA benchmark: no universal RAG-vs-long-context winner), how to structure agent tools, token accounting, latency budgets.
**Test:** *Build a system with a measurable, written evaluation set of at least 50 cases, an automated grader, a regression run in CI, and a cost/latency dashboard. Then change the model and prove with numbers whether it got better.*
**Market value:** **this is the bullseye.** Lightcast: 86,000+ agentic-AI postings in 2025, median $153k. Levels.fyi senior AI engineer median $382k.
**Honest caveat:** much of this work is *application engineering around models*, not model research. Of 9,760 scraped AI-engineer postings, 56% mention RAG, 70% agents, 16.8% data pipelines. It is software engineering with models in the loop.

### Level 3 — Systems and data depth
**You can:** own the data layer, not just consume it. Design pipelines that don't silently corrupt. Reason about evaluation of *data* quality, not just model output.
**You know:** SQL at a genuinely advanced level (window functions, query plans), orchestration (Airflow/Dagster), warehouse modelling (dbt), streaming basics (Kafka), and — critically — **data contracts and observability**, which is what Barr Moses built a company on.
**Test:** *Take a messy 10M-row dataset. Build a pipeline that is idempotent, incremental, backfillable, tested, and costs a documented amount per run. Break it deliberately and show it alerts you.*
**Market value:** Robert Half 2026: data engineer mid-band **$156,250**, and data engineer is among the highest sequential-growth roles. BLS data scientists **+34.6%**. And you survive the AI-product hype cycle, because pipelines are not going away.

### Level 4 — Depth specialist (choose ONE)
Pick exactly one, deliberately, based on what you actually enjoy:

- **Model training / post-training** — needs real maths (linear algebra, optimisation, probability), distributed training, and usually a PhD or equivalent publication record.
- **Inference and performance engineering** — CUDA/Triton kernels, quantisation, KV-cache, speculative decoding, multi-GPU serving. **Learnable without a PhD and enormously scarce.** Job postings at Nebius (Europe) and Sarvam (India) spell this out explicitly.
- **Evaluation and reliability** — the discipline of knowing whether a system works. Co-created as a field by people like Hamel Husain and Shreya Shankar. Underserved and rising.
- **Domain AI** — medicine, law, finance, robotics, climate. This is where Winston Weinberg (lawyer + AI) built a $3B company with no ML background.
**Market value:** $400k–$800k+ at senior/staff at real labs, or a defensible niche nobody can prompt their way into.

### Level 5 — Owning outcomes
You can decide *what* to build, scope it, assemble people, and take responsibility for whether it works. This is not a technical level; it is the level where technology stops being the constraint. Every founder in Part 1 got here, and most of them arrived via Level 2 or 4 plus a shipped product.

### The uncomfortable summary

If you are at Level 0–1 today, the market in 2026 will not pay a premium for you, and the entry-level job that would have carried you to Level 2 is the one that vanished. **You must build Level 2 evidence yourself, in public, without anyone's permission.** That is the whole game.

---

## Part 4 — The Roadmap

Built as **six phases over ten years**, each with a hard proof-of-work, a real-world outcome you should expect, and the thing that can kill it. Times assume roughly 10–15 hours a week alongside work or study. Halve the times if you go full-time.

**The governing principle:** every phase ends in a **shipped artefact that a stranger can inspect**. Not a certificate. Not a course completion. An artefact. That is what Part 1 showed the winners actually had.

---

### Phase 0 — Months 0–3: Fix the rung that no longer exists

**The problem this solves:** the entry-level job that used to convert a graduate into a competent engineer is gone. You have to manufacture that year of experience yourself.

**Learn (in this order, ruthlessly):**

1. **One language properly** — Python *or* TypeScript. Both eventually; one now.
2. **Git, the terminal, and debugging** — not a course, just daily use until it's muscle memory.
3. **SQL to an advanced level** — joins, window functions, `EXPLAIN`. This single skill appears in more job descriptions than any ML framework.
4. **HTTP, APIs, JSON, auth, a database (Postgres), deployment.**
5. **Just enough maths to read a paper abstract honestly:** vectors, matrices, dot products, derivatives, probability, expected value.

**Skip entirely at this stage:** deep learning theory, CUDA, distributed systems, "which framework is best" discourse.

**Proof artefact:** a **deployed** app with a database, login, and one LLM feature. Public URL. A README a stranger can follow. This is the single most useful thing you can produce in 90 days.

**Real-life outcome:** you become employable as a junior/mid engineer somewhere that still hires them — and, more importantly, you now have something to *show* instead of something to *claim*. In 2026 that difference is the whole interview.

**Money:** $0–80k depending on market; in the US, junior SWE median sits around $90–110k for those who get in.

**What kills this phase:** tutorial hell. If you have not deployed something, you have not finished.

---

### Phase 1 — Months 3–9: Become an AI product engineer (the bullseye)

**Why here:** this is the actual demand. 86,000+ agentic-AI postings in 2025, median $153k. Levels.fyi senior AI engineer median $382k. And unlike frontier research, it does not require a PhD.

**Learn:**

- **How models actually fail.** Hallucination modes, context limits, tokenisation, determinism, cost per token. Read the actual API docs, not blog posts about them.
- **Retrieval and when not to use it.** The 2025 LaRA benchmark is clear: RAG vs long context depends on task, model and cost. Learn to *measure the trade-off*, not to pick a side.
- **Agents and context engineering.** Anthropic's own definition — curating the instructions, tools, data and history an agent receives across turns — is the right mental model. Tools, environment feedback, and workflows suited to the task. Do not add agent complexity by default.
- **Evaluation.** This is the skill that separates people who "use AI" from people who *ship* AI. Start with a small realistic eval set, not a big benchmark. LLM-as-judge with a rubric (factual accuracy, citation accuracy, completeness, source quality, tool efficiency) — plus human review, because the judge is not reliable alone.
- **Cost and latency engineering.** Streaming, retries, caching, fallbacks, batching, token budgets.

**Proof artefact:** the **evaluation harness**. At least 50 written test cases, an automated grader, a regression run every commit, and a chart showing what happened when you changed the model. This artefact alone puts you above most working professionals, because most teams still don't have one.

**Second artefact:** one narrow tool that solves a real annoyance for a real person, used by at least 10 strangers.

**Real-life outcome:** you can now pass an AI-engineer interview loop, or you can bill as a contractor. You also have something to write about — which is the Phase 2 engine.

**Money:** US mid-level AI engineer ~$268k total comp (Levels.fyi). Outside the US and outside the two big labs, expect a **9–15% premium over a general engineering salary**, not 2–3×. Robert Half's 2026 mid-band for AI/ML engineer is **$170,750 base**.

**What kills this phase:** building a chatbot wrapper and calling it done. The evaluation harness is the point.

---

### Phase 2 — Months 9–24: Manufacture public evidence (the actual differentiator)

This is the phase almost everyone skips, and Part 1 says it is the one the winners did not skip.

**Do three things in parallel:**

1. **Write in public, weekly, about what you actually built.** Not tutorials. Post-mortems: "this was 4× slower than I expected and here is the exact reason." Swyx built an entire career on one essay ("Learn in Public") and another ("The Rise of the AI Engineer") that named a profession before it had a name. Claire Carroll created the job title "analytics engineer" with a single dbt essay.
2. **Contribute to open source where you already have a bug.** Not drive-by typo fixes — pick one project you use, and become the person who fixes the things you hit. Maxime Beauchemin had no university engineering degree and wrote Airflow. That repository is now on more machines than most people's entire careers.
3. **Find one domain where you know more than the engineers in it.** Medicine, logistics, law, farming, accounting, cricket analytics. Berkeley's Data Science BA forces a three-course domain cluster for exactly this reason. Winston Weinberg had a law degree and no ML background and built a company valued in the billions; Aravind Srinivas went from IIT Electrical Engineering to a Berkeley CS PhD to a research job at OpenAI before founding Perplexity.

**Proof artefact:** 20+ posts, 5+ merged pull requests, one small tool with real users, one clearly-named domain you own.

**Real-life outcome:** recruiters start arriving instead of you applying. This is the only phase where that reliably happens, and it happens because of the writing, not the code. Any open-source project you touch becomes a public, verifiable reference that no interviewer can question.

**Money:** nothing directly. Indirectly, this is what moves you from $170k band to $380k band over the following two years.

**What kills this phase:** inconsistency. Twenty posts over 15 months beats sixty posts over two weeks then silence.

---

### Phase 3 — Year 2–4: Choose your depth, deliberately

At this point you have options and must **pick one**, because the market pays for depth and punishes being adequate at five things.

| Path | What it requires | Real outcome | Risk |
|---|---|---|---|
| **A. Frontier research** | Real maths, a PhD or equivalent publication record, and usually a top lab. Amodei, Sutskever, Mensch, Chung, Goodfellow, Pathak all took this route | $400k–$800k+ at senior/staff at a real lab; the work is genuinely at the frontier | Narrow, credential-gated, slow. Do not attempt without enjoying the maths itself |
| **B. Inference / performance engineering** | CUDA/Triton, quantisation, KV-cache, speculative decoding, multi-GPU serving, profiling | **Enormously scarce and learnable without a PhD.** Nebius and Sarvam both post these openly | Hardware-dependent, less visible work, but extremely defensible |
| **C. Data and platform engineering** | Advanced SQL, Airflow/Dagster, dbt, streaming, data contracts, observability | Data engineer mid-band **$156,250**; data scientist growth **+34.6%** per BLS | Less glamorous, and Indeed shows data/analytics postings down 40% vs pre-pandemic — but the *infrastructure* side is holding up while the *reporting* side is not |
| **D. Applied AI in one domain** | Your Phase 2 domain, deepened to genuine expertise | Lawyer/doctor/trader who can build, or builder who genuinely understands the domain | Slower start, far higher ceiling, near-zero competition |
| **E. Founding** | A shipped product, distribution, and tolerance for ~50% five-year failure | Part 1's whole table | See Part 5 for real probabilities |

**Recommended default for most people: B or D.** Path A is magnificent if the maths genuinely interests you and miserable if it doesn't. Path C is the safest. Path B is the most underrated: nobody can prompt their way into writing a fast kernel.

**Proof artefact for B:** a kernel or serving optimisation with a measured, published speedup. **For D:** a system deployed in the domain, with the domain's practitioners as users.

**Real-life outcome:** you stop being replaceable by a well-prompted generalist. This is the whole point of the phase.

---

### Phase 4 — Year 4–7: Compounding and leverage

You now have three things nobody can take: **a specialty, a public record, and a network.**

**The moves that matter:**

- **Be early at something that becomes important.** This is the most repeated pattern in Part 1 — Masad at Codecademy, Liu at Uber ATG, Chase and Liu at Robust Intelligence, Kothari in Ng's lab. Joining a 15-person company that becomes a 500-person company is worth more than three years at a big one.
- **Take the forward-deployed role if it's offered.** Customer-facing engineering is the fastest way to learn what actually matters, and the role is real: of 315 Hacker News job ads in Sept 2026, **16 were forward-deployed** — more than data scientist and research scientist combined.
- **Learn to write and speak for non-engineers.** The highest-paid engineers are the ones whose work gets adopted. This is a technical skill in the sense that it can be practised deliberately.
- **Keep one hand on the tools.** The single biggest career risk for a senior person is becoming a manager who can no longer evaluate what their team produces.

**Real-life outcome:** staff/principal engineer, or head of a function, or a founder with revenue. Roughly **$350k–$600k** in the US at good companies; considerably less elsewhere but with better leverage.

**What kills this phase:** optimising for title instead of for learning rate. A "senior" title at a company that teaches you nothing is a trap.

---

### Phase 5 — Year 7–10: Own something

The endgame of a technical career in this decade is one of four shapes:

1. **Principal/staff engineer** — the deepest technical track, paid like a director, protected because you know things nobody else does.
2. **Founder** — you know the domain, you have the network, and you have shipped before.
3. **Head of AI / CTO** — you translate between business and models, which almost nobody can do well.
4. **Independent** — one person, one domain, AI doing the labour, multiple clients. The economics of this have genuinely changed and it is now a real fifth option in a way it wasn't in 2015.

The honest note: **you do not need to plan this far.** Every person in Part 1 who is now a CEO was, ten years ago, someone who had just shipped something small. The compounding is real; the plan is fiction.

---

### 4.1 The 90-day version, if you want to start tomorrow

| Week | Do this | Output |
|---|---|---|
| 1–2 | Pick Python or TypeScript. Build and deploy a page that talks to an LLM. Read the API docs end to end | One deployed URL |
| 3–4 | Add a database and login. Ship it to someone who is not you | 3 real users |
| 5–6 | Build retrieval over 100 of your own documents. Write down where it fails | A failure list |
| 7–8 | Turn that failure list into **50 automated test cases** with a grader | An eval harness |
| 9–10 | Change the model / chunking / prompt. Measure. Chart it | A before-and-after with numbers |
| 11 | Write the post-mortem publicly. Post it where engineers read | One real post |
| 12–13 | Find one open-source library you already use. Fix one bug you personally hit. Open the PR | One merged PR |

If you finish that table you will be ahead of the overwhelming majority of people who describe themselves as wanting to work in AI. Not because it's hard, but because almost nobody finishes.

---

## Part 5 — Probabilities for the next decade

**Read this first:** these are **judgement-based estimates** built from the base rates in Part 0 and the evidence in Parts 1–4. They are not measurements, and nobody can make them measurements. Every number here is my best calibration, with the reasoning shown so you can argue with it. The base rates (survival, hiring, unemployment) *are* measured and cited; the forecasts are not.

### 5.1 Will you personally get an AI-related job if you do the roadmap properly?

Assumes you actually complete Phases 0–2 (shipped artefacts, eval harness, public writing).

| Outcome within 24 months | Probability | Reasoning |
|---|---|---|
| Get *some* technical job, possibly not AI-titled | **85%** | The aggregate market is not dead: ~95,300 US software openings/yr, ~280,000 computer/IT openings/yr. Persistence plus portfolio clears this |
| Get a job whose title contains AI/ML | **60%** | Only ~2.8% of all US postings require AI skills, and junior AI roles are growing *more slowly* than others (Lightcast, Oct 2026) |
| Get an AI job paying a genuine premium (>15% over general engineering) | **25%** | The premium concentrates at senior levels and at AI-native firms. Entry-level premium has compressed to **6.2%** |
| Get into a frontier lab (Anthropic/OpenAI/DeepMind/Meta/MSR) | **1–3%** | ~5,300 Anthropic employees total. Anthropic's junior share of technical *hires* fell from 27% to 9% during 2025–26 |
| End up above $300k total comp within 5 years | **15–20%** | Requires senior AI engineer at a good company, or staff at a strong one |

### 5.2 Career-shape outcomes over 10 years

| Outcome | Probability | Note |
|---|---|---|
| Stay employed in tech continuously for 10 years | **~70%** | Layoffs are normal now: 122,606 in 2025, ~131,000–161,000 in 2026 YTD. Most people are laid off at least once and land again |
| Reach senior/staff level | **~35%** | Normal attrition of ambition and circumstance |
| Start a company at some point | **~15%** | Base rate of new entrepreneurs is 0.36% of adults/month |
| That company survives 5 years | **~50% of the above** → **~7%** | SBA: 49% five-year survival overall; AI businesses exit ~3pp faster |
| Reach meaningful founder outcome (>$10M personal) | **<1%** | Carta: only 26.7% of 2022 seeds reached priced Series A after 15 quarters |
| Become genuinely irreplaceable by automation | **~20%** | Paths B and D in Phase 3, done well |
| Burn out or leave tech entirely within 10 years | **~20–25%** | Under-discussed. Burnout base rates in tech are high and the field's pace is not slowing |

### 5.3 Market-level scenarios for 2026–2036

| Scenario | Probability | What it looks like for you |
|---|---|---|
| **Continued expansion, uneven** — AI capability keeps improving, adoption spreads, salaries plateau at the top | **45%** | The roadmap works as written. Boring competence wins |
| **Correction / consolidation 2027–2029** — capex gets repriced, weaker AI companies die, hiring freezes hard for 18 months | **30%** | Goldman needs ~$300B annual AI revenue to break even on 2026–27 capex; Sequoia's $600B question is unresolved. Survivors are people with data/infra skills, not prompt artists. Phase 3 Path C becomes the safest place to be |
| **Fast, broad automation of knowledge work** — the junior rung disappears entirely, not just partly | **15%** | The Canaries finding extends up the age curve. Entry requires a portfolio and a network, full stop. This report's advice gets *more* true, not less |
| **Plateau / disappointing returns** — model capability stalls, enterprise adoption stays shallow | **10%** | Most AI-specific job titles deflate back into ordinary software and data roles. Skills transfer fine |

Note that in **all four** scenarios, the same three things are what save you: **fundamentals, shipped artefacts, and depth in one thing.** That is a robust plan, which is why it's the plan.

### 5.4 The specific risks, ranked by how likely they are to hurt you

1. **You build in private and have nothing to show (very likely, very common).** The single highest-probability failure mode. Fix: deploy, publish, PR.
2. **You learn tools instead of concepts (likely).** Frameworks change every 18 months. CS 109, CS 70 and 6.1210 have not changed in decades. Learn the thing that survives.
3. **You optimise for a title in a shrinking category (moderate).** "Prompt engineer" was never a durable title. "Data analyst doing dashboards" lost 40% of its postings. Check the BLS/Lightcast direction of travel before you commit.
4. **You ignore geography (moderate, and underrated).** The premium is concentrated in SF/NYC and in two labs. If you cannot move, plan for a 9–15% premium instead of a 3× one, and compete on domain instead of geography.
5. **You get a credential and stop (moderate).** MOOC completion is a signal of intent, not of capability. 22% of hiring managers see microcredentials as a degree substitute.
6. **You bet everything on one employer (moderate).** 122k–161k layoffs a year in tech. Keep the network warm and the portfolio current.
7. **You chase the frontier research path without the maths appetite (low probability, high cost).** Five years is a long time to spend doing something you don't enjoy.

---

## Part 6 — Things you didn't ask about that will decide the outcome anyway

These are the factors that separate people who had a good plan from people who had a good career. None of them are technical.

**1. Geography is a salary multiplier and a learning multiplier.** The premium is concentrated: SF Bay Area L3 AI engineer at ~$409k vs a national median of $383k, versus 9–15% over local general-engineering pay if you're elsewhere. More important than the money is the *density of people who are better than you*. Kothari explicitly chose Stanford over the IIT track because he wanted to be "surrounded by my kind of people." If you cannot move, substitute: open source, remote-first AI companies, and writing in public are the only real density substitutes.

**2. The network is a skill, not a perk.** Kothari spent three years as president of the Stanford Venture Capital Club. Masad was Codecademy's first engineer. Chase and Liu overlapped at Robust Intelligence. Kensho alone seeded Suno's CEO and, indirectly, two LLM-framework founders. **Proximity is causally upstream of most of these careers.** Deliberately put yourself near people doing harder things.

**3. Money and runway change your risk appetite.** The founder branch has ~50% five-year survival. You cannot take it with six months of savings and a family depending on you. Build 12–24 months of runway *before* Phase 3E, or don't take it.

**4. Health and attention are the actual constraints.** Burnout is a ~20–25% outcome in this field over a decade. Ten focused hours a week beats forty scattered ones. The roadmap above assumes sustainable pace — if you compress it, you will stop.

**5. Visas and legal reality.** If you're not from the country you want to work in, the constraint is not skill, it's paperwork. Plan the sequence: study → work → residency, or remote-first company → relocation. This determines which of Part 1's paths is even available to you, and it is the most common reason good plans fail silently.

**6. Choosing the wrong domain is worse than choosing the wrong tool.** Berkeley's Data Science BA demands a three-course domain cluster; Purdue's AI degree demands cognitive psychology and philosophy of science. This is not decoration — it is the mechanism by which you know what the numbers *mean*. Pick a domain you'd read about for free.

**7. Evaluation and reliability is the undervalued skill of the decade.** Everyone can build a demo. Almost nobody can tell you whether it works, reproducibly, under load, on adversarial input. Hamel Husain and Shreya Shankar built a whole discipline (and a course and a book) out of this gap. It is the highest-leverage non-obvious skill available right now.

**8. Learn to direct coding agents, and to distrust them.** METR's randomised trial (July 2025) found experienced open-source developers were **19% slower** with early-2025 AI tools while *believing* they were faster. The Feb 2026 update estimated an 18% speedup with a confidence interval that included zero. **The lesson is not "AI doesn't work" — it's that your perception of your own productivity is unreliable when using it.** Measure. Keep the parts of the work where you are the bottleneck.

**9. Communication is a technical skill with a technical payoff.** The highest-paid engineers are the ones whose work gets adopted. Writing persuasively about systems is worth more than another framework.

**10. The cost of the wrong first job is lower than the cost of no first job.** In a market where entry-level hiring is down 65–76%, taking a data analyst role, an IT role, or a non-AI software role and *building on the side* beats waiting for the perfect AI title. Lightcast: ~55% of CS grads now start in non-SWE jobs. That is not failure; that is the on-ramp.

**11. AI safety and alignment is a real but unquantified career.** Technical alignment work exists (interpretability, red-teaming, evals, policy). Anthropic publishes circuit-tracing research; there are real research roles. But **I could not verify a reliable 2025–26 estimate of demand** in this area. Treat it as a genuine path with unknown size, not a guaranteed one.

**12. Non-US markets are different, not worse.** India counted 290,256 AI postings in 2025, projected +32% for 2026, but **fresher AI/ML hiring grew 19% vs 54% for 13–16 years' experience** — the same senior-skew as everywhere else. Europe has real specialist roles (Nebius inference optimisation, for example). The senior-skew is global; plan for it wherever you are.

---

## Part 7 — Honest uncertainty: what I could not verify

A report that claims no gaps is lying. These are the specific things the evidence does not settle:

- **Tanay Kothari's master's completion.** His own podcast account says he left the Stanford master's early to start FeatherX; his company bio and a profile index say he holds the MS. **Treat the MS as likely but not fully confirmed.** His BS in CS (2016–20), TA role under Andrew Ng, AIML research, IOI bronze medal (2015) and FeatherX acquisition are all well-supported.
- **"ML engineer" BLS projections do not exist.** BLS has no AI/ML-engineer occupation. Any figure you see is an aggregation of software-developer, data-scientist and research-scientist series. Be suspicious of anyone quoting one.
- **OMSCS's current acceptance rate** is not published as a headline by Georgia Tech. The 70.7% figure is historical (the founder's own article); higher third-party figures are unverified.
- **"95% of AI pilots fail"** is not a reproducible statistic. The MIT NANDA report attaches 95% to four different denominators, never publishes the numerator, and was removed from MIT's site. Use the narrower, defensible version.
- **No audited figure exists for "% of AI-course takers who get AI jobs."** Only proxies: 45% employed two months after a UK conversion course (n=265), an audited bootcamp average near 71%, and vendor self-reports of 63–88%. Distrust any clean number.
- **Forward-deployed engineering and MLOps have no tracked job series.** They are real hiring categories with no postings count behind them.
- **The 2026 layoff total is a running estimate**, and layoffs.fyi's own counter changed materially between reads on the same day. Treat ~150k as a floor, not a fact.
- **Startup failure for *AI specifically*** has no clean number. The best primary evidence is the Census paper's +3pp annual exit differential, not a headline percentage.
- **OpenAI's headcount and pay** are not disclosed; public estimates differ by roughly 2×.
- **Which exact subfield will be hottest in 2033** is unknowable. The plan above deliberately optimises for robustness across scenarios rather than for a single bet.

---

## The whole report in ten lines

1. The junior rung is being removed — 22–25 year-olds in AI-exposed jobs are ~19% below trend — so you must manufacture your own competence.
2. Credentials clear the screen; they do not create the career. Every winner in Part 1 shipped something before anyone asked them to.
3. The in-demand role in 2026 is **AI product engineer**: software engineering with models in the loop, plus evaluations.
4. The premium is real but 9–15% outside Anthropic and OpenAI, not 3×.
5. Top curricula agree on seven things: calculus/linear algebra/probability, discrete maths and algorithms, a systems course, 2–3 ML courses, statistics, an original project, and ethics.
6. No curriculum teaches the things that currently pay best (agents, context engineering, evals). That gap is your advantage.
7. The roadmap is six phases, each ending in a **shipped artefact**: deploy → evals → write in public → pick one depth → compound → own something.
8. The highest-leverage underrated bets are **inference/performance engineering** and **evaluation/reliability**.
9. In every one of the four market scenarios, the same three things save you: fundamentals, artefacts, and depth.
10. Your biggest risk is not AI. It is building in private.

---

*Built from the primary sources cited inline — Stanford/MIT/CMU/Berkeley/ETH/Cambridge/IITB/GT program requirements, BLS 2025–35 projections, Stanford Digital Economy Lab (Aug 2026), SignalFire 2025/2026, NY Fed (Feb 2026), Levels.fyi, Robert Half 2026, Lightcast, CRA Taulbee 2025, SBA and Census business-survival data, and the published bios of the ~40 individuals named in Part 1.*
