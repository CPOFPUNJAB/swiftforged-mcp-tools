# SwiftForged Production Remote MCP Servers (256 MB HTTP-Only)

Lightweight, zero-browser **Paid Remote MCP Servers** engineered for **Claude Desktop, Claude Code, Cursor, Windsurf, ChatGPT, and n8n**—live on **Apify Store** and indexed in the **Official MCP Registry (`io.github.CPOFPUNJAB/*`)**.

- **Memory Footprint:** 256 MB pure Node.js HTTP/DNS/TLS (zero Playwright/Chromium cold starts)
- **Measured Compute Cost:** ~$0.13 per 1,000 runs | **100% run success rate**
- **Fair Zero-Waste Billing:** `$0` charged on dead domains, 404s, NXDOMAIN, or non-matching storefronts
- **AI-Agent Native:** Strict **Limited Permissions**, built-in SSRF protection, and Streamable HTTP `/mcp`

---

## Featured Flagship: All-in-One 10-Tool MCP Server (Zero API Keys)

| Server | Included Tools | Pricing (Pay-Per-Event) | Apify Store | Official MCP Registry |
| :--- | :--- | :--- | :--- | :--- |
| **B2B & Web Intelligence MCP (10 Tools)** | `enrich_b2b_domain`, `audit_eu_eaa_geo`, `generate_llms_txt`, `analyze_shopify_store`, `analyze_woocommerce_store`, `audit_domain_security`, `extract_website_contacts`, `extract_sitemap_urls`, `check_website_tech_stack`, `fetch_clean_markdown` | **$3.00 / 1k** (Gold **$2.10 / 1k**) | [Open in Store](https://apify.com/swiftforged/b2b-web-intel-mcp) | `io.github.CPOFPUNJAB/b2b-web-intel-mcp` |

---

## All 6 Specialized Production MCP Servers

| # | MCP Server | Core Capability | Pricing (Pay-Per-Event) | Apify Store |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **EU EAA WCAG 2.2, AI GEO & llms.txt Auditor** | 4-in-1 compliance, 12 AI crawlers (GPTBot, ClaudeBot, PerplexityBot), Security Headers + auto-generated `llms.txt` & `llms-full.txt` | From **$10.50 / 1k** (GEO from **$3.50 / 1k**) | [Open in Store](https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp) |
| **2** | **B2B Domain Enricher MCP** | Live DNS MX/SPF/DMARC, `/contact` & `/impressum` EU VAT/SIRET/UK Reg, 55+ tech & pixels, 0–100 Lead Score | From **$1.05 / 1k** (`$0` dead domains) | [Open in Store](https://apify.com/swiftforged/b2b-domain-enricher-mcp) |
| **3** | **Shopify Store Intelligence & Price Monitor** | Full catalog/collection pricing, 55+ Shopify apps & pixels, Built-In Daily Change Detection & webhooks | From **$1.05 / 1k** (`$0` non-Shopify) | [Open in Store](https://apify.com/swiftforged/shopify-store-intelligence-mcp) |
| **4** | **WooCommerce Store Intel & Price Monitor** | Store API + automatic HTML/JSON-LD fallback, 30+ WP plugins & pixels, Built-In Daily Change Detection | From **$1.05 / 1k** (`$0` non-Woo) | [Open in Store](https://apify.com/swiftforged/woocommerce-store-intelligence-mcp) |
| **5** | **Website & Sitemap Change Monitor MCP** | Competitor pricing & `/sitemap.xml` diffing, CSS selector scoping, regex noise filters & JSON-LD price/stock alerts | **$1.50 / 1k checks** | [Open in Store](https://apify.com/swiftforged/website-change-sitemap-monitor-mcp) |
| **6** | **Domain WHOIS, SSL Expiry & DMARC Auditor** | ICANN RDAP/WHOIS expiry, live TLS/SSL cert expiry, recursive RFC 7208 SPF 10-lookup counter, DMARC, 20+ DKIM selectors, BIMI & MTA-STS | From **$0.56 / 1k** (`$0` NXDOMAIN) | [Open in Store](https://apify.com/swiftforged/domain-whois-ssl-dmarc-mcp) |

---

## 30-Second Quickstart (Claude Desktop, Cursor, Windsurf, n8n)

Drop the flagship 10-tool server straight into your MCP client config using your single Apify API token:

```json
{
  "mcpServers": {
    "swiftforged-b2b-web-intel": {
      "url": "https://swiftforged--b2b-web-intel-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Free 1-Click Daily n8n Workflows

Check the `n8n-workflows/` folder in this repository for ready-to-import daily automation templates (EU EAA + B2B Enrichment Pipeline and Daily E-Commerce Competitor Price Monitor).

Built by **Muhammad Suleman** · [SwiftForged](https://apify.com/swiftforged)
