📊 News Sentiment & Stock Market Analysis
    Project Overview

This project analyzes the relationship between financial news sentiment and stock price movements.
It combines:

Natural Language Processing (NLP)
Technical analysis indicators
Statistical correlation analysis

The goal is to understand whether news sentiment can help predict stock market trends.

📁 Dataset Description
1. Financial News Dataset
Headline text
Publisher
Date of publication
Stock ticker symbol
2. Stock Price Dataset
Open, High, Low, Close prices,Volume
Daily trading data
   Project Structure
news-sentiment-analysis/
│
├── data/
│   └── raw/
│
├── notebooks/
│   ├── task1_eda.ipynb
│   ├── task2_quantitative_analysis.ipynb
│   ├── task3_sentiment_correlation.ipynb
│
├── src/
├── requirements.txt
└── README.md
 Task Breakdown
    # Task 1: Exploratory Data Analysis (EDA)
Objective:

Understand financial news data patterns.

What was done:
Analyzed headline length distribution
Identified top publishers
Explored news volume over time
Extracted keywords using TF-IDF
Detected common financial topics
Key Insights:
News volume spikes around major market events
Certain publishers dominate financial news flow
Common themes: earnings, price targets, upgrades/downgrades
 # Task 2: Technical Analysis of Stock Prices
Objective:

Analyze stock trends using technical indicators.

Indicators used:
Simple Moving Average (SMA 20, 50)
Exponential Moving Average (EMA 20)
Relative Strength Index (RSI)
Moving Average Convergence Divergence (MACD)
Key Insights:
SMA shows long-term trend direction
RSI identifies overbought/oversold conditions
MACD captures momentum shifts
# Task 3: Sentiment & Correlation Analysis
Objective:

Measure relationship between news sentiment and stock returns.

Steps:
Applied VADER sentiment analysis to headlines
Aggregated daily sentiment per stock
Computed daily stock returns
Calculated Pearson correlation between sentiment and returns
Key Insights:
Weak to moderate correlation between sentiment and returns
Sentiment has short-term predictive signals
Market reactions are influenced by multiple external factors
📊 Tools & Libraries Used
Python
Pandas, NumPy
Matplotlib, Seaborn
TA-Lib
NLTK / VADER
Scikit-learn
   # Limitations
Sentiment analysis is based only on headlines (not full articles)
Market influenced by external macroeconomic factors
Correlation does not imply causation
Time alignment between news and trading days may introduce noise
 # Future Improvements
Use deep learning sentiment models (BERT)
Include full news article text
Add more stocks for generalization
Build predictive model (LSTM or regression)
 # Author

Your Name: Ilili Fikadu
Course: AI Mastry at 10academy

**Final Note

This project demonstrates how news sentiment and financial data can be combined to analyze market behavior using data science techniques.
