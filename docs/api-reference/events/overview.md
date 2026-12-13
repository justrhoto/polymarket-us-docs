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

# Events API Overview

> Event data endpoints

# Events API

The Events API provides access to event information. For search, see the Search API.

## Endpoints

| Method | Endpoint | Description |
| - | - | - |
| `GET` | `/v1/events` | Get all events with filtering |
| `GET` | `/v1/events/{id}` | Get event by ID |
| `GET` | `/v1/events/slug/{slug}` | Get event by slug |
| `GET` | `/v1/partners/{partnerKey}/events/{externalId}` | Get partner event by external ID |

## Key Event Fields

| Field | Description |
| - | - |
| `id` | Unique event identifier |
| `slug` | URL-friendly identifier |
| `title` | Event title |
| `description` | Event description |
| `category` | Event category |
| `subcategory` | Event subcategory |
| `active` | Whether event is active |
| `closed` | Whether event is closed |
| `archived` | Whether event is archived |

### Sports Event Fields

| Field | Description |
| - | - |
| `gameId` | Sports provider game ID |
| `sportradarGameId` | Sportradar game ID |
| `score` | Current event score |
| `period` | Current period |
| `live` | Whether event is live |
| `ended` | Whether event has ended |
| `eventState` | Detailed event state information |
| `participants` | Event participants (teams/players) |

### Crypto Event Fields

Crypto price events have no participants or game state. Use these fields instead:

| Field | Description |
| - | - |
| `seriesSlug` | Asset, family and cadence, e.g. `btc-updown-15m`, `btc-strike-daily`, `btc-range-hourly`, `btc-hit-monthly` |
| `tags` | Taxonomy tags such as `crypto`, `crypto-prices`, `recurring`, the family (`up-or-down`, `multi-strikes`, `neg-risk`, `hit-price`), the window (`15M`, `1H`, `daily`, `weekly`, `monthly`) and the asset (`bitcoin`) |
| `markets[].assetPriceTerms` | Typed terms of each leg; see [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields) |

An Up/Down event holds one market per window; a ladder event holds one market per strike or bucket.

### Gold and Silver Event Fields

Gold and silver price events have the same shape as crypto Up/Down events: one market per window, no participants and no game state.

| Field | Description |
| - | - |
| `category` | `finance` |
| `seriesSlug` | Metal, family and cadence: `gold-updown-15m`, `gold-updown-1h`, `gold-updown-1d`, `silver-updown-15m`, `silver-updown-1h`, `silver-updown-1d` |
| `tags` | Taxonomy tags such as `commodities`, `metals`, `recurring`, `up-or-down`, the window (`15M`, `1H`, `daily`), the metal (`gold` or `silver`), and `daily-close` on daily windows |
| `markets[].assetPriceTerms` | Typed terms of the window, with `asset.assetClass` `ASSET_CLASS_COMMODITY`; see [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields) |

