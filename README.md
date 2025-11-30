# merge.py

Small utility to merge two CSV files by an identifier column. The script copies one or more columns from csv_1 into csv_2 matching rows on a common identifier and writes a merged CSV.

## Features
- Merge arbitrary columns from csv_1 into csv_2 by an identifier (default: `id`).
- Uses pandas for fast CSV read/write and merge.
- CLI via argparse.

## Requirements
- Python 3.8+. For this project Python 3.12 has been used for the compatibility with pandas.
- pandas

Install dependencies:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
pip install pandas
```

## Usage
Basic form:
```powershell
python merge.py <csv_1> <csv_2> --merge_columns col1 col2 [-id IDENTIFIER] [-o OUTPUT]
```

Example (Windows):
```powershell
python merge.py "C:\data\Vedute_Faenza.csv" "C:\data\liverani.csv" --merge_columns latitude longitude -id id -o "C:\data\merged.csv"
```

For additional info run:
```powershell
python merge.py -h
```


Arguments
- csv_1 (positional): Path to source CSV (contains identifier + columns to copy).
- csv_2 (positional): Path to target CSV (contains identifier).
- --merge_columns (required, nargs="+"): List of column headers to copy from csv_1 into csv_2 (e.g. `latitude longitude`).
- -id / --identifier_column (optional): Identifier column name used for matching (default: `id`).
- -o / --output (optional): Output CSV path (default: `merged.csv`).

## Behavior notes
- The script expects the exact headers passed (case-sensitive in current implementation). If a requested column is not found in csv_1, the script raises a KeyError and exits.
- The identifier column must exist in both files or a KeyError is raised.
- The script constructs the column list as a new list (does not mutate the provided `merge_columns`) and performs a left join: rows from csv_2 are preserved; columns from csv_1 are aligned by identifier.

## Troubleshooting
- "Column 'X' not found": ensure the column name exists in csv_1 and match the exact header (or update code to perform case-insensitive matching).
- "id column missing": verify the identifier header is present in both files or pass the correct `-id` value.
- Memory issues with very large files: consider processing in chunks or using a database.

## Suggested improvements (optional)
- Allow case-insensitive column matching or common aliases (`lat`, `lon`, `longtitude`).
- Add an optional default for merge_columns (e.g., `["latitude","longitude"]`) so the flag is not required.
- Add delimiter/encoding flags and a `--dry-run` mode.

## Development
To run tests or modify the script:
1. Activate the virtualenv.
2. Edit `merge.py`.
3. Run the script with sample files.

License: project-private.
