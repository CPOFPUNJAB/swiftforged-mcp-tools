# SwiftForged — Production 256 MB Remote MCP Servers

[License: MIT](https://www.google.com/search?q=LICENSE)
[MCP Servers](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged)
[](https://swiftforged.com)

Lightweight, zero-browser **Remote Model Context Protocol (MCP)** servers engineered for **Claude Desktop, Cursor, Windsurf, and n8n**.

Every SwiftForged Actor runs on pure HTTP/JSON/RSS inside a **256 MB Node.js container** (~$0.13 per 1,000 runs compute), supports **Streamable HTTP (`/mcp`)**, enforces **SSRF protection**, and charges **$0 on empty runs or unreachable domains**.

---

## Flagship Remote MCP Servers

| Actor / MCP Server | Primary Capability | Apify Store |
| :--- | :--- | :--- |
| **B2B Signal & Startup Lead Radar MCP** | Scans 5 live intent sources (Hacker News, Product Hunt, Reddit, Google News, GitHub Trending) with deterministic 0–100 intent scoring | [Open in Store](https://apify.com/swiftforged/b2b-signal-startup-lead-radar-mcp) |
| **EU EAA WCAG 2.2, AI GEO & llms.txt Auditor** | Full EU Accessibility Act (WCAG 2.2 AA), AI Search (GEO/AEO) readiness, and `llms.txt` generation | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Feu-eaa-geo-auditor-mcp) |
| **B2B & Web Intelligence MCP (10 Tools)** | Unified 10-tool server: B2B enrichment, GEO/EAA audit, `llms.txt`, Shopify/WooCommerce intel, SSL/DMARC, contacts, sitemaps, tech stack & markdown | [Open in Store](https://apify.com/swiftforged/b2b-web-intel-mcp) |

## Specialized Production MCP Servers

| Actor / MCP Server | Primary Capability | Apify Store |
| :--- | :--- | :--- |
| **Reddit Buying-Intent & Lead Signal MCP** | Captures live "looking for", "alternative to", and budget threads with 0–100 intent scoring | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Freddit-buying-intent-mcp) |
| **B2B Domain Enricher MCP** | Extracts verified company metadata, contacts, social links, and tech stack from any domain | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Fb2b-domain-enricher-mcp) |
| **Shopify Store Intelligence & Price Monitor** | Audits catalogs, pricing tiers, variants, apps, and store structure without headless browsers | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Fshopify-store-intelligence-mcp) |
| **WooCommerce Store Intel & Price Monitor** | Extracts WooCommerce catalog pricing, stock signals, and store metadata via lightweight HTTP | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Fwoocommerce-store-intelligence-mcp) |
| **Website & Sitemap Change Monitor MCP** | Tracks sitemap additions, page updates, and content diffs for competitor & SEO monitoring | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Fwebsite-change-sitemap-monitor-mcp) |
| **Domain WHOIS, SSL Expiry & DMARC Auditor** | Security & deliverability diagnostics: WHOIS, SSL expiry countdown, SPF/DKIM/DMARC | [Open in Store](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged%2Fdomain-whois-ssl-dmarc-mcp) |

> **Transparent Pricing:** All 9 servers use Pay-Per-Event billing on the Apify Store ($0 on empty runs or dead domains), with automatic **Bronze / Silver / Gold Apify Store Discounts (up to 30% off)** for higher-tier Apify accounts.

---

## 30-Second Quickstart

### 1. Claude Desktop, Cursor & Windsurf (`mcpServers` JSON)

Replace `YOUR_APIFY_TOKEN` with your token from [Apify Console](https://www.google.com/search?q=https%3A%2F%2Fconsole.apify.com%2Fsettings%2Fintegrations):

```json
{
  "mcpServers": {
    "swiftforged-b2b-signal-radar": {
      "url": "https://swiftforged--b2b-signal-startup-lead-radar-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "swiftforged-b2b-web-intel": {
      "url": "https://swiftforged--b2b-web-intel-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### 2. n8n (Native MCP Client Node or HTTP Request)

- **MCP Client Tool Node:** Set **Endpoint URL** to `https://swiftforged--b2b-signal-startup-lead-radar-mcp.apify.actor/mcp`, select **Header Auth**, and pass `Authorization: Bearer YOUR_APIFY_TOKEN`.
- **1-Click Ready-to-Import Templates:** Import any JSON template from the [workflows/](https://www.google.com/search?q=workflows%2F) directory directly into n8n:
  - [workflows/swiftforged-b2b-signal-radar-n8n.json](https://www.google.com/search?q=workflows%2Fswiftforged-b2b-signal-radar-n8n.json) — Daily 5-source B2B intent radar filtering `intentScore >= 75`
  - [workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json](https://www.google.com/search?q=workflows%2Fswiftforged-eu-eaa-b2b-enrichment-n8n.json) — Automated EU EAA WCAG 2.2 & B2B enrichment pipeline
  - [workflows/swiftforged-daily-ecommerce-price-monitor-n8n.json](https://www.google.com/search?q=workflows%2Fswiftforged-daily-ecommerce-price-monitor-n8n.json) — Daily Shopify & WooCommerce competitor price monitor

---

## Links & Support

- **Studio Website:** [swiftforged.com](https://swiftforged.com)
- **Apify Store Profile:** [apify.com/swiftforged](https://www.google.com/search?q=https%3A%2F%2Fapify.com%2Fswiftforged)
- **Engineering Tutorials:** [swiftforged.medium.com](https://www.google.com/search?q=https%3A%2F%2Fswiftforged.medium.com)
- **Direct Contact:** `suleman@swiftforged.com`
