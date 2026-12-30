# E-commerce landing-page A/B test

An Udacity data analytics project examining whether a new landing page provides enough evidence of improved conversions to justify rollout.

## Business question

Should an e-commerce company adopt a new page, retain the existing page or gather more experimental evidence?

## Approach

- Check missing values, duplicated users and inconsistent treatment/page assignments.
- Compare conversion rates between treatment and control groups.
- Simulate the null distribution using repeated sampling.
- Use a two-proportion z-test and logistic regression to examine the result.

## Findings from the original notebook

| Group | Observed conversion rate |
|---|---:|
| Control / old page | 12.04% |
| Treatment / new page | 11.88% |

The notebook's reported one-sided proportion test has a p-value of approximately **0.905** for the new page outperforming the old page. These observed results do not support rolling out the new page on conversion performance alone.

## Explore the analysis

- [Jupyter notebook](Analyze%20AB%20Test%20Results.ipynb)
- [Rendered HTML analysis](Analyze%20AB%20Test%20Results.html)

The notebook references the original course data (`ab_data.csv` and country data); these files are not included in this repository. Results are preserved from the original coursework and have not been independently rerun.

**Skills:** Python, pandas, NumPy, hypothesis testing, statistics, logistic regression and data interpretation.

[Portfolio](https://shwetasingh.dev)
