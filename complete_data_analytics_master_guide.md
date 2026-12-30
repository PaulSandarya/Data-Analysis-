# The Complete Data Analytics Master Guide
**From Foundational Theory to Production-Ready Practical Execution**

---

## Table of Contents
1. **Page 1:** Introduction to Data Analytics & The Analytical Spectrum
2. **Page 2:** The Data Analytics Lifecycle (CRISP-DM & Agile Analytics)
3. **Page 3:** Data Types, Scales of Measurement & Data Structures
4. **Page 4:** Descriptive Statistics I — Measures of Central Tendency
5. **Page 5:** Descriptive Statistics II — Measures of Dispersion & Shape
6. **Page 6:** Probability Theory Basics for Analysts
7. **Page 7:** Key Probability Distributions (Normal, Binomial, Poisson)
8. **Page 8:** Sampling, Central Limit Theorem & Confidence Intervals
9. **Page 9:** Hypothesis Testing Fundamentals ($H_0, H_1, p$-values, Errors)
10. **Page 10:** Common Statistical Tests ($t$-test, ANOVA, $\chi^2$)
11. **Page 11:** Correlation, Covariance & Causation Fallacies
12. **Page 12:** Data Acquisition, Databases & Warehousing Concepts (OLTP vs OLAP)
13. **Page 13:** SQL Fundamentals I — Querying, Filtering & Aggregations
14. **Page 14:** SQL Fundamentals II — Joins, Set Operations & Subqueries
15. **Page 15:** Advanced SQL — CTEs & Window Functions
16. **Page 16:** Data Cleaning & Wrangling Theory (Missingness & Outliers)
17. **Page 17:** Python for Data Analytics — Environment & NumPy Basics
18. **Page 18:** Pandas I — Series, DataFrames, Indexing & Filtering
19. **Page 19:** Pandas II — GroupBy, Aggregations, Merging & Reshaping
20. **Page 20:** Practical Data Cleaning Pipeline in Python
21. **Page 21:** Exploratory Data Analysis (EDA) Framework
22. **Page 22:** Data Visualization Theory & Principles (Tufte & Gestalt)
23. **Page 23:** Choosing the Right Chart & Avoiding Misleading Visuals
24. **Page 24:** Practical Visualization in Python (`matplotlib` & `seaborn`)
25. **Page 25:** Business Intelligence (BI), KPIs, Metrics & Dashboard Design
26. **Page 26:** Experimentation & A/B Testing End-to-End
27. **Page 27:** Regression Analysis for Analytics (Linear & Logistic)
28. **Page 28:** Time Series Analysis Basics (Trend, Seasonality, Moving Averages)
29. **Page 29:** Storytelling with Data & Stakeholder Communication
30. **Page 30:** End-to-End Capstone Project — E-Commerce Churn & Revenue Analysis

---

## Page 1: Introduction to Data Analytics & The Analytical Spectrum

### Theory
**Data Analytics** is the systematic computational analysis of data or statistics to discover meaningful patterns, draw conclusions, and support decision-making.

Organizations mature across four distinct types of analytics, often visualized as the **Gartner Analytics Ascendancy Model**:

| Level | Type | Core Question | Example | Typical Tools |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Descriptive** | *What happened?* | Monthly revenue dropped by $8\%$. | SQL, Excel, Power BI, Tableau |
| 2 | **Diagnostic** | *Why did it happen?* | Revenue dropped in the West region due to a checkout bug on mobile. | SQL, Python, Drill-down BI |
| 3 | **Predictive** | *What will happen?* | There is a $72\%$ probability this customer will churn next month. | Python (`scikit-learn`), R |
| 4 | **Prescriptive** | *How can we make it happen?* | Offer a $15\%$ retention discount to high-value customers with churn risk $> 65\%$. | Optimization solvers, RL, A/B testing |

