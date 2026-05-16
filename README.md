# Machine Learning–Based Sales Forecasting and Its Impact on Staffing, Cost, and Risk Planning

A machine learning project that uses the Rossmann Store Sales dataset to forecast retail demand and analyze how forecasting can support staffing planning, labor cost estimation, and demand-related risk management in project-oriented retail operations.

---

# Authors

- Kareem Alqutob
- Ghazi Haj Qassem
- Khaled Abo Labdeh
- Moath Abd Albaqi

Department of Electrical and Computer Engineering  
Birzeit University, Palestine

---

# Project Overview

Accurate demand forecasting is critical for effective retail project planning. In this project, we develop a machine learning–based forecasting framework using the Rossmann Store Sales dataset and demonstrate how forecast outputs can support:

- Workforce and staffing planning
- Labor cost estimation
- Demand-related risk management
- Resource allocation and operational planning

The project uses a LightGBM regression model trained on historical store-level sales data. In addition to point forecasts, quantile forecasting is used to estimate uncertainty and support risk-aware decision-making.

---

# Dataset

This project uses the Rossmann Store Sales dataset from Kaggle.

The dataset includes:

- Historical daily sales data
- Multiple Rossmann stores
- Calendar and promotional information
- Store-related attributes

### Main Features

- Store ID
- Sales
- Open/Closed status
- Promotions
- State holidays
- School holidays
- Day of week
- Date information
- Store characteristics

Dataset Source:

- Rossmann Store Sales Kaggle Competition

---

# Objectives

The main goals of this project are:

1. Build an accurate machine learning sales forecasting model
2. Analyze seasonal and promotional demand patterns
3. Estimate staffing requirements from forecasted demand
4. Estimate labor costs for planning purposes
5. Quantify demand uncertainty using quantile regression
6. Support risk-aware project management decisions

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- Matplotlib
- Jupyter Notebook
- Google Colab

---

# Methodology

## 1. Data Preprocessing

The dataset was cleaned and prepared by:

- Removing closed-store records
- Handling missing values
- Encoding categorical variables
- Creating calendar-based features
- Preserving temporal ordering

### Engineered Features

- Day of week
- Month
- Week of year
- Holiday indicators
- Promotion indicators

---

## 2. Forecasting Model

A LightGBM regression model was used because of its:

- Strong performance on tabular data
- Ability to model non-linear relationships
- Efficiency on large datasets
- Robustness to missing values

The model predicts daily sales for each store.

---

## 3. Validation Strategy

A time-based validation split was used:

- Training set → historical observations
- Validation set → final 42 days

This setup prevents information leakage and simulates real forecasting scenarios.

---

## 4. Evaluation Metric

Forecast accuracy was measured using RMSPE (Root Mean Squared Percentage Error):

```math
RMSPE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} \left( \frac{y_i - \hat{y}_i}{y_i} \right)^2}
```

Lower RMSPE values indicate better forecasting performance.

---

# Results

## Forecasting Accuracy

The LightGBM model achieved:

- **RMSPE = 0.1617**

This demonstrates strong predictive performance for daily retail demand forecasting.

---

## Key Findings

### Seasonal Demand Patterns

The analysis revealed:

- Weekly sales cycles
- Seasonal fluctuations
- Significant differences between weekdays and weekends

---

### Promotional Impact

Promotional periods significantly increased sales volume, highlighting the importance of including promotional indicators in forecasting models.

---

### Staffing Planning

Forecasted sales were translated into staffing requirements:

- Most store-days required one additional staff unit
- Peak demand periods required additional workforce allocation

This supports proactive workforce management.

---

### Labor Cost Estimation

Weekly labor costs were estimated using forecasted staffing needs, helping managers:

- Anticipate high-cost periods
- Allocate contingency budgets
- Improve financial planning

---

### Risk Management

Quantile forecasting was used to estimate uncertainty:

- P10 → pessimistic demand estimate
- P90 → optimistic demand estimate

Approximately:

- **73.02%** of store-days were classified as normal risk
- **26.98%** were classified as high risk

This supports conservative and risk-aware planning decisions.

---

# Project Structure

```text
project/
│
├── data/
│   ├── train.csv
│   ├── store.csv
│
├── notebooks/
│   └── forecasting_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── training.py
│   ├── forecasting.py
│
├── figures/
│   ├── sales_over_time.png
│   ├── weekday_sales.png
│   ├── promotion_impact.png
│
├── README.md
├── requirements.txt
└── report.pdf
```

---

# How to Run

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/rossmann-sales-forecasting.git
cd rossmann-sales-forecasting
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Run the Notebook

Open:

```text
notebooks/forecasting_analysis.ipynb
```

using:

- Jupyter Notebook
- Google Colab

---

# Future Improvements

Possible future extensions include:

- Using deep learning models such as LSTM or Transformers
- More advanced staffing optimization
- Multi-store hierarchical forecasting
- Real-time forecasting pipelines
- Additional uncertainty estimation methods

---

# Academic Contribution

This project demonstrates how machine learning forecasting can move beyond prediction tasks and directly support:

- Project planning
- Operational management
- Cost estimation
- Risk mitigation

The study highlights the practical value of predictive analytics in retail operations and project management environments.

---

# References

1. Goetsch, D. L. *Project Management for Engineering and Technology*
2. Makridakis et al. *Statistical and Machine Learning Forecasting Methods*
3. Hyndman & Athanasopoulos. *Forecasting: Principles and Practice*
4. PMI. *PMBOK Guide*
5. Ke et al. *LightGBM: A Highly Efficient Gradient Boosting Decision Tree*

