# Demo 1 — Support Bot with RAG

An n8n workflow that powers a customer-support chatbot which answers **only** from your own knowledge base (FAQ / PDF / docs) and **escalates to a human** when it doesn't know the answer.

This is a portfolio demo. It is built to be safe to share publicly — all credentials are placeholders.

## What it does

1. **Chat Trigger** — the customer chat entry point (no credential needed).
2. **AI Agent (RAG core)** — answers strictly from a **Supabase Vector Store** retriever. The system prompt forbids guessing and emits `[ESCALATE]` when the answer is not in the knowledge base.
3. **IF Escalate?** — branches on the `[ESCALATE]` flag:
   - **TRUE** → Telegram alert to a human agent.
   - **FALSE** → logs the dialogue to Postgres.

```
Chat Trigger → AI Agent (OpenAI chat + embeddings + Supabase retriever)
                     │
              IF [ESCALATE]?
              ├── TRUE  → Telegram: notify human
              └── FALSE → Postgres: log dialogue
```

## Stack

- **n8n** (workflow automation)
- **OpenAI** — chat model + embeddings
- **Supabase** — pgvector vector store (knowledge base)
- **Telegram** — human escalation channel
- **Postgres** — dialogue logging

## Setup

1. Import `workflow.json` into your n8n instance (**Workflows → Import from File**).
2. Create and connect your own credentials:
   - OpenAI (chat model + embeddings)
   - Supabase (vector store)
   - Telegram (bot token)
   - Postgres (connection)
3. Every credential id in `workflow.json` is a placeholder (`REPLACE_WITH_YOUR_CREDENTIAL_ID`) — re-select your own credentials in each node.
4. Replace `YOUR_TELEGRAM_CHAT_ID` with the chat id that should receive escalations.
5. Load your knowledge base into the Supabase vector store, then run the chat.

## Security notes

- No secrets are committed to this repo. Credential ids are placeholders and the raw API keys live only inside your n8n instance (encrypted).
- For demos, use a **throwaway OpenAI key with a hard spending limit**, and revoke it after recording.
- Never give a client a login to your n8n instance — share a video / screenshots instead.

## License

MIT
