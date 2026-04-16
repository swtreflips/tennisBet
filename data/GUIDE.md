# Data Directory

## Structure

### `raw/`
Raw data exactly as downloaded from sources. Never modify files here.
- `sackmann/` — CSV files from Jeff Sackmann's tennis_atp repo
- `tennis_data_co_uk/` — Excel/CSV files from tennis-data.co.uk
- `odds/` — JSON/CSV from odds API pulls

### `processed/`
Cleaned, transformed, and feature-engineered datasets ready for modeling.
- Normalized player names and IDs
- Consistent date formats (UTC)
- Missing values handled
- Retirements/walkovers flagged or excluded

### `backtest/`
Results from historical model validation.
- Walk-forward test results
- Calibration data
- Simulated betting performance

## Things to Watch Out For
- **Never modify raw data**: If you need to fix something, do it in the processing step and save to `processed/`. Raw should always be reproducible by re-downloading.
- **Add `.gitignore` rules**: Large CSV files and raw data downloads should not be committed to git. Track the download scripts instead.
- **Date-stamp processed files**: Use filenames like `features_2024_2025.csv` so you know what time period the data covers.
- **Document transformations**: For each processed file, know exactly which script produced it and from which raw sources. Reproducibility matters.
