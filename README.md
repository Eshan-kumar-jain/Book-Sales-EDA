# Book Sales EDA

Exploratory data analysis (EDA) of a books dataset covering **sales, ratings, genres, authors, publishers and languages**. The project walks through loading the data, cleaning it, and uncovering patterns through summary statistics and visualizations.

## Dataset

[Books Sales and Ratings](https://www.kaggle.com/datasets/thedevastator/books-sales-and-ratings) — sourced from Kaggle and downloaded programmatically with [`kagglehub`](https://github.com/Kaggle/kagglehub). The relevant file is `Books_Data_Clean.csv`.

## What's inside

The analysis (`EDA_in_book_sales.ipynb`) is organized into four parts:

1. **Setup & data loading** — import libraries and pull the dataset from Kaggle.
2. **First look at the data** — inspect shape, columns, data types and summary statistics.
3. **Data cleaning** — filter out invalid publishing years (pre-1900), drop records with no book name, and check for missing values and duplicates.
4. **Exploratory analysis & visualization** — the bulk of the work.

## Questions explored

- How are books distributed across publishing years?
- Which genres are most common, and how does ratings count vary by genre?
- Which authors have the highest average ratings and the highest total gross sales?
- Is there a relationship between sale price and units sold?
- Do higher-rated books also collect more ratings?
- How are books distributed across languages?
- Which publishers generate the most revenue?
- How do units sold differ across author-rating tiers?
- How have total units sold trended over time?

## Visualizations

Histograms, bar charts, box plots, scatter plots, a pie chart, and a line trend chart (built with **matplotlib** and **seaborn**).

## Tech stack

- Python
- pandas / numpy
- matplotlib / seaborn
- kagglehub
- Jupyter Notebook

## Running it locally

```bash
# clone the repo
git clone https://github.com/<your-username>/book-sales-eda.git
cd book-sales-eda

# (optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate

# install dependencies
pip install -r requirements.txt

# launch the notebook
jupyter notebook EDA_in_book_sales.ipynb
```

> **Note:** The notebook downloads the dataset via `kagglehub`, which requires Kaggle credentials. Follow the [kagglehub authentication guide](https://github.com/Kaggle/kagglehub#authenticate) to set up your `kaggle.json` API token before running the download cell.

## Possible next steps

- Correlation heatmap across the numeric features
- Handling of remaining missing values (e.g. imputation)
- A predictive model for units sold or gross sales
- Interactive dashboards (Plotly / Streamlit)

## License

Released under the MIT License — feel free to use and adapt. The dataset itself is subject to its own license on Kaggle.
