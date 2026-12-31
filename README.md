# Knowledge Discovery: Web Scraping & Data Cleaning

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![BeautifulSoup4](https://img.shields.io/badge/BeautifulSoup4-Web_Scraping-4B8BBE)](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/omarmohamed-909/knowledge-discovery-web-scraping/blob/main/knowledge_discovery_web_scraping%20%284%29.ipynb)

An end-to-end **Knowledge Discovery & Data Preprocessing** pipeline implemented in Python. This project scrapes live book listings from two heterogeneous public websites—**Books to Scrape** and **Open Library**—integrates their schemas into a unified table, and applies systematic data cleaning, type standardization, missing-value handling, and statistical validation.

---

## Table of Contents

- [Overview](#overview)
- [Pipeline Architecture](#pipeline-architecture)
- [Data Sources & HTML Selectors](#data-sources--html-selectors)
- [Before vs. After Cleaning](#before-vs-after-cleaning)
- [Data Cleaning Rules & Design Rationale](#data-cleaning-rules--design-rationale)
- [Sample Summary & Statistical Findings](#sample-summary--statistical-findings)
- [Cleaned Dataset Schema](#cleaned-dataset-schema)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)

---

## Overview

When collecting data from multiple web sources, raw tables rarely share identical schemas or clean formatting. One source may provide pricing without author metadata, while another provides catalog authorship without retail prices.

This notebook demonstrates the foundational **Data Acquisition → Data Integration → Data Cleaning → Data Validation** stages of the Knowledge Discovery in Databases (KDD) process:

1. **Web Extraction:** Fetch and parse structured book records from two distinct DOM layouts with HTTP timeout and status-code guards.
2. **Schema Integration:** Align shared attributes (`Title`, `Source`) and source-specific attributes (`Price (GBP)`, `Author`) via vertical concatenation.
3. **Data Standardization & Cleaning:** Normalize whitespace and casing, parse formatted currency strings into floating-point numbers, handle structural vs. accidental missing values appropriately, and enforce source-scoped uniqueness.
4. **Quality Verification:** Audit data types, null distributions, unique counts, and descriptive price statistics before and after cleaning.

---

## Pipeline Architecture

```mermaid
flowchart TD
    subgraph Sources["1. Web Data Sources"]
        A["Books to Scrape - Classics Category"]
        B["Open Library - Daily Trending"]
    end

    subgraph Extraction["2. HTML Scraping (Requests + BeautifulSoup4)"]
        C["Parse article.product_pod -> Title & Price (19 rows)"]
        D["Parse li.searchResultItem -> Title & Author (20 rows)"]
    end

    subgraph Integration["3. Schema Alignment (Pandas)"]
        E["Concatenate DataFrames (pd.concat) -> 39 raw rows x 4 columns"]
    end

    subgraph Cleaning["4. Data Cleaning & Standardization"]
        F["Collapse irregular whitespace & lowercase Title and Author"]
        G["Impute missing or blank Author values as 'unknown'"]
        H["Strip currency symbols (£, ,) & cast Price (GBP) to float64"]
        I["Drop missing Titles & deduplicate on (Source, Title)"]
    end

    J["Validated Clean Dataset (39 rows, typed & analysis-ready)"]

    A --> C
    B --> D
    C --> E
    D --> E
    E --> F --> G --> H --> I --> J
```

---

## Data Sources & HTML Selectors

| Source | Target Page | Container Selector | Field Selectors | Sample Rows | Structural Characteristic |
| :--- | :--- | :--- | :--- | ---: | :--- |
| **[Books to Scrape](https://books.toscrape.com/catalogue/category/books/classics_6/index.html)** | Classics Category | `article.product_pod` | `h3 > a[title]` (`Title`), `p.price_color` (`Price (GBP)`) | `19` | Provides demo retail prices in GBP (`£`), omits author names on listing cards. |
| **[Open Library](https://openlibrary.org/trending/daily)** | Daily Trending | `li.searchResultItem` | `h3.booktitle` (`Title`), `span.bookauthor` (`Author`) | `20` | Lists book titles and `"by <Author>"` strings, omits retail pricing. |

---

## Before vs. After Cleaning

### Raw Integrated Sample (Before Cleaning)

Notice the mixed casing, currency symbols stored as strings (`object`), `"by "` prefix handling, and structural `NaN` values across columns:

| Title | Price (GBP) | Source | Author |
| :--- | :--- | :--- | :--- |
| `The Secret Garden` | `£15.08` | `Books to Scrape` | `NaN` |
| `The Metamorphosis` | `£28.58` | `Books to Scrape` | `NaN` |
| `Atomic Habits: An Easy & Proven Way to Build G...` | `NaN` | `Open Library` | `James Clear` |
| `The 48 Laws of Power` | `NaN` | `Open Library` | `Robert Greene` |

### Standardized Output (After Cleaning)

Titles and authors share consistent whitespace and lowercase formatting, missing authors are explicitly labeled `"unknown"`, and prices are true numeric `float64` values:

| Title | Price (GBP) | Source | Author |
| :--- | ---: | :--- | :--- |
| `the secret garden` | `15.08` | `Books to Scrape` | `unknown` |
| `the metamorphosis` | `28.58` | `Books to Scrape` | `unknown` |
| `atomic habits: an easy & proven way to build g...` | `NaN` | `Open Library` | `james clear` |
| `the 48 laws of power` | `NaN` | `Open Library` | `robert greene` |

---

## Data Cleaning Rules & Design Rationale

| Step | Transformation Applied | Engineering Rationale |
| :--- | :--- | :--- |
| **1. Text Normalization** | `.str.split().str.join(" ").str.lower()` on `Title` and `Author`, mapping empty strings `""` to `pd.NA`. | Collapses multi-space/newline artifacts from raw HTML DOM nodes and prevents case-mismatch duplicates (e.g., `"The Secret Garden"` vs. `"the  secret garden"`). |
| **2. Author Imputation** | Missing or blank `Author` entries are filled with `"unknown"`. | Avoids null values in categorical grouping while explicitly distinguishing unattributed store listings from known authors. |
| **3. Prefix Stripping** | `.removeprefix("by ")` during Open Library extraction. | Isolates clean author names (`"James Clear"`) from presentation text (`"by James Clear"`). |
| **4. Currency Parsing** | Removes `"£"` and `","`, then casts via `pd.to_numeric(..., errors="coerce")`. | Converts string prices into `float64` so arithmetic aggregation (mean, median, quartiles, std) works directly. |
| **5. Preserving Missing Prices** | Keeps `Price (GBP)` as `NaN` for Open Library records instead of filling with `0`. | Imputing `0.0` for unpriced catalog entries would severely bias mean and quartile calculations downward; `NaN` ensures statistics reflect only observed retail prices. |
| **6. Entity & Duplicate Guards** | `dropna(subset=["Title"])` followed by `drop_duplicates(subset=["Source", "Title"])`. | Enforces non-null primary identifiers and guarantees at most one record per book title within each source. |

---

## Sample Summary & Statistical Findings

From the captured execution in [`knowledge_discovery_web_scraping (4).ipynb`](knowledge_discovery_web_scraping%20%284%29.ipynb):

- **Total Integrated Records:** `39` (`20` from Open Library, `19` from Books to Scrape)
- **Null Audit Improvement:**
  - `Title`: `0` nulls → `0` nulls
  - `Source`: `0` nulls → `0` nulls
  - `Author`: `19` nulls → **`0` nulls** (imputed as `"unknown"`)
  - `Price (GBP)`: `20` nulls preserved intentionally (`19` valid `float64` shop prices)
- **Authorship Diversity (Open Library):** `18` unique authors across `20` daily trending books (e.g., *Suzanne Collins* appears twice with *The Hunger Games* and *Sunrise on the Reaping*).

### Price Distribution (`Books to Scrape` — Classics Category, GBP)

| Statistic | Value |
| :--- | ---: |
| **Observed Count** | `19` |
| **Mean** | `£36.55` |
| **Standard Deviation** | `£13.54` |
| **Minimum** | `£14.82` |
| **25th Percentile (Q1)** | `£28.33` |
| **Median (50th Percentile)** | `£35.01` |
| **75th Percentile (Q3)** | `£46.27` |
| **Maximum** | `£58.63` |

---

## Cleaned Dataset Schema

| Column | Pandas Dtype | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `Title` | `object` (`str`) | No | Whitespace-normalized, lowercase book title |
| `Price (GBP)` | `float64` | Yes (`NaN`) | Retail price in British Pounds (`NaN` if source does not list prices) |
| `Source` | `object` (`str`) | No | Origin platform (`"Books to Scrape"` or `"Open Library"`) |
| `Author` | `object` (`str`) | No | Whitespace-normalized, lowercase author name (`"unknown"` when unavailable) |

---

## Repository Structure

```text
knowledge-discovery-web-scraping/
├── knowledge_discovery_web_scraping (4).ipynb   # Main scraping, integration & cleaning notebook
├── requirements.txt                             # Python package dependencies
├── .gitignore                                   # Standard Python & Jupyter ignore rules
└── README.md                                    # Project documentation
```

---

## Getting Started

### Option 1: Run Immediately in Google Colab

Click the **[Open in Colab](https://colab.research.google.com/github/omarmohamed-909/knowledge-discovery-web-scraping/blob/main/knowledge_discovery_web_scraping%20%284%29.ipynb)** badge at the top of this README to launch and execute all cells in your browser with zero local setup.

### Option 2: Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/omarmohamed-909/knowledge-discovery-web-scraping.git
   cd knowledge-discovery-web-scraping
   ```

2. **(Optional) Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook and run all cells:**
   ```bash
   jupyter notebook "knowledge_discovery_web_scraping (4).ipynb"
   ```

---

## Tech Stack

- **[Python 3](https://www.python.org/)** — Core programming language
- **[Requests](https://docs.python-requests.org/)** — HTTP requests with timeout and error handling (`raise_for_status()`)
- **[BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)** — HTML DOM parsing and attribute extraction
- **[Pandas](https://pandas.pydata.org/)** — DataFrame integration, string/numeric cleaning, deduplication, and summary statistics
- **[Jupyter Notebook](https://jupyter.org/)** — Interactive execution and rich HTML table rendering
