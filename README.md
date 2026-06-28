# Apache Spark Data Processing using PySpark

## Overview

This repository contains my **Week 6 Assignment** completed during the **Celebal Summer Internship 2026**.

The main objective of this assignment was to understand Apache Spark Architecture and perform data processing using PySpark. During this assignment, I worked with the Sample Superstore dataset and performed different DataFrame operations such as filtering, selecting columns, handling null values, modifying data, and saving the processed data in different file formats.

---

## Objective

The objective of this assignment was to:

- Understand Apache Spark Architecture
- Learn Lazy Evaluation and DAG
- Read data from CSV files
- Perform DataFrame transformations
- Filter and select required data
- Rename columns and change data types
- Add new columns
- Handle null values
- Build a simple data processing pipeline
- Save processed data in CSV and Parquet formats
- Learn Spark performance optimization techniques

---

## Technologies Used

- Apache Spark
- PySpark
- Databricks Community Edition
- Python

---

## Dataset

**Sample Superstore Dataset**

The dataset contains sales information such as customer details, product details, sales, profit, discount, region, category, and order information.

---

## Tasks Performed

During this assignment, I performed the following tasks:

- Loaded the CSV dataset into a Spark DataFrame.
- Explored the dataset and checked its schema.
- Displayed summary statistics for numerical columns.
- Checked and handled null values.
- Selected only the required columns.
- Filtered data using different conditions.
- Renamed columns and changed data types.
- Added new calculated columns.
- Built a simple Read → Transform → Filter → Write pipeline.
- Saved the processed data in both CSV and Parquet formats.

---

## Performance & Architecture Insights

While working on this assignment, I learned some important Spark concepts:

- The **Driver** controls the Spark application and schedules tasks.
- **Executors** process the data in parallel.
- The **Cluster Manager** manages the available resources.

I also learned several performance optimization concepts:

- Spark uses **Lazy Evaluation**, so transformations are not executed until an action is called.
- Spark creates a **DAG (Directed Acyclic Graph)** to optimize execution and recover data if any node fails.
- **Wide transformations** involve data shuffling, which is more expensive than narrow transformations.
- **Predicate Pushdown** helps Spark read only the required data from Parquet files, improving performance.
- **Parquet** is faster than CSV because it is a compressed columnar file format.
- Using **`.show()`** is safer than **`.collect()`** when working with large datasets because it avoids loading all data into the Driver's memory.

---

## Files Included

- `Week6_Spark_Data_Processing_PySpark.ipynb` – PySpark implementation
- `Week6_Theory_Report.pdf` – Theory answers and assignment report
- `README.md` – Project documentation

---

## Learning Outcome

This assignment helped me understand the basics of Apache Spark and PySpark. I learned how Spark processes large datasets, performs DataFrame transformations, handles null values, builds simple data pipelines, and improves performance using concepts such as Lazy Evaluation, DAG, Shuffle, and Predicate Pushdown.

---

## Author

**Keshav Kumar Sharma**

Celebal Summer Internship 2026
