# Home loan applications

Graduates asked for a median loan of 130. For non-graduates, it was 120.5. I wanted to see if that gap would still be there once I took income into account.

[My notebook](loan_approval_analysis.ipynb) · [Full analysis](loan_analysis_report.md) · [PDF report](loan_analysis_report.pdf) · [Data notes](data/README.md)

## Who asked for more relative to income?

For each application, I added the applicant’s income and the coapplicant’s income. Then I divided the loan request by that total and multiplied by 1,000. I took the median of those ratios within each group.

| Group | Applications | Median combined income | Median request | Median request per 1,000 of income |
|---|---:|---:|---:|---:|
| Graduate | 283 | 5,509 | 130 | 23.8 |
| Non-graduate | 84 | 4,483 | 120.5 | 26.6 |
| Married | 233 | 5,474 | 130 | 24.3 |
| Unmarried | 134 | 4,769 | 118 | 24.2 |

The order flipped for education. **Non-graduates asked for more relative to income.** When I made the same comparison for married and unmarried applicants, the gap almost disappeared.

The file doesn’t specify the currency, the scale of the loan amount or the period the income covers. I’d only use this ratio to compare applications in this file. It can’t tell me how much someone pays each month.

## How much does income tell me?

I narrowed it down to 169 applicants earning between 3,000 and 5,000. Even in that group, the middle 90% of requests ranged from about 70 to 196.

![Scatter plots comparing applicant income, coapplicant income and requested amounts](charts/scatter_pairs.png)

Across all 367 applications, the median request was 125. The correlation with loan amount was 0.49 for applicant income and 0.53 for combined income. I checked the second number again without the five amounts I’d filled in. It still rounded to 0.53.

## What I could check

The CSV has no approval decisions, so I can’t calculate an approval rate. I could check how [requests varied by area](outputs/property_area_summary.csv), how [missing values](outputs/missing_values.csv) affected the comparisons and which [large requests](outputs/iqr_summary.csv) were worth a closer look.

[Raw data](loan_sanction_test.csv) · [Cleaned data](outputs/loan_applications_cleaned.csv) · [Group medians](outputs/group_medians.csv) · [All tables](outputs/) · [All charts](charts/)

## Run it yourself

In Colab, open the notebook, upload `loan_sanction_test.csv` to the Files panel and choose **Runtime → Run all**.

To run it locally, keep the CSV beside the notebook and run these commands from the project folder.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab loan_approval_analysis.ipynb
```

Running all cells writes nine CSVs to `outputs/`, saves 13 plots in `charts/` and creates `charts.zip`.
