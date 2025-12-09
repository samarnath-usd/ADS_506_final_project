# Grocery I Sales Forecasting Project

## 📌 Project Overview
This repository contains the code, analysis, and final report for a time series forecasting project completed as part of the ADS-506 course at the University of San Diego.  
The goal of this project is to forecast daily sales for the **Grocery I** product family using classical and modern forecasting techniques.

---

## 📊 Data Source
The dataset used in this project is from the Kaggle competition:

**Store Sales – Time Series Forecasting**  
https://www.kaggle.com/c/store-sales-time-series-forecasting

We filtered the dataset to include only **Grocery I** sales across all stores from **2013–2017**, and aggregated it at the daily level for analysis.

---

## 🔧 Project Workflow

1. **Data Loading & Filtering**
   - Extracted Grocery I data and ensured a continuous daily time index.

2. **Exploratory Data Analysis (EDA)**
   - Identified weekly seasonality  
   - Observed holiday-related outliers  
   - Analyzed distribution skewness  
   - ACF/PACF inspection  

3. **Data Cleaning & Transformation**
   - Filled missing dates using `fill_gaps()`  
   - Applied a shift + Box–Cox transformation  
   - Split data into training (2013–2016) and validation (2017)  

4. **Modeling (Using the `fable` framework)**
   - Auto ARIMA  
   - ETS  
   - TSLM (final chosen model)  
   - Prophet  

5. **Model Evaluation**
   - Compared RMSE, MAE, and MAPE across all four models  
   - Visualized a 60-day forecast using the best model (TSLM)

6. **Deliverables**
   - Final technical report (APA format)  
   - Final presentation slides  
   - GitHub repository with complete reproducible workflow  

---

## 🔍 Key Findings

- **TSLM was the most accurate model**, achieving the lowest RMSE, MAE, and MAPE.
- Weekly seasonality is the dominant pattern in Grocery I sales.
- Box–Cox transformation greatly improved model stability.
- Simpler, interpretable models outperformed complex alternatives.
