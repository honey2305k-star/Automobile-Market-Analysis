# Automobile-Market-Analysis
Automobile Market Analysis Using Databricks and PySpark
# Automobile Market Analysis Using Databricks and PySpark

## 1. Project Overview
This project analyses automobile market data using Databricks, Python, PySpark and SQL. The main objective is to explore automobile prices, manufacturers, engine sizes and body styles to identify useful market insights.

## 2. Tools and Technologies
- Databricks
- Python
- PySpark
- SQL
- Delta Tables
- GitHub

## 3. Dataset
The project uses the `Automobile_data.csv` dataset.

The cleaned dataset contains 201 records and 26 columns.

## 4. Data Cleaning
The following data preparation steps were completed:
- Identified missing values.
- Replaced missing-value markers with null values.
- Converted numerical columns into appropriate data types.
- Removed records with missing vehicle prices.
- Filled missing numerical values using median values.
- Filled missing categorical values using mode values.
- Checked for null values and duplicates.

## 5. Data Storage
The cleaned dataset was saved as a Delta table:

`workspace.automobile_analysis.automobile_cleaned`

## 6. Data Analysis
The project includes SQL and PySpark analysis to investigate:
- Average automobile prices by manufacturer.
- Relationship between engine size and average vehicle price.
- Number of vehicles by body style.

## 7. Visualisations and Dashboard
The project includes charts showing:
- Average automobile prices by manufacturer.
- Average automobile price by engine size.
- Number of cars by body style.

A Databricks SQL dashboard was also created and published.

## 8. Conclusion
This project demonstrates how big data tools can be used to clean, process, analyse and visualise automobile market data. The results help identify pricing patterns and characteristics across different automobile manufacturers and vehicle types.
