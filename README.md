# Nigerian Startup Funding Landscape — EDA & Data Story

> **Where is the money going, and what story should we tell our Limited Partners (LPs)?**

An exploratory data analysis of 400 Nigerian startup funding rounds (2015–2024), written from the perspective of a data analyst at a Lagos-based venture capital firm. The analysis explores the data, detects outliers, builds visualisations, and presents one key finding as a three-act data story.

---

## Table of Contents

1. [Project Brief](#project-brief)
2. [Dataset](#dataset)
3. [What the Notebook Covers](#what-the-notebook-covers)
4. [Key Findings](#key-findings)
5. [The Data Story](#the-data-story)
6. [How to Run](#how-to-run)
7. [Repository Structure](#repository-structure)
8. [Limitations](#limitations)

---

## Project Brief

The Head of Investments wants a clear report answering the question above. The deliverable is a **single Jupyter notebook** that completes three stages, with at least one markdown cell explaining what is done and why at every stage. All charts render inline.

---

## Dataset

**File:** `startup_funding.csv` — 400 rows, 12 columns, one row per funding round.

| Column | Type | Description |
|---|---|---|
| `startup_id` | str | Unique identifier |
| `company_name` | str | Startup name |
| `sector` | str | Industry (Fintech, Healthtech, Agritech, etc.) |
| `city` | str | HQ city |
| `state` | str | HQ state |
| `founding_year` | int | Year founded (2015–2024) |
| `funding_stage` | str | Pre-seed / Seed / Series A / Series B / Growth |
| `amount_raised_usd` | int | Amount raised, in USD |
| `num_employees` | int | Current headcount |
| `revenue_monthly_ngn` | int | Monthly revenue, in Naira |
| `investor_type` | str | Angel / VC Fund / Accelerator / Corporate / etc. |
| `gender_founder` | str | Male / Female / Mixed (Co-founders) |

**Data quality:** no missing values, no duplicate rows or IDs, no non-positive amounts. 22 startups report ₦0 monthly revenue (see [Limitations](#limitations)).

---

## What the Notebook Covers

### Stage 1 — Explore & Detect
- **Part A — Questions first:** five EDA questions written before any code (sector funding, deal count vs dollars, outliers, headcount vs revenue, geography).
- **Part B — Inspect:** `df.shape`, `df.head()`, `df.info()`, `df.describe()`, plus data-quality checks, followed by a markdown cell of observations.
- **Part C — Outlier detection** on `amount_raised_usd` using the Tukey 1.5×IQR rule: Q1, Q3, IQR, upper bound, a table of flagged rounds (`startup_id`, `sector`, `funding_stage`, `amount_raised_usd`), a mean-vs-median comparison, and a documented **keep / remove decision**.

### Stage 2 — Visualisations (5 charts, 4 chart types)

| # | Chart | Type | Shows |
|---|---|---|---|
| 1 | Distribution of round size (linear and log scale) | Histogram | Right-skew, mean vs median, outlier bound |
| 2 | Round size by funding stage | Boxplot | Outliers are largely a stage effect |
| 3 | Total funding and deal count by sector | Bar chart | Where dollars and deals concentrate |
| 4 | Employees vs monthly revenue (log-log, coloured by stage) | Scatter plot | Headcount–revenue relationship |
| 5 | Total funding by city | Bar chart | Geographic concentration |

Every chart has a title, labelled axes with units, and a legend where applicable. A markdown cell after each chart explains what it reveals.

### Stage 3 — Data Story (three acts)
1. **Context** — audience and situation.
2. **Finding** — one annotated chart with a finding-driven title.
3. **Recommendation** — specific, actionable next steps.

---

## Key Findings

**Outliers**
- The 1.5×IQR upper bound is about **$12.8M**, flagging **35 of 400 rounds (8.8%)**.
- Those 35 rounds account for about **51% of all dollars raised**.
- **33 of 35 are Series B or Growth** (the other 2 are Series A); none are Pre-seed or Seed, so they are genuine late-stage rounds, not data errors.
- **Mean ≈ $3.85M vs median ≈ $0.89M** (4.3× apart, skewness ≈ 3.4). The median is the more representative "typical round".
- **Decision: keep the outliers.** They are real, and they are half the capital being analysed. Skew is handled with log scales and medians, not deletion.

**Stage and size**
- Median round size climbs steeply with stage: about **$77K** (Pre-seed), **$0.75M** (Seed), **$5.2M** (Series A), **$13.9M** (Series B), **$25.3M** (Growth).

**Headcount and revenue**
- Strong association: Spearman ρ ≈ **0.92**, Pearson r ≈ 0.86, log-log slope ≈ **1.0**. Revenue scales roughly in proportion to headcount.

**Geography**
- **Lagos takes about 60% of dollars** from 52% of deals. Abuja is second at about 13%.

---

## The Data Story

**Headline: Fintech Wins 28% of Deals but Only 21% of Dollars — Logistics Punches Above Its Weight**

- **Audience:** LPs and the Head of Investments, who commit dollars, not deal counts.
- **Finding:** Fintech has the most deals (28%) but only 21% of dollars, just **1.2× Edtech**. Its median round (about $0.72M) is below the market median (about $0.89M). This holds with outlier rounds removed (29% of deals vs 25% of dollars).
- **Edtech caution:** Edtech looks like the top over-performer (about 11% of deals, 18% of dollars), but 8 outlier rounds supply roughly **78% of its dollars**. Without them it drops from 1.65× to 0.85× its deal share. The lead is fragile.
- **Robust over-indexers:** **Logistics** (about 1.27× its deal share, 1.25× without outliers) and **Agritech** (about 1.41×, 1.40× without outliers; only 20 rounds, so treat as a lead to validate).

**Recommendation (directional, for Investment Committee discussion)**
1. Reframe the LP narrative: fintech is where the *competition for deals* is, not where the *largest cheques* are.
2. Build the next Series A+ pipeline in **Logistics first, then Agritech**.
3. Verify Edtech's large rounds before treating it as structurally bigger-ticket.
4. Keep fintech exposure but enter early (seed-stage with follow-on reserves).
5. Add a second geography (e.g. Abuja) to reduce Lagos concentration.

No allocation percentages are proposed, because 400 rounds cannot support specific weights.

---

## How to Run

**Requirements:** Python 3.9+ and the packages below.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

1. Place `startup_funding.csv` in the same folder as the notebook.
2. Launch Jupyter:
   ```bash
   jupyter notebook Nigerian_Startup_Funding_EDA.ipynb
   ```
3. Choose **Kernel → Restart & Run All**. All charts render inline; no image files are written.

---

## Repository Structure

```
.
├── Nigerian_Startup_Funding_EDA.ipynb   # the analysis (Stages 1–3)
├── startup_funding.csv                  # input data (400 rows, 12 columns)
└── README.md                            # this file
```

---

## Limitations

- **Small samples:** only 400 rounds, so sector-level results for small sectors (Cleantech has 10 rounds, Agritech 20) are indicative, not conclusive.
- **Unknown definitions:** `amount_raised_usd` is a single value per round; whether it is the announced or closed amount, and the date of any currency conversion, is not recorded.
- **Mixed currencies:** funding is in USD and revenue in NGN. Naira depreciation over 2015–2024 means NGN revenue is not comparable across years.
- **Zero-revenue startups:** 22 companies report ₦0 monthly revenue and are excluded from the scatter plot only (they cannot be shown on a log axis). All other analyses use all 400 rows.
- **Association, not causation:** relationships such as headcount vs revenue are descriptive.
