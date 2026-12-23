# Data dictionary and cleaning notes

Each row in [loan_sanction_test.csv](../loan_sanction_test.csv) represents one home loan application. The Skill Circle assessment supplied 367 rows and 12 columns. All application IDs are unique. The source has no approval decision, payment history or date of application.

## What I did with the original columns

| Column | What it records | Missing in the CSV | Treatment in the notebook |
| --- | --- | ---: | --- |
| `Loan_ID` | Application identifier | 0 | Used to check duplicates and count rows |
| `Gender` | Recorded gender | 11 | Labelled blanks `Unknown` |
| `Married` | Marital status, Yes or No | 0 | Kept as recorded |
| `Dependents` | Number of dependents | 10 | Filled blanks with the mode, 0. Ordered the categories 0, 1, 2 and 3+ |
| `Education` | Graduate or Not Graduate | 0 | Kept as recorded |
| `Self_Employed` | Self-employment status, Yes or No | 23 | Filled blanks with the mode, No |
| `ApplicantIncome` | Main applicant’s income | 0 | Kept both zeros. Both rows have positive coapplicant income |
| `CoapplicantIncome` | Recorded coapplicant income | 0 | Retained 156 zeros. A zero does not establish whether there was a coapplicant |
| `LoanAmount` | Requested amount | 5 | Used the median of the 362 recorded requests, 125 |
| `Loan_Amount_Term` | Recorded duration | 6 | Filled blanks with 360, the most common duration |
| `Credit_History` | Binary credit history flag | 29 | Left blanks in the numeric column |
| `Property_Area` | Urban, Semiurban or Rural | 0 | Used as a category. The file contains no map coordinates or place names |

The original file has 84 blanks across 78 rows. The [cleaned export](../outputs/loan_applications_cleaned.csv) retains all 367 applications. Use the original file and `Loan_ID` to identify which values were filled. The 29 missing credit flags stay blank in the numeric column.

## Columns added in the notebook

| Column | How I calculated it |
| --- | --- |
| `total_income` | Applicant income + coapplicant income |
| `loan_per_1000_income` | 1,000 × loan amount / combined income. All combined incomes are positive in this file |
| `credit_label` | The notebook calls 1 “Good history”, 0 “Poor history” and a missing value “Not reported”. The first two names are assumptions about the codes |

I kept all money fields in their original units. Currency, income period, loan scaling and term units are unconfirmed. The scaled ratio compares rows in this dataset. It cannot tell us the share of monthly income spent on repayments.

## How to read the tables

- Five imputed requests enter the reported medians and correlations. The three monetary IQR checks use all 367 rows after filling.
- The 99th percentile limits apply to selected charts only. Eleven rows exceed the limit in at least one pair-plot field. The pair plot therefore displays 356 rows.
- The credit chart uses every application in each property area. The `good_credit_pct` field in the [area summary](../outputs/property_area_summary.csv) uses the rows with a recorded credit flag. For Urban, the same 112 flags coded 1 give 80.0% of all 140 applications and 86.2% of the 130 with a recorded flag.
- [Group medians](../outputs/group_medians.csv) show the number of applications and medians calculated separately for each field. The ratio column takes the median of individual ratios.

The source file and its cleaned copy are included for reproducibility. The assignment materials do not specify redistribution terms.
