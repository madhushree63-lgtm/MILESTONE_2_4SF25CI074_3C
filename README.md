# Credit Card Fraud Detection – EDA and Feature Engineering

## 1. Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** and **Feature Engineering** on a Credit Card Fraud Detection dataset.

The main objective is to understand transaction patterns, identify important factors related to fraudulent transactions, clean the dataset, and create meaningful new features for further analysis.

## 2. Dataset Details

- **Dataset Name:** Credit Card Fraud Detection (`fraudTest.csv`)
- **Domain:** Finance – Fraud Detection
- **Target Variable:** `is_fraud`

### Target Variable
- `0` – Legitimate Transaction
- `1` – Fraudulent Transaction

The dataset contains transaction details such as transaction amount, date and time, merchant information, customer details, location, and transaction category.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## 4. Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify missing values and duplicate records.
- Check data types and inconsistent values.
- Perform data cleaning.
- Analyze transaction patterns using EDA.
- Visualize important relationships in the dataset.
- Create meaningful features for further analysis.
- Save the cleaned dataset for future use.

## 5. Data Cleaning

The following data-cleaning activities were performed:

- Checked for missing values.
- Identified and removed duplicate records.
- Checked data types of columns.
- Converted transaction date and time into datetime format.
- Checked invalid transaction amounts.
- Examined unique values in categorical columns.
- Checked outliers in transaction amounts.

## 6. Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset and discover useful patterns.

### Analysis Performed

- Dataset shape and information.
- Descriptive statistical analysis.
- Fraud and legitimate transaction distribution.
- Transaction amount distribution.
- Fraud transactions by category.
- Fraud transactions by gender.
- Fraud transactions by hour, day, and month.
- Average transaction amount by category.
- Correlation analysis.
- Outlier detection.

### Visualizations Used

- Bar charts
- Histograms
- Box plots
- Correlation heatmaps
- Count plots

## 7. Feature Engineering

New features were created to improve the analysis and identify useful transaction patterns.

### Features Created

1. **Hour** – Extracted the transaction hour.
2. **Day** – Extracted the transaction day.
3. **Month** – Extracted the transaction month.
4. **Year** – Extracted the transaction year.
5. **Weekday** – Identified the day of the week.
6. **Time Period** – Categorized transactions into Night, Morning, Afternoon, and Evening.
7. **Age** – Calculated the approximate age of the customer.
8. **Distance (km)** – Calculated the distance between customer and merchant locations.
9. **Amount Category** – Grouped transaction amounts into different categories.
10. **Is Weekend** – Identified whether a transaction occurred on a weekend.
11. **Log Amount** – Applied logarithmic transformation to transaction amounts.
12. **Age Group** – Grouped customers into different age categories.

## 8. Key Observations

The analysis helps identify:

- The distribution of fraudulent and legitimate transactions.
- Transaction categories with higher fraud activity.
- Differences in transaction amounts.
- Fraud patterns across different hours and time periods.
- Customer age-related transaction patterns.
- The relationship between transaction distance and fraud.
- Important numerical relationships through correlation analysis.

*Actual observations should be updated based on the results obtained from the notebook.*

## 9. Output

The cleaned dataset with the newly engineered features is saved as:

`fraudTest_cleaned.csv`

The Jupyter Notebook contains the complete process of data loading, cleaning, EDA, visualization, and feature engineering.

## 10. Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── fraudTest.csv
├── fraudTest_cleaned.csv
├── EDA_Feature_Engineering.ipynb
└── README.md
```

## 11. Conclusion

This project demonstrates how Exploratory Data Analysis and Feature Engineering can be used to understand credit card transaction data.

Data cleaning helped improve data quality, while visualizations helped identify transaction patterns. The creation of new features such as transaction time period, customer age, transaction distance, and amount category provided additional information for analysis.

The final cleaned dataset can be used for further analysis and future machine learning applications in fraud detection.

## 12. Future Scope

- Apply machine learning algorithms for fraud detection.
- Build a model to classify fraudulent transactions.
- Compare model performance using suitable evaluation metrics.
- Develop a simple fraud detection application.
