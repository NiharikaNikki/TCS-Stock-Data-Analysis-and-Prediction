
# 📈 TCS Stock Data Analysis & Price Prediction

## 📌 Project Overview
This project performs an in-depth **analysis of Tata Consultancy Services (TCS) stock data** using historical market data. The goal is to understand **price trends, volume behavior, corporate actions**, and to **predict future stock prices** using Machine Learning and Deep Learning models.

The project combines **EDA, feature engineering, statistical analysis, and predictive modeling** to simulate a real-world financial data analyst workflow.

---

## 🎯 Objectives
- Analyze historical TCS stock price movements
- Identify trends using moving averages
- Study the relationship between price, volume, dividends, and stock splits
- Build predictive models to forecast stock closing prices
- Compare traditional ML and Deep Learning approaches

---

## 📂 Dataset Information
- **Company:** Tata Consultancy Services (TCS)
- **Records:** 4,463 trading days
- **Key Columns:**
  - Date
  - Open, High, Low, Close
  - Volume
  - Dividends
  - Stock Splits

---

## 🛠 Tools & Technologies
- **Python**
- **Pandas, NumPy**
- **Matplotlib, Seaborn**
- **Scikit-learn**
- **TensorFlow / Keras (LSTM)**
- **Jupyter Notebook**
- **VS Code**

---

## 🔍 Project Workflow

### 1️⃣ Data Preprocessing
- Converted date column to datetime format
- Sorted data chronologically
- Checked and handled missing values
- Converted numeric fields to appropriate datatypes

### 2️⃣ Exploratory Data Analysis (EDA)
- Time-series visualization of stock prices
- Volume, dividends, and stock split analysis
- Correlation analysis between features
- Close price vs volume relationships

### 3️⃣ Technical Indicators
- 30-day Moving Average
- Short-term vs Long-term Moving Averages
- Moving Average Crossover Strategy
- Daily Percentage Price Change

### 4️⃣ Feature Engineering
- Lag-based features
- Rolling averages
- Normalization using MinMaxScaler

---

## 🤖 Model Building

### 🔹 Machine Learning Model
- **Linear Regression**
- Features: Open, High, Low, Volume, Previous Close, Date features
- Evaluation Metrics:
  - Mean Squared Error (MSE)
  - R² Score

### 🔹 Deep Learning Model
- **LSTM (Long Short-Term Memory)**
- Captures time-series dependencies
- Normalized close price data
- Performance Metric:
  - Mean Absolute Error (MAE)

---

## 📊 Key Insights
- Strong correlation between Open, High, Low, and Close prices
- Volume shows weak correlation with closing price
- Moving averages clearly highlight long-term trends
- LSTM model performs well for sequential stock price prediction

---

## 🚀 How to Run the Project
1. Clone the repository
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
   ```
3. Open the notebook in Jupyter
4. Run cells sequentially to reproduce results

---

## 📌 Conclusion
This project demonstrates how **financial time-series data** can be analyzed and modeled using both **traditional machine learning and deep learning techniques**. It provides valuable insights into stock behavior and serves as a strong portfolio project for **Data Analyst / ML roles**.

---

## 🔮 Future Enhancements
- ARIMA / SARIMA time-series models
- Hyperparameter tuning
- Real-time stock data integration
- Interactive dashboard using Streamlit

---

## 👤 Author
**Niharika (Nikki)**  
Aspiring Data Analyst | Machine Learning | Financial Analytics

---

⭐ If you found this project useful, consider starring the repository!
