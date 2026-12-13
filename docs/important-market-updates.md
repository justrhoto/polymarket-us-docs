---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.polymarket.us/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.polymarket.us/llms.txt
> Use this file to discover all available pages before exploring further.

# Important Market Updates

> Open markets that currently carry an important update.

An important update is a short note we attach to a market when something about it needs explaining before you trade it. It does not change contract terms — each instrument's rule text still governs settlement. We add them sparingly and do not flag everything, so a market with no important update may still have changed in the ordinary course.

If a market has an important update, read it before you start or resume quoting that market. See [Important Market Updates](https://docs.polymarket.us/trader-guide/important-market-updates.md) for where the field appears and how to handle it.

The list below shows the open markets that carry an important update, grouped by event and sorted by event start time. Markets in an event that share the same update are listed under it once. It is read from the public Retail API (`GET /v1/markets` and `GET /v1/events`, each with `hasImportantUpdate=true&active=true&closed=false`) when the page loads.

Source: `https://gateway.polymarket.us`

Refresh


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.