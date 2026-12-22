# Instacart Market Basket Analysis Using PySpark

## 1. Project Overview

This project focuses on analysing grocery purchase behaviour using Apache Spark (PySpark). The Instacart Market Basket Analysis dataset contains information about customer orders, products, aisles, departments, and historical purchasing patterns.

The main objective is to process a large real-world dataset using PySpark, perform data cleaning and meaningful transformations, analyse grocery purchasing patterns, and store the processed data in Parquet format.

## 2. Problem Statement

Online grocery platforms generate large amounts of customer purchase data every day. Analysing this data helps understand customer preferences, frequently purchased products, reorder behaviour, and shopping patterns.

This project uses PySpark to process the Instacart dataset and demonstrates large-scale data processing, schema validation, data cleaning, null handling, duplicate removal, data transformation, aggregation, and Parquet storage.

## 3. Dataset Description

- **Dataset Name:** Instacart Market Basket Analysis
- **Domain:** E-commerce / Retail / Grocery
- **Dataset Format:** CSV
- **Number of CSV Files:** 6
- **Total Dataset Size:** Approximately 680.32 MB (0.66 GB)

### Dataset Source

The dataset was obtained from Kaggle:

https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

### Google Drive Dataset Link

Since the original dataset is large, it is stored in Google Drive instead of GitHub.

[Click here to access the Instacart Dataset](https://drive.google.com/file/d/1nH9sQLYC4ajANKjcOLR3D3dM2RZFRbJh/view?usp=sharing)

### Files Used

| File Name | Description |
|---|---|
| aisles.csv | Contains aisle IDs and aisle names |
| departments.csv | Contains department IDs and department names |
| orders.csv | Contains customer order information |
| products.csv | Contains product details |
| order_products__prior.csv | Contains products purchased in previous orders |
| order_products__train.csv | Contains products purchased in training orders |

### Original Dataset Sizes

| File | Size |
|---|---:|
| aisles.csv | Less than 0.01 MB |
| departments.csv | Less than 0.01 MB |
| orders.csv | 103.92 MB |
| order_products__prior.csv | 550.80 MB |
| order_products__train.csv | 23.54 MB |
| products.csv | 2.07 MB |
| **Total** | **680.32 MB** |

## 4. Technologies Used

- Python
- Apache Spark
- PySpark
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub
- CSV
- Parquet

## 5. Project Implementation
