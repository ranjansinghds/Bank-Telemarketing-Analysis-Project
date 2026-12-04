# Bank Telemarketing Analysis Project

## 📌 Project Overview

This project focuses on analyzing bank telemarketing campaign data to understand customer behavior, identify patterns, and explore the factors that influence customers' decisions to subscribe to a term deposit.

The main objective is to perform data cleaning and Exploratory Data Analysis (EDA) to discover meaningful insights that can help banks understand their customers and improve future marketing campaigns.

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Perform data cleaning and handle missing or inconsistent values.
- Identify and analyze outliers in numerical features.
- Explore customer demographics and financial characteristics.
- Analyze the relationship between campaign-related variables and customer responses.
- Visualize important patterns and trends using statistical plots.
- Extract meaningful business insights from the analysis.

## 📂 Dataset

The project uses Portuguese Bank Telemarketing data.

The repository includes:

- `bank_raw.csv` – Original dataset.
- `bank_cleaned.csv` – Cleaned dataset after preprocessing.

The dataset contains information about customers, their financial characteristics, and their interactions with bank marketing campaigns.

Some important features include:

| Feature | Description |
|---|---|
| Age | Customer's age |
| Job | Type of employment |
| Marital | Marital status |
| Education | Education level |
| Default | Whether the customer has credit in default |
| Balance | Average yearly account balance |
| Housing | Housing loan status |
| Loan | Personal loan status |
| Contact | Communication method |
| Day | Last contact day of the month |
| Month | Last contact month |
| Duration | Last contact duration |
| Campaign | Number of contacts during the campaign |
| Pdays | Days since the customer was last contacted |
| Previous | Number of contacts before the current campaign |
| Poutcome | Outcome of the previous marketing campaign |
| Deposit | Whether the customer subscribed to a term deposit |

## 🛠️ Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## 🔍 Project Workflow

### 1. Data Collection
- Load the original bank telemarketing dataset.
- Understand the dataset structure and available features.

### 2. Data Inspection
- Examine the first and last few rows.
- Check dataset dimensions and column information.
- Review data types and statistical summaries.
- Identify missing values and duplicate records.

### 3. Data Cleaning
- Handle missing and inconsistent values.
- Remove duplicate records where necessary.
- Investigate and handle outliers.
- Prepare a cleaned dataset for further analysis.

### 4. Exploratory Data Analysis (EDA)

Perform univariate and multivariate analysis to understand the data.

**Univariate Analysis**
- Customer age distribution.
- Job and education distribution.
- Account balance distribution.
- Campaign contact distribution.
- Customer response distribution.

**Bivariate and Multivariate Analysis**
- Relationship between age and customer response.
- Impact of account balance on customer characteristics.
- Customer response across different job categories.
- Relationship between campaign duration and subscription.
- Analysis of previous campaign outcomes.
- Comparison of customer responses across different marketing channels.

### 5. Data Visualization

Here are some visualizations from the project:

![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/age_balance_distribution.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/age_balance_relationship.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/age_balance_subscription_rate.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/correlation_matrix.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/duration_vs_campaign.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/subscription_rate_by_job.png)
![alt text](https://github.com/ranjansinghds/Bank-Telemarketing-Analysis-Project/blob/main/Bank%20Telemarketing%20Analysis%20Png/subscription_vs_contact_rate_by_balance.png)

### 6. Business Insights

Summarize the important findings from the analysis and identify patterns that can help banks better understand customer behavior and improve their marketing strategies.

## 📊 Key Areas of Analysis

- Customer demographic analysis.
- Customer financial and account balance analysis.
- Marketing campaign performance.
- Customer contact frequency.
- Previous campaign outcomes.
- Factors associated with term deposit subscriptions.

## 📁 Repository Structure

```text
Bank-Telemarketing-Analysis-Project/
│
├── Bank Telemarketing Analysis Png/
│
├── Portuguese_Bank_Telemarketing_Analysis.ipynb
│
├── bank_raw.csv
│
├── bank_cleaned.csv
│
└── README.md
```

## 💡 Key Learnings

Through this project, I practiced:

- Data cleaning and preprocessing using Pandas.
- Identifying and handling outliers using statistical methods.
- Performing exploratory data analysis.
- Understanding relationships between numerical and categorical variables.
- Creating meaningful visualizations using Matplotlib and Seaborn.
- Translating analytical findings into business insights.


⭐ If you find this project useful, feel free to explore the repository and share your feedback.