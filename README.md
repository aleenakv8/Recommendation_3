# Frequently Bought Together Recommendation System

A Python-based recommendation system that identifies products frequently purchased together using customer purchase history.

## Project Overview

This project analyses purchase transaction data to discover relationships between products. It identifies product combinations based on how frequently they appear together in the same order and recommends related products.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Joblib

## Key Features
- Analyse customer purchase history.
- Identify products purchased in the same order.
- Generate product combinations.
- Calculate purchase frequency.
- Recommend frequently purchased products together.

## Techniques Used
- Data Analysis
- Product Pair Generation
- Combination Frequency Analysis
- Grouping and Sorting
- Purchase-Based Recommendations

## Project Workflow
1. Load purchase history data.
2. Extract order IDs and product variant IDs.
3. Generate product pairs from each order.
4. Count the frequency of product pairs.
5. Sort product pairs by purchase frequency.
6. Recommend frequently purchased products together.

## Dataset
- **Dataset file:** `purchasedata.pkl`
- **Total records:** 275
- **Columns:** 42

## Project Notebook

[View Frequently Bought Together Notebook](./frequentlyBought.ipynb)

## How to Run

Install the required libraries:

```bash
pip install pandas numpy matplotlib joblib
```

Open `frequentlyBought.ipynb` using Jupyter Notebook and run the cells.

## Key Learning Outcomes
- Analysing customer purchase data.
- Finding relationships between products.
- Generating product pairs.
- Identifying frequently purchased products.
- Building purchase-based recommendation logic.

## Project Details
- **Domain:** Data Science
- **Programming Language:** Python
- **Project Type:** Product Recommendation System
  
