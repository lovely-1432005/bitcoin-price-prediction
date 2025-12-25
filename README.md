Bitcoin Price Prediction Using Machine Learning

Project Overview:
This project builds an end-to-end machine learning pipeline to predict next-day Bitcoin closing prices using historical market data. The objective is to demonstrate applied time-series analysis, financial feature engineering, and model evaluation using Python.
The project focuses on analytical rigor rather than speculative trading and highlights the limitations of predicting highly volatile financial assets.

Business Context:
Bitcoin prices are highly volatile and influenced by market sentiment, liquidity, and macroeconomic factors. While precise price prediction is challenging, machine learning models can identify patterns, trends, and directional signals that support analytical decision-making and risk assessment.

Data Source:
Source: Yahoo Finance
Ticker: BTC-USD
Frequency: Daily
Period: 2016 – Present
Data is fetched programmatically using the yfinance library.

Methodology:
1. Data Collection
Historical OHLCV (Open, High, Low, Close, Volume) data retrieved via Yahoo Finance.
2. Exploratory Data Analysis
Long-term price trend visualization
Daily return and volatility analysis
Missing value and distribution checks
3. Feature Engineering
Financial and time-series features were engineered, including:
Lagged prices (1, 7, 30 days)
Moving averages (7, 14, 30 days)
Relative Strength Index (RSI)
MACD indicator
Volume-based features
4. Target Variable
Next-day closing price (shifted time series target)
5. Train-Test Split
Time-aware split to avoid data leakage
Training data: Before 2023
Test data: 2023 onwards
6. Modeling
Baseline: Linear Regression
Advanced: Random Forest Regressor
7. Evaluation Metrics
RMSE (Root Mean Squared Error)
MAE (Mean Absolute Error)
Visual comparison of actual vs predicted prices

Results:
Tree-based models outperformed linear models in capturing non-linear price behavior.
Lagged prices and moving averages were the most influential features.
Predictions tracked general trends but struggled with sharp market shocks, reflecting Bitcoin’s stochastic nature.

Key Insights:
Bitcoin price prediction is more effective for trend estimation than precise value forecasting.
Technical indicators improve predictive performance but do not eliminate volatility risk.
Time-series validation is critical to avoid misleading results.

Limitations:
The model does not account for news, sentiment, or macroeconomic variables.
Cryptocurrency markets are non-stationary and subject to regime shifts.
Predictions are for analytical purposes only and not financial advice.

Future Enhancements:
Directional (up/down) price prediction
Volatility forecasting
Sentiment analysis using news or social media data
Walk-forward validation and deep learning models (LSTM)

Technologies Used:
Python
Pandas, NumPy
Scikit-learn
Matplotlib, Seaborn
yfinance
ta (Technical Analysis library)

Disclaimer:
This project is intended for educational and analytical demonstration purposes only and does not constitute financial or investment advice.