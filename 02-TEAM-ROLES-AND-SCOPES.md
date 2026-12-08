# Team Roles, Scopes & RACI Matrix (5-Student Agile Team)

- **Project:** [[00-PROJECT-CHARTER|Early Detection of Brain Tumors from MRI Images Using Deep Learning]]
- **Team Size:** 5 Students
- **Delivery Mode:** Pure Agile Project Management Case Study in [[Jira Software]]
- **Date:** 2026-12-08
- **Related Links:** [[00-PROJECT-CHARTER]] | [[01-CONVERSATION-LOG]] | [[PROJECTS]] | [[Jira Software]] | [[Deep Learning]] | [[Grad-CAM]] | [[Project Risk Management]]

---

## 1. Team Roster Overview

| Member | Role Title | Core Stream | Primary Jira Epic Ownership | Suggested Jira Component |
| :--- | :--- | :--- | :--- | :--- |
| **Azam** | **Project Manager / Scrum Master (`PM / SM`)** | Agile Delivery, WBS & Risk Governance | Accountable (`A`) across `EPIC-1`–`EPIC-6`; owns PM Governance & Sprints | `PM-Governance` |
| **Nafiz** | **Data Engineer & Preprocessing Lead (`Data Lead`)** | Kaggle Dataset Audit & 2D MRI QC Pipeline | **Lead (`R`) on `EPIC-1`** (*MRI Upload, Quality Check & Preprocessing*) | `Data-Preprocessing` |
| **Amirul** | **Deep Learning & Explainable AI Lead (`ML / XAI Lead`)** | 4-Class Model, Uncertainty & [[Grad-CAM]] Specs | **Lead (`R`) on `EPIC-2`** (*4-Class Classification & Confidence*) & **`EPIC-3`** (*Grad-CAM Overlay*) | `ML-XAI-Engine` |
| **Arib** | **Clinical Application & Referral Workflow Lead (`UI / Workflow Lead`)** | GP/Specialist UX, PDF Referral & Case Tracker | **Lead (`R`) on `EPIC-4`** (*Triage & PDF Referral*) & **`EPIC-5`** (*Case History & Tracker*) | `Clinical-UI-Workflow` |
| **Pravin** | **QA, Evaluation & Clinical Governance Lead (`QA / Audit Lead`)** | Test Plans, Clinical Metrics & Audit Feedback | **Lead (`R`) on `EPIC-6`** (*Specialist Confirmation & Audit Loop*) + QA Sign-Off (`EPIC-1`–`EPIC-5`) | `QA-Clinical-Audit` |

---

## 2. Detailed Role & Scope Definitions

### Azam — Project Manager / Scrum Master (`PM / SM`)
- **Mission / Focus:** Ensure disciplined Agile execution in [[Jira Software]], transparent scope/schedule control, and proactive [[Project Risk Management]] across the entire project lifecycle.
- **Key Responsibilities & Scope:**
  - Administer the Jira Scrum project (workflows, board columns, components, labels, sprint cadence, velocity, and burndown tracking).
  - Own the Project Charter, Work Breakdown Structure (WBS), Sprint Roadmap, and cross-stream dependency resolution.
  - Maintain the Clinical & AI Risk Register (false-negative liability, 2D Kaggle dataset constraints, clinician adoption, and patient data privacy).
  - Facilitate Sprint Planning, Stand-up check-ins, Sprint Reviews, and Retrospectives; enforce the team's Definition of Done (DoD).
- **Jira Software Deliverables:** Project Roadmap, Sprint Goals, Risk & Issue Mitigation tickets, Sprint Reports, and Backlog prioritization.
- **Out-of-Scope / Boundary:** Does not author technical data preprocessing rules, model hyperparameters, or UI wireframes; delegates feature-level technical specs to Epic leads.

---

