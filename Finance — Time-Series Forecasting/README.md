# Finance — Time-Series Forecasting

## Business Question
Can we forecast next quarter sales / revenue accurately, so Finance and Operations can plan inventory, budget, and targets?

## Dataset
- Monthly sales data — 3 years, by product / region
- Columns: `date`, `product`, `region`, `sales`, `promotion_flag`
- Source: Retail / FMCG sales data for analysis purpose

## Method
1. **Exploratory Analysis:** Plot trend, seasonality, and promotion impact
2. **Time-Series Decomposition:** Trend + Seasonality + Residual
3. **Forecasting Model:** Exponential Smoothing / ARIMA
   - Train on first 30 months, test on last 6 months
4. **Validation:** MAPE (Mean Absolute Percentage Error) on test period
5. **Forecast:** Next 3 months forecast by product / region

## Result
- Trend: Sales increasing with seasonal peak in [Update: Festival / Q4]
- Seasonality: [Update after run] — Highest in [Month], Lowest in [Month]
- Model MAPE on Test: [Update after run]%
- Next 3 Months Forecast: [Update after run]
- Top Growth Product: [Update after run]
- At-Risk Region: [Update after run]

## Business Recommendation
- Plan inventory for forecasted peak in [Month] — stock up on [Top Product]
- Do not over-stock in [Low Month] — forecast is lower by [X]%
- Use forecast as baseline for Finance budget and Sales targets, not last year same month

## Files
- `02_time_series_forecast.ipynb` — Full analysis
- `sales_monthly_data.csv` — Dataset

## Tools
Python, Pandas, StatsModels (Exponential Smoothing / ARIMA), Matplotlib

## How to Run
1. Open `02_time_series_forecast.ipynb`
2. Run all cells in order
3. Check Decomposition chart, Forecast vs Actual chart, and MAPE
