# Housing-EDA
Exploratory data analysis and feature engineering project focused on the California Housing dataset.

California Housing Data Analysis and Feature Engineering
Project Description
This project performs an exploratory data analysis (EDA) and feature engineering on the California Housing dataset. The goal is to understand the dataset, identify patterns and relationships between variables, handle missing values, and create new features that could be useful for predicting housing values.

Dataset
The dataset used in this project is the California Housing dataset, which contains information about housing in various districts in California. The data includes features such as longitude, latitude, median house age, total rooms, total bedrooms, population, households, median income, and median house value, as well as the ocean proximity of the district.

Project Structure
The project is organized as  Google Colab notebook containing the following sections:

Data Loading and Initial Inspection: Loading the data and getting a first look at its structure, content, and basic statistics.
Data Cleaning and Preprocessing: Handling missing values and preparing the data for analysis.
Exploratory Data Analysis (EDA): Visualizing the data to understand distributions, identify outliers, and explore relationships between variables. This includes:
Univariate analysis of individual features.
Bivariate analysis to examine relationships between pairs of features.
Analysis of the target variable (median_house_value).
Feature Engineering: Creating new features from existing ones to potentially improve the performance of a machine learning model.
Automated EDA Reports: Using libraries like ydata_profiling, sweetviz, autoviz, and dtale to generate comprehensive EDA reports.
Encoding Categorical Variables: Converting categorical features into a numerical format suitable for machine learning algorithms.
Libraries Used
pandas: For data manipulation and analysis.
numpy: For numerical operations.
matplotlib.pyplot: For creating static, interactive, and animated visualizations.
seaborn: For creating informative statistical graphics.
collections.Counter: For counting hashable objects.
sklearn.preprocessing.PowerTransformer: For transforming features to a Gaussian distribution.
sklearn.preprocessing.OneHotEncoder: For encoding categorical features.
ydata_profiling (or pandas_profiling): For generating comprehensive EDA reports.
sweetviz: For generating detailed EDA reports with visualizations.
autoviz: For automating data visualization.
dtale: For interactive data analysis and visualization.
How to Run the Notebook
Clone or download the notebook to your local machine or open it in Google Colab.
Make sure you have the required libraries installed. If not, you can install them using pip:
