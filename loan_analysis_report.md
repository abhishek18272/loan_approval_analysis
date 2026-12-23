# Home loan applications

## Who applied for a home loan?

I looked at 367 applications to see how much people asked for and how those requests varied with income. The median request was 125. Among the 169 applicants earning between 3,000 and 5,000, the middle 90% of requests ranged from about 70 to 196.

The file has no approval decisions. I used the amounts as recorded because the currency, scaling and income period are unspecified.

### What the application forms showed

![Number of applications in each category after filling missing values](charts/bar_charts_categories.png)

Graduates accounted for 283 applications, and 233 applicants were married. The file records 286 men and 70 women. I kept the 11 missing gender entries in a separate group.

### Why I kept all 367 applications

Dropping every incomplete row would have removed 78 applications, even though only five were missing a loan amount. I checked the IDs and found no duplicates. I handled each of the six incomplete fields separately.

| Missing field | Blanks | How I handled it |
| --- | ---: | ---: |
| Gender | 11 | Labelled Unknown |
| Dependents / self-employment | 10 / 23 | Filled with 0 / No, the common values |
| Loan amount / term | 5 / 6 | Filled with 125 / 360 |
| Credit history | 29 | Kept blank and labelled Not reported |

The counts above include the filled values. For example, 200 applicants recorded zero dependents and another 10 had that value filled in. The chart therefore shows 210.

## How much did people ask for?

The highest income was 72,529. With a few large values pulling the mean up to 4,806, I used the median of 3,786 to describe a typical applicant.

![Income and loan amount pairs, with counts outside the displayed range](charts/scatter_pairs.png)

The axes stop at the 99th percentile. I calculated correlations on all 367 applications, including the five requests filled with the median.

### How closely did loan size track income?

| Compared with loan amount | Pearson | Spearman |
| --- | ---: | ---: |
| Applicant income | 0.49 | 0.40 |
| Coapplicant income | 0.15 | 0.21 |
| Combined income | 0.53 | 0.57 |

Combined income had the strongest link with loan size, both for linear correlation (Pearson) and ranks (Spearman). Of the 18 requests above the IQR threshold of 242.25, 13 also had an applicant income above its threshold of 8,354.

### What changed after I accounted for income?

| Group | Count | Median income¹ | Median request | Per 1,000² |
| --- | ---: | ---: | ---: | ---: |
| Graduate | 283 | 5,509 | 130 | 23.8 |
| Non-graduate | 84 | 4,483 | 120.5 | 26.6 |
| Married | 233 | 5,474 | 130 | 24.3 |
| Unmarried | 134 | 4,769 | 118 | 24.2 |

¹ Combined income. ² The median of 1,000 × request / combined income, calculated per application. The first two rows and the last two rows each cover all 367 applications.

Graduates asked for larger amounts at the median. Relative to combined income, non-graduates asked for more. For married and unmarried applicants, the difference nearly disappeared once I used the ratio.

## How did the three areas compare?

![Application count and medians for income and requested loan amount by property area](charts/property_area_comparison.png)

Urban had 140 applications, the most of the three areas. Rural had the highest median request at 130. Semiurban had the lowest at 123.5. The median request per 1,000 of combined income was almost the same across the three groups, ranging from 23.9 to 24.3.

### Why two percentages can describe the same group

![Credit history labels as a share of all applications in each area](charts/stacked_area_credit.png)

Of the 140 urban applications, 112 had a credit flag of 1 and 10 had no recorded flag. The chart uses all 140 applications, giving 80.0%. The area summary counts only the 130 recorded flags, giving 86.2%. Both figures use the same 112 records.

| Area | Flag 1 | Missing | All applications | Reported flags only |
| --- | ---: | ---: | ---: | ---: |
| Urban | 112 | 10 | 80.0% | 86.2% |
| Semiurban | 84 | 11 | 72.4% | 80.0% |
| Rural | 83 | 8 | 74.8% | 80.6% |

The last two columns show the share coded 1. The chart uses “Good history” for 1 and “Poor history” for 0. The source file does not define these labels, so I treat them as assumptions.


