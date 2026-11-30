# CardioPulmo-HMS: System Specification & Requirements

## 1. Executive Summary & Guiding Charter

* **Project Goal:** Design and build an integrated, secure, web-based hospital management and clinical intelligence platform specialized for Cardiology and Pulmonology.
* **Core Pillars:**
  1. Multi-role clinical workflows (Patient, Doctor, Laboratory, Administrator).
  2. Reproducible healthcare data engineering platform (Medallion architecture).
  3. Operational, clinical, and epidemiological analytics.
  4. Two core machine learning workstreams:
     * Tabular Clinical Risk/Diagnosis ML with SHAP explanations.
     * Deep Learning Computer Vision on NIH ChestX-ray14 with PyTorch Grad-CAM localization.
  5. Source-grounded Patient RAG Assistant with verified citations.
  6. Structured, auditable AI-Agent Handoff protocol with cryptographic integrity and injection defense.
* **Effort Allocation:** 60% Software Engineering, 20% AI & Data Science, 20% Applied AI & Security.

---

## 2. The 7 Core Project Objectives

| ID | Domain | Objective Description & Concrete Deliverables |
| :--- | :--- | :--- |
| **OBJ-1** | **Hospital Workflows** | Role-specific web portals for Patients, Doctors (Cardiology & Pulmonology), Lab Technicians, and Administrators covering encounters, appointments, lab orders, thoracic imaging, and referrals. |
| **OBJ-2** | **Data Platform** | Repeatable batch ETL pipelines (Bronze Raw &rarr; Silver Validated &rarr; Gold Curated Star Schema) with automated schema validation, unit standardization, and lineage tracking. |
| **OBJ-3** | **BI & Analytics** | Operational, clinical, AI-evaluation, and WHO population-health dashboards whose KPIs have documented mathematical definitions and traceable table sources. |
| **OBJ-4** | **Tabular ML** | Train, calibrate, evaluate, and serve a leakage-free tabular clinical classification model with local SHAP explanations via a schema-validated FastAPI inference endpoint. |
| **OBJ-5** | **Computer Vision** | Multi-label thoracic pathology screening & localization pipeline using NIH ChestX-ray14 (PyTorch + Grad-CAM visual heatmaps) inside the clinician workspace. |
| **OBJ-6** | **Grounded Patient RAG** | Citation-backed patient education and navigation assistant, empirically benchmarking baseline Vector RAG against Graph-Enhanced Retrieval (GraphRAG). |
| **OBJ-7** | **Secure Agent Handoff** | Authenticated, schema-validated, auditable AI-assisted clinical handoff protocol between Cardiology and Pulmonology workflows with prompt-injection defenses. |

---

## 3. Explicit Clinical Non-Goal Boundary

**CardioPulmo-HMS is an educational, research, and clinical decision-support system.**
* It **does not** replace licensed medical judgment.
* It **does not** perform autonomous medical diagnosis or autonomously change prescription orders.
* All AI predictions, risk scores, and Grad-CAM heatmaps are presented as advisory visual aids requiring explicit clinician review and digital sign-off.
* In the event of system error or missing diagnostic tests, the system explicitly communicates uncertainty rather than hallucinating clinical recommendations.

---

## 4. Phase 1 baseline review — 2026-11-30 (DRAFT)

This addendum is the current planning baseline and requires approval by all six team members. The objectives above remain the project's broad academic objectives; the following clarifications establish implementation order and avoid treating planned work as completed.

### MVP required for an integrated demonstration
1. Authentication and patient/resource-level authorization.
2. Patient, doctor, appointment and encounter workflows.
3. Core clinical history and notes.
4. A bounded laboratory order, result verification, release and amendment lifecycle.
5. A documented Synthea inventory/profile and repeatable initial ingestion/validation pipeline.
6. A doctor-facing clinical summary draft generated from authorized records, with source traceability and clinician review.
7. One experimental tabular prediction task, selected only after label/cohort feasibility is demonstrated.
8. A controlled Cardiology–Pulmonology referral/handoff with schema, authorization, integrity and audit checks.
9. Automated tests for the main workflow and authorization boundaries.

### Target extensions, after the MVP is working
- Chest X-ray classification and image viewer.
- RAG over an approved clinical knowledge corpus with citations.
- SHAP/Grad-CAM explanations where appropriate to the evaluated models.
- Analytical star schema and dashboards.
- Result-ready and appointment notifications, including a WhatsApp test integration subject to consent, provider policy and legal review.

### Deferred from the initial integrated release
- GraphRAG as a production dependency (it may be benchmarked against conventional RAG).
- Fully autonomous multi-agent behavior.
- Training all 14 chest X-ray labels before a smaller baseline is validated.
- Multiple separate clinical prediction models.
- Real hospital deployment, live patient records, autonomous diagnosis or prescription, or claims of clinical validity based only on synthetic data.

### Data availability clarification
The team has supplied screenshots showing 12 compressed Synthea output archives and, inside a shown archive, CCDA, CSV and FHIR directories. The shown CSV folder contains patients, encounters, conditions, observations, medications, allergies, careplans, procedures and immunizations. This evidence does not establish that all archives have been extracted, profiled, deduplicated, integrated or loaded into the HMS. Medical imaging data is planned for separate collection and must not be marked acquired until verified.

### Risk-model target clarification
The 30-day decompensated-heart-failure risk task described in the ML specification is provisional. It must not be treated as finalized until the team verifies the target outcome labels, cohort eligibility, index date, prediction horizon, follow-up/censoring rules and feature availability at prediction time. Do not assume that Synthea records support this target merely because they contain encounters and conditions.

### Clinical summarization boundary
Use authorized structured queries for patient demographics, diagnoses, medications, observations and encounter history. Use document retrieval for unstructured notes and RAG over approved external medical knowledge. A language model may draft a summary, but it must preserve dates, units, provenance and uncertainty, must not invent missing facts, and must not silently write into the authoritative clinical record.

### Notification boundary
A result-ready event must be triggered only by an explicitly authorized report-release transition. The first WhatsApp design should send a generic notification that directs the patient to authenticate to the portal; it should not include diagnoses, report attachments, images or sensitive clinical results in the message body. Consent, recipient verification, provider policy and applicable legal review remain prerequisites.

### Clinical and research boundary
CardioPulmo-HMS is an academic educational/research prototype. Synthetic-data model performance is engineering evidence, not external clinical validation. All predictive outputs, image outputs and generated summaries require qualified clinician review and clear limitations.
