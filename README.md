# Statistical Business Analysis

## Project Overview

This project applies descriptive statistics, hypothesis testing, correlation, confidence intervals, and linear regression to two business datasets. The aim is to identify patterns in sales performance and customer churn that could inform business decisions.

## Datasets

- **sales_data (1).csv**: 100 sales transactions with Date, Product, Quantity, Price, Customer_ID, Region, and Total_Sales. No missing values. Total_Sales equals Quantity × Price in every row.
- **customer_churn.csv**: 500 customer records with CustomerID, Tenure, MonthlyCharges, TotalCharges, Contract, PaymentMethod, PaperlessBilling, SeniorCitizen, and Churn. No missing values.
- **business_data.csv**: a copy of the sales dataset saved for submission.

## Setup Instructions

1. Install Python 3.8 or later.
2. Install the required libraries:
3. Place `sales_data (1).csv` and `customer_churn.csv` in the same folder as the notebook.
4. Open `statistical_analysis.ipynb` in Jupyter or Google Colab and run all cells in order.

The notebook reads `sales_data (1).csv` using that exact file name. If you rename the file, update the `read_csv` line in the second cell.

## Code Structure

## Methods

- Descriptive statistics (mean, median, mode, standard deviation, range)
- Normality testing (Shapiro-Wilk) and skewness
- Pearson correlation
- Welch's t-test and Mann-Whitney U test
- One-way ANOVA
- Chi-square test of independence
- 95% confidence intervals using the t-distribution
- Simple linear regression

## Key Findings

**Sales data**
- Quantity is a significant predictor of Total_Sales (slope 26,629.54, p < 0.001, R² = 0.473).
- No significant difference in average sales across products (ANOVA p = 0.093) or regions (ANOVA p = 0.097).
- No significant difference between Laptop and Phone sales (Welch p = 0.575).

**Churn data**
- Churned customers have much shorter tenure: 6.0 months on average, compared with 40.2 months for customers who stayed (p < 0.001).
- Month-to-month contracts churn at 20.6%, compared with 4.3% for one-year and 6.9% for two-year contracts (χ² = 27.72, p < 0.001).
- Monthly charges are higher for churned customers (p = 0.010 Welch, p = 0.018 Mann-Whitney). This does not pass the Bonferroni-adjusted threshold of 0.017 under Mann-Whitney, so it is treated as suggestive.

## Limitations

- The sales data appears synthetic: Price varies widely for the same product, and each customer appears only once.
- TotalCharges does not equal Tenure × MonthlyCharges in any row, so results involving TotalCharges are unverified.
- The sales data has no marketing spend column, so a correlation with marketing spend could not be computed.
- The churn coding (1 = churned) is assumed.

## Testing Evidence

Hypothesis test results are listed in `hypothesis_tests_results.txt`. The notebook contains the full output for every test.

## Visual Documentation

The notebook includes histograms of Quantity, Price, and Total_Sales, and a Pearson correlation heatmap for the churn variables.
