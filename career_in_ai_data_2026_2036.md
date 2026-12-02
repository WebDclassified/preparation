# A Practical AI and Data Career Roadmap for 2026–2036

**Research snapshot: 2 December 2026.** This report combines a reality check on the labor market, a curated review of technical leaders and AI-company founders, course-curriculum comparisons, and a staged career roadmap. It is not a ranking of the “best” people or a guarantee of a job.

> **Core recommendation:** Build software and data foundations, learn statistics and ML, specialize in a real domain, use AI tools, and prove you can deliver a reliable result. Do not build your plan around one model, one certificate, or one fashionable job title.

## Contents

1. [Executive summary](#executive-summary)
2. [How to interpret people’s “current knowledge”](#how-to-interpret-peoples-current-knowledge)
3. [Reality check: the 2026 AI and data job market](#reality-check-the-2026-ai-and-data-job-market)
4. [Technical and data leaders: education and public work](#technical-and-data-leaders-education-and-public-work)
5. [AI-company founders and CEOs](#ai-company-founders-and-ceos)
6. [Course and curriculum comparison](#course-and-curriculum-comparison)
7. [A staged 18-month roadmap with real-life outcomes](#a-staged-18-month-roadmap-with-real-life-outcomes)
8. [Career tracks and what to prioritize](#career-tracks-and-what-to-prioritize)
9. [Ten-year scenarios and probabilities](#ten-year-scenarios-and-probabilities)
10. [Failure modes and practical rules](#failure-modes-and-practical-rules)
11. [A 30-day starting plan](#a-30-day-starting-plan)
12. [Sources and research limitations](#sources-and-research-limitations)

---

## Executive summary

The most durable career strategy is not “learn prompt engineering.” It is to become someone who can:

1. Understand a real problem in a business, public-service, or scientific domain.
2. Find, query, clean, validate, and explain data.
3. Build understandable, tested software and dependable data systems.
4. Apply statistics and machine learning when they are useful.
5. Use AI systems while evaluating their outputs and handling their failure modes.
6. Communicate trade-offs and show evidence of impact.

This combination can lead to data engineering, analytics, data science, ML/AI engineering, research engineering, or product and startup work. It is more robust than specializing narrowly in one framework or model API.

A practical order is:

**Python + SQL + software fundamentals → statistics and data systems → ML fundamentals → one specialization → deployment and evaluation → real users or real operational experience.**

A degree can be important for some research roles, regulated fields, and employers. It is not a substitute for demonstrated skills, and it is not the only route into applied AI engineering. Conversely, a portfolio is not guaranteed to bypass hiring filters or replace credentials where they are required.

---

## How to interpret people’s “current knowledge”

There is no reliable public way to assign a person a score for “how much they know.” A degree, title, paper count, or famous product is not a total measure of expertise. What can be checked is a person’s education, research, products, and public responsibilities. The tables below describe those signals; comments about a person’s present-day expertise are inferences from public work, not private knowledge assessments.

A person’s biography also does not establish that they personally built every system attributed to their company. Large AI and data products are team efforts, and founders often move away from day-to-day technical work as their organizations grow.

### Self-assess your current level

You have not shared enough information to assess your personal starting point. Score yourself in each area:

| Area | 0 — New | 1 — Following tutorials | 2 — Can build independently | 3 — Can operate, debug, and explain trade-offs |
|---|---|---|---|---|
| Python and software fundamentals | | | | |
| SQL and data modeling | | | | |
| Statistics and experiments | | | | |
| Data pipelines and systems | | | | |
| ML/AI evaluation | | | | |
| Product sense and communication | | | | |

A key distinction is **following a tutorial** versus **building independently**. Employers need people who can handle unfamiliar data, ambiguous requirements, and failures—not only reproduce a notebook.

---

## Reality check: the 2026 AI and data job market

### AI use is widespread, but widespread use is not the same as widespread value

Stanford’s [2026 AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report) reports organizational AI adoption at 88% and generative AI use in at least one business function at 70% of organizations. Yet deployment of AI agents remained in the single digits across nearly all business functions. Many organizations use AI somewhere; far fewer have dependable autonomous workflows operating broadly.

AI capability is improving quickly but unevenly. The same report describes strong performance on some benchmarks and meaningful failures on others. This is why evaluation, monitoring, human review, and clear failure handling remain valuable engineering work.

### Entry-level work is under pressure—but the evidence does not support a simple “AI has eliminated jobs” story

The newest broad employer-and-worker evidence found for this report is the [OECD’s 1 December 2026 report](https://www.oecd.org/en/publications/the-employment-impact-of-ai_2d7de510-en/full-report.html), based on its 2026 employer and worker surveys. Among AI-adopting employers surveyed, 39% reported increased headcount and 11% reported reduced headcount. The OECD says AI was a major factor in reductions at only a small fraction of adopters. But, where AI had contributed to reductions, early-career workers were more likely to be affected.

There is a concerning junior-hiring signal in other data. Stanford’s [2026 AI Index economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) reports that software-developer employment among 22–25-year-olds fell nearly 20% from 2024. LinkedIn’s [November 2026 labor-market update](https://delivery-p143253-e1476319.adobeaemcloud.com/adobe/assets/urn:aaid:aem:81f9d6ec-0f61-4559-bfca-1e9e05e2d374/original/as/AI%20Labour%20Market%20Update%20-%20November%202026%201.pdf) also reports weaker entry-level hiring in several AI-augmented technical roles.

**Interpretation:** hiring conditions, business cycles, and automation are interacting. The evidence supports taking the junior bottleneck seriously; it does **not** establish that AI alone caused it.

### Some data-related occupations are projected to grow—but growth does not guarantee easy entry

The U.S. Bureau of Labor Statistics projects data-scientist employment to grow **33.5% from 2024 to 2034**, or about 82,500 additional jobs, compared with **3.1% growth for all occupations** in that period ([BLS, July 2026](https://www.bls.gov/opub/ted/2026/artificial-intelligence-information-technology-and-employment-2024-34.htm)). These are U.S. projections, not a promise of a job for each graduate. Data engineering is not reported as a separate occupation in that table.

The [World Economic Forum’s 2025 employer survey](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/2-jobs-outlook/) projected substantial job creation and displacement by 2030, including growth in AI, big-data, and software roles. These are **survey-based forecasts**, not observed outcomes or individual career guarantees.

### Practical conclusions

- **Don’t optimize for a job title alone.** “AI engineer” means different things at different employers.
- **A degree alone won’t differentiate you.** A portfolio alone may not overcome every hiring filter either; both can matter depending on location and role.
- **Research scientist is a different path from applied AI engineering.** Deep research roles often require advanced math, research experience, and commonly a graduate degree. Most applied AI product work does not require inventing new foundation models.
- **Generic AI demos are easy to copy.** Demonstrating evaluation, reliability, cost control, domain knowledge, and user impact is more valuable than showing that you can connect a model API to a chat interface.
- **The junior ladder may be changing.** Seek internships, apprenticeships, internal projects, open-source work, and adjacent roles where you can gain real operating experience.

---

## Technical and data leaders: education and public work

This is a representative, non-ranked sample. Their work is often collaborative, and public biographies do not reveal everything they know or do day to day.

| Person | Education and path | Public evidence of expertise |
|---|---|---|
| **Ilya Sutskever — deep learning** | University of Toronto undergraduate and PhD studies; his doctoral work examined training recurrent neural networks. | His thesis and career at Google Brain/OpenAI point to deep learning, sequence models, and large-scale model research. He later co-founded Safe Superintelligence. ([U of T profile](https://www.sgs.utoronto.ca/profile/ilya-sutskever/), [thesis](https://www.cs.toronto.edu/~ilya/pubs/ilya_sutskever_phd_thesis.pdf)) |
| **Dario Amodei — foundation models and AI safety** | Stanford undergraduate study, a Princeton PhD in physics, and a Stanford Medicine postdoc; then Google Brain and OpenAI. | His documented work includes leading research on GPT-2/GPT-3 at OpenAI and work on interpretability and human feedback. ([Hertz Foundation profile](https://www.hertzfoundation.org/people/dario-amodei/), [Anthropic leadership](https://www.anthropic.com/company/leadership)) |
| **Demis Hassabis — AI research leadership** | Computer science at Cambridge; video-game programming and company-building; PhD in cognitive neuroscience at UCL. | His career links AI, neuroscience, games, and research-organization leadership; DeepMind’s major results were team achievements. ([Royal Society profile](https://royalsociety.org/people/demis-hassabis-13817/)) |
| **Fei-Fei Li — computer vision and human-centered AI** | Physics degree at Princeton, then a PhD in electrical engineering at Caltech. | ImageNet and the ImageNet Challenge are major examples of **data and evaluation infrastructure** helping a field advance—not just model invention. ([Stanford HAI profile](https://hai.stanford.edu/people/fei-fei-li)) |
| **Yann LeCun — machine learning and perception** | Engineering diploma from ESIEE; PhD in computer science from Université Pierre et Marie Curie. | His record includes foundational work on convolutional networks, machine learning, and computer vision. ([ACM Turing Award profile](https://amturing.acm.org/award_winners/lecun_6017366.cfm)) |
| **John Jumper — AI for science** | Physics and mathematics at Vanderbilt, theoretical physics at Cambridge, and a chemistry PhD at the University of Chicago. | His path combined physics, molecular simulation, biology, and ML; he led the development of AlphaFold2 with a large DeepMind team. ([Crick profile](https://www.crick.ac.uk/about-us/leadership-and-structure/scientific-advisory-board/john-jumper)) |
| **Andrew Ng — applied ML, education, entrepreneurship** | Degrees from Carnegie Mellon, MIT, and UC Berkeley; later Stanford research and teaching, Google Brain, and Baidu. | His record spans ML research, large-scale applied AI, education, and AI ventures. He has authored or co-authored 200+ papers. ([official bio](https://www.andrewng.org/)) |
| **Jeff Dean — systems and AI infrastructure** | Computer science and economics at Minnesota; computer science PhD at Washington; joined Google in 1999. | His documented contributions include distributed systems such as MapReduce and Bigtable, along with major ML infrastructure. ([Stanford HAI profile](https://hai.stanford.edu/people/jeff-dean)) |
| **Matei Zaharia — data engineering and distributed systems** | Computer science degrees from Waterloo and UC Berkeley, where he completed his PhD. | Started Apache Spark during his PhD; his work spans data systems, cloud computing, databases, and ML infrastructure. ([Berkeley faculty profile](https://www2.eecs.berkeley.edu/Faculty/Homepages/matei.html)) |
| **Ali Ghodsi — data platforms and company leadership** | Computer engineering and an MBA at Mid Sweden University; PhD in distributed computing at KTH. | Co-created Apache Spark and co-founded Databricks; a strong example of systems research connected to company-building. ([Berkeley faculty profile](https://www2.eecs.berkeley.edu/Faculty/Homepages/aligh.html)) |
| **Bill Dally — compute and AI hardware** | Electrical engineering at Virginia Tech and Stanford; computer science PhD at Caltech. | His work concerns computer architecture, parallel computing, networking, and high-performance systems underlying AI. ([NVIDIA Research profile](https://research.nvidia.com/person/william-dally)) |
| **Jensen Huang — engineering-led business leadership** | Electrical engineering at Oregon State and a master’s at Stanford; worked at LSI Logic and AMD before founding NVIDIA. | His public career is evidence of platform strategy and company-building around computing—not proof that he personally does all of NVIDIA’s research. ([NVIDIA bio](https://nvidianews.nvidia.com/bios/jensen-huang)) |
| **Wes McKinney — data tools and open source** | Studied theoretical mathematics at MIT; worked in quantitative research before building pandas. | His work on pandas and Apache Arrow shows how solving a recurring, practical data-wrangling problem can become important infrastructure. ([Wes McKinney’s biography](https://wesmckinney.com/about)) |
| **DJ Patil — data science, products, and policy** | Mathematics at UC San Diego and a PhD in applied mathematics at Maryland. | Worked across weather forecasting, LinkedIn, government, and health technology; a useful example of applying data skills outside AI labs. ([White House biography](https://obamawhitehouse.archives.gov/blog/2015/02/18/white-house-names-dr-dj-patil-first-us-chief-data-scientist)) |
| **Cassie Kozyrkov — decision intelligence and AI adoption** | Studied economics and mathematical statistics; also pursued psychology and neuroscience. | Her public work focuses on decision-making, statistics, communicating technical ideas, and organizational AI adoption—not on building frontier models. ([Fortune profile](https://fortune.com/2023/09/06/google-chief-decision-scientist-cassie-kozyrkove-why-left-company-helping-business-leaders-choices-ai/)) |

### Patterns from the technical careers

There is **no single degree recipe**. These people studied computer science, physics, engineering, mathematics, neuroscience, and other subjects. Several patterns do recur:

- Deep competence in at least one area.
- Work on a concrete artifact: a system, dataset, model, benchmark, product, or research result.
- Collaboration and mentorship.
- A connection between technical work and a real use case.
- Breadth added over time—not a shallow collection of every trending tool.

A key distinction: **being an influential CEO is not the same as being a leading model researcher**. Jensen Huang’s and Sam Altman’s careers, for example, are useful for studying engineering-led leadership, product, and company-building—not as a syllabus for becoming an ML researcher.

---

## AI-company founders and CEOs

“Successful company” can mean durable product usage, revenue, scientific impact, funding, acquisition, or public-market listing. These outcomes are not interchangeable. Founder biographies also have strong **survivorship bias**: they describe people whose companies became visible, not the much larger number of people who tried similar things and did not.

| Company and people | What is documented about learning and prior work | Product or company outcome |
|---|---|---|
| **Wispr Flow — Tanay Kothari and Sahaj Garg** | Wispr’s [founder bios](https://wisprflow.ai/media-kit) say Kothari studied computer science and AI at Stanford, taught its deep-learning course, and built products before Wispr. Garg studied engineering at Stanford and worked across AI, computer systems, and product architecture. | Flow is a voice-first dictation product. Wispr reports thousands of users and says the average user types 72% of their characters with Flow after six months; these are **company-reported metrics**, not independently audited career outcomes. ([Wispr media kit](https://wisprflow.ai/media-kit), [Stanford CS230 course page](https://cs230.stanford.edu/)) |
| **OpenAI — Sam Altman and a broader founding team** | Altman attended Stanford and left without completing a degree, then co-founded Loopt and led Y Combinator. That is a product, business, and company-building path—not a conventional AI-research curriculum. ([YC profile](https://www.ycombinator.com/blog/sam-altman-on-how-to-build-the-future), [Vox profile](https://www.vox.com/2014/3/18/11624658/y-combinators-new-head-startup-whisperer-sam-altman-is-quite-a-talker)) | OpenAI’s ChatGPT became a major AI product. Do not infer that Altman’s background alone created it; the company has extensive research and engineering teams. ([ChatGPT launch](https://openai.com/index/chatgpt/)) |
| **Anthropic — Dario and Daniela Amodei, with research co-founders** | Dario’s path includes physics, biophysics, Google Brain, and OpenAI research leadership. Daniela’s public profile includes humanities, policy, recruiting, and operational leadership. The [company’s leadership page](https://www.anthropic.com/company/leadership) documents a broader mix of research, compute, product, and organizational responsibilities. | Built Claude and a frontier AI company; Anthropic completed its IPO in November 2026 ([company announcement](https://www.anthropic.com/news/ipo-close)). A company exit or listing is not a general career expectation. |
| **Perplexity — Aravind Srinivas and co-founders** | Srinivas studied at IIT Madras and completed a Berkeley computer-science PhD after research experience at AI labs. His co-founders brought complementary experience in ML research, engineering, and company-building. ([Berkeley Engineering profile](https://engineering.berkeley.edu/news/2025/03/berkeley-alum-wants-to-make-the-planet-smarter/)) | Built an AI answer/search product that emphasizes citations. A practical product choice—ground answers in sources—addresses a user trust problem rather than merely using a new model. |
| **Cursor / Anysphere — Michael Truell, Sualeh Asif, Arvid Lunnemark, Aman Sanger** | The founding group were MIT peers with software and AI experience. Public biographies document parts of their paths, but not a complete set of course transcripts. | Built an AI coding environment. Cursor’s acquisition by SpaceX became effective on 14 August 2026; the SEC filing reported an implied equity value of $60 billion ([Cursor announcement](https://cursor.com/blog/joining-spacex), [SEC filing](https://www.sec.gov/Archives/edgar/data/1181412/000162828026056945/spcx-20260814.htm)). |
| **Mistral AI — Arthur Mensch, Guillaume Lample, Timothée Lacroix** | Mensch studied mathematics, computer science, and ML, then worked in research at DeepMind. The founding team brought experience from research labs, including DeepMind and Meta. ([Mistral founders](https://mistral.ai/about/), [École Polytechnique profile](https://www.polytechnique.edu/en/news/arthur-mensch-ceo-mistral-acting-big-brother-ecole-polytechnique-ai-and-entrepreneurship)) | Building frontier models, developer products, and enterprise AI systems. Their research experience is relevant to this company’s work, but is not required for every AI product role. |
| **Cohere — Aidan Gomez** | Studied computer science at Toronto and Oxford, worked with Google Brain, and co-authored “Attention Is All You Need,” the Transformer paper. ([Gomez’s site](https://aidangomez.ca/), [ITU profile](https://commission.aiforgood.itu.int/commissioners/aidan-gomez/)) | Built an enterprise-oriented AI company. His biography illustrates a research-to-product route, but is an unusually strong research background—not the minimum requirement for an AI application engineer. |
| **Runway — Cristóbal Valenzuela, Anastasis Germanidis, Alejandro Matamala Ortiz** | The founding team combined art/design, computer science, AI research, and NYU’s Interactive Telecommunications Program. Valenzuela studied economics/business and later design and AI in art; Germanidis has computer science and AI experience. ([NYU founder profile](https://tisch.nyu.edu/giving/the-tisch-gala/tisch-gala-2026/cristobal-valenzuela), [NYU founder announcement](https://tisch.nyu.edu/itp/news/spring-2023/itp-alumni--founders-of-runway--featured-in-the-new-york-times.html)) | Built AI tools for image and video creation. Their team mix is a useful product lesson: creative tools need design and workflow understanding as well as ML. |
| **Hugging Face — Clément Delangue, Julien Chaumond, Thomas Wolf** | The founders combined product/business work, software engineering, and research. Wolf’s path included physics and patent law before AI; Chaumond’s background includes computer science; Delangue’s includes product work. | Built a major platform for sharing models, datasets, and applications. NVIDIA announced an agreement to acquire it, but as of this report the deal was **pending regulatory approval**, not completed ([NVIDIA announcement](https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/), [SEC filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000078/nvda-20260902.htm)). |
| **Scale AI — Alexandr Wang; current CEO Francis deSouza** | Wang studied AI at MIT and left before graduating; he built Scale around data services for AI. In 2026 Scale appointed deSouza CEO; his prior experience includes enterprise technology leadership and engineering degrees from MIT. ([Scale CEO announcement](https://scale.com/blog/scale-appoints-new-ceo), [2025 company update](https://scale.com/blog/scale-ai-announces-next-phase-of-company-evolution)) | Scale’s work spans data, model evaluation, and AI applications. Wang moved to Meta in 2025; the current CEO’s experience shows that company leadership can change as a startup grows. |
| **Databricks — Ali Ghodsi and Matei Zaharia** | Ghodsi’s doctorate is in distributed computing; Zaharia started Spark during his Berkeley PhD. Their paths connect academic systems research to production data platforms. ([Ghodsi profile](https://www2.eecs.berkeley.edu/Faculty/Homepages/aligh.html), [Zaharia profile](https://www2.eecs.berkeley.edu/Faculty/Homepages/matei.html)) | Built a data and AI platform. Their story is especially relevant to data engineers: the infrastructure behind AI is itself a valuable technical domain. |
| **NVIDIA — Jensen Huang and Bill Dally** | Huang’s training is electrical engineering and his early career included semiconductor companies; Dally’s is computer architecture and parallel systems. ([Huang bio](https://nvidianews.nvidia.com/bios/jensen-huang), [Dally profile](https://research.nvidia.com/person/william-dally)) | NVIDIA’s position is built on computing platforms and infrastructure, not just AI applications. Hardware, systems, and software ecosystems create career paths too. |

### What this founder sample does—and doesn’t—tell you

It tells you that teams often combine **technical depth, product judgment, execution, and domain understanding**. It does **not** tell you that dropping out, going to a particular university, raising funding, or starting a company is a reliable route to success.

Most founders’ complete course histories are not public. Where a person’s education is documented, we can compare the relevant program’s curriculum; we cannot responsibly claim that one particular class caused their success.

---

## Course and curriculum comparison

These curricula are useful for different purposes. A current syllabus is a **proxy** for what a program teaches now, not proof of what a specific alumnus studied in a past year.

| Course or curriculum | What makes it useful | Best for / limitation |
|---|---|---|
| [DeepLearning.AI + Stanford Online Machine Learning Specialization](https://www.deeplearning.ai/specializations/machine-learning) | Beginner-friendly progression through regression, classification, neural networks, trees, clustering, recommenders, and reinforcement learning, using Python. | Strong structured starting point. Guided assignments do not replace an independent project or production experience. |
| [Stanford CS229: Machine Learning](https://cs229.stanford.edu/) | Broad, mathematically grounded ML: supervised and unsupervised learning, learning theory, deep learning, and reinforcement learning. Requires solid Python/NumPy, probability, calculus, and linear algebra. | Use if you already have the prerequisites and want depth. Not the easiest first course. |
| [Stanford CS230: Deep Learning](https://cs230.stanford.edu/) | Neural-network foundations, architectures, practical ML work, programming assignments, and a final project. | A good structured deep-learning course; Tanay Kothari’s Wispr bio says he taught Stanford’s deep-learning course. The current syllabus is not necessarily the exact version he took or taught. |
| [MIT 6.7960: Deep Learning](https://deeplearning6-7960.github.io/2025/index.html) | Advanced treatment of neural architectures, backpropagation, generalization, and applications such as vision, language, and robotics. | Strong after ML and math foundations; too demanding as a first course. The link is the **Fall 2025** course page, not a promise future offerings are identical. |
| [fast.ai Practical Deep Learning for Coders](https://course.fast.ai/) | Build-first approach using practical datasets and applications across vision, language, tabular data, and deployment. | Great for coding momentum. Check current library documentation as tools change; supplement it with stronger statistics and software engineering if needed. |
| [Stanford CS329S: Machine Learning Systems Design](https://stanford-cs329s.github.io/) | Focuses on data, evaluation, deployment, monitoring, reliability, and the human/business side of ML systems. | Excellent for ML engineering after you know basic ML and can code. It is not a beginner course. |
| [DataTalks.Club ML Zoomcamp](https://github.com/DataTalksClub/ml-zoomcamp) | Practical ML engineering with projects that move toward deployment. | Useful for creating portfolio evidence. Less theoretical than a rigorous university ML sequence. |
| [DataTalks.Club Data Engineering Zoomcamp](https://github.com/DataTalksClub/docs/blob/main/courses/data-engineering-zoomcamp/curriculum.md) | A pipeline-oriented curriculum covering Docker, SQL, infrastructure, orchestration, warehouses, dbt, batch processing, and streaming. | Strong practical option for data engineering. Tools change between cohorts; learn the underlying concepts as well as the named stack. |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1) | Hands-on work with Transformers, datasets, tokenizers, and the Hugging Face ecosystem. | Take after Python and basic ML. It is a specialization, not a substitute for software engineering, statistics, or data systems. |

**Recommended approach:** take one introductory ML course, build one project, choose a role, then add one role-specific course. Do not take all nine.

---

## A staged 18-month roadmap with real-life outcomes

Assume roughly **10–15 focused hours per week**. Your timeline may be shorter with prior experience or longer around work and family commitments. Deliverables matter more than the calendar.

### Step 0 — Choose a target and measure your starting point

Read 25–30 job postings in the region where you want to work. Record the requested skills, years of experience, degree requirements, and business domain. Choose **one primary path** from the list below, not “all of AI.”

**Real-life outcome:** a one-page target plan—for example, “data engineer in healthcare,” not simply “learn AI.”

### Step 1 — Build a working programming and data foundation

Learn Python, SQL, Git, the command line, debugging, basic data structures, and how to write tests. Learn enough probability, statistics, linear algebra, and calculus to understand the methods you use. Start with the [Machine Learning Specialization](https://www.deeplearning.ai/specializations/machine-learning) once you can code basic Python.

**Real-life outcome:** take a messy public dataset, clean it reproducibly, write useful SQL queries, and publish a small tested program with a clear README.

### Step 2 — Learn how to make data trustworthy

Study relational databases, schemas, joins, transactions, APIs, validation, data modeling, and error handling. Then build an ingestion pipeline with scheduled runs, retries, backfills, and tests. The [Data Engineering Zoomcamp](https://github.com/DataTalksClub/docs/blob/main/courses/data-engineering-zoomcamp/curriculum.md) is one practical route.

**Real-life outcome:** a daily pipeline that ingests public data into a database or warehouse, catches malformed records, can be rerun safely, and documents its assumptions.

### Step 3 — Learn ML by evaluating a real decision

Study regression, classification, trees, clustering, feature engineering, train/validation/test splits, data leakage, and evaluation metrics. Learn to establish a simple baseline before trying a complicated model. For data science, add statistical inference, experimental design, and causal reasoning.

**Real-life outcome:** a model that predicts something useful—such as demand or failure risk—with a defensible time-based test set, error analysis, and a clearly explained recommendation. A high model score without a credible test design is not a credible result.

### Step 4 — Specialize instead of collecting tools

Pick the relevant branch:

| Path | Prioritize | Example outcome |
|---|---|---|
| **Data engineer** | SQL, Python, data modeling, orchestration, cloud storage/warehousing, dbt, Spark, data quality, permissions, monitoring. | A reliable pipeline another engineer can operate, backfill, and trust. |
| **Data scientist** | Statistics, experiments, causal inference, time series, business metrics, domain knowledge, communication. | A recommendation that changes a product or operating decision—not just a notebook. |
| **ML / AI engineer** | Software engineering, model APIs, retrieval, evaluation, model serving, latency, cost, monitoring, human fallback. | An AI feature with measured quality, acceptable cost, logging, and a plan for failures. |
| **Research engineer / scientist** | Mathematics, papers, experiment design, reproducing results, research writing. A graduate degree is common for scientist roles. | A reproduced result or research contribution that others can verify. |
| **AI product builder / founder** | Customer discovery, prototypes, distribution, pricing, sales, privacy, support—as well as technical execution. | A small product used repeatedly by real users, with evidence of a problem solved. |

### Step 5 — Learn deep learning or LLMs when your goal needs them

Study neural networks with [CS230](https://cs230.stanford.edu/), [fast.ai](https://course.fast.ai/), or the [Deep Learning Specialization](https://www.deeplearning.ai/specializations/deep-learning)—choose one. For LLM application work, follow with the [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1).

Do not fine-tune a model or build a complex agent just because it is fashionable. First ask whether a simpler baseline, retrieval, rules, or a standard model API is enough.

**Real-life outcome:** a useful AI feature—such as extracting structured facts from documents—with a test set, error categories, latency and cost measurements, and a human review path for uncertain results.

### Step 6 — Make it behave like a real service

Learn APIs, Docker, one cloud platform, CI/CD, logs, monitoring, secrets handling, access controls, and basic security and privacy practice. For ML systems design, use [CS329S](https://stanford-cs329s.github.io/) as a curriculum reference.

**Real-life outcome:** another person can run the project; you can notice when it fails; user data is handled deliberately; and you can explain its operating cost.

### Step 7 — Earn evidence of work outside a course

Do one substantial capstone, internship, open-source contribution, internal automation project, research collaboration, or small paid project. Ask people in your target role to critique it. Make the project easy to inspect: problem, data, assumptions, baseline, results, limitations, setup, and demo.

**Real-life outcome:** a credible case study you can discuss in an interview, including what failed and what you changed—not just a list of certificates.

### Step 8 — Keep developing from experience

After your first role or serious project, specialize based on actual work: reliability, model evaluation, data governance, scientific computing, privacy, platform engineering, or a specific industry. Revisit tools frequently; keep the fundamentals stable.

**Real-life outcome:** you become the person trusted with higher-consequence work because you understand both the technical system and the domain decisions it supports.

---

## Career tracks and what to prioritize

### Data engineering

Best fit if you enjoy systems, databases, reliability, and making information available to other teams.

**Core skills:** SQL, Python, database design, data modeling, APIs, ingestion, orchestration, cloud storage and warehouses, dbt, Spark where relevant, testing, observability, access control, and cost management.

**Proof of skill:** an end-to-end pipeline with data validation, idempotent reruns, backfills, documentation, and monitoring.

### Data science and analytics

Best fit if you enjoy asking what the data means and helping people make better decisions.

**Core skills:** statistics, SQL, experimental design, causal inference, forecasting where relevant, model evaluation, visualization, domain knowledge, and clear communication.

**Proof of skill:** a measured analysis that explains uncertainty and recommends a decision, not merely a high-accuracy model.

### ML / AI engineering

Best fit if you enjoy building software products with probabilistic components.

**Core skills:** solid software engineering, APIs, ML fundamentals, model and retrieval selection, evaluation sets, latency and cost measurement, deployment, monitoring, privacy, and safe fallback behavior.

**Proof of skill:** a deployed feature with a real evaluation, failure analysis, and operating-cost estimate.

### Research engineering and research science

Best fit if you enjoy mathematical depth, experiments, and reading or producing research. Research-scientist roles frequently expect graduate-level preparation, though research engineer roles vary more.

**Proof of skill:** reproduce a published result, write down what changed, share code and experimental details, and explain what the result does not establish.

### AI product or entrepreneurship

Best fit if you enjoy customer problems, iteration, sales, and uncertainty—not just model development.

**Core skills:** customer discovery, product design, prototyping, pricing, go-to-market, distribution, team leadership, privacy, and technical judgment.

**Proof of skill:** real users repeatedly use the product to solve a problem, and you can explain evidence of value and retention.

---

## Ten-year scenarios and probabilities

These are **planning weights, not statistically estimated forecasts**. No credible source can give a precise probability for an individual’s career outcome—especially without their location, background, available time, and constraints.

| Possible 2026–2036 outcome | Planning weight | What it would mean for a learner |
|---|---:|---|
| **Broad adoption with human accountability** | **55%** | AI becomes ordinary in many roles. People who can define problems, work with data, build systems, and verify results remain valuable. |
| **Faster agent automation and a tighter junior pipeline** | **25%** | More routine tasks are automated; fewer generic entry-level openings; higher value on system ownership, judgment, domain context, and experience. |
| **Slower, uneven adoption** | **15%** | Security, regulation, cost, and organizational change limit deployment. Core software, data, and domain skills remain useful even if AI adoption is less dramatic. |
| **A major capability jump causes unusually rapid disruption** | **5%** | New kinds of work and severe transitions arrive faster than expected. Low planning weight, potentially high impact. |

The current evidence supports both **rapid adoption** and **uneven realization of value**. For career planning, the robust strategy is to become good at building and checking useful systems—not to bet that one specific model, framework, or job title will last a decade.

A personal probability of success would be false precision without knowing your current level, country, time budget, financial constraints, language skills, and target role. Those factors strongly affect the outcome.

---

## Failure modes and practical rules

- **Doing courses indefinitely without shipping anything.** After a course, make something independent.
- **Copying a tutorial and calling it a portfolio project.** Change the problem, data, evaluation, and product context.
- **Learning only prompt patterns.** Learn software engineering, data, evaluation, and statistics too.
- **Ignoring fundamentals because AI can generate code.** You still need to review, test, debug, and take responsibility for what ships.
- **Collecting every new framework.** Pick one cloud and a small practical stack; learn transferable ideas.
- **Claiming business impact without measuring it.** Compare against a baseline and track failures, cost, and user outcomes.
- **Putting confidential or personal data into tools without authorization.** Treat privacy, permissions, and data handling as part of engineering.
- **Assuming a founder’s biography is a recipe.** Exceptional outcomes depend on teams, timing, resources, markets, and luck—not only courses or hard work.

### Suggested weekly study schedule (10 hours)

- 3 hours: a structured course or book.
- 4 hours: building and debugging your own project.
- 1 hour: statistics, software engineering, or systems fundamentals.
- 1 hour: reading documentation and reviewing relevant job postings.
- 1 hour: writing a project log, asking for feedback, or speaking with a practitioner.

If time is limited, reduce the number of courses—not the time spent building and understanding your work.

---

## A 30-day starting plan

1. Choose one role from the career-track section.
2. Score yourself using the 0–3 diagnostic near the top of this report.
3. Inspect 25–30 local job postings and identify recurring requirements.
4. Start one course matched to your level.
5. Build a small project in parallel and publish a clear README.
6. Ask two practitioners to review it and tell you what is missing.

A good first project is a data pipeline or analysis using a public dataset in a domain you care about. Make the outcome reproducible and explain what decision it could support.

---

## Sources and research limitations

### Labor market and AI adoption

- [Stanford HAI — 2026 AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report)
- [Stanford HAI — 2026 AI Index, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)
- [OECD — The Employment Impact of AI, 1 December 2026](https://www.oecd.org/en/publications/the-employment-impact-of-ai_2d7de510-en/full-report.html)
- [LinkedIn — AI Labor Market Update, November 2026](https://delivery-p143253-e1476319.adobeaemcloud.com/adobe/assets/urn:aaid:aem:81f9d6ec-0f61-4559-bfca-1e9e05e2d374/original/as/AI%20Labour%20Market%20Update%20-%20November%202026%201.pdf)
- [U.S. Bureau of Labor Statistics — AI, IT, and employment projections, 2024–34](https://www.bls.gov/opub/ted/2026/artificial-intelligence-information-technology-and-employment-2024-34.htm)
- [World Economic Forum — Future of Jobs Report 2025, Jobs Outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/2-jobs-outlook/)

### Course curricula

- [Stanford CS229](https://cs229.stanford.edu/)
- [Stanford CS230](https://cs230.stanford.edu/)
- [MIT 6.7960, Fall 2025](https://deeplearning6-7960.github.io/2025/index.html)
- [DeepLearning.AI Machine Learning Specialization](https://www.deeplearning.ai/specializations/machine-learning)
- [fast.ai](https://course.fast.ai/)
- [Stanford CS329S](https://stanford-cs329s.github.io/)
- [DataTalksClub ML Zoomcamp](https://github.com/DataTalksClub/ml-zoomcamp)
- [DataTalksClub Data Engineering Zoomcamp curriculum](https://github.com/DataTalksClub/docs/blob/main/courses/data-engineering-zoomcamp/curriculum.md)
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1)

### Limitations and interpretation

- The people profiled are a **curated sample**, not a representative population or ranking.
- Public biographies rarely publish full course transcripts. The report does not invent course histories.
- Company-reported product usage and traction are labeled as such; they should not be treated as independently audited facts.
- Labor forecasts are uncertain, often geographic or survey-specific, and do not guarantee individual employment outcomes.
- The four 10-year scenario probabilities are subjective planning weights, not outputs from an econometric model.
- Course pages and tool stacks change. Check the current syllabus and cost/access terms before enrolling or paying.

---

**Final recommendation:** Become a strong software-and-data builder first, then add AI depth and a domain. Build proof of work at every stage. The goal is not to predict the exact AI job market of 2036; it is to become adaptable enough to work through several versions of it.
