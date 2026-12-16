# 🛡️ ChurnShield: Telecom Customer Churn Early-Warning System

An end-to-end **IBM SPSS Modeler** workflow (CRISP-DM) that identifies which active pre-pay mobile customers are most likely to churn, so the customer-care team can contact them **before** they leave.

## 📌 Problem
A pre-pay operator usually finds out a customer has left only after the line is gone, when win-back offers are costly and rarely work. Of **31,769 customers**, **14,713 (46.3%) have churned** and 17,056 are still active, but there is no ranked list of who to contact first.

## 🎯 Objective
Clean the data, engineer usage features, compare classification models, and export a **probability-ranked retention list** of active customers with a churn probability of **70% or more**.

## 🔧 Approach
| Stage | What was done |
|---|---|
| **Ingest & audit** | Var. File and Data Audit nodes (31,769 records, 54 fields) |
| **Clean** | Reclassify for gender (54 mixed-case rows), Type node for roles and 15 invalid ages, Filler for blank gadget revenues |
| **Leakage control** | `end_date` excluded: it is filled for 99.8% of churners and empty for every active customer |
| **Feature engineering** | `account_age_months`, `total_calls`, `total_mins`, `dropped_call_rate`, `mins_vs_free`, `peak_share`, `has_gadget_data` |
| **Model** | 70/30 partition; compare C5.0, CHAID, Logistic Regression and a boosted tree, ranked by AUC |
| **Deploy** | Select active customers, filter to ≥ 70% churn probability, sort, export to Excel |

## 📊 Results (reference run, test partition)
| Model | Accuracy | AUC |
|---|---|---|
| Decision tree | 84.3% | 0.874 |
| Logistic regression | 85.1% | 0.915 |
| **Gradient boosted trees** | **93.6%** | **0.953** |
| Majority-class baseline | 53.7% | 0.500 |

- Best model: **gradient boosted trees**, with 94.5% churn precision and 91.6% churn recall.
- **726 of 17,056** active customers scored at or above 70% churn probability.

## 💡 Key insight
**Handset is the strongest driver of churn.** ASAD90, CAS30, SOP10 and SOP20 churn at roughly **95%**, while WC95 and ASAD170 churn at only about **4-5%**. This may point to a product or network problem tied to those devices and should be investigated with the business before a retention campaign.

## 📁 Repository structure
```
ChurnShield_Project/
├── 1_Problem_Statement/          # Business context, data gaps, objective
├── 2_Stream/                     # SPSS Modeler stream blueprint (node-by-node build guide)
├── 3_Dataset/                    # telco_x_data.txt
└── 4_Step_by_Step_Description/   # Full walkthrough with charts and results
```

## ▶️ How to reproduce
1. Open **IBM SPSS Modeler** and follow `2_Stream/ChurnShield_Stream_Blueprint.md` to build the 26-node stream (about 30 minutes).
2. Point the Var. File node at `3_Dataset/telco_x_data.txt`.
3. Compare your Analysis node against the results above.

## ⚠️ Limitations
- A single 70/30 split was used; cross-validation would give tighter estimates.
- The 0.70 cut-off and risk bands are assumptions; calibrate them against offer cost and care-team capacity.
- The data appears to be a training dataset, so findings should not be read as conclusions about a real operator.

## 🛠️ Tools
IBM SPSS Modeler · CRISP-DM · Python (reference implementation) · Excel
