# Inventory Allocation Automation (SAP + BOM -> Bin Matches)

Tooling to automate inventory bin selection: it takes a SAP inventory export (CSV) and a BOM parts list (CSV with required quantities), then produces an Excel report that identifies the best bins/stock entries to pull inventory for each BOM part.

## Inputs (what to upload)

- SAP report CSV
  - The filename must contain `sap`
- BOM CSV parts list
  - The filename must contain `bom`
  - Must be 2 columns:
    1. Part number / material
    2. Quantity needed
  - Do not add column names (no header row)

## How it works

- Reads both files and identifies them using the filename patterns (`sap` and `bom`)
- Merges the BOM requirements with the SAP inventory on `Material`
- Selects best bin matches per part (including partial/less-than-ideal matches) and sorts by:
  - `On-Hand Stock` (descending) for matching
- Flags cases where a valid bin exists but has less stock than the BOM quantity needed (visual cue in the notebook output)

## Output

- Downloaded as: `valid_bin_matches.xlsx`
- The exported Excel includes bin/stock identifiers and status fields, including:
  - `Identified Stock ID (Identified Stock)`
  - `Logistics Area ID (Logistics Area)`
  - `Restricted`
  - `Inspection`
  - `Site ID (Logistics Area)`
  - `Quantity Needed`
  - (also includes `On-Hand Stock` in the merge used to compute matches)

## Included file

- `InventoryAllocation.ipynb`

## How to run

Open `InventoryAllocation.ipynb`, run the cells, upload the SAP CSV + BOM CSV via the notebook upload widget, then download `valid_bin_matches.xlsx`.

