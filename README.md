# Lead Qualification Bot

Sorts sales leads into HOT, WARM or COLD, explains the reason and drafts a follow-up email.

A learning project from June 2026, built with AI assistance.

## What it does

- Board view by status, and batch scoring for new leads.
- Charts, email templates and CSV export.
- Without an API key it uses a simple rule-based score instead.

## Good to know

The leads come from a data generator. They are not real customers.

## Run it

The AI features need a free [Groq](https://console.groq.com) API key in `GROQ_API_KEY`.

```bash
git clone https://github.com/qurrrrsebastian-prog/lead-qualification-bot.git
cd lead-qualification-bot
pip install -r requirements.txt
export GROQ_API_KEY="your_key"   # PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```

## Built with

Python, Streamlit, Groq (Llama 3.3 70B), LangChain, SQLite, Plotly

MIT License · [Avatar Putra Sigit](https://github.com/qurrrrsebastian-prog)
