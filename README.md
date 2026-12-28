# SafeGuard Insurance: Claims Analysis

Python analysis of insurance claims and customer data: data cleaning, business questions, fraud patterns and hypothesis testing.

## Data cleaning
- Converted claim dates and claim amounts from text to usable types.
- Filled 65 missing claim amounts with the median for the same claim type and area.
- Filled 10 missing policy claim counts.
- Fixed two-digit birth years and created age groups.
- Flagged 61 injury claims with no police report for compliance review.
- Found 15 claims whose customer is missing from the customer data.

## Key findings
- Gold customers have the most claims (375) and the highest claim value (about $4.79M).
- The average claim is about $12.44K, significantly above the $10K baseline.
- Middle-aged customers have the most fraudulent claims (117). This is a count, not a fraud rate.
- Males have more driver-related claims (284 vs 222), with similar average amounts.
![Monthly claim amount](monthly_claims.png)
![Fraudulent claims by age group](fraud_by_age.png)

## Hypothesis tests (5% significance level)
| Question | Test | Result |
|---|---|---|
| Claim amount by gender | Welch t-test | No significant difference (p = 0.33) |
| Age group vs customer segment | Chi-square | No significant association (p = 0.73) |
| Average claim above $10K | One-sample t-test | Significantly higher (p < 0.001) |
| Claim amount by age group | One-way ANOVA | No significant difference (p = 0.42) |
| Number of claims vs amount | Spearman correlation | No significant relationship (p = 0.79) |

## Tools
Python, pandas, NumPy, SciPy, Matplotlib, Jupyter Notebook

## Files
- `safeguard_claims_analysis.ipynb`: full analysis with charts

📧 [devenderpr73@gmail.com](mailto:devenderpr73@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/devenderkumar7)
