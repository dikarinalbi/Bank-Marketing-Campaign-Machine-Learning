
# Bank Marketing Campaign — Predictive Lead Prioritization & Profit Simulation

**Author:** Andika  
**Project:** Bank Marketing Campaign — lead scoring, campaign optimization, ROI simulation  
**Dataset:** [Kaggle — Bank Marketing Campaigns dataset (volodymyrgavrysh)](https://www.kaggle.com/datasets/volodymyrgavrysh/bank-marketing-campaigns-dataset)  
**Original source / timeframe:** UCI Bank Marketing / `bank-additional-full.csv` — ordered by date from **May 2008 to November 2010**.

---

## TL;DR — Executive Summary
This project builds an operational lead-scoring system for a Portuguese bank’s telemarketing campaigns to sell term deposits. The focus is **business-first**: maximize net profit while aligning to the bank’s objective of acquiring *as much customer deposits (money)* as possible. Because missing a true depositor is costlier than making an extra wrong-call, we prioritize **recall** and use the **F₂-score** as the main model selection metric.

After extensive experiments with baselines and resampling, the production approach uses a **Random Forest** trained with an **aggressive undersampling (RandomUnderSampler)** strategy and hyperparameter tuning. We also performed **threshold tuning** (maximize F₂), **probability-based ranking**, and a **profit simulation** (calls cost €50, success reward €233). The tuned model delivered a **test recall ≈ 0.6444** and **F₂ ≈ 0.5718**; with threshold tuning we achieved **F₂ ≈ 0.5755** while improving precision from ~0.39 → ~0.46 (recall ~0.61). The prioritized calling list and profit curves show how probability ordering turns an otherwise unprofitable random campaign into a profitable one.

---

## Business Problem & Objectives
- **Business context:** The bank calls many customers without strategic prioritization. Each call costs money and takes operational time; successful deposits generate revenue and fuel lending operations.
- **Primary goal:** Maximize *net deposited money* from outbound calls by making the campaign as effective as possible:
  - Identify clients most likely to subscribe.
  - Rank leads by predicted probability (call high-probability first).
  - Optimize campaign size (optimal number of calls) and timing to maximize profit.
- **Business constraint / preference:** Prioritize **recall** over precision. Missing a depositor (false negative) is more harmful than contacting a non-depositor (false positive). This drives evaluation and thresholding choices.

---

## Dataset & Key Notes
- Source: Kaggle mirror of the UCI Bank Marketing dataset. Use `bank-additional-full.csv` (≈41k records).
- Timeframe: May 2008 — Nov 2010.
- Key fields: demographic (age, job, marital, education), campaign features, economic indicators, target `y` (renamed to `deposit`, 0/1).
- Important: `duration` is strongly predictive but is **post-call** (leak) — we used it only for offline analysis and agent training, not for production scoring.

---

## Exploratory Data Analysis (EDA) — What we learned
- **Class imbalance:** ~11% positive (deposit=1). Needs special handling.
- **Top predictive signals (offline):** `poutcome`, `previous`, `month`, `contact`, `duration` (post-call).
- **Segments with strong lift:** Elders (60+), students, retirees in some months; *cellular* contact outperforms landline.
- **Campaign patterns:** 1–2 calls are more effective; more than ~3 contacts shows diminishing returns.
- **Economic effects:** Macro variables affect conversion rates.

---

## Data Cleaning & Feature Engineering
- Standardized column names, normalized education values.
- Handled `unknown` in categorical fields.
- Converted categorical columns to `category` dtype and applied encoding.
- Created business-driven features: `previous_contacted`, `age_group`, `duration_group`, `campaign_group`, macro bins.
- Dropped duplicates, performed minimal outlier checks (IQR) and documented rationale — some extreme values retained as they may represent valid high-value customers.

---

## Modeling Approach & Experiments
1. Baseline models: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting.
2. Imbalance experiments: class_weight, SMOTE, SMOTETomek, RandomUnderSampler.
3. Final selection: Random Forest + RandomUnderSampler.
4. Hyperparameter tuning: GridSearchCV optimizing **F₂**.
5. Threshold tuning: based on precision-recall curve.
6. Calibration: optional isotonic.

---

## Key Results (held-out test set)
- **Tuned RandomForest (RUS):**  
  - Recall ≈ **0.6444**  
  - F₂ ≈ **0.5718**  
  - Precision ≈ 0.39
- **After Threshold Tuning:**  
  - Precision ≈ **0.46**, Recall ≈ **0.61**, F₂ ≈ **0.5755**
- **Resampling comparisons:** SMOTE/SMOTETomek produced moderate recall; RUS produced the highest recall and highest F₂ for chosen operating point.
- **Profit simulation:**
  - Call cost: €50 (industry average)
  - Success reward: €233 (estimated deposit value based on GDP/saving assumptions)
  - Using probability-sorted calling (smart calling) produced large positive net profit and identified an optimal number of calls (stopping point) — while random calling frequently produced negative or negligible profit.

---

## Interpretability
- Feature importance (global): extracted from the RandomForest final estimator (via best_model.named_steps['classifier'].feature_importances_ after transforming features).

- SHAP: we used SHAP TreeExplainer for local and global explanations — produced summary plots and dependence plots for the most important features (poutcome, month, contact, previous_contacted, macro bins). These are included under /reports/figures/shap.

---

## Limitations & Future Work
- Data age & distribution shift: dataset is historical (2008–2010). Real-world deployment requires retraining on recent data and monitoring for drift.

- Missing financial capacity features: to maximize value (money), we need per-customer monetary features (balance, income, assets). Current work optimizes for probability of deposit, not deposit size.

- Ethical & bias checks: segment-based targeting must be audited for fairness and regulatory compliance (do not discriminate).

- Improvements: combine a deposit-amount model (regression or value prediction) with probability to score by expected value (probability × expected deposit). Add more behavioral signals (digital engagement, transactions).

## Final notes for hiring managers / reviewers

- What to look for in this repo: clear separation of EDA → Data Cleaning → Modeling → Business Simulation; reproducible pipelines; threshold & cost-aware decision-making; model interpretability (SHAP); deployable output (Top-N export) and actionable playbook recommended for the CMO.

- Why this is business-relevant: the model directly ties to dollars — expected profit per call and optimal call volume — and provides a concrete operational playbook (call lists, month-level scheduling, agent coaching signals).

---

## Contact
Author: Andika — *dk.rinalbi@gmail.com*

