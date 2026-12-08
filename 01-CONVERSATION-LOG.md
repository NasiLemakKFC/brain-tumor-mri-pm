# Conversation Log — Brain Tumor MRI Early Detection (Jira PM)

> **Log Policy:** This log records only high-signal prompts, finalized decisions, rationale, and concrete deliverables. Casual chatter and intermediate tool noise are omitted.
> **Related Links:** [[00-PROJECT-CHARTER]] | [[PROJECTS]] | [[Jira Software]] | [[Project Risk Management]]
> **GitHub Repo:** [ridzuanazam/brain-tumor-mri-pm](https://github.com/ridzuanazam/brain-tumor-mri-pm)

---

## Session 1 (2026-12-08) — Project Definition & Scope Discovery (`/grill-me`)

- **User Prompt Summary:**
  Initiate a new project on *Early Detection on Brain Tumor MRI Images Model* managed in [[Jira Software]], backed by the Kaggle 4-class Brain Tumor MRI Dataset (`7,200` scans), while maintaining a clean, meaningful conversation log in `.md` format. Used `/grill-me` to lock down project title, problem statement, objectives, target users, and system features (minimum 5).

- **Key Decisions:**

| Topic | Final Decision | Why / Impact |
| :--- | :--- | :--- |
| **Delivery Scope** | Pure Project Management Case Study in [[Jira Software]] | Focuses 100% on Charter, WBS, Jira Epics/Stories/Sprints, and Risk Register without ML model coding. |
| **Project Title** | *Early Detection of Brain Tumors from MRI Images Using Deep Learning* | Formal academic title framed strictly as AI-assisted clinical decision support (not autonomous diagnosis). |
| **Problem Statement** | Healthcare Accessibility & Referral Bottleneck | Anchors the project on rural/district clinics lacking on-site neuroradiologists, delaying early tumor triage and specialist referrals. |
| **Target Users** | Clinician-Focused Pair (Primary: GPs & District Clinic Doctors; Secondary: Specialist Radiologists & Oncologists) | Keeps user stories tight around the primary-care screening to specialist-referral handoff. |
| **Project Objectives** | Dual SMART Objectives (4 Product/Clinical AI + 2 Jira PM) | Balances clinical safety (≥95% tumor recall, ≥92% 4-class accuracy/macro-F1, <5s latency, Grad-CAM + PDF referral) with Agile Jira delivery KPIs. |
| **System Features** | 6-Feature Complete Referral Suite | Covers 2D MRI Upload/QC, 4-Class Classification + Confidence, [[Grad-CAM]] Heatmap, Triage & PDF Referral, Case/Referral Tracker, and Specialist Confirmation/Audit Loop — mapping 1-to-1 to `EPIC-1`..`EPIC-6`. |
| **Workspace & Jira Sequencing** | Create `projects/brain-tumor-mri-pm/` + Check Jira Connection | Establishes local documentation and verifies Jira MCP access before designing and pushing the Jira backlog. |

- **Outputs Created:**
  - [[00-PROJECT-CHARTER]] — Full project charter, dataset breakdown, SMART objectives, target users, workflow diagram, and 6-feature Jira Epic map.
  - [[PROJECTS]] — Registered Project #4 in workspace memory.
  - **Jira Connection Check:** Connected as **Azam Ridzuan** (`azamridzuan47@gmail.com`) on `azamridzuan47.atlassian.net`. Accessible active projects: `ATXD` (*AIPM-TREX-DINOBOT*), `KAN` (*cbot-team1*), `SAM1` (*(Example) Fitness and Health Goals*). Ready to create/configure the new Brain Tumor MRI Jira project in the next step.


---

## Session 2 (2026-12-08) — 5-Student Team Roles & Scope Allocation

- **User Prompt Summary:**
  Define clear roles and scopes for the **5 students** involved in the project.

- **Key Decision:**
  Structured a balanced 5-role Agile team mapped 1-to-1 across PM governance and `EPIC-1`–`EPIC-6` with explicit out-of-scope boundaries and a RACI matrix:
  1. **Azam — Project Manager / Scrum Master (`PM / SM`)** — Jira setup, WBS, Sprint Roadmap, Risk Register, DoD (`Accountable` across all Epics).
  2. **Nafiz — Data Engineer & Preprocessing Lead (`Data Lead`)** — Kaggle dataset audit, 2D MRI QC/upload rules, preprocessing (`EPIC-1`).
  3. **Amirul — Deep Learning & Explainable AI Lead (`ML / XAI Lead`)** — 4-class model spec, confidence calibration, [[Grad-CAM]] overlay, `< 5s` latency budget (`EPIC-2`, `EPIC-3`).
  4. **Arib — Clinical Application & Referral Workflow Lead (`UI / Workflow Lead`)** — GP/Specialist UX, urgency triage, PDF referral packet, case/referral tracker (`EPIC-4`, `EPIC-5`).
  5. **Pravin — QA, Evaluation & Clinical Governance Lead (`QA / Audit Lead`)** — Acceptance criteria, test plans, clinical recall gates, specialist confirmation/override audit loop (`EPIC-6` + QA sign-off).

- **Outputs Created / Updated:**
  - [[02-TEAM-ROLES-AND-SCOPES]] — Full 5-student roster, detailed scopes, Jira deliverables, boundaries, RACI matrix, and handoff cadence.
  - Cross-linked in [[00-PROJECT-CHARTER]] and [[PROJECTS]].
