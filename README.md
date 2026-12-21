# Predicting Sukuk Issuance Viability in Indonesia

[Read the report](https://machrizal2022.github.io/indonesia-sukuk-issuance/)

I used KSEI’s monthly securities and ownership records to look at how issue size, profit sharing rates and tenor relate to sukuk holdings in Indonesia. The analysis covers January 2023 to December 2024 and uses reported holdings relative to the original issue amount.

The report walks through the market patterns, the XGBoost model and the SHAP plots. The original model recorded RMSE of **0.09658**, MAE of **0.03365** and R² of **0.839390**.

The analysis uses 6,179 monthly observations after cleaning. [Merged KSEI dataset](https://github.com/machrizal2022/KSEI-Securities-Data-Sukuk-Transactions-Holdings/blob/main/sukuk_master_own.csv)
