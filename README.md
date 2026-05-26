# WhatsApp & Telegram Bots

Production bot templates with real AI (Claude/GPT-4) — not hardcoded if/else scripts. Built for businesses that need to automate customer conversations at scale.

## Bots Included

### 1. Intelligent Customer Service Bot (Telegram)
- Handles free-text messages with Claude API
- Maintains conversation context across sessions
- Admin panel via Telegram commands
- Human handoff when confidence is low
- Full conversation logs to Google Sheets

### 2. WhatsApp Business FAQ Bot
- Connects to WhatsApp Business API via webhook
- AI understands intent, not just keywords
- Answers from your custom knowledge base (RAG)
- Escalates to human agent when needed
- Supports Spanish and English

### 3. Appointment & Order Bot
- Collects customer info through a natural conversation flow
- Books appointments or registers orders
- Sends confirmation via WhatsApp + updates a spreadsheet
- Works with any business type

## Tech Stack

```
Python 3.10+
pyTelegramBotAPI / telebot
Anthropic Claude API (claude-sonnet)
WhatsApp Business API (Meta)
n8n (webhook orchestration)
Google Sheets API (logging)
```

## Quick Start

```bash
git clone https://github.com/alejandrodcds/whatsapp-telegram-bots
cd whatsapp-telegram-bots
pip install -r requirements.txt
cp .env.example .env
# Fill in your tokens
python telegram_bot.py
```

## Environment Variables

```
TELEGRAM_BOT_TOKEN=
ANTHROPIC_API_KEY=
WHATSAPP_TOKEN=
WHATSAPP_PHONE_ID=
GOOGLE_SHEETS_ID=
```

## Pricing & Custom Development

- **Basic bot** (FAQ + commands): from $75
- **AI-powered bot** (Claude integration): from $150
- **Full system** (WhatsApp + Telegram + CRM): from $300
- **Monthly maintenance**: $150/month

[Hire me on Upwork](https://www.upwork.com/freelancers/~01199cbe40b09fa68e)

## License

MIT
