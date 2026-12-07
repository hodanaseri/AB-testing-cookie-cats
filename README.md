# Cookie Cats A/B Testing Analysis

## Project Overview

This project analyzes an A/B test conducted on the mobile game **Cookie Cats** to investigate whether moving the in-game gate from level 30 to level 40 affects player engagement and retention.

The analysis uses Python and statistical methods to compare the control and treatment groups and evaluate the potential impact of the change on product performance.

## Business Question

Does moving the game gate from level 30 to level 40 improve player retention and engagement?

- **Control Group:** `gate_30`
- **Treatment Group:** `gate_40`

## Dataset

The dataset contains 90,189 players and the following variables:

| Feature | Description |
|---|---|
| `userid` | Unique player identifier |
| `version` | Experimental group |
| `sum_gamerounds` | Number of game rounds played |
| `retention_1` | Whether the player returned after one day |
| `retention_7` | Whether the player returned after seven days |

**Data source:** [Cookie Cats A/B Testing Dataset – Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

Download the dataset and place `cookie_cats.csv` in the `data/` directory.

## Tools & Libraries

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Analysis Workflow

1. Data loading and initial inspection
2. Data quality checks and exploratory data analysis (EDA)
3. Experimental group allocation analysis
4. Retention rate comparison (Day 1 and Day 7)
5. Two-proportion Z-tests
6. Confidence interval estimation
7. Effect size calculation (Cohen's h)
8. Game rounds distribution analysis
9. Outlier detection using the IQR method
10. Mann–Whitney U test
11. Statistical power and sample size estimation
12. Experiment validation and business interpretation

## Key Findings

### Retention Analysis

| Metric | Gate 30 | Gate 40 |
|---|---:|---:|
| Day 1 Retention | 44.82% | 44.23% |
| Day 7 Retention | 19.02% | 18.20% |

**Day 1 Retention**
- No statistically significant difference was found between the groups.
- p-value: 0.0744

**Day 7 Retention**
- Gate 30 showed a higher retention rate.
- p-value: 0.00155
- Absolute difference: approximately 0.82 percentage points (in favor of Gate 30).
- 95% confidence interval for the difference (Gate 30 − Gate 40): [0.31%, 1.33%].
- Cohen's h: 0.0211, indicating a very small effect size.

### Game Rounds Analysis

| Metric | Gate 30 | Gate 40 |
|---|---:|---:|
| Mean | 52.46 | 51.30 |
| Median | 17 | 16 |
| Standard Deviation | 256.72 | 103.29 |

The game rounds distribution was highly right-skewed, with extreme observations in both groups.

The Mann–Whitney U test did not show a statistically significant difference at the 5% significance level.

- p-value: 0.05021

### Experiment Validation

The observed group allocation deviated statistically from the expected 50/50 split.

- Chi-square statistic: 6.90
- p-value: 0.00861

This potential Sample Ratio Mismatch (SRM) requires investigation before drawing definitive conclusions about the experiment.

### Statistical Power & Sample Size

Based on the observed Day 7 retention rates:

- Target statistical power: 80%
- Significance level: 5%
- Estimated sample size: approximately 35,357 players per group
- Total estimated sample size: approximately 70,714 players

The calculation assumes equal group allocation and a two-sided test.

## Business Interpretation

The results favor keeping the gate at level 30, as the gate-at-level-40 group showed lower Day 7 retention without a clear improvement in game rounds.

However, the observed effect size was very small. Furthermore, the potential sample ratio mismatch should be investigated before making a definitive product decision.

The findings should therefore be interpreted as evidence favoring the control group, rather than conclusive proof of a causal product impact.
