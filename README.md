# Forecast with Facts: Optimizing Revenue Through Predictive Analytics

**AtliQ Grands — Hospitality Revenue Analysis**

> *"The tools are instruments. What this project empowers is the business strategy it serves."*

---

## 1. Project Overview

AtliQ Grands, a chain of five-star hotels operating across India for over 20 years, is experiencing a decline in market share and revenue in the luxury/business hotel segment. Driven by increasing competition and ineffective management decisions, the Managing Director set out to adopt **Business and Data Intelligence** to guide strategic decisions.

This project does not merely build a dashboard or fit a regression. It **empowers a business strategy** — a diagnostic-to-prescriptive framework in which live KPI evidence quantifies the problem, statistical modeling identifies and measures its revenue drivers, and the resulting predictive model informs **investment prioritization, capacity planning, quality improvement, and performance benchmarking**.

> *"The tools are instruments. What this project empowers is the business strategy it serves."*

Power BI provides the diagnostic evidence; Minitab provides the statistical solution. **The strategy is the deliverable.**

---

## 2. Business Context and Strategic Mandate

- **Company:** AtliQ Grands — five-star hotel chain, 20+ years in India
- **Problem:** Declining market share and revenue in the luxury/business segment
- **Drivers:** Increasing competition and ineffective management decisions
- **Mandate — Project Goals:**
  1. **Deliver insights to regain market share and revenue**
  2. **Build a scalable Business Intelligence framework**

Every analytical step in this repository is judged against those two goals.

---

## 3. Diagnostic Evidence — Power BI Live KPI Monitoring

### What the Dashboard Reveals (Quantified Problem Statement)

Before modeling, the business needed proof of **where** and **how much** revenue was deteriorating. The Power BI dashboard consolidates the essential performance metrics into a single live view:

| KPI | Value | Strategic Reading |
|---|---|---|
| **Revenue** | 1.71 bn | Total revenue base under pressure (-81.74% vs. reference) |
| **RevPAR** | 7,347 | Revenue per available room |
| **DSRN** | 2,528 | Daily sellable room nights (supply baseline) |
| **Occupancy %** | 57.87% | Demand utilization — room to grow |
| **ADR** | 12.70K | Average Daily Rate |
| **Realisation %** | 70.15% | Share of booked revenue actually realized |
| **Luxury vs. Business revenue share** | 61.61% / 38.39% | Revenue concentration |
| **Weekend vs. Weekday** | RevPAR 7,972 vs. 7,101 · Occupancy 62.6% vs. 56.0% | Demand skew |
| **Average Rating** (property table) | 3.62 | Guest-experience lever is underused |

**What the dashboard establishes:**
- The **problem is structural**, not anecdotal — revenue concentration in Luxury (61.61%), occupancy at 57.87%, and a 3.62 average rating define the decision space.
- **Demand is not uniform** — weekend/weekday and week-over-week trends (W19–W31) reveal seasonal patterns the regression must eventually account for.
- **Platform performance varies** — Realisation % and ADR differ across booking platforms, pointing to pricing and channel levers outside the regression.

### Dashboard Preview

![Power BI Live Dashboard — Hospitality Domain](docs/dashboard-preview.png)

*The live dashboard visualizes occupancy rates, RevPAR, seasonal trends, and customer booking behaviors — critical for making data-driven decisions in the hospitality industry. It enables actionable insights to optimize pricing strategies, improve guest experiences, and boost overall revenue.*

**Live Dashboard:** [Explore the interactive dashboard here — Hospitality Domain](https://lnkd.in/xxx) *(placeholder — insert public link before publishing)*

> The dashboard establishes the **problem** and frames the **strategic question**. It does not explain the problem — that is the role of the statistical model in the next section.

---

## 4. Statistical Solution — Minitab Predictive Modeling

### Method

Multiple linear regression was chosen to quantify how key operational variables influence revenue, using Minitab. This transforms the dashboard's descriptive diagnostic into a **predictive decision model** — the analytical core of the project.

### Model Specification

| Variable | Type | Role in the Strategy |
|---|---|---|
| **Revenue** | Continuous | Dependent variable — the outcome to optimize |
| **Capacity** | Continuous | Predictor — an investment lever |
| **Average_Rating** | Continuous | Predictor — a quality-experience lever |
| **Room Class** | Categorical | Predictor — a portfolio-mix lever |

### Regression Equation

```text
Revenue = Intercept (by Room Class)
        + 77,184 × Capacity (per 1 SD)
        + 21,294 × Average_Rating (per 1 SD)