### Nafiz — Data Engineer & Preprocessing Lead (`Data Lead`)
- **Mission / Focus:** Guarantee data integrity, ethical anonymization standards, and clean 2D MRI input readiness aligned with the Kaggle Brain Tumor MRI Dataset (`7,200` scans).
- **Key Responsibilities & Scope:**
  - Audit and document the 4-class dataset structure (*Glioma*, *Meningioma*, *Pituitary Tumor*, *No Tumor* — `1,400` train / `400` test per class) for duplicates, resolution variance, and grayscale/orientation consistency.
  - Specify upload validation rules (accepted image formats, minimum resolution, corruption detection, and non-MRI rejection criteria).
  - Define preprocessing and normalization standards (resizing, intensity scaling, train/val/test leakage prevention, and augmentation policy specs).
  - Establish de-identification / PII scrubbing guidelines for clinic-uploaded MRI scans before pre-screening.
- **Jira Software Deliverables:** **`EPIC-1`** (*MRI Upload, Quality Check & Preprocessing*) user stories, data validation acceptance criteria, and dataset audit documentation tasks.
- **Out-of-Scope / Boundary:** Does not specify [[Deep Learning]] model architectures, [[Grad-CAM]] visualization layers, or downstream PDF referral formatting.

---

### Amirul — Deep Learning & Explainable AI Lead (`ML / XAI Lead`)
- **Mission / Focus:** Define the 4-class classification, confidence calibration, and [[Grad-CAM]] explainability specifications needed to hit clinical safety and latency targets.
- **Key Responsibilities & Scope:**
  - Specify candidate [[Deep Learning]] architectures (e.g., CNN / [[Vision Transformer]] transfer learning backbones) suitable for 2D brain MRI classification.
  - Design training, loss-weighting, and validation protocols targeting **≥ 95% tumor recall (sensitivity)** and **≥ 92% overall 4-class accuracy / macro-F1**.
  - Define confidence calibration logic and low-confidence uncertainty thresholds that trigger manual-review alerts instead of overconfident predictions.
  - Specify the [[Grad-CAM]] spatial heatmap generation pipeline and enforce the **< 5 seconds per scan** combined inference + explainability latency budget.
- **Jira Software Deliverables:** **`EPIC-2`** (*4-Class Deep Learning Classification & Confidence Scoring*) and **`EPIC-3`** (*Explainable AI (Grad-CAM) Heatmap Overlay*) user stories, model specification subtasks, and latency/threshold definitions.
- **Out-of-Scope / Boundary:** Does not own raw dataset curation/upload validation (`EPIC-1`), PDF report layout/referral state UI (`EPIC-4`/`EPIC-5`), or independent QA sign-off (`EPIC-6`).

---

### Arib — Clinical Application & Referral Workflow Lead (`UI / Workflow Lead`)
- **Mission / Focus:** Design a fast, intuitive pre-screening and referral handoff experience tailored to **Primary Users (GPs & District Clinic Doctors)** and **Secondary Users (Specialist Radiologists & Oncologists)**.
- **Key Responsibilities & Scope:**
  - Design the clinician dashboard UX, including side-by-side raw MRI vs. [[Grad-CAM]] heatmap overlays, class probability displays, and uncertainty banners.
  - Define automated triage priority rules (*Urgent Referral*, *Review Needed*, *Routine*) mapped from predicted class and confidence thresholds.
  - Specify the standardized **PDF Referral Report** template (scan preview, heatmap, probability breakdown, clinic notes, and mandatory *AI Decision-Support Only* disclaimer).
  - Design the Patient Case History & Referral Status state machine (*Pre-Screened → Referred → Specialist Reviewed*) and priority intake queue for specialists.
- **Jira Software Deliverables:** **`EPIC-4`** (*Automated Triage Priority & Referral Report Generator (PDF)*) and **`EPIC-5`** (*Patient Case History & Referral Status Tracker*) user stories, wireframe/screen specs, and PDF field checklists.
- **Out-of-Scope / Boundary:** Does not modify ML confidence math or [[Grad-CAM]] generation algorithms, nor approve clinical QA evaluation gates.

