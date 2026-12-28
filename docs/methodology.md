# Methodology — Statistical Forecasting Model

This document specifies the statistical model behind **Forecast with Facts**, its assumptions, and its current limitations. It complements the strategic narrative in the main [README](../README.md).

---

## 1. Why Multiple Regression?

The Power BI dashboard established that revenue was declining and where it was concentrated, but it could not answer the strategic question: **which operational levers actually move revenue, and by how much?**

Multiple linear regression was chosen because it:
- Quantifies the **marginal effect** of each driver, holding the others constant
- Handles a **categorical structural variable** (Room Class) via class-specific intercepts
- Produces **statistically testable coefficients** (P-values) suitable for investment justification
- Yields a **predictive equation** that can be used in forward-looking simulations

---

## 2. Model Specification

| Element | Detail |
|---|---|
| **Dependent variable** | Revenue (continuous) |
| **Continuous predictors** | Capacity, Average_Rating (standardized per 1 SD) |
| **Categorical predictor** | Room Class — Standard, Elite, Premium, Presidential |
| **Estimation tool** | Minitab |
| **Explanatory power** | R² = 40.4% |

### Regression Equation

    Revenue = Intercept (by Room Class)
            + 77,184 × Capacity (per 1 SD)
            + 21,294 × Average_Rating (per 1 SD)

### Base Revenue (Intercept) by Room Class

| Room Class | Base Revenue |
|---|---|
| Standard | 104,494 |
| Elite | 150,682 |
| Premium | 207,630 |
| Presidential | 250,967 |

---

## 3. Coefficient Interpretation and the Per-SD Caveat

Both continuous coefficients are expressed **per 1 standard deviation (SD) increase**, as labeled on the Minitab output (*"$ per 1 SD increase"*).

- **Capacity (+77,184 / SD):** the largest revenue lever. A one-standard-deviation expansion in capacity is associated with ~$77K more revenue, holding rating and room class constant.
- **Average_Rating (+21,294 / SD):** a smaller but meaningful lever. A one-standard-deviation improvement in guest rating is associated with ~$21K more revenue.

**Why this matters:** interpreting these numbers as "per additional room" or "per additional star point" would be incorrect without rescaling. To convert to raw units, the sample means and standard deviations of Capacity and Average_Rating are required.

---

## 4. Statistical Validity and Limitations

### What is confirmed
- All predictors show **very significant P-values**.
- The model captures directional relationships and a meaningful share of variance, particularly at higher revenue levels.

### What is not yet fully captured
- **R² = 40.4%** — 59.6% of revenue variation is driven by factors outside the current specification.
- **Systematic underprediction above $200K** — high-revenue scenarios are consistently underpredicted. This suggests missing predictors such as **seasonal demand** and **special events** driving premium bookings.
- **Raw-unit conversion** — requires the Minitab descriptive statistics table (means and SDs), to be added to `docs/minitab-output/`.

---

## 5. Next Steps for Model Refinement

1. Export the full Minitab session output (ANOVA, coefficients, residual plots, descriptive statistics) into `docs/minitab-output/`.
2. Add candidate predictors — seasonality, event calendars, cancellation behavior, channel mix.
3. Re-estimate and compare explanatory power (target: materially above 40.4%).
4. Re-run the prediction simulation in raw units once descriptive statistics are available.

---

*For the strategic interpretation and recommendations, see the main [README](../README.md).*
