# Early Detection of Brain Tumors from MRI Images Using Deep Learning

- **Status:** Charter Defined (Scope Locked)
- **Delivery Scope:** Pure Agile Project Management Case Study in [[Jira Software]] (Project Charter, WBS, Jira Backlog/Roadmap, Specifications, and [[Project Risk Management]] — no ML model coding)
- **Date:** 2026-12-08
- **Dataset:** [Brain Tumor MRI Dataset (Kaggle — Masoud Nickparvar)](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)
- **GitHub Repository:** [ridzuanazam/brain-tumor-mri-pm](https://github.com/ridzuanazam/brain-tumor-mri-pm)
- **Related Links:** [[PROJECTS]] | [[01-CONVERSATION-LOG]] | [[02-TEAM-ROLES-AND-SCOPES]] | [[Jira Software]] | [[Deep Learning]] | [[Computer Vision]] | [[Grad-CAM]]

---

## 1. Project Title & Clinical Positioning

**Official Project Title:** *Early Detection of Brain Tumors from MRI Images Using Deep Learning*

> [!IMPORTANT] Clinical Decision Support Boundary
> This system is designed strictly as an **AI-assisted early screening and triage decision-support tool**, not an autonomous diagnostic replacement. All predictions, confidence scores, and visual explanations serve to accelerate preliminary review and specialist referral while preserving clinician-in-the-loop authority.

---

## 2. Dataset Overview

The project is scoped around the public **Brain Tumor MRI Dataset** curated by Masoud Nickparvar on Kaggle, comprising **7,200** 2D human brain MRI images evenly distributed across **4 classes**:

| Class Name | Training Images | Testing Images | Total Images |
| :--- | :---: | :---: | :---: |
| **Glioma** | 1,400 | 400 | **1,800** |
| **Meningioma** | 1,400 | 400 | **1,800** |
| **Pituitary Tumor** | 1,400 | 400 | **1,800** |
| **No Tumor** | 1,400 | 400 | **1,800** |
| **Total** | **5,600** | **1,600** | **7,200** |

**Technical Scope Constraint:** Because the dataset consists of pre-sliced 2D MRI images (without 3D DICOM volumetric metadata or physical voxel spacing), system capabilities are intentionally constrained to **2D image classification, uncertainty scoring, and [[Grad-CAM]] heatmap localization** rather than 3D volumetric tumor measurement ($\text{mm}^3$).

---

## 3. Problem Statement

Under-resourced and rural/district clinics frequently lack on-site neuroradiologists, creating a severe **healthcare accessibility and referral bottleneck**. When patients undergo preliminary brain MRI scans at primary or district facilities, manual interpretation is delayed by specialist shortages and high review queues. Furthermore, early-stage brain tumors—across visually nuanced categories such as **Glioma**, **Meningioma**, and **Pituitary Tumor** versus **No Tumor**—are vulnerable to delayed recognition or misclassification when general clinicians lack fast, interpretable screening support.

Without a standardized, rapid pre-screening and triage workflow:
1. **Urgent tumor cases sit in unprioritized referral queues**, delaying specialist intervention during critical early stages.
2. **General practitioners (GPs) lack visual, explainable decision support** to justify urgent referrals beyond raw grayscale scans.
3. **Referral handoffs lack structured triage context**, forcing downstream specialists to re-evaluate cases from scratch without audit feedback loops.

---

## 4. Project Objectives (SMART)

### 4.1 Product & Clinical AI Objectives
1. **High-Sensitivity Tumor Detection (Minimize False Negatives):** Achieve **≥ 95% tumor recall (sensitivity)** across tumor-positive classes (*Glioma*, *Meningioma*, *Pituitary Tumor*) on the 1,600-image test benchmark to ensure suspected early-stage tumors are rarely missed during clinic pre-screening.
2. **Balanced Multi-Class Screening Accuracy:** Achieve **≥ 92% overall 4-class accuracy and macro-F1 score** across *Glioma*, *Meningioma*, *Pituitary Tumor*, and *No Tumor*, paired with calibrated confidence thresholds to flag ambiguous scans for manual review.
3. **Rapid Point-of-Care Pre-Screening Latency:** Deliver end-to-end 2D MRI preprocessing, 4-class inference, and [[Grad-CAM]] heatmap generation in **< 5 seconds per scan** so district clinicians can triage cases during patient visits.
4. **Explainable & Closed-Loop Referral Handoff:** Produce **100% explainable screening outputs** (original MRI + [[Grad-CAM]] overlay + class probabilities + explicit decision-support disclaimer) exported into a standardized PDF referral packet with end-to-end referral status tracking and specialist confirmation logging.

### 4.2 Jira Agile Project Management Objectives
1. **Complete Backlog & Roadmap Decomposition:** Translate all 6 core system features and non-functional clinical/governance requirements into a structured [[Jira Software]] backlog (**Epics → User Stories → Subtasks**) with clear Definition of Done (DoD), story-point estimates, and sprint milestones.
2. **Disciplined Agile Execution & Risk Governance:** Manage project scope, sprint velocity, dependencies, and clinical/AI [[Project Risk Management]] (e.g., false-negative risk, dataset 2D limitation, clinician adoption, data privacy) transparently using Jira boards, sprint roadmaps, and structured review logs.

---

## 5. Target Users & Clinical Workflow

| Tier | Persona | Primary Responsibilities & Pain Points | Value Delivered by System |
| :--- | :--- | :--- | :--- |
| **Primary Users** | **General Practitioners (GPs) & District Clinic Doctors** | Perform initial patient assessment at under-resourced clinics without on-site neuroradiologists; need rapid triage cues and justification for urgent specialist referrals. | Instant 4-class pre-screening, confidence warnings, visual [[Grad-CAM]] overlay, and one-click urgent referral PDF generation. |
| **Secondary Users** | **Specialist Radiologists & Oncologists** | Receive referrals from district clinics; overwhelmed by unprioritized queues and incomplete referral context. | Triage-prioritized intake queue, structured referral packet with visual attention map, and ability to confirm/override AI findings for clinical audit. |

```mermaid
flowchart LR
    A["GP / District Clinic Doctor"] -->|"1. Upload 2D MRI"| B["AI Pre-Screening Engine"]
    B -->|"2. 4-Class Score + Grad-CAM"| C["Automated Triage & PDF Referral"]
    C -->|"3. Priority Queue Handoff"| D["Specialist Radiologist / Oncologist"]
    D -->|"4. Confirm or Override Finding"| E["Audit & Governance Feedback Log"]
```

---

## 6. Core System Features (Jira Epic Mapping)

The system scope comprises **6 core features** tailored to the 2D Kaggle MRI dataset and the GP-to-Specialist referral workflow. Each feature maps 1-to-1 to a top-level [[Jira Software]] Epic:

| Jira Epic | Feature Name | Primary Actor | Core Capability & Technical Alignment |
| :--- | :--- | :--- | :--- |
| **EPIC-1** | **MRI Upload, Quality Check & Preprocessing** | GP / District Doctor | Validates uploaded 2D MRI image format/resolution/clarity; normalizes and resizes scans consistently for model input while rejecting corrupted or non-MRI inputs. |
| **EPIC-2** | **4-Class Deep Learning Classification & Confidence Scoring** | GP / District Doctor | Runs [[Deep Learning]] inference across *Glioma*, *Meningioma*, *Pituitary Tumor*, and *No Tumor*; outputs class probability distribution and triggers an uncertainty alert when top confidence falls below threshold. |
| **EPIC-3** | **Explainable AI (Grad-CAM) Heatmap Overlay** | GP & Specialist | Generates a [[Grad-CAM]] spatial attention heatmap overlaid on the 2D MRI slice so clinicians can visually verify which anatomical regions drove the prediction. |
| **EPIC-4** | **Automated Triage Priority & Referral Report Generator (PDF)** | GP / District Doctor | Assigns urgency tags (*Urgent Referral*, *Review Needed*, *Routine*) from predicted class + confidence and exports a standardized PDF referral packet containing the scan, heatmap, scores, and decision-support disclaimer. |
| **EPIC-5** | **Patient Case History & Referral Status Tracker** | GP & Specialist | Maintains patient screening records and tracks referral lifecycle state (*Pre-Screened → Referred → Specialist Reviewed*) to prevent dropped referrals. |
| **EPIC-6** | **Specialist Confirmation & Audit Feedback Loop** | Specialist Radiologist / Oncologist | Allows specialists to confirm or override the AI pre-screening label with clinical notes, creating an audit trail for false-negative/false-positive monitoring and model governance. |
