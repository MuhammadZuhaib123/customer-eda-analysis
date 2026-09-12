# Customer EDA Analysis

## Overview

This project performs **Exploratory Data Analysis (EDA)** on customer data using Python. The analysis explores customer demographics, customer segments, countries, regions, acquisition costs, data quality, and VIP customer distribution through statistical summaries and visualizations.

The goal is to understand the structure and patterns within the customer dataset before applying further data analysis or machine learning techniques.

## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

## Dataset

The analysis uses a customer dataset stored as:

```text
customer_master.csv
```

The dataset contains information such as:

* Customer ID
* Customer name
* Age
* Gender
* Country
* Region
* Customer segment
* Customer acquisition cost
* Postal code

## EDA Performed

### 1. Dataset Exploration

* Loaded the dataset using Pandas
* Viewed sample records
* Checked dataset shape
* Inspected data types and information
* Examined the overall structure of the dataset

### 2. Customer Age & Acquisition Cost

Analyzed the distribution of:

* Customer age
* Customer acquisition cost

Histograms with KDE were used to understand the distributions.

### 3. Customer Demographics

Analyzed customers by:

* Gender
* Customer segment

Bar charts were used to compare the number of customers across categories.

### 4. Data Quality Checks

Performed checks for:

* Unique customer IDs
* Duplicate rows
* Duplicate customer names

This helps identify potential data-quality issues before further analysis.

### 5. Country-Level Analysis

Calculated:

* Customer count by country
* Average customer age by country
* Average acquisition cost by country

Countries were compared based on customer volume and acquisition cost.

### 6. Segment & Gender Analysis

Used a cross-tabulation to examine the gender proportion within each customer segment.

A stacked bar chart was used to visualize the proportions.

### 7. Region & Customer Segment Analysis

Created a pivot table to analyze the **average customer acquisition cost** across:

* Regions
* Customer segments

A heatmap was used to make the comparison easier to interpret.

### 8. Postal Code Analysis

Calculated postal-code length and examined its distribution across different countries.

This provides an additional data-quality and structural check.

### 9. Country & Region Distribution

Analyzed the number of customers across:

* Countries
* Regions

### 10. VIP Customer Analysis

Analyzed the distribution of VIP customers across countries using proportions.

## Visualizations

The project includes:

* Histograms
* KDE distributions
* Bar charts
* Horizontal bar charts
* Stacked bar charts
* Heatmaps
* Pivot-table visualizations

## Project Structure

```text
customer-eda-analysis/
│
├── customer_eda.ipynb
├── customer_master.csv
├── README.md
└── plots/
```

> If the dataset is not yours or has usage restrictions, do not upload the CSV. You can instead mention where the dataset came from and provide instructions for obtaining it.

## Key Skills Demonstrated

This project demonstrates practical experience with:

* Data loading
* Data inspection
* Data cleaning and quality checks
* Pandas DataFrame operations
* `groupby()` and aggregation
* `crosstab()`
* `pivot_table()`
* Sorting and filtering
* Duplicate detection
* Data transformation
* Statistical summaries
* Data visualization
* Matplotlib
* Seaborn
* Exploratory Data Analysis

## Purpose

This project is part of my practical journey in **Python, Data Analysis, and AI/ML**. It focuses on developing the ability to understand and visualize real-world data before applying machine learning techniques.
