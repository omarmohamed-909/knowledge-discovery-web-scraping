# Knowledge Discovery: Web Scraping & Data Cleaning

A Python data engineering and preprocessing notebook that scrapes book listings from two public web sources, combines them into a unified dataset, and applies structured data cleaning and validation using **Requests**, **BeautifulSoup**, and **Pandas**.

---

## Overview

Real-world datasets gathered from multiple sources often differ in schema, formatting, and completeness. This project demonstrates an end-to-end **web scraping and data cleaning** pipeline:

1. **Extract** book records from two websites with different HTML structures and available attributes.
2. **Integrate** the extracted tables into a single DataFrame.
3. **Clean & standardize** text fields, numeric prices, missing values, and duplicate entries.
4. **Validate** the resulting dataset through schema checks, null audits, and descriptive statistics.

---

## Data Sources

| Source | Page Scraped | Extracted Fields | Notes |
| :--- | :--- | :--- | :--- |
| **[Books to Scrape](https://books.toscrape.com/catalogue/category/books/classics_6/index.html)** | Classics category | `Title`, `Price (GBP)` | Demo bookstore prices; author names are not listed on the category page. |
| **[Open Library](https://openlibrary.org/trending/daily)** | Daily Trending | `Title`, `Author` | Trending catalog records; retail prices are not listed on this page. |

---

## Pipeline Workflow

### 1. Scrape Books to Scrape
- Sends an HTTP `GET` request with timeout handling and status verification (`response.raise_for_status()`).
- Parses `<article class="product_pod">` elements using `BeautifulSoup`.
- Extracts each book's full title and raw GBP price string (e.g., `£15.08`), tagging rows with `Source = "Books to Scrape"`.

### 2. Scrape Open Library
- Fetches the daily trending books page and parses `<li class="searchResultItem">` items.
- Extracts book titles (`h3.booktitle`) and author names (`span.bookauthor`, stripping the leading `"by "` prefix), tagging rows with `Source = "Open Library"`.

### 3. Combine & Inspect
- Concatenates both DataFrames with `pd.concat(..., ignore_index=True)`.
- Audits the raw combined dataset using `.info()`, `.describe(include="all")`, and `.isnull().sum()`.

### 4. Clean & Validate
- **Text normalization:** Collapses extra whitespace and converts `Title` and `Author` values to lowercase; empty strings are converted to missing values.
- **Missing authors:** Replaces missing `Author` values with `"unknown"`.
- **Numeric price conversion:** Strips currency symbols (`£`) and commas (`,`) from `Price (GBP)` and converts values to `float64` (`NaN` is preserved for Open Library rows so price statistics reflect only observed shop prices).
- **Filtering & deduplication:** Drops rows missing a `Title` and removes duplicates across `["Source", "Title"]`.
- **Verification:** Confirms final types, summary metrics, missing value counts, and row counts per source.

---

## Cleaned Dataset Schema

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Title` | `object` (`str`) | Normalized (whitespace-trimmed, lowercase) book title |
| `Price (GBP)` | `float64` | Numeric price in GBP (`NaN` when not provided by the source) |
| `Source` | `object` (`str`) | Website origin (`"Books to Scrape"` or `"Open Library"`) |
| `Author` | `object` (`str`) | Normalized author name (`"unknown"` if unavailable) |

---

## Tech Stack

- **Python 3**
- **[Requests](https://docs.python-requests.org/)** — HTTP client for fetching web pages
- **[BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)** — HTML parsing and element extraction
- **[Pandas](https://pandas.pydata.org/)** — Data integration, cleaning, type casting, and exploratory validation
- **Jupyter Notebook** — Interactive execution and tabular output display

---

## Repository Structure

```text
knowledge-discovery-web-scraping/
├── knowledge_discovery_web_scraping (4).ipynb   # Main scraping & data cleaning notebook
└── README.md                                    # Project documentation
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/omarmohamed-909/knowledge-discovery-web-scraping.git
cd knowledge-discovery-web-scraping
```

### 2. Install dependencies

```bash
pip install requests beautifulsoup4 pandas jupyter
```

### 3. Run the notebook

Open the notebook in Jupyter Notebook, JupyterLab, VS Code, or Google Colab and run all cells sequentially:

```bash
jupyter notebook "knowledge_discovery_web_scraping (4).ipynb"
```
