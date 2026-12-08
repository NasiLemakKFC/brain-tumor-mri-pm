# Member 2 → Member 3 Handoff: Jira Setup & Product Backlog

- **Project:** Early Detection of Brain Tumors from MRI Images Using Deep Learning
- **From:** Member 2 — Jira Admin & Backlog Owner (Amirul)
- **To:** Member 3 — Scrum Master & Sprint Planner (Req 5: Sprint 1 Planning & Estimation)
- **Date:** 2026-12-08
- **Jira Site:** https://mramirulz10.atlassian.net
- **Jira Project:** `Brain Tumor MRI Early Detection` (Key: **`BTM`**)
- **Direct Backlog Link:** https://mramirulz10.atlassian.net/jira/software/projects/BTM/boards

---

## 1. What Member 2 Has Completed (Req 3 & Req 4)

1. **Atlassian Workspace & Confluence Setup:**
   - Created the shared Atlassian Cloud site (`mramirulz10.atlassian.net`) with **Jira** and **Confluence** enabled.
   - Invited all 4 teammates to the site and added everyone to the `BTM` project space.
2. **Jira Scrum Project Configuration (`BTM`):**
   - Configured the **Scrum** project template with a meaningful name (*Brain Tumor MRI Early Detection*) and key (**`BTM`**).
   - Enabled the **`Story`** work type alongside `Epic`, `Task`, and `Subtask`.
   - Configured the 4 workflow columns (`To Do`, `In Progress`, `In Review`, `Done`).
   - Deleted all default Jira dummy tasks (`BTM-1`–`BTM-4`) and dummy sprints (`SCRUM Sprint 0` & `SCRUM Sprint 1`).
3. **Multi-Sprint Product Backlog Created (6 Epics + 18 User Stories — 3 per Epic):**
   - Created all **6 Epics** (`BTM-5`–`BTM-10`) mapped 1-to-1 to the 6 core features in `00-PROJECT-CHARTER.md`.
   - Created **18 User Stories** (**3 User Stories per Epic**) so every Epic genuinely spans **multiple sprints** (Sprint 1 → Sprint 2 → Sprint 3) rather than finishing in a single sprint cycle.
   - Every story is written in *"As a [role], I want [action] so that [benefit]"* format with **3 testable Given/When/Then Acceptance Criteria**, linked to its parent Epic, and set to **`To Do`** in the Backlog.

---

## 2. Full Jira Backlog Reference (`BTM` — 6 Epics × 3 Stories)

### `EPIC-1` (`BTM-5`): MRI Upload, Quality Check & Preprocessing *(Data Lead: Nafiz)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-11`** | **US-1:** 2D MRI Scan Upload & Format Validation | GP |
| **`BTM-12`** | **US-2:** Automated MRI Preprocessing & PII De-Identification | GP |
| **`BTM-20`** | **US-9:** Batch MRI Scan Upload & Pre-Screening Queue for Busy Clinics | GP |

### `EPIC-2` (`BTM-6`): 4-Class Deep Learning Classification & Confidence Scoring *(ML / XAI Lead: Amirul)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-13`** | **US-3:** 4-Class Brain Tumor Pre-Screening & Confidence Score | GP |
| **`BTM-14`** | **US-4:** Low-Confidence Uncertainty Alert for Ambiguous Scans | GP |
| **`BTM-21`** | **US-10:** Per-Class Probability Breakdown & Clinical Sensitivity Summary | GP |

### `EPIC-3` (`BTM-7`): Explainable AI (Grad-CAM) Heatmap Overlay *(ML / XAI Lead: Amirul)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-15`** | **US-5:** Grad-CAM Visual Attention Heatmap Overlay | GP & Specialist |
| **`BTM-22`** | **US-11:** Interactive Heatmap Opacity, Zoom & Pan Inspection Tools | GP & Specialist |
| **`BTM-23`** | **US-12:** Downloadable Annotated Heatmap Snapshot for Referral Attachments | GP |

