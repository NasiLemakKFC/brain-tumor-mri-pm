# AI Prompt & Response Log: Member 2 (Jira Setup and Backlog)

- **Project:** Early Detection of Brain Tumors from MRI Images Using Deep Learning
- **Member:** Amirul (Member 2, Jira Admin & Backlog Owner, Req 3 & Req 4)
- **AI Tool:** Google Antigravity (connected to Jira Cloud via Atlassian CLI `twg`)
- **Jira Site:** `mramirulz10.atlassian.net` (Project Key: `BTM`)
- **Date:** 2026-12-08

---

## Entry 1: Reviewing the project charter and planning my tasks

**My Prompt:**
> Our AIPM group project is *Early Detection of Brain Tumors from MRI Images Using Deep Learning*, using the Kaggle Brain Tumor MRI dataset (`masoudnickparvar/brain-tumor-mri-dataset`). Check our team's GitHub repo (`ridzuanazam/brain-tumor-mri-pm`) and our task division. I'm Member 2, responsible for Req 3 and Req 4 (Jira setup, adding Confluence, inviting my 4 teammates, and creating the backlog). Can you explain the charter scope and lay out a step-by-step plan for my part?

**AI Response:**
- Read `00-PROJECT-CHARTER.md` and `02-TEAM-ROLES-AND-SCOPES.md` and summarized the 4-class Kaggle dataset context (Glioma, Meningioma, Pituitary Tumor, No Tumor), clinical targets, and the 6 core features mapped to `EPIC-1` through `EPIC-6`.
- Gave a 5-step checklist for Member 2: create the Atlassian site with Jira (Scrum) and Confluence, invite the 4 teammates, connect the CLI and set up the project key and board columns, draft the Epics and User Stories with acceptance criteria, and hand the backlog over to Member 3.

---

## Entry 2: Setting up the Jira project key and cleaning default items (Req 3)

**My Prompt:**
> I've set up our Atlassian site (`mramirulz10.atlassian.net`), turned on Confluence, and invited my 4 teammates. Can you connect to our Jira project, rename the default `SCRUM` key and project name to something meaningful for Req 3, and delete the sample tasks and dummy sprints so Member 3 starts with a clean backlog?

**AI Response:**
- Connected to `mramirulz10.atlassian.net` through the Atlassian CLI (`twg`).
- Renamed the Scrum project to `Brain Tumor MRI Early Detection` with key `BTM` and added the project description.
- Walked through enabling the `Story` work type and setting the 4 board columns (`To Do`, `In Progress`, `In Review`, `Done`).
- Deleted the 4 default sample tasks (`BTM-1` to `BTM-4`) and both default dummy sprints (`SCRUM Sprint 0` and `SCRUM Sprint 1`).

---

## Entry 3: Drafting Epics and initial User Stories (Req 4)

**My Prompt:**
> Looking at `00-PROJECT-CHARTER.md` and `02-TEAM-ROLES-AND-SCOPES.md`, what Epics and User Stories should we put in our `BTM` backlog? Suggest 6 Epics (`EPIC-1` to `EPIC-6`) and draft at least 6 user stories in the "As a / I want / So that" format with clear Given/When/Then acceptance criteria. Keep our 2D MRI scope, the under-5-second latency target, Grad-CAM heatmaps, and the AI decision-support disclaimer in mind so I can review them before we add them to Jira.

