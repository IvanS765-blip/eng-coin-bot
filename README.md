ENG Coin Bot - Starter Pack
===========================

What's included:
- eng_bot_payments.py : main bot code (uses SQLite for persistence)
- requirements.txt
- start.sh

Quick start (local):
1. Install dependencies:
   pip install -r requirements.txt
2. Set environment variables (Linux/Mac example):
   export TOKEN='your_telegram_bot_token'
   export PAYMENT_PROVIDER_TOKEN='your_payment_provider_token'
   export COIN_PRICE_USD='0.01'
3. Run:
   bash start.sh

Deploy on Render.com:
- Create new Web Service, connect your GitHub repo.
- Build Command: pip install -r requirements.txt
- Start Command: bash start.sh
- Set environment variables in Render dashboard (TOKEN, PAYMENT_PROVIDER_TOKEN, COIN_PRICE_USD)

Notes:
- Withdrawals are recorded and require manual processing to send TON tokens.
- For production token transfers integrate a custody/Tonwallet solution with secure keys.
