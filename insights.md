# Insights - Credit Card Fraud Analysis

**What the dashboard says, what it means, and what the business should do about it.**

---

## Executive summary

Across 283,726 card transactions spanning 48 hours, 473 were fraudulent - **0.17% of volume but 0.23% of value**, or 58,591 in fraud amount against 25.1 million in total transaction value. The headline is not the rate; it is the shape. Fraud in this dataset is **bimodal**: half of all fraud events are under 10 in amount (238 of 473, worth only 449 in total), consistent with criminals validating stolen cards with tiny "probe" transactions before a cash-out, while the ten largest frauds alone carry **24.3%** of the fraud value.

That single finding changes the control strategy. A high-value rule catches the cash-out but misses half the events; a low-value rule catches the probes but floods the review queue. The recommendation is therefore **two rules with two different responses**: a velocity rule with step-up authentication for micro-transactions, and step-up authentication in the 500–1,000 band, which runs at **2.35× the base fraud rate**. Timing adds a second lever: the lowest-volume elapsed segments (0–5 and 24–29 hours) carry the highest rates - roughly 3× the quietest segment - and the pattern repeats 24 hours later (correlation 0.623), so thresholds should be *lower*, and coverage *higher*, in those windows.

> **Units:** the dataset does not document a currency, so amounts below are shown in the dataset's native units with no currency symbol.

---

## The dashboards

### Page 1 - Fraud Overview

![Fraud Overview](./Output_Power_bi/Credit_Card_Fraud_Overview.png)

*Scale, share and shape: five KPI cards, average amount by class, volume and rate by amount band, class share, and fraud counts by elapsed segment.*

### Page 2 - Fraud Pattern Analysis

![Fraud Pattern Analysis](./Output_Power_bi/Fraud_Pattern_Analyis.png)

*Where and when: ranked elapsed hours with volume context, the 48-hour fraud-rate curve, segment volume, and the amount x segment matrix.*

---

## How to read this document

| Question | Where |
|---|---|
| What did we find? | Findings 1–10 |
| So what? | "Why it matters" under each finding |
| What should we do? | Recommendations table + Three decisions |
| How will we know it worked? | KPI watch-list + pilot design |
| What can't this data tell us? | Limitations |

**Two rules for reading any number here:**

1. **A rate without a count is a rumour.** 4 frauds in 283 transactions is 1.41%, but it is not a policy. Every rate in this document is paired with its volume.
2. **"Elapsed hour" is not clock time.** The dataset counts seconds from the first transaction. Hour 2 means "two hours into the window", not "2am". The 48-hour span is what allows a time-of-day interpretation: hours *h* and *h+24* are the same time of day, one day apart.

---

## Findings

### 1. Fraud is rare in volume, heavier in value

| Metric | Fraud | Legitimate | Total |
|---|---|---|---|
| Transactions | 473 | 283,253 | 283,726 |
| Share of volume | 0.1667% | 99.8333% | 100% |
| Total amount | 58,591.39 | 25,043,410.29 | 25,102,001.68 |
| Share of value | 0.2334% | 99.7666% | 100% |
| Mean amount | 123.87 | 88.41 | 88.47 |
| Median amount | 9.82 | 22.00 | - |

**Why it matters:** fraud is 40% over-represented in value terms, so a control that counts events and a control that protects money are not the same control. Reporting both prevents the classic mistake of optimising for alert count while the loss concentrates in a few large transactions.

---

### 2. Half of all fraud events are under 10 - the probe pattern

| Measure | Value |
|---|---|
| Fraud transactions under 10 | **238 of 473 (50.3%)** |
| Value of those 238 | 449.31 - **0.77%** of fraud value |
| Fraud transactions at exactly 0 | 25 |
| Largest single fraud | 2,125.87 |
| Largest legitimate transaction | 25,691.16 |

**Why it matters:** this is the signature of **card testing**. A stolen number is checked with a tiny purchase; if it authorises, the fraudster moves to a larger one. The mean (123.87) hides this because a handful of large frauds pull it up; the median (9.82) reveals it.