See [Metals Schema](https://docs.polymarket.us/trader-guide/metals-schema.md) for the Institutional fields and the trading hours.

### Oil and Gas Event Fields

WTI and natural gas price events have the same shape as gold and silver events: one market per window, no participants and no game state.

| Field | Description |
| - | - |
| `category` | `finance` |
| `seriesSlug` | Asset, family and cadence: `wti-updown-15m`, `wti-updown-1h`, `wti-updown-1d`, `natgas-updown-15m`, `natgas-updown-1h`, `natgas-updown-1d` |
| `title` | The asset and cadence, e.g. `WTI Crude Up or Down 15m`, `WTI Crude Up or Down Hourly`, `Natural Gas Up or Down Daily` |
| `tags` | Taxonomy tags such as `commodities`, `oil-and-gas`, `recurring`, `up-or-down`, the window (`15M`, `1H`, `daily`), the asset (`wti` or `natural-gas`), and `daily-close` on daily windows |
| `markets[].assetPriceTerms` | Typed terms of the window, with `asset.assetClass` `ASSET_CLASS_COMMODITY`, the window's `priceDecimals` and the futures `contractMonth`; see [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields) |

See [Asset Up/Down Schema](https://docs.polymarket.us/trader-guide/asset-updown-schema.md) for the Institutional fields and [Oil and Gas FAQs](https://docs.polymarket.us/faqs/oil-gas-faqs.md) for the trading hours.

### Equity Index Event Fields

USA500, USA100, USA30 and JAPAN225 price events have the same shape as gold and silver events: one market per window, no participants and no game state. Their prices are in index points, so every Amount in `markets[].assetPriceTerms` carries an empty `currency`.

| Field | Description |
| - | - |
| `category` | `finance` |
| `seriesSlug` | Index, family and cadence: `usa500-updown-15m`, `usa500-updown-1h`, `usa500-updown-1d`, `usa100-updown-15m`, `usa100-updown-1h`, `usa100-updown-1d`, `usa30-updown-15m`, `usa30-updown-1h`, `usa30-updown-1d`, `japan225-updown-15m`, `japan225-updown-1h`, `japan225-updown-1d` |
| `title` | The index and cadence, e.g. `USA500 Up or Down 15m`, `JAPAN225 Up or Down Hourly`, `USA30 Up or Down Daily` |
| `tags` | Taxonomy tags such as `equities`, `finance`, `indices`, `recurring`, `up-or-down`, the window (`15M`, `1H`, `daily`), the index (`usa500`, `usa100`, `usa30` or `japan225`), `hide-from-new`, and `daily-close` on daily windows |
| `markets[].subtitle` | The window, e.g. `Nov 30, 9:45AM - 10:00AM` (ET) or, for a daily, `Dec 1, 4:00PM - Dec 2, 4:00PM`. JAPAN225 prints Tokyo time with a label, e.g. `Dec 1, 10:00AM - 11:00AM JST` |
| `markets[].assetPriceTerms` | Typed terms of the window, with `asset.assetClass` `ASSET_CLASS_EQUITY`, `priceDecimals` `2` and an empty `currency` on every Amount; see [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields) |

See [Asset Up/Down Schema](https://docs.polymarket.us/trader-guide/asset-updown-schema.md) for the Institutional fields and [Equity Index FAQs](https://docs.polymarket.us/faqs/equity-index-faqs.md) for the trading hours.

### Volume & Liquidity

| Field | Description |
| - | - |
| `liquidity` | Event liquidity |
| `volume` | Total trading volume |
| `volume24hr` | 24-hour volume |
| `volume1wk` | 7-day volume |
| `volume1mo` | 30-day volume |

## Filtering Events

Query events with various filters:

```bash theme={null}
GET /v1/events?active=true&categories=sports&limit=50
```

### Common Filters

| Parameter | Type | Description |
| - | - | - |
| `active` | boolean | Filter by active status |
| `closed` | boolean | Filter by closed status |
| `archived` | boolean | Filter by archived status |
| `featured` | boolean | Filter featured events |
| `categories` | array | Filter by categories |
| `seriesId` | array | Filter by series IDs |
| `gameId` | integer | Filter by game ID |
| `ended` | boolean | Filter by ended status |
| `live` | boolean | Filter live events |
| `hasImportantUpdate` | boolean | `true` returns only events with a market that carries an `importantUpdate`. A list request returns only each game's main market, so the flagged market may not be included: use `GET /v1/markets?hasImportantUpdate=true` to list the flagged markets, or `GET /v1/events/slug/{slug}` for all of an event's markets. `false` or unset applies no filter. See [Important Market Updates](https://docs.polymarket.us/trader-guide/important-market-updates.md) |

### Date Filters

| Parameter | Type | Description |
| - | - | - |
| `startDateMin` | string | Minimum start date |
| `startDateMax` | string | Maximum start date |
| `startTimeMin` | string | Minimum start time |
| `startTimeMax` | string | Maximum start time |
| `eventDate` | string | Specific event date |
| `eventWeek` | integer | Event week number |

## Partner Events

Retrieve an event using a partner's external ID:

```bash theme={null}
GET /v1/partners/{partnerKey}/events/{externalId}
```

### Path Parameters

| Parameter | Type | Description |
| - | - | - |
| `partnerKey` | string | Partner key identifier |
| `externalId` | string | Partner's external event ID |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.