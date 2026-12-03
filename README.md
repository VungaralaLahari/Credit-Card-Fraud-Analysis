# Credit Card Fraud Analysis

**An end-to-end fraud analytics project:  283,726 transactions, 473 frauds, two dashboards, and the decisions they support.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/status-complete-1E6B3A)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## The problem

A payments business processes a high volume of card transactions. Fraud is a tiny share of volume but causes direct loss, operational cost and customer friction. Reporting is ad hoc, so monitoring rules are set by intuition rather than evidence.

This project answers five questions:

1. How many transactions are processed, and how many are fraudulent?
2. What is the overall fraud rate?
3. How do fraudulent transactions differ from legitimate ones in amount?
4. Which amount ranges and elapsed-time intervals show higher fraud rates?
5. What patterns should the monitoring team act on?

---

## Headline numbers

| Metric | Value |
|---|---|
| Transactions analysed | **283,726** (after removing 1,081 duplicates from 284,807) |
| Fraudulent transactions | **473** — **0.1667%** of volume |
| Legitimate transactions | 283,253 — 99.8333% |
| Total transaction value | **25.10M** |
| Fraud value | **58,591.39** — 0.2334% of value |
| Mean amount | Fraud **123.87** vs legitimate **88.41** (1.40×) |
| Median amount | Fraud **9.82** vs legitimate **22.00** (0.45×) |
| Time window | 48 elapsed hours (2 days) |
| Riskiest amount band | **500+** — 0.3594% fraud rate (2.3× the base rate) |
| Riskiest elapsed segment | **24–29 hours** — 0.5197% fraud rate |

*Amounts are shown in the dataset's native units. The dataset does not document a currency, so no currency symbol is used.*

> **The finding that matters:** fraud is *bimodal*. Half of all fraud events are under 10 (card-testing probes), while the top 10 fraud transactions carry 24.3% of the fraud value. One threshold cannot catch both — the recommendation is two rules, not one.

---

## Dashboards

### Page 1 — Fraud Overview

![Fraud Overview](Output_Power_bi/Credit_Card_Fraud_Overview.png)

Five KPI cards, average amount by class, volume and rate by amount band, class share, fraud counts by elapsed segment and observed fraud rate by amount band.

### Page 2 — Fraud Pattern Analysis

![Fraud Pattern Analysis](Output_Power_bi/Fraud_Pattern_Analyis.png)

Ranked elapsed hours with volume context, the observed fraud-rate curve across 48 hours, transaction volume by segment, and a fraud-rate matrix crossing amount band with elapsed segment.

---

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Fraud is rare but value-heavy | 0.1667% of transactions, 0.2334% of value; mean fraud ticket 1.40× a legitimate one |
| 2 | Half of all fraud events are micro-transactions | 238 of 473 frauds are under 10 (50.3%), worth only 449 (0.77% of fraud value) — the card-testing signature |
| 3 | A few frauds carry most of the money | Top 10 fraud transactions = **24.3%** of total fraud value; largest is 2,125.87 |
| 4 | Risk rises with amount — up to a point | 500–999.99 runs at 0.3909% (2.35× base); **2,500+ has zero fraud** in 449 transactions |
| 5 | Fraud has a repeating 24-hour rhythm | Elapsed segments 0–5 (0.4473%) and 24–29 (0.5197%) are the riskiest and are the same time of day a day apart; hour *h* vs *h+24* correlation = **0.623** |
| 6 | Busiest hour ≠ riskiest hour | Hour 11 has the most frauds (43) at 0.51%; hour 26 has 27 frauds at **1.56%** |
| 7 | The most actionable cell is small-amount fraud early in the window | 0–49.99 × 0–5 hours: 9,202 transactions, 47 frauds, **0.5108%** — 3× base, with enough volume to trust |
| 8 | Statistical differences are real but weak individually | Mann–Whitney p = 2.68e-05 (amount) and 2.23e-10 (time); strongest Spearman \|ρ\| ≈ 0.063 |
| 9 | A baseline model ranks well but alerts badly | ROC-AUC 0.966, recall 88.7%, precision 5.3% → **18 false positives per fraud** at threshold 0.5 |

---

## Recommendations (summary)

