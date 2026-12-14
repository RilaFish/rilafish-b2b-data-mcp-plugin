# RilaFish B2B Data MCP Plugin for Grok

Official Grok plugin packaging the **RilaFish B2B Data & MCP Suite** — seven read-only, pay-per-event hosted Model Context Protocol (MCP) tools covering public government, corporate, patent, podcast, ecommerce, and academic datasets.

- **Homepage & Interactive Config Builder:** https://rilafish.github.io/
- **Privacy Policy:** https://rilafish.github.io/privacy/
- **Terms of Service:** https://rilafish.github.io/terms/
- **Contact:** rilafishdata@proton.me

## Included Components

- **Remote MCP Server (`rilafish-b2b-data`)** over Streamable HTTP (`https://mcp.apify.com/?tools=...`)
- **Skill (`skills/rilafish-b2b-data/SKILL.md`)** documenting query patterns and safe defaults for all seven read-only data tools

## Seven Read-Only Data Tools & Pay-Per-Event Pricing

Every free Apify account includes **$5.00/month in free credits** (no credit card required). Filtered-out records, skipped duplicates, and empty searches cost **$0.00**.

| Tool / Actor Slug | Public Data Sources | Unit Price |
|---|---|---|
| `rilafish/us-federal-contracts-grants-mcp` | SAM.gov & Grants.gov | $0.0025 / opportunity |
| `rilafish/apple-podcasts-leads-mcp` | Apple Podcasts & public RSS feeds | $0.0040 / podcast lead |
| `rilafish/uk-companies-house-leads-mcp` | UK Companies House public register | $0.0030 / company |
| `rilafish/shopify-app-store-leads-mcp` | Public Shopify App Store listings & reviews | $0.0035 / record |
| `rilafish/academic-research-papers-mcp` | OpenAlex, PubMed, arXiv, & Crossref | $0.0020 / paper |
| `rilafish/google-patents-prior-art-mcp` | Google Patents (USPTO, EPO, WIPO, CNIPA, JPO, KIPO, DPMA, UKIPO) | $0.0050 / patent |
| `rilafish/sec-form-d-funding-leads-mcp` | US SEC EDGAR Form D XML filings | $0.0040 / filing |

## Security, Network Endpoints & Credentials

- **No local code execution:** This plugin contains no lifecycle hooks, no shell scripts, no postinstall scripts, and no bundled binaries.
- **Network endpoint called:** `https://mcp.apify.com` (Apify's official hosted Streamable HTTP MCP server, scoped strictly to the seven `rilafish/*` read-only Actors listed above).
- **Credentials required:** Apify OAuth login or an Apify API token (`Authorization: Bearer <APIFY_TOKEN>`) used strictly to run the selected pay-per-event Apify Actors under your own Apify account. RilaFish stores zero user prompts, zero query history, and never logs or persists credentials.

## License

MIT — see [LICENSE](LICENSE).
