# Stale Order Report Automation (SAP CSV -> Supplier Excel Reports)

Notebook that takes SAP-exported CSV data and generates Excel files for suppliers showing stale/past-due and upcoming shipments. It also builds a master summary report across all suppliers and packages everything into a downloadable ZIP.

## Inputs

- Use only CSV files (comma delimited)
- The CSV must match the expected layout from the notebook:
  - Leave the `Unnamed Supplier Name` column intentionally blank (the notebook refers to this as “Column 5” in the provided input example)

## How the report is categorized

- Red entries: past due
- Yellow entries: due within 7 days of the current date

## Outputs

- Downloaded ZIP: `overdue_supplier_reports_excel.zip`
- Inside the ZIP, the master file is named: `All Suppliers - Summary Report.xlsx`

## How to run

1. Open `StaleOrderReport.ipynb`
2. Run the cells (press the play button)
3. Use the notebook upload widget to upload your CSV exports
4. The ZIP package is generated and available for download automatically

## Included file

- `StaleOrderReport.ipynb`

