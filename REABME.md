E-Commerce Customer Analysis

Project Overview

This project analyzes e-commerce customer transactions using Machine Learning techniques.

The goal is to understand customer behavior, predict future spending, identify repeat buyers, and segment customers into groups.

Dataset

The dataset used is the UCI Online Retail dataset.

It contains online retail transactions, including:

- Invoice number
- Product description
- Quantity
- Unit price
- Invoice date
- Customer ID
- Country

Dataset source:
https://archive.ics.uci.edu/dataset/352/online+retail

Project Tasks

1. Data Preprocessing and EDA

- Loaded and explored the dataset.
- Handled missing Customer IDs.
- Removed cancelled invoices.
- Removed invalid quantities and prices.
- Created TotalPrice.
- Visualized sales by country, products, and month.

2. Regression

Linear Regression was used to predict future customer spending.

Evaluation metrics:

- MSE
- RMSE
- R2 Score

3. Classification

Logistic Regression was used to predict whether a customer would purchase again in the future.

Evaluation metrics:

- Accuracy
- Confusion Matrix
- Precision
- Recall

4. Clustering

K-Means was used to segment customers based on:

- Recency
- Frequency
- Monetary

The Elbow Method was used to help select the number of clusters.

Evaluation:

- Silhouette Score

Project Structure

- data: Dataset
- notebooks: Jupyter Notebook
- results: Model results and customer analysis

Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

Conclusion

This project applies regression, classification, and clustering to understand customer purchasing behavior and support customer analysis.