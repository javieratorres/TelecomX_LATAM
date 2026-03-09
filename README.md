# Customer Churn Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-lightblue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Graphs-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Description

Customer churn represents one of the most critical challenges for subscription-based companies. Understanding why customers leave allows businesses to improve retention strategies and increase long-term revenue.

This project analyzes customer data from a telecommunications company to identify behavioral patterns associated with churn. Through data cleaning, exploratory data analysis (EDA), and data visualization, this project aims to generate insights that help understand the factors influencing customer abandonment.

---

#  Objectives

* Understand the main factors influencing customer churn
* Analyze relationships between customer characteristics and churn
* Identify patterns using visualizations and correlation analysis
* Provide insights to support customer retention strategies

---

#  Dataset

The dataset includes customer information such as:

* Customer tenure (`meses_cliente`)
* Monthly charges (`cargo_mensual`)
* Total charges (`cargo_total`)
* Daily charges (`cuentas_diarias`)
* Additional services subscribed
* Customer churn status (`abandono`)

Target variable:

**Churn / Abandono**
Indicates whether the customer left the service.

---

#  Data Cleaning and Preparation

The dataset required preprocessing before analysis:

Steps performed:

* Importing the dataset using **Pandas**
* Handling missing values
* Converting variable types
* Creating derived variables
* Preparing data for visualization and correlation analysis

Example of feature engineering:

`cuentas_diarias = cargo_mensual / 30`

---

#  Exploratory Data Analysis (EDA)

Several visualization techniques were used to analyze customer behavior.

## Correlation Analysis

A **correlation heatmap** was generated to understand relationships between numerical variables.

Key variables analyzed:

* Tenure
* Monthly charges
* Total charges
* Daily charges

This analysis helped identify variables that may influence churn.

---

## Scatter Plot Analysis

Scatter plots were used to explore relationships between:

* Daily charges
* Total charges
* Churn status

These plots help visualize clusters and possible patterns between churned and retained customers.

---

## Boxplot Analysis

Boxplots were used to compare distributions between customers who stayed and those who left.

Variables analyzed include:

* Number of services
* Customer spending behavior

---

## Pairplot Analysis

Pairplots allow visualization of relationships between multiple numerical variables simultaneously.

This helped observe:

* relationships between spending variables
* distribution of churn across different customer segments

---

#  Key Insights

Important observations from the analysis:

* Customers with **shorter tenure are more likely to churn**
* Customers who spend **more monthly may show higher churn risk**
* Customers using **additional services such as technical support tend to stay longer**
* There is a strong relationship between **customer tenure and total spending**

These findings suggest that **customer retention efforts should focus especially on new customers**.

---

#  Business Recommendations

Based on the analysis, the following strategies may help reduce churn:

* Improve **early-stage customer experience**
* Provide **customer loyalty programs**
* Promote **service bundles**
* Offer **technical support services**
* Identify customers with **high monthly charges at risk of leaving**

---

#  Technologies Used

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Jupyter Notebook

---

#  Project Structure

```
customer-churn-analysis
│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── churn_analysis.ipynb
│
├── images
│   └── visualizations
│
└── README.md
```

---

#  Future Work

Potential improvements for this project include:

* Building **machine learning models to predict churn**
* Applying **feature engineering**
* Testing models such as:

  * Logistic Regression
  * Random Forest
  * XGBoost
* Deploying a **churn prediction model**

---

#  Author: JAVIERA ALEJANDRA TORRES VERGARA

Data analysis project focused on identifying customer churn patterns and generating insights for business decision-making.
