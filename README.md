![Python](https://img.shields.io/badge/Python-3.11-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)


# 🍔 Food Delivery Time Prediction using Machine Learning

Predicting food delivery times using Machine Learning and comparing multiple regression algorithms to identify the most accurate model.

## 📌 Project Overview

This project analyzes a food delivery dataset and builds predictive models to estimate delivery time based on:

- Distance to customer
- Preparation time
- Courier experience
- Weather conditions
- Traffic level
- Time of day
- Vehicle type

The project includes:

✅ Data cleaning and preprocessing  
✅ Exploratory Data Analysis (EDA)  
✅ Feature engineering  
✅ Model training and evaluation  
✅ Hyperparameter tuning  
✅ Error analysis and outlier investigation  
✅ Model explainability and feature importance visualization

---

## 📊 Dataset

**File:** `Food_Delivery_Times.csv`

### Features

| Feature | Description |
|----------|-------------|
| Distance_km | Delivery distance |
| Preparation_Time_min | Food preparation time |
| Courier_Experience_yrs | Courier experience |
| Weather | Weather conditions |
| Traffic_Level | Traffic congestion level |
| Time_of_Day | Time period |
| Vehicle_Type | Delivery vehicle |
| Delivery_Time_min | Target variable |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📈 Exploratory Data Analysis

The project performs extensive EDA including:

### Distribution Analysis
- Delivery time distribution
- Distance distribution

### Relationship Analysis
- Distance vs Delivery Time
- Traffic Level vs Delivery Time

### Correlation Analysis
- Correlation Heatmap

### Error Analysis
- Residual plots
- Prediction error distributions
- Worst prediction investigation

---

## ⚙️ Data Preprocessing

### Missing Value Handling

- Median imputation for numerical features
- Mode imputation for categorical features

### Encoding

Categorical features are transformed using:

```python
OneHotEncoder(handle_unknown="ignore")
```

### Scaling

Numerical features are standardized using:

```python
StandardScaler()
```

### Train-Test Split

```python
test_size = 0.30
random_state = 42
```

---

## 🤖 Machine Learning Models

The following regression models were trained and evaluated:

### 1. Linear Regression

```python
LinearRegression()
```

### 2. Decision Tree Regressor

```python
DecisionTreeRegressor()
```

### 3. Random Forest Regressor

```python
RandomForestRegressor()
```

### 4. Gradient Boosting Regressor

```python
GradientBoostingRegressor()
```

---

## 📏 Evaluation Metrics

Models were compared using:

### RMSE

Root Mean Squared Error

### MAE

Mean Absolute Error

### R² Score

Coefficient of Determination

```python
RMSE
MAE
R²
```

---

## 🔍 Hyperparameter Tuning

Gradient Boosting was optimized using:

```python
RandomizedSearchCV
```

Parameters tuned:

- n_estimators
- learning_rate
- max_depth
- min_samples_split
- min_samples_leaf
- subsample

Cross Validation:

```python
cv = 5
```

---

## 📊 Model Comparison

The project compares:

| Model |
|---------|
| Linear Regression |
| Decision Tree |
| Random Forest |
| Gradient Boosting |
| Gradient Boosting (Tuned) |

Performance is evaluated using RMSE, MAE and R² metrics.

---

## 🧠 Model Explainability

The project includes advanced explainability analysis:

### Linear Regression

- Coefficient analysis
- Positive and negative feature impact

### Gradient Boosting

- Feature importance ranking

### Outlier Investigation

- Top 10 worst predictions
- Detailed contribution analysis
- Root cause analysis of prediction failures

---

## 📉 Error Analysis

Detailed residual analysis includes:

- Residual distribution
- Actual vs Predicted comparison
- Absolute error analysis
- Traffic-level impact on prediction error

Special attention is given to:

- Extreme prediction failures
- Long-distance deliveries
- Non-linear effects not captured by linear models

---

## 📷 Visualizations

Generated visualizations include:

- Histograms
- Scatter plots
- Correlation heatmaps
- Feature importance charts
- Residual plots
- Model comparison charts
- Prediction vs Actual graphs
- Waterfall-style contribution analysis

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/food-delivery-time-prediction.git
cd food-delivery-time-prediction
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run

```bash
python main.py
```

---

## 📂 Project Structure

```text
.
├── Food_Delivery_Times.csv
├── main.py
├── README.md
└── results/
    ├── plots
    └── model_comparison
```

---

## 🎯 Key Findings

- Distance is the most influential factor affecting delivery time.
- Traffic conditions significantly increase delivery duration.
- Courier experience slightly reduces delivery time.
- Ensemble models outperform simple decision trees.
- Long-distance deliveries introduce non-linear behavior that can lead to large prediction errors.
- Detailed error analysis helps identify hidden factors not present in the dataset.

---

## 🔮 Future Improvements

- Add GPS-based features
- Include restaurant workload information
- Apply XGBoost and LightGBM
- Use SHAP for explainability
- Deploy model using Flask or FastAPI
- Create a web dashboard

---

## 👨‍💻 Author

**Kuat Saparaly**

Astana IT University  
Machine Learning & Data Analytics

---

⭐ If you found this project useful, consider giving it a star on GitHub.
