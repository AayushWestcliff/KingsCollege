# Master Plan — King's College AI Center

*Authoritative strategy document. Sections are filled in as phases complete. Last updated: 2026-12-10.*

## 1. Vision (draft)

To establish an AI-ready academic institution where students develop genuine AI literacy, faculty effectively integrate AI into teaching and research, and institutional operations responsibly use AI to improve educational quality and organizational effectiveness.

**Guiding principle:** The Center should improve the quality of education, not merely increase the number of AI tools available. Success means students show stronger AI literacy *and* subject understanding, faculty design AI-resilient assessments, and the institution operates more effectively. Owning GPUs or licenses is not success by itself.

## 2. Mandate and scope

- **Mandate:** Hybrid: academic, research and institutional transformation (DECISIONS D-001).
- **Primary audience for the proposal:** College leadership (D-002).
- **Investment approach:** Phased; start small and scale on demonstrated demand (D-003). Start at Tier 2: free resources, a shared API credit pool, interns, paid cloud GPU time and one GPU workstation. Actively pursue free academic programs and partnerships (D-007).
- **Computing:** Minimal baseline sized to known demand, with defined scale-up triggers (D-006). Hybrid model: free tiers, a shared API credit pool, prepaid cloud GPU, and one entry workstation (Build A); upgrade to Build B on triggers (D-009).
- **Scope:** Student readiness, faculty readiness, assessment transformation, governance, research and innovation, infrastructure and resources, institutional automation (D-004).
- **Coverage:** A shared institutional resource for both divisions (Technology and Business), not an IT-only lab.

## 3. Five responsibilities of the Center (draft)

1. **AI-ready students:** literacy, critical evaluation of AI output, responsible use.
2. **Faculty AI readiness:** across course design, content, delivery, assessment, analytics and reporting.
3. **Institutional AI transformation:** policy, governance, workflows, agents.
4. **AI research and innovation:** projects, experimentation, publications.
5. **AI infrastructure and resources:** computing, cloud, API access, academic programs.

## 4. Candidate models (not yet decided)

- **Three learning pathways:** A, AI literacy for everyone; B, Applied AI for Business (BBA, MBA, MSIE?); C, Technical AI (BIT, BSCS, MSAI).
- **Multiplier model:** Faculty AI Champions, Student AI Ambassadors and department coordinators, with a small central team setting standards.

## 5. Phases

| Phase | Focus | Status |
|---|---|---|
| 1 | Discovery and strategic definition | Complete (approved 2026-12-10) |
| 2 | Literature review and benchmarking | In progress |
| 3 | Institutional readiness assessment | Not started |
| 4 | Center architecture and strategy | Not started |
| 5 | Financial and implementation planning | Not started |
| 6 | Final institutional proposal | Not started |

Each phase ends with an approval checkpoint before the next begins.

## 6. Problem definition

Based on discovery Rounds 01–07 (`00-project/discovery-log.md`). These are user observations and estimates, to be confirmed by the baseline assessment in Phase 3.

**Learning and academic quality**

1. **AI use without assured AI literacy.** Students use ChatGPT, Gemini and Claude widely, but there is no structured teaching on verification, hallucinations, limitations or integrity boundaries.
2. **Grades may not reflect understanding.** Assessment relies on assignments, projects, presentations and labs. Viva is used only sometimes, there is no AI-use disclosure, and no systematic redesign for AI has happened.
3. **Inconsistent guidance.** Faculty AI readiness is mixed, and there is no institutional AI policy, so expectations differ from course to course.

**Access and equity**

4. **Students pay for their own AI access.** About 100 API-based projects a year rely on students' own API spending, which limits scope for those who cannot pay.
5. **Computing is basic.** Coursework runs on free Colab and Kaggle tiers or students' own laptops. This serves introductory ML, but not the planned LLM work, about 30 deep learning projects a year, or MSAI-level research.

**Institutional capacity**

