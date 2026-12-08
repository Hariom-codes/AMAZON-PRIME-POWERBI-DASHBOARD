# Amazon Prime - Content Analytics & Business Intelligence

Exploratory data analysis in Python and an interactive Power BI dashboard on the Amazon Prime catalogue (**8,798 titles**), built from two datasets: **titles** and **credits**.

![Dashboard overview](screenshots/dashboard_overview.png)

---

## Project Overview

Amazon Prime Video hosts thousands of movies and TV shows. This project answers questions such as:

- How is the catalogue split between movies and TV shows?
- Which genres dominate, and how has this changed over release years?
- Which ratings and countries appear most often?
- Who are the most frequent actors and directors in the catalogue?

The work has two parts:

1. **Python EDA** - cleaning, standardising and exploring the data with Pandas, Matplotlib and Seaborn.
2. **Power BI dashboard** - an interactive dashboard that turns the findings into visuals a non-technical audience can explore.

## Datasets

| File | What it contains |
|---|---|
| `titles.csv` | One row per title: type (movie/TV show), release year, genres, rating, etc. |
| `credits.csv` | Cast and crew linked to each title |


## Data Cleaning (Python)

- Examined and cleaned **8,798 records** using Python and Pandas.
- Standardised values across **genres, ratings and release years** so categories are consistent.
- Handled missing and inconsistent values.
- Joined/linked the credits data to titles for cast and crew analysis.


## Exploratory Data Analysis

Created **10+ visualisations** with Matplotlib and Seaborn to study content trends and distribution, including:

- Movies vs TV shows
- Genre distribution
- Release-year trends
- Rating distribution

![EDA charts](screenshots/eda_charts.png)

## Power BI Dashboard

An interactive dashboard with **7+ visuals** that highlights the catalogue composition: about **84% movies and 13% TV shows**.

![Power BI dashboard](screenshots/powerbi_dashboard.png)

**Dashboard features**

> **ADD:** list what your dashboard has, for example:
> - KPI cards (total titles, movies, TV shows)
> - Genre chart
> - Release-year trend
> - Slicers/filters (type, genre, year)

## Key Insights

> **ADD:** 3 to 5 findings from YOUR analysis, each with a number. Examples of the format:
> - "Movies make up X% of the catalogue, TV shows Y%."
> - "The top genre is ___ with ___ titles."
> - "Most titles were released after ___."

## Tools & Technologies

Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI | Excel

## Repository Structure

```
.
├── README.md
├── data/
│   ├── titles.csv
│   └── credits.csv
├── notebook/
│   └── Amazon Prime EDA.ipynb
├── dashboard/
│   └── AMAZON PRIME ANALYTICS POWERBI DASHBOARD.pbix
└── screenshots/
    └── powerbi_dashboard.png
```


## How to Run

1. **EDA notebook:** open the `.ipynb` file in Jupyter or Google Colab and run all cells.
2. **Dashboard:** open the `.pbix` file in **Power BI Desktop** (free, Windows).

## Author

**Hariom Upadhyay**
GitHub: [Hariom-codes](https://github.com/Hariom-codes)
LinkedIn: **ADD your LinkedIn link**
