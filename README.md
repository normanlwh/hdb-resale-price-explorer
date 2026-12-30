# HDB Resale Price Explorer

An Excel analysis of **246,395 HDB resale transactions** (January 2017 to December 2026) asking how resale prices have changed since 2017, and whether the change differs across towns and between mature and non-mature estates.

![Excel dashboard summarising HDB resale prices, 2017 to 2026](Dashboard%20screenshot.png)

## Key findings

1. **Average price per square metre rose 53%** from 2017 to 2026 (to date). Growth peaked at **12.4% in 2021**, close to HDB's own Resale Price Index (+12.7%), before slowing to under 1% in 2026.
2. In 2026, **Central Area** costs about **S$10,247 per sqm**, roughly **1.8 times** Jurong West (S$5,627).
3. **Non-mature estates grew 58.5%** from 2017 to 2026, against **48.4% for mature estates**, suggesting newer, cheaper towns are catching up.

## Data

- [Resale flat prices based on registration date from Jan-2017 onwards](https://data.gov.sg), HDB via data.gov.sg: 246,395 transactions across all 26 HDB towns.
- A town lookup table (`HDB Towns Lookup.xlsx`) classifying each town by URA planning region and HDB mature or non-mature estate.

## Method

- **Power Query:** loaded the CSV, set column types and added a year column, so the whole preparation reruns with one refresh when HDB publishes new data.
- **Cleaning:** remaining lease was stored as text in three formats ("61 years 04 months", "85 years 01 month", "70 years"); split into parts and converted to years.
- **Price per sqm** instead of resale price, since towns sell different mixes of flat sizes.
- **XLOOKUP** to add region and estate type; **PivotTables** for town by year, year-on-year change, flat-type mix and mature vs non-mature; a **dashboard** with PivotCharts and slicers for town and flat type.

## Limitations

- 2026 figures are year-to-date (December 2026 had only 428 sales when the data was downloaded).
- 319 rows are exact duplicates; kept as likely separate sales of similar flats, since the data has no unit numbers.
- Averages don't adjust for flat age, floor level or exact location, so part of finding 3 may reflect lease decay rather than location.
- A simple average of price per sqm is not HDB's quality-adjusted Resale Price Index.

## Files

| File | What it is |
|---|---|
| `HDB Resale Price Explorer Write Up.pdf` | Three-page write-up: question, data, method, findings, limitations and sources |
| `Dashboard screenshot.png` | The Excel dashboard |
| `HDB Towns Lookup.xlsx` | Town to region and estate-type lookup |

The full Excel workbook (about 34 MB) is over GitHub's upload limit for the browser; it's available on request.

## Tools

Excel: Power Query, XLOOKUP, PivotTables, PivotCharts, slicers.
