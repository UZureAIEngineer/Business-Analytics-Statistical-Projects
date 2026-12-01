# Operations — Quality / Defect Analysis

## Business Question
Why is defect / downtime high on one line / shift? Is the difference real, or just random variation?

## Dataset
- Operations / Manufacturing data — by line, shift, day
- Columns: `line`, `shift`, `defect_count`, `downtime_mins`, `temperature`, `production_qty`
- Source: Plant operations data for analysis purpose

## Method
1. **Descriptive Analysis:** Defect rate by line, by shift, by temperature band
2. **Hypothesis Testing — ANOVA:**
   - H0: No difference in defect rate across shifts
   - H1: At least one shift is different
   - Test: One-way ANOVA, p-value < 0.05
3. **Correlation:** Temperature vs Defect — Pearson correlation
4. **Regression Analysis:**
   - `Defect = f(Temperature, Downtime, Shift, Line)`
   - To identify which factor actually drives defects
5. **Validation:** Check defect rate = defect_count / production_qty, not raw count

## Result
- Defect Rate by Line: Line 1: [Update]%, Line 2: [Update]%, Line 3: [Update]%
- Defect Rate by Shift: Day: [Update]%, Night: [Update]%
- ANOVA p-value: [Update] — [Significant / Not Significant]
- Correlation (Temperature vs Defect): [Update] — [Weak / Moderate / Strong]
- Regression Finding: Temperature and Night Shift are significant drivers of defects

## Business Recommendation
- Focus quality check on [Line / Shift with highest defect rate] — difference is statistically significant, not random
- Investigate temperature control on Night Shift — higher temperature is linked to higher defects
- Do not blame operators yet — first fix process / temperature, then re-measure for 2 weeks

## Files
- `03_ops_analysis.ipynb` — Full analysis
- `ops_quality_data.csv` — Dataset

## Tools
Python, Pandas, SciPy (ANOVA, Correlation), StatsModels (Regression), Matplotlib

## How to Run
1. Open `03_ops_analysis.ipynb`
2. Run all cells in order
3. Check Defect Rate by Shift chart, ANOVA p-value, and Regression summary
