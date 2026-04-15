# 🌾 AgroGuard

### *Intelligence that Secures Every Harvest*

AgroGuard is a machine learning–based web application built using Streamlit that helps farmers and stakeholders make informed selling decisions by predicting crop prices and analyzing market trends.

---

## 🚀 Features

### 💰 Price Prediction

Predict future crop prices based on crop, state, district, market, date, and current price.

### 📊 Trend Visualization

Visualize historical price trends to understand market behavior over time.

### 📉 Confidence Estimation

Displays a confidence level based on the difference between predicted and current price.

### 🌾 Smart Recommendation

Provides actionable suggestions such as **Sell Now**, **Wait & Watch**, or **Hold** based on predicted trends.

### 🎨 Interactive Dashboard

Modern and user-friendly Streamlit interface with clean design and smooth navigation.

---

## 🧠 How It Works

### User Inputs:

* Crop 🌱
* State 🏙️
* District 📍
* Market 🏪
* Date 📅
* Current Price 💰

### System Process:

* Encodes categorical inputs using trained encoders
* Uses a machine learning model to predict crop price
* Compares predicted price with current price

### Output:

* Predicted Price 💰
* Confidence Level 📉
* Market Trend Insight 📊
* Recommendation (Sell / Wait / Hold) 🌾

---

## 📊 Graph Explanation

Displays historical price trends over time for the selected crop and location.
Helps identify high and low price periods for better decision-making.

---

## 🛠️ Tech Stack

**Frontend:**

* Streamlit

**Backend:**

* Python

**Libraries Used:**

* Pandas
* NumPy
* Scikit-learn
* Joblib
* Plotly

---

## 📁 Project Structure

```
Smart-Agroguard/
│── AgroGuard/
│   │── streamlit_app.py
│   │
│   ├── models/
│   │   ├── price_model.pkl
│   │   └── encoders.pkl
│   │
│   ├── data/
│   │   └── merged_cleaned_prices.csv
│   │
│   ├── scripts/
│   │   ├── merge_and_clean.py
│   │   ├── train_model.py
│   │   └── predict_price.py
│
│── requirements.txt
│── .gitignore
│── README.md
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Smart-Agroguard/smart-agroguard.git
cd smart-agroguard
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
streamlit run AgroGuard/streamlit_app.py
```

---

## 🎯 Use Case

AgroGuard helps farmers and traders:

* Decide the best time to sell crops
* Understand market price trends
* Reduce losses due to price fluctuations
* Make data-driven agricultural decisions

---

## 🔮 Future Enhancements

* 🌦️ Weather data integration
* 📈 Advanced forecasting visualization
* 🤖 AI-based chatbot assistant
* 📱 Mobile-responsive interface

---

## 👩‍💻 Authors

* Mansi Pazade
* Yashfeen Mansuri
* Pranali Dalvi
* Niyati Raval

---

## ⭐ Acknowledgement

This project aims to empower farmers using machine learning and data-driven insights to improve agricultural decision-making and profitability.

---