| Priority | Recommendation | Owner | Metric |
|---|---|---|---|
| 1 | Micro-transaction velocity rule: 3+ transactions < 10 on one card in 30 minutes → step-up authentication | Fraud Strategy | Probe-stage capture rate |
| 2 | Step-up authentication (not a block) for 500–1,000 on new/low-tenure cards | Fraud Operations | Fraud rate in band |
| 3 | Lower alert thresholds and align rosters to elapsed segments 0–5 and 24–29 | Monitoring Lead | Alert precision in window |
| 4 | Set the model threshold to review capacity (~150 alerts/day), not to 0.5 | Data Science | FP per TP, recall |
| 5 | Request timestamps, merchant, device and customer ID in the next extract | Data Engineering | Fields delivered |

Full reasoning, trade-offs and a KPI watch-list are in [`insights.md`](insights.md). The complete teaching guide (Python, statistics, SQL, Power BI, 75 interview questions) is in `learn_project.docx`.

---

## Dataset

The public **Credit Card Fraud Detection** dataset: 284,807 European cardholder transactions over two days.

| Column | Description |
|---|---|
| `Time` | Seconds elapsed since the first transaction — **not** clock time and **not** a timestamp |
| `V1`–`V28` | Principal components from a PCA transformation; anonymised and individually unexplainable |
| `Amount` | Transaction amount (currency/unit not documented) |
| `Class` | 1 = fraud, 0 = legitimate |

**Data quality handled**

| Issue | Count | Action |
|---|---|---|
| Exact duplicate rows | 1,081 | Dropped (492 → 473 frauds) |
| Missing values | 0 | None needed |
| Invalid amounts / elapsed seconds | 0 | None needed |
| Zero-amount transactions | 1,808 (25 fraud) | Retained, documented |
| Invalid class labels | 0 | None needed |

> Raw data and the Power BI file are **not committed** to this repository — they exceed GitHub's 100 MB file limit. See [Reproducing](#reproducing) for how to rebuild everything from the public dataset.

---

## Method

```
creditcard.csv (284,807 × 31)
        │
        ├─ pandas: validate → de-duplicate → type check → rename
        ▼
cleaned_data.csv (283,726 × 31) ──► EDA (matplotlib / seaborn)
        │                        └─► statistics (SciPy)
        │
        ├─ df.to_sql → fraud.db (SQLite) ──► 9 SQL analyses ──► SQL_outputs/*.csv
        ▼
Power BI — Credit_Card_Fraud.pbix
   Page 1  Fraud Overview
   Page 2  Fraud Pattern Analysis
        │
        ▼
insights.md — findings, recommendations, business decisions
```

**Tools actually used:** Python (pandas, NumPy, matplotlib, seaborn, SciPy, scikit-learn) · SQLite/SQL · Power BI (Power Query, DAX, two report pages).

---

## SQL highlights

**Fraud rate by amount band — with the denominator always visible**

```sql
SELECT CASE
         WHEN Amount < 50  THEN '0-49.99'
         WHEN Amount < 100 THEN '50-99.99'
         WHEN Amount < 500 THEN '100-499.99'
         ELSE '500+'
       END AS Amount_Band,
       COUNT(*)                                   AS Total_Transactions,
       SUM(Class)                                 AS Fraud_Transactions,
       ROUND(SUM(Class) * 100.0 / COUNT(*), 4)    AS Fraud_Rate_Pct
FROM transactions
GROUP BY Amount_Band
ORDER BY CASE Amount_Band
           WHEN '0-49.99' THEN 1 WHEN '50-99.99' THEN 2
           WHEN '100-499.99' THEN 3 ELSE 4 END;
```

**Cumulative fraud by elapsed hour — a window function, not a self-join**

```sql
SELECT CAST(Time / 3600 AS INTEGER) AS Elapsed_Hour,
       COUNT(*)                     AS Total_Transactions,
       SUM(Class)                   AS Fraud_Transactions,
       SUM(SUM(Class)) OVER (
           ORDER BY CAST(Time / 3600 AS INTEGER)
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       )                            AS Cumulative_Fraud
FROM transactions
GROUP BY Elapsed_Hour
ORDER BY Elapsed_Hour;
```

All nine result sets are in [`SQL_outputs/`](SQL_outputs).

---

## DAX highlights