---

### Pravin — QA, Evaluation & Clinical Governance Lead (`QA / Audit Lead`)
- **Mission / Focus:** Enforce clinical safety gates, objective acceptance criteria, end-to-end verification rigor, and closed-loop specialist audit governance.
- **Key Responsibilities & Scope:**
  - Standardize testable **Acceptance Criteria** across all User Stories in `EPIC-1`–`EPIC-6` prior to sprint commitment.
  - Author functional, edge-case, and non-functional test plans (corrupted uploads, blurry/ambiguous MRI scans, `< 5s` latency verification, PDF disclaimer presence).
  - Define clinical evaluation benchmarks (per-class recall/sensitivity, specificity, confusion matrix review, and zero-tolerance false-negative audit triggers).
  - Specify the **Specialist Confirmation & Audit Feedback Loop** (`EPIC-6`), enabling Radiologists/Oncologists to confirm or override AI predictions with clinical rationale, plus manage the Jira defect/bug triage workflow.
- **Jira Software Deliverables:** **`EPIC-6`** (*Specialist Confirmation & Audit Feedback Loop*) user stories, QA Test Suites, Clinical Evaluation Gate checklists, and Defect Triage rules.
- **Out-of-Scope / Boundary:** Does not author primary feature specifications for `EPIC-1`–`EPIC-5` or manage sprint scheduling/velocity administration (`PM / SM`).

---

## 3. RACI Responsibility Matrix

*(**R** = Responsible/Executes, **A** = Accountable/Final Owner, **C** = Consulted, **I** = Informed)*

| Workstream / Jira Epic | Azam<br>PM / SM | Nafiz<br>Data Lead | Amirul<br>ML / XAI Lead | Arib<br>UI / Workflow Lead | Pravin<br>QA / Audit Lead |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Jira Setup, WBS, Sprint Plan & Risk Register** | **R / A** | C | C | C | C |
| **`EPIC-1`: MRI Upload, Quality Check & Preprocessing** | A | **R** | C | I | C |
| **`EPIC-2`: 4-Class Classification & Confidence Scoring** | A | C | **R** | I | C |
| **`EPIC-3`: Explainable AI (Grad-CAM) Heatmap Overlay** | A | I | **R** | C | C |
| **`EPIC-4`: Triage Priority & Referral Report (PDF)** | A | I | C | **R** | C |
| **`EPIC-5`: Patient Case History & Referral Tracker** | A | C | I | **R** | C |
| **`EPIC-6`: Specialist Confirmation & Audit Feedback Loop** | A | I | C | C | **R** |
| **QA Test Plans, Acceptance Criteria & Sprint Sign-Off** | A | C | C | C | **R** |

---

## 4. Agile Collaboration & Jira Handoff Cadence

1. **Backlog Refinement:** Each Epic Lead (`Nafiz`, `Amirul`, `Arib`, `Pravin`) drafts User Stories and story-point estimates for their assigned Epics; **Pravin (QA Lead)** validates testability and Acceptance Criteria before any story is marked *Sprint-Ready*.
2. **Sprint Commitment & Tracking:** **Azam (PM / SM)** sequences dependencies across sprints (e.g., `EPIC-1` Data specs → `EPIC-2`/`EPIC-3` ML/XAI specs → `EPIC-4`/`EPIC-5` Clinical UI/Workflow → `EPIC-6` Audit & End-to-End QA) and monitors board flow.
3. **Cross-Stream Syncs:**
   - *Data ↔ ML/XAI (`Nafiz` ↔ `Amirul`):* Align 2D image dimensions, normalization, and split integrity.
   - *ML/XAI ↔ UI/Workflow (`Amirul` ↔ `Arib`):* Align confidence thresholds, triage bands, and [[Grad-CAM]] overlay format.
   - *UI/Workflow ↔ QA/Audit (`Arib` ↔ `Pravin`):* Align specialist override states, mandatory disclaimers, and referral status audit logs.
