> ## Documentation Index
> Fetch the complete documentation index at: https://docs.polymarket.us/llms.txt
> Use this file to discover all available pages before exploring further.

# Equity Index FAQs

> Frequently asked questions about trading USA500, USA100, USA30 and JAPAN225 Index Value Contracts on Polymarket US

## General Rules

### What kinds of equity index contracts are offered?

Polymarket US offers Event Contracts that settle on the value of four equity indices: "USA500 Market Hours Index Value Contracts" (product `IVCUSFHMH`), "USA100 Market Hours Index Value Contracts" (product `IVCUSOHMH`), "USA30 Market Hours Index Value Contracts" (product `IVCUSTMH`) and "JAPAN225 Market Hours Index Value Contracts" (product `IVCNKMH`). One automated market family is listed on a recurring schedule:

| Family | Question | Cadence |
| - | - | - |
| Up/Down | Will the value of the USA500 index (USA100, USA30, JAPAN225) close the window at or above its open? | 15-minute and 1-hour windows during the regular trading session of each index's stock exchange, and a daily window from one trading day's close to the next |

The markets are titled "USA500 Up or Down 15m", "USA100 Up or Down Hourly", "USA30 Up or Down Daily", "JAPAN225 Up or Down 15m" and so on. There are no 5-minute windows, and no Above/Below, Price Range or One-Touch markets on the indices yet.

