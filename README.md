# \# 🏠 House Price Prediction \& Exploratory Data Analysis

# 

# \### Spring 2026 Internship Project | IDEAS Foundation

# 

# Welcome to my project repo! This notebook focuses on the end-to-end process of understanding a housing dataset—from the messy first look to training a machine learning model that can actually predict prices.

# 

# I built this as part of the \*\*IDEAS - Institute of Data Engineering, Analytics and Science Foundation\*\* Spring Internship Program.

# 

# ---

# 

# \## 🧐 What's this all about?

# 

# The goal of this project was to take raw housing data (`House Price India.csv`) and answer the age-old question: \*\*"What actually drives the price of a home?"\*\*

# 

# Is it the number of bedrooms? The view? The specific grade of the construction? I used Python to clean the data, visualize the relationships, and eventually build a Linear Regression model to test my hypothesis.

# 

# \## 🛠️ Tech Stack

# 

# \* \*\*Python\*\* (The core language)

# \* \*\*Pandas\*\* (For slicing and dicing the data)

# \* \*\*NumPy\*\* (For the heavy math lifting)

# \* \*\*Scikit-Learn\*\* (For building the machine learning model)

# 

# \## 📂 The Workflow

# 

# Here is a breakdown of how I tackled the problem in the notebook:

# 

# \### 1. Data Cleaning \& Inspection

# Real-world data is rarely clean. I started by loading the dataset and checking for:

# \* \*\*Missing values\*\* (Nulls) and duplicate rows.

# \* \*\*Useless columns:\*\* I dropped metadata like `Date`, `Postal Code`, and `Longitude`/`Latitude` since I wanted to focus on the physical attributes of the house first.

# 

# \### 2. Exploratory Data Analysis (EDA)

# Before modeling, I needed to understand the data. I asked questions like:

# \* \*Does having a waterfront view significantly change the price?\* (Spoiler: Yes, it does.)

# \* \*How does the number of bedrooms correlate with value?\*

# \* I also calculated the \*\*correlation matrix\*\* to find which features had the strongest relationship with Price. I only kept features with a correlation score `> 0.5` to avoid feeding noise to the model.

# 

# \### 3. Machine Learning

# I used a \*\*Linear Regression\*\* model for this task.

# \* \*\*Features (X):\*\* I used the highly correlated features identified during EDA.

# \* \*\*Target (y):\*\* The House Price.

# \* \*\*Split:\*\* 70% of the data was used to teach the model, and 30% was used to test it.

# 

# \## 📊 Results

# 

# After training the model, I evaluated it using the \*\*R-squared score\*\*.

# \* \*\*Current Score:\*\* `~0.56`

# \* \*\*Takeaway:\*\* The model explains about 56% of the variance in house prices. While it's a solid start for a simple linear model, it suggests that house prices are complex and might benefit from more advanced models (like Random Forest) or more feature engineering in the future.

# 

# \## 🚀 How to Run This

# 

# If you want to play around with the code yourself:

# 

# 1\.  \*\*Clone the repo:\*\*

#     ```bash

#     git clone \[https://github.com/arijitdas123student/IDEAS-ISI-Spring-Internship-2026.git](https://github.com/arijitdas123student/IDEAS-ISI-Spring-Internship-2026.git)

#     ```

# 2\.  \*\*Install the requirements:\*\*

#     ```bash

#     pip install pandas numpy scikit-learn

#     ```

# 3\.  \*\*Run the Notebook:\*\*

#     Open `05-Exploratory\\\_data\\\_analysis.ipynb` in Jupyter Notebook or Google Colab.

#     \*(Note: Ensure the dataset is in a folder named `data/` or update the path in the first cell!)\*

# 

# ---

# 

# \*Thanks for checking out my work! Feel free to open an issue if you spot a bug or have a suggestion on how to improve the model accuracy.\* 🚀

