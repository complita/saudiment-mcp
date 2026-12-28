# Saudiment MCP server

Plan a company formation in Saudi Arabia from your AI assistant: find the official business activity, walk your situation question by question, get the dated price in SAR and see every step. Saudiment organises your file; your licensed Saudi law firm files with the authorities.

One server works in every assistant that speaks the Model Context Protocol (MCP). No account, no API key and no sign-in are needed:

```
https://saudiment.com/mcp/public
```

## Set it up

### Claude (web, desktop and mobile)

Settings → Connectors → Add custom connector. Name it `Saudiment` and paste the URL above.

### Claude Code

Install the plugin. It adds the server and the skill `/saudiment:start-saudi-company`:

```
/plugin install saudiment --marketplace complita/saudiment-mcp
```

On Claude Code before 2.1.275, add the marketplace first:

```
/plugin marketplace add complita/saudiment-mcp
/plugin install saudiment@saudiment
```

Or add only the server: `claude mcp add --transport http saudiment https://saudiment.com/mcp/public`

### ChatGPT

Turn on developer mode in the settings, then add a connector with the URL above and no authentication.

### Gemini CLI

```
gemini extensions install https://github.com/complita/saudiment-mcp
```

### Cursor

In `.cursor/mcp.json`:

```json
{ "mcpServers": { "saudiment": { "url": "https://saudiment.com/mcp/public" } } }
```

### VS Code

In `.vscode/mcp.json`:

```json
{ "servers": { "saudiment": { "type": "http", "url": "https://saudiment.com/mcp/public" } } }
```

### Other assistants

Any client with Streamable HTTP transport works with the URL above.

## Try it

*"I want to open an IT consulting company in Saudi Arabia. What does it cost?"*

*"I live in Riyadh with Premium Residency. Which route fits me and what are the steps?"*

## Tools

| Tool | What it does |
| --- | --- |
| `search_business_activities` | Finds the six-digit Saudi business activity code (ISIC4) from plain words, in English or Arabic |
| `plan_company_formation` | Asks the same questions as the onboarding on saudiment.com, one at a time, and returns the ownership route |
| `get_price_quote` | Basic and Premium package in SAR from the published price book, with the 20/40/40 installments |
| `explain_formation_steps` | Every step of the formation and who does it: you, your law firm or the authority |
| `search_founder_guides` | Saudiment's sourced guides on MISA, the commercial registration, costs, Saudization, ZATCA and Premium Residency |
| `get_consultation_link` | Book a free call with the team |

All tools are read-only. They ask for no name, email, passport or payment detail. Passports, payment and signatures happen on [saudiment.com](https://saudiment.com). See the [privacy policy](https://saudiment.com/en/privacy).

This is planning information, not legal advice.

## What is in this repository

| Path | For |
| --- | --- |
| `.claude-plugin/marketplace.json`, `plugins/saudiment/` | Claude Code plugin with the server and the planning skill |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |

The server itself runs on saudiment.com. This repository holds only the client setup.

## Support

setup@saudiment.com · [saudiment.com](https://saudiment.com)