> [!NOTE]
>
> USA500, USA100, USA30 and JAPAN225 Up/Down windows are listed in production from the date announced in the [changelog](https://docs.polymarket.us/changelog.md). For the fields that identify each market, see [Asset Up/Down Schema](https://docs.polymarket.us/trader-guide/asset-updown-schema.md).

> [!WARNING]
>
> Index values are in **index points**, not dollars or yen. The price to beat, the pending price to beat, the settlement price, the live price and the price history of an index are all index levels, such as `7340.90`. On the Retail API every one of these Amounts carries an empty `currency`. Show a plain number at the market's decimals (`assetPriceTerms.priceDecimals`, or `asset_price_decimals` on the Institutional API). Never label it USD or JPY.

### How are equity index contracts settled?

Every window settles on one of Chainlink's index price data streams for the index's regular trading session:

| Market | Chainlink stream | Calculated during | Feed ID |
| - | - | - | - |
| USA500 | `US500/USD-Streams-RegularHoursEquityPrice` | The US regular trading session | `0x000b53c3a2f4f14b56da4b9142c7f7a93e8dc1488e3cbeeed692cf831a85a221` |
| USA100 | `US100/USD-Streams-RegularHoursEquityPrice` | The US regular trading session | `0x000bc79faa6d0125757aae787f1a4aaa2217d30e71c05897f7ead0775c3ceb24` |
| USA30 | `US30/USD-Streams-RegularHoursEquityPrice` | The US regular trading session | `0x000bca3161b4ae226274b3029a403df5d599533a42f4fcba509ec544d7954162` |
| JAPAN225 | `225.JP/JPY-Streams-JP-EquityPrice` | Tokyo Stock Exchange trading hours | `0x000b7f29d5679edbe2d98013d931ad48724687d3dd41caa971a9a245b580753b` |

The open value is the value in the stream's mid field for the window's exact start second, and the close value is the value for its exact end second. These are **single values, not averages**. A report for any other second never stands in for one.

Chainlink's data provider calculates each value from the prices of the stocks in the index. **It is not the official level published by the index's administrator, including its official opening or closing level.** Only values published while the stream marks the market as open count. Values from other sources have no effect on settlement.

Each window's rules state these terms in two paragraphs and link the product terms: [USA500](https://polymarketexchange.com/files/product-terms/IVCUSFHMH.pdf), [USA100](https://polymarketexchange.com/files/product-terms/IVCUSOHMH.pdf), [USA30](https://polymarketexchange.com/files/product-terms/IVCUSTMH.pdf) and [JAPAN225](https://polymarketexchange.com/files/product-terms/IVCNKMH.pdf). JAPAN225 rules state every time in Tokyo time (JST). USA100 rules end with a third paragraph:

> QCX LLC d/b/a Polymarket US is not affiliated with, and has no ownership interest in or control over, any of the Sources referenced herein. Polymarket US is not affiliated with Nasdaq and neither Nasdaq nor any of its affiliates sponsor or endorse Polymarket US or its products in any way. Neither this Contract, nor any other Contract on Polymarket US, is sponsored, endorsed, sold or promoted by Nasdaq.

### What unit are the values in?

Index points. The `USD` or `JPY` in a stream's name does not convert the value, so a JAPAN225 value is not a yen price and a USA500 value is not a dollar price. On the Retail API, `priceToBeat`, `pendingPriceToBeat` and `settlementPrice` carry `"currency": ""`, and so does each price history series of an index. Show the value as a plain number. The contracts themselves pay \$1.00 per contract, as every contract on the exchange does.

### How are values rounded?

Every index window carries 2 decimal places: `asset_price_decimals` (Institutional API) and `assetPriceTerms.priceDecimals` (Retail API) are `2`. The exchange rounds the published value half up to the nearest hundredth of an index point. It never truncates it.

| Markets | Decimals | Rounding |
| - | - | - |
| USA500, USA100, USA30, JAPAN225 | 2 | 0.005 rounds up to 0.01, so 7340.905 becomes 7340.91 |

The decimals are the same on 15-minute, 1-hour and daily windows. Always read the decimals on the window, and show and compare every value of a window at those decimals, so the value you see is the value that settles.

### How do ties work?

A window whose close value equals its open value, after rounding, settles **Up**.

### When does settlement occur?

A window settles once Chainlink has written the closing value to its DataStore, usually about a minute after the window ends. The instrument's expiration is set 30 minutes after the end time to leave time for resolution. Trading ends at the end time regardless.

### Can a market settle early?

No. Every window settles at its stated end time.

### What happens if a value is missing?

A window settles only on the value Chainlink publishes for its exact start and end seconds. It never settles on a neighbouring second, a last known value or any other fallback.

* If the closing value has not been published, the window is held and does not settle.
* If the opening value has not been published, the window trades without a confirmed price to beat until it is. If it arrives in the last 15 seconds of the window or later, the window never shows a confirmed price to beat, but it still settles on the published open value. A [pending price to beat](#what-is-the-pending-price-to-beat) can show in the meantime. It is for display only.
* If a value is still missing 60 minutes after the window ends, the exchange settles the window manually, under the product terms.

Under the product terms, the window settles on the first qualifying value for that exact second that Chainlink publishes by the contract's Expiration, at most 7 days after the window ends. If no such value is published by then, the window settles **Down**. This Expiration comes from the product terms. It is not the instrument's expiration, which the exchange sets 30 minutes after the end time.

### What happens if a value is wrong?

Under the product terms, if Chainlink publishes a value that is clearly wrong because of a technical or operational error, the exchange postpones settlement for up to 7 calendar days. If Chainlink publishes a corrected value in that time, the window settles on it. If not, the exchange starts its Contract Outcome Review Process.

### Do equity index contracts trade around the clock?

No. Each index lists 15-minute and 1-hour windows only inside the regular trading session of its stock exchange, on that stock exchange's trading days. The daily windows run from one close to the next; see [How do the daily windows work?](#how-do-the-daily-windows-work). The 15-minute and 1-hour windows:

| Index | Stock exchange session | 15-minute windows | 1-hour windows |
| - | - | - | - |
| USA500, USA100, USA30 | NYSE, 9:30 AM to 4:00 PM ET | 9:45 AM to 4:00 PM ET, 25 a day | 10:00 AM to 4:00 PM ET, 6 a day |
| JAPAN225 | Tokyo Stock Exchange, 9:00 to 11:30 and 12:30 to 15:30 JST | 9:15 to 11:30 and 12:45 to 15:15 JST, 19 a day | 10:00 to 11:00 and 13:00 to 15:00 JST, 3 a day |

* No 15-minute or 1-hour window starts in the first 15 minutes after an open. The first 15-minute window starts at 9:45 AM ET, and the first 1-hour window at 10:00 AM ET. In Tokyo the reopen after lunch counts as an open, so the afternoon starts at 12:45 JST.
* 15-minute windows start on the quarter hour and 1-hour windows on the hour.
* A 15-minute or 1-hour window is listed only if it lies wholly inside one session. None spans the overnight close, the weekend or the Tokyo lunch break.
* The JAPAN225 stream closes at 15:25 JST, when the Tokyo closing auction starts. So the last JAPAN225 windows end at 15:15 JST (15-minute) and 15:00 JST (1-hour).
* No window opens or closes on a Saturday or Sunday in the stock exchange's own time zone.

Tokyo has no daylight saving time. Until US daylight saving time starts on Sunday, March 14, 2027, the JAPAN225 windows run from 7:15 PM to 9:30 PM ET and from 10:45 PM to 1:15 AM ET, starting on the evening before the Tokyo trading day, and the JAPAN225 daily runs from 1:25 AM to 1:25 AM ET. From that date they run one hour later in ET. Event slugs and `interval_start` use UTC, as on every market.

The exchange's trade-day roll at 5:00 PM ET applies as on every other market.

### What happens on holidays and early closes?

Each index follows the official calendar of its stock exchange: NYSE for USA500, USA100 and USA30, and the Tokyo Stock Exchange (JPX) for JAPAN225. On a day its stock exchange is closed, no window of that index opens or closes. The daily window that closes on the next trading day runs from the last close before the holiday.

NYSE full closes scheduled today, with no USA500, USA100 or USA30 window opening or closing:

| Date | Holiday |
| - | - |
| December 25, 2026 | Christmas Day |
| January 1, 2027 | New Year's Day |
| January 18, 2027 | Martin Luther King, Jr. Day |
| February 15, 2027 | Washington's Birthday |
| March 26, 2027 | Good Friday |
| May 31, 2027 | Memorial Day |
| June 18, 2027 | Juneteenth (observed) |
| July 5, 2027 | Independence Day (observed) |
| September 6, 2027 | Labor Day |
| November 25, 2027 | Thanksgiving Day |
| December 24, 2027 | Christmas Day (observed) |

On an NYSE early-close day the session ends at 1:00 PM ET. The last 15-minute window runs from 12:45 to 1:00 PM ET and the last 1-hour window from 12:00 to 1:00 PM ET. That day's daily window ends at 1:00 PM ET, and the next daily opens then. Early closes scheduled today:

| Date | Holiday | Early close (ET) |
| - | - | - |
| December 24, 2026 | Christmas Eve | 1:00 PM |
| November 26, 2027 | Day after Thanksgiving | 1:00 PM |

JPX full closes scheduled today, with no JAPAN225 window opening or closing. The dates are Tokyo trading days, which start on the previous evening in ET:

| Date (JST) | Holiday |
| - | - |
| December 31, 2026 | Year-end holiday |
| January 1, 2027 | New Year's Day |
| January 11, 2027 | Coming of Age Day |
| February 11, 2027 | National Foundation Day |
| February 23, 2027 | Emperor's Birthday |
| March 22, 2027 | Vernal Equinox Day (observed) |
| April 29, 2027 | Showa Day |
| May 3, 2027 | Constitution Memorial Day |
| May 4, 2027 | Greenery Day |
| May 5, 2027 | Children's Day |
| July 19, 2027 | Marine Day |
| August 11, 2027 | Mountain Day |
| September 20, 2027 | Respect for the Aged Day |
| September 23, 2027 | Autumnal Equinox Day |
| October 11, 2027 | Sports Day |
| November 3, 2027 | Culture Day |
| November 23, 2027 | Labor Thanksgiving Day |
| December 31, 2027 | Year-end holiday |

The Tokyo Stock Exchange has no early closes. Changes to either calendar are announced in the [changelog](https://docs.polymarket.us/changelog.md).

### How do I know when the next window opens?

Every window carries the start of the next window of the same length: `asset_next_window_start` on the Institutional API and `assetPriceTerms.nextWindowStart` on the Retail API. It equals the window's end while the session continues. It points past the session close, the Tokyo lunch break, the weekend or a holiday when trading closes after the window. For example, the JAPAN225 1-hour window from 10:00 to 11:00 JST points to 13:00 JST. A daily window points to its own end, because the next daily opens at its close. It always reflects the current holiday calendar.

### What happens during scheduled maintenance?

15-minute and 1-hour windows that would overlap a scheduled exchange maintenance are not listed. Daily windows are unaffected and are listed as usual. See [Trading Hours](https://docs.polymarket.us/learn/trading/access-and-limits/trading-hours.md) for the recurring maintenance window.

## Market Families

### How do Up/Down markets work?

Each window is its own market. A window opens for trading at its start time, not before. The open value is published as the "price to beat" (`price_to_beat` on the Institutional API, `assetPriceTerms.priceToBeat` on the Retail API) once Chainlink has written it to its DataStore, usually about a minute after the start. So for roughly the first minute a window trades without a confirmed price to beat. This is by design. A [pending price to beat](#what-is-the-pending-price-to-beat), for display only, usually shows in the meantime. At the end time, the close value is taken the same way. The long side of the contract pays \$1.00 when the close is greater than or equal to the open; otherwise the short side pays.

15-minute windows are listed about 12 hours ahead and 1-hour windows about 24 hours ahead, inside the sessions above. Each daily window is listed about 24 hours before it opens.

### What is the pending price to beat?

It is an early view of the open value, for display only. About 1 to 2 seconds after a window starts, the window usually shows a pending price to beat: the value in Chainlink's data stream for the exact start time, rounded like the price to beat. It is in index points, like the price to beat. Usually about a minute later, the confirmed price to beat arrives and is shown in its place.

* **It can be absent.** If Chainlink has no report for the exact start time, no pending value shows, and the window waits for the confirmed price to beat.
* **It can differ from the confirmed price to beat in rare cases.** The window always settles on the confirmed price to beat, never on the pending one.

On the Institutional API it is `pending_price_to_beat`; on the Retail API it is `assetPriceTerms.pendingPriceToBeat`. When the confirmed value arrives, the Retail field returns to `null`, but the Institutional key stays on the instrument. The Retail field is also `null` on assets where a pending price is not shown. Show the confirmed value whenever it is present.

### How do the daily windows work?

Each daily window runs from the close of the previous trading day to the close of this trading day:

| Index | Daily window | On an early close |
| - | - | - |
| USA500, USA100, USA30 | 4:00 PM ET to 4:00 PM ET | Ends at 1:00 PM ET |
| JAPAN225 | 15:25 JST to 15:25 JST, when the stream stops for the Tokyo closing auction | The Tokyo Stock Exchange has no early closes |

There is one daily per trading day of the index's stock exchange. A daily spans the nights, weekends and holidays when the market is closed, and it trades through them. Monday's daily runs from Friday's close, and the daily after a holiday runs from the last close before it. For example, the USA500 daily that closed at 1:00 PM ET on Friday, November 27, 2026, an early close, opened at 4:00 PM ET on Wednesday, November 25, because NYSE was closed on Thanksgiving.

The price to beat of a daily is the index value at the previous close. That is the same value the previous daily and that session's last 15-minute and 1-hour windows close on. It is published about a minute after the close, like any other price to beat. The value at 4:00:00 PM ET or 15:25:00 JST is the stream's value for that second, not the official closing level of the index, which the closing auction sets afterwards.

Each daily is listed about 24 hours before it opens, so the next daily is listed before the current one closes and opens the moment it closes. Its next window start is its own end.

## Finding the Markets

### How do I find equity index markets on the Retail API?

Filter by category, `GET /v1/markets?categories=finance&closed=false`, then select markets whose `assetPriceTerms.asset.assetClass` is `ASSET_CLASS_EQUITY`. Their `assetPriceTerms.asset.symbol` is `usa500`, `usa100`, `usa30` or `japan225`. A client that accepts only `ASSET_CLASS_CRYPTO` and `ASSET_CLASS_COMMODITY` never finds these markets. `closed=false` returns only the window that is trading now in each series. Upcoming windows are listed as closed until they start, so request them without `closed=false`, or by slug. Their events use the series `usa500-updown-15m`, `usa500-updown-1h`, `usa500-updown-1d`, `usa100-updown-15m`, `usa100-updown-1h`, `usa100-updown-1d`, `usa30-updown-15m`, `usa30-updown-1h`, `usa30-updown-1d`, `japan225-updown-15m`, `japan225-updown-1h` and `japan225-updown-1d`.

Each market carries a typed `assetPriceTerms` object with the window, the price to beat, the decimals (`priceDecimals`) and, once known, the settlement price. Its `assetName`, `priceUnit` and `contractMonth` are empty. See [Asset Price Market Fields](https://docs.polymarket.us/api-reference/market/overview.md#asset-price-market-fields). Price history is available from `GET /v1/asset-prices/history` with `equity:usa500`, `equity:usa100`, `equity:usa30` or `equity:japan225`, the same endpoint as crypto and commodities, with no authentication; see [Asset Prices](https://docs.polymarket.us/api-reference/asset-prices/overview.md).

### How do I find equity index instruments on the Institutional API?

Filter reference data by clearing symbol: `POST /v1/refdata/instruments` with `{"clearingSym": "IVCUSFHMH-INDICES"}` for USA500, `IVCUSOHMH-INDICES` for USA100, `IVCUSTMH-INDICES` for USA30 or `IVCNKMH-INDICES` for JAPAN225, or by series such as `{"eventSeries": "usa500-updown-15m"}`. Identify the market from `asset_market_type` and `asset_class` and the other fields documented in [Asset Up/Down Schema](https://docs.polymarket.us/trader-guide/asset-updown-schema.md). Never parse the symbol.

The reference data list is served from a cache, so a newly stamped `price_to_beat`, `pending_price_to_beat` or `asset_settlement_price` can take up to an hour to appear there. Read fresh prices from the Retail market endpoints, and the final settlement from `GET /v1/instruments/{symbol}/settlement`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.