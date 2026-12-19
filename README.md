# Excel data cleaning sample: DTP3 and measles coverage vs child mortality

**Practice sample.** A cleaning exercise built from public World Bank data, kept by Abdelaziz Elagmy as a work sample to show how he works. It is not client work and contains no private or client data.

`Excel-Cleaning-Sample.xlsx` starts from a messy country-year extract of immunisation coverage and child mortality and ends with one tidy table that a pivot table or a dashboard can use without surprises.

**Source:** World Bank World Development Indicators, accessed December 2026. Indicators: `SH.IMM.IDPT` (DTP3 coverage), `SH.IMM.MEAS` (measles MCV1 coverage), `SH.DYN.MORT` (under-5 mortality).

## What was messy

The raw extract has 326 rows and every problem in the list below:

- 11 rows with a blank `Year`
- 14 rows where DTP3 coverage is stored as text with a percent sign (`"88%"` instead of `88`)
- country names spelled two ways in different rows
- region names carrying a trailing space (`"Africa "` next to `"Africa"`, and the same for the other regions)
- 3 regional and world aggregate rows (World, Africa WHO region, Eastern Mediterranean WHO region) sitting in the same column as countries
- duplicate rows: 2 country-year pairs appear twice, 3 extra rows in total
- `Year` stored as text in some rows and as a number in others

## The seven fixes, and why each one matters

| # | Issue in the raw extract | Example | Fix applied | Why it matters |
|---|---|---|---|---|
| 1 | Blank required value | `Year` is empty in some rows | Filled where the year could be recovered; otherwise the row is set aside and counted | A blank year breaks any time series and silently drops rows from pivots |
| 2 | Numbers stored as text | DTP3 = `"88%"` instead of `88` | Removed the `%` sign and converted to a real number | Text numbers are excluded from sums, averages and charts without any warning |
| 3 | Country names spelled differently | Cote dIvoire / Vietnam / Turkey | Standardised to Côte d'Ivoire, Viet Nam, Türkiye | The same country counts as two, so its totals and rankings come out wrong |
| 4 | Stray spaces | `"Africa "` with a trailing space | Trimmed every region and sub-region value | Spaces create duplicate categories in pivots and break lookups |
| 5 | Aggregate rows mixed with countries | World, Africa (WHO region) | Moved to their own sheet | A regional total counted as a country doubles the real totals |
| 6 | Duplicate rows | The same country and year twice | Kept one row per country-year | Duplicates inflate every average and count |
| 7 | Mixed column types | `Year` as text in some rows, number in others | Forced all numeric columns to number format | Sorting and filtering behave unpredictably when types are mixed |

## Before and after

| | Before | After |
|---|---|---|
| Rows | 326 raw rows | 309 tidy rows, one per country-year |
| Year | Blank in 11 rows | Every row has a year |
| Coverage values | Text with `%` in 14 rows | Real numbers in every row |
| Region labels | 11 variants, several with trailing spaces | 5 clean region values |
| Aggregates | Mixed in with countries | Separated onto their own sheet |
| Duplicates | 3 extra rows | None |

The workbook opens on a **Before - After** sheet that shows the first rows of both tables side by side, so the difference is visible without reading anything.

## Sheets in the workbook

| Sheet | What it holds |
|---|---|
| Read me | What the sample is, and what it is not |
| Before - After | First rows of the raw extract next to the cleaned table |
| Raw extract | The data exactly as it arrived, problems included |
| Clean data | One tidy table: numeric types, standardised names, no duplicates |
| Aggregates | Regional and world rows, kept separate from countries |
| Fix log | Every fix with an example and the reason for it |

## Notes

- This is a practice sample, not an official World Bank product, and it is not affiliated with or endorsed by the World Bank, WHO or UNICEF.
- Country coverage values are WHO/UNICEF estimates and mortality values are UN IGME estimates, as published through the World Development Indicators.
