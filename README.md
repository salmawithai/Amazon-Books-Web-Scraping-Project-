# Amazon Books Web Scraping and Exploratory Data Analysis

## Project Overview

Built an automated web scraping and data analysis pipeline using Python to collect, clean, process, and analyze book listings from Amazon India.

The project collected book information across 16 pages and transformed the scraped data into a structured dataset for Exploratory Data Analysis (EDA).

## Project Objectives

- Automate book data collection from Amazon India.
- Extract book titles, authors, ratings, review counts, prices, product links, and page numbers.
- Clean and preprocess the collected data.
- Identify pricing patterns, customer rating trends, and popular books.
- Visualize insights using Python data visualization libraries.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- lxml
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- ScraperAPI

## Data Collection and Web Scraping

- Developed an automated web scraping pipeline using Python, Requests, and BeautifulSoup.
- Applied HTTP headers, session handling, pagination, and ScraperAPI for data extraction.
- Collected book information across 16 Amazon India listing pages.
- Extracted book titles, author names, ratings, review counts, prices, product links, and page numbers.
- Saved the raw dataset in CSV format.

## Data Cleaning and Preprocessing

- Collected 258 raw book records.
- Identified and removed one duplicate book title.
- Retained the record with a valid product link.
- Produced a cleaned dataset containing 257 unique book records.
- Converted rating, review count, and price columns into appropriate numerical formats.
- Handled missing author names using the value "Unknown".
- Preserved other missing values rather than introducing fabricated data.
- Exported the cleaned dataset into CSV and Excel formats.

## Exploratory Data Analysis (EDA)

Performed EDA using Pandas, Matplotlib, and Seaborn.

Analysis included:

- Price distribution and price category analysis.
- Book rating distribution.
- Top authors by number of books.
- Most-reviewed books.
- Page-wise book distribution.
- Author-wise average ratings.
- Price vs. rating relationship.
- Price vs. review count relationship.
- Review count vs. rating relationship.
- Correlation heatmap.
- Rating distribution across price categories.

## Key Findings

- Analyzed 257 unique book records.
- Average book price: ₹491.14.
- Median book price: ₹373.
- Average customer rating: 4.52 out of 5.
- Maximum review count: 420,000.
- J.K. Rowling had the highest number of listings, with 15 books.
- Premium books had the highest average rating among the analyzed price categories, at 4.67.
- Price and rating showed a weak positive correlation of 0.225.
- Review count and rating showed almost no linear correlation, at 0.038.

## Project Structure

```text
Amazon-Books-Web-Scraping-Project/
│
├── data/
│   ├── raw/
│   │   └── amazon_books_raw.csv
│   │
│   └── processed/
│       ├── amazon_books_cleaned.csv
│       └── amazon_books_cleaned.xlsx
│
├── amazon2.ipynb
├── amazon_books_eda.ipynb
├── amazon2_backup.ipynb
├── README.md
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/salmawithai/Amazon-Books-Web-Scraping-Project-.git
cd Amazon-Books-Web-Scraping-Project-
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install requests beautifulsoup4 lxml pandas numpy matplotlib seaborn jupyter python-dotenv openpyxl
```

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `amazon_books_eda.ipynb` to explore the cleaned dataset and visualizations.

**Note:** The scraping notebook uses ScraperAPI credentials stored securely in a local `.env` file. Never commit API keys or expose them in notebooks. The existing raw and cleaned datasets can be used for EDA without running the scraper again.

## Limitations

- The dataset contains 257 unique listings collected from 16 pages.
- Some ratings, review counts, and product links were unavailable.
- Amazon listings and product information may change over time.
- The results represent the collected dataset and not the entire Amazon India book catalog.

## Conclusion

This project demonstrates an end-to-end data workflow covering web scraping, data cleaning, preprocessing, exploratory data analysis, and visualization.

It provides practical experience in Python-based data collection and data analysis, while identifying useful patterns in Amazon India book listings.
