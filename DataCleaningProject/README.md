# Data Cleaning Project (Interactive CSV Tool)

Interactive Python tool for analysts to quickly clean CSV datasets and generate data quality reports.

## What it does

This project demonstrates a flexible, script-based data cleaning tool written in Python using:

- `pandas` (data loading + cleaning)
- `ydata-profiling` (pre/post-cleaning dataset profiling)

It’s designed so you can apply cleaning to *any compatible CSV* without hardcoding column-specific logic.

## Key cleaning steps

- Select “critical” columns that must not have missing values
- Remove rows based on missing-data thresholds in those critical columns
- Remove duplicate rows
- (Optional) Outlier removal using the IQR method (prompted per column)
- Automatically fill in missing values
- Generate a profiling report *before* and *after* cleaning so you can compare the impact

## Outlier detection (IQR rule)

Outliers are detected with the interquartile range method:

- `Q1` = 25th percentile
- `Q3` = 75th percentile
- `IQR` = `Q3 - Q1`
- Outliers are values outside: `[Q1 - 1.5*IQR, Q3 + 1.5*IQR]`

## Example result (from the notebook)

Using `age` and `income` as critical columns:

- Original dataset: **5000** instances
- After cleaning: **2458** instances

## Output

- Cleaned dataset saved as: `cleaned_datacleaningproject.csv`
- Additional artifacts: `ydata-profiling` pre-cleaning and post-cleaning reports (generated in the notebook output section)

## How to use

1. Open `csv-data-cleaning-project.ipynb`
2. Run the notebook cells
3. Upload/attach your CSV in the notebook’s input section
4. Download the cleaned dataset from the notebook output

