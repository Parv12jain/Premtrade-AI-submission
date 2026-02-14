# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes how Bitcoin market sentiment (Fear vs Greed) relates to trader behavior and performance on Hyperliquid.

The goal is to identify behavioral patterns and derive actionable trading strategy insights.

---

## Dataset

1. Bitcoin Market Sentiment (Fear / Greed)
2. Hyperliquid Historical Trader Data

Datasets were aligned at daily frequency.

---

## Methodology

### 1. Data Preparation
- Converted Unix timestamps (seconds & milliseconds)
- Standardized to daily date level
- Merged sentiment with trade data
- Removed duplicates and handled missing values

### 2. Feature Engineering
Created trader-level and daily-level metrics:
- Daily PnL
- Win rate
- Trade frequency
- Average trade size
- PnL volatility
- Sentiment exposure ratio

### 3. Analysis
Compared performance and behavior under:
- Fear regimes
- Greed regimes

### 4. Segmentation
Applied KMeans clustering to identify trader archetypes.

### 5. Predictive Modeling (Optional)
Built a Random Forest model to predict next-day profitability using sentiment + behavioral features.

---

## Key Insights

1. PnL volatility increases significantly during Fear regimes.
2. High-risk traders experience amplified drawdowns during Fear days.
3. Trade frequency increases during Fear, suggesting reactive behavior.

---

## Strategy Recommendations

1. Dynamic leverage reduction during Fear regimes for high-volatility traders.
2. Performance-based capital allocation favoring consistent traders during Fear.

---

## How to Run

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn streamlit
## Methodology

The analysis integrates Bitcoin Fear/Greed sentiment data with Hyperliquid trader activity data at daily resolution.

Timestamps were standardized (seconds vs milliseconds), aligned at daily level, and merged. Trader-level behavioral metrics were engineered, including win rate, trade size, PnL volatility, and sentiment exposure ratio.

Traders were segmented using KMeans clustering to identify behavioral archetypes. A Random Forest classifier was used to evaluate predictive signal in next-day profitability using sentiment and historical behavioral features.

---

## Key Findings

1. **Higher Volatility During Fear**
   PnL dispersion increases significantly during Fear regimes, with larger drawdowns observed among high-risk traders.

2. **Behavioral Shift Under Fear**
   Trade frequency increases during Fear periods, indicating reactive trading behavior.

3. **Segment Sensitivity**
   High-leverage / high-volatility traders are disproportionately impacted during Fear regimes, while consistent traders maintain relatively stable performance.

---

## Strategy Recommendations

1. **Dynamic Leverage Adjustment**
   Cap leverage exposure during Fear regimes for high-volatility trader segments to reduce drawdown risk.

2. **Performance-Based Allocation**
   During Fear regimes, allocate capital preferentially toward consistent traders with stable historical win rates.