```dax
Total Transactions = COUNTROWS ( 'FraudTransactions' )

Fraud Transactions =
CALCULATE ( COUNTROWS ( 'FraudTransactions' ), 'FraudTransactions'[Fraud_Flag] = 1 )

Fraud Rate = DIVIDE ( [Fraud Transactions], [Total Transactions] )

Total Fraud Amount =
CALCULATE ( SUM ( 'FraudTransactions'[Amount] ), 'FraudTransactions'[Fraud_Flag] = 1 )

Cumulative Fraud =
CALCULATE (
    [Fraud Transactions],
    FILTER (
        ALL ( 'FraudTransactions'[Hour] ),
        'FraudTransactions'[Hour] <= MAX ( 'FraudTransactions'[Hour] )
    )
)
```

`DIVIDE` is used everywhere instead of `/` so an empty filter context returns blank rather than an error.

---

## Statistical testing

| Test | Statistic | p-value | Interpretation |
|---|---|---|---|
| Shapiro–Wilk (Amount) | W = 0.3218 | 7.04e-87 | Not normal → non-parametric tests justified |
| Mann–Whitney U (Amount) | U = 59,517,129.5 | 2.68e-05 | Distributions differ; fraud is *smaller* at the median |
| Mann–Whitney U (Time) | U = 55,697,454 | 2.23e-10 | Frauds cluster slightly earlier in the window |
| Spearman (30 features) | max \|ρ\| = 0.063 | — | No single feature predicts fraud |

With n = 283,726, significance is easy; effect size is what matters. Both are reported.

---

## Baseline model (appendix)

A logistic regression was trained as a sanity check, not as the deliverable.

| Metric | Value |
|---|---|
| ROC-AUC | 0.966 |
| Recall | 88.7% (126 of 142 frauds) |
| Precision | 5.27% |
| F1 | 0.10 |
| Confusion matrix | TN 82,709 · FP 2,267 · FN 16 · TP 126 |
| Accuracy | 97.3% (meaningless here — a do-nothing model scores 99.8%) |

The model ranks well and alerts badly at the default 0.5 threshold. The fix is threshold tuning to review capacity, plus better features — not a more complex algorithm.

---

## Reproducing

```bash
# 1. Get the data
#    Download creditcard.csv from Kaggle:
#    https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
#    Place it in the project root.

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scipy scikit-learn

# 3. Run the notebook top to bottom
jupyter notebook Notebook.ipynb
#    → writes cleaned_data.csv, fraud.db and SQL_outputs/*.csv

# 4. Open the report
#    Power BI Desktop → open Credit_Card_Fraud.pbix
#    (or rebuild it from cleaned_data.csv following learn_project.docx, Chapter 10)
```

---

## Repository structure

```
.
├── Notebook.ipynb                  # cleaning, EDA, statistics, SQL, baseline model
├── Notebook_Change_Log.docx        # every change vs the original notebook
├── SQL_outputs/                    # 9 verified result sets (CSV)
├── Output_Power_bi/
│   ├── Credit_Card_Fraud_Overview.png
│   └── Fraud_Pattern_Analyis.png
├── learn_project.docx              # full teaching guide + 75 interview Q&As
├── learn_project.pdf               # rendered preview of the guide
├── insights.md                     # findings → recommendations → decisions
├── README.md
└── .gitignore
```

Not committed (size): `creditcard.csv` (144 MB), `cleaned_data.csv` (144 MB), `fraud.db` (76 MB), `Credit_Card_Fraud.pbix` (125 MB).

---

## Limitations

- **No timestamps.** `Time` is elapsed seconds from an unknown start; no weekday, seasonality or true time-of-day analysis is possible.
- **Anonymised features.** V1–V28 have no business meaning, so findings can be operationalised but not explained to a customer.
- **No customer, merchant, device or geography.** Entity-level detection — the biggest lever in real fraud models — is out of reach.
- **Two days only.** The 24-hour pattern is suggestive, not proven seasonality.
- **Labels are retrospective.** The data shows which transactions *were* fraud; it does not simulate live rule performance.
- **Currency unknown.** Amounts are reported as "amount", not as a specific currency.
- **Small-cell caution.** The highest-rate amount × time cell has 283 transactions and 4 frauds — not enough to automate.

---

## What I would do next

1. Add a median-amount visual — the strongest finding is currently only in the notebook.
2. Back-test the two proposed rules on a holdout window and report rule-level precision and recall.
3. Add a what-if threshold parameter to the report so alert volume and recall trade off live.
4. Acquire timestamps, merchant category, device and customer tenure — the real unlock.
5. Replace the random train/test split with a time-based split for an honest live-performance estimate.

---

## Author

**Lahari** — data analytics portfolio project.

If you found this useful, a star is appreciated. Feedback and corrections are welcome via issues.
