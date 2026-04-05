# Wine Quality ML Assignment

## Assignment

In this assignment, I worked with the Wine Quality dataset to perform data preprocessing and feature engineering. The goal was to clean the dataset, prepare it for machine learning, and better understand the relationships between variables.

## Dataset

The dataset contains chemical properties of wine such as acidity, alcohol, pH, etc., along with a quality score.

## Preprocessing

I performed the following steps:

* Checked for missing values (no missing data found)
* Checked and removed duplicates (no duplicates found)
* Detected and removed outliers using the IQR method
* Checked for categorical variables (none found, so no encoding was needed)
* Applied feature scaling using StandardScaler
* Split the dataset into training and testing sets

## Feature Engineering

* Created a new feature: alcohol_acidity_ratio
* Applied binning on the quality column (low, medium, high)
* Used a correlation heatmap to understand relationships between features
* Identified important features based on correlation with quality

## Tools

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn
