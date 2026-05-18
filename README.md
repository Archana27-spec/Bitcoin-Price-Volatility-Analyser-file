# Bitcoin-Price-Volatility-Analyser-file
Bitcoin is a popular crypt currency known for its rapid price changes. This project explains volatility in simple and clear way.
 
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import yfinance as yf

# Step 1: Download Bitcoin data
btc = yf.download("BTC-USD", start="2022-01-01", end="2025-01-01")

# Step 2: Calculate daily returns
btc['Returns'] = btc['Adj Close'].pct_change()

# Step 3: Calculate rolling volatility (30-day window)
btc['Volatility'] = btc['Returns'].rolling(window=30).std() * np.sqrt(365)

# Step 4: Plot Bitcoin price
plt.figure(figsize=(12,6))
plt.plot(btc['Adj Close'], label='BTC Price')
plt.title('Bitcoin Price')
plt.legend()
plt.show()

# Step 5: Plot Volatility
plt.figure(figsize=(12,6))
plt.plot(btc['Volatility'], color='red', label='30-Day Volatility')
plt.title('Bitcoin Volatility (30-Day Rolling)')
plt.legend()
plt.show()

# Step 6: Print latest volatility
print("Latest Volatility:", btc['Volatility'].iloc[-1])