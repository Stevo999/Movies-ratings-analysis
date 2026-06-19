# Movies Rating Data Analysis

A Jupyter notebook exploring a synthetic dataset of 500 movies, analyzing rating patterns, genre and director performance, revenue trends, and the relationships between budget, revenue, and ratings.

## Overview

This notebook generates a sample movie dataset and walks through a full exploratory data analysis (EDA), covering distributions, group comparisons, time trends, correlations, and summary insights — all visualized with `matplotlib` and `seaborn`.

## Requirements

- Python 3.12+
- pandas
- numpy
- matplotlib
- seaborn

Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```

## Dataset

The dataset is synthetically generated within the notebook (`np.random.seed(42)` for reproducibility) — no external file is needed. It contains **500 movies** with the following fields:

| Column | Description |
|---|---|
| `Title` | Movie title (e.g., `Movie_1`) |
| `Year` | Release year (1990–2024) |
| `Genre` | One of 10 genres (Action, Comedy, Drama, Horror, Sci-Fi, Romance, Thriller, Animation, Documentary, Adventure) |
| `Director` | One of several well-known directors |
| `Rating` | Audience/critic rating |
| `Votes` | Number of votes/ratings received |
| `Budget_M` | Production budget (in $ millions) |
| `Revenue_M` | Box office revenue (in $ millions) |
| `Runtime_min` | Runtime in minutes |
| `Profit_M` | Revenue minus budget (in $ millions) |
| `ROI` | Return on investment (%) |
| `Decade` | Release decade, derived from `Year` |

## Notebook Structure

1. **Generate Sample Movie Dataset** – Creates the 500-movie synthetic dataset.
2. **Exploratory Data Analysis (EDA)** – Dataset overview and summary statistics.
3. **Rating Distribution** – Histogram and distribution shape of movie ratings.
4. **Genre Analysis** – Average rating and profitability by genre.
5. **Director Performance** – Average rating, movie count, and revenue by director.
6. **Trends Over Time** – Rating and revenue trends across years/decades.
7. **Correlation Analysis** – Correlation heatmap and scatter plots (e.g., rating vs. revenue, budget vs. revenue).
8. **Top & Bottom Movies** – Top 10 by rating, revenue, and ROI; bottom 10 by rating.
9. **Key Insights Summary** – Auto-generated summary of headline findings.

## Key Findings (from current run)

- **Best-rated genre:** Documentary (avg. 6.98)
- **Best-rated director:** Quentin Tarantino (avg. 6.94)
- **Most profitable genre (by avg. profit):** Romance
- **Average ROI:** 175.4%
- **Share of profitable movies:** 85.2%
- **Rating–Revenue correlation:** -0.033 (essentially no relationship)
- **Budget–Revenue correlation:** 0.810 (strong positive relationship)

## How to Run

1. Open the notebook in Jupyter:
   ```bash
   jupyter notebook movies_rating_analysis.ipynb
   ```
2. Run all cells in order (**Cell → Run All**). The dataset is generated at the top of the notebook, so no external data files are required.

## Notes

- Because the dataset is randomly generated with a fixed seed (`42`), results are reproducible across runs but are **not based on real-world movie data** — treat insights as illustrative of the analysis approach rather than factual claims about actual films.
- To analyze real movie data instead, replace the dataset generation cell (Section 1) with a `pd.read_csv()` or similar load step, keeping the same column names used throughout the notebook.
