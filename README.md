# Customer Behavior Analysis

Task 1 of the InternSpark Data Analyst Internship (Alfido Tech).

## Objective
Understand how e-commerce customers behave, group them into segments, spot retention risks and recommend actions.

## Dataset
Kaggle: E-commerce Customer Behavior (350 customers, 11 columns).

## What I did
- Cleaned the data (no duplicates; 2 blank satisfaction values labelled "Unknown")
- Built RFM-style segments and churn-risk groups
- Explored spend by membership, city and discount
- Cross-checked results in SQL (MySQL) and Excel

## Key findings
- Gold members are 33% of customers but 52% of total spend
- Satisfaction is low among Silver and Bronze members
- Discounted customers spend less on average (about 787 vs 903)
- 55 customers have been inactive for over 40 days (36 Silver, 19 Bronze)

## Files
- `Task1_Customer_Behavior_Analysis.ipynb`: the full analysis notebook
- `Task1_Customer_Behavior_Report.pdf`: the 2-page report
- `E-commerce Customer Behavior - Sheet1.csv`: the dataset

## Tools
Python (Pandas, Matplotlib, Seaborn, scikit-learn), Google Colab, SQL, Excel
