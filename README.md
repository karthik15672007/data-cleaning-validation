# Data Cleaning & Structural Validation — Sample Superstore

## Source
`raw_data_unchanged.csv` is an unchanged copy of `SampleSuperstore.csv` found in the user's ChatGPT Library. The file contains 9,994 records and 13 columns. The original upstream publisher/URL was not embedded in the supplied file, so no external publisher is claimed.

## Files
- `raw_data_unchanged.csv` — untouched source copy.
- `clean_data.csv` — cleaned output (9,977 rows).
- `data_profile_before.csv` / `data_profile_after.csv` — schema, missingness, and distinct/repeated-value profiles.
- `cleaning_log.csv` — issue, rule, rationale, and row counts.
- `validation_results.json` — machine-readable validation outcomes.
- `cleaning_notebook.ipynb` — reproducible pandas workflow.

## Main results
- Input: 9,994 rows × 13 columns.
- Exact duplicate rows: 17 removed (first occurrence retained).
- Missing cells: 0; no imputation or row drops for missingness.
- Output: 9,977 rows × 13 columns.
- Postal Code treated as an identifier and represented as a five-character text ZIP code.
- No date columns or unit fields were present.
- Negative Profit values were retained because losses are valid retail outcomes.
- Validation: no exact duplicate rows, no missing cells, sales nonnegative, quantity positive, discounts in [0,1], postal codes five digits, and row-count reconciliation passed.

## Reproduce
Run the notebook in Jupyter with Python, pandas, and numpy installed. It reads `raw_data_unchanged.csv` from the same folder and regenerates the clean data, profiles, log, and validation JSON.
