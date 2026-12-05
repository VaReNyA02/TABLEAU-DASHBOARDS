# Tableau Dashboards – COVID-19 Analysis

An interactive Tableau workbook exploring global COVID-19 trends: cases, deaths, testing and vaccinations by country and over time.

## Data
- **Our World in Data – COVID-19 dataset** (`owid-covid-data.csv`), with daily figures by country and continent

## What's in the workbook
| Sheet | What it shows |
|---|---|
| **Map** | Country-level view of the spread of COVID-19 |
| **Line chart** | Trends over time (e.g. new cases and deaths) |
| **Bar graph** | Comparison across countries/continents |
| **Dual-axis chart** | Two measures over time on one view, such as cases vs. vaccinations |

## Data preparation
- Created calculated fields with `IFNULL()` to handle missing values in new cases, new deaths, tests, positive rate and vaccination measures, so charts don't break on gaps
- Used per-capita measures (per hundred / per thousand people) for fair comparison between countries

## Skills shown
Data cleaning in Tableau · Calculated fields · Geographic mapping · Time-series analysis · Dual-axis charts · Visual storytelling

## How to view
1. Download `Covid-19 Dashboard tableau.twb`
2. Download the dataset from Our World in Data (owid-covid-data.csv) and open the workbook in **Tableau Public** (free)
3. If prompted, point the data connection to the CSV
