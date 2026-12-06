# SwiftForged MCP Tools — 4 Production Remote MCP Servers & Free n8n Workflows

Production multi-tenant **Streamable HTTP MCP Servers** (`256 MB` HTTP-only) hosted on **Apify Store** and indexed on the **Official MCP Registry** for **Claude, ChatGPT, Cursor, VS Code, n8n, and Make**.

- **Free Interactive Web Grader:** [https://audit.swiftforged.com/](https://audit.swiftforged.com/)
- **Free n8n Workflow #1 (B2B Enrichment + EU EAA Audit):** [`workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json`](./workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json)
- **Free n8n Workflow #2 (Daily Shopify & WooCommerce Price-Drop Alerts):** [`workflows/swiftforged-daily-ecommerce-price-monitor-n8n.json`](./workflows/swiftforged-daily-ecommerce-price-monitor-n8n.json)

## 1. EU EAA Accessibility & AI-Search GEO Auditor MCP
Real-time **EU European Accessibility Act (WCAG 2.1 AA)** technical pre-check and **AI-Search GEO** audit (`/llms.txt`, `robots.txt` AI crawlers, `sitemap.xml`, JSON-LD).
- **Official MCP Registry:** `io.github.CPOFPUNJAB/eu-eaa-geo-auditor-mcp`
- **Apify Store:** [https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp](https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp)
- **Pricing:** `$5.00–$15.00 / 1,000 audits`

## 2. B2B Domain Enricher MCP
Extract verified public B2B emails, phones, LinkedIn/social profiles, 20+ tech stack & ad-pixel signals, and `/careers` hiring signals.
- **Official MCP Registry:** `io.github.CPOFPUNJAB/b2b-domain-enricher-mcp`
- **Apify Store:** [https://apify.com/swiftforged/b2b-domain-enricher-mcp](https://apify.com/swiftforged/b2b-domain-enricher-mcp)
- **Pricing:** `$5.00 / 1,000 enriched domains`

## 3. Shopify Store Intelligence & Competitor Pricing MCP (v1.1.0 — Daily Diff Mode)
Live catalog pricing (`min`/`avg`/`max`), stock counts, active discounts, newest launches, Shopify theme, currency, 18+ apps/ad pixels, and **built-in Daily Change Detection** (`priceDrops`, `newProducts`, `wentOutOfStock`).
- **Official MCP Registry:** `io.github.CPOFPUNJAB/shopify-store-intelligence-mcp`
- **Apify Store:** [https://apify.com/swiftforged/shopify-store-intelligence-mcp](https://apify.com/swiftforged/shopify-store-intelligence-mcp)
- **Pricing:** `$5.00 / 1,000 analyzed stores`

## 4. WooCommerce Store Intelligence & Competitor Pricing MCP (v1.0.0 — Daily Diff Mode)
Live WooCommerce Store API pricing (`min`/`avg`/`max`), stock counts, active sales, WordPress theme, 18+ plugins & ad pixels, and **built-in Daily Change Detection**.
- **Official MCP Registry:** `io.github.CPOFPUNJAB/woocommerce-store-intelligence-mcp`
- **Apify Store:** [https://apify.com/swiftforged/woocommerce-store-intelligence-mcp](https://apify.com/swiftforged/woocommerce-store-intelligence-mcp)
- **Pricing:** `$5.00 / 1,000 analyzed stores`

## Connect All 4 Servers in 30 Seconds (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "swiftforged-eu-eaa-geo-auditor": {
      "type": "http",
      "url": "https://swiftforged--eu-eaa-geo-auditor-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }
    },
    "swiftforged-b2b-domain-enricher": {
      "type": "http",
      "url": "https://swiftforged--b2b-domain-enricher-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }
    },
    "swiftforged-shopify-intelligence": {
      "type": "http",
      "url": "https://swiftforged--shopify-store-intelligence-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }
    },
    "swiftforged-woocommerce-intelligence": {
      "type": "http",
      "url": "https://swiftforged--woocommerce-store-intelligence-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }
    }
  }
}
```

## Custom Bulk B2B Compliance & Ecommerce Datasets
Request a ready-to-use CSV/JSON feed at [https://audit.swiftforged.com/](https://audit.swiftforged.com/).
