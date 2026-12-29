# Stock Alert

Watches Tesla (TSLA) stock. If the closing price moved more than 4% between the last two trading days, it sends up to three related news headlines by SMS.

Uses [Alpha Vantage](https://www.alphavantage.co/) for prices, [NewsAPI](https://newsapi.org/) for news and [Twilio](https://www.twilio.com/) for messages.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set these environment variables:

```bash
export STOCK_api_key="..."
export NEWS_api_key="..."
export account_sid="..."
export auth_token="..."
export TWILIO_FROM="+1..."
export ALERT_TO="+27..."
```

## Run

```bash
python main.py
```
