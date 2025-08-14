
# 📈 Stock Price Prediction 

## 📌 Project Overview
This project predicts **the next day's closing stock price** using historical market data.  
It leverages the **yfinance API** to fetch stock data and applies **Linear Regression** and **Random Forest** models to perform short-term prediction.

The aim is to compare traditional linear modeling with an ensemble-based approach to understand performance differences.

---

## 📊 Dataset
- **Source:** Yahoo Finance API (`yfinance` Python library)
- **Example Stock:** Apple Inc. (`AAPL`) — can be replaced with any ticker.
- **Features Used:**
  - Open Price
  - High Price
  - Low Price
  - Volume
- **Target:** Next day's Closing Price

---

## ⚙️ Technologies & Libraries
- **Python** 3.x
- **pandas** — Data manipulation
- **numpy** — Numerical operations
- **yfinance** — Stock data fetching
- **scikit-learn** — Machine Learning models
- **matplotlib / seaborn** — Data visualization

---

## 🧠 Models Used
1. **Linear Regression**
   - Simple and interpretable regression model
   - Assumes linear relationship between features and target

2. **Random Forest Regressor**
   - Ensemble learning method using multiple decision trees
   - Handles non-linear relationships better

---

## 📈 Workflow
1. **Data Fetching:** Downloaded stock market data using `yfinance`
2. **Feature Engineering:** Created a dataset with relevant predictors
3. **Model Training:** Trained both Linear Regression & Random Forest models
4. **Prediction:** Predicted next day’s closing prices
5. **Evaluation:** Compared models using metrics like **R² score** and plotted **Actual vs Predicted** values

---

## 📊 Results & Visualization
Example plot showing actual vs predicted prices:

![Stock Price Prediction Plot](assets/actual_vs_predicted.png)

---

## 📌 How to Run
```bash
# 1️⃣ Clone the repository
git clone https://github.com/yourusername/stock-price-prediction.git
cd stock-price-prediction

# 2️⃣ Install dependencies
pip install -r requirements.txt

# 3️⃣ Run the script
python stock_prediction.py

