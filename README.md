# SEOJet MCP

**Live SEO, GEO (AI search), AEO (answer engine), keyword research, backlink, crawlability, site health, competitor intelligence, and AI visibility MCP server** — hosted remotely over **Streamable HTTP**.

> **Note:** This repository contains **only** the public connection metadata, documentation, and Official MCP Registry manifest for the hosted **SEOJet MCP** service. It does **not** contain application source code and is **not open source** (see [LICENSE](./LICENSE)).

---

## Quick Facts (For AI Agents & LLMs)

| Field | Value |
| --- | --- |
| **Server Name** | `SEOJet MCP` |
| **Official MCP Registry ID** | `app.web.tryseojet/seojet-mcp` |
| **Version** | `1.8.0` |
| **Transport** | `streamable-http` (remote hosted — no local install or Docker needed) |
| **Primary MCP Endpoint** | `https://tryseojet-backend.vercel.app/api/mcp` |
| **OAuth Protected Resource** | `https://tryseojet-backend.vercel.app/.well-known/oauth-protected-resource` |
| **OAuth Authorization Server** | `https://tryseojet-backend.vercel.app/.well-known/oauth-authorization-server` |
| **Authentication** | OAuth 2.0 **or** API Key (`Authorization: Bearer sj_live_...` / `X-API-Key: sj_live_...`) |
| **Dashboard & Docs** | https://tryseojet.web.app/dashboard/mcp/ |
| **Website** | https://tryseojet.web.app |
| **LLM Reference** | https://tryseojet.web.app/llms.txt · https://tryseojet.web.app/llms-full.txt |
| **License** | Proprietary / All Rights Reserved (hosted commercial SaaS) |

---

## What SEOJet MCP Does

SEOJet MCP gives AI agents (Claude, ChatGPT, Cursor, Windsurf, VS Code, Cline, and custom agent workflows) direct, real-time access to live SEO & AI search intelligence:

- **Domain Overview & Authority** — authority score, organic/paid traffic estimates, top keywords, backlinks, Moz DA/Spam Score, and AI brand citations.
- **Keyword Research** — search volume, CPC, keyword difficulty, search intent, 12-month trends, related keywords, questions, topic clusters, and ads.
- **Competitor Intelligence & Tracking** — deep competitor analysis plus automated daily/weekly tracking schedules.
- **Keyword Gap & Opportunities** — missing and shared keywords against competitors with traffic value and difficulty.
- **Site Health Audits (SEO / GEO / AEO)** — 50+ deterministic checks across technical SEO, AI search visibility, broken links, and structured data.
- **AI Crawler & Crawlability Checks** — verifies `robots.txt` rules for `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Bingbot`, plus `llms.txt`, `llms-full.txt`, and `sitemap.xml`.
- **Run History** — retrieve previously saved reports and scheduled snapshots from your account database.

---

## Quick Setup

