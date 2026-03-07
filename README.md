# ETL Pipeline for Global Banks Market Capitalization Analysis

## Project Overview

This project implements an ETL (Extract, Transform, Load) pipeline to analyze the market capitalization of the largest banks in the world. The pipeline extracts bank data from Wikipedia, transforms the values into multiple currencies using exchange rates, and loads the processed data into both a CSV file and an SQLite database for further analysis and visualization.

The project demonstrates practical usage of web scraping, data transformation, database loading, SQL analysis, and data visualization using Python.

---

## Project Objectives

- Extract global bank market capitalization data from a Wikipedia page.
- Transform the extracted data by converting USD values into other currencies using exchange rates.
- Load the transformed data into:
  - A CSV file
  - An SQLite database
- Perform SQL queries to analyze the data.
- Visualize insights using Python.

---

## Technologies Used

- Python
- Pandas
- NumPy
- BeautifulSoup (Web Scraping)
- Requests
- SQLite
- Matplotlib
- Jupyter Notebook

---

## Project Structure

```
.
├── ELT.ipynb               # Main notebook containing the ETL pipeline
├── exchange_rate.csv       # Currency exchange rate data
├── Banks.db                # SQLite database containing processed data
├── Transformed Data.csv    # Exported transformed dataset
├── Log_progress.txt        # Log file tracking ETL execution
└── README.md               # Project documentation
```

---

## ETL Pipeline Steps

### 1. Extract

- Data is scraped from the Wikipedia page listing the largest banks by market capitalization.
- BeautifulSoup parses the HTML page.
- Bank names and market capitalization values (in USD billions) are extracted and stored in a Pandas DataFrame.

---

### 2. Transform

- Market capitalization values are converted from USD to other currencies using exchange rates from `exchange_rate.csv`.
- The transformation process generates additional columns representing the market capitalization in different currencies.
- Numerical values are rounded for better readability.

---

### 3. Load

The processed dataset is loaded into two storage systems.

#### CSV File

The transformed dataset is saved as `Transformed Data.csv`.

#### SQLite Database

Data is inserted into the `Largest_banks` table inside `Banks.db`.

---

## Logging System

The pipeline includes a logging mechanism that records each stage of execution in `Log_progress.txt`.

Example entries from the log file include:

- ETL process initialization
- Data extraction completion
- Data transformation completion
- Data loading to CSV and database
- Query execution
- Process completion

Example log entry:

```
Preliminaries complete. Initiating ETL process is done at 2026-03-07-14:2241
```

---

## SQL Analysis Performed

### Top 10 Banks by Market Capitalization

Retrieves the ten largest banks based on USD market capitalization.

```sql
SELECT Name, MC_USD_Billion
FROM Largest_banks
ORDER BY MC_USD_Billion DESC
LIMIT 10;
```

---

### Average Market Capitalization

```sql
SELECT AVG(MC_USD_Billion) AS Average_Market_Cap
FROM Largest_banks;
```

---

### Maximum and Minimum Market Capitalization

```sql
SELECT 
MAX(MC_USD_Billion) AS Max_Market_Cap,
MIN(MC_USD_Billion) AS Min_Market_Cap
FROM Largest_banks;
```

---

### Count Total Banks

```sql
SELECT COUNT(*) AS Total_Banks
FROM Largest_banks;
```

---

## Data Visualization

The project visualizes the **Top 10 banks by market capitalization** using a bar chart created with Matplotlib.

The visualization highlights the dominance of the largest financial institutions in the global banking sector.

---

## Key Insights

- A small number of banks dominate the global banking market in terms of market capitalization.
- The top 10 banks hold a significant share of total banking market value.
- Market capitalization distribution is highly concentrated among leading banks.

---

## How to Run the Project

### 1. Install Dependencies

```bash
pip install pandas numpy matplotlib beautifulsoup4 requests
```

### 2. Run the Notebook

Open the Jupyter notebook:

```bash
jupyter notebook ELT.ipynb
```

Run the cells sequentially to execute the ETL pipeline.

---

## Possible Improvements

- Automate scheduled ETL runs using Airflow or cron jobs.
- Add error handling and retry mechanisms for web scraping.
- Expand currency conversions using real-time exchange rate APIs.
- Store data in a more scalable database such as PostgreSQL.
- Build dashboards using Power BI or Tableau.

---

## Conclusion

This project demonstrates a complete data engineering workflow, including data extraction from the web, transformation using exchange rates, loading into structured storage, SQL-based analysis, and visualization. It provides a practical example of building a simple yet effective ETL pipeline using Python.
