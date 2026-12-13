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

> Read the important_update note on a market before you quote it: where it appears, how to filter for it, and how to handle it

An **important update** is a short note we attach to a market when something about it needs explaining before you trade it. For example:

> Clarification: this 2nd Half market includes overtime if it is played, as its rules state.

The text is written for a human to read, not for your code to branch on. Treat it as a prompt to have someone look at the market, not as a machine-readable flag.

**An important update does not change contract terms.** Each instrument's rule text still governs settlement.

We add them sparingly, and we do not flag everything: a market with no important update may still have changed in the ordinary course. A rescheduled game whose start time moves, for instance, gets no important update. Keep reading the market's own fields — start time, rules, state — as usual.

The markets that carry one right now are listed under [Changelog > Important Market Updates](https://docs.polymarket.us/important-market-updates.md).

> [!WARNING]
>
> **Recommendation:** if a market has an important update, read it before you start or resume quoting that market. The exchange does not halt the book or reject orders when a market carries an important update, so nothing will stop you trading one you have not read — which is why it is worth wiring into your own checks.

## Where It Appears

The same text is available from the Institutional API and the Retail API.

| Surface | Field | When there is no update |
| - | - | - |
| Institutional API reference data ([List Instruments](https://docs.polymarket.us/data-guide/reference-data.md), `POST /v1/refdata/instruments`) | `important_update` key in the instrument's `metadata` map | The key is absent or its value is empty |
| Retail API market objects (`GET /v1/markets`, `GET /v1/market/slug/{slug}`, `GET /v1/market/id/{id}` and the markets nested in `GET /v1/events`) | `importantUpdate` on the market | The field is absent |

Treat an absent key, an empty string and `null` the same way: the market has no important update.

```json Institutional API: instrument metadata (excerpt) theme={null}
{
  "metadata": {
    "event_id": "nba-den-mem-2026-11-11",
    "market_sport_type": "basketball_team_second_half_winner",
    "important_update": "Clarification: this 2nd Half market includes overtime if it is played, as its rules state."
  }
}
```

```json Retail API: market (excerpt) theme={null}
{
  "question": "Will the DEN Nuggets win the second half vs the MEM Grizzlies?",
  "importantUpdate": "Clarification: this 2nd Half market includes overtime if it is played, as its rules state."
}
```

The text is plain text, not Markdown or HTML. Render it as plain text. It is at most 500 characters and can contain line breaks.

## Finding Markets with an Update

The Retail API can filter on it with `hasImportantUpdate=true`. `false` or no parameter applies no filter.

| Request | Returns |
| - | - |
| `GET /v1/markets?hasImportantUpdate=true` | Only markets that carry an important update |
| `GET /v1/events?hasImportantUpdate=true` | Only events with a market that carries an important update. A list request returns only each game's main market, such as the moneyline, so the flagged market may not be in the event. Fetch the event with `GET /v1/events/slug/{slug}` to get all its markets |

```bash theme={null}
curl "https://gateway.polymarket.us/v1/markets?hasImportantUpdate=true&active=true&closed=false&limit=50"
```

To list every market with an update, use `GET /v1/markets`. Page through the results with `limit` and `offset`, and add `active=true&closed=false` to see open markets only.

Institutional API clients read the `important_update` key from the instrument metadata returned by List Instruments.

## An Update Can Change or Be Removed

An important update can be added to a market that is already trading, its text can change, and it can be removed. Re-read reference data or market data to pick up changes, and:

* Treat **new or changed text** as unread, even if you read an earlier version for the same market.
* Treat a **removed** update (key absent or empty, field absent) as no update. The notice no longer applies to that market.
* Record the exact text you acknowledged, not just the market ID. If you only track "I've seen this market," a revised update will read as already seen and nobody will look at it.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.