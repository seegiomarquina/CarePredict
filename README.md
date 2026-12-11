# CarePredict  — Hospital Resource Intelligence & Predictive Demand Forecasting

CarePredict AI is a machine learning-based hospital operations intelligence system designed to forecast patient demand, estimate bed requirements, identify potential capacity shortages, and support data-driven resource allocation.

The project combines predictive analytics, time-series feature engineering, machine learning, and algorithmic optimization to demonstrate how data science can help hospitals plan resources more effectively.

## Project Objectives

- Forecast daily hospital admissions.
- Predict required hospital beds.
- Estimate hospital resource demand for the next 30 days.
- Identify potential bed shortages and operational risks.
- Compare hospital performance and resource utilization.
- Generate interactive visualizations and executive reports.

## Key Features

### 1. Synthetic Healthcare Dataset
- Simulates daily operational data for six hospitals.
- Includes admissions, outpatient visits, bed requirements, staffing, temperature, pollution, and seasonal flu indicators.
- Generates approximately three years of operational records.

### 2. Machine Learning Models
- Random Forest Regressor
- XGBoost Regressor
- Historical lag features
- Rolling averages
- Chronological train-test split
- MAE, RMSE, and R² model evaluation
- Feature importance analysis

### 3. 30-Day Demand Forecasting
- Predicts future patient admissions.
- Estimates future bed requirements.
- Uses scenario-based future operational inputs.
- Produces hospital-level demand forecasts.

### 4. Hospital Resource Intelligence
- Identifies possible bed shortages.
- Generates resource allocation recommendations.
- Tracks hospital capacity.
- Highlights operational risk levels.
- Ranks hospitals using operational indicators.

### 5. Interactive Command Center
- Hospital performance overview.
- Admissions and bed-demand trends.
- Forecast visualizations.
- Resource monitoring.
- Executive summary and operational reports.

## DSA Problem Solved

**Problem: Find the Busiest 7-Day Period**

Hospitals need to identify the busiest consecutive seven-day period to prepare staffing, beds, and other resources.

**Algorithm:** Sliding Window

Instead of calculating the sum of every possible seven-day interval from scratch, the sliding window algorithm calculates the first window and then updates it by removing the outgoing value and adding the incoming value.

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Time Complexity | O(n) |
| Auxiliary Space | O(1) |

**Real-world application:** Helps hospital administrators identify peak-demand periods and plan staffing and bed availability before demand increases.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Visualization | Plotly, Matplotlib, Seaborn |
| Model Persistence | Joblib |
| Development | Google Colab |
| Version Control | Git, GitHub |

## Project Structure

```text
CarePredict_AI/
│
├── data/
│   └── hospital_operations.csv
│
├── models/
│   ├── best_admissions_model.joblib
│   └── best_beds_required_model.joblib
│
├── reports/
│   ├── 30_day_hospital_forecast.csv
│   ├── resource_allocation_plan.csv
│   ├── bed_shortage_alerts.csv
│   └── executive_report.json
│
├── visualizations/
│   └── generated_charts/
│
├── dashboard/
│   ├── CarePredict_Command_Center.html
│   └── CarePredict_Interactive_Dashboard.html
│
├── README.md
└── requirements.txt
```

*The exact files may vary depending on which Colab cells have been executed and included in the final package.*

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/CarePredict-AI.git
cd CarePredict-AI
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn xgboost plotly matplotlib seaborn joblib
```

## How to Run

1. Open the project notebook in Google Colab.
2. Execute the dataset generation and model training cells.
3. Run the forecasting and resource intelligence cells.
4. Generate the dashboard and reports.
5. Open the generated HTML dashboard in a browser.

## Important Note About the Dataset

This project uses a synthetic healthcare operations dataset generated for research and demonstration.

The future forecasting inputs are scenario-based simulated values. Predictions are not validated clinical forecasts and should not be used for actual patient-care decisions or hospital staffing decisions without real-world data, expert validation, and operational testing.

## Future Enhancements

- Integrate anonymized real-world hospital datasets.
- Add time-series models such as XGBoost with advanced temporal validation or LSTM.
- Incorporate real-time hospital admission data.
- Improve capacity optimization using operations research.
- Add uncertainty intervals to forecasts.
- Evaluate performance across different hospital types.
- Introduce privacy-preserving data processing.

## Project Information

**Project:** CarePredict AI  
**Series:** Daily Data Science & AI Projects — Day 29  
**Domain:** Healthcare Analytics, Predictive Modeling & Operations Research  
**Core ML Task:** Regression and Demand Forecasting  
**DSA Concept:** Sliding Window Algorithm  
**Development Environment:** Google Colab

---

**CarePredict AI — Turning Healthcare Data into Operational Intelligence.**
