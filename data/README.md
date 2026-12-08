# Project data

Place the data needed to reproduce the project analysis in this directory when
file size, licensing, and privacy requirements allow it.

For any data that cannot be committed, document:

- the original provider and source URL;
- the date and method of access;
- the exact files or records used; and
- the steps needed to recreate the analytic data.

Do not commit private, restricted, or confidential data.


## Data 
* **Provider:** Centers for Disease Control and Prevention (CDC) — FluSight Forecast Hub (National Healthcare Safety Network Hospital Respiratory Data)
* **Source Repository:** https://github.com/cdcepi/FluSight-forecast-hub
* **Direct Source File URL:** https://github.com/cdcepi/FluSight-forecast-hub/blob/main/target-data/target-hospital-admissions.csv
* **Date & Method of Access:** Downloaded directly via CSV URL on November 9, 2026

## Repository Data Files
* **Raw Dataset:** `data/target-hospital-admissions.csv`
* **Cleaned Dataset:** `data/flu_cleaned.csv`
 
## Steps to Recreate the Analytic Data
1. Run the data preparation section in `notebook.ipynb` starting from `data/target-hospital-admissions.csv`.
2. Convert `date` to `datetime64[ns]`, verify consecutive 7-day weekly intervals per location, and strip leading/trailing whitespace from `location` and `location_name` while preserving leading-zero state FIPS strings.
3. Exclude non-state aggregates (`District of Columbia`, `Puerto Rico`, and `US`), retaining 12,400 state-week records across 50 states.
4. Retain the 36 missing `value` and `weekly_rate` entries as `NaN` (without zero-imputation) and export to `data/flu_cleaned.csv`.
5. Construct autoregressive lag features (`lag_1`–`lag_4`), `rolling_mean_4`, `weekly_change`, and cyclical seasonal terms (`season_sin`, `season_cos`), then drop rows with missing lags/targets and the incomplete 2026–27 season (`week >= 2026-10-01`) to produce the 11,891 complete modeling observations.

## Environment & Dependencies
* **Python:** 3.10+
* **Required Packages:** `pandas`, `numpy`, `matplotlib`, `scikit-learn` (`pip install pandas numpy matplotlib scikit-learn`)
* **Where to Run:** Run `notebook.ipynb` from the **repository root directory** (`project_template/`) so relative paths (`data/...`) resolve properly.
