# Data

The raw data is not stored here because the files are too large for GitHub (183 MB).

**Source:** CFPB Consumer Complaint Database
https://www.consumerfinance.gov/data-research/consumer-complaints/

**Filters used:** Date received 1 Jan 2025 to 31 Oct 2026; nine products (credit card, checking or savings account, money transfer / virtual currency, mortgage, vehicle loan or lease, student loan, payday / personal / title / advance loan, prepaid card, debt or credit management). Credit reporting and debt collection were excluded.

**Download:** the site limits filtered downloads to 100,000 rows, so the data was downloaded in 7 files by date range and combined into one file called `cfpb_complaints.csv` (644,799 rows, 15 columns). Put that file in the same folder as the notebook.

`sample_cfpb_complaints_5000.csv` is the first 5,000 rows, for a quick look.
