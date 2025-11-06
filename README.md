# Housing Price Prediction Using Linear Regression

## Project Overview
This project implements a machine learning model to predict housing prices based on various features of the properties. It demonstrates an end-to-end workflow including data loading, preprocessing, exploratory data analysis (EDA), feature scaling, model training, and evaluation using linear regression.

## Dataset
The dataset contains housing attributes such as area, number of bedrooms, bathrooms, and other features influencing housing prices. Both numerical and categorical variables are handled appropriately for modeling.

## Key Steps
- **Data Loading**: Dataset is imported and inspected to understand structure and data types.
- **Data Cleaning**: Missing values are checked, and categorical variables are encoded into numerical form for compatibility.
- **Exploratory Data Analysis (EDA)**: Visualizations like correlation heatmaps and histograms are generated to understand feature distributions and relationships.
- **Feature Scaling**: Numerical features are standardized to aid model training.
- **Train-Test Split**: Dataset is divided into training and testing sets for unbiased evaluation.
- **Model Training**: A linear regression model is trained on the training data.
- **Evaluation**: Model performance is assessed on test data using the R-squared metric.

## Usage
1. Clone or download the repository.
2. Open the Jupyter Notebook `housing_price_prediction.ipynb`.
3. Run all cells sequentially to reproduce the analysis and predictions.

## Results
The linear regression model provides a reasonable accuracy in predicting housing prices, with scope for further improvement using advanced algorithms and feature engineering.

## Technologies Used
- Python (pandas, scikit-learn, seaborn, matplotlib)
- Jupyter Notebook

## Author
Abdul Haq M