6. **Limited technical capacity.** There is very little in-house IT staff and no software development, and early capability depends heavily on one person.
7. **Fragmented data.** Academic records are split between scattered Excel sheets and Moodle, which blocks analytics, reporting and automation.
8. **Partial platform control.** Moodle is run by Westcliff, so AI integrations there need Westcliff approval. King's does control its own website and servers.

**Enablers already present:** management is open to pilots; there is a quarterly FDP cycle (AI training can set its own cadence); faculty can change assessments within limits; King's has Google Workspace, its own servers, existing industry and alumni contacts, and an initiative lead with an AI and IT background.

## 7. Strategic objectives (draft)

| ID | Objective | Addresses problems | Home modules |
|---|---|---|---|
| O1 | Every student builds foundational AI literacy and responsible-use habits, with pathways suited to the Business and Technology divisions | 1 | 02 |
| O2 | Assessments reliably show individual understanding when AI is available | 2 | 04 |
| O3 | Faculty in both divisions can use AI confidently across the teaching cycle | 3 | 03 |
| O4 | An institutional AI-use policy, aligned with Westcliff, gives clear and consistent rules | 3 | 05 |
| O5 | Students have fair access to AI APIs and computing at the minimal-baseline level, with a clear path to scale | 4, 5 | 06, 07, 08 |
| O6 | Research and innovation capacity grows, with LLM projects, MSAI research and publications | 5 | 06, 08 |
| O7 | Institutional operations improve through consolidated data and human-supervised automation | 6, 7, 8 | 09 |

## 8. Success indicators (draft)

Targets will be set **after** the Phase 3 baseline. No numeric target is set before a baseline exists.

| Objective | Indicator | Baseline source |
|---|---|---|
| O1 | Share of students completing the AI literacy foundation; scores on a practical literacy task (verification, citation checking) | Student survey and a practical task in Phase 3 |
| O2 | Share of courses using AI-use categories and disclosure; share of major assessments with viva or process evidence | Course and assessment audit |
| O3 | Faculty at each competency level (AI-aware, AI-proficient, AI-integrative); training participation | Faculty survey |
| O4 | Policy approved and published; number of reported integrity cases handled under the policy | Policy status; academic office records |
| O5 | Projects supported by the API credit pool; GPU hours used and queue time; cost per supported project | Center usage logs (from launch) |
| O6 | LLM and deep learning projects completed; publications, competitions and grants | Project records; research log |
| O7 | Staff hours saved per automated workflow; records consolidated into a single source | Process timing before and after each pilot |

## 9. Stakeholders (by role)

| Stakeholder | Role in the initiative | Influence | Engagement |
|---|---|---|---|
| College leadership | Sponsor; approves the proposal and budget | High | Proposal presentation; phase checkpoints |
| Academic leadership and program coordinators | Approve academic changes; coordinate across programs | High | Co-design of policy and assessment |
| Westcliff University | Runs Moodle; approves major assessment and course changes; parent academic policy | High | Policy alignment review; integration requests |
| Faculty (Technology and Business) | Deliver teaching and assessment changes; potential AI Champions | High | Survey, training, pilots |
| Students (undergraduate and Master's) | Primary beneficiaries; potential AI Ambassadors | Medium | Survey, literacy pathways, API pool |
| Administrative departments (HR, Admission, Academic, Research, Innovation Kitchen) | Automation pilot owners | Medium | Workflow mapping |
| IT and website or server staff | Host in-house AI services | Medium | Infrastructure planning |
| Initiative lead | Strategy, technical direction, coordination | High | Owner of this plan |
| Student interns and new hires | Build and run Center services | Low to medium | Hiring and handover documentation |
| External partners (industry, universities, alumni, cloud and AI providers) | Credits, expertise, shared resources, mentoring | Medium | Partnership pipeline in `08-partnerships` |

## 10. Constraints

- No fixed budget; Tier 2 is the starting envelope (D-007).
- Moodle changes depend on Westcliff.
- Small technical team, built largely from interns.
- Nepal context: international payment methods, NPR costs, import duties on hardware, power reliability and backup.
