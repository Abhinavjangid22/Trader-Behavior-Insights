# Trader Behavior Insights

## Objective
- Investigate how market sentiment affects trader behavior and performance in the crypto market.
- Analyze historical trader data alongside Bitcoin market sentiment to uncover hidden patterns and behavioral biases.
- Identify trends that impact profitability and risk-taking.
- Provide insights to optimize trading strategies, improve decision-making, and enable disciplined, data-driven trades.


## Project Overview

This project analyzes two primary datasets:
### Bitcoin Market Sentiment Dataset
- Columns: Date, Classification (Fear / Greed)
- Captures the daily market sentiment for Bitcoin.
### Historical Trader Data from Hyperliquid
- Columns: account, symbol, execution price, size, side, time, start position, event, closedPnL, leverage, etc.
- Tracks trader behavior and performance metrics over time.
Goal: Understand how market sentiment influences trader decisions, profitability, and risk-taking behavior. Identify patterns that can inform better trading strategies.

## Methodology

### Data Cleaning & Preprocessing
- Handle missing values
- Format dates
- Normalize column names
### Data Integration
- Combine trader dataset with sentiment dataset based on date
### Exploratory Data Analysis (EDA)
- Analyze trends in trading volume, win rates, and profitability under different market sentiments
### Behavioral Analysis
- Compare high-risk trades vs. low-risk trades in Fear and Greed periods
- Identify overconfidence patterns during Greed and disciplined behavior during Fear
### Insights & Recommendations
- Provide actionable guidance to optimize trading strategies

## Key Findings
- High-risk trades (large position sizes) perform better during Fear sentiment compared to Greed
- Greed periods encourage overconfidence and emotional trading, leading to lower profitability
- Fear periods reflect disciplined, risk-aware trading, resulting in better average PnL and win rates
- Market sentiment strongly influences trader behavior and decision-making quality

## Recommendations / Actionable Insights

### 1. Sentiment-Aware Risk Management
- Limit position sizes during Greed periods
- Encourage disciplined trading during Fear periods with controlled leverage or position size
### 2. Automated Alerts / Flags
- Flag high-risk trades during Greed to prevent emotional overtrading
- Suggest smaller trades if market sentiment indicates higher risk
### 3. Portfolio & Strategy Optimization
- Adjust trading strategy based on daily Fear/Greed sentiment
- Allocate more capital during Fear when risk-adjusted returns are higher
### 4. Behavioral Insights for Traders
- Increase awareness of emotional bias during Greed
- Use training or automated tools to improve decision-making under market emotions

## Final Conclusion & Recommendations

### Conclusion
- High-risk trades (large position sizes) perform better during Fear sentiment compared to Greed
- Greed periods encourage overconfidence and emotional trading, leading to lower profitability even with high-risk trades
- Fear periods reflect disciplined, risk-aware trading, resulting in better average PnL and win rates
- Market sentiment strongly influences trader behavior and decision-making quality
### Recommendations
#### 1. Sentiment-Aware Risk Management
- Limit position sizes during Greed periods
- Encourage disciplined trading during Fear periods with controlled leverage (or Size USD proxy)
#### 2. Automated Alerts / Flags
- Flag high-risk trades during Greed to prevent emotional overtrading
- Suggest smaller trades if market sentiment indicates high risk of loss
#### 3. Portfolio & Strategy Optimization
- Adjust trading strategy based on daily Fear/Greed sentiment
- Allocate more capital during Fear when risk-adjusted returns are higher
#### 4. Behavioral Insights for Traders
- Traders should be aware of their emotional bias during Greed
- Training or automated tools can help improve decision-making under market emotions


## How to Run
```bash
# Clone the repo
git clone https://github.com/Abhinavjangid22/Trader-Behavior-Insights.git

# Navigate to project directory
cd Trader-Behavior-Insights

# Install required Python packages
pip install -r requirements.txt

# Open the analysis notebook
jupyter notebook notebooks/trader_sentiment_analysis.ipynb