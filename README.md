<img width="2274" height="1192" alt="AAPL Visualization of Daily Returns" src="https://github.com/user-attachments/assets/09ce5378-74d8-486d-87ec-66120d704f16" /># Value at Risk (VaR) Risk Analysis – AAPL Stock

This project estimates the **1-day Value at Risk (VaR)** for Apple Inc. (AAPL) using two techniques:

- 📐 **Parametric VaR** (Variance-Covariance)
- 📊 **Historical Simulation VaR**

## 📈 Objective

To measure the potential downside risk in AAPL’s daily returns at a **95% confidence level**, and visually compare the two VaR approaches.

---

## 📦 Tools & Libraries
- Python (Jupyter Notebook)
- Libraries: `yfinance`, `numpy`, `pandas`, `matplotlib`, `scipy`

---

## 🔬 Methods Used

### Parametric VaR
- Assumes returns are normally distributed and predict how much a portfolio lose. 
- Based on the calculations of mean and standard deviation for the daily returns.

### Historical VaR
- No assumption about distribution and just the actual past return data. 
- Calculates the worst 5% outcome of the return data.

---

## 📊 Results

| Method           | 1-Day VaR (95%) |
|------------------|-----------------|
| Parametric VaR   | 3.36%           |
| Historical VaR   | 3.23%           |

---

## 📉 Visualizations

Histogram of AAPL daily returns with 95% VaR thresholds:

![VaR Visualization](AAPL%20Visualization%20of%20Daily%20Returns.png)

---

## 🧠 Insights

- Parametric VaR assumes normal distribution, which may over/underestimate tail risk.
- Historical VaR reflects true past behavior and includes market outliers.
- Both are essential tools in financial risk management.

---

## 🚀 Future Improvements
- Add Expected Shortfall (CVaR)
- Time-varying (rolling window) VaR
- Apply to a diversified portfolio

---

## 👤 Author

Muxin Feng 
