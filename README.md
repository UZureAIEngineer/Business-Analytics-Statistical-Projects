# Business Analytics — Statistical Projects

## What is this repo?
This repo shows how statistical concepts are used to solve real business problems for Marketing, Finance, and Operations — not just theory, but Business Question → Method → Result → Recommendation.

Each project follows the same structure used in Senior Data Analyst / BI roles:
- Understand the business decision
- Define the statistical question
- Analyse with Python
- Translate results into a clear business recommendation

## Who is this for?
Hiring Managers, Business Stakeholders, and Data Teams who want to see end-to-end analytics — from data to decision.

Author background: 14 years in Data Analytics across FMCG, Retail, Banking, Pharma and Manufacturing — Nielsen RMS / Scan track, ETL, SQL, Python, Power BI, SAS, Campaign Analytics, and Connected EV Battery telemetry.

## Projects

| Project | Business Question | Statistical Method | Business Area |
| :--- | :--- | :--- | :--- |
| [Marketing — A/B Testing + Campaign Regression](./Marketing-AB%20Testing%20+%20Campaign%20Regression) | Did Campaign B really work better than A? Which factors drive response? | Hypothesis Testing (Chi-square / t-test), Logistic Regression | Marketing |
| [Finance — Time-Series Forecasting](./Finance%20—%20Time-Series%20Forecasting) | Can we forecast next quarter sales / revenue accurately? | Time-Series Decomposition, Exponential Smoothing / ARIMA, MAPE | Finance |
| [Operations — Quality / Defect Analysis](./Ops-Quality%20Analysis) | Why is defect high on one line / shift? Is it real or random? | ANOVA, Correlation, Regression | Operations |

## Project Details

### 1. Marketing — A/B Testing + Campaign Regression
- **Question:** Did Campaign B work better than Campaign A?
- **Method:** A/B Testing, Chi-square, Logistic Regression
- **Output:** Response rate comparison, p-value, significant drivers
- **Recommendation:** Scale / Do not scale based on statistical significance
- **Folder:** `Marketing-AB Testing + Campaign Regression`

### 2. Finance — Time-Series Forecasting
- **Question:** Can we forecast next quarter sales?
- **Method:** Decomposition, Exponential Smoothing / ARIMA, MAPE validation
- **Output:** 3-month forecast, trend + seasonality, forecast accuracy
- **Recommendation:** Inventory, budget, and target planning based on forecast
- **Folder:** `Finance — Time-Series Forecasting`

### 3. Operations — Quality / Defect Analysis
- **Question:** Why is defect high on one line / shift?
- **Method:** ANOVA, Correlation, Regression
- **Output:** Defect rate by line / shift, significant factors
- **Recommendation:** Fix process / temperature first, then re-measure
- **Folder:** `Ops-Quality Analysis`

## How to use this repo
1. Start with any project folder
2. Read its `README.md` first — it has Business Question, Method, Result, Recommendation
3. Open the `.ipynb` notebook in that folder
4. Run all cells in order — charts and results will appear

## Tools Used
- **Language:** Python
- **Libraries:** Pandas, NumPy, SciPy, StatsModels, Matplotlib
- **Concepts:** Hypothesis Testing, Regression, Time-Series, ANOVA, Correlation, A/B Testing
- **BI:** Power BI / Excel for dashboarding (concepts applied in notebooks)

## Structure

Business-Analytics-Statistical-Projects/

├── README.md (this file)


├── Marketing-AB Testing + Campaign Regression/

│ ├── README.md

│ ├── 01_ab_test_analysis.ipynb

│ └── marketing_campaign_data.csv


├── Finance — Time-Series Forecasting/

│ ├── README.md

│ ├── 02_time_series_forecast.ipynb

│ └── sales_monthly_data.csv


├── Ops-Quality Analysis/

├── README.md

├── 03_ops_analysis.ipynb

└── ops_quality_data.csv



---


## Key Principle

> Statistics is not the output. The business decision is the output.

> Every project ends with a Recommendation, not just a p-value.


## Author

**Umesh Manik Zure**

Senior Data Analyst / Business Intelligence Analyst

14 years in Data Analytics — FMCG, Retail, Banking, Manufacturing & Pharma

- GitHub:
  [[[【entity-github¦canonical_name=GitHub】.com/your-username](https://github.com/your-username](https://www.linkedin.com/in/umesh-zure-aab24218b/))](https://github.com/UZureAIEngineer/Business-Analytics-Statistical-Projects)
- LinkedIn:
  [[linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)](https://www.linkedin.com/in/umesh-zure-aab24218b/)
