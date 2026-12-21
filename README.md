# Predicting Sukuk Issuance Viability in Indonesia

[Read the portfolio report](https://machrizal2022.github.io/indonesia-sukuk-issuance/)

I used KSEI’s monthly securities and ownership records to look at how issue size, profit sharing rates and tenor relate to sukuk holdings in Indonesia. The analysis covers January 2023 to December 2024 and uses reported holdings relative to the original issue amount.

The report walks through the market patterns, the XGBoost model and the SHAP plots. The original model recorded RMSE of **0.09658**, MAE of **0.03365** and R² of **0.839390**.

The analysis uses 6,179 monthly observations after cleaning. [Merged KSEI dataset](https://github.com/machrizal2022/KSEI-Securities-Data-Sukuk-Transactions-Holdings/blob/main/sukuk_master_own.csv)

## Analysis workflow

The rendered notebook follows the analysis from data cleaning through model fitting, evaluation and SHAP. The HTML shows the R code alongside its original output and figures.

[View the workflow in HTML](https://machrizal2022.github.io/indonesia-sukuk-issuance/workflow.html) · [Open the R Markdown source](sukuk-issuance.Rmd)
