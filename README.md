# Amazon Prime Movies & TV Shows - EDA and Power BI Dashboard

An end-to-end analysis of the Amazon Prime catalogue: data cleaning and exploratory data analysis in Python (Pandas, Matplotlib, Seaborn), followed by an interactive Power BI dashboard. The analysis combines two datasets, **titles** (movie and show details, ratings, popularity) and **credits** (cast and crew).

![Power BI dashboard](screenshots/powerbi_dashboard.png)

---

## Business Objective

Understand content trends, audience preferences and rating behaviour on Amazon Prime Video so that stakeholders can decide which content types and genres to invest in.

Questions answered in this project:

- Are movies more dominant than TV shows?
- How has the number of releases changed over the years?
- Which genres are the most common?
- How are IMDb and TMDB ratings distributed?
- Which cast and crew names appear most often?
- Which countries produce most of the content?

## Datasets

| File | Rows | Columns | Description |
|---|---|---|---|
| `titles.csv` | 9,871 | 15 | `id, title, type, description, release_year, age_certification, runtime, genres, production_countries, seasons, imdb_id, imdb_score, imdb_votes, tmdb_popularity, tmdb_score` |
| `credits.csv` | 124,235 | 5 | `person_id, id, name, character, role` (roles: actor and director) |

The two files are linked through the title `id`.

## Tools & Technologies

Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI Desktop | Google Colab

## Data Cleaning (Python)

**credits.csv**
- Filled the 16,287 missing `character` values with the most frequent value.
- Removed 56 duplicate rows.

**titles.csv**
- Dropped `seasons` (8,514 missing) and `age_certification` (6,487 missing) because they were mostly empty.
- Filled missing `description` and `imdb_id` with `"unknown"`.
- Filled missing `imdb_score`, `imdb_votes`, `tmdb_score` and `tmdb_popularity` with the column median.
- Removed 3 duplicate rows.
- Converted the `genres` and `production_countries` columns into lists so each genre and country can be counted separately.

**Merge and final checks**
- Inner-joined titles and credits on `id`.
- Standardised column names (lowercase, underscores).
- Checked outliers with box plots. High values, such as very high IMDb vote counts, belong to genuinely popular titles, so outliers were **kept**, and a log transform (`log1p`) was applied to `imdb_votes` to reduce skew.

## Exploratory Data Analysis

11 visualisations covering univariate, bivariate and multivariate analysis:

1. Movies vs TV shows (count plot)
2. Titles released per year (line chart)
3. Top 10 genres (bar chart)
4. Top 10 production countries (bar chart)
5. IMDb vs TMDB score (scatter plot)
6. IMDb score distribution (histogram)
7. Top 10 actors by number of titles (bar chart)
8. Top directors by number of titles (bar chart)
9. Runtime distribution, movies vs TV shows (histogram with KDE)
10. Pair plot of IMDb score, IMDb votes, TMDB popularity and TMDB score
11. Correlation heatmap

Every chart in the notebook includes why it was chosen, the insight found and its business impact.

![EDA charts](screenshots/eda_charts.png)

## Power BI Dashboard

The dashboard, titled **Amazon Prime Movies and TV Shows Analytics**, uses a dark theme with a red accent colour and has 10 visuals on one page.

**KPI cards**
- Total cast and crew records (**124.24K**)
- Total number of titles
- Count of IMDb entries
- Total runtime (**871K** minutes)

**Charts**
- **Gauge** showing the total title count
- **Donut chart - Movies vs Shows:** movies are the large majority (about 9K titles) against about 1K TV shows
- **Line chart - Count of titles by release year:** releases stay low for decades, then climb steeply after 2010
- **Bar chart - Count of titles by genre:** drama is the biggest genre, followed by comedy and documentation, then horror and thriller, plus combinations such as drama + romance
- **Histogram - Count of titles by IMDb score:** a bell-shaped distribution centred around a score of 6
- **Bar chart - Count of roles by name:** the most frequently credited names in the catalogue

All visuals are linked, so clicking a value in one chart filters the others.

## Key Insights

- **Movies dominate the catalogue.** There are roughly nine times as many movies as TV shows, so the platform leans heavily towards movie content.
- **Content production grew sharply after 2010.** Yearly releases peak at over 800 titles in the late 2010s and early 2020s. The drop at the very end of the line is only because the final year (2022) is incomplete.
- **Drama, comedy and documentation are the most common genres**, followed by horror and thriller.
- **Ratings are moderate.** IMDb scores form a bell curve around 6, with very few titles above 8 or below 4.
- **IMDb and TMDB scores are positively correlated**, so both platforms broadly agree on quality.
- **Popularity is highly skewed.** Only a small number of titles are very popular while most are moderately popular.
- **The most frequent names are from classic Westerns.** Gene Autry, Lafe McKee and others appear many times, and even animal cast members such as Champion and Trigger are credited, which points to a large back-catalogue of older films.

## Business Recommendations

- Invest in the dominant genres (drama, comedy, action) while keeping some variety to reach niche audiences.
- Keep increasing content production, and add more TV shows, since series keep viewers engaged for longer.
- Aim for higher-quality content, because most titles sit in the middle of the rating range.
- Promote the few high-potential titles and collaborate with frequently appearing cast and directors.
- Use IMDb and TMDB ratings together to identify and promote high-performing content.

## Limitations

- About 10% of `imdb_score` and 21% of `tmdb_score` values were missing and were filled with the median, which pulls those distributions towards the middle.
- Genre and country counts show what is in the catalogue, not what viewers actually watch.
- The dataset has no viewing-time or revenue data, so popularity is based on IMDb votes and TMDB popularity only.

## Repository Contents

- `Amazon_Prime_EDA_fixed.ipynb` - Python notebook with cleaning, EDA, charts and business recommendations
- Power BI dashboard file (`.pbix`)
- `screenshots/` - dashboard and EDA chart images used in this README

## How to Run

1. **Notebook:** open `Amazon_Prime_EDA_fixed.ipynb` in Google Colab or Jupyter, upload `titles.csv` and `credits.csv`, and run all cells.
2. **Dashboard:** open the `.pbix` file in **Power BI Desktop** (free for Windows).

## Author

**Hariom Upadhyay** - [GitHub](https://github.com/Hariom-codes)
