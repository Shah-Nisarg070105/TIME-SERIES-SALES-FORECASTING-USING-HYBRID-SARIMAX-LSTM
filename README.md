# 📈 Time Series Sales Forecasting using Hybrid SARIMAX-LSTM

## 🚀 Overview

This project focuses on building an end-to-end time series forecasting system to predict retail sales using historical data and external factors. The solution combines statistical and deep learning approaches to improve prediction accuracy and capture complex patterns in the data.

---

## 🎯 Objectives

* Forecast future sales across different stores and product families
* Capture seasonality, trends, and external influences
* Compare statistical and deep learning models
* Improve forecasting accuracy using a hybrid modeling approach

---

## 📊 Dataset

The project uses a multi-source retail dataset (Favorita dataset), including:

* Sales data (train/test)
* Transactions data
* Store metadata
* Holiday and events data
* Oil prices (external economic factor)

---

## ⚙️ Tech Stack

* **Programming:** Python
* **Libraries:** Pandas, NumPy, Statsmodels, TensorFlow/Keras
* **Visualization:** Matplotlib, Seaborn

---

## 🔄 Project Workflow

### 1. Data Preprocessing

* Handled missing values and inconsistencies
* Merged multiple datasets into a unified format
* Converted date columns into time series format

### 2. Feature Engineering

* Extracted time-based features (day, month, seasonality)
* Incorporated external variables (holidays, promotions, oil prices)
* Aggregated data at store-family level

### 3. Modeling

* **SARIMAX:** Captures linear trends and seasonality
* **LSTM:** Captures non-linear patterns and long-term dependencies
* **Hybrid Model:** Combines SARIMAX and LSTM predictions for improved performance

### 4. Evaluation

* Metric used: **MAPE (Mean Absolute Percentage Error)**
* Compared models using performance metrics and visualizations

### 5. Visualization

* Forecast vs actual plots
* Heatmaps for model comparison
* Trend and seasonality analysis

---

## 📌 Key Results

* Hybrid SARIMAX-LSTM model outperformed individual models
* Improved forecasting accuracy across high-impact store-family segments
* Demonstrated importance of external features in time series prediction

---

## 💡 Key Learnings

* Combining statistical and deep learning models improves performance
* Feature engineering plays a critical role in time series forecasting
* Business context (holidays, promotions) significantly impacts predictions

---

## 🔮 Future Improvements

* Deploy model using Flask or FastAPI
* Build an interactive dashboard using Streamlit or Power BI
* Experiment with advanced models like Prophet or XGBoost

---

## 📂 Project Structure

```
├── data/                      # Raw and processed datasets  
├── notebooks/                # Jupyter notebooks for analysis & modeling  
├── models/                   # Saved model files  
├── outputs/                  # Visualizations and results  
├── README.md                 # Project documentation  
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

---

## 📬 Contact

If you have any suggestions or feedback, feel free to connect with me on LinkedIn.
