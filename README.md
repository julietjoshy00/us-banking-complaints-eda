# us-banking-complaints-eda
# US Consumer Banking Complaints: Risk Hotspots (CFPB, 2025-2026)

Exploratory data analysis of 640,239 consumer complaints about banks, cards and loans, published by the US Consumer Financial Protection Bureau (CFPB). Built in Python as a final project for an AI-driven data analytics course.

## Problem
Complaints are an early warning of lost trust and compliance risk, but organizations often see only raw counts. This project finds where problems concentrate: which products, issues and companies drive them, how volumes change over time, and how companies respond.

## Key findings
- A **10-day burst (15 to 24 Jan 2025) holds 10.3% of all complaints**, concentrated in two companies and mainly money transfer products.
- **Two student loan servicers cause 54.5% of all late responses.** Without them, the student loan late rate drops from 31.4% to 1.6%.
- **Relief depends on the product:** 29.4% for credit cards against 1.6% for student loans.
- The **top 10 companies hold 46.4% of complaints.** Block, Inc. has 9.6% of complaints and ends only 0.1% with relief.
- Complaint volume is **22.0% higher** in Feb to Oct 2026 than in the same months of 2025.

## Data
CFPB Consumer Complaint Database, 1 Jan 2025 to 31 Oct 2026, nine banking products (credit reporting and debt collection excluded). 644,799 raw rows and 15 columns; 640,239 rows and 29 columns after cleaning. See `data/README.md` for how to get the data.

## What I did
- **Cleaning:** removed 4,560 duplicates (from overlapping downloads), fixed date types, turned privacy-masked ZIP codes into missing values, filled about 1.1M missing cells with documented rules, and created 14 new features.
- **Outliers:** IQR method on time to company and on complaints per day, with all values kept.
- **Analysis:** univariate, bivariate and multivariate analysis with `groupby`, pivot tables, Spearman correlation and chi-square tests (Cramer's V).
- **Visualization:** 16 charts with Matplotlib, Seaborn and Plotly.

## How to run
1. Clone this repository.
2. `pip install -r requirements.txt`
3. Put `cfpb_complaints.csv` in the same folder as the notebook (see `data/README.md`).
4. Open the notebook in Jupyter and run all cells.

## Limitations
US data, so it does not describe Indian banks. A complaint is a reported problem, not proven wrongdoing. Counts depend on company size. The analysis is descriptive and does not explain causes.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, Jupyter.

## Author
Juliet Joshy