**Implication:** any rule based only on "amount > X" will miss half of all fraud events. The probe stage is the cheapest place to intervene, because the loss is small and the criminal is still identifying themselves.

---

### 3. A few frauds carry most of the money

- Top 10 fraud transactions = **24.3%** of total fraud value.
- The remaining 463 frauds share 75.7%.

**Why it matters:** a review team prioritising by value would handle a handful of cases and cover a quarter of the exposure. A team prioritising by count would spend its day on 9.82 probes.

**Implication:** the review queue should be sorted by **expected loss** (probability × amount), not by probability alone. This is the single highest-leverage change to the model's operational use.

---

### 4. Risk rises with amount - but it does not rise forever

| Amount band | Transactions | Frauds | Fraud rate | vs base rate |
|---|---|---|---|---|
| 0–49.99 | 188,810 | 292 | 0.1547% | 0.93× |
| 50–99.99 | 37,640 | 56 | 0.1488% | 0.89× |
| 100–499.99 | 47,817 | 91 | 0.1903% | 1.14× |
| 500–999.99 | 6,395 | 25 | **0.3909%** | **2.35×** |
| 1,000–2,499.99 | 2,615 | 9 | 0.3442% | 2.06× |
| 2,500+ | 449 | **0** | 0.0000% | 0× |

**Why it matters:** the $500+ band as a whole looks riskiest (0.3594%), but the detail is more useful: the lift is concentrated in **500–999.99**, and there is **no fraud at all above 2,500** in this window. That is consistent with existing authentication controls working at high values - a testable hypothesis, not a proven fact.

**Implication:** target step-up authentication at **500–1,000**, and do not block the 2,500+ band. Blocking 9,459 transactions in the 500+ band to stop 34 frauds would decline 9,425 genuine customers - a catastrophic false-positive ratio.

---

### 5. Fraud has a repeating 24-hour rhythm

| Elapsed segment | Transactions | Frauds | Fraud rate |
|---|---|---|---|
| 0–5 hours | 12,296 | 55 | **0.4473%** |
| 6–11 hours | 34,897 | 91 | 0.2608% |
| 12–17 hours | 46,731 | 71 | 0.1519% |
| 18–23 hours | 50,312 | 55 | 0.1093% |
| 24–29 hours | 11,546 | 60 | **0.5197%** |
| 30–35 hours | 35,746 | 27 | 0.0755% |
| 36–41 hours | 49,390 | 62 | 0.1255% |
| 42–47 hours | 42,808 | 52 | 0.1215% |

The two riskiest segments are the two **lowest-volume** segments, and they are the same time of day 24 hours apart. Across individual hours, the correlation between the fraud rate in hour *h* and hour *h+24* is **0.623** - the pattern reproduces.

| Elapsed hour | Frauds | Transactions | Fraud rate |
|---|---|---|---|
| 26 | 27 | 1,735 | **1.5562%** |
| 28 | 17 | 1,122 | **1.5152%** |
| 2 | 21 | 1,573 | 1.3350% |
| 3 | 13 | 1,818 | 0.7151% |
| 11 (highest count) | 43 | 8,474 | 0.5074% |
| 10 (lowest rate) | 2 | 8,246 | 0.0243% |

**Why it matters:** low volume plus high rate is the signature of a **targeted attack window**, not random criminality. If fraud were uniform, the rate would be flat across hours.

**Implication:** coverage and thresholds should follow the *rate*, not the count. That is the opposite of what a count-only dashboard would tell you.

---

### 6. Busiest hour ≠ riskiest hour

- Hour 11: 43 frauds (the most), but 8,474 transactions → **0.51%**.
- Hour 26: 27 frauds, 1,735 transactions → **1.56%** (3× hour 11).

**Why it matters:** two different business questions hide behind one word ("where is fraud?"). Staffing needs counts; detection thresholds need rates. A dashboard that shows only one of them produces a wrong decision either way.

