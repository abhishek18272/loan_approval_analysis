# What I found in 367 home loan applications

I started with a simple question. If two people report similar incomes, do they ask for similar loan amounts?

I picked the 169 applications where the main applicant earned between 3,000 and 5,000. The 5th percentile of loan requests was 70 and the 95th was 195.6. That’s a wide range for one income band, so I looked at the coapplicant’s income too.

[Open the notebook](loan_approval_analysis.ipynb) · [Check the original records](loan_sanction_test.csv)

## What changed when I included the coapplicant?

![Income and loan requests with the number of observations outside the axes](charts/scatter_pairs.png)

| Income compared with the amount requested | Pearson | Spearman |
|---|---:|---:|
| Applicant | 0.49 | 0.40 |
| Coapplicant | 0.15 | 0.21 |
| Both combined | 0.53 | 0.57 |

I used Pearson to check the linear relationship and Spearman to compare the ranks. Combined income had the strongest relationship with the requested amount on both measures.

Some large values are hard to see in the scatter plots because I stopped the axes at the 99th percentile. I included those rows in the calculations. Of the 18 requests above the upper IQR limit of 242.25, 13 came from applicants whose own income was above 8,354.

[Check Pearson values](outputs/pearson_income_correlations.csv) · [Check Spearman values](outputs/spearman_income_correlations.csv) · [See the full distributions](charts/boxplots_income_and_loan.png)

## Did filling in missing values change the result?

Dropping every row with a blank would have removed 78 applications. Only five were missing a loan amount. I filled those five with the median of the 362 recorded requests, which was 125.

All five missing requests were in the married group. I went back to the [raw CSV](loan_sanction_test.csv) to see how much that mattered.

| Check | Recorded requests only | After filling the five blanks |
|---|---:|---:|
| Number of requests | 362 | 367 |
| Median request, married | 131 | 130 |
| Median request, unmarried | 118 | 118 |
| Correlation with combined income | 0.5334 | 0.5290 |

The married group’s median moved by one unit. The overall relationship with combined income barely changed. I used the filled amounts for the rest of the comparisons.

## Which groups asked for more?

The largest applicant income was 72,529. A few high incomes pulled the mean up to 4,806, so I used the median of 3,786 to describe a typical applicant.

![Loan requests grouped by education, property area and recorded credit flag](charts/loan_amount_by_group.png)

I worked out the request per 1,000 of combined income separately for each application. Then I compared the middle value in each group.

| Group | Applications | Median combined income | Median request | Median request per 1,000 |
|---|---:|---:|---:|---:|
| Graduate | 283 | 5,509 | 130 | 23.8 |
| Non-graduate | 84 | 4,483 | 120.5 | 26.6 |
| Married | 233 | 5,474 | 130 | 24.3 |
| Unmarried | 134 | 4,769 | 118 | 24.2 |

Graduates asked for larger amounts, but non-graduates asked for more per 1,000 of combined income. For married and unmarried applicants, the difference fell to just 0.1 per 1,000. Both comparisons use the same 367 applications.

## Why did I get two different percentages for Urban?

![Credit flag breakdown within each property area, including missing flags](charts/stacked_area_credit.png)

I got 80.0% in the chart and 86.2% in the [area table](outputs/property_area_summary.csv). I checked the 140 urban applications. Exactly 112 had a credit flag of 1, while 10 had no recorded flag.

The chart divides 112 by all 140 applications. The table drops the 10 blanks and divides 112 by 130. The same thing happens in the other two areas.

| Area | Applications | Flag 1 | Blank | Flag 1 among all | Flag 1 among recorded |
|---|---:|---:|---:|---:|---:|
| Urban | 140 | 112 | 10 | 80.0% | 86.2% |
| Semiurban | 116 | 84 | 11 | 72.4% | 80.0% |
| Rural | 111 | 83 | 8 | 74.8% | 80.6% |

The charts call 1 “Good history” and 0 “Poor history”. The source doesn’t confirm those meanings. I’d check the codes before drawing conclusions about credit history.

![Application counts and medians by property area](charts/property_area_comparison.png)

Rural had the highest median request at 130 and Semiurban the lowest at 123.5. Relative to income, the three medians were close, between 23.9 and 24.3 per 1,000.

I’d need the actual approval decisions to study which applications were accepted. I’d also want to confirm the income period and monetary units before interpreting what someone could afford.
