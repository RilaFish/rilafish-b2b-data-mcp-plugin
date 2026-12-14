---
name: rilafish-b2b-data
description: Query seven read-only RilaFish B2B data MCP tools (US federal contracts & grants, SEC Form D funding, UK Companies House KYB, Google Patents prior art, Apple Podcasts host emails, Shopify App Store leads, and academic papers).
---

# RilaFish B2B Data MCP Suite

Use the `rilafish-b2b-data` Streamable HTTP MCP server when the user asks to retrieve structured public B2B, government, patent, corporate registry, or scholarly records from RilaFish's seven Apify Actors.

## Available Read-Only Tools

| Dataset | Actor Slug | Typical Use Cases |
|---|---|---|
| US Federal Contracts & Grants | `rilafish/us-federal-contracts-grants-mcp` | SAM.gov solicitations, Grants.gov opportunities, NAICS codes, SBA set-asides, contracting officer `.gov`/`.mil` emails |
| SEC Form D Startup Funding | `rilafish/sec-form-d-funding-leads-mcp` | Recent Regulation D Rule 506(b)/506(c) startup rounds, amount raised, officers & directors, broker-dealers |
| UK Companies House KYB | `rilafish/uk-companies-house-leads-mcp` | Active UK companies, SIC codes, incorporation dates, registered offices, statutory directors |
| Google Patents Prior Art | `rilafish/google-patents-prior-art-mcp` | USPTO/EPO/WIPO/CNIPA/JPO/KIPO patents, independent & full claims, CPC codes, citations, legal status |
| Apple Podcasts Leads & Emails | `rilafish/apple-podcasts-leads-mcp` | Podcast directories by topic/country, RSS feed host contact emails, episode cadence |
| Shopify App Store Leads | `rilafish/shopify-app-store-leads-mcp` | Shopify apps by category, pricing tiers, ratings, merchant churn/1-star reviews |
| Academic Research Papers | `rilafish/academic-research-papers-mcp` | Deduplicated OpenAlex, PubMed, arXiv, and Crossref papers, abstracts, open-access PDFs, ORCID authors, BibTeX |

## Best Practices

- Keep `maxItems` conservative on exploratory queries (start with `5` to `20` items) so users stay comfortably within Apify's `$5.00/mo` free monthly credits.
- All seven tools are read-only and query public datasets only; they never modify local files or external accounts.
- If the MCP server returns an authentication prompt, instruct the user to sign in with their Apify account or provide their Apify API token via OAuth.