**Implication:** put both columns side by side - as page 2 does - and never let a count column be read as a risk ranking.

---

### 7. The most actionable cell is small-amount fraud at the start of the window

| Amount × elapsed segment | Transactions | Frauds | Rate |
|---|---|---|---|
| 500+ × 0–5 hours | 283 | 4 | 1.4134% |
| 500+ × 24–29 hours | 231 | 3 | 1.2987% |
| 100–499.99 × 24–29 hours | 1,280 | 10 | 0.7813% |
| **0–49.99 × 0–5 hours** | **9,202** | **47** | **0.5108%** |
| 50–99.99 × 6–11 hours | 5,628 | 28 | 0.4975% |

**Why it matters:** the top row has the highest rate but rests on 283 transactions and 4 frauds - too thin to automate. The fourth row has 3× the base rate on 9,202 transactions and 47 frauds: enough volume to trust, enough fraud to matter.

**Implication:** prioritise the cell with volume. Investigate the thin cells, but do not build a policy on them.

---

### 8. The statistical differences are real - but individually weak

| Test | Result | Reading |
|---|---|---|
| Shapiro–Wilk (Amount) | W = 0.3218, p = 7.04e-87 | Not normal → non-parametric methods |
| Mann–Whitney (Amount) | U = 59,517,129.5, p = 2.68e-05 | Distributions differ; effect size small |
| Mann–Whitney (Time) | U = 55,697,454, p = 2.23e-10 | Frauds cluster earlier |
| Spearman (30 features) | max \|ρ\| = 0.063 (V14, V4, V12) | No single feature predicts fraud |

**Why it matters:** with n = 283,726, almost anything is "significant". The effect sizes are small, which is why the recommendations are **combinations** (amount × time) and why the model needs 30 features rather than one.

**Implication:** never present a p-value without an effect size, and never present a single-feature rule as if it were a strategy.

---

### 9. The baseline model ranks well and alerts badly

| Metric | Value | Reading |
|---|---|---|
| ROC-AUC | 0.966 | Excellent separation |
| Recall | 88.7% (126 of 142) | Catches most fraud |
| Precision | 5.27% | 1 in 19 alerts is real |
| False : true positives | **18 : 1** | 18 customers inconvenienced per fraud |
| F1 | 0.10 | Low because precision is low |
| Accuracy | 97.3% | Irrelevant - doing nothing scores 99.8% |

**Why it matters:** AUC and precision answer different questions. The model is a good *ranker* and a poor *classifier at 0.5*. The fix is a threshold chosen from review capacity, not a more complex algorithm.

**Implication:** sort by predicted risk (or expected loss), take the top N the team can review, and report recall at that N.

---

### 10. The false-positive economics decide the strategy

At 18 false positives per true positive:

| Cost per review | Cost of 18 FPs | Average fraud prevented | Verdict |
|---|---|---|---|
| 2 | 36 | 123.87 | Worth it |
| 5 | 90 | 123.87 | Marginal |
| 7 | 126 | 123.87 | Break-even |
| 10 | 180 | 123.87 | Destroys value |

**Break-even review cost ≈ 6.90** (123.87 ÷ 18).

**Why it matters:** "reduce false positives" is not automatically correct. The right target is the point where review cost plus customer friction equals avoided fraud - and that number is a business input, not a modelling choice.

**Implication:** put the cost assumptions in the report, so the threshold debate is about money rather than opinion.

---

### 11. Two data-quality artefacts that would mislead a reader

| Artefact | Count | Effect | Handling |
|---|---|---|---|
| Exact duplicates | 1,081 | Counts ~0.4% too high; rate reads 0.1727% instead of 0.1667% | Removed before analysis |
| Zero-amount transactions | 1,808 (25 fraud) | Drags the mean down; inflates the lowest band | Retained, documented |

**Why it matters:** an analyst who silently drops zero-amount rows is producing a number nobody can audit. An analyst who leaves duplicates in is producing a number that is subtly wrong.

