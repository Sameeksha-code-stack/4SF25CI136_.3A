# Instacart Market Basket Analysis using PySpark

## 1. Project Overview

This project focuses on analyzing the Instacart Market Basket Analysis dataset using Apache Spark (PySpark) in Databricks.

The objective is to process a large-scale grocery shopping dataset, perform data cleaning and preprocessing, apply meaningful transformations, and analyze customer purchasing patterns.

The project demonstrates how PySpark can efficiently handle large datasets and how processed data can be stored in Parquet format.

## 2. Problem Statement

The Instacart dataset contains millions of grocery orders and product purchase records.

The goal of this project is to:
- Load and process large CSV datasets using PySpark.
- Understand the structure and schema of the datasets.
- Identify missing values, duplicate records, and invalid data.
- Clean and transform the data.
- Analyze product purchasing patterns.
- Store the final processed dataset in Parquet format.

## 3. Dataset Description

**Dataset Name:** Instacart Market Basket Analysis

**Dataset Source:** Kaggle

https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

**Original Dataset Size:** Approximately 680 MB

### Dataset Files

| File Name | Number of Records |
|---|---:|
| orders.csv | 3,421,083 |
| products.csv | 49,688 |
| aisles.csv | 134 |
| departments.csv | 21 |
| order_products__prior.csv | 32,434,489 |
| order_products__train.csv | 1,384,617 |

**Total purchase records (prior + train):** 33,819,106

## 4. Technologies Used

- Python
- Apache Spark
- PySpark
- Databricks Free Edition
- CSV
- Parquet
- GitHub

## 5. Data Storage

All six CSV files were uploaded to a Databricks Volume.

**Storage Location:**

`/Volumes/workspace/default/instacart_data/`

The processed output was saved in:

`/Volumes/workspace/default/instacart_data/processed_instacart/`

## 6. Data Processing and Cleaning

The following operations were performed:

1. Loaded all six CSV files using PySpark.
2. Defined and inspected dataset schemas.
3. Used PERMISSIVE mode to handle malformed records.
4. Checked for corrupted records.
5. Identified missing values.
6. Checked duplicate records.
7. Checked for duplicate records and applied deduplication using appropriate key columns. No duplicate records were removed.
8. Validated important columns and values.
9. Handled missing values where appropriate.

The missing values in `days_since_prior_order` were retained because they represent customers' first recorded orders.

## 7. Data Transformations

The following transformations were performed using PySpark:

1. Combined prior and train purchase datasets using `unionByName()`.
2. Joined purchase records with the orders dataset.
3. Joined purchase records with the products dataset.
4. Joined aisle information.
5. Joined department information.
6. Renamed columns for better understanding.
7. Added a project identification column.
8. Categorized orders into morning, afternoon, and evening shopping periods.
9. Classified purchases as reordered or not reordered.
10. Converted numerical day-of-week values into readable day names.

## 8. Data Analysis

The processed dataset was used to explore:

- Popularly purchased products.
- Department-wise purchasing patterns.
- Product reorder percentages.
- Shopping activity across different time periods.
- Customer shopping patterns based on days of the week.

## 9. Parquet Storage

After completing the transformations, the final processed dataset was saved in Parquet format.

Parquet was selected because it:
- Uses columnar storage.
- Supports efficient data compression.
- Provides faster analytical queries.
- Preserves the dataset schema.

The saved Parquet data was read back into PySpark to verify successful storage and retrieval.

## 10. Project Outcome

This project demonstrates the use of PySpark for large-scale data processing and analysis.

The original Instacart dataset was loaded, examined, cleaned, transformed, and stored in Parquet format.

The analysis provides insights into grocery purchasing patterns, popular products, reorder behaviour, and shopping trends.

## 11. Repository Contents

- `README.md` – Project documentation.
- `N_Instacart_Market_Basket_Analysis.ipynb` – Complete PySpark notebook.
- `parquet_output.png` – Screenshot showing the processed Parquet files in Databricks.

## 12. Conclusion

The project provided practical experience in handling large datasets using Apache Spark and PySpark.

It demonstrated data loading, schema validation, data cleaning, joins, transformations, analytical operations, and Parquet storage.

The project highlights the importance of distributed data processing when working with large-scale datasets.
