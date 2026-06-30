# MIS505 Portfolio Project — South Africa Primary Education & GDP

This repository contains the deliverables for the MIS505 Module 8 Portfolio Project. It examines whether primary education enrollment in South Africa has moved in step with GDP per capita over the past 20 years (2001 to 2020).

## Repository Contents

| File | Description |
|---|---|
| `WDI_SouthAfrica.csv` | Cleaned dataset with Year, Primary Enrollment, and GDP per capita columns. |
| `south_africa_education.db` | SQLite database containing the same data in a table named `enrollment_gdp`. |
| `data_description.json` | Structured description of every column, including data types and meaning. |
| `Module8_PP.ipynb` | Jupyter notebook documenting the full data wrangling process. |
| `Module8_PP.html` | HTML printout of the executed notebook. |

## Data Sources

- **Primary Enrollment**: UNESCO Institute for Statistics via the World Bank — indicator `SE.PRM.ENRL` (Primary education, pupils).
- **GDP per capita**: World Bank World Development Indicators — indicator `NY.GDP.PCAP.CD` (GDP per capita, current US$).

## How the Data Was Built

The notebook performs the following steps:

1. Unzips both source archives.
2. Loads the primary enrollment CSV, skipping the four metadata header rows.
3. Filters to South Africa and selects only the year columns from 2001 through 2020.
4. Transposes the wide format into a long, year-per-row layout.
5. Loads the WDI dataset and filters to South Africa GDP per capita (current US$).
6. Joins the two series on the Year column.
7. Exports the result as a CSV and inserts it into a SQLite database.

## Querying the Database

```python
import sqlite3, pandas as pd
conn = sqlite3.connect('south_africa_education.db')
df = pd.read_sql_query('SELECT * FROM enrollment_gdp ORDER BY Year;', conn)
conn.close()
```