### Data Roles Distinguished
* **Data Analyst:** Focuses on descriptive and diagnostic analytics, BI dashboards, KPI tracking, and ad-hoc business questions.
* **Data Engineer:** Builds and maintains data pipelines, ETL/ELT infrastructure, and data warehouses.
* **Data Scientist:** Builds predictive/prescriptive statistical models and machine learning algorithms.
* **Analytics Engineer:** Bridges data engineering and analytics (e.g., modeling clean tables in `dbt`).

---

## Page 2: The Data Analytics Lifecycle

### Theory: CRISP-DM Adapted for Analytics
The **Cross-Industry Standard Process for Data Mining (CRISP-DM)** provides a structured workflow so analysts do not jump straight into coding without understanding the business problem.

1. **Business Understanding:** Define the objective, success metrics (KPIs), and constraints.
2. **Data Understanding:** Identify data sources, collect initial data, and check quality.
3. **Data Preparation:** Clean, transform, join, and format data into an analytical dataset (often $60\text{--}80\%$ of project time).
4. **Modeling / Analysis:** Run statistical tests, segmentations, cohort analyses, or regressions.
5. **Evaluation:** Validate findings against business logic, check for bias or confounders.
6. **Deployment / Action:** Deliver insights via dashboards, presentations, or automated alerts.

### Practical Framework: Scoping a Request
Before pulling data, always fill out this 4-line brief:
* **Decision:** What action will change based on this analysis?
* **Metric:** How do we measure success (e.g., Conversion Rate, ARPU)?
* **Scope:** Time window, geography, and user segments.
* **Deliverable:** One-off slide deck, SQL view, or automated dashboard?

---

## Page 3: Data Types, Scales of Measurement & Data Structures

### Theory: Stevens' Scales of Measurement
Understanding the scale of a variable dictates which math and charts are valid.

| Scale | Definition | Operations Allowed | Example |
| :--- | :--- | :--- | :--- |
| **Nominal** | Categories with no inherent order | $=$, $\neq$, Mode | Country, Device Type |
| **Ordinal** | Categories with a meaningful order, unequal gaps | $<$, $>$, Median | Survey rating (`Low`, `Med`, `High`) |
| **Interval** | Ordered, equal gaps, arbitrary zero | $+$, $-$, Mean | Temperature ($^\circ\text{C}$) |
| **Ratio** | Ordered, equal gaps, true zero | $+$, $-$, $\times$, $\div$ | Revenue, Age, Session Duration |

### Data Structures
* **Structured Data:** Tabular rows and columns with a fixed schema (e.g., PostgreSQL, CSV, Excel).
* **Semi-Structured Data:** Hierarchical with self-describing tags/keys (e.g., JSON, XML, Parquet).
* **Unstructured Data:** No predefined data model (e.g., free text, images, audio, server logs).

---

## Page 4: Descriptive Statistics I — Measures of Central Tendency

### Theory
Central tendency summarizes a dataset with a single representative value.

* **Mean ($\bar{x}$ or $\mu$):** The arithmetic average. Sensitive to outliers.
  $$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$
