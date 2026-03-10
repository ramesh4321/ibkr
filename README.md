# 📡 MarketPulse + IBKR — Streamlit Dashboard

**TradingView Signals + Interactive Brokers Auto Trader**

A real-time market dashboard that reads TradingView technical signals and automatically executes Buy/Sell orders through Interactive Brokers.

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io)

---

## 🖥️ Live Demo

Open the app → signals run in **demo mode** (simulated data).  
Connect your IB Gateway locally for **real trading**.

---

## 🚀 Run Locally

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/marketpulse-ibkr.git
cd marketpulse-ibkr

# 2. Install
pip install -r requirements.txt

# 3. Run
streamlit run app.py
```

Open browser at **http://localhost:8501**

---

## ☁️ Deploy to Streamlit Cloud (Free)

1. Push this repo to GitHub
2. Go to **[share.streamlit.io](https://share.streamlit.io)**
3. Click **New app** → select your repo → `app.py`
4. Click **Deploy** ✅

> **Note:** IB Gateway runs on your local machine, so auto-trading only works when running locally. The cloud version shows live TradingView signals in demo/read-only mode.

---

## 🏦 Interactive Brokers Setup

1. Download **TWS** or **IB Gateway** from [interactivebrokers.com](https://www.interactivebrokers.com)
2. Login to your account
3. Go to: `Edit → Global Configuration → API → Settings`
   - ✅ Enable ActiveX and Socket Clients
   - Socket port: `7497` (paper) or `7496` (live)
   - ✅ Uncheck Read-Only API
4. In the app sidebar: enter Host `127.0.0.1`, Port `7497`, click **Connect**

---

## 📊 Features

| Feature | Description |
|---|---|
| 📡 Live Signals | TradingView Buy/Sell/Neutral for 12 symbols |
| 🤖 Auto Trading | Executes bracket orders on signal change |
| 🛡️ Risk Management | Stop loss, take profit, daily loss limit |
| 🔒 Position Tracking | Live P&L for all open positions |
| 📋 Trade History | Full log with export to CSV |
| ⚙️ Configurable | All settings in the sidebar |
| 🎨 Dark UI | Professional trading terminal look |

---

## 🛡️ Risk Management

| Setting | Default | Description |
|---|---|---|
| Max Position | $1,000 | Max $ per trade |
| Stop Loss | 2% | Auto exit below entry |
| Take Profit | 4% | Auto exit above entry |
| Max Daily Loss | $500 | Halts trading if hit |
| Max Positions | 5 | Max simultaneous trades |
| RSI Filter | ≤ 65 | Skip overbought buys |

---

## 📦 Assets Supported

| Type | Symbols |
|---|---|
| Stocks | AAPL, MSFT, NVDA, TSLA, AMZN, GOOGL |
| Crypto | BTC, ETH, SOL |
| Forex | EUR/USD, GBP/USD |
| ETF | SPY |

---

## ⚠️ Disclaimer

This software is for **educational purposes only**. Always start with **Paper Trading** mode. Trading involves significant risk of loss. The authors are not responsible for financial losses.

---

## 📄 License

MIT License — free to use and modify.
