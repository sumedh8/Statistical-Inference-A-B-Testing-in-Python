## Statistical Scope & Assumptions

| Module | Method | Libraries | Key Caveat / Check |
| :--- | :--- | :--- | :--- |
| Z-Tests | 1-sample & 2-sample Z | `numpy`, `scipy.stats`, `statsmodels` | Assumes known population $\sigma$ and approximate normality |
| A/B Session Test | Independent T-test (A vs. B) | `scipy.stats.ttest_ind` | Verify variance equality (consider Welch's T-test if unequal) |
| Marketing Association | Chi-Square contingency | `pandas.crosstab`, `scipy.stats.chi2_contingency` | Requires expected cell counts sufficiently large |
| Revenue & Orders CI | 95% t-interval & ME | `numpy`, `scipy.stats.t` | Uses sample `ddof=1`; synthetic data reproduces schema only |
```[cite: 1, 2, 3]

If you want to keep it tight, adding just the **Results Summary Table** and **Assumptions & Caveats** is usually enough for a portfolio repo.
