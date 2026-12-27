# How I read the loan file

The [CSV from my Skill Circle assessment](../loan_sanction_test.csv) has one row per application. I checked all 367 IDs and found no repeats. The file contains no application dates, decisions or repayment records.

## What I did with the blanks

I found 84 blanks across 78 applications. I kept a copy of the original data so I could check which values I filled.

| Column | Blanks | What I did |
|---|---:|---|
| `Gender` | 11 | Used `Unknown`. The file records 286 men and 70 women. |
| `Dependents` | 10 | Filled with the most common answer, 0. I kept the order 0, 1, 2, 3+. |
| `Self_Employed` | 23 | Filled with the most common answer, No. |
| `LoanAmount` | 5 | Used the median recorded request of 125. |
| `Loan_Amount_Term` | 6 | Used 360, the most common term. The file doesn’t confirm the unit. |
| `Credit_History` | 29 | Kept the number blank and used “Not reported” in the chart. |

For example, 200 applications listed zero dependents. Filling the ten blanks brought that count to 210. The same step changed the self-employment count for No from 307 to 330. To find the affected rows, match the [cleaned CSV](../outputs/loan_applications_cleaned.csv) to the original by `Loan_ID`.

## Fields I kept as recorded

- `Loan_ID` identifies the application. I used it to check duplicates.
- `Married` and `Education` are the two groups I compared in the [main table](../README.md).
- `ApplicantIncome` is the main applicant’s income. Both zero entries had positive `CoapplicantIncome`. A zero in the coapplicant field alone doesn’t tell me whether someone applied jointly. There were 156 such zeros.
- `Property_Area` groups properties into Urban, Semiurban and Rural. I couldn’t map individual locations from those labels.

## Fields I added

I added both incomes to get `total_income`. Every total was positive. I calculated `loan_per_1000_income` as `1000 * LoanAmount / total_income`. The [group table](../outputs/group_medians.csv) uses the median of those individual ratios. The scale and income period are unknown, so I can’t convert the ratio into a monthly repayment share.

For `credit_label` I assumed 1 meant “Good history” and 0 meant “Poor history”. The source doesn’t define either code. The [area table](../outputs/property_area_summary.csv) uses only recorded flags for `good_credit_pct`. The [chart](../charts/stacked_area_credit.png) includes blanks in the total.

The IQR checks use all 367 rows. The [pair plot](../charts/pair_plot.png) shows 356 because 11 exceed the 99th percentile in at least one plotted field.

The assessment materials don’t specify redistribution terms.