### `EPIC-4` (`BTM-8`): Automated Triage Priority & Referral Report Generator (PDF) *(UI / Workflow Lead: Arib)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-16`** | **US-6:** Automated Triage Tagging & PDF Referral Packet Export | GP |
| **`BTM-24`** | **US-13:** GP Clinical Notes & Patient Symptom Context Form | GP |
| **`BTM-25`** | **US-14:** Configurable Triage Priority Badges & Urgent Escalation Guidance | GP |

### `EPIC-5` (`BTM-9`): Patient Case History & Referral Status Tracker *(UI / Workflow Lead: Arib)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-17`** | **US-7:** Patient Case History & End-to-End Referral Lifecycle Tracking | GP & Specialist |
| **`BTM-26`** | **US-15:** Search & Filter Patient Screening History by Urgency, Class & Date | GP & Specialist |
| **`BTM-27`** | **US-16:** Overdue Urgent Referral Reminder & Escalation Alert | GP & Specialist |

### `EPIC-6` (`BTM-10`): Specialist Confirmation & Audit Feedback Loop *(QA / Audit Lead: Pravin)*
| Jira Key | User Story | Target User |
| :--- | :--- | :--- |
| **`BTM-18`** | **US-8:** Specialist Finding Confirmation, Override & Audit Log | Specialist |
| **`BTM-29`** | **US-17:** Specialist False-Negative & Discordance Review Queue | QA / Audit Lead |
| **`BTM-30`** | **US-18:** Periodic Clinical Accuracy & Recall Audit Report Export | QA / Audit Lead |

*(Note: Any extra stories added directly by teammates—such as `BTM-19`—are also visible in the Backlog and can be included in your Sprint planning.)*

---

## 3. What You Need to Do Next (Member 3 — Req 5)

In the **`BTM` Backlog**:
1. Click **Create sprint** and name it **`Sprint 1`**.
2. Drag **5–6 foundational User Stories** (more than 4!) from the Backlog into **Sprint 1**, leaving the remaining 12–13 stories in the Backlog for Sprint 2 & Sprint 3 (so each Epic completes across multiple sprint cycles).
3. Write a clear **Sprint 1 Goal** (click `...` → **Edit sprint**).
4. Assign **Story Points** to each story in Sprint 1 (Fibonacci scale: `2, 3, 5, 8`).
5. Prepare a short **selection rationale** explaining why those stories belong in Sprint 1 (for the report + your video segment).
6. **Important:** Keep **Sprint 1 NOT started** unless our lecturer instructs otherwise.

### Suggested Multi-Sprint Roadmap (for your Sprint 1 Rationale)
- **Sprint 1 (Core Pre-Screening MVP — 5–6 stories):**
  - `BTM-11` (US-1: Upload & Validation) + `BTM-12` (US-2: Preprocessing & PII Scrubbing)
  - `BTM-13` (US-3: 4-Class Classification) + `BTM-14` (US-4: Low-Confidence Alert)
  - `BTM-15` (US-5: Grad-CAM Heatmap Overlay)
  - *(Optional 6th: `BTM-16` US-6 Triage & PDF Export)*
- **Sprint 2 (Referral Workflow & Advanced UX — Backlog):** `BTM-20`, `BTM-21`, `BTM-22`, `BTM-24`, `BTM-25`, `BTM-17`
- **Sprint 3 (Escalation, Audit Loop & Reporting — Backlog):** `BTM-23`, `BTM-26`, `BTM-27`, `BTM-18`, `BTM-29`, `BTM-30`

---

## 4. Quick Note for Member 4 & Member 5
- **Member 4 (Req 6):** Break at least 2 Sprint 1 stories into **Subtasks**, reassign stories/subtasks across all 5 teammates (`Azam`, `Nafiz`, `Amirul`, `Arib`, `Pravin`), set realistic priorities, and update workflow statuses (`To Do`, `In Progress`, `In Review`, `Done`).
- **Member 5 (Req 7):** Build the Confluence documentation page on `mramirulz10.atlassian.net` and link back to `https://mramirulz10.atlassian.net/jira/software/projects/BTM/boards`.
