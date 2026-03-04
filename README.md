# ELT Data Pipeline Project 🏦

## Project Overview

This project demonstrates an **ELT (Extract, Load, Transform) data pipeline** using Python and SQLite.

The pipeline extracts bank data, loads it into a database, and performs transformations using exchange rate information to convert financial values into different currencies.

The goal of this project is to simulate a **real-world data engineering workflow** including logging, database loading, and data transformation.

---

## Project Workflow

The ELT pipeline follows these steps:

```
Extract → Load → Transform
```

1. **Extract**

   * Bank data is extracted from the source dataset.

2. **Load**

   * Raw data is stored in a **SQLite database**.

3. **Transform**

   * Data is transformed using **exchange rate conversions**.
   * Financial values are converted to different currencies.

4. **Store Results**

   * Transformed data is saved into a CSV file and database table.

5. **Logging**

   * Each stage of the pipeline is logged for monitoring.

Example log entries:

* ETL process started
* Data extraction completed
* Transformation process started
* Data loaded into database
* Process completed

The pipeline records execution progress in a log file. 

---

## Project Structure

```
ELT-Bank-Data-Pipeline
│
├── ELT.ipynb                 # Main ELT pipeline implementation
├── exchange_rate.csv         # Currency exchange rates dataset
├── Transformed Data.csv      # Final transformed dataset
├── Banks.db                  # SQLite database storing bank data
├── Log_progress.txt          # Pipeline execution logs
└── README.md                 # Project documentation
```

---

## Technologies Used

* Python 🐍
* Pandas
* SQLite
* Jupyter Notebook
* CSV Data Processing

---

## Key Features

* Implementation of a **complete ELT pipeline**
* **Currency conversion transformation**
* Data stored in **SQLite database**
* **Logging system** for tracking pipeline progress
* Export of transformed data to CSV

---

## How to Run the Project

1. Clone the repository:

```
git clone https://github.com/your-username/your-repository-name.git
```

2. Navigate to the project directory:

```
cd your-repository-name
```

3. Install required dependencies:

```
pip install pandas
```

4. Open the notebook:

```
jupyter notebook
```

5. Run the notebook:

```
ELT.ipynb
```

---

## Example Use Cases

This project simulates real-world data engineering scenarios such as:

* Financial data processing
* Currency conversion pipelines
* Data warehouse loading
* Automated data transformation workflows

---

## Future Improvements

Possible extensions to this project include:

* Automating the pipeline using **Airflow**
* Adding **scheduled data ingestion**
* Building **data validation checks**
* Storing data in **PostgreSQL or cloud databases**
* Creating dashboards for reporting

---

## Author

This project was created as part of **data engineering and data pipeline practice** to demonstrate ELT concepts and database integration.
