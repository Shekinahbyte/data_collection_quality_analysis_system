# Data Collection and Quality Analysis System

## Project Overview

The Data Collection and Quality Analysis System is a Python-based data analytics project developed to demonstrate data collection, data inspection, data cleaning, validation, quality assessment, database integration and data visualisation.

The project uses the Telco Customer Churn dataset to demonstrate how raw data can be transformed into reliable, structured and useful information for analysis.

## Project Objectives

- Collect and load a real-world dataset.
- Inspect and understand the structure of the data.
- Identify missing values and potential data quality issues.
- Perform data validation and cleaning.
- Generate data quality reports.
- Store cleaned data in an SQLite database.
- Perform SQL queries to extract useful insights.
- Create visualisations to communicate findings.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SQLite
- SQL
- GitHub

## Dataset Description

The project uses the Telco Customer Churn dataset, containing 7,043 customer records and 21 columns.

The dataset contains customer information, services, contract types, monthly charges, total charges and churn status.

## Data Cleaning and Quality Results

The project identified 11 missing values in the TotalCharges column.

Investigation showed that all 11 affected records had zero customer tenure. These values were replaced with zero based on this observation, while preserving all customer records.

Final results:

- Original records: 7,043
- Cleaned records: 7,043
- Remaining missing TotalCharges values: 0
- Duplicate records: 0
- Unique customer IDs: 7,043
- SQLite database records: 7,043

## SQL Analysis Findings

The SQL analysis produced the following findings:

1. Customers who stayed: 5,174.
2. Customers who churned: 1,869.
3. Average monthly charges for customers who stayed: 61.27.
4. Average monthly charges for customers who churned: 74.44.
5. Month-to-month contracts represented the largest contract group, with 3,875 customers.

## Project Structure

```text
data_collection_quality_analysis_system/
│
├── notebooks/
│   ├── Data_Collection_and_Quality_Analysis_System.ipynb
│   ├── README.md
│   └── telco_customer_churn_cleaned.csv
│
└── README.md
```

## Future Improvements

- Expand automated data quality checks.
- Develop additional data analysis reports.
- Explore machine learning techniques for customer churn prediction.
- Improve data pipeline automation.

## Author

Shekinah Wambui Ngugi

BSc Computer Science Student

Dedan Kimathi University of Technology (DKUT)
