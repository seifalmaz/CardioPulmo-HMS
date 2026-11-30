# CardioPulmo-HMS: Machine Learning & Computer Vision Specifications

## 1. Workstream 1: Computer Vision on NIH ChestX-ray14

### Objective
Provide thoracic radiograph screening assistance within the Pulmonology and Cardiology Clinician Workspace, detecting and localizing 14 thoracic pathologies.

### The 14 Target Pathologies
1. **Effusion** (Cardio-pulmonary link)
2. **Cardiomegaly** (Cardiology link)
3. **Pneumonia**
4. **Edema**
5. **Atelectasis**
6. **Pneumothorax**
7. **Infiltration**
8. **Consolidation**
9. **Emphysema**
10. **Fibrosis**
11. **Mass**
12. **Nodule**
13. **Pleural Thickening**
14. **Hernia**

### Split Governance & Leakage Prevention
* Partition images strictly by **Patient ID** (70% Train, 15% Validation, 15% Holdout Test) using `GroupShuffleSplit`.
* Scans of the same patient across longitudinal follow-ups must never appear across both training and test splits.

### Architecture & Loss
* **Backbone:** DenseNet-121 (CheXNet weights) or EfficientNet-B2 with a 14-output sigmoid classification head.
* **Loss Function:** Positive-class weighted binary cross-entropy (`BCEWithLogitsLoss`) or Asymmetric Focal Loss to handle extreme class imbalance.
* **Explainability:** Grad-CAM spatial gradients computed from the final convolutional block (`denseblock4`), rendered as side-by-side heatmaps with PACS windowing controls.

---

## 2. Workstream 2: Primary Tabular Machine Learning

### Objective
Calibrated 30-day clinical decompensation risk prediction for acute heart failure patients with local feature explainability.

### Model Pipeline
* **Preprocessing:** `ColumnTransformer` with median imputation for continuous biomarkers (NT-proBNP, Creatinine, SpO2) and one-hot encoding for categorical factors, strictly fit inside a `Pipeline` on the training split only.
* **Classifiers:** Regularized Logistic Regression baseline vs. Random Forest vs. XGBoost / LightGBM.
* **Calibration:** Platt Scaling (Sigmoid) or Isotonic Regression evaluated using Brier score and reliability diagrams.
* **Explainability:** TreeSHAP feature attributions rendered as horizontal waterfall charts directly in the Clinician Workspace.

---

## 3. Phase 1 feasibility gates — 2026-11-30

### Tabular risk prediction is provisional until target feasibility is proven
The proposed 30-day acute heart-failure decompensation target is a hypothesis for investigation, not an approved model specification. Before training, document:
1. The precise event definition and source field(s) used to label it.
2. The eligible cohort and exclusions.
3. The index date and prediction horizon.
4. How follow-up, incomplete observation and censoring are handled.
5. Which features are available strictly before the index date.
6. The number and prevalence of positive outcomes.
7. Patient-level separation between training, validation and final holdout sets.

Do not use a diagnosis present at the index date as a proxy for a future decompensation event unless that is the explicitly defined outcome and the task is reframed accordingly. Do not assume Synthea contains NT-proBNP, PaO2/PaCO2 or other proposed biomarkers until schema profiling confirms them. Choose a different defensible task or dataset if the required labels/features are unavailable.

### Evaluation gate
Compare a simple baseline (for example, regularized logistic regression) with one or more tree-based models. Report discrimination and calibration; consider AUROC, PR-AUC, sensitivity, specificity, precision, Brier score and calibration plots as appropriate to class prevalence and use case. Prevent patient-level leakage. Synthetic-only results must be described as internal prototype evaluation, not clinical validation.

### Imaging scope gate
The 14-label NIH ChestX-ray14 objective remains the long-term target described above. For the first integrated prototype, validate ingestion, patient-level splitting, label parsing and a smaller 1–3 label baseline before committing to the full multi-label experiment. Expand only if label quality, compute resources, evaluation and schedule permit. Dataset acquisition and licensing must be confirmed before marking this workstream started.

### Clinical summary is a separate AI task
Do not use the risk classifier to write the patient summary. Retrieve structured clinical facts through authorized queries and let an LLM draft a structured summary with source identifiers, dates, units and uncertainty. Evaluate factuality, clinically important omissions, hallucinations, relevance and source traceability with human review.
