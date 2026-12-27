\# Forecast with Facts: Optimizing Revenue Through Predictive Analytics



\*\*AtliQ Grands — Hospitality Revenue Analysis\*\*



> \*"The tools are instruments. What this project empowers is the business strategy it serves."\*



\---



\## 1. Project Overview



AtliQ Grands, a chain of five-star hotels operating across India for over 20 years, is experiencing a decline in market share and revenue in the luxury/business hotel segment. Driven by increasing competition and ineffective management decisions, the Managing Director set out to adopt \*\*Business and Data Intelligence\*\* to guide strategic decisions.



This project does not merely build a dashboard or fit a regression. It \*\*empowers a business strategy\*\* — a diagnostic-to-prescriptive framework in which live KPI evidence quantifies the problem, statistical modeling identifies and measures its revenue drivers, and the resulting predictive model informs \*\*investment prioritization, capacity planning, quality improvement, and performance benchmarking\*\*.



> \*"The tools are instruments. What this project empowers is the business strategy it serves."\*



Power BI provides the diagnostic evidence; Minitab provides the statistical solution. \*\*The strategy is the deliverable.\*\*



\---



\## 2. Business Context and Strategic Mandate



\- \*\*Company:\*\* AtliQ Grands — five-star hotel chain, 20+ years in India

\- \*\*Problem:\*\* Declining market share and revenue in the luxury/business segment

\- \*\*Drivers:\*\* Increasing competition and ineffective management decisions

\- \*\*Mandate — Project Goals:\*\*

&#x20; 1. \*\*Deliver insights to regain market share and revenue\*\*

&#x20; 2. \*\*Build a scalable Business Intelligence framework\*\*



Every analytical step in this repository is judged against those two goals.



\---



\## 3. Diagnostic Evidence — Power BI Live KPI Monitoring



\### What the Dashboard Reveals (Quantified Problem Statement)



Before modeling, the business needed proof of \*\*where\*\* and \*\*how much\*\* revenue was deteriorating. The Power BI dashboard consolidates the essential performance metrics into a single live view:



| KPI | Value | Strategic Reading |

|---|---|---|

| \*\*Revenue\*\* | 1.71 bn | Total revenue base under pressure (-81.74% vs. reference) |

| \*\*RevPAR\*\* | 7,347 | Revenue per available room |

| \*\*DSRN\*\* | 2,528 | Daily sellable room nights (supply baseline) |

| \*\*Occupancy %\*\* | 57.87% | Demand utilization — room to grow |

| \*\*ADR\*\* | 12.70K | Average Daily Rate |

| \*\*Realisation %\*\* | 70.15% | Share of booked revenue actually realized |

| \*\*Luxury vs. Business revenue share\*\* | 61.61% / 38.39% | Revenue concentration |

| \*\*Weekend vs. Weekday\*\* | RevPAR 7,972 vs. 7,101 · Occupancy 62.6% vs. 56.0% | Demand skew |

| \*\*Average Rating\*\* (property table) | 3.62 | Guest-experience lever is underused |



\*\*What the dashboard establishes:\*\*

\- The \*\*problem is structural\*\*, not anecdotal — revenue concentration in Luxury (61.61%), occupancy at 57.87%, and a 3.62 average rating define the decision space.

\- \*\*Demand is not uniform\*\* — weekend/weekday and week-over-week trends (W19–W31) reveal seasonal patterns the regression must eventually account for.

\- \*\*Platform performance varies\*\* — Realisation % and ADR differ across booking platforms, pointing to pricing and channel levers outside the regression.



\### Dashboard Preview



!\[Power BI Live Dashboard — Hospitality Domain](docs/dashboard-preview.png)



\*The live dashboard visualizes occupancy rates, RevPAR, seasonal trends, and customer booking behaviors — critical for making data-driven decisions in the hospitality industry. It enables actionable insights to optimize pricing strategies, improve guest experiences, and boost overall revenue.\*



\*\*Live Dashboard:\*\* \[Explore the interactive dashboard here — Hospitality Domain](https://lnkd.in/xxx) \*(placeholder — insert public link before publishing)\*



> The dashboard establishes the \*\*problem\*\* and frames the \*\*strategic question\*\*. It does not explain the problem — that is the role of the statistical model in the next section.



\---



\## 4. Statistical Solution — Minitab Predictive Modeling



\### Method



Multiple linear regression was chosen to quantify how key operational variables influence revenue, using Minitab. This transforms the dashboard's descriptive diagnostic into a \*\*predictive decision model\*\* — the analytical core of the project.



\### Model Specification



| Variable | Type | Role in the Strategy |

|---|---|---|

| \*\*Revenue\*\* | Continuous | Dependent variable — the outcome to optimize |

| \*\*Capacity\*\* | Continuous | Predictor — an investment lever |

| \*\*Average\_Rating\*\* | Continuous | Predictor — a quality-experience lever |

| \*\*Room Class\*\* | Categorical | Predictor — a portfolio-mix lever |



\### Regression Equation



&#x20;   Revenue = Intercept (by Room Class)

&#x20;           + 77,184 × Capacity (per 1 SD)

&#x20;           + 21,294 × Average\_Rating (per 1 SD)



\*\*Two structural notes:\*\*

1\. \*\*Room class is categorical\*\*, so the model assigns a \*\*base revenue intercept per class\*\*, while capacity and rating contribute a shared marginal effect across all classes.

2\. \*\*The coefficients are per 1 standard deviation (SD)\*\* — the Minitab output labels the effect as \*"$ per 1 SD increase."\* Raw-unit interpretation (e.g., "per additional room") requires the descriptive statistics table (means and SDs), a documented next step.



\---



\## 5. Model Results — and What They Mean for the Strategy



\### Coefficient Impact on Revenue



!\[Visualizing Coefficient Impact on Revenue](docs/images/coefficient-impact.png)



| Predictor | Coefficient | Strategic Reading |

|---|---|---|

| \*\*Capacity\*\* | +77,184 | Capacity expansion is the \*\*largest revenue lever\*\* — \~$77K per 1 SD increase |

| \*\*Average\_Rating\*\* | +21,294 | Rating improvement is a \*\*meaningful but secondary lever\*\* — \~$21K per 1 SD increase |

| \*\*Room Class\*\* | Base intercept by class | Portfolio mix is a \*\*structural lever\*\* — see below |



\### Base Revenue by Room Class



!\[Base Revenue by Room Class](docs/images/base-revenue-room-class.png)



| Room Class | Base Revenue (Intercept) |

|---|---|

| Standard | 104,494 |

| Elite | 150,682 |

| Premium | 207,630 |

| Presidential | 250,967 |



\*\*Strategic reading:\*\* Premium and Presidential suites consistently deliver structurally higher baseline revenue, while capacity and rating provide shared marginal lift across all classes. The strategy must therefore operate on \*\*two axes simultaneously\*\* — portfolio mix and operational levers.



\*\*Statistical significance:\*\* all predictors have very significant P-values.



\*\*Explanatory power:\*\* R² = \*\*40.4%\*\* — the model is a solid strategic foundation, but \*\*59.6% of revenue variation remains driven by other factors\*\*. This is not a weakness to hide; it is a \*\*mapped boundary of the strategy\*\* — it tells decision-makers exactly where additional intelligence is required.



\---



\## 6. Prediction Simulation — Decision-Ready Numbers



> \*\*This section demonstrates that the model converts into a forward-looking decision tool.\*\*



\*\*Worked example\*\* — Premium room, 1 SD above mean capacity, 1 SD above mean rating:



&#x20;   Revenue = 207,630

&#x20;           + 77,184 × (1)

&#x20;           + 21,294 × (1)

&#x20;           = $306,108



\*\*Strategic interpretation:\*\* A Premium room operating one standard deviation above the sample average in both levers is predicted to generate \*\*\~$306K\*\*. Moving from mean to +1 SD in capacity alone adds \~$77K; rating alone adds \~$21K — \*\*capacity is the dominant lever, rating the secondary one.\*\*



\*\*Caveat:\*\* because the coefficients are per-SD, a raw-unit simulation (e.g., "add 10 rooms" or "raise rating from 3.6 to 4.2") requires the Minitab descriptive statistics (mean and SD of each predictor), to be added to `docs/minitab-output/` to complete this section.



\---



\## 7. Strategic Implications and Decision Boundaries



\### What the Model Says to Do



\- \*\*Maximize Capacity Utilization\*\* — biggest revenue driver

\- \*\*Prioritize Premium/Presidential Rooms\*\* — highest revenue contribution

\- \*\*Improve Customer Ratings\*\* — smaller but meaningful impact



\*\*Decision boundary:\*\* Monitor demand trends \*\*before\*\* expanding room class inventory.



\### What the Model Does Not Yet Capture



\- \*\*R² = 40.4%\*\* — 59.6% of revenue variation is unexplained; the strategy is directional, not exhaustive

\- \*\*Systematic underprediction above $200K\*\* — high-revenue scenarios are consistently underpredicted



!\[Actual vs Predict Revenue: Opportunities for Model Refinement](docs/images/actual-vs-predict.png)



\*\*The underprediction is a strategic signal, not a statistical anomaly\*\* — it points to \*\*uncaptured variables\*\* (e.g., seasonal demand, special events driving unexpected premium bookings) and therefore \*\*untapped revenue potential\*\* — real money left on the table.



\*\*Opportunity:\*\* Add or refine predictors to improve explanatory power and predictive accuracy — particularly for high-revenue scenarios.



\---



\## 8. Strategic Conclusion



When it comes to investment decisions, we need three critical elements: \*\*reliable data, analytical tools, and crystal-clear visualization\*\*. These aren't nice-to-haves — they're essential for mitigating risk and uncovering valuable opportunities.



The regression model, with \*\*40.4% explanatory power\*\*, gives a solid starting point. It clarifies key revenue drivers like capacity, guest ratings, and room class performance. The high-revenue underprediction is where the real opportunity lies — \*\*untapped potential representing real money left on the table\*\*.



> \*"The days of gut-feel investing are over. Today's competitive landscape demands precision."\*

> By combining Minitab's rigorous statistical capabilities with Power BI's dynamic visualization tools, we're not just making decisions — we're \*\*crafting strategies\*\*: spotting risks before they materialize, optimizing pricing in real time, and identifying the high-value opportunities that separate market leaders from the rest of the pack.



This isn't just a number; it's how we turn data insights into \*\*sustainable competitive advantage\*\*.



\---



\## 9. Methodology, Data, and Enabling Instruments



| Instrument | Role in the Strategy |

|---|---|

| \*\*Power BI\*\* | Diagnostic evidence — live KPI dashboard |

| \*\*Minitab\*\* | Statistical solution — multiple regression, significance testing, residual analysis |



\### Glossary



\- \*\*RevPAR\*\* — Revenue per Available Room

\- \*\*DSRN\*\* — Daily Sellable Room Nights

\- \*\*DBRN\*\* — Daily Booked Room Nights

\- \*\*DURN\*\* — Daily Utilized Room Nights

\- \*\*ADR\*\* — Average Daily Rate

\- \*\*Intercept\*\* — baseline revenue when both rating and capacity are at their reference (zero) level



\### Dataset (5 CSVs, May–July)



| File | Description |

|---|---|

| `dim\_date` | date, mmm yy, week no, day\_type (Weekend/Weekday) |

| `dim\_hotels` | property\_id, property\_name, category (Luxury/Business), city |

| `dim\_rooms` | room\_id (RT1–RT4), room\_class (Standard/Elite/Premium/Presidential) |

| `fact\_aggregated\_bookings` | property\_id, check\_in\_date, room\_category, successful\_bookings, capacity |

| `fact\_bookings` | booking\_id, property\_id, booking dates, no\_guests, room\_category, booking\_platform, ratings\_given, booking\_status, revenue\_generated, revenue\_realized |



\### Repository Structure



&#x20;   atliq-grands-revenue-predictive-analytics/

&#x20;   ├── README.md

&#x20;   ├── docs/

&#x20;   │   ├── minitab-output/         ← regression output, ANOVA, residual plots, descriptives

&#x20;   │   ├── methodology.md          ← model specification \& assumptions

&#x20;   │   ├── dashboard-preview.png   ← Power BI live dashboard

&#x20;   │   └── images/

&#x20;   │       ├── coefficient-impact.png

&#x20;   │       ├── base-revenue-room-class.png

&#x20;   │       └── actual-vs-predict.png

&#x20;   ├── data/                       ← the 5 CSVs + meta\_data\_hospitality.txt

&#x20;   └── outputs/

&#x20;       └── prediction-simulation.md



\---



\## Acknowledgments



Thanks to the \*\*Codebasics\*\* team, under the mentorship of \*\*Dhaval Patel\*\* and \*\*Hemanand Vadivel\*\*.



\---



\*Article published on \[LinkedIn](https://www.linkedin.com/pulse/forecast-facts-optimizing-revenue-through-predictive-jorge-a-%E8%89%BE%E6%9D%B0--9o8yc/).\*