### 1. Get access
1. Sign in at [tryseojet.web.app](https://tryseojet.web.app).
2. Either connect via **OAuth 2.0** (supported MCP clients discover metadata automatically) or generate an API key (`sj_live_...`) at [tryseojet.web.app/dashboard/keys/](https://tryseojet.web.app/dashboard/keys/).

### 2. Connect your MCP client

#### Streamable HTTP (Generic JSON config — Cursor, Windsurf, VS Code, Claude-compatible clients)

```json
{
  "mcpServers": {
    "seojet": {
      "type": "streamable-http",
      "url": "https://tryseojet-backend.vercel.app/api/mcp",
      "headers": {
        "Authorization": "Bearer sj_live_YOUR_API_KEY"
      }
    }
  }
}
```

#### Header alternatives
- `Authorization: Bearer sj_live_YOUR_API_KEY`
- `X-API-Key: sj_live_YOUR_API_KEY`
- OAuth 2.0 (omit the API key header in OAuth-capable clients; discovery endpoints are live under `/.well-known/`)

---

## Available MCP Tools

> **Agent tip:** Always call `get_seojet_intro` first to retrieve the live tool catalog, exact per-tool credit schedule, and REST equivalents. Call `domain_modes_tree` for exact input schemas across the 5 Domain Intelligence modes.

| Tool | Purpose |
| --- | --- |
| `get_seojet_intro` | Returns live tools, credit schedule, endpoint tree, and usage guidance (recommended first call). |
| `get_account_status` | Returns active account email, plan tier, used credits, remaining credits, and allowance. |
| `domain_modes_tree` | Returns schemas and endpoints for all 5 Domain Intelligence modes (Website Overview, Keyword & SERP, Backlinks, Traffic & Rivals, AI Visibility). |
| `check_crawlability` | Checks `robots.txt` rules for AI/LLM and search crawlers, `llms.txt`, `llms-full.txt`, `sitemap.xml`, and favicon status. |
| `keyword_research` | Live search volume, CPC, difficulty, intent, 12-month trends, related keywords, questions, topic clusters, and ads *(paid plans)*. |
| `domain_overview` | Authority score, keywords, backlinks, traffic estimates, competitors, Moz DA/Spam Score, and AI brand citations. |
| `competitors_analyze` | Full competitor domain intelligence (authority, organic/paid traffic, traffic value, keywords, backlinks, referring domains, anchors). |
| `create_competitor_schedule` | Creates an automated `daily` or `weekly` competitor tracking schedule. |
| `list_competitor_schedules` | Lists configured daily/weekly competitor schedules, run timestamps, statuses, and limits. |
| `manage_competitor_schedule` | Updates, pauses, resumes, deletes, or triggers `run_now` on an existing competitor schedule. |
| `site_health_audit` | Full SEO, GEO, and AEO audit with 50+ deterministic checks and AI crawler verification. |
| `opportunities_keyword_gap` | Finds `missing` and `shared` keyword opportunities against competitors with ETV, volume, and CPC. |
| `get_run_history` | Retrieves saved run history across Domain Overview, Keyword Research, Competitors, Site Health, Crawlability, and Opportunities. |
| `get_paid_samples` | Returns sample outputs illustrating what paid plans (Turbo / Nitro) include for Scout-plan accounts. |
| `serp_compare` | **Temporarily unavailable** — under maintenance and scheduled to return before **December 30, 2026**. |

---

## Scoped MCP Endpoints

In addition to the full server at `/api/mcp`, scoped Streamable HTTP endpoints are available:

- `https://tryseojet-backend.vercel.app/api/mcp` — Full SEOJet MCP server
- `https://tryseojet-backend.vercel.app/api/mcp/domain` — Domain Intelligence tree
- `https://tryseojet-backend.vercel.app/api/mcp/domain/{mode}` — Single Domain Intelligence mode
- `https://tryseojet-backend.vercel.app/api/mcp/competitors` — Competitor analysis & schedules
- `https://tryseojet-backend.vercel.app/api/mcp/opportunities` — Keyword gap & opportunities
- `https://tryseojet-backend.vercel.app/api/mcp/history` — Saved run history
- `https://tryseojet-backend.vercel.app/api/mcp/paid-samples` — Sample outputs for paid tiers
- `https://tryseojet-backend.vercel.app/api/mcp/serp-compare` — *Temporarily unavailable until before December 30, 2026*

---

## Registry & Verification

- **Glama Connector (Verified):** [![SEOJet MCP connector](https://glama.ai/mcp/connectors/app.web.tryseojet/seojet-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/app.web.tryseojet/seojet-mcp)
- **Official MCP Registry:** https://registry.modelcontextprotocol.io/v0.1/servers?search=seojet (`app.web.tryseojet/seojet-mcp`)
- **HTTP Verification Record:** https://tryseojet.web.app/.well-known/mcp-registry-auth
- **Guides & Resources:** https://tryseojet.web.app/dashboard/blogs/

---

## License & Ownership

Copyright © 2026 **SEOJet** (https://tryseojet.web.app). **All rights reserved.**

This is **not open-source software**. See [LICENSE](./LICENSE) for terms.
