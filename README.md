# akta.pro MCP Server

**Private company data, news, and signals API for AI agents**

akta.pro MCP gives AI agents structured access to public and private company data, entity-resolved news, targeted list generation, and alternative signals. Resolve companies, retrieve rich or concise profiles, monitor real-time and historical news, build company lists, and surface headcount, web traffic, hiring, social, employee-review, and product-review signals. Tools return synchronously through deterministic schemas with source attribution.

- **Server URL:** `https://mcp.akta.pro/mcp`
- **Website:** [https://akta.pro](https://akta.pro) · **Docs:** [https://docs.akta.pro](https://docs.akta.pro)
- **Transport:** HTTP (Streamable HTTP / SSE-compatible), remote server with no local install
- **Auth:** Claude Web/Desktop: native connector authentication. ChatGPT web: OAuth. API-key clients: x-api-key header.

---

## Overview

akta.pro MCP connects Claude, ChatGPT, Cursor, VS Code, Claude Code, and other MCP clients to private company data and real-time news signals. Data on 20M+ entity-resolved companies with 74 data points each, and news monitoring for any company, industry or topic across 77 event types, pay-as-you-go.

Point Claude, ChatGPT, Cursor, VS Code, or Claude Code at `https://mcp.akta.pro/mcp` and your agent can:

- **Resolve** any company by name, website, or UUID.
- **Entity resolution**: company data and news link to one stable company ID, so the outputs join cleanly.
- **Enrich** private companies with structured data: firmographics, business model, product offering, management, financials, technology stack, industry codes, and funding & M&A data.
- **Monitor** company, industry, or open-ended topic news in real time with AI summaries, sentiment scores, classification across 77 event types, and source metadata. News is enriched with entity resolution, de-duplication, and named-entity extraction.
- **Surface alternative signals**: headcount trends, website traffic, employee reviews, product reviews, live job posts, and company social posts.

All tools are synchronous: data is returned immediately, with no polling. Responses use deterministic schemas, compact payloads, and ship with source attribution so every claim is verifiable. `company_data` is billed per section, so agents only pay for what they ask for. Free resolve-first tools (`company_search`, `industry_search`, `account_status`, `news_types`, `list_filters`, `get_filter_values`) cost 0 credits.

SOC 2 Type II certified, ISO 27001 compliant, end-to-end encrypted, and no customer data is used to train AI models.

## Data coverage

- 20M+ globally entity-resolved private companies with 74 structured data points each, and news monitoring for any company, industry or topic across 77 event types
- 40+ filters to search and build company lists
- News enriched with entity resolution, de-duplication, AI summaries, sentiment, event classification, and source metadata
- Industry classifications supported: NAICS, SIC, IPTC, IAB
- Location fields normalized to country codes

## Tools

All tools are synchronous (data returned immediately, no polling). `company_data` returns Markdown; every other tool returns JSON.

### Free resolve-first tools

| Tool | Description |
| --- | --- |
| `company_search` | Resolve a company name or website to akta.pro identifiers |
| `industry_search` | Resolve free-text industry or topic language to ranked industry codes |
| `account_status` | Return plan tier and remaining credit balance |
| `news_types` | Return the event-type taxonomy used to filter news_signals |
| `list_filters` | List available fields for `generate_company_list`, grouped by category |
| `get_filter_values` | Return allowed values for one or more list-generation filters, used to build a valid filters payload |

### Company data

| Tool | Description |
| --- | --- |
| `company_data` | Rich structured company profile as Markdown. Sections selected explicitly and billed per section. `funding_detail` and `mna_and_investment` require a Starter, Build, Growth, or Enterprise plan. On Pay-as-you-go these sections are left out of the response. If they are the only sections requested, nothing is returned and the response explains why. |
| `company_data_concise` | Condensed company overview in JSON. Flat rate, no section selection. |

### News

| Tool | Description |
| --- | --- |
| `news_signals` | Discover news filtered by company, industry, query, title, sentiment, event type, date, and other supported fields. Returns summaries and metadata, not full article body. Non-Enterprise plans are limited to a 6-month lookback. |
| `news_detail` | Full article body for article IDs returned by news_signals (max 10 per call). |

### List generation

| Tool | Description |
| --- | --- |
| `generate_company_list` | Build a targeted company list from 40+ structured filters or a natural-language query, with optional per-company enrichment. On Pay-as-you-go, lists are capped at 50 companies per request and enrichment is not supported. |

### Alternative signals

| Tool | Description |
| --- | --- |
| `headcount_trends` | Employee-count trends and functional breakdown. |
| `website_traffic` | Traffic and engagement estimates. |
| `employee_reviews` | Overall, dimension-level, and individual employee-review signals. |
| `product_reviews` | Product catalog and product-review signals. |
| `job_posts` | Live job-posting and hiring signals. |
| `social_posts` | Company social posts and engagement metadata. |

## Install

**Server URL for every client:** `https://mcp.akta.pro/mcp`

### Claude (Web / Desktop)

1. Settings (or Customize) → Connectors → Add Connectors
2. Name: `akta-pro` · Server URL: `https://mcp.akta.pro/mcp`
3. Click Add, then complete the authentication.

### ChatGPT

1. Settings → Plugins → Developer Mode → enable.
2. Settings → Plugins → Browse Plugins → +.
3. Name `akta-pro`, paste `https://mcp.akta.pro/mcp`, authentication = OAuth.
4. Create and complete OAuth.

### Claude Code
```bash
claude mcp add --transport http akta-pro https://mcp.akta.pro/mcp \
--header "x-api-key: <YOUR_API_KEY>"
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "akta-pro": {
      "url": "https://mcp.akta.pro/mcp",
      "headers": { "x-api-key": "YOUR_AKTA_API_KEY" }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "akta-api-key",
      "description": "akta.pro API key",
      "password": true
    }
  ],
  "servers": {
    "akta-pro": {
      "type": "http",
      "url": "https://mcp.akta.pro/mcp",
      "headers": { "x-api-key": "${input:akta-api-key}" }
    }
  }
}
```

### OpenCode (`opencode.json`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "akta-pro": {
      "type": "remote",
      "url": "https://mcp.akta.pro/mcp",
      "enabled": true,
      "oauth": false,
      "headers": { "x-api-key": "{env:AKTA_API_KEY}" }
    }
  }
}
```

## Authentication

- **Native connector auth:** Claude Web/Desktop (no API key required).
- **OAuth:** ChatGPT.
- **`x-api-key` header:** Cursor, VS Code, Claude Code, OpenCode.
  - API key signup: [https://playground.akta.pro/signup](https://playground.akta.pro/signup)
  - API key management: [https://playground.akta.pro/dashboard/manage/api-keys](https://playground.akta.pro/dashboard/manage/api-keys)

## Pricing

Plans: Pay-as-you-go (50 free credits every month, then top up as needed), Starter, Build, Growth and Enterprise. Plan-gated sections and caps are noted on each tool above.

- Credit costs: [docs.akta.pro/getting-started/pricing](https://docs.akta.pro/getting-started/pricing) · MCP credits: [docs.akta.pro/docs/developer-tools/mcp/credits](https://docs.akta.pro/docs/developer-tools/mcp/credits)
- Rate limits by plan: [docs.akta.pro/getting-started/rate-limits](https://docs.akta.pro/getting-started/rate-limits)
- Plans: [akta.pro/pricing](https://akta.pro/pricing)

## Compliance & trust

- SOC 2 Type II certified
- ISO 27001 compliant
- End-to-end encrypted in transit and at rest
- No customer data is used to train AI models
- OpenAPI spec: [https://docs.akta.pro/openapi.json](https://docs.akta.pro/openapi.json)
- LLM-friendly docs: [https://docs.akta.pro/llms.txt](https://docs.akta.pro/llms.txt) · [https://docs.akta.pro/llms-full.txt](https://docs.akta.pro/llms-full.txt)

## Links

- Website: [https://akta.pro](https://akta.pro)
- Documentation: [https://docs.akta.pro](https://docs.akta.pro)
- Pricing: [https://akta.pro/pricing](https://akta.pro/pricing)
- Changelog: [https://docs.akta.pro/changelog](https://docs.akta.pro/changelog)
- Contact / Sales: [https://docs.akta.pro/contact](https://docs.akta.pro/contact)
- LinkedIn: [https://www.linkedin.com/company/akta-pro](https://www.linkedin.com/company/akta-pro)
- X / Twitter: [https://x.com/akta_pro](https://x.com/akta_pro)

---

© 2026 Wokelo AI. All Rights Reserved. Commercial (proprietary). Free tier via pay-as-you-go credits.
