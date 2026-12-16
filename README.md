# 📱 Mobile Price Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting mobile phone prices using **Linear Regression**, a supervised Machine Learning algorithm.

Mobile phone prices depend on several hardware specifications, such as RAM, camera quality, battery capacity, screen resolution (PPI), and other technical features.

The objective of this project is to analyze the mobile price dataset, identify the important features influencing mobile prices, build a Linear Regression model, and evaluate its prediction performance.

## 🎯 Problem Statement

To develop a Machine Learning model using Linear Regression to predict mobile phone prices based on their hardware specifications.

## 📂 Dataset Information

- **Dataset Name:** Mobile Price Dataset
- **Source:** GitHub
- **Format:** CSV
- **Target Variable:** Price

**Dataset Link:**

https://raw.githubusercontent.com/ArchanaInsights/Datasets/main/mobile_price.csv

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab / Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine Learning model development

## 🔍 Project Workflow

### 1. Data Ingestion
- Import the dataset directly from the GitHub URL.
- Load the CSV file using Pandas.

### 2. Exploratory Data Analysis (EDA)
- Inspect dataset shape, columns, and data types.
- Check missing values and duplicate records.
- Generate statistical summaries.
- Analyze numerical features.

### 3. Data Preprocessing
- Handle missing values.
- Remove duplicate records.
- Prepare the dataset for Machine Learning.

### 4. Correlation Analysis
- Calculate correlations between numerical features.
- Create a correlation heatmap focusing on mobile Price.
- Identify the top four features correlated with Price.
- Visualize feature relationships using scatter plots.

### 5. Feature Selection
- Select the top four correlated hardware features as independent variables (X).
- Select Price as the dependent variable (y).

### 6. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 7. Model Building and Training
- Create a Linear Regression model using Scikit-learn.
- Train the model using the training dataset.
- Generate predictions using the testing dataset.

### 8. Model Evaluation
Evaluate model performance using:

- **Slope (Coefficients):** Understand the influence of each selected feature on mobile price.
- **Intercept:** Understand the baseline prediction of the regression equation.
- **R² Score:** Measure how well the model explains the variation in mobile prices.
- **Mean Absolute Error (MAE):** Measure the average absolute prediction error.
- **Mean Squared Error (MSE):** Measure the average squared prediction error.

### 9. Visualization
The project includes:
- Correlation Heatmap
- Scatter Plots for Top 4 Correlated Features
- Actual vs Predicted Price Plot
- Residual Plot

## 📊 Model Performance Metrics

The Linear Regression model is evaluated using the following metrics:

| Evaluation Metric | Description |
|---|---|
| R² Score | Measures the explanatory power of the model |
| MAE | Measures the average absolute prediction error |
| MSE | Measures the average squared prediction error |

The actual metric values are generated after executing the notebook.

## 💡 Key Insights

- Correlation analysis helps identify the hardware specifications most strongly associated with mobile prices.
- Scatter plots help visualize positive and negative relationships between features and prices.
- Linear Regression helps understand how selected hardware specifications contribute to price predictions.
- Actual vs Predicted plots help evaluate prediction accuracy.
- Residual analysis helps identify prediction errors and possible model limitations.

## 🚀 Future Improvements

- Include additional relevant hardware specifications.
- Perform outlier detection and treatment.
- Compare Linear Regression with other Machine Learning algorithms.
- Apply cross-validation for reliable model evaluation.
- Perform hyperparameter tuning where applicable.
- Improve prediction accuracy through feature engineering.

## 📁 Project Structure

```text
Mobile_Price_Prediction/
│
├── Mobile_Price_Prediction.ipynb
│
└── README.md
```

## ▶️ How to Run the Project

1. Clone or download this GitHub repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload `Mobile_Price_Prediction.ipynb`.
4. Install the required libraries if they are not already available.
5. Run all cells sequentially.
6. Observe the visualizations, predictions, and model evaluation metrics.

## 📝 Conclusion

This project demonstrates the application of Linear Regression for mobile phone price prediction using Python and Scikit-learn.

Through Exploratory Data Analysis, correlation analysis, feature selection, model training, and evaluation, the project provides an understanding of how mobile hardware specifications influence mobile prices.

It also provides practical experience in implementing the complete Machine Learning workflow, from data ingestion to model evaluation.

---

**Project Domain:** Machine Learning

**Algorithm:** Linear Regression

**Programming Language:** Python

**Author:** Rezia Banu
