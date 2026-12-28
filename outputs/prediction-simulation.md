# Prediction Simulation — Decision-Ready Numbers

This document expands Section 6 of the main [README](../README.md) into a reproducible worked example, showing how the Minitab regression equation translates into forward-looking revenue decisions.

---

## 1. The Predictive Equation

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

## 2. Worked Example — Premium Room at +1 SD

**Scenario:** A Premium room operating one standard deviation above the sample mean in both Capacity and Average_Rating.

| Component | Value |
|---|---|
| Room Class Intercept (Premium) | 207,630 |
| Capacity impact (1 SD × 77,184) | 77,184 |
| Rating impact (1 SD × 21,294) | 21,294 |
| **Predicted Revenue** | **306,108** |

### Step-by-step calculation

    Revenue = 207,630
            + 77,184 × (1)
            + 21,294 × (1)
            = $306,108

---

## 3. Strategic Reading of the Result

- **Baseline structure dominates:** Premium already starts at $207,630 before any operational lift.
- **Capacity is the dominant lever:** moving capacity from mean to +1 SD adds ~$77K (3.6× the rating lever).
- **Rating is the secondary lever:** moving rating from mean to +1 SD adds ~$21K.
- **Compounding effect:** combining both levers lifts the Premium base from $207,630 to $306,108 (+47.4%).

---

## 4. Comparative Scenarios (same operational lift across classes)

Assuming +1 SD in both Capacity and Average_Rating (+98,478 total lift) applied to each room class:

| Room Class | Base Intercept | +1 SD Capacity | +1 SD Rating | Predicted Revenue |
|---|---|---|---|---|
| Standard | 104,494 | 77,184 | 21,294 | **202,972** |
| Elite | 150,682 | 77,184 | 21,294 | **249,160** |
| Premium | 207,630 | 77,184 | 21,294 | **306,108** |
| Presidential | 250,967 | 77,184 | 21,294 | **349,445** |

**Decision insight:** the same operational investment yields structurally higher total revenue as you move up the room-class portfolio — supporting the recommendation to prioritize Premium and Presidential inventory where demand supports it.

---

## 5. Caveats and Raw-Unit Conversion

- **Per-SD basis:** the coefficients (+77,184 and +21,294) are per 1 standard deviation, as labeled in Minitab (*"$ per 1 SD increase"*).
- **Raw-unit simulation:** to simulate changes in raw rooms or rating points (e.g., "add 10 rooms" or "rating 3.6 → 4.2"), the Minitab descriptive statistics table (mean and SD for Capacity and Average_Rating) is required.
- **Boundary condition:** the model consistently underpredicts high-revenue scenarios above $200K; predictions in that range should be treated as conservative lower bounds until additional predictors (seasonality, event demand) are added.

---

*For model specification and assumptions, see [methodology.md](../docs/methodology.md). For the strategic context, see the main [README](../README.md).*
