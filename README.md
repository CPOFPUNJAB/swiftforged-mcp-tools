# SwiftForged MCP Tools — Remote MCP Servers for AI Agents

Production multi-tenant **Streamable HTTP MCP Servers** hosted on Apify Store for **Claude, ChatGPT, Cursor, VS Code, n8n, and Make**.

- **Official MCP Registry:** `io.github.CPOFPUNJAB/eu-eaa-geo-auditor-mcp` & `io.github.CPOFPUNJAB/b2b-domain-enricher-mcp`
- **Free Interactive Web Grader:** [https://audit.swiftforged.com/](https://audit.swiftforged.com/)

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

## Example Prompts for Your AI Agent
- *"Audit `example.com` for EU EAA accessibility gaps and AI-Search GEO readiness, then list the top 5 fixes."*
- *"Enrich these 25 company domains with public contact emails, ad pixels, tech stack, and active `/careers` hiring signals."*

## Custom Bulk B2B Compliance Datasets
Request a ready-to-use CSV/JSON feed of 1,000+ MX-verified EU/UK companies with compliance and ad-spend signals at [https://audit.swiftforged.com/](https://audit.swiftforged.com/).
