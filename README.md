# E-Commerce Customer Segmentation Using RFM Analysis

## Project Overview
This project focuses on analyzing e-commerce transaction data and segmenting customers based on their purchasing behaviour using RFM (Recency, Frequency, Monetary) Analysis.

The objective is to identify valuable customers, understand customer purchasing patterns, and recommend suitable marketing campaigns for different customer segments.

## Dataset
- **Dataset:** Online Retail II
- **Source:** Kaggle
- **Original Records:** 1,067,371
- **Cleaned Records:** 805,549
- **Customers Analysed:** 5,878

## Tools and Technologies
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Excel
- Power BI / Tableau (for final visualization)

## Project Workflow

### 1. Data Cleaning
- Handled missing customer IDs.
- Removed cancelled transactions.
- Removed negative and invalid quantities.
- Removed non-positive prices.
- Converted date columns into appropriate formats.
- Created a Sales column using Quantity × Price.

### 2. RFM Analysis
Calculated three important customer metrics:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much a customer spent.

Assigned RFM scores to identify customer purchasing behaviour.

### 3. Customer Segmentation
Grouped customers into meaningful categories:

- Champions
- Loyal Customers
- Potential Loyalists
- New Customers
- At-Risk Customers
- Hibernating / Lost
- Needs Attention

### 4. K-Means Clustering
Applied K-Means clustering using Scikit-learn to group customers based on their RFM values.

Used data visualization to understand the customer clusters.

### 5. Business Recommendations
Suggested targeted marketing campaigns for different customer segments, including loyalty rewards, personalized offers, customer retention and win-back campaigns.

## Project Deliverables
1. RFM score table for all customers.
2. Customer segments with cluster visualization.
3. One-page business recommendation explaining target customer groups and suitable marketing campaigns.

## Key Outcomes
- Identified 5,878 customers for RFM analysis.
- Calculated Recency, Frequency and Monetary values.
- Created meaningful customer segments.
- Applied K-Means clustering with four clusters.
- Developed targeted marketing recommendations based on customer behaviour.

## Conclusion
This project demonstrates how data analytics and machine learning techniques can help businesses understand customer behaviour, improve customer retention, identify valuable customers and make data-driven marketing decisions.

**Project:** E-Commerce Customer Segmentation Using RFM Analysis  
**Internship:** Veda Technology
