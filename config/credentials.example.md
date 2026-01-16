# Credentials Configuration Template

This project requires the following credentials to be configured in n8n.

## LLM Provider (OpenRouter or equivalent)
- API Key: `OPENROUTER_API_KEY`
- Model: e.g. `gpt-4.1-mini`, `claude`, `gemini`

## Apify
- API Token: `APIFY_API_TOKEN`
- Used for Upwork job scraping

## Airtable
- API Token: `AIRTABLE_API_TOKEN`
- Base: User-created base
- Table: User-created table

## Email / Slack Alerts
- SMTP or Slack webhook credentials
- Google OAuth provider 
- Used to notify high-priority jobs (score > 7)

## Notes
All credentials should be added via:
n8n → Credentials → Create New