**AI Response:**
- Suggested 6 Epics (`BTM-5` to `BTM-10`) matching the 6 features in the charter, plus 8 initial User Stories (`BTM-11` to `BTM-18`), each with 3 Given/When/Then acceptance criteria:
  - `BTM-5` (`EPIC-1` Upload & Preprocessing): `BTM-11` Upload & Format Validation, `BTM-12` Preprocessing & PII De-Identification.
  - `BTM-6` (`EPIC-2` 4-Class Classification): `BTM-13` 4-Class Pre-Screening & Confidence Score, `BTM-14` Low-Confidence Uncertainty Alert.
  - `BTM-7` (`EPIC-3` Grad-CAM Overlay): `BTM-15` Grad-CAM Heatmap Overlay.
  - `BTM-8` (`EPIC-4` Triage & PDF Referral): `BTM-16` Triage Tagging & PDF Referral Export.
  - `BTM-9` (`EPIC-5` Case History & Tracker): `BTM-17` Case History & Referral Lifecycle Tracking.
  - `BTM-10` (`EPIC-6` Specialist Confirmation & Audit): `BTM-18` Specialist Confirmation, Override & Audit Log.
- Once I reviewed and approved the drafts, all 6 Epics and 8 Stories were added to `BTM` and linked to their parent Epics.

---

## Entry 4: Adding more stories so each Epic spans multiple sprints

**My Prompt:**
> After checking the backlog with my team, we realized 4 of our Epics only have 1 story each. An Epic shouldn't finish in a single sprint, and each sprint cycle needs more than 4 stories. Can you suggest more realistic user stories with acceptance criteria so every Epic (`EPIC-1` to `EPIC-6`) has 3 stories?

**AI Response:**
- Suggested 10 more User Stories (`US-9` to `US-18`) covering batch uploads, per-class probability breakdowns, interactive Grad-CAM zoom and pan, annotated heatmap PNG exports, GP symptom notes, triage badges, history search filters, overdue urgent referral alerts, false-negative audit queues, and periodic clinical recall reports.
- After I reviewed them, all 10 stories (`BTM-20` to `BTM-27`, `BTM-29`, `BTM-30`) were added to `BTM` under their matching Epics and moved to `To Do`, giving every Epic 3 stories (18 Member-2 stories total).

---

## Entry 5: Auditing the live Jira backlog with AI

**My Prompt:**
> Using my connected Jira CLI profile `mramirulz10` on project `BTM`, pull all live work items and group them by Epic, showing the User Stories, Subtasks, and their current statuses so I can check our backlog health.

**AI Response:**
- Queried live issues from `mramirulz10.atlassian.net` (`project = BTM`) using `twg`.
- Returned a clean breakdown across all 6 Epics (`BTM-5` to `BTM-10`), listing every User Story in `To Do`, its parent Epic link, and the QA subtasks added by teammates (`BTM-28`, `BTM-31`, `BTM-32`).

---

## Entry 6: Adding a story directly to Jira through AI

**My Prompt:**
> Using my connected Jira CLI profile `mramirulz10` on project `BTM`, create 1 new User Story under Epic `BTM-5` (`EPIC-1`):
> - Title: US-19: MRI Upload Progress Indicator & Retry Handling
> - Role: General Practitioner (GP) at a district clinic
> - Format: "As a / I want / So that" description plus 3 testable Given/When/Then acceptance criteria
> - Move it to `To Do` so it shows up in the Backlog right away.

**AI Response:**
- Drafted `US-19: MRI Upload Progress Indicator & Retry Handling` from the GP perspective with 3 Given/When/Then acceptance criteria covering upload progress feedback, network retry, and failure handling.
- Created the story directly in `BTM` under parent Epic `BTM-5` and moved it to `To Do`.

---

## Entry 7: Writing the handoff notes for Member 3

**My Prompt:**
> Now that the workspace, 6 Epics, and stories are ready in `BTM`, write a short Markdown handoff file for Member 3 listing all Epics, User Stories, Jira keys, and a suggested split across sprints so they can start Req 5 (Sprint 1 planning and estimation).

**AI Response:**
- Created `03-MEMBER2-TO-MEMBER3-HANDOFF.md` with the full `BTM` Epic-and-Story table, a suggested 3-sprint breakdown (5 to 6 foundational stories for Sprint 1, with the rest left in the backlog for Sprints 2 and 3), and quick notes for Members 4 and 5.
