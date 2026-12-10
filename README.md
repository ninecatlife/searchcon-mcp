<p align="center"><img src="assets/logo.png" width="96" alt="SearchCon logo"></p>

# SearchCon MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/searchcon-co-d6a9c698/badge.svg)](https://www.tensorblock.co/mcp/servers/searchcon-co-d6a9c698)

Ask Claude, ChatGPT, Codex, Cursor or VS Code about your **Google Search Console**, **Google Analytics 4**, **Bing Webmaster Tools** and **page speed** data, in plain English.

SearchCon is a hosted remote MCP server. There is nothing to install or run, and no API keys to create.

> This repository holds the setup guide and registry file for SearchCon. The service runs at [searchcon.co](https://searchcon.co/), and its source code is not public.

| | |
|---|---|
| **Server URL** | `https://searchcon.co/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE and dynamic client registration (Google account) |
| **Access** | Read-only |
| **Price** | 3-day free trial, then $12/month or $79/year |

## What you can ask

- "Why did my traffic drop last month?"
- "Which of my pages show up in Google's AI Overviews?"
- "Which keywords rank 4–20 that I could push to page one?"
- "Why isn't my new post on Google?"
- "Which pages bring visitors who convert?"
- "How am I doing on Bing compared with Google?"

## Setup

### Claude Code

```bash
claude mcp add --transport http --scope user searchcon https://searchcon.co/mcp
```

Then type `/mcp`, choose **searchcon** and sign in.

### Claude (web, desktop and mobile)

Open **Settings → Connectors → Add custom connector**, name it SearchCon and paste `https://searchcon.co/mcp`.
[Step-by-step guide with video](https://searchcon.co/blog/connect-google-search-console-to-claude)

### ChatGPT

Add a custom MCP server with the URL `https://searchcon.co/mcp` and OAuth.
[Step-by-step guide with video](https://searchcon.co/blog/connect-google-search-console-to-chatgpt)

### Codex CLI

```bash
codex mcp add searchcon --url https://searchcon.co/mcp
codex mcp login searchcon
```

### Cursor

Add to `~/.cursor/mcp.json`, then sign in from Cursor's MCP settings:

```json
{
  "mcpServers": {
    "searchcon": { "url": "https://searchcon.co/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`, then start the server from the MCP view:

```json
{
  "servers": {
    "searchcon": { "type": "http", "url": "https://searchcon.co/mcp" }
  }
}
```

## Tools

All 21 tools are read-only.

| Tool | What it does |
|---|---|
| **Google Search Console** | |
| `list_sites` | Sites on your Search Console account |
| `search_performance` | Clicks, impressions, CTR and position by query, page, country, device or date |
| `compare_periods` | What changed between two periods, with the biggest winners and losers |
| `find_opportunities` | Keywords ranking 4–20, pages with weak click-through, and pages competing with each other |
| `ai_search_performance` | Clicks and impressions from Google's AI Overviews and AI Mode |
| `question_searches` | Question-style searches by topic, with an estimate of where AI answers take clicks |
| `inspect_url` | Index status, canonical and last crawl for a page |
| `list_sitemaps` | Sitemap status, errors and warnings |
| **Page speed** | |
| `page_speed` | Live Lighthouse test plus real-user Core Web Vitals |
| **Google Analytics 4** | |
| `list_ga4_properties` | GA4 properties on your account |
| `ga4_report` | Sessions, engagement, conversions and revenue |
| `ga4_realtime` | Events and visitors from the last 30 minutes |
| `ga4_tracking_setup` | Measurement ID and key events, to set up or check tracking |
| `ga4_fields` | Valid GA4 dimension and metric names |
| `seo_page_value` | Search clicks per page next to GA4 sessions, conversions and revenue |
| **Bing Webmaster Tools** | |
| `bing_list_sites` | Sites on your Bing account |
| `bing_search_performance` | Bing clicks, impressions and positions |
| `bing_inspect_url` | Whether Bing knows a page and when it last crawled it |
| `bing_crawl_stats` | Crawl errors, status codes and blocked pages |
| `bing_sitemaps` | Sitemaps submitted to Bing |
| **Help** | |
| `check_connections` | Tests each connection and explains how to fix problems |

## Privacy

- SearchCon can read your reports. It can't change anything in Google or Bing.
- Your search and analytics reports are fetched when you ask and are not stored in SearchCon's database.
- You can disconnect at any time from your SearchCon or Google account.

[Privacy policy](https://searchcon.co/privacy) · [Terms](https://searchcon.co/terms)

## Links

[Website](https://searchcon.co/) · [Pricing](https://searchcon.co/pricing) · [Guides](https://searchcon.co/blog) · [Install guide for AI agents](https://searchcon.co/INSTALL.md) · [Contact](https://searchcon.co/contact)
