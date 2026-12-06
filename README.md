# Governing Generative AI in Public Safety: AI Report Verification Guardrail

**Author:** Michael D. Eckenfels  
**Course:** MSAI 699 – Capstone Project, University of the Cumberlands  
**Topic:** A Policy and Risk Management Framework for Automated Law Enforcement Report Drafting

---

## Project Overview
Law enforcement agencies increasingly evaluate generative AI platforms (such as Axon's Draft One) that convert body-worn camera (BWC) audio transcripts into police incident report drafts via Automatic Speech Recognition (ASR) and Large Language Models (LLMs). Because police reports are sworn legal documents, deploying unconstrained LLMs introduces severe risks of extrinsic hallucinations, audio-only sensor blindness, officer automation bias, dialectal transcription disparities (AAVE), and *Brady v. Maryland* discovery gaps.

This repository contains the complete, reproducible machine learning verification guardrail and interactive Records Management System (RMS) demonstration built across Weeks 3–8 of the MSAI 699 Capstone Project.

## Repository Contents
* `capstone_guardrail_pipeline.ipynb` — Complete, self-contained Jupyter Notebook (pre-executed) containing the 80-instance public safety benchmark dataset (modeled on HaluEval and CORAAL/BWC transcripts), Week 3 Baseline model, Week 4 Feature Engineering & Linear SHAP analysis, and Week 6 Leak-Free 10-Fold Stratified Cross-Validation & Paired A/B Test.
* `rms_guardrail_demo.html` — Standalone, zero-dependency interactive browser application simulating the Records Management System (RMS) verification guardrail, "friction by design" inline alerts, live Linear SHAP feature attribution bars, deterministic policy gates, and the FastAPI `/verify-draft` *Brady* audit JSON log.
* `requirements.txt` — Pinned Python dependencies for bit-for-bit reproducibility.

## Key Empirical Results
| Model Iteration & Evaluation Protocol | Accuracy | Precision | Recall | F1-Score | Confusion Matrix (TN, FP / FN, TP) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Week 3 Baseline (70/30 Split, N = 24) | 79.17% | 73.33% | 91.67% | 81.48% | `[8, 4 / 1, 11]` |
| Week 4 Risk-Calibrated (70/30 Split, N = 24) | 91.67% | 91.67% | 91.67% | 91.67% | `[11, 1 / 1, 11]` |
| Week 6 Variant A: Week 4 Model (10-Fold CV, N = 80) | 88.75% (SD 11.79%) | 93.71% | 87.50% | 88.54% | `[36, 4 / 5, 35]` |
| **Week 6 Variant B: Hardened Model (10-Fold CV, N = 80)** | **98.75% (SD 3.75%)** | **98.00%** | **100.00%** | **98.89%** | **`[39, 1 / 0, 40]`** |

A paired two-tailed *t*-test across identical 10-fold CV F1-scores confirmed that Variant B's improvement over Variant A is statistically significant (*t* = 3.0472, *p* = 0.0139).

## How to Run
1. **Interactive Browser Demo:** Double-click `rms_guardrail_demo.html` to open it in any modern web browser (Chrome, Edge, Safari, Firefox). No server or Python installation required.
2. **Jupyter Notebook:** Open `capstone_guardrail_pipeline.ipynb` in Google Colab or local Jupyter Lab (`pip install -r requirements.txt`) and click **Run All**.
