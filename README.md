# 🚀 AlphaPulse — Investment Risk & Volatility Monitor

## 📌 Overview

**AlphaPulse** is an end-to-end financial risk analytics system designed to monitor portfolio risk using real market data.
The project performs quantitative risk analysis and presents insights through an interactive Tableau dashboard for executive decision-making.

This solution demonstrates how data analytics can be applied in **portfolio risk management and market volatility monitoring**.

---

## 🎯 Business Problem

Investment firms require a high-fidelity view of portfolio risk exposure to make informed decisions.
Traditional static reports fail to capture dynamic market behavior.

**AlphaPulse solves this by:**

* Quantifying portfolio risk using statistical methods
* Simulating future portfolio performance
* Visualizing correlations and volatility patterns
* Providing an executive-ready dashboard

---

## ✨ Key Features

### 📊 Core Analytics

* Real-time historical stock data using **yfinance**
* Daily **log return** computation
* Portfolio return aggregation
* 30-day **rolling volatility** analysis

### 🔬 Advanced Risk Modeling

* **Monte Carlo Simulation (10,000 runs)** for future portfolio forecasting
* **Value at Risk (VaR)** estimation at 95% confidence
* Correlation analysis between assets

### 📈 Visualization

* Interactive Tableau dashboard
* Time-series stock price trends
* Rolling volatility monitoring
* Monte Carlo distribution histogram
* Executive-level risk view

---

## 🧠 Methodology

1. **Data Acquisition**

   * Pulled historical stock prices using yfinance API
   * Cleaned and aligned multi-asset time series

2. **Quantitative Analysis**

   * Computed daily log returns
   * Constructed equally weighted portfolio
   * Calculated rolling volatility

3. **Risk Simulation**

   * Performed Monte Carlo simulation (10,000 paths)
   * Estimated Value at Risk (VaR)

4. **Visualization**

   * Built interactive Tableau dashboard
   * Designed executive risk monitoring layout

---

## 🛠️ Tech Stack

**Programming & Analysis**

* Python
* Pandas
* NumPy
* yfinance

**Visualization**

* Tableau Public

**Libraries**

* matplotlib
* seaborn

---

## 📊 Dashboard Preview

🔗 **Live Dashboard:**
👉 (https://public.tableau.com/app/profile/venkatesh.p4666/viz/AlphaPulseInvestmentRiskandVolatilityMonitor/AlphaPulseInvestmentRiskVolatilityMonitor)

---

## 📂 Project Structure

```
AlphaPulse-Investment-Risk-Monitor/
│
├── notebooks/
│   ├── alphapulse_day1_data.ipynb
│   └── alphapulse_day2.ipynb
│
├── dashboard/
│   └── AlphaPulse Investment Risk and Volatility Monitor.twbx
│
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Venkatesh-2002-max/AlphaPulse-Investment-Risk-Monitor.git
cd AlphaPulse-Investment-Risk-Monitor
```

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run notebooks

Open the notebooks folder and execute:

* `alphapulse_day1_data.ipynb`
* `alphapulse_day2.ipynb`

### 4️⃣ View Dashboard

Open the Tableau workbook in the `dashboard/` folder
**OR** use the Tableau Public link above.

---

## 📈 Key Insights

* Portfolio volatility increases during market stress periods
* Monte Carlo simulation reveals probabilistic downside risk
* VaR provides a clear worst-case daily loss estimate
* Asset correlations highlight diversification opportunities

---

## 🔮 Future Enhancements

* Portfolio optimization using Sharpe Ratio
* Sector-level what-if analysis
* Live market streaming
* Risk contribution by asset
* Advanced VaR models (Parametric / CVaR)

---

## 👤 Author

**Venkatesh P**
🎓 MCA Student
📊 Data Analytics Enthusiast
🔗 GitHub: https://github.com/Venkatesh-2002-max

---

⭐ If you found this project useful, consider giving it a star!
