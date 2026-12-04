# E-commerce Sales and Exchange Rates (Olist + FX) — `CS414`

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Course](https://img.shields.io/badge/Course-CS414-0A66C2)](.)
[![Track](https://img.shields.io/badge/Track-Data%20Science%20%7C%20Track%201-2EA44F)](.)
[![Pipeline](https://img.shields.io/badge/Pipeline-4%20Stages-6F42C1)](.)

A reproducible data pipeline built on the **Brazilian Olist E-Commerce** dataset enriched with **live exchange rates (FX)** from the Frankfurter API. The pipeline covers multi-table merging with geolocation data, programmatic cleaning, exploratory data analysis (EDA) with business insights, and missing value analysis with imputation comparisons on `review_score`.

---

## 1. Description

This project builds a reproducible data pipeline on the Brazilian Olist e-commerce dataset, enriched with exchange rates:

- **Merge:** Combine the Olist relational tables with geolocation data and live exchange rates.
- **Clean:** Clean and transform the dataset programmatically.
- **EDA:** Explore patterns, trends, and distributions to extract actionable business insights.
- **Missing Values & Imputation:** Diagnose missingness and compare imputation strategies on `review_score`.

> **Main Findings:**  
> `[FILL IN: your own conclusions and interpretation after reading the notebook outputs]`

---

## 2. Project Structure

```text
Data science_Track1/
├── README.md
├── requirements.txt
├── CS414_Track1_Step1_merge_geo.ipynb
├── CS414_Track1_Step2_cleaning.ipynb
├── CS414_Track1_Step3_EDA_insights.ipynb
├── CS414_Track1_Step4_missing_imputation.ipynb
├── report.pdf
├── figures/                 # Plots saved by Step 3 (10 figures) and other steps
└── data/
    ├── raw/                   # Olist CSVs (as downloaded, never edited)
    └── processed/             # Files produced by the notebooks
---

## 3. Data Sources and Licences

| Source | What We Use | Link | Licence |
| :--- | :--- | :--- | :--- |
| **Olist Brazilian E-Commerce Public Dataset (Kaggle)** | 8 CSV files (`orders`, `items`, `payments`, `reviews`, `customers`, `sellers`, `products`, `category translation`) plus the geolocation CSV | `[FILL IN: Kaggle link]` | `[FILL IN: check the licence shown on the Kaggle dataset page]` |
| **Frankfurter API (Exchange Rates)** | Live exchange rates fetched with `requests` in Step 1 | [https://frankfurter.dev](https://frankfurter.dev) | `[FILL IN: check the terms on the Frankfurter site]` |

- Data in `data/raw/` is kept **exact as downloaded** and never edited.
- All generated datasets and artifacts are written to `data/processed/` (and `figures/` for plots).

---

## 4. Pipeline and Outputs

| Step | Stage | Notebook | Output |
| :---: | :--- | :--- | :--- |
| **1** | Merge | `CS414_Track1_Step1_merge_geo.ipynb` | `merged_olist_fx.csv` (**112,650 rows**, **44 columns**) |
| **2** | Cleaning | `CS414_Track1_Step2_cleaning.ipynb` | `clean_olist_fx.csv` (**112,647 rows**, **57 columns**) |
| **3** | EDA | `CS414_Track1_Step3_EDA_insights.ipynb` | **10 figures** in `figures/`, with business insights |
| **4** | Missing Values | `CS414_Track1_Step4_missing_imputation.ipynb` | `missingno` plots, and a comparison of **deletion**, **median imputation**, and **KNNImputer** on `review_score` |

> **Results Summary:**  
> See the notebook outputs. `[FILL IN: the numbers you quote in your report, copied from the notebook output]`

---

## 5. How to Run

### Prerequisites
- Install **Python 3.10 or newer**.

### Setup Environment & Dependencies
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

### Execution Steps
1. **Prepare raw data:** Put the Olist CSV files in `data/raw/`. The folder name and file names must match what Step 1 reads.  
   `[FILL IN: confirm the file names in Step 1]`
2. **Run in order:** Execute the notebooks sequentially using **Restart and Run All** in each:
   - `CS414_Track1_Step1_merge_geo.ipynb`
   - `CS414_Track1_Step2_cleaning.ipynb`
   - `CS414_Track1_Step3_EDA_insights.ipynb`
   - `CS414_Track1_Step4_missing_imputation.ipynb`
3. **Network & offline notes:** Step 1 calls the Frankfurter API, so it requires an internet connection.  
   `[FILL IN: say whether rates are saved in data/raw/ so the run can be repeated offline]`
4. **Working directory:** All paths are relative to the project folder. Launch Jupyter from the project root (`Data science_Track1/`). In **Google Colab**, upload the `data/` folder into the session first.

---

## 6. AI Use

- AI tools were used to help write code and explanatory text across the notebooks.
- Code cells written or edited with AI help start with the comment `# AI-assisted`.
- Notebook markdown text was also drafted with AI help.
- The full **AI-Use Log** (`tool`, `task`, `what we changed`, `how we verified`) is included in the report appendix (`report.pdf`).

> **Verification & Edits by Team:**  
> `[FILL IN: what each team member checked and changed themselves]`

---

## 7. Team Contributions

| Member | Part |
| :--- | :--- |
| **Mohamed Gamal** | **Step 1 (Data Merging & FX Integration)** — Merged the 8 Olist CSV tables with geolocation data, integrated live exchange rates via the Frankfurter API, and structured the repository pipeline (`merged_olist_fx.csv`). |
| **Abdrahman Waleed** | **Step 2 (Data Cleaning & Preprocessing)** — Handled duplicates, data types, outliers, and feature formatting to produce `clean_olist_fx.csv`. |
| **Ahmed Abo Elkher** | **Step 3 (EDA — Sales, Revenue & FX Trends)** — Analyzed order volume, revenue trends, and exchange rate impacts, generating core visualizations in `figures/`. |
| **Ahmed Hagras** | **Step 3 (EDA — Geographic, Delivery & Product Insights)** — Explored regional distribution, delivery performance, and top product categories, contributing to the 10 EDA figures. |
| **Doaa Ahmed** | **Step 4 (Missing Values Diagnosis & Deletion Analysis)** — Visualized missingness patterns using `missingno` and evaluated listwise/column deletion effects. |
| **Fares Salama** | **Step 4 (Imputation Methods Comparison)** — Implemented and compared median imputation and `KNNImputer` on `review_score` to select the optimal strategy. |
| **Shahd Tamer** | **Report Compilation, AI-Use Log & QA Verification** — Compiled `report.pdf`, verified end-to-end notebook reproducibility (`Restart and Run All`), and documented the AI-Use Log. |
```
```
