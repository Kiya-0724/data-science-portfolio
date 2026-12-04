# Data Science Portfolio

## About Me

Hi, I'm **XIE ZIQI (Kiya)** — a data science student at the University of Macau, studying
CISC7204 Data Science and Data Visualization. My work focuses on exploratory data
analysis, statistical correlation, regression modelling, and presenting findings with
clear visualizations. I mainly analyze official public statistics from Macao, such as
visitor arrivals, hotel occupancy, and restaurant electronic payments.

### Technical Skills

- **Languages & tools:** Python, Jupyter Notebook, Git, GitHub
- **Data analysis:** Pandas, NumPy, SciPy, descriptive statistics, Pearson correlation,
  simple and multiple linear regression
- **Visualization:** Matplotlib, Seaborn, time-series line charts, scatter plots,
  boxplots, histograms
- **Data sources:** DSEC (Statistics and Census Service, Macao SAR) open public statistics

---

## Project Showcase

### 1. Monthly Visitor Arrivals and Hotel Room Occupancy in Macao, 2024–2025

**Research question:** Is there a statistically significant positive association between
monthly visitor arrivals and the average hotel room occupancy rate in Macao from January
2024 to December 2025? Do months with more arrivals tend to have higher occupancy?

**Visualization:**

![Monthly trends of visitor arrivals and hotel occupancy](images/monthly_trends.png)

**Key findings:** After merging 24 complete monthly records, visitor arrivals and hotel
occupancy show a strong, statistically significant positive association
(Pearson r = 0.823, n = 24, p < 0.001, R² = 0.678). Months with higher arrivals
generally correspond to higher occupancy, and both variables peak in August 2025.

**Limitation:** The analysis shows correlation, not causation; it does not control for
seasonality, hotel room supply, special events, or same-day visitor share, and monthly
observations may be autocorrelated.

- **Analysis repository:** [cisc7204-assignment-01](https://github.com/Kiya-0724/cisc7204-assignment-01)
- **Project proposal (Assignment 02):** [cisc7204-assignment-02](https://github.com/Kiya-0724/cisc7204-assignment-02)
- **Status:** Completed

### 2. Inbound Tourism and Electronic Payment Activity in Macao's Restaurant Sector

**Research question:** How do same-day and overnight visitor arrivals relate to
electronic payment activity in Macao's restaurant sector over a 21-month period,
January 2025 to September 2026?

**Visualization:**

![Scatter plots of restaurant payments against overnight and same-day visitor arrivals, January 2025 to September 2026](images/payments_vs_visitors.png)

**Key findings:** Across the 21 monthly observations, visitor arrivals move
together with restaurant electronic payments: Pearson r ≈ 0.81 for same-day and
r ≈ 0.73 for overnight visitors in levels. A two-predictor OLS regression models
payment on same-day and overnight arrivals; the same-day slope stays positive
across its 95% interval, while the overnight interval is wide and crosses zero,
so the overnight slope is not interpreted on its own.

**Limitation:** Only 21 months cover one seasonal cycle. The overnight slope
changes sign when January 2025 is left out, some serial correlation remains
(Durbin–Watson 1.35), and the two visitor groups are moderately correlated
(VIF 3.55). The payment series includes residents and excludes cash, so it is
not total restaurant revenue; results are associations, not causal effects, and
the regression is exploratory.

- **Project repository:** [cisc7204-Semester-Project](https://github.com/Kiya-0724/cisc7204-Semester-Project)
- **Status:** Completed

---

## Contact

- GitHub: [Kiya-0724](https://github.com/Kiya-0724)
- Course: CISC7204 Data Science and Data Visualization, 2026/2027 Semester 1
