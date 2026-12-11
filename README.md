# AI Lead Capture & Onboarding (n8n + Gemini)

**TCO | AI Automation Support**

An n8n automation that turns every new website lead into a personalized welcome email, a saved CRM record and an instant alert, with no manual work.

## What it does

When a lead is sent to the webhook (for example from a website form):

1. The webhook receives the lead's **name, email, phone and message**.
2. An **AI agent (Google Gemini)** writes a short, personalized welcome email and rates the lead as **Hot, Warm or Cold**. Postgres memory lets it remember earlier messages from the same person.
3. A code step cleans the AI answer into neat fields.
4. **Airtable** saves the lead. If the email already exists, the record is updated instead of duplicated.
5. **Gmail** sends the welcome email to the lead.
6. **Telegram** alerts you instantly with the lead's details and score.

## Workflow overview

```
Webhook (POST)
     ↓
Edit Fields
     ↓
AI Agent  ←  Google Gemini Chat Model + Postgres Chat Memory
     ↓
Code in JavaScript
     ↓
Airtable (create or update a record)
     ↓
Gmail (send a message)
     ↓
Telegram (send a text message)
```

![Workflow screenshot](workflow.png)

## Nodes explained

| Node | Purpose |
|---|---|
| **Webhook** | Receives new leads through a POST request |
| **Edit Fields** | Picks out name, email, phone and message from the request |
| **AI Agent** | Writes the welcome email and scores the lead |
| **Google Gemini Chat Model** | The language model behind the agent |
| **Postgres Chat Memory** | Remembers past conversations per email address |
| **Code in JavaScript** | Parses the AI answer into clean fields |
| **Create or update a record** | Saves or updates the lead in Airtable (upsert by email) |
| **Send a message** | Emails the lead through Gmail |
| **Send a text message1** | Sends you a Telegram alert |

## Tools used

- [n8n](https://n8n.io) (hosted on Railway)
- Google Gemini API (free key from Google AI Studio)
- Postgres (chat memory)
- Airtable (lead database, free plan)
- Gmail
- Telegram Bot API

## Prerequisites

- A **Gemini API key** from [aistudio.google.com](https://aistudio.google.com)
- An **Airtable** base with a table named *Leads* and these fields:

| Name | Email | Phone | Message | Lead Score | Summary | Date | Status |
|---|---|---|---|---|---|---|---|

- A **Gmail** account connected through Google OAuth
- A **Telegram bot** created with @BotFather, plus your chat ID
- A **Postgres** database (optional, for memory)

## Setup

1. In n8n, create a new workflow and choose **Import from file**.
2. Select `ai-lead-capture-onboarding.json`.
3. Add credentials: Gemini, Postgres, Airtable, Gmail, Telegram.
4. Select your Airtable base and table in the Airtable node.
5. Enter your Telegram chat ID in the Telegram node.
6. Click **Execute workflow** and send a test lead (below).
7. When it works, **Publish** the workflow and use the production webhook URL.

## Test it

Send a POST request to your webhook URL:

```bash
curl -X POST "https://YOUR-N8N-URL/webhook-test/lead-capture" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Amina",
    "email": "amina@example.com",
    "phone": "+254700000000",
    "message": "I want to automate my customer replies on WhatsApp."
  }'
```

Expected result: a new Airtable row, a welcome email in the lead's inbox and a Telegram alert.

## Security notes

- Never commit API keys, tokens or credentials to GitHub. The exported JSON contains none.
- Do not share screenshots that show real leads' names, emails or phone numbers.
- Your webhook URL is public. For real use, add authentication (for example a header token) so only your form can call it.
- The AI is instructed never to invent prices or promises. Review its emails while you test.

## Limitations

- If the AI answer is not valid JSON, the code step falls back to a simple default email.
- Only one Airtable match field (Email) is used for updates.
- Memory needs a working Postgres connection.

## Future improvements

- Add webhook authentication
- Send hot leads to a WhatsApp or SMS alert
- Add a follow-up email after 3 days
- Build a daily lead summary report

## What I learned

- How to receive data with webhooks and shape it with Edit Fields
- How to get structured output from an AI agent
- How to connect Airtable, Gmail and Telegram in one workflow
