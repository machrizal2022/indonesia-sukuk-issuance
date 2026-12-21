# Predicting Sukuk Issuance Viability in Indonesia

[View the HTML report](https://machrizal2022.github.io/indonesia-sukuk-issuance/) · [Read the original project notebook](sukuk-issuance.Rmd)

I looked at how issue size, profit-sharing rates, and tenor relate to sukuk subscriptions in Indonesia. I combined monthly securities and ownership records from KSEI for 2023 and 2024. In the notebook, I estimate a subscription ratio by dividing reported ownership by the original issue amount and capping the result at 100%. The ratio reflects the holdings recorded on each reporting date.

## What I did

I cleaned the merged records, combined local and foreign holdings, and calculated tenor and payment frequency. I then explored missing values, outliers, monthly trends, and differences across sectors. The notebook uses linear regression to examine the relationships between variables and XGBoost to estimate the subscription ratio. It also includes residual plots, feature importance, the first decision tree, and SHAP plots.

## Results from the original project

| Metric | Reported value |
| --- | ---: |
| RMSE | 0.09658 |
| MAE | 0.03365 |
| R² | 0.8394 |

Issue size had the highest gain in the original XGBoost model, followed by the profit-sharing rate and tenor. The notebook used a random 80/20 row split and monitored the test set during training. These scores describe that run.

## Data and notebook

The R Markdown reads the merged CSV directly from GitHub. The notebook contains the analysis code, chart definitions, and reported results. To work through the code, open the R Markdown in RStudio and run the sections in order. Internet access is needed to load the CSV.

[Original R Markdown](sukuk-issuance.Rmd) · [Merged KSEI dataset](https://github.com/machrizal2022/KSEI-Securities-Data-Sukuk-Transactions-Holdings/blob/main/sukuk_master_own.csv)
