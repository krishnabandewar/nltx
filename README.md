# NLTX — Natural Language Transaction Exchange ⬡

NLTX is a next-generation "Generative Payment" platform that allows users to manage and execute multi-chain crypto transactions using Natural Language.

## 🚀 Vision
To abstract away the complexity of Web3 (networks, gas, contract addresses) and replace it with a simple, intent-based conversational interface.

---

## 🛠 Project Structure
- **/nltx-backend**: FastAPI server, SQLAlchemy DB, NLP Engine (GPT-4o), Blockchain Service (Web3.py), and Bot handlers.
- **/nltx-app**: Vanilla JS + CSS Frontend. Modern, glassmorphic design inspired by premium fintech apps.

---

## 🏗 Setup & Installation

### 1. Backend (FastAPI)
- **Environment**: Python 3.10+
- **Commands**:
  ```bash
  cd nltx-backend
  pip install -r requirements.txt
  python run.py
  ```
  With `TELEGRAM_BOT_TOKEN` set in `.env`, the Telegram bot starts automatically. Use `python run.py --no-telegram` for API-only, or `python run.py --discord` to also run the optional Discord bot.
- **Port**: Runs on `http://localhost:8000`
- **Features**: 
  - Autonomous Scheduler (monitoring every 60s)
  - Security Engine (2FA + Fraud Detection)
  - **Telegram bot** (primary, free Bot API) + optional Discord / WhatsApp

### 2. Frontend (Web App)
- **Environment**: Modern Browser
- **Commands**:
  - Open `nltx-app/index.html` via Live Server or any static host.
- **Port**: Recommend port `8080` (linked in bots)
- **Features**:
  - Full NLP Chat interface
  - Portfolio Analytics
  - Settings (2FA, Platform Linking, Spending Limits)

---

## 🤖 Messaging (Telegram first)

### Telegram (recommended — free)
- Create a bot with [@BotFather](https://t.me/BotFather), set `TELEGRAM_BOT_TOKEN` and optional `TELEGRAM_BOT_USERNAME` in `.env`.
- **Linking**: Settings → Platforms → Connect Telegram, then open the deep link or send `/start NLTX-…` to your bot.
- **Usage**: Natural language in chat, e.g. `Send 50 USDT to priya`, plus `/undo` within the undo window.

### Discord (optional)
- Configure `DISCORD_BOT_TOKEN`, run `python run.py --discord`. Link with your `NLTX-…` code via bot mention + code.

### WhatsApp (optional)
- Set `WHATSAPP_WEBHOOK_ENABLED=true` in `.env` after Meta Business API setup. Webhook routes mount only when enabled.

Public config for the web app: `GET /api/meta/messaging`.

---

## 🔒 Security Features (MPC Optimized)
- **Spending Limits**: Set daily/weekly/monthly caps to prevent drainage.
- **Fraud Detection**: Flagging large or unusual transfers.
- **2FA Challenge**: Required for high-value transactions (> $500).
- **30s Undo Window**: Every transaction has a "safety net" where users can cancel before it's mined.

---

## 📡 Key API Endpoints
- `POST /api/nlp/execute`: The core NLP execution engine.
- `GET /api/wallet/balances`: Multi-chain portfolio aggregation.
- `POST /api/transactions/send`: Secure transaction submission.
- `POST /api/users/platform/link-code`: Generate bot pairing codes.

---

**Built for the future of decentralized finance.**
© 2026 NLTX Team.
