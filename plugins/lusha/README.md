# Lusha

Find and enrich B2B contacts and companies with verified emails, direct dials, mobile numbers, and real-time buying signals from Lusha — straight from inside Codex.

Lusha is the B2B data layer behind 300M+ verified contacts, used for sales intelligence, prospecting, data enrichment, and lead enrichment across sales, marketing, and RevOps workflows. Backed by GDPR, CCPA, SOC 2 Type II, and ISO 27701 compliance.

## Skills

Skills are contextual and auto-loaded based on your conversation. When a request matches a skill's triggers, Codex loads it and chains the relevant Lusha MCP tools into a complete workflow. Every output surfaces verified phone numbers prominently — direct lines and mobile numbers are first-class outputs.

| Skill | Useful for |
|-------|------------|
| `enrich-contact` | Look up any person and get their verified direct and mobile phone numbers, email, and company context |
| `prospect` | Describe your ICP in plain English — get a filtered, enriched lead list with phone numbers revealed |
| `signal-prospect` | Start from a buying signal (funding, hiring surge, job change) and get the right decision makers' phones |
| `lookalike-prospect` | Give Lusha 5+ reference companies or contacts — get a matched list enriched with phone numbers |

## MCP Server

This plugin includes the official Lusha MCP server for authenticated access to live Lusha data:

| Server | Purpose |
|--------|---------|
| `lusha` | B2B contact and company search, enrichment (verified emails, direct dials, mobile numbers), buying signals, and lookalike discovery |

## Authentication

The Lusha MCP server uses OAuth. The first time you invoke a Lusha skill or tool, you'll be prompted to sign in with your Lusha account. Subsequent calls reuse the authenticated session. A Lusha account with API access is required.

## Example prompts

- "Find 10 VPs of RevOps at Series B SaaS companies in NYC"
- "Get the verified work email and mobile number for the Head of Marketing at Notion"
- "Show me the buying signals from the last 90 days for these 15 accounts"
- "Find 20 companies that look like these 5 customers"

## Resources

- [Lusha](https://www.lusha.com)
- [Lusha API documentation](https://docs.lusha.com)
