# Brazilian E-Commerce Analytics

## Project Overview

An end-to-end data engineering and analytics project built using **Databricks, Apache Spark SQL, and Delta Lake**. This project analyzes the Brazilian Olist E-Commerce dataset to uncover sales trends, customer behavior, payment preferences, delivery performance, and data quality.

The solution follows the **Medallion Lakehouse Architecture**, transforming raw CSV data into curated analytical tables and an interactive dashboard.

## Technologies Used

- Databricks Free Edition
- Apache Spark SQL
- Delta Lake
- Medallion Architecture (Bronze, Silver, Gold)
- SQL
- GitHub

## Data Architecture

The project uses a three-layer Medallion architecture:

- **Bronze:** Raw ingestion of the nine Olist CSV datasets.
- **Silver:** Data cleaning, standardization, validation, and deduplication.
- **Gold:** Analytical fact and dimension tables, business summaries, and KPIs.

## Data Modeling

The Gold layer includes a fact table at the order-item level and supporting dimension tables.

**Fact table:**
- `fact_order_items`

**Dimension tables:**
- `dim_customers`
- `dim_products`
- `dim_sellers`
- `dim_date`

Additional Gold tables support payment, review, delivery, sales, and data quality analysis.

## Key Results

- 99,441 orders ingested.
- 112,650 order items analyzed.
- 32,951 unique products.
- 3,095 unique sellers.
- R$13.59 million in product sales.
- R$2.25 million in freight revenue.
- 99.77% overall data quality pass rate.

## Business Analysis

The project explores:

- Monthly sales trends
- Top-selling product categories
- Sales by customer state
- Payment method distribution
- Customer review score distribution
- Delivery performance
- Data quality across source datasets

## Dashboard

The interactive Databricks dashboard presents key business metrics and analytical visualizations.

![Brazilian E-Commerce Analytics Dashboard](brazilian_ecommerce_dashboard.png)

## Data Quality

Data quality checks were implemented across the source datasets to identify missing identifiers, invalid values, missing product attributes, and duplicate geolocation records.

The Gold layer includes consolidated data quality reporting.

## Repository Contents

- `brazilian_ecommerce_dashboard.png` — Dashboard screenshot
- `README.md` — Project documentation
- `01_brazilian_ecommerce_data_exploration.ipynb` — Databricks notebook containing data exploration, transformation, data quality checks, and analytics.

## Dataset

Brazilian E-Commerce Public Dataset by Olist, available on Kaggle.

