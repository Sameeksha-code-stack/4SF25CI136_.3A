# Instacart Market Basket Analysis Using PySpark

## 1. Project Overview

This project performs large-scale grocery purchase behaviour analysis using **Apache Spark (PySpark)**. The Instacart Market Basket Analysis dataset contains customer order information, product details, aisle and department information, and historical product purchases.

The objective is to understand the data structure and quality, clean and transform it using PySpark DataFrame operations, perform meaningful grocery purchase behaviour analysis, and store the processed data in **Parquet** format.

## 2. Problem Statement

Grocery platforms generate large volumes of customer order and product-purchase data. Analysing this data can help identify frequently purchased products, understand reorder behaviour, and examine shopping patterns across product aisles and departments.

This project uses PySpark to process the Instacart dataset and demonstrate CSV ingestion, schema validation, data-quality checks, null handling, duplicate removal, transformations, aggregation, and Parquet storage.

## 3. Dataset Description

- **Dataset name:** Instacart Market Basket Analysis
- **Domain:** E-commerce / Retail / Grocery
- **Dataset source:** [Kaggle – Instacart Market Basket Analysis](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis)
- **File format:** CSV
- **Number of CSV files:** 6
- **Total original size:** Approximately **680.32 MB** (about **0.66 GB**, based on the downloaded uncompressed files)

### Files included

| File | Description |
|---|---|
| `orders.csv` | Order-level information such as user, order sequence, day, hour, and time since the previous order |
| `products.csv` | Product information, including product name, aisle ID, and department ID |
| `order_products__prior.csv` | Products purchased in users' prior orders |
| `order_products__train.csv` | Products purchased in the training orders |
| `aisles.csv` | Aisle ID and aisle name |
| `departments.csv` | Department ID and department name |

The original dataset is not included in this GitHub repository because of its size. Download it from the Kaggle source above and place the six CSV files in a folder named `dataset` beside the notebook.

### Original file sizes

| File | Approximate size |
|---|---:|
| `aisles.csv` | Less than 0.01 MB |
| `departments.csv` | Less than 0.01 MB |
| `orders.csv` | 103.92 MB |
| `order_products__prior.csv` | 550.80 MB |
| `order_products__train.csv` | 23.54 MB |
| `products.csv` | 2.07 MB |
| **Total** | **680.32 MB** |

**Record counts:** Fill in the exact record counts after running the notebook's PySpark `count()` operations. Do not use estimated counts in place of the counts produced by your downloaded files.

## 4. Tools and Technologies

- Python
- Apache Spark
- PySpark
- Jupyter Notebook
- Visual Studio Code
- CSV for source data
- Parquet for processed output
- Git and GitHub for version control and submission

## 5. Project Workflow

1. **Environment setup:** Import the required libraries and create a Spark session.
2. **Dataset verification:** Set the dataset directory, check that all six CSV files are available, and calculate their original file sizes.
3. **Dataset loading:** Read the CSV files into separate PySpark DataFrames using appropriate CSV options.
4. **Initial exploration:** Display column names, schemas, record counts, and sample rows.
5. **Malformed-record detection:** Use permissive CSV parsing and inspect corrupt-record information where applicable.
6. **Schema validation:** Check inferred data types and apply explicit type corrections where required.
7. **Data-quality analysis:** Examine null values, duplicate records, invalid values, and basic statistics.
8. **Data transformation:** Apply meaningful DataFrame operations for grocery purchase behaviour analysis.
9. **Null handling:** Handle missing values according to their business meaning. For example, a missing `days_since_prior_order` value can represent a user's first order and should not automatically be treated as an error.
10. **Duplicate removal:** Identify and remove duplicates where appropriate, then compare record counts before and after removal.
11. **Final validation:** Review the final schema, row count, column count, null values, duplicates, and sample records.
12. **Parquet storage:** Write the processed DataFrame to Parquet, read it back, and verify the saved data.

## 6. Planned Analysis and Transformations

The transformations are selected to support grocery purchase behaviour analysis. Depending on the final notebook implementation, they may include:

- Combining prior and training order-product records while retaining their source category.
- Joining order-product records with order details and product information.
- Enriching product records with aisle and department names.
- Filtering invalid or incomplete records based on required identifiers and business rules.
- Creating readable labels for order day and purchase time information.
- Creating indicators for reordered products and first orders.
- Calculating order-level product counts.
- Aggregating purchase counts by product, aisle, and department.
- Sorting products by purchase frequency.
- Using window functions to rank products within relevant groups.

Update this list if the final notebook implements a different set of transformations.

## 7. Data Quality Checks

The notebook checks:

- Null values in relevant columns.
- Exact duplicate rows and duplicate business keys where appropriate.
- Invalid values, such as out-of-range order day or hour values, non-positive order sequence values, and invalid reorder indicators.
- Whether data types match the meaning of each column.
- Whether required identifiers are present before records are used in joins and analysis.
- Whether the processed data retains a valid schema and expected relationships.

### Null handling

Null values are handled based on their business meaning rather than removing every row containing a null. For example, `days_since_prior_order` can be null for a user's first order. Such values should be preserved or represented with a separate first-order indicator when appropriate. Missing descriptive product, aisle, or department labels may be replaced with an explicit value such as `Unknown` if needed for analysis.

### Duplicate handling

Duplicate rows are identified before removal. Where appropriate, duplicate line items are checked using their order and product identifiers. The notebook records row counts before and after duplicate removal.

### Corrupted records

The CSV files are read using a permissive parsing mode so Spark can continue reading valid rows while malformed records can be inspected. The notebook should document whether malformed records were found in the downloaded files.

## 8. Output

The cleaned and transformed data is saved in **Parquet** format.

Suggested output location:

```text
output/instacart_processed_parquet/
```

The notebook reads the Parquet output back into Spark and validates its schema and record count.

### Why Parquet?

Parquet is a columnar storage format designed for analytical workloads. Compared with plain CSV files, Parquet:

- Preserves column data types and schema information.
- Supports efficient reading of selected columns.
- Often provides better compression and smaller storage size.
- Works well with Spark SQL and analytical processing.
- Supports optimizations such as column pruning and predicate pushdown.

## 9. Results and Observations

Complete this section after running all notebook cells.

- **Original total size:** 680.32 MB (approximately 0.66 GB).
- **Original record counts:** Add the actual count for each CSV file from the notebook.
- **Malformed records:** Add the result of the corrupt-record checks.
- **Duplicate records:** Add the counts found and removed, if any.
- **Null values:** Summarize the important null findings and handling strategy.
- **Final processed record count:** Add the final count from the notebook.
- **Parquet validation:** Record whether the saved Parquet data was successfully read back and whether its schema and count matched.

## 10. Challenges and Solutions

Update these points to reflect the challenges actually encountered during implementation.

- **Large CSV files:** The prior order-products file is approximately 550.80 MB. PySpark is used to process the data rather than loading the entire file into a Pandas DataFrame.
- **Local file paths:** The notebook uses a project-relative `dataset` directory so CSV paths can be managed consistently.
- **Data quality:** Nulls, duplicates, malformed records, and invalid values are checked before final output is generated.
- **Data types:** Schema inspection and type casting ensure numeric identifiers and measures are represented appropriately.
- **Output verification:** The Parquet output is read back into Spark to confirm that it was saved successfully.

## 11. Conclusion

This project demonstrates how PySpark can be used to process a real-world retail dataset containing customer orders and product purchase history. It applies data ingestion, schema validation, data-quality checks, cleaning, transformation, aggregation, and Parquet storage to prepare the data for analysis.

The final observations and conclusions should be completed after executing the notebook and reviewing the actual results.

## 12. Repository Structure

Suggested GitHub repository structure:

```text
Instacart-Market-Basket-Analysis/
│
├── Instacart_Market_Basket_Analysis.ipynb
├── README.md
├── dataset/                         # Do not upload the original large CSV files
├── output/
│   └── instacart_processed_parquet/ # Generated locally; normally do not upload large output
└── screenshots/
    └── parquet_output.png           # Screenshot showing successful Parquet output
```

## 13. How to Run the Project

1. Install Python and Visual Studio Code.
2. Install the Jupyter extension in VS Code.
3. Install the required packages in the notebook environment:

   ```python
   %pip install pyspark pandas matplotlib seaborn
   ```

4. Download the Instacart dataset from the Kaggle link in Section 3.
5. Extract the six CSV files into a folder named `dataset` beside the notebook.
6. Open `Instacart_Market_Basket_Analysis.ipynb` in VS Code.
7. Select the Python kernel and execute the notebook cells in order.
8. Check the generated Parquet output and capture a screenshot for the repository.
9. Update the Results and Observations section with the actual outputs from your run.

---

**Note:** Before submission, update all result-dependent sections with the actual counts and findings printed by the completed notebook. Do not commit the original dataset files to GitHub.
