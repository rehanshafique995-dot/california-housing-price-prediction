# California Housing Price Prediction using Multiple Linear Regression

## Overview

This project predicts California housing prices using Multiple Linear Regression and compares its performance with Ridge Regression and Lasso Regression.

The objective is to understand how different housing-related factors influence property values and to apply a complete Machine Learning workflow, including data exploration, preprocessing, model training, evaluation, comparison, and model persistence.

---

## Problem Statement

Housing prices are influenced by multiple factors such as income level, house age, population density, location, and occupancy characteristics.

The goal of this project is to build a regression model capable of estimating median house values using these features and to evaluate how effectively different linear models can capture these relationships.

---

## Dataset

The project uses the California Housing Dataset available through Scikit-Learn.

### Features

* MedInc — Median Income
* HouseAge — Median House Age
* AveRooms — Average Number of Rooms
* AveBedrms — Average Number of Bedrooms
* Population — Block Population
* AveOccup — Average House Occupancy
* Latitude — Geographic Latitude
* Longitude — Geographic Longitude

### Target

* MedHouseVal — Median House Value

---

## Project Workflow

### 1. Data Understanding

* Dataset inspection
* Feature analysis
* Target variable analysis
* Statistical summary

### 2. Exploratory Data Analysis (EDA)

* Distribution analysis
* Correlation analysis
* Correlation heatmap
* Feature-target relationship analysis

### 3. Data Preparation

* Feature selection
* Target selection
* Train-test split
* Feature scaling using StandardScaler

### 4. Model Development

* Multiple Linear Regression
* Ridge Regression
* Lasso Regression

### 5. Model Evaluation

Models were evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

### 6. Model Persistence

* Saving trained models using Joblib
* Loading saved models for future predictions

---

## Exploratory Data Analysis

The project investigates relationships between housing features and house values through:

* Feature distributions
* Correlation matrix
* Correlation heatmap
* Scatter plot analysis

Key observations include:

* Median Income shows the strongest positive relationship with house values.
* Geographic location significantly influences housing prices.
* Multiple variables contribute jointly to property valuation.

---

## Models Implemented

### Multiple Linear Regression

Baseline regression model used to estimate housing prices from multiple input variables.

### Ridge Regression

Regularized linear model designed to reduce overfitting and improve generalization.

### Lasso Regression

Regularized regression model capable of reducing the impact of less important features.

---

## Results

The performance of the following models was compared:

* Linear Regression
* Ridge Regression
* Lasso Regression

Evaluation metrics:

* MAE
* RMSE
* R² Score

A detailed comparison table is included in the notebook.

---

## Visualizations

### Correlation Heatmap

![Correlation Heatmap](screenshots/correlation_heatmap.png)

---

### Median Income vs House Value

![Income vs House Price](screenshots/income_vs_house_price.png)

---

### Actual vs Predicted Values

![Actual vs Predicted](screenshots/actual_vs_predicted.png)

---

### Residual Analysis

![Residual Plot](screenshots/residual_plot.png)

---

### Model Comparison

![Model Comparison](screenshots/model_comparison.png)

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib
* Jupyter Notebook

---

## Repository Structure

```text
california-housing-price-prediction/
│
├── notebooks/
│   └── california_housing_price_prediction.ipynb
│
├── models/
│   └── california_housing_model.pkl
│
├── screenshots/
│   ├── correlation_heatmap.png
│   ├── income_vs_house_price.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   └── model_comparison.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Key Learnings

Through this project, I gained practical experience in:

* Multiple Linear Regression
* Feature Scaling
* Correlation Analysis
* Exploratory Data Analysis
* Regression Evaluation Metrics
* Regularization Techniques
* Ridge Regression
* Lasso Regression
* Model Comparison
* Model Serialization using Joblib

---

## Future Improvements

Potential extensions include:

* Hyperparameter tuning
* Cross-validation
* Advanced ensemble models
* Random Forest Regression
* Gradient Boosting Regression
* XGBoost Regression
* Feature engineering
* Deployment using Streamlit

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/rehanshafique995-dot/california-housing-price-prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebook/california_housing_price_prediction.ipynb
```

and execute the notebook cells sequentially.

---

## Author

Muhammad Rehan 

BS Computer Science Student

Interests:

* Machine Learning
* Deep Learning
* Agentic AI
* Retrieval-Augmented Generation (RAG)
* AI Engineering
