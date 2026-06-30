# School Intervention Analysis
**Suchita Hothur** | Harris Technical Assessment

## To view the main results, please navigate to Hothur_Memo.pdf

Panel data from 100 schools was analysed to estimate the causal effects of three educational interventions on student test scores to provide budget policy recommendations.

---

## Approach

1. **Visualised** test score trends over 2016–2025 across all schools (Fig 1) and by treatment group (Fig 2). Most schools showed a sharp increase in test scores post-2019, with random variation pre-intervention.
2. Conducted a **Simple Difference-in-Differences (DiD)** analysis.
3. Conducted an **Interrupted Time Series (ITS) regression** with fixed effects.
4. Compared **mean cost per student** by intervention type to inform policy recommendations.

---

## Models

### Simple DiD
Calculated mean test scores pre- and post-treatment per school, took their difference, and grouped by intervention type. Each group was compared against the no-treatment baseline.

### Interrupted Time Series (OLS with Fixed Effects)
Built an ITS model with:
- Time covariate (0–9)
- Binary treatment indicator (pre/post)
- Time-since-intervention variable
- Single, two-way, and three-way interaction terms
- School-level fixed effects

**Model specification:**

```
test_score = β0 + β1·time + indicator_post × [β2·books + β3·training + β4·lunch
           + β5·(books·training) + β6·(books·lunch) + β7·(training·lunch)
           + β8·(books·training·lunch)] + αi + εit
```

---

## Findings

### DiD Results (Mean score difference, highest to lowest)

| Intervention         | Mean Diff |
|----------------------|-----------|
| Books + Training + Lunch | 16.54 |
| Training + Lunch     | 10.51     |
| Books + Training     | 10.44     |
| Books + Lunch        | 9.07      |
| Books                | 6.94      |
| Training             | 6.95      |
| None                 | 5.40      |
| Lunch                | 5.27      |

### ITS Regression Results (R² = 0.713)

| Variable              | Estimate | Std Error | t-value | p-value    | Significance |
|-----------------------|----------|-----------|---------|------------|--------------|
| time                  | 0.834    | 0.092     | 9.07    | < 2.2e-16  | ***          |
| books                 | 2.327    | 0.796     | 2.92    | 0.003      | **           |
| training              | 2.393    | 1.029     | 2.33    | 0.021      | *            |
| lunch                 | 1.160    | 0.498     | 2.33    | 0.021      | *            |
| books × training      | 1.178    | 1.877     | 0.63    | 0.530      |              |
| books × lunch         | 1.743    | 0.873     | 1.99    | 0.046      | *            |
| training × lunch      | 2.375    | 1.174     | 2.02    | 0.043      | *            |
| books × training × lunch | 1.605 | 3.809   | 0.42    | 0.735      |              |

The within R² was 0.4; overall model fit was moderate to strong.

---

## Assumptions

**Simple DiD:**
- Parallel pre-treatment trends across groups
- No major external events during the study period
- Stable school populations
- Confounders affect all groups equally

**ITS Regression:**
- Stable pre-treatment test score trends
- No major external events
- Model accounts for time variation and post-treatment shifts
- Homoscedastic errors with no correlation to predictors
- No multicollinearity among predictors

---

## Policy Recommendations

### Cost per student by intervention

| Intervention | Cost per Student |
|--------------|-----------------|
| Books (B)    | $50             |
| Lunch (L)    | $75             |
| Training (T) | $100            |
| Books + Lunch | $125           |
| Books + Training | $150        |
| Training + Lunch | $175        |
| All Three (BTL) | $225         |

### Budget tiers

| Budget | Recommendation |
|--------|---------------|
| **Low** (< $75/student) | Books only |
| **Medium** ($76–$150/student) | Books + Training |
| **High** (> $150/student) | All three (Books + Training + Lunch); if closer to $150, use Training + Lunch |

---

## Way Forward

- Cluster intervention effects by school fixed effects and investigate underlying causes (e.g. schools in high-poverty areas may benefit more from lunch programmes)
- Mathematically verify model assumptions
- Use AIC, BIC, Lasso, or Ridge regression to refine model specification
- Identify and remove outliers for more consistent results
