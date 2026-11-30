# Raw data: the Bloomberg exports

These 19 Excel files are our **original source data**, exported from Bloomberg and kept here for reference.
The site doesn't read them directly. [`scripts/build_db.py`](../../../scripts/build_db.py) reads them all into one
SQLite database, [`../project.db`](../project.db). We use the database because it is much faster and simpler:
one file, one table of observations with an index, monthly averages ready in a view, and every page's numbers
come from a short query instead of opening 19 spreadsheets. The fields are described in [`../README.md`](../README.md).

| File | What it holds | Series in `project.db` |
|------|---------------|------------------------|
| `US10yryield.xlsx` | US 10-year Treasury yield, daily closes | `USGG10YR` |
| `US2yryield1.xlsx` | US 2-year Treasury yield, month end | `USGG2YR` |
| `30 yr mortgage.xlsx` | US 30-year fixed mortgage rate, weekly | `NMCMFR30` |
| `15 yr Mortgage Rate.xlsx` | US 15-year fixed mortgage rate, weekly | `NMCMFR15` |
| `US unemployment.xlsx` | US unemployment rate, monthly | `USURTOT` |
| `CANunemployment.xlsx` | Canada unemployment rate, quarterly | `EHUPCA` |
| `SPX Index Daily.xlsx` | S&P 500 index, daily closes | `SPX` |
| `CAN … Employment by industry.xlsx` (6 files, by period) | Canadian jobs, total and by industry (Labour Force Survey), monthly 1990 to Oct 2026 | `CANLEMPL` and 19 industry series |
| `… Employment by industry.xlsx` (6 files, by period) | US payroll jobs by industry (CES), monthly | `NFP T` and 865 sub-series |

The employment exports are split into periods (Jan 1990 – Nov 1993, Nov 1993 – Jun 2000, Jun 2000 – Jan 2007,
Jan 2007 – Aug 2013, Aug 2013 – Mar 2020, Mar 2020 – Oct 2026). The script joins each industry's pieces into one series.
Note: the US file labelled "Jan 1990 – Nov 1993" turned out to repeat the next period's data, so the US jobs series
start in November 1993.

Five more series are not in these files: `build_db.py` downloads them from public sources.
- From the Bank of Canada Valet API: `CA5Y` and `CA10Y`.
- From FRED: `GS10`, `MORTGAGE30US` and `USREC`.

To rebuild the database from these files: `python scripts/build_db.py prototype/data/raw` (needs `openpyxl`, see
`scripts/requirements.txt`).
