# Discovery Log

Findings from Phase 1 discovery. Rounds 01–04 were conducted in a ChatGPT session before this repository existed and are recorded here as reported by the user. All entries are user observations or estimates, not results of a formal institutional audit.

## Round 01 — Institutional mandate

- The initiative is **faculty-proposed**; it has not yet been formally approved by leadership. [ESTIMATE: user]
- The sponsor or lead is **not yet decided**. [ESTIMATE: user]
- The main reason leadership would support it: **comprehensive institutional AI transformation**. [ESTIMATE: user]
- Candidate partners already in view: Madan Bhandari University (resource sharing) and IIT Madras (student exposure). [ESTIMATE: user]

## Round 02 — Academic profile

- Programs: BIT, BSCS, BBA, MBA, MSAI, MSIE. [ESTIMATE: user]
- Two broad divisions: **Technology** and **Business**. [ESTIMATE: user]
- Program-to-division mapping: Technology = BIT, BSCS, MSAI; Business = BBA, MBA. MSIE's placement is unconfirmed. [ASSUMPTION]
- About **1,500 students**, mostly undergraduate. [ESTIMATE: user]
- About **50–80 faculty members**. [ESTIMATE: user]
- The Center should serve both divisions. [ESTIMATE: user]

## Round 03 — Current AI adoption

- Student AI use is **widespread**. [ESTIMATE: user]
- Commonly used tools: ChatGPT, Google Gemini, Claude. [ESTIMATE: user]
- Faculty readiness is **mixed**: some are proficient, many need practical training. [ESTIMATE: user]
- There is **no clear institutional AI policy** that the user is aware of. [ESTIMATE: user]
- Computing infrastructure is **basic** (standard computer labs; no GPU servers identified). [ESTIMATE: user]
- The user's concern: students complete assignments with ChatGPT and similar tools without real understanding, and still receive grades. [ESTIMATE: user]

## Round 04 — Assessment practices

- Methods in use: individual assignments, group and individual projects, presentations, practical labs. [ESTIMATE: user]
- Viva or defense of submissions happens **sometimes**, depending on the faculty member. [ESTIMATE: user]
- There is **no standard AI-use disclosure** requirement. [ESTIMATE: user]
- Grading uses mixed approaches (rubrics, examinations, faculty judgment). [ESTIMATE: user]
- **Systematic redesign of assessments for AI has not been adopted.** [ESTIMATE: user]

## Round 05 — Faculty development and IT capability (complete)

### Findings

- King's runs general faculty development programs and workshops **about once every three months**. [ESTIMATE: user]
- AI training does **not** have to follow that cycle. The Center can set its own timing and frequency. [ESTIMATE: user]
  - *Implication:* The training design in `03-faculty-readiness` is free to choose its own cadence (for example, short frequent sessions plus clinics), and can still use the quarterly FDPs for institution-wide sessions.
- The LMS is **Moodle**. [ESTIMATE: user]
- Staff and students use **Google Workspace**. [ESTIMATE: user]
- Academic records (grades, attendance) are **partly in Excel sheets held in various places and partly in Moodle**; there is no single central record. [ESTIMATE: user]
  - *Implications:*
    - Moodle is the natural point of integration for AI tutors, disclosure forms and learning analytics. Its version and hosting (self-hosted or vendor) are still to confirm.
    - Google Workspace gives access to Gemini for Education and NotebookLM. Which features King's license includes needs checking in `07-ai-resources`.
    - Scattered Excel records are a data-quality and privacy risk, and the main obstacle to analytics and reporting automation. Records consolidation is likely a prerequisite for some `09-automation` workflows.

- **Moodle is run by Westcliff University**, not by King's. [ESTIMATE: user]
  - *Implication:* King's cannot install Moodle plugins on its own. Any AI integration inside Moodle needs Westcliff approval. In the near term, AI tools should run alongside Moodle (Google Workspace, external web apps, links from course pages) rather than inside it.
- King's has **very limited in-house IT staff** and **no in-house software development**. [ESTIMATE: user]
- Proposed capacity model: the initiative lead (background in AI and IT) provides technical direction, supported by **student interns** and **a small number of new hires** to run an in-house setup. [ESTIMATE: user]
  - *Implications:*
    - The Center can grow its own technical team, which also gives students real project experience.
    - Key-person risk: early technical capability depends heavily on one person, so documentation, handover and continuity of interns must be designed in.
    - Automations and agents should favor low-maintenance, well-documented tools that interns can support (`09-automation`).
    - Staffing (interns, hires, supervision time) must be costed in `10-roadmap`.

- **Management is open to experimentation**, including pilots. [ESTIMATE: user]
- Faculty **can change assessment methods themselves for minor changes**. Major changes need Westcliff approval, but the process is flexible. [ESTIMATE: user]
  - *Implication:* Assessment redesign can start as faculty-level pilots (disclosure statements, viva, process evidence) inside existing course structures. Changes that alter course weightings or learning outcomes are grouped into a single, planned Westcliff submission.
- The Center will design programs **for both the Technology and Business divisions together**, as one institution-wide initiative. [ESTIMATE: user]
- **King's manages its own website and servers.** [ESTIMATE: user]
  - *Implication:* King's can host its own AI applications (chatbots, internal tools, GPU services) on its own infrastructure, independent of Westcliff's Moodle.

## Round 06 — Research activity and computing workloads (open)

Questions to answer:

1. Which courses currently involve machine learning, deep learning or LLM work, and what do students run them on?
2. What final-year projects and MSAI theses exist, and what computing do they need?
3. Is there current faculty research or publication activity that needs computing?
4. How many students per term would realistically need GPU access?

## Round 07 — Financial feasibility (open)

Questions to answer:

1. Is there any indicative budget range, or should the plan propose tiers?
2. Is there funding for interns and hires?
3. Are there existing vendors, sponsors or alumni who could support the Center?
