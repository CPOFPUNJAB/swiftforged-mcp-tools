# SwiftForged Paid MCP Server Suite

Production-grade, **256 MB HTTP-only** Model Context Protocol (MCP) Servers and Batch Actors on Apify Store—built for **AI Agents (Claude, Cursor, Windsurf, LangGraph)**, **n8n / Make workflows**, **RevOps**, and **E-commerce Intelligence**.

Every server uses **Limited permissions**, zero browser bloat, strict SSRF protection, and **Pay-Per-Event pricing with $0 charge on failed or invalid domains**.

## Live Paid MCP Servers (6 Servers)

| # | Server | What It Does | Pricing (PPE) | Remote MCP Endpoint |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **[EU EAA WCAG 2.2, AI GEO, llms.txt Generator & Security MCP](https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp)** | 4-in-1 audit: EU EAA WCAG 2.2 AA accessibility, AI-search GEO (12 AI bots + `/llms.txt`), auto-generated `llms.txt` & `llms-full.txt`, Technical SEO, Schema.org & HTTP Security Headers. | `$15.00 / 1k` full audit, `$5.00 / 1k` GEO quick check | `https://swiftforged--eu-eaa-geo-auditor-mcp.apify.actor/mcp` |
| 2 | **[B2B Domain Enricher MCP - Emails, MX, EU Legal & Tech](https://apify.com/swiftforged/b2b-domain-enricher-mcp)** | Public emails, phones, socials, live DNS MX/SPF/DMARC email provider, EU VAT/SIRET/UK Reg from `/impressum` & `/contact`, 55+ tech & ad pixels, hiring signals, and 0-100 Lead Score. | `$1.50 / 1k` domains (`$0` start fee) | `https://swiftforged--b2b-domain-enricher-mcp.apify.actor/mcp` |
| 3 | **[Shopify Store Intelligence, Apps & Price Monitor MCP](https://apify.com/swiftforged/shopify-store-intelligence-mcp)** | 55+ Shopify apps & ad pixels, Store Maturity Score, full catalog & collection pricing, built-in Daily Change Detection (KV Store), and change-only Slack/Discord/n8n webhooks. | `$1.50 / 1k` stores (non-Shopify free) | `https://swiftforged--shopify-store-intelligence-mcp.apify.actor/mcp` |
| 4 | **[WooCommerce Store Intel, Plugins & Price Monitor MCP](https://apify.com/swiftforged/woocommerce-store-intelligence-mcp)** | Store API + automatic HTML/JSON-LD fallback, 30+ WP plugins & ad pixels, Maturity Score, built-in Daily Change Detection, and change-only webhooks. | `$1.50 / 1k` stores (non-Woo free) | `https://swiftforged--woocommerce-store-intelligence-mcp.apify.actor/mcp` |
| 5 | **[Website & Sitemap Change Monitor MCP - Price & Diff Alerts](https://apify.com/swiftforged/website-change-sitemap-monitor-mcp)** | CSS selector scoping, regex noise & auto-date filtering, JSON-LD price/stock diff, keyword watchlist alerts, `/sitemap.xml` URL diff, and change-only webhooks. | `$1.50 / 1k` checks (failed pages free) | `https://swiftforged--website-change-sitemap-monitor-mcp.apify.actor/mcp` |
| 6 | **[Domain WHOIS, SSL Expiry, DMARC, SPF & DKIM Auditor MCP](https://apify.com/swiftforged/domain-whois-ssl-dmarc-mcp)** | ICANN RDAP/WHOIS age & expiry, live SSL cert expiry, recursive SPF 10-lookup check, DMARC, 20+ DKIM selectors + key strength, BIMI, MTA-STS, Google/Yahoo bulk-sender score. | `$0.80 / 1k` domains (NXDOMAIN free) | `https://swiftforged--domain-whois-ssl-dmarc-mcp.apify.actor/mcp` |

## 30-Second Remote MCP Setup (Claude, Cursor, Windsurf)

Add any server to your `mcpServers` config using your Apify API token:

```json
{
  "mcpServers": {
    "swiftforged-domain-auditor": {
      "url": "https://swiftforged--domain-whois-ssl-dmarc-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Free 1-Click n8n Daily Automation Workflows

Import directly from `/workflows`:

1. **[EU EAA + B2B Enrichment Daily Pipeline](workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json)** - Enriches domains and audits EU EAA / AI-search GEO readiness in one automated pass.
2. **[Daily E-commerce Competitor Price & Stock Monitor](workflows/swiftforged-daily-ecommerce-price-monitor-n8n.json)** - Runs daily price-drop, new-launch, and stockout detection across Shopify & WooCommerce competitors.

## Official MCP Registry & Live Compliance Grader

- **Official MCP Registry Namespace:** `io.github.CPOFPUNJAB/*` (all 6 servers published)
- **Free Live EU EAA & AI GEO Grader:** [https://audit.swiftforged.com/](https://audit.swiftforged.com/)
