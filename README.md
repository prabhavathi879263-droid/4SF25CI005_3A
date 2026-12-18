# Olist Customers Dataset — Data Cleaning, EDA & Feature Engineering

## Project Overview
This project performs data quality assessment, cleaning, exploratory data analysis (EDA), visualization, and feature engineering on the Olist Customers dataset to uncover customer geographic distribution and location patterns across Brazil.

## Dataset Source
* **Original Dataset:** `olist_customers_dataset.csv`
* **Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Objectives
* Inspect data quality including missing values, duplicates, data types, and formatting inconsistencies.
* Clean and prepare the dataset for reliable analysis.
* Perform exploratory data analysis (EDA) with clear, labeled visualizations.
* Engineer meaningful features to support deeper customer insights.

## Methodology
1. **Data Loading:** Loaded `olist_customers_dataset.csv` using Pandas in a Jupyter notebook (`Milestone2 (1).ipynb`).
2. **Data Cleaning:** Checked for null values, duplicate rows, inconsistent text formatting in city and state names, and verified column data types.
3. **EDA & Visualization:** Analyzed customer distributions across states, cities, and zip code prefixes using summary statistics and visualizations.
4. **Feature Engineering:** Created derived features from existing location and identifier columns to highlight geographic patterns.
5. **Documentation & Reproducibility:** Organized the workflow into clearly commented sections for easy execution and review.

## Key Findings
* The dataset contains unique customer order identifiers (`customer_id`), permanent customer identifiers (`customer_unique_id`), zip code prefixes (`customer_zip_code_prefix`), cities (`customer_city`), and states (`customer_state`).
* Customer distribution is heavily concentrated in major Brazilian states and urban centers (such as São Paulo, Rio de Janeiro, and Minas Gerais).
* Zip code prefix analysis reveals strong regional clustering of customers around metropolitan areas.
* Data quality checks confirm clean formatting across core identifier and location fields, with duplicate and missing-value checks documented in the notebook.

## Engineered Features
* **Location & Grouping Features:** Derived features based on `customer_state`, `customer_city`, and `customer_zip_code_prefix` to group customers geographically and summarize regional concentration.
* **Customer Activity Indicators:** Features comparing `customer_id` and `customer_unique_id` counts to distinguish unique vs. repeat customer records.

## How to Run the Code
1. Clone or download this repository.
2. Make sure Python 3 and the required libraries are installed:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
```
3. Open `Milestone2 (1).ipynb` in Jupyter Notebook or Google Colab.
4. Ensure `olist_customers_dataset.csv` is in the same directory as the notebook.
5. Run all cells sequentially from top to bottom.

## Repository Contents
* `Milestone2 (1).ipynb` — Complete Python notebook covering data loading, cleaning, EDA, visualizations, and feature engineering.
* `olist_customers_dataset.csv` — Original raw CSV dataset.
* `README.md` — Project overview and documentation.
