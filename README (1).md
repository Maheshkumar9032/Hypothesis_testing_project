# 📊 A/B Testing Analysis: Ad Campaign vs. PSA — Statistical Significance Study

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6?logo=scipy)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Hypothesis%20Testing-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-9cf)

---

## 🧠 Project Overview

This project performs a **full-stack A/B test analysis** on a real-world marketing dataset to determine whether displaying **paid advertisements** converts users at a statistically significantly higher rate than displaying **Public Service Announcements (PSAs)**. It goes beyond a simple comparison — it validates findings using rigorous hypothesis testing, identifies the optimal ad frequency range, and pinpoints the best hours and days to serve ads for maximum conversion impact.

The analysis is structured as a data-driven decision engine: every business insight is backed by a statistical test.

---

## 🎯 Business Problem

A marketing team ran an experiment:
- **Group A (Ad):** Users were shown a paid advertisement.
- **Group B (PSA):** Users were shown a public service announcement (control group).

**Core question:** *Is the higher conversion rate of the Ad group genuinely caused by the ad, or could it be random chance?*

---

## 📁 Dataset

- **Source:** `marketing_AB.csv`
- **Key columns used:**
  - `test group` — Whether the user saw an `ad` or `psa`
  - `converted` — Whether the user converted (Boolean)
  - `total ads` — Number of ads the user was exposed to
  - `most ads day` — Day of the week when the user saw the most ads
  - `most ads hour` — Hour of the day when the user saw the most ads

---

## 🔬 Analysis Workflow

### 1. Data Cleaning & EDA
- Removed unnamed index columns
- Checked for and confirmed **zero duplicates and zero null values**
- Computed group sizes, conversion counts, and conversion rates for both groups

### 2. Conversion Rate Analysis
- Calculated per-group conversion rates
- Broke down conversion rates by **day of the week** across both groups
- Visualized with annotated grouped bar charts

### 3. Lift Calculation
Measured the **percentage uplift** the ad group achieved over the PSA group:

$$\text{Lift} = \frac{P_{\text{ad}} - P_{\text{psa}}}{P_{\text{psa}}}$$

### 4. Z-Test for Proportions (One-Tailed)
**Hypotheses:**
- $H_0$: $P_{\text{ad}} \leq P_{\text{psa}}$ (Ad conversion ≤ PSA conversion)
- $H_1$: $P_{\text{ad}} > P_{\text{psa}}$ (Ad conversion > PSA conversion)

Used `statsmodels.stats.proportion.proportions_ztest` with `alternative='larger'` to test if the ad group's conversion rate is *statistically significantly* higher.

### 5. Ad Frequency Binning & Chi-Square Test
- Binned users by number of ads seen: `[1–5, 6–15, 16–30, 31–100, 101–200, 201–300, 301–2065]`
- Identified which bin drove the **highest total conversions**
- Ran a **Chi-Square test of independence** to confirm whether ad frequency has a statistically significant relationship with conversion

**Hypotheses:**
- $H_0$: No relationship between ad frequency bins and conversion
- $H_1$: Ad frequency significantly impacts conversion

### 6. Hourly Conversion Analysis & Golden Hour Detection
- Computed conversion rates by **hour of the day (0–23)**
- Identified peak conversion windows using a line plot with annotated golden hour
- Confirmed statistical significance of hour-based differences using a second **Chi-Square test**
- Recommended **bid prioritization** for the highest-performing hours: **4 PM and 8 PM**

### 7. Reliability Check — 95% Confidence Intervals by Day
- Computed **standard error** and **95% confidence intervals** for each day's conversion rate
- Visualized with **error bar plots** to assess the stability and reliability of day-level insights

---

## 📈 Key Results

| Metric | Value |
|--------|-------|
| Ad Group Conversion Rate | Higher than PSA (statistically confirmed) |
| PSA Group Conversion Rate | Baseline |
| Lift | Statistically significant uplift |
| Z-Test Result | **Reject H₀** — Ad works better |
| Best Ad Frequency Bin | **31–100 ads** |
| Chi-Square (Frequency) | **Significant** — frequency matters |
| Peak Conversion Hours | **4 PM and 8 PM** |
| Best Traffic + Conversion Window | **2 PM – 5 PM** |
| Chi-Square (Hour) | **Significant** — time-of-day matters |

---

## 💡 Business Recommendations

1. **Run ads — they work.** The lift over PSA is statistically significant, not random.
2. **Optimal frequency sweet spot:** Target users in the **31–100 ads** range; overexposure beyond 300 shows diminishing returns.
3. **Bid aggressively during golden hours:** Prioritize **4 PM** and **8 PM** slots for maximum ROI.
4. **High-value traffic window:** The **2 PM – 5 PM** block delivers both high volume and strong conversion — an ideal target for campaign scheduling.
5. **Day-level confidence is high:** The error bar analysis confirms day-based conversion differences are stable and not noise-driven.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data manipulation and groupby aggregations |
| `numpy` | Numerical computation (confidence intervals, SE) |
| `matplotlib` | Bar charts, error bar plots |
| `seaborn` | Line plots, dual-axis visualizations |
| `statsmodels` | Z-test for proportions |
| `scipy.stats` | Chi-Square test of independence |

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/ab-testing-analysis.git
cd ab-testing-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn statsmodels scipy

# Launch the notebook
jupyter notebook ztest_propations_and_chi2_test.ipynb
```

> **Note:** Update the dataset path in the notebook to match your local file location before running.

---

## 📂 Repository Structure

```
ab-testing-analysis/
│
├── ztest_propations_and_chi2_test.ipynb   # Main analysis notebook
├── README.md                              # Project documentation
└── data/
    └── marketing_AB.csv                   # Dataset (add locally)
```

---

## 👤 Author

**Mahesh**
- Passionate about turning raw data into actionable business decisions
- Focused on statistical rigor and clear, visual storytelling

---

## 📌 Tags

`A/B Testing` `Hypothesis Testing` `Z-Test` `Chi-Square` `Marketing Analytics` `Conversion Rate Optimization` `Python` `Statistics` `Data Science`
