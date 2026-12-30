# Home loan applications

I wanted to see how much people asked to borrow when they had similar incomes. The [CSV](loan_sanction_test.csv) has 367 applications and no approval decisions, so I could only compare the requests.

[Notebook](loan_approval_analysis.ipynb) · [Data notes](data/README.md) · [Cleaned data](outputs/loan_applications_cleaned.csv) · [Tables](outputs/) · [Charts](charts/)

## 1. Univariate analysis

### Missing values

If I dropped every row with a blank, I'd lose 78 applications. Only five were missing the loan amount. I filled those with the median of 125 and kept all 367 rows.

All five missing amounts were in the married group. I checked the median request before and after filling the blanks. It changed from 131 to 130 for married applicants and stayed at 118 for unmarried applicants.

### Income and loan amounts

The median applicant income was 3,786. The largest was 72,529, which pulled the mean up to 4,806. I kept those high values and stopped the histograms at the 99th percentile so I could see the rest.

![Applicant income, coapplicant income and loan amounts up to the 99th percentile](charts/histograms_income_and_loan.png)

I saw a cluster between 3,000 and 5,000 and fewer values above 8,000. I used `pd.cut` to compare four income groups. I included both applicants with zero income because both had a positive coapplicant income.

## 2. Bivariate analysis

### How much did people ask for at similar incomes?

| Applicant income | Applications | Median amount requested |
|---|---:|---:|
| Under 3,000 | 104 | 109 |
| 3,000–5,000 | 169 | 126 |
| 5,001–8,000 | 60 | 145.5 |
| Over 8,000 | 34 | 216.5 |

Even in the 3,000–5,000 group, the middle 90% of requests ranged from 70 to about 196. I checked whether the coapplicant's income helped explain the difference.

![Income and loan requests, with the number of points outside each chart](charts/scatter_pairs.png)

The correlation with the amount requested was 0.49 for applicant income and 0.53 for combined income. I checked the second figure again using only the 362 recorded loan amounts. It still rounded to 0.53.

[Check the correlations](outputs/pearson_income_correlations.csv) · [Compare the ranks](outputs/spearman_income_correlations.csv)

## 3. Multivariate analysis

### What changed when I included coapplicant income?

I looked at the 169 applicants earning 3,000 to 5,000 again.

| Coapplicant income | Applications | Median request |
|---|---:|---:|
| Zero | 74 | 110 |
| Above zero | 95 | 140 |

![Median requests by applicant income and whether coapplicant income was positive](charts/income_and_coapplicant.png)

The order changed above 8,000. Only eight applications in that group had a positive coapplicant income, so I'd be careful about reading too much into it.

### Who asked for more relative to income?

I divided each request by the combined income and multiplied by 1,000. Then I compared the [medians](outputs/group_medians.csv).

| Group | Applications | Median combined income | Median request | Median request per 1,000 of income |
|---|---:|---:|---:|---:|
| Graduate | 283 | 5,509 | 130 | 23.8 |
| Non-graduate | 84 | 4,483 | 120.5 | 26.6 |
| Married | 233 | 5,474 | 130 | 24.3 |
| Unmarried | 134 | 4,769 | 118 | 24.2 |

Graduates asked for larger amounts, but non-graduates asked for more per 1,000 of income. The file doesn't specify the currency or the income period, so I only used this ratio to compare applications.

### Why are there two percentages for urban applications?

I counted 112 credit flags coded 1 in the urban group. The [chart](charts/stacked_area_credit.png) includes all 140 applications, giving 80%. The [area table](outputs/property_area_summary.csv) only counts the 130 with a recorded flag, giving 86.2%. The source doesn't confirm what the codes mean.

## What I found

For applicants earning 3,000 to 5,000, the median request was **30 higher** when coapplicant income was above zero. I also noticed that the gap between married and unmarried applicants almost disappeared when I compared requests per 1,000 of income.

## Run the notebook

In Colab, upload `loan_sanction_test.csv` to the Files panel and choose **Runtime → Run all**.

To run it locally, keep the CSV beside the notebook. From the project folder, run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab loan_approval_analysis.ipynb
```

The notebook saves nine CSVs in `outputs/`, 14 plots in `charts/` and a copy of the plots in `charts.zip`.