---

## Recommendations

Ordered by expected impact per unit of effort.

| # | Recommendation | Why | Owner | Effort | Metric |
|---|---|---|---|---|---|
| 1 | **Micro-transaction velocity rule**: 3+ transactions under 10 on one card within 30 minutes → step-up authentication | Addresses 50.3% of fraud events at the probe stage, before the loss | Fraud Strategy | Medium | Probe-stage capture rate |
| 2 | **Step-up authentication for 500–1,000** on new or low-tenure cards | 2.35× base rate, the richest actionable band | Fraud Operations | Low | Fraud rate in band |
| 3 | **Time-based threshold and roster adjustment** for elapsed segments 0–5 and 24–29 | 3× base rate on the lowest-volume windows | Monitoring Lead | Low | Alert precision in window |
| 4 | **Threshold tuning to capacity** (~150 alerts/day) instead of 0.5 | 18:1 FP ratio is operationally unusable | Data Science | Low | FP per TP; recall at threshold |
| 5 | **Sort the review queue by expected loss** (probability × amount) | Top 10 frauds = 24.3% of fraud value | Fraud Operations | Medium | Value covered per 100 reviews |
| 6 | **Data acquisition**: timestamp, merchant, device, customer tenure | The binding constraint is features, not algorithms | Data Engineering | High | Fields delivered |
| 7 | **Automated validation** on every refresh (duplicates, nulls, class values) | Prevents silent number drift | Analytics Engineering | Low | Validation pass rate |
| 8 | **Back-test the rules** on a holdout window before rollout | Evidence before policy | Fraud Strategy | Medium | Rule-level precision/recall |

### Impact vs effort

```
High impact │ 1. Velocity rule            6. Better data
            │ 2. 500-1,000 step-up
            │
Low impact  │ 3. Time thresholds          5. Expected-loss queue
            │ 4. Threshold tuning         7. Validation   8. Back-test
            └──────────────────────────────────────────────────
              Low effort                          High effort
```

Start top-left. Recommendation 1 is the one to pilot first; recommendation 6 is the one to fund.

---

## Three business decisions

### Decision 1 - Run two rules, not one

**The evidence:** median fraud 9.82 vs 22.00 legitimate, but mean fraud 123.87 vs 88.41; 50.3% of frauds under 10; top 10 frauds = 24.3% of value.

**The decision:** separate the probe population from the cash-out population.

| Population | Trigger | Response | Why this response |
|---|---|---|---|
| Probes | 3+ transactions < 10 on one card in 30 min | Step-up authentication | Cheap to challenge, interrupts the test before the loss |
| Cash-out | 500–1,000, new/low-tenure card | Step-up authentication | 2.35× base rate, but 6,395 genuine transactions - do not block |

**What we are explicitly not doing:** blocking the 500+ band. That would decline 9,425 genuine customers to stop 34 frauds.

---

### Decision 2 - Set the threshold to capacity, not to 0.5

**The evidence:** 2,393 alerts for 126 frauds in the test set at p ≥ 0.5; 18 false positives per true positive.

**The decision:** choose the probability cutoff that yields the number of alerts the team can actually review, then report recall there.

```
Test set: 85,118 transactions | 142 frauds | 2,267 FP + 126 TP at p >= 0.5

If the team reviews 150 alerts/day, and the test window is ~2 days:
  alert budget ~ 300
  choose p* so that TP + FP ~ 300
  report recall and precision at p*
```

**Why:** a model metric is not a decision. The operating point is. This also makes the precision/recall trade-off explicit to the business rather than hidden in a default setting.

---

### Decision 3 - Buy better data before a better model

**The evidence:** AUC 0.966 with 28 anonymous components; the strongest single feature correlates at |ρ| ≈ 0.063; no timestamp, merchant, device or customer ID.

**The decision:** prioritise the data roadmap over model tuning.

