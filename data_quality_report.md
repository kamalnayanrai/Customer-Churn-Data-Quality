# Customer Churn — Data Quality and Exploratory Analysis

## 1. Project note
This project uses a **synthetic practice dataset** generated for demonstration because the official assignment CSV and data guide were not supplied. It is not represented as the course-provided dataset. If the assignment requires the official file, replace `customer_churn_raw.csv` with that file and rerun the notebook.

## 2. Initial inspection
- Raw rows: 505
- Columns: 10
- Exact duplicate rows detected: 5
- Columns with missing values: 3
- Missing-value counts: age: 12, monthly_charges: 10, payment_method: 7
- Data types and unique counts are profiled in the notebook.

## 3. Cleaning decisions
1. Removed exact duplicate rows only.
2. Trimmed leading/trailing spaces and normalized repeated spaces in categorical fields.
3. Converted numeric fields to numeric types.
4. Treated age outside 18–100, tenure outside 0–120 months, monthly charges outside 0–1000, and negative total charges as invalid and set them to missing.
5. Imputed numeric missing values with the column median and categorical missing values with the mode. These are explicit practice assumptions; a real project should confirm them against the supplied data guide and business context.
6. Did not delete records merely for being statistically unusual.

## 4. Cleaned dataset
- Rows after exact duplicate removal: 500
- Remaining missing values: 0
- Output: `cleaned_customer_churn.csv`

## 5. Summary statistics
See `summary_statistics.csv` for count, mean, standard deviation, minimum, quartiles, and maximum for numeric fields.

## 6. Exploratory patterns
- Churn counts: No: 346, Yes: 154
- `charts/churn_distribution.png` compares churn classes.
- `charts/monthly_charges_distribution.png` shows monthly-charge distribution.
- `charts/average_tenure_by_churn.png` compares average tenure by churn status.

Interpret these as descriptive patterns only. They do not establish causation.

## 7. Reproducibility
Run `customer_churn_analysis.ipynb` from this folder. Required packages: pandas, numpy, matplotlib, jupyter.
