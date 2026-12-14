# Juan Diego Carreño Vásquez

**Data Science student · Data engineering and analytics**

I am a Data Science student at Pontificia Universidad Javeriana (Bogotá, Colombia) and a Retail Sales and Marketing Intern at Intel. I like building the whole path from raw data to a decision: extracting and validating data, modeling it in SQL and Spark, and turning it into reports and models that people can use.

Spanish (native) · English (C1) · Open to internships in data engineering, analytics and data science.

## Featured projects

### [LATAM Laptop Price Tracker](https://github.com/juandgocv/laptop-price-etl)
Daily ETL pipeline that scrapes laptop listings from a public practice site, converts prices into six LATAM currencies and publishes tested data marts for Power BI.
- Runs every day on GitHub Actions: extract, validate, load into PostgreSQL, model with dbt, export and commit the new snapshot.
- Two layers of data quality: pre-load checks with a JSON report per run, plus generic and singular dbt tests.
- Marts for brand share, Intel vs AMD CPU share, segment prices and top price movers, consumed by a Power BI report.

`Python` `PostgreSQL` `dbt` `GitHub Actions` `Docker` `Power BI`

### [TRM and COLCAP Lakehouse](https://github.com/juandgocv/trm-colcap-lakehouse)
Medallion lakehouse on Databricks that joins the Colombian exchange rate (TRM) with the COLCAP stock index. It is the data foundation of my undergraduate thesis on COLCAP volatility.
- Incremental and idempotent loads with Auto Loader, watermarks and `MERGE` on content hashes.
- Configurable data quality gates between layers, with every run and rule result logged to ops tables.
- Gold layer with returns, realized volatility, rolling correlation and lagged features for time series modeling.

`Databricks` `PySpark` `Delta Lake` `Unity Catalog` `GitHub Actions`

### [Data Science Portfolio](https://github.com/juandgocv/Repositorio-de-Juan-Diego)
Academic projects with code and written reports, including:
- **Driver alertness prediction:** LightGBM and XGBoost ensemble with an out-of-fold AUC of 0.987 on 350K records.
- **COLCAP vs. TRM causal inference:** Granger causality and cointegration tests on 4,524 daily observations.
- **Chest X-ray classification:** convolutional neural network for Normal, Pneumonia and COVID-19 images.
- Also: customer segmentation with K-Means, regression and PCA in R, sentiment analysis, database design and data structures in C++.

## Skills

- **Languages:** Python, SQL, R, C++
- **Data engineering:** PostgreSQL, dbt, PySpark, Delta Lake, Databricks, GitHub Actions, Docker
- **Machine learning and statistics:** pandas, scikit-learn, LightGBM, XGBoost, TensorFlow/Keras, statsmodels, time series and causal inference
- **Business intelligence:** Power BI (DAX, Power Query), Excel
- **Practices:** data quality testing, CI with pytest and ruff, incremental and idempotent pipelines, clear documentation

## Certifications

- Bloomberg Market Concepts (2026)
- McKinsey.org Forward Program (2026)

## Currently

Working on my undergraduate thesis, which models COLCAP volatility using the TRM as an explanatory variable.

## Contact

[LinkedIn](https://www.linkedin.com/in/juandiegocv/) · [jdcarrenov@gmail.com](mailto:jdcarrenov@gmail.com)