| Missing field | What it unlocks |
|---|---|
| Real timestamp | True time-of-day, weekday, seasonality |
| Merchant category / ID | Where fraud concentrates |
| Device and IP / country | Impossible travel, device reuse |
| Customer ID and tenure | Behavioural baselines - the biggest lift in real models |
| Authentication outcome | Attempted vs completed fraud |

**Why:** the algorithm is already near the ceiling of what these features allow. Adding fields moves the ceiling; tuning moves the model along it.

---

## What not to do

- **Do not block the 500+ band.** 9,459 transactions, 34 frauds.
- **Do not report fraud counts without rates.** It sends analysts to the busiest hour, which is the least risky per transaction.
- **Do not call elapsed hours "2am".** The dataset has no clock time.
- **Do not use accuracy** to judge a fraud model. 99.8% is the do-nothing score.
- **Do not automate a rule from 283 transactions and 4 frauds.** Investigate it; don't ship it.
- **Do not label amount bands "high risk".** Amount is a fact; risk is a conclusion that needs validation.
- **Do not quietly drop 1,808 zero-amount rows.** Document the decision or the numbers are not auditable.

---

## KPI watch-list

| Metric | Current | Target | Why it matters |
|---|---|---|---|
| Fraud rate | 0.1667% | < 0.13% | Headline risk |
| Fraud amount per 1,000 transactions | 206 | < 160 | Value-weighted view |
| Alert precision | 5.3% | > 15% | Protects analyst capacity |
| Recall at operating threshold | 88.7% | > 85% | Do not trade away detection |
| False positives per true positive | 18 : 1 | < 8 : 1 | The customer-friction metric |
| Probe-stage capture rate | not measured | > 40% | Direct measure of Decision 1 |
| Value covered per 100 reviews | not measured | baseline + 25% | Tests the expected-loss queue |
| Review backlog (alerts/day) | not measured | stable | Operational guardrail |
| Data validation pass rate | manual | 100% automated | Trust in the numbers |

---

## How to validate the recommendations

A two-week pilot, not a big-bang rollout.

| Element | Design |
|---|---|
| Population | New transactions in the probe and 500–1,000 segments |
| Control | Current rules, randomly assigned at card level |
| Primary metric | Probe-stage capture rate (share of micro-transaction clusters stopped) |
| Guardrails | Alert precision, review backlog, customer complaints, false declines |
| Decision rule | Roll out if capture > 40% and precision does not fall below 10% |
| Stop rule | Halt if false declines rise more than 20% week on week |

**Why a pilot:** the dataset is retrospective. It can show that a pattern exists; only a live test can show that a rule changes behaviour without unacceptable friction.

---

## Limitations

| Limitation | Consequence |
|---|---|
| No timestamps - only elapsed seconds | No weekday, seasonality or true time-of-day; the 24-hour pattern is suggestive, not proven |
| 28 anonymised PCA features | Findings can be operationalised but not explained to a customer or regulator |
| No customer, merchant, device or geography | No entity-level detection; no repeat-victim analysis |
| Two days of data | No trend; one unusual day can dominate the picture |
| Retrospective labels | Rule performance cannot be simulated exactly |
| Currency undocumented | Amounts are unit-neutral; cross-currency comparison is impossible |
| Small cells | Several high-rate cells have fewer than 300 transactions |

---

## Next steps

1. **Pilot the velocity rule** (Decision 1) with the design above.
2. **Add median amount and fraud amount by band** to the dashboard - two of the strongest findings are currently invisible.
3. **Add a what-if threshold parameter** so the business can see the precision/recall trade-off live.
4. **Back-test the 500–1,000 step-up rule** and report rule-level lift over the current rule set.
5. **Commission the data extract** with timestamp, merchant, device and customer tenure.
6. **Automate validation** in the refresh so a corrupted file cannot reach the report.

---

*Prepared as part of the Credit Card Fraud Analysis portfolio project. Full methodology, SQL, DAX and 75 interview questions are in `learn_project.docx`.*
