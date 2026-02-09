# ML Market Direction Prediction — SPY

## Overview
This project builds a time-series aware machine learning pipeline to predict next day SPY direction (Up / Down) using price and volume-derived technical features.

This notebook serves as a baseline financial signal research experiment before adding macroeconomic or alternative data sources.

---

## Problem Statement
Predicting short horizon market direction is difficult due to market efficiency, noise, and regime shifts.  
This project evaluates how much predictive signal exists in technical indicators alone.

---

## Dataset
Source: Yahoo Finance (via yfinance)

Features include:
- Returns
- Moving averages
- Rolling volatility
- Volume change metrics

Target:
- Binary classification of next-day SPY return direction

---

## Modeling Approach

Models Tested:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

Validation:
- TimeSeriesSplit (walk-forward cross validation)

Metrics:
- Accuracy
- ROC AUC
- Confusion Matrix
- ROC Curve

---

## Baseline Results

Typical observed performance:
- Accuracy ≈ 52%
- ROC AUC ≈ 0.50

Interpretation:
Technical indicators alone provide limited predictive power for next day market direction, consistent with expectations from market efficiency theory.

---

## Future Work
- Add macroeconomic features 
- Add volatility regime indicators (VIX)
- Add trading simulation with transaction costs
- Add SHAP / feature importance analysis
- Add walk-forward hyperparameter tuning

---

## Tech Stack
Python  
Pandas / NumPy  
Scikit-learn  
yfinance  

---

## Disclaimer
Educational research project only. Not financial advice.
