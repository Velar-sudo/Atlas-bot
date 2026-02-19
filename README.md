# 🤖 Atlas Bot — Telegram AI Assistant
AI assistant inside Telegram powered by OpenAI + n8n.

Atlas is a conversational assistant that lives entirely in a Telegram chat.  
No website. No frontend. Just message the bot and it responds instantly.

Built using:
- 🧠 OpenAI GPT-4.1 Mini
- 🔗 n8n workflow automation
- 💬 Telegram Bot API
- 🧾 Short-term conversational memory

---

## ✨ Features

- 💬 Natural multi-turn conversations
- 🧠 Remembers last 15 messages (context aware replies)
- 🎭 Adapts tone to the user automatically
- 🧾 Clean Markdown formatted responses
- ⚡ Runs fully inside Telegram
- 🛠️ Easily customizable personality

---

## 🏗️ How It Works

User → Telegram → n8n → AI Agent → OpenAI → Memory → Reply


1. You send a message to the bot
2. Telegram triggers the n8n workflow
3. The AI agent reads conversation history
4. OpenAI generates a response
5. The reply is stored in memory
6. Bot sends message back to Telegram

---

## 🚀 Quick Setup (5 Minutes)

### 1️⃣ Create Telegram Bot
1. Open Telegram
2. Search **@BotFather**
3. Send: /newbot

4. Give it a name  
Example: `Atlas`

5. Give it a username (must end with `bot`)  
Example: `atlas_helper_bot`

6. Copy the token you receive: 123456789:AAExampleTokenHere

---

### 2️⃣ Add Credentials in n8n

Open n8n → **Credentials**

#### Telegram
- Click **New Credential**
- Select **Telegram Bot API**
- Paste the bot token
- Save

#### OpenAI
- Create another credential
- Select **OpenAI API**
- Paste your API key
- Save

---

### 3️⃣ Import the Workflow

1. Go to **Workflows**
2. Click **Import from File**
3. Upload `atlas-workflow.json`
4. Open nodes showing ⚠️
5. Select your credentials in dropdown
6. Save workflow

---

### 4️⃣ Activate the Bot
Toggle **Active** in the top-right corner.

Now open Telegram and message your bot 💬

---

## 🧠 Memory Behavior

Atlas remembers the last **15 messages** in a conversation.

By default:
- Memory is shared per workflow

To enable per-user memory:

Go to **Simple Memory Node → Session Key** and set: {{ $('Telegram Trigger').item.json.message.chat.id }}

You should receive a reply instantly.

---

## 🛠️ Troubleshooting

| Problem | Cause | Solution |
|------|------|------|
| Bot not replying | Workflow inactive | Activate workflow |
| Invalid credentials | Wrong API keys | Re-add credentials |
| Replies ignore context | Memory misconfigured | Check session key |
| Replies cut off | Token limit | Reduce memory or upgrade model |
| Works locally but not remotely | No public URL | Use n8n cloud or tunnel |

---

## 🔮 Future Ideas

- 🎙️ Voice message support
- 🌍 Auto language detection
- 📚 Knowledge base integration
- 🧮 Tool usage (calculator, search, weather)
- 👥 Per-user persistent memory
- 🗂️ Conversation logging database

---
🧩 Built with ❤️ by Velar-sudo using n8n

**Author:** Velar-sudo
**Version:** 1.0
**Created with:** n8n local instance
