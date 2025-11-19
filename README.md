# ChatGPT_Trading_Bot

This is the code for the "ChatGPT Trading Bot" Video by Siraj Raval on Youtube


## Overview

This is the code for this video on Youtube by Siraj Raval on building a ChatGPT trading bot. First, a disclaimer - Do NOT invest any money in any type of trading bot or algorithmic engine that you are not willing to lose. I gave this trading bot $2000 because I was willing to lose $2000 to make a great video for my AI Wizards out there. The entire codebase is contained in a single iPython notebook file, first published by the FinRL team as an example. Inside the notebook, 5 steps are performed.

1. Pull 30 days of trading data for (Insert your stock or crypto) with Yahoo Finance Downloader API
2. Create a simulated trading environment using real trading data with FinRL
3. Train an neural network to predict that Stock Price using reinforcement learning inside this simulation with FinRL
4. Once trained, backtest the predictions on the past 30 days data to compute potential returns with FinRL
5. If the expectd returns are above a certain threshold, buy, else hold. If they're below a certain threshold, sell. (using Alpaca API)

In order to have this Colab run automatically once a day, we can deploy it to a hosting platform like Vercel with a seperate file that repeatedly executes it. 

![alt text](https://i.ibb.co/4KJx9y0/Screen-Shot-2023-01-13-at-10-04-39-AM.png)


## Dependencies 

- [Python 3.7](https://www.python.org/downloads/)
- [Alpaca SDK](https://alpaca.markets/)
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL)
- [Vercel](https://vercel.com)
- [Firebase Template](https://github.com/llSourcell/firebase_react_startup_template) *optional*

## Setup Instructions

1. Download the iPython notebook in this repository and upload it to [Colab](colab.research.google.com) to try it out.
2. Setup a simple [flask](https://flask.palletsprojects.com/en/1.1.x/quickstart/) app.
3. To set up a cron job for a Flask app deployed on Vercel that executes a Google Colab notebook at a given link every hour, you can use the built-in Vercel cron feature. Here are the steps to follow:
4. In your Flask app, import the necessary modules to run the Colab notebook, such as gdown or pyngrok
5. Create a new endpoint in your Flask app that triggers the execution of the Colab notebook, using the link to the notebook file.
6. Go to the Vercel project settings for your app and navigate to the "Cron" tab.
7. Create a new cron job that runs every hour by adding the endpoint you created in step 2 to the "Cron Job" field and select the frequency you want to run the job.

Here is a sample code snippet for step 2:

```python

from flask import Flask, jsonify
import gdown
app = Flask(__name__)

@app.route('/run-colab')
def run_colab():
    gdown.download('https://drive.google.com/file/d/<colab_notebook_id>', 'colab.ipynb', quiet=False)
    return jsonify(message='colab notebook ran successfully')

```

## Security Warnings & Safe Usage Guide

### Critical Security Issues

**This notebook contains hardcoded API credentials that must be addressed before use.**

#### 1. Exposed API Credentials (CRITICAL)

The notebook contains multiple Alpaca API key/secret pairs in plain text. These credentials are compromised and should **never be used**. Look for code like:

```python
trading_client = TradingClient('AKBX22ZJIYXAAD7YPOB0', 'secret_key_here', paper=False)
```

#### 2. Live Trading Enabled (CRITICAL)

Some cells have `paper=False` which enables **real money trading**. Running these cells will execute actual market orders.

#### 3. No Trading Safeguards

The code lacks:
- Position size limits
- Maximum loss limits
- Circuit breakers
- Manual approval gates
- Trade logging

---

### Before Running This Notebook

#### Step 1: Remove Existing Credentials

Search the notebook for all instances of:
- `TradingClient(`
- `StockDataStream(`

Remove or replace all hardcoded API keys.

#### Step 2: Set Up Proper Credential Management

Create a `.env` file (add to `.gitignore`):

```bash
ALPACA_API_KEY=your_api_key_here
ALPACA_SECRET_KEY=your_secret_key_here
```

Update the notebook to use environment variables:

```python
import os
from dotenv import load_dotenv

load_dotenv()

trading_client = TradingClient(
    os.getenv('ALPACA_API_KEY'),
    os.getenv('ALPACA_SECRET_KEY'),
    paper=True  # Always start with paper trading
)
```

#### Step 3: Use Paper Trading First

Always set `paper=True` until you have:
- Thoroughly tested the strategy
- Validated backtesting results
- Implemented proper risk management
- Understood all potential failure modes

#### Step 4: Review Before Executing

**Do not use "Run All"**. Review each cell individually, especially:
- Cells that install packages
- Cells that create trading clients
- Cells that submit orders

---

### Known Risks

| Risk | Severity | Description |
|------|----------|-------------|
| Financial Loss | CRITICAL | Real trading without safeguards can result in significant losses |
| Credential Theft | CRITICAL | Hardcoded keys can be stolen from git history |
| API Rate Limits | MEDIUM | Yahoo Finance limits: 2,000 requests/hour |
| Model Overfitting | MEDIUM | DRL models may not generalize to live markets |
| Execution Slippage | MEDIUM | Market orders may execute at unexpected prices |

---

### Recommended Safeguards

Before enabling live trading, implement:

```python
# Example safeguards
MAX_POSITION_SIZE = 10  # Maximum shares per order
MAX_DAILY_LOSS = 100    # Stop trading after $100 loss
REQUIRE_CONFIRMATION = True  # Manual approval for orders

def safe_submit_order(client, order_data):
    if order_data.qty > MAX_POSITION_SIZE:
        raise ValueError(f"Order size {order_data.qty} exceeds limit {MAX_POSITION_SIZE}")

    if REQUIRE_CONFIRMATION:
        confirm = input(f"Submit {order_data.side} order for {order_data.qty} {order_data.symbol}? (yes/no): ")
        if confirm.lower() != 'yes':
            print("Order cancelled")
            return None

    return client.submit_order(order_data=order_data)
```

---

### System Requirements

- **Python**: 3.7+
- **RAM**: 8GB minimum (16GB recommended for model training)
- **Storage**: 2GB for dependencies and model checkpoints
- **GPU**: Optional, but speeds up DRL training significantly

### Dependencies

Install required packages:

```bash
pip install python-dotenv alpaca-trade-api pandas numpy matplotlib
pip install git+https://github.com/AI4Finance-LLC/FinRL-Library.git
```

---

### Disclaimer

**USE AT YOUR OWN RISK.** This code is for educational purposes only. The authors are not responsible for any financial losses incurred from using this software. Never invest money you cannot afford to lose. Always test with paper trading before using real funds.

---

## Credits & More Resources

Credits for the notebook go to the AI4FinanceFoundation, and for the API go to Alpaca.