* **Median:** The middle value ($50\text{th}$ percentile) when data is sorted. Robust to outliers. Always prefer median for skewed metrics like income or house prices.
* **Mode:** The most frequently occurring value. Useful for nominal/categorical data.
* **Weighted Mean:** Used when combining averages across groups of different sizes (avoiding Simpson's Paradox).
  $$\bar{x}_w = \frac{\sum_{i=1}^{n} w_i x_i}{\sum_{i=1}^{n} w_i}$$

### Practical Python Example
```python
import numpy as np
from scipy import stats

revenues = [12, 15, 14, 15, 18, 16, 15, 250]  # Note the outlier: 250
print(f"Mean:   {np.mean(revenues):.2f}")    # 44.38 (misleadingly high!)
print(f"Median: {np.median(revenues):.2f}")  # 15.00 (representative)
print(f"Mode:   {stats.mode(revenues, keepdims=True).mode[0]}")  # 15
```

---

## Page 5: Descriptive Statistics II — Measures of Dispersion & Shape

### Theory
Knowing the center is not enough; you must measure how spread out the data is.

* **Range:** $\max(x) - \min(x)$. Heavily affected by extremes.
* **Variance ($s^2$):** Average squared deviation from the mean (using Bessel's correction $n-1$ for samples).
  $$s^2 = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2$$
* **Standard Deviation ($s$):** Square root of variance; expressed in the same units as the data.
  $$s = \sqrt{s^2}$$
* **Interquartile Range (IQR):** $Q_3 - Q_1$ (the spread of the middle $50\%$ of data). Robust to outliers.
* **Skewness:** Measures asymmetry.
  * Right-skewed (positive): Tail extends right ($\text{Mean} > \text{Median}$).
  * Left-skewed (negative): Tail extends left ($\text{Mean} < \text{Median}$).
* **Kurtosis:** Measures "tailedness" (propensity for extreme outliers).

---

## Page 6: Probability Theory Basics for Analysts

### Theory
* **Probability of Event $A$:** $P(A) = \frac{\text{Favorable Outcomes}}{\text{Total Outcomes}}$, where $0 \le P(A) \le 1$.
* **Complement Rule:** $P(A') = 1 - P(A)$.
* **Addition Rule:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$.
* **Conditional Probability:** Probability of $A$ given $B$ has occurred:
  $$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$
* **Bayes' Theorem:** Updates prior belief when new evidence arrives:
  $$P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$$

### Practical Example: False Positive Paradox
Suppose $1\%$ of transactions are fraudulent ($P(F) = 0.01$). A fraud detector catches $99\%$ of true fraud ($P(+ \mid F) = 0.99$) and flags $5\%$ of legitimate transactions ($P(+ \mid \neg F) = 0.05$). If a transaction is flagged, what is the chance it is actually fraud?

$$P(F \mid +) = \frac{0.99 \times 0.01}{(0.99 \times 0.01) + (0.05 \times 0.99)} = \frac{0.0099}{0.0594} \approx 16.7\%$$

Even with a "$99\%$ accurate" model, low base rates mean most alerts are false positives!

---

## Page 7: Key Probability Distributions

### 1. Normal (Gaussian) Distribution
Continuous, symmetric bell curve defined by mean $\mu$ and standard deviation $\sigma$.
* **Empirical Rule (68-95-99.7):**
  * $\approx 68\%$ of values lie within $\mu \pm 1\sigma$
  * $\approx 95\%$ lie within $\mu \pm 2\sigma$
  * $\approx 99.7\%$ lie within $\mu \pm 3\sigma$
* **Z-Score:** Standardizes any value to the standard normal distribution ($\mu=0, \sigma=1$):
  $$z = \frac{x - \mu}{\sigma}$$

### 2. Binomial Distribution
Discrete distribution modeling the number of successes $k$ in $n$ independent trials with probability $p$ (e.g., clicks, conversions):
$$P(X = k) = \binom{n}{k} p^k (1-p)^{n-k}$$

### 3. Poisson Distribution
Discrete distribution modeling the number of events occurring in a fixed interval of time or space given average rate $\lambda$ (e.g., support tickets per hour):
$$P(X = k) = \frac{\lambda^k e^{-\lambda}}{k!}$$

---

## Page 8: Sampling, Central Limit Theorem & Confidence Intervals

### Theory
* **Central Limit Theorem (CLT):** Regardless of the population's original distribution, the distribution of sample means approaches a normal distribution as sample size $n$ increases (typically $n \ge 30$).
* **Standard Error (SE):** The standard deviation of the sample mean:
  $$SE = \frac{s}{\sqrt{n}}$$
* **Confidence Interval (CI):** A range likely to contain the true population parameter. For a $95\%$ CI:
  $$CI_{95\%} = \bar{x} \pm 1.96 \cdot \frac{s}{\sqrt{n}}$$

### Common Sampling Biases
* **Selection Bias:** Sample is not representative of the population.
* **Survivorship Bias:** Analyzing only entities that "survived" a process (e.g., only surveying active users, ignoring churned ones).
* **Self-Selection Bias:** Respondents choose whether to participate.

---

## Page 9: Hypothesis Testing Fundamentals

### Theory
Hypothesis testing provides a formal framework to decide whether an observed difference is real or due to random chance.

1. **Null Hypothesis ($H_0$):** No effect or no difference ($\mu_A = \mu_B$).
2. **Alternative Hypothesis ($H_1$):** There is an effect or difference ($\mu_A \neq \mu_B$).
3. **Significance Level ($\alpha$):** Threshold for rejecting $H_0$ (commonly $\alpha = 0.05$).
4. **$p$-value:** The probability of observing results at least as extreme as yours *assuming $H_0$ is true*.
   * If $p < \alpha$: Reject $H_0$ (statistically significant).
   * If $p \ge \alpha$: Fail to reject $H_0$.

### Decision Error Matrix
| Truth \ Decision | Fail to Reject $H_0$ | Reject $H_0$ |
| :--- | :--- | :--- |
| **$H_0$ is True** | Correct ($1 - \alpha$) | **Type I Error ($\alpha$, False Positive)** |
| **$H_0$ is False** | **Type II Error ($\beta$, False Negative)** | Correct (**Statistical Power = $1 - \beta$**) |

---

## Page 10: Common Statistical Tests

| Goal | Data Types | Test Name | Python Function (`scipy.stats`) |
| :--- | :--- | :--- | :--- |
| Compare mean of 1 group to a constant | 1 Numeric | One-Sample $t$-test | `ttest_1samp()` |
| Compare means of 2 independent groups | 1 Numeric, 1 Binary | Welch's $t$-test | `ttest_ind(..., equal_var=False)` |
| Compare means of 2 paired groups | 1 Numeric (Before/After) | Paired $t$-test | `ttest_rel()` |
| Compare means of $3+$ groups | 1 Numeric, 1 Categorical | One-Way ANOVA | `f_oneway()` |
| Test association between 2 categories | 2 Categorical | Chi-Square ($\chi^2$) Test | `chi2_contingency()` |
| Non-parametric alternative to 2-group $t$-test | Skewed Numeric | Mann-Whitney U Test | `mannwhitneyu()` |

### Practical Example
```python
from scipy import stats

group_a = [12.1, 11.8, 13.4, 12.9, 11.5]
group_b = [14.2, 13.9, 15.1, 14.5, 13.8]

t_stat, p_val = stats.ttest_ind(group_a, group_b, equal_var=False)
print(f"t-statistic: {t_stat:.3f}, p-value: {p_val:.5f}")
```

---

## Page 11: Correlation, Covariance & Causation Fallacies

### Theory
* **Covariance:** Measures directional relationship between two variables, but its magnitude depends on units.
* **Pearson Correlation ($r$):** Standardized linear correlation between $-1$ and $+1$:
  $$r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}$$
* **Spearman Rank Correlation ($\rho$):** Measures monotonic (rank-based) relationships; handles non-linear curves and outliers well.

### Key Fallacies to Guard Against
* **Correlation $\neq$ Causation:** Ice cream sales and drowning incidents correlate strongly because of a **confounding variable** (summer heat).
* **Reverse Causality:** Assuming $X \to Y$ when actually $Y \to X$.
* **Simpson's Paradox:** A trend appears in multiple groups but reverses when the groups are combined. Always check segment-level breakdowns!

---

## Page 12: Data Acquisition, Databases & Warehousing Concepts

### OLTP vs. OLAP
| Feature | OLTP (Transactional) | OLAP (Analytical) |
| :--- | :--- | :--- |
| **Purpose** | Run day-to-day app operations | Reporting, BI, heavy analytics |
| **Operations** | Many small `INSERT`/`UPDATE` | Large `SELECT` scans & aggregations |
| **Schema** | Normalized (3NF) to reduce redundancy | Denormalized (Star / Snowflake Schema) |
| **Examples** | PostgreSQL, MySQL, Oracle | Snowflake, BigQuery, Redshift |

### Star Schema
* **Fact Table:** Quantitative metrics/events at a specific grain (e.g., `fact_orders`: `order_id`, `date_id`, `customer_id`, `amount`).
* **Dimension Tables:** Descriptive attributes for filtering/grouping (e.g., `dim_customer`, `dim_product`, `dim_date`).

---

## Page 13: SQL Fundamentals I — Querying, Filtering & Aggregations

### Logical Order of SQL Execution
You *write* SQL starting with `SELECT`, but the engine *executes* it in this order:
1. `FROM` / `JOIN`
2. `WHERE` (filters individual rows)
3. `GROUP BY` (collapses rows into groups)
4. `HAVING` (filters aggregated groups)
5. `SELECT` (computes expressions & aliases)
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT` / `OFFSET`

### Practical Query
```sql
SELECT
    region,
    COUNT(DISTINCT customer_id) AS unique_customers,
    COUNT(order_id)             AS total_orders,
    SUM(order_amount)           AS gross_revenue,
    ROUND(AVG(order_amount), 2) AS avg_order_value
FROM orders
WHERE order_date >= '2026-01-01'
  AND status = 'completed'
GROUP BY region
HAVING COUNT(order_id) >= 100
ORDER BY gross_revenue DESC
LIMIT 10;
```

---

## Page 14: SQL Fundamentals II — Joins, Set Operations & Subqueries

### Join Types
* `INNER JOIN`: Returns only rows matching in both tables.
* `LEFT JOIN`: Returns all rows from the left table + matching right rows (`NULL` if no match).
* `RIGHT JOIN`: Returns all rows from the right table + matching left rows.
* `FULL OUTER JOIN`: Returns all rows when there is a match in either table.
* `CROSS JOIN`: Cartesian product of both tables.

### Handling NULLs & Conditionals
```sql
SELECT
    u.user_id,
    COALESCE(SUM(o.amount), 0) AS total_spend,
    CASE
        WHEN COALESCE(SUM(o.amount), 0) >= 500 THEN 'VIP'
        WHEN COALESCE(SUM(o.amount), 0) > 0    THEN 'Active'
        ELSE 'Non-Buyer'
    END AS customer_tier
FROM users u
LEFT JOIN orders o
    ON u.user_id = o.user_id
    AND o.status = 'completed'
GROUP BY u.user_id;
```
*(Pro tip: Placing `o.status = 'completed'` inside the `ON` clause preserves non-buyers in a `LEFT JOIN`.)*

---

## Page 15: Advanced SQL — CTEs & Window Functions

### Common Table Expressions (CTEs)
CTEs make complex queries modular, readable, and easier to debug.

### Window Functions
Unlike `GROUP BY`, window functions calculate aggregates across related rows *without collapsing* the rows.
Syntax: `FUNCTION() OVER (PARTITION BY col ORDER BY col ROWS BETWEEN ...)`

* **Ranking:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`
* **Offset:** `LAG()`, `LEAD()` (ideal for Month-over-Month growth!)
* **Aggregates:** `SUM() OVER (...)`, `AVG() OVER (...)` (running totals & rolling averages)

### Practical Query: MoM Revenue Growth & Top 3 Products per Category
```sql
WITH monthly_rev AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY 1
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_month_rev,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
        / NULLIF(LAG(revenue) OVER (ORDER BY month), 0),
        2
    ) AS mom_growth_pct
FROM monthly_rev
ORDER BY month;
```

---

## Page 16: Data Cleaning & Wrangling Theory

### Types of Missing Data (Rubin's Taxonomy)
1. **MCAR (Missing Completely at Random):** Missingness has zero relation to any variable.
2. **MAR (Missing at Random):** Missingness depends on observed variables (e.g., older users less likely to fill out a digital form).
3. **MNAR (Missing Not at Random):** Missingness depends on the unobserved value itself (e.g., high earners hiding income).

### Outlier Detection Methods
* **IQR Method:** Flag values outside $[Q_1 - 1.5 \cdot IQR,\ Q_3 + 1.5 \cdot IQR]$.
* **Z-Score Method:** Flag values where $|z| > 3$ (best for roughly normal data).

### Handling Strategies
* **Drop:** Only if missingness is tiny ($< 5\%$) and MCAR.
* **Impute:** Fill numeric with median (skewed) or mean (normal); categorical with mode or `'Unknown'`.
* **Flag:** Create a binary indicator column `is_missing` when missingness carries signal.

---

## Page 17: Python for Data Analytics — Environment & NumPy Basics

### Essential Stack
* `numpy`: Fast vectorized numerical arrays.
* `pandas`: Tabular data manipulation (`DataFrame`).
* `matplotlib` / `seaborn`: Static visualizations.
* `scipy` / `statsmodels`: Statistical tests & regression.
* `scikit-learn`: Predictive modeling & preprocessing.

### NumPy Vectorization
Vectorized operations run in C under the hood and are orders of magnitude faster than Python `for` loops.
```python
import numpy as np

prices = np.array([10.0, 25.0, 40.0, 15.0])
tax_rate = 0.18
totals = prices * (1 + tax_rate)  # Vectorized!
print(totals)
print(np.where(totals > 25, "High", "Low"))
```

---

## Page 18: Pandas I — Series, DataFrames, Indexing & Filtering

```python
import pandas as pd

df = pd.read_csv("sales_data.csv", parse_dates=["order_date"])

# Quick inspection
df.shape
df.info()
df.describe(include="all")
df.isna().sum()

# Selection: .loc (label-based) vs .iloc (position-based)
subset = df.loc[
    (df["region"] == "South") & (df["amount"] > 100),
    ["order_id", "customer_id", "amount"]
]
```
*Always use `&` (and), `|` (or), `~` (not) with parentheses for boolean filtering in Pandas.*

---

## Page 19: Pandas II — GroupBy, Aggregations, Merging & Reshaping

```python
# Named aggregations with groupby
summary = df.groupby("region", as_index=False).agg(
    orders=("order_id", "nunique"),
    revenue=("amount", "sum"),
    avg_order=("amount", "mean")
)

# Merging tables
full_df = pd.merge(df, customers_df, on="customer_id", how="left")

# Pivot table (Long -> Wide)
pivot = pd.pivot_table(
    full_df,
    index="region",
    columns="segment",
    values="amount",
    aggfunc="sum",
    fill_value=0
)

# Melt (Wide -> Long)
long_df = pivot.reset_index().melt(id_vars="region", var_name="segment", value_name="revenue")
```

---

## Page 20: Practical Data Cleaning Pipeline in Python

```python
def clean_orders(df: pd.DataFrame) -> pd.DataFrame:
    df = df.copy()
    # 1. Standardize column names
    df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")

    # 2. Remove exact duplicates
    df = df.drop_duplicates(subset=["order_id"])

    # 3. Clean strings
    df["region"] = df["region"].str.strip().str.title().fillna("Unknown")

    # 4. Fix data types & handle invalid numeric values
    df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
    df = df[df["amount"] >= 0]  # Drop negative erroneous amounts
    df["amount"] = df["amount"].fillna(df["amount"].median())

    # 5. Feature engineering
    df["order_month"] = df["order_date"].dt.to_period("M").astype(str)
    return df
```

---

## Page 21: Exploratory Data Analysis (EDA) Framework

Follow a disciplined 3-step EDA checklist before modeling:

1. **Univariate Analysis (1 variable):**
   * Numeric: Histogram, boxplot, skewness, zeros, min/max.
   * Categorical: Value counts, rare categories, cardinality.
2. **Bivariate Analysis (2 variables):**
   * Numeric vs Numeric: Scatter plot, Pearson/Spearman correlation.
   * Categorical vs Numeric: Grouped boxplots/violin plots, mean vs median by group.
   * Categorical vs Categorical: Cross-tabulation (`pd.crosstab`), stacked bar chart.
3. **Multivariate Analysis ($3+$ variables):**
   * Correlation matrix heatmap, pair plots, faceted small multiples.

---

## Page 22: Data Visualization Theory & Principles

### Edward Tufte's Principles
* **Maximize Data-Ink Ratio:** Remove unnecessary borders, heavy gridlines, 3D effects, and redundant legends.
* **Lie Factor:** Ensure the visual size of an effect strictly matches the numeric size of the effect.

### Gestalt Principles of Visual Perception
* **Proximity:** Items placed close together are perceived as a group.
* **Similarity:** Items sharing color/shape are perceived as related.
* **Enclosure:** Boxes/shading draw the eye to key takeaways.
* **Pre-attentive Attributes:** Use **one highlight color** (e.g., teal/orange) against muted greys to direct attention instantly.

---

## Page 23: Choosing the Right Chart & Avoiding Misleading Visuals

| Communication Goal | Best Chart | Avoid |
| :--- | :--- | :--- |
| **Comparison across categories** | Horizontal bar chart (sorted) | Pie charts with $> 4$ slices |
| **Trend over time** | Line chart | Bar chart with too many dates |
| **Distribution of 1 variable** | Histogram, Boxplot | Summary mean bar chart alone |
| **Relationship of 2 numeric variables** | Scatter plot | Dual-axis charts without caution |
| **Part-to-whole** | Stacked bar (100%) or Donut ($\le 4$ slices) | 3D pie charts |

### Visual Pitfalls
* **Truncating the Y-axis on a bar chart:** Always start bar charts at $0$.
* **Cherry-picking date ranges:** Show enough historical context to prove the trend isn't seasonal noise.

---

## Page 24: Practical Visualization in Python

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")
fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))

# 1. Revenue by Region (Sorted Bar Chart)
order = df.groupby("region")["amount"].sum().sort_values(ascending=False).index
sns.barplot(data=df, x="amount", y="region", estimator="sum", order=order,
            color="#2b6cb0", errorbar=None, ax=axes[0])
axes[0].set_title("Total Revenue by Region", fontweight="bold")
axes[0].set_xlabel("Revenue ($)")
axes[0].set_ylabel("")

# 2. Distribution of Order Amounts (Histogram)
sns.histplot(df["amount"], bins=30, kde=True, color="#319795", ax=axes[1])
axes[1].set_title("Order Amount Distribution", fontweight="bold")

sns.despine()
plt.tight_layout()
plt.show()
```

---

## Page 25: Business Intelligence, KPIs, Metrics & Dashboard Design

### Designing Good KPIs (North Star + Guardrails)
* **North Star Metric:** Single metric capturing core customer value (e.g., *Weekly Active Paying Users*).
* **Leading Indicators:** Early predictors you can influence quickly (e.g., *Day-1 Onboarding Completion*).
* **Lagging Indicators:** Outcome metrics (e.g., *Monthly Churn Rate*, *Net Revenue Retention*).
* **Guardrail Metrics:** Ensure optimizing one metric doesn't break another (e.g., push notifications lift clicks, guardrail = unsubscribe rate).

### The 5-Second Dashboard Rule
An executive should understand the main takeaway within 5 seconds:
* **Top row:** 3–5 KPI summary cards with target comparisons / deltas (`+4.2% MoM`).
* **Middle row:** Primary trend and key segment breakdowns.
* **Bottom row:** Granular detail table for drill-down investigation.

---

## Page 26: Experimentation & A/B Testing End-to-End

### Workflow
1. **Hypothesis:** "Changing the checkout CTA from *Continue* to *Complete Order* will increase conversion by $1.5\%$."
2. **Choose Metrics:** Primary (Conversion Rate), Guardrail (Page Load Time, Refund Rate).
3. **Sample Size & MDE:** Calculate required sample size using baseline rate $p_0$, Minimum Detectable Effect ($\text{MDE}$), $\alpha = 0.05$, and Power $= 0.80$.
4. **Randomization & Sanity Checks:** Verify **Sample Ratio Mismatch (SRM)** using a $\chi^2$ test (if 50/50 split results in 52/48, the experiment has a logging bug!).
5. **Analyze:** Compute lift, $p$-value, and $95\%$ confidence interval.
6. **Avoid Peeking:** Stopping a test early the moment $p < 0.05$ drastically inflates Type I error rates.

---

## Page 27: Regression Analysis for Analytics

### Simple & Multiple Linear Regression
Models a continuous outcome $Y$ as a linear function of predictors $X_1, \dots, X_p$:
$$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \beta_p X_p + \epsilon$$

* **Key Diagnostic:** Adjusted $R^2$ (variance explained), $p$-values of coefficients, residual normality, and multicollinearity (VIF).

### Logistic Regression
Models a binary outcome ($0$ or $1$, such as churn/no-churn) via the sigmoid function:
$$P(Y=1 \mid X) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p)}}$$

### Practical Python (`statsmodels`)
```python
import statsmodels.formula.api as smf

