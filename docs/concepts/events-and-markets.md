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

# Events & Markets

> Understanding how prediction markets are structured on Polymarket US.

Every prediction on Polymarket US is structured around three levels: **series**, **events**, and **markets**. Understanding how they relate is essential for finding what you want to trade.

## Series

A series is a broad grouping of related events — like a sports league or a season. Think of it as a folder that contains many games or occurrences.

**Examples:** NFL 2025-26 Season, NBA 2025-26 Season, March Madness 2026

## Events

An event is a specific occurrence within a series — usually a single game, match, or contest. Each event has a start time, participants, and one or more markets attached to it.

**Examples:** Chiefs vs Eagles — Feb 9, 2026, Lakers vs Celtics — Jan 15, 2026

## Markets

A market is the actual thing you trade. It's a single yes/no question about an event. Each market settles at \$1.00 if the outcome happens and \$0.00 if it doesn't.

One event can have multiple markets. For example, a single NFL game might have:

| Market type | Question | Example |
| - | - | - |
| **Moneyline** | Who wins? | Will the Chiefs win? |
| **Spread** | Will they win by more than X points? | Chiefs -3.5 |
| **Total** | Will the combined score be over/under X? | Total points over 47.5 |
| **Prop** | Will a specific thing happen in the game? | Mahomes over 2.5 TDs |

```
Series: NFL 2025-26 Season
  └── Event: Chiefs vs Eagles — Feb 9, 2026
        ├── Market: Will the Chiefs win? (moneyline)
        ├── Market: Chiefs -3.5 (spread)
        └── Market: Total points over 47.5 (total)
```

## Crypto, metals, oil and gas, and equity index price markets

Crypto price markets follow the same three levels, but the event is a time window or an expiry rather than a game. A series groups one asset, one market family and one cadence (for example `btc-updown-15m`); an Up/Down event holds a single market for one window, while an Above/Below or Price Range event holds one market per strike or bucket, all expiring at the same instant.

```
Series: btc-strike-daily
  └── Event: btc-above-day-2026-09-21 (expires 5:00 PM ET)
        ├── Market: $73,500 or above
        ├── Market: $74,000 or above
        └── Market: $74,500 or above
```

Gold and silver price markets use the same shape as crypto Up/Down. A series groups one metal and one window length (for example `gold-updown-15m`, `silver-updown-1d`), and each event holds a single market for one window. Windows are listed only during the metals trading hours, Sunday 6:15 PM ET to Friday 5:00 PM ET; see [Metals Schema](https://docs.polymarket.us/trader-guide/metals-schema.md).

```
Series: gold-updown-15m
  └── Event: gold-updown-15m-2026-10-22-1630z (12:30 PM to 12:45 PM ET)
        └── Market: Gold Up or Down 15m
```

WTI and natural gas price markets use the same shape as gold and silver. A series groups one asset and one window length (for example `wti-updown-1h`, `natgas-updown-15m`), and each event holds a single market for one window. Windows are listed only during the CME Globex trading hours, Sunday 6:15 PM ET to Friday 5:00 PM ET, with CME's holidays and early closes; see [Oil and Gas FAQs](https://docs.polymarket.us/faqs/oil-gas-faqs.md).

```
Series: natgas-updown-15m
  └── Event: natgas-updown-15m-2026-11-15-2315z (6:15 PM to 6:30 PM ET)
        └── Market: Natural Gas Up or Down 15m
```

USA500, USA100, USA30 and JAPAN225 price markets use the same shape. A series groups one index and one window length (for example `usa500-updown-15m`, `japan225-updown-1h`, `usa30-updown-1d`), and each event holds a single market for one window. 15-minute and 1-hour windows are listed only inside the regular session of each index's stock exchange: from 9:45 AM to 4:00 PM ET for USA500, USA100 and USA30, and from 9:15 to 11:30 and 12:45 to 15:15 Tokyo time for JAPAN225. Daily windows run from one trading day's close to the next. Their prices are in index points; see [Equity Index FAQs](https://docs.polymarket.us/faqs/equity-index-faqs.md).

```
Series: usa500-updown-15m
  └── Event: usa500-updown-15m-2026-11-30-1445z (9:45 AM to 10:00 AM ET)
        └── Market: USA500 Up or Down 15m
```

Each market carries a typed `assetPriceTerms` object with the window, strike or range bounds, the reference price to beat and, once settled, the settlement price. See [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields).

## Market slugs

Every market has a **slug** — a URL-friendly identifier like `aec-nfl-kc-phi-2026-02-09`. This is what you use everywhere: placing orders, fetching order books, subscribing to WebSocket streams.

You can find slugs by searching or browsing markets through the API.

## Live sports data

For sports events that are in progress, you get real-time metadata like the current score, period, and whether the game has ended. This is useful if you're building applications that react to live game state.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.