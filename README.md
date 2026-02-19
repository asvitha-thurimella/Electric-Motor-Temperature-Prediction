# Electric Motor Temperature Prediction using Machine Learning

## Project Overview

This project focuses on predicting the **Permanent Magnet (PM) temperature** of an electric motor using machine learning regression models. Accurate prediction of motor temperature is critical for:

- Preventing overheating
- Enabling predictive maintenance
- Improving motor efficiency
- Extending component lifespan

The model learns relationships between electrical signals, operational parameters, and temperature measurements to forecast the internal PM temperature.

---

## Dataset Information

- **Dataset Name:** `measures_v2.csv`
- **Total Records:** ~20,000
- **Total Features:** 13
- **Target Variable:** `pm` (Permanent Magnet Temperature)

### Input Features

**Electrical Signals**

- `u_q`
- `u_d`
- `i_q`
- `i_d`

**Operational Parameters**

- `motor_speed`
- `torque`

**Temperature Sensors**

- `coolant`
- `stator_winding`
- `stator_tooth`
- `stator_yoke`
- `ambient`

> Note: Some temperature-related features are highly correlated with the target variable, which contributes to strong predictive performance.

---

## Exploratory Data Analysis (EDA)

The following analyses were performed:

- Distribution plots (histograms)
- Boxplots for outlier detection
- Correlation heatmap
- Feature relationship analysis

The heatmap revealed strong correlations between internal temperature measurements.

---

## Machine Learning Models Used

The following regression models were trained and evaluated:

- Ridge Regression
- Random Forest Regressor
- XGBoost Regressor
- Gradient Boosting
- AdaBoost
- Bagging Regressor
- Decision Tree Regressor
- Support Vector Regressor (SVR)
- K-Nearest Neighbors (KNN)

---

## 📈 Model Performance

| Model             | R² Score |
| ----------------- | -------- |
| Random Forest     | 0.99992  |
| KNN Regressor     | 0.99984  |
| XGBoost Regressor | 0.99983  |

### ⚠ Important Observation

The extremely high R² values are primarily due to:

- Strong correlation among temperature-related features
- Structured physical relationships within the dataset

For a more realistic real-world scenario, future work could involve:

- Removing correlated temperature features
- Using only electrical signals for prediction
- Applying time-series based validation

---

## 🛠 Project Structure

```
Electric-Motor-Temperature-Prediction/
│
├── motor.ipynb
├── measures_v2.csv
└── README.md
```

---

## ⚙ Installation & Setup

### 1️ Clone or Download Repository

```bash
git clone <repository-link>
cd Electric-Motor-Temperature-Prediction
```

Or download ZIP and extract.

---

### 2️ Install Required Libraries

```bash
pip install pandas numpy seaborn matplotlib scikit-learn xgboost
```

---

### 3️ Run Notebook

Open `motor.ipynb` in Jupyter Notebook or VS Code and execute all cells.

Ensure `measures_v2.csv` is in the same directory as the notebook.

---

## Applications

- Predictive maintenance systems
- Industrial motor monitoring
- Thermal performance optimization
- Intelligent cooling system design
- Real-time condition monitoring

---

## Future Improvements

- Implement Time-Series Cross Validation
- Add SHAP for model explainability
- Deploy model as REST API
- Convert notebook into production-ready Python pipeline
- Experiment with deep learning models (LSTM for time dependency)

---