model = smf.ols("revenue ~ marketing_spend + C(region)", data=df).fit()
print(model.summary())
```

---

## Page 28: Time Series Analysis Basics

### Decomposition
Any time series $Y_t$ can be decomposed into:
* **Trend ($T_t$):** Long-term upward or downward direction.
* **Seasonality ($S_t$):** Repeating calendar pattern (weekly, monthly, annual).
* **Residual / Noise ($R_t$):** Irregular random fluctuations.

Additive model: $Y_t = T_t + S_t + R_t$
Multiplicative model: $Y_t = T_t \times S_t \times R_t$

### Moving Averages & YoY Comparisons
```python
daily["ma_7d"] = daily["revenue"].rolling(window=7).mean()
daily["ma_28d"] = daily["revenue"].rolling(window=28).mean()
```
*Always compare seasonal businesses **Year-over-Year (YoY)** rather than just Month-over-Month (MoM).*

---

## Page 29: Storytelling with Data & Stakeholder Communication

### The Pyramid Principle (BLUF: Bottom Line Up Front)
Executives do not want a chronological diary of every SQL query you ran. Lead with the answer:
1. **Recommendation / Headline:** "Shift $20\%$ of paid search budget to Email Retention to recover $\$140\text{K}$/quarter."
2. **Supporting Insights (3 bullets):** Key evidence, quantified impact, and confidence level.
3. **Methodology & Appendix:** Assumptions, SQL logic, caveats, and statistical tests.

### Action Titles on Slides
* **Weak title:** "Q3 Churn Rate by Plan"
* **Action title:** "Basic Plan churn rose $3.4\%$ in Q3, driving $70\%$ of lost MRR."

---

## Page 30: End-to-End Capstone Project — E-Commerce Churn & Revenue Analysis

### Scenario
An e-commerce company reports flat revenue despite rising ad spend. You are asked to diagnose the issue and recommend actions.

### Execution Blueprint
1. **Define Metrics:** Track `Monthly Active Customers`, `Repeat Purchase Rate`, `Average Order Value (AOV)`, and `CAC`.
2. **SQL Extraction:** Join `orders`, `customers`, and `marketing_spend` to build a customer-month cohort table.
3. **Cohort Retention Analysis:** Measure % of customers acquired in Month $0$ who purchase again in Months $1, 2, 3, \dots$.
4. **Python Diagnostics:**
   * Check for outliers/returns skewing AOV.
   * Run a Welch's $t$-test comparing shipping delay times for retained vs. churned customers.
   * Fit a quick logistic regression to identify top churn drivers (e.g., `delivery_days > 5`, `support_tickets >= 2`).
5. **Visual Summary:** Build a 1-page dashboard:
   * Top row: MRR, Churn Rate, LTV:CAC Ratio.
   * Middle: Cohort Retention Heatmap + Channel Acquisition Cost vs. LTV.
   * Bottom: Top 3 actionable recommendations with projected dollar impact.

### Final Checklist for Every Analytics Project
- [ ] Business question and decision owner clearly defined.
- [ ] Data quality checked (duplicates, nulls, outliers, join fan-outs).
- [ ] Metrics validated against source-of-truth financial dashboards.
- [ ] Visualizations follow clean design principles (zero clutter, honest axes).
- [ ] Recommendations are quantified, prioritized, and actionable.