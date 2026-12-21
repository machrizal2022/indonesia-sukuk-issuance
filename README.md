# Indonesian sukuk holdings and issue terms

[Download the full report](https://github.com/machrizal2022/indonesia-sukuk-issuance/raw/refs/heads/main/sukuk-issuance.html) · [Read the R Markdown](sukuk-issuance.Rmd) · [Check the results](results/metrics.csv)

I wanted to know how much the terms of a sukuk issue could tell me about the share of its original amount that appears in investor holdings. The first model looked promising. Then I checked which securities it had already seen.

**418 security codes appeared in both the training and test sets** when I split the data at random by row. A sukuk listed in March can appear again in April with the same issue size, rate and maturity. What happens if the model has to estimate holdings for an unfamiliar security?

![XGBoost mean absolute error rose from 3.61 percentage points for random rows to 8.10 for unseen securities. The training mean scored 15.49 and 15.59 respectively.](results/model-comparison.png)

## What changed when I held out entire securities

I reserved 121 security codes for testing and kept all their monthly observations together. On these 1,192 records, XGBoost missed the recorded ratio by **8.10 percentage points** on average. Predicting the training mean for every record missed by **15.59 points**.

| XGBoost evaluation | Training rows | Test rows | Codes in both sets | MAE (percentage points) | RMSE (percentage points) | R² |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Random rows | 4,943 | 1,236 | 418 | 3.61 | 9.77 | 0.836 |
| Unseen securities | 4,987 | 1,192 | 0 | 8.10 | 16.75 | 0.517 |

I would use the second result when discussing an unfamiliar security. The two tests cover the same 24 months, and an issuer can appear in both sets. Forecasting a later period or assessing a new issuer would require a different test.

## What the data measures

I joined KSEI's [master securities files](https://www.ksei.co.id/en/publication/data-and-statistics/effect-static) and [ownership reports](https://www.ksei.co.id/en/publication/data-and-statistics/securities-ownership) for January 2023 through December 2024. The [merged data](https://github.com/machrizal2022/KSEI-Securities-Data-Sukuk-Transactions-Holdings/blob/fe2dfea4b294d54318675e9f31f955940e5730d9/sukuk_master_own.csv) contains 29,013 rows. The instrument filter keeps 9,022. After handling missing rates and checking the amounts, 6,179 monthly records remain across 601 security codes. All retained amounts are in rupiah.

For each observation I add local and foreign holdings across nine investor categories, divide by the original issue amount and cap the result at 100%. If investors hold Rp80 billion of a Rp100 billion issue, the ratio is 80%. The monthly snapshot cannot tell me how many orders investors placed at launch.

**83.6% of observations reach the cap.** A model that predicts a high ratio will often be close. The harder cases are securities with smaller recorded holdings. The residual plots in the report show where the model overestimates them.

## Inside the model

I used five inputs from the security terms — original amount, recorded rate, tenor, payment frequency and estimated number of payments. The report explores outliers and sector differences, then uses linear regression to check for overlapping information. I excluded ownership totals and measures calculated from the response from the XGBoost inputs.

Five-fold cross-validation on the training data selected 123 boosting rounds for the row split and 84 for the security split. The second run also kept securities together within each validation fold. Each comparison uses one seeded split.

Issue size accounted for 51.2% of the model's gain on the security split. It also enters the denominator of the ratio. That makes it useful for prediction, but the ranking alone tells us little about how changing issue size would affect demand. The report uses SHAP to trace how the model arrived at individual estimates.

## Reproduce the analysis

Download the HTML report above and open it in a browser to read it offline. To run the code, clone this repository and start R in its root folder. I tested the report on Windows with R 4.5.1, XGBoost 1.7.11.1 and shapviz 0.10.2. RStudio includes Pandoc, which the HTML render requires.

```r
install.packages(c(
  "rmarkdown", "knitr", "dplyr", "readr", "lubridate", "stringr",
  "ggplot2", "patchwork", "xgboost", "shapviz", "janitor", "visdat",
  "reshape2", "gridExtra", "psych", "corrplot", "car"
))
rmarkdown::render("sukuk-issuance.Rmd")
```

On the first run the notebook downloads a fixed version of the CSV into `data/`. It writes the [comparison figure](results/model-comparison.png) and [metrics](results/metrics.csv) to `results/`. MAE and RMSE in the CSV are fractions. Multiply by 100 to obtain the percentage points in the table.

The [initial exploration](analysis/initial-exploration.Rmd) records how the project started. That version used the test set for early stopping. The main notebook selects the number of rounds using training folds alone, so the scores above come from the revised evaluation.

[Explore the companion Shiny dashboard](https://machman.shinyapps.io/Indonesia_Sukuk_Insight_and_Forecast/) for a broader view of the Indonesian sukuk market.
