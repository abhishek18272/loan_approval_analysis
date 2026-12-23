# Who applies for a home loan, and how large are their requests?

[Python notebook](loan_approval_analysis.ipynb) · [Read the report](loan_analysis_report.md) · [PDF report](loan_analysis_report.pdf) · [Data dictionary](data/README.md)

I looked at **367 home loan applications** to see how much people asked for and how their requests compared with their income. One comparison changed how I read the results. Graduates asked for larger amounts at the median, but non-graduates asked for more relative to their combined income.

The Skill Circle assignment is called *Loan Approval Analysis*. The supplied test file contains application details only. It has no `Loan_Status` field, so I can describe what people requested and leave the question of who got approved open.

## How much did people ask for?

The median loan request was **125** and the median combined income was **5,205** in the file’s units. Applicant income and loan amount had a Pearson correlation of 0.49. Adding coapplicant income brought it to 0.53.

I also checked how much requests varied within a narrower income range. Among 169 applicants earning 3,000 to 5,000, the middle 90% of requests ranged from about **70 to 196**. People reporting similar incomes still asked for very different amounts.

![Three scatter plots comparing income and loan requests. Each panel shows how many points are outside its axes.](charts/scatter_pairs.png)

## What changed when I included income?

For each application, I divided the requested amount by the combined income and multiplied by 1,000. Then I took the median of those individual ratios within each group. The file leaves currency, scaling and income period unspecified, so this measure only compares requests within the sample.

| Group | Applications | Median combined income | Median request | Median request per 1,000 of income |
| --- | ---: | ---: | ---: | ---: |
| Graduate | 283 | 5,509 | 130 | 23.8 |
| Non-graduate | 84 | 4,483 | 120.5 | 26.6 |
| Married | 233 | 5,474 | 130 | 24.3 |
| Unmarried | 134 | 4,769 | 118 | 24.2 |

The difference between married and unmarried applicants almost disappeared once I compared requests relative to income. The difference between the two education groups went in the opposite direction. Each pair of rows covers the same 367 applications.

## Which property area had the most applications?

Urban had the most applications (140). Rural had the largest median request (130), followed by urban (125) and semiurban (123.5). The median request per 1,000 of combined income ranged from 23.9 to 24.3 across the three areas.

![Application counts, median combined incomes and median requests across property areas](charts/property_area_comparison.png)

## How I handled the data

- **Missing fields.** There were 84 blanks across 78 applications. I labelled 11 missing gender entries as Unknown. I filled missing dependents and self-employment values with their most common categories, five missing loan amounts with 125 and six missing terms with 360. All 367 IDs were unique.
- **Credit history.** I kept 29 missing credit flags separate. For example, 112 urban applications had a flag of 1. That’s 80.0% of the 140 urban applications or 86.2% of the 130 with a recorded flag. Both percentages appear in the analysis.
- **Outliers.** The interquartile range rule flagged 18 loan requests above 242.25. Of these, 13 also had unusually high applicant income. I kept all rows for the summaries. Selected plots stop at the 99th percentile so the main cluster is easier to see.
- **Scope.** The file has three property area categories and no geographic coordinates or place names. I used grouped comparisons for the geography section. The credit flag labels are assumptions explained in the data dictionary.

Before using these findings to study loan decisions, I’d ask for the actual decision on each application and confirm the units used for income and loan amount.

## Explore the analysis

| Notebook sections | Files |
| --- | --- |
| 1–3 · Structure and cleaning | [Raw CSV](loan_sanction_test.csv), [missing values](outputs/missing_values.csv), [cleaned CSV](outputs/loan_applications_cleaned.csv), [numeric summary](outputs/numeric_summary.csv) |
| 4 · Distributions | [Histograms](charts/histograms_income_and_loan.png), [box plots](charts/boxplots_income_and_loan.png), [IQR checks](outputs/iqr_summary.csv) |
| 5 · Applicant profile | [Category counts](charts/bar_charts_categories.png), [composition](charts/pie_charts_composition.png) |
| 6 · Income and requested amount | [Scatter plots](charts/scatter_pairs.png), [pair plot](charts/pair_plot.png), [loan amounts by group](charts/loan_amount_by_group.png), [income by group](charts/income_by_group.png), [group medians](outputs/group_medians.csv) |
| 7 · Relationships | [Heatmap](charts/correlation_heatmap.png), [correlations](outputs/correlation_matrix.csv), [Pearson](outputs/pearson_income_correlations.csv), [Spearman](outputs/spearman_income_correlations.csv) |
| 7 · Group composition | [Education by area](charts/stacked_area_education.png), [dependents by marital status](charts/stacked_married_dependents.png), [credit history by area](charts/stacked_area_credit.png) |
| 8 · Property areas | [Area comparison](charts/property_area_comparison.png), [area summary](outputs/property_area_summary.csv) |

## Run the project

The notebook includes saved outputs. To run it locally, extract the project, open a terminal in the folder containing this README and use Python 3.10 or later.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab loan_approval_analysis.ipynb
```

Choose **Run → Run All Cells**. Keep `loan_sanction_test.csv` beside the notebook. In Google Colab, open the notebook and upload the CSV to the Files panel at `/content/loan_sanction_test.csv`, then select **Runtime → Run all**.

The last cell writes nine CSV files to `outputs/` and creates `charts.zip` from the 13 figures in `charts/`. The notebook uses pandas, NumPy, Matplotlib, Seaborn and SciPy. See [requirements.txt](requirements.txt) for the package versions.
