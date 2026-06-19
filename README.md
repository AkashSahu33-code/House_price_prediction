# 🏡 House Price Prediction & Analysis

An end-to-end Machine Learning project focused on predicting residential house prices using regression models and exploratory data analysis (EDA). This project analyzes multiple housing features such as area, number of bathrooms, bedrooms, parking availability, and amenities to identify the key factors influencing house prices.

---

# 📌 Project Overview

Real estate valuation is often influenced by multiple interconnected factors, making manual pricing inaccurate and inconsistent.  
This project applies Data Analysis, Visualization, and Machine Learning techniques to estimate house prices and uncover the most impactful property features.

The project includes:

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Regression Modeling
- Model Evaluation
- Visualization of Predictions

---

# 📂 Dataset Information

- Dataset Size: **545 House Records**
- Features: **13 Variables**
- Missing Values: **None**
- Duplicate Rows: **None**

### Features Used
- Area
- Bedrooms
- Bathrooms
- Stories
- Parking
- Air Conditioning
- Main Road Access
- Guest Room
- Basement
- Hot Water Heating
- Preferred Area
- Furnishing Status

---

# 📊 Exploratory Data Analysis

## 🔹 Correlation Heatmap

The heatmap shows the relationship between numerical features and house prices.

### Key Insights
- **Area** has the strongest positive correlation with price (**0.54**)
- **Bathrooms** significantly influence price (**0.52**)
- **Stories** and **Parking** moderately affect pricing
- Bedrooms alone have comparatively lower impact

---

## 🔹 House Price Distribution

The histogram indicates:

- House prices are **right-skewed**
- Most properties fall within the mid-price range
- A few premium properties create high-price outliers

This suggests the dataset contains luxury properties alongside standard residential homes.

---

## 🔹 Actual vs Predicted Prices

Two regression models were trained and compared:

### ✅ Linear Regression
- Performs slightly better on this dataset
- Captures the overall pricing trend effectively
- Provides interpretable coefficients

### ✅ Random Forest Regressor
- Handles non-linear relationships
- Performs competitively but slightly below Linear Regression

The red dashed line in the graph represents perfect prediction.

---

# 🤖 Machine Learning Models

## 1️⃣ Linear Regression
A statistical regression model used to establish a linear relationship between independent variables and house prices.

## 2️⃣ Random Forest Regressor
An ensemble learning model that combines multiple decision trees for improved prediction performance.

---

# 📈 Model Performance

| Model | MAE | RMSE | R² Score |
|------|------|------|------|
| Linear Regression | ₹970,043 | ₹1,324,507 | 0.653 |
| Random Forest Regressor | ₹1,012,683 | ₹1,397,276 | 0.614 |

### Conclusion
Linear Regression outperformed Random Forest in this project, suggesting that the dataset follows a relatively linear pricing structure.

---

# 🔍 Key Findings

## Major Price Drivers
- ✅ Area
- ✅ Bathrooms
- ✅ Main Road Access
- ✅ Air Conditioning
- ✅ Guest Room
- ✅ Hot Water Heating

## Lesser Impact Features
- Bedrooms contribute less independently
- Furnishing status moderately affects pricing

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Encoding
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Visualization & Interpretation

---

# 📷 Visualizations

## 📌 Correlation Heatmap
Shows relationships among numerical variables.

## 📌 Distribution of House Prices
Displays skewness and frequency distribution.

## 📌 Actual vs Predicted Prices
Compares prediction accuracy of both models.

---

# 🚀 Future Improvements

- Add location-based features
- Include house age and condition
- Implement advanced models:
  - XGBoost
  - CatBoost
  - LightGBM
- Deploy as a web application using Streamlit or Flask

---

# 📁 Project Files

- `Housing.csv` → Dataset
- `Analysis.ipynb` → Complete Analysis Notebook
- `Heatmap.png`
- `Histogram.png`
- `Predicted vs Actual.png`
- `Housing_Analysis_Summary.docx`

---

# 🎯 Learning Outcomes

- Regression Modeling
- Data Visualization
- Feature Importance Analysis
- Model Comparison
- Data Preprocessing
- Real-world Machine Learning Workflow

---

# 👨‍💻 Author

**Akash Sahu**  
B.Tech Biomedical & Biotechnology  
NIT Raipur

---
