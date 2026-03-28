# Binance Futures Testnet Trading Bot

## Setup

1. Clone the repository
2. Install dependencies:
   pip install -r requirements.txt

3. Add API keys to `.env`

## Run

### Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.01

### Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.01 --price 60000

## Features
- Market & Limit orders
- BUY / SELL support
- CLI-based input
- Logging to bot.log
- Error handling