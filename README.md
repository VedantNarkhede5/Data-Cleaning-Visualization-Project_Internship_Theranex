DATA CLEANING AND VISUALIZATION OF GLOBAL MENTAL HEALTH DISORDERS DATASET USING PYTHON AND POWER BI
Abstract

Mental health disorders have become a major public health concern worldwide, affecting millions of people across different countries and age groups. Reliable and clean healthcare data is essential for identifying trends, comparing disease prevalence, and supporting data-driven decision-making. However, real-world datasets often contain missing values, duplicate records, inconsistent formats, and outliers, which reduce the quality and reliability of analysis.

The objective of this project is to clean and preprocess a global mental health disorders dataset containing information on schizophrenia, depressive disorders, anxiety disorders, bipolar disorders, and eating disorders from 1990 to 2019. Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn were used to clean the dataset by handling missing values, removing duplicate records, detecting and treating outliers, and performing exploratory data analysis (EDA).

After preprocessing, the cleaned dataset was imported into Power BI to develop an interactive dashboard. The dashboard provides visual insights into disorder prevalence across countries and years using KPI cards, line charts, bar charts, maps, scatter plots, and slicers. The project demonstrates the importance of data cleaning as the foundation of accurate analytics and meaningful visualization.

Chapter 1: Introduction
1.1 Introduction

Data has become one of the most valuable resources in healthcare. Governments, hospitals, and researchers use health-related datasets to understand disease prevalence, identify trends, and develop policies that improve public health. However, the quality of these decisions depends directly on the quality of the available data.

Raw datasets usually contain missing values, duplicate records, incorrect data types, inconsistent formatting, and outliers. If these issues are not addressed before analysis, they can produce inaccurate results and misleading visualizations.

This project focuses on cleaning a global mental health disorders dataset and preparing it for analysis. After cleaning, an interactive Power BI dashboard is developed to visualize mental health trends across countries over time.

1.2 Problem Statement

Healthcare datasets collected from multiple sources often contain inconsistent and incomplete information. Missing values, duplicate records, and outliers reduce the reliability of statistical analysis and visualization. Therefore, a systematic data cleaning process is required before performing exploratory data analysis and dashboard development.

1.3 Objectives

The main objectives of this project are:

Import and explore the raw dataset.
Identify missing values and handle them appropriately.
Detect and remove duplicate records.
Identify outliers using the Interquartile Range (IQR) method.
Generate descriptive statistics and visualizations.
Create an interactive Power BI dashboard.
Provide meaningful insights into global mental health disorders.
1.4 Scope

The scope of this project includes:

Data cleaning using Python.
Exploratory Data Analysis (EDA).
Visualization using Matplotlib and Seaborn.
Dashboard development using Power BI.
Country-wise and year-wise analysis of mental health disorders.

The project does not include predictive modeling or machine learning.

1.5 Tools and Technologies
Tool	Purpose
Python	Data cleaning and analysis
Pandas	Data manipulation
NumPy	Numerical operations
Matplotlib	Data visualization
Seaborn	Statistical visualization
Power BI	Dashboard creation
Chapter 2: Dataset Description
2.1 Dataset Overview

The dataset contains information on the prevalence of five major mental health disorders across different countries from 1990 to 2019.

Each row represents one country (or region) for a specific year.

2.2 Dataset Attributes
Column	Description
Entity	Country or region name
Code	Three-letter country code
Year	Year of observation
Schizophrenia disorders	Percentage of people with schizophrenia
Depressive disorders	Percentage of people with depression
Anxiety disorders	Percentage of people with anxiety
Bipolar disorders	Percentage of people with bipolar disorder
Eating disorders	Percentage of people with eating disorders
2.3 Data Characteristics
Time Period: 1990–2019
Data Type: Structured CSV
Domain: Healthcare
Category: Mental Health
Chapter 3: Data Cleaning Methodology
3.1 Data Import

The dataset was imported into Python using the Pandas library.

df = pd.read_csv("Mental_Health.csv")
3.2 Dataset Exploration

The dataset was explored using:

head()
info()
describe()
shape
dtypes

These functions helped understand the structure and quality of the dataset.

3.3 Handling Missing Values

Missing values were identified using:

df.isnull().sum()

Numerical columns were filled using the median value because it is less affected by extreme values.

Categorical columns were filled using the mode.

3.4 Duplicate Removal

Duplicate records were identified using:

df.duplicated().sum()

Duplicate rows were removed to avoid repeated observations.

3.5 Outlier Detection

Outliers are extreme observations that differ significantly from the rest of the dataset.

Outliers were detected using the Interquartile Range (IQR) method.

Formula
IQR = Q3 − Q1

Lower Limit = Q1 − 1.5 × IQR

Upper Limit = Q3 + 1.5 × IQR

Values outside these limits were treated as outliers.

Boxplots were created before and after cleaning to compare the distribution.

3.6 Data Visualization

The following visualizations were created:

Histograms
Boxplots
Correlation Heatmap
Pair Plot

These visualizations helped identify patterns and detect anomalies.

Chapter 4: Exploratory Data Analysis

The cleaned dataset was analyzed to understand disorder prevalence.

The analysis focused on:

Average disorder percentage
Country-wise comparison
Year-wise trend
Distribution of disorder percentages
Correlation among disorders
Chapter 5: Power BI Dashboard

The cleaned dataset was imported into Power BI.

The dashboard includes:

KPI Cards
Total Countries
Total Years
Average Depression
Average Anxiety
Average Bipolar
Average Schizophrenia
Average Eating Disorder
Visualizations
Line Chart
Clustered Bar Chart
Map
Scatter Plot
Matrix Heatmap
Filters
Country
Year
Country Code
Chapter 6: Results and Discussion

The data cleaning process improved the quality of the dataset by removing inconsistencies and preparing it for analysis. Missing values were handled, duplicate records were eliminated, and outliers were identified using statistical methods. Exploratory analysis revealed variations in mental health disorder prevalence across countries and over time. The Power BI dashboard enabled interactive exploration of these trends and made the findings easier to interpret.

Chapter 7: Conclusion

This project successfully demonstrated a complete data cleaning workflow using Python and data visualization using Power BI. The preprocessing steps improved the reliability of the dataset, making it suitable for analysis. The dashboard provided clear insights into global mental health disorders and highlighted the importance of clean data in healthcare analytics.

Chapter 8: Future Scope

Future enhancements can include:

Predicting disorder prevalence using machine learning.
Integrating real-time healthcare datasets.
Building interactive web dashboards using Streamlit.
Performing regional clustering and advanced statistical analysis.
Developing forecasting models for future mental health trends.
References
Wes McKinney, Python for Data Analysis, O'Reilly Media.
Jake VanderPlas, Python Data Science Handbook.
Pandas Official Documentation.
NumPy Official Documentation.
Matplotlib Official Documentation.
Seaborn Official Documentation.
Microsoft Power BI Documentation.
Our World in Data – Mental Health Dataset.
