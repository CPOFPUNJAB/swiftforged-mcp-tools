# SwiftForged MCP Tools — Remote MCP Servers & n8n Workflows for AI Agents

Production multi-tenant **Streamable HTTP MCP Servers** hosted on Apify Store for **Claude, ChatGPT, Cursor, VS Code, n8n, and Make**.

- **Official MCP Registry:** `io.github.CPOFPUNJAB/eu-eaa-geo-auditor-mcp` & `io.github.CPOFPUNJAB/b2b-domain-enricher-mcp`
- **Free Interactive Web Grader:** [https://audit.swiftforged.com/](https://audit.swiftforged.com/)
- **Free 1-Click n8n Workflow Template:** [`workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json`](./workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json)

## 1. EU EAA Accessibility & AI-Search GEO Auditor MCP
Real-time **EU European Accessibility Act (WCAG 2.1 AA)** technical pre-check and **AI-Search GEO** audit (`/llms.txt`, `robots.txt` AI crawlers, `sitemap.xml`, JSON-LD).

- **Apify Store:** [https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp](https://apify.com/swiftforged/eu-eaa-geo-auditor-mcp)
- **Remote MCP Endpoint:** `https://swiftforged--eu-eaa-geo-auditor-mcp.apify.actor/mcp`
- **Pricing:** Pay-Per-Event from `$5.00–$15.00 / 1,000 audits`

## 2. B2B Domain Enricher MCP
Extract verified public B2B emails, phones, LinkedIn/social profiles, 20+ tech stack & ad-pixel signals (Shopify, WordPress, Framer, Stripe, Meta Pixel, Google Ads, HubSpot), and `/careers` hiring signals.

- **Apify Store:** [https://apify.com/swiftforged/b2b-domain-enricher-mcp](https://apify.com/swiftforged/b2b-domain-enricher-mcp)
- **Remote MCP Endpoint:** `https://swiftforged--b2b-domain-enricher-mcp.apify.actor/mcp`
- **Pricing:** Pay-Per-Event from `$5.00 / 1,000 enriched domains`

## Free n8n Daily Automation Template (1-Click Import)
Import [`workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json`](./workflows/swiftforged-eu-eaa-b2b-enrichment-n8n.json) into n8n (Cloud or self-hosted):
1. Set your `APIFY_API_TOKEN` environment variable in n8n.
2. Connect your Google Sheet, Airtable, or HubSpot list to the **Target Company Domains** node.
3. Run daily at `08:00` to automatically enrich contacts + flag urgent EU EAA / GEO compliance gaps (`overallScore < 75`).

## Connect in 30 Seconds (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "swiftforged-eu-eaa-geo-auditor": {
      "type": "http",
      "url": "https://swiftforged--eu-eaa-geo-auditor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "swiftforged-b2b-domain-enricher": {
      "type": "http",
      "url": "https://swiftforged--b2b-domain-enricher-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Custom Bulk B2B Compliance Datasets
Request a ready-to-use CSV/JSON feed of 1,000+ MX-verified EU/UK companies with compliance and ad-spend signals at [https://audit.swiftforged.com/](https://audit.swiftforged.com/).
