# Exploratory Data Analysis: House Price Prediction

### Spring 2026 Internship Project | IDEAS-ISI Foundation

This repository contains the coursework and project file for the **IDEAS (Institute of Data Engineering, Analytics and Science) Foundation** Spring Internship Program. The primary focus of this project is to perform Exploratory Data Analysis (EDA) and build a Linear Regression model to predict house prices based on various property features.

## 📄 Project Overview

The goal of this analysis is to understand the factors influencing housing prices and to develop a predictive model. The project follows a structured data science workflow, from data ingestion to model evaluation.

**Key Objectives:**
* Clean and preprocess raw housing data.
* Analyze relationships between features (e.g., number of bedrooms, waterfront views) and price.
* Select statistically significant features using correlation analysis.
* Train and test a Linear Regression model.

## 📊 Dataset

The analysis uses the `House_Price_India.csv` dataset.
* **Target Variable:** `Price`
* **Key Features:** Number of bedrooms, Number of bathrooms, Living area, Lot area, Waterfront presence, Condition of the house, etc.
* **Data Cleaning:** Irrelevant columns such as `Date`, `Postal Code`, and `Longitude`/`Latitude` were removed to focus on structural attributes.

## ⚙️ Methodology

The project is implemented in a Jupyter Notebook (`05-Exploratory_data_analysis_with_sales_data_Spring_2026.ipynb`) using Python.

### 1. Data Preprocessing
* Handled missing values and checked for duplicate records.
* Performed data type validation.
* Dropped non-essential columns to reduce noise.

### 2. Exploratory Data Analysis (EDA)
* **Descriptive Statistics:** Generated summary statistics (mean, median, std dev) for all numerical columns.
* **Group Analysis:** Investigated the impact of specific features (e.g., Waterfront view) on the average price.
* **Feature Selection:** Calculated the **Correlation Matrix** to identify independent variables with a correlation coefficient `> 0.5` with the target variable.

### 3. Machine Learning Model
* **Model:** Linear Regression (Scikit-Learn).
* **Training/Test Split:** 70% Training / 30% Testing.
* **Evaluation Metric:** R-squared ($R^2$) Score.

## 📈 Results

* The model successfully identified key drivers of house prices, with features like Living Area and Grade showing strong correlations.
* **Model Performance:** The Linear Regression model achieved an $R^2$ score of approximately **0.56** on the test set, indicating that the model explains roughly 56% of the variance in house prices.

## 🛠️ Dependencies

To run this notebook locally, ensure you have the following Python libraries installed:

`pip install pandas numpy scikit-learn`

## 🚀 How to Run
Clone the repository:

`git clone https://github.com/arijitdas123student/IDEAS-ISI-Spring-Internship-2026.git`
* Navigate to the project directory.

* Ensure the dataset House Price India.csv is located in a data/ folder relative to the notebook.

* Open the .ipynb file in Jupyter Notebook or Google Colab and execute the cells sequentially.
