# Superstore Sales and Profit Analysis

## Project Overview

This project analyzes a Superstore dataset to understand sales performance, profitability, and key business drivers. The objective is to identify patterns across products, categories, and regions, and generate insights that can support better business decisions.

## Tools and Technologies

* Python
* Pandas
* Matplotlib
* Seaborn
* Git and GitHub
* Power BI (next phase)

## Dataset

The dataset contains transactional data including orders, products, customers, and financial metrics such as sales, discounts, and profit.

* Number of records: 9,994
* Number of features: 21

## Data Preparation

* Converted date columns to datetime format
* Verified absence of missing values
* Ensured correct data types

## Feature Engineering

The following features were created to support analysis:

* Year and Month from Order Date
* Profit Margin (Profit / Sales)
* Shipping Days (difference between Ship Date and Order Date)

## Analysis

The analysis focuses on:

* Sales and profit by category
* Performance by sub-category
* Regional performance
* Relationship between discount and profit

## Key Findings

* Some sub-categories generate losses despite high sales
* Higher discounts are associated with lower profitability
* Profitability varies across categories and regions

## Next Steps

The next phase consists of building a Power BI dashboard to visualize key metrics and insights.

## Project Structure

```
SuperStore_Project/
│── Superstore.csv
│── Superstore_clean.csv
│── analysis.ipynb
│── README.md
```

## Author

Angel Sanchez
