# QM640 Capstone — Identifying the Key Factors Influencing Residential Property Values Across U.S. Metropolitan Areas Using Zillow Housing Market Indicators

Walsh College, QM640 Data Analytics Capstone. Author: Alagarsamy Thavamani.

## Problem

Real estate companies, mortgage lenders, and housing policymakers have access to several
Zillow-published housing market indicators (home values, inventory, sales activity, listing
liquidity, market sentiment), but no integrated, statistically validated framework explaining
how these indicators jointly relate to residential property values across different types of
U.S. metropolitan markets. This project builds that framework using classical hypothesis
testing (regression, correlation, ANOVA) alongside a machine learning benchmark, with an
emphasis on interpretable business insight rather than prediction accuracy alone.

Full problem statement, research questions, hypotheses, sample size calculations, and planned
analytic approach: see [`reports/QM640_Synopsis_Draft.docx`](reports/QM640_Synopsis_Draft.docx).

## Dataset source

Five official Zillow Research monthly housing-market indicator files, publicly available at
<https://www.zillow.com/research/data/> (Zillow Group, 2026):

| File | Metric |
|---|---|
| `Metro_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv` | Zillow Home Value Index (ZHVI) — target variable |
| `Metro_invt_fs_uc_sfrcondo_sm_month.csv` | For-sale inventory |
| `Metro_sales_count_now_uc_sfrcondo_month.csv` | Sales count (nowcast) |
| `Metro_mean_doz_pending_uc_sfrcondo_sm_month.csv` | Mean days to pending |
| `Metro_market_temp_index_uc_sfrcondo_month.csv` | Market Heat Index |

Raw files are included as-is under `data/raw/` (all five together total ~6 MB, well within
GitHub's file size limits). These are Zillow's own public research exports; no license
restricts redistribution of the CSVs themselves, but please verify current terms at the link
above before reusing this repository outside an academic context.

## Processed dataset

`data/processed/master_housing_dataset_v2.csv` — 9,900 rows × 21 columns. One row = one
U.S. metro (Top 100 by Zillow's SizeRank) × one month, March 2018 to May 2026. Built by
`notebooks/01_preprocessing.ipynb` (wide-to-long conversion + merge) and refined by
`notebooks/02_v2_refinement.ipynb` (Top-100 metro filter, feature engineering). Full column
definitions are in `data/processed/data_dictionary_v2.csv` and reproduced as Table 2 of the
synopsis report.

## Reproducing this work

1. Open `notebooks/01_preprocessing.ipynb` in Google Colab and run top to bottom, uploading
   the five files in `data/raw/` when prompted. Produces `master_housing_dataset.csv`.
2. Open `notebooks/02_v2_refinement.ipynb`, upload the output of step 1, and run top to
   bottom. Produces `master_housing_dataset_v2.csv`, `data_dictionary_v2.csv`, and
   `summary_statistics_v2.csv` — matching the files already included in `data/processed/`.
3. Open `notebooks/03_eda.ipynb` for exploratory analysis on the processed dataset.

All three notebooks are self-contained (library imports, upload handling, and save/download
steps included) and require no manual edits to run.

## Repository structure

```
.
|-- data
|   |-- processed
|   |   |-- data_dictionary_v2.csv
|   |   |-- master_housing_dataset_v2.csv
|   |   `-- summary_statistics_v2.csv
|   `-- raw
|       |-- Metro_invt_fs_uc_sfrcondo_sm_month.csv
|       |-- Metro_market_temp_index_uc_sfrcondo_month.csv
|       |-- Metro_mean_doz_pending_uc_sfrcondo_sm_month.csv
|       |-- Metro_sales_count_now_uc_sfrcondo_month.csv
|       `-- Metro_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv
|-- images
|   |-- 01_shape_head.png
|   |-- 02_info.png
|   |-- 03_describe.png
|   |-- 04_missing_values.png
|   `-- 05_target_distribution.png
|-- notebooks
|   |-- 01_preprocessing.ipynb
|   |-- 02_v2_refinement.ipynb
|   `-- 03_eda.ipynb
`-- reports
   `-- QM640_Synopsis_Draft.docx

7 directories, 17 files
```

## Status

Synopsis stage (data identification, preprocessing, and feature engineering complete).
Statistical hypothesis testing (RQ1–RQ3) and the machine learning benchmark (RQ4) are the
next phase, per the timeline in the synopsis report.