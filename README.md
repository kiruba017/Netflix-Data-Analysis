# Netflix Content Analysis — Power BI

A portfolio project built from the supplied `netflix_titles.csv` dataset.

## Dataset profile
- Rows: 8,807
- Columns in original file: 12
- Movies: 6,131
- TV Shows: 2,676
- Distinct non-null country strings: 748
- Missing values: director 2,634; cast 825; country 831; date_added 10; rating 4

## Files
- `dataset/netflix_titles_clean.csv` — import-ready dataset with parsed `date_added_date`, `duration_value`, and `duration_unit`.
- `powerbi/DAX_Measures.dax` — starter measures.
- `powerbi/POWER_BI_BUILD_GUIDE.md` — report-building instructions.

## Build in Power BI Desktop
1. Open Power BI Desktop.
2. Select **Get data > Text/CSV** and import `dataset/netflix_titles_clean.csv`.
3. Rename the imported table to `Netflix`.
4. Confirm `date_added_date` has the **Date** data type, `release_year` is **Whole number**, and `duration_value` is **Whole number**.
5. Add the measures from `powerbi/DAX_Measures.dax`.
6. Build the report using the guide.
7. Save as `powerbi/Netflix_Dashboard.pbix`.

## Important hosting note
GitHub can host this repository, documentation, screenshots and supporting files. GitHub Pages does not natively execute a Power BI `.pbix` file. To share an interactive Power BI report online, publish it to Power BI Service and use an authorized sharing method. Do not use **Publish to web** for private or sensitive data; it makes the report publicly accessible.

## Data caveats
The `country`, `listed_in`, and `director` fields can contain multiple comma-separated values. A basic category chart that counts rows may count a title in multiple categories if the values are split into a bridge table. Document the chosen counting method. Missing values are retained rather than silently guessed.
