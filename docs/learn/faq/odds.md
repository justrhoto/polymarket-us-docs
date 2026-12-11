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

# How are Polymarket odds determined?

Polymarket odds come entirely from user trades. Prices update whenever a buy or sell order is matched in the central order book, and those trades reflect what users believe right now. As new information appears, traders adjust their orders, and the odds move in real time to capture the current market sentiment. Polymarket US does not set prices or take the other side of your trades.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.