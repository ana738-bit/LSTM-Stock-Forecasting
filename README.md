# Financial Time Series Forecasting
## Hybrid LSTM + Sentiment Analysis Approach

### Project Overview
Built a hybrid deep learning system using stacked LSTM 
networks and Alpha Vantage NLP sentiment API to forecast 
AAPL stock prices and generate portfolio recommendations.

### Results
- MAPE : 3.56% (Very Good)
- MAE  : $9.43
- RMSE : $10.92
- Generated 84 BUY/SELL/HOLD signals with 70% confidence

### Tech Stack
- Python, TensorFlow/Keras, Pandas, NumPy
- yfinance, Alpha Vantage API
- Scikit-learn, Matplotlib, Seaborn
- Google Colab

### Project Structure
- Stage 1 : Data Ingestion (yfinance)
- Stage 2 : Sentiment Analysis (Alpha Vantage)
- Stage 3 : Feature Engineering (RSI, MACD, MA)
- Stage 4 : LSTM Model Training
- Stage 5 : Portfolio Recommendation Engine
- Stage 6 : Conclusion & Future Work
