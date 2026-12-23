# TN Superstore – Data Cleaning

## 1. Project Overview

This project focuses on cleaning and preparing a Tamil Nadu Superstore sales dataset using Python and Pandas.

The objective is to identify and resolve data quality issues and transform raw data into a structured, analysis-ready dataset.

## 2. Dataset Information

| Metric | Details |
|---|---|
| Dataset | TN Superstore Sales |
| Original Records | 800 |
| Final Records | 775 |
| Columns | 14 |
| File Format | CSV |

## 3. Issues Identified

- Missing values.
- Duplicate records.
- Inconsistent text values.
- Incorrect data types.
- Numbers stored as text.
- Inconsistent quantity and discount formats.
- Incorrect category classifications.

## 4. Data Cleaning Process

1. Loaded and inspected the dataset.
2. Removed 25 duplicate records.
3. Trimmed unnecessary whitespace.
4. Standardized Segment, Region and District values.
5. Converted quantity values into integers.
6. Standardized discount formats.
7. Corrected numerical and date data types.
8. Handled missing values.
9. Corrected category classifications using sub-category information.
10. Exported the cleaned dataset to CSV.

## 5. Final Results

| Metric | Before | After |
|---|---:|---:|
| Records | 800 | 775 |
| Duplicate Rows | 25 | 0 |
| Missing Values | 108 | 0 |

## 6. Tools & Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 7. Project Files

- `Data_Cleaning.ipynb` – Data cleaning process and Python code.
- `TNsuperstore_data.csv` – Original dataset.
- `Cleaned_TNsuperstore.csv` – Cleaned dataset.

## 8. Conclusion

The data cleaning process improved the consistency and quality of the TN Superstore dataset. The resulting dataset was prepared for further exploratory data analysis and business intelligence reporting.

**Internship:** SWYNEX Technologies  
**Task:** Task 1 – Data Cleaning
