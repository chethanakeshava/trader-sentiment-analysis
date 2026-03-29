# Trader Behavior vs Market Sentiment Analysis

## 📌 Objective
The objective of this project is to analyze how market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid.

We aim to identify patterns in profitability, trading behavior, and risk-taking to derive actionable trading strategies.

---

## 📂 Datasets Used

1. **Bitcoin Market Sentiment Dataset**
   - Contains daily sentiment classification (Fear, Greed, etc.)

2. **Historical Trader Data (Hyperliquid)**
   - Includes trade-level data such as account, size, side, timestamp, and closed PnL

---

## ⚙️ Methodology

### 1. Data Preparation
- Loaded and explored datasets
- Cleaned column names and handled missing values
- Converted timestamps to datetime format
- Merged datasets on date to align sentiment with trades

### 2. Feature Engineering
- Created `win` flag (profitable trade or not)
- Calculated trade size and trading frequency
- Generated trader segments:
  - High vs Low Risk (based on trade size)
  - Frequent vs Infrequent traders
  - Winners vs Losers (based on total PnL)

---

## 📊 Analysis

### Performance vs Sentiment
- Compared PnL and win rates across sentiment categories
- Observed higher profitability during Greed periods

### Behavior Changes
- Traders take larger positions and trade more frequently during Greed
- Fear periods show reduced performance and higher volatility

### Segment Analysis
- High-risk traders face larger losses during Fear
- Low-risk traders show more consistent performance
- Frequent traders perform better in bullish conditions

---

## 🔥 Key Insights

1. Traders increase position sizes during Greed periods, indicating higher risk appetite.
2. Win rates are higher during Greed and lower during Fear conditions.
3. Low-risk and low-frequency traders demonstrate more stable profitability.
4. High-frequency traders are more sensitive to market sentiment changes.

---

## 💡 Actionable Strategies

1. Reduce position size during Fear periods to minimize losses.
2. Increase trading activity during Greed periods while managing risk exposure.
3. Follow disciplined, low-risk trading strategies for consistent returns.

---

## 🤖 Bonus (Optional)
A simple Random Forest model was implemented to predict trade profitability using:
- Trade size
- Trade frequency
- Market sentiment

---