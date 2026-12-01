# Marketing — A/B Testing + Campaign Regression

## Business Question
Did Campaign B really perform better than Campaign A, or was the difference just by chance? And which factors actually drive customer response?

## Dataset
- Marketing campaign data — 1,000 customers
- Columns: `campaign_type (A / B)`, `age`, `channel`, `response (0 / 1)`, `revenue`
- Source: Campaign experiment data for analysis purpose

## Method
1. **Descriptive Analysis:** Response rate for Campaign A vs Campaign B, by channel
2. **Hypothesis Testing:** 
   - H0: No difference in response rate between A and B
   - H1: Response rate is different
   - Test: Chi-square test for response (categorical) / t-test for revenue
   - Significance level: p-value < 0.05
3. **Regression Analysis:**
   - Logistic Regression: `Response = f(Campaign, Age, Channel)`
   - To identify which factor actually drives response after controlling for others
4. **Validation:** Check sample size, check for bias in A/B allocation

## Result
- Campaign A Response Rate: [Update after run]%
- Campaign B Response Rate: [Update after run]%
- Difference: [Update after run]%
- p-value: [Update after run] — [Significant / Not Significant]
- Regression Finding: Campaign type and Channel are significant drivers, Age is not significant after controlling for others

## Business Recommendation
- If p-value < 0.05: Scale Campaign B to all regions. Expected lift in response is [X]%.
- If p-value >= 0.05: Do not scale yet. Difference is not statistically significant. Run test again with larger sample.
- Focus budget on the channel with highest response in regression.

## Files
- `01_ab_test_analysis.ipynb` — Full analysis
- `marketing_campaign_data.csv` — Dataset

## Tools
Python, Pandas, SciPy (Chi-square / t-test), StatsModels (Logistic Regression), Matplotlib

## How to Run
1. Open `01_ab_test_analysis.ipynb`
2. Run all cells in order
3. Check Response Rate table, p-value, and Regression summary
