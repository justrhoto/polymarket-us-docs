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

# Reconciliation

> How to keep a correct local mirror of orders, positions, and cash — and the read APIs that anchor it.

Your integration maintains a local projection of each participant's orders, positions, and cash. This page describes the operating pattern that keeps that projection correct, and the read APIs that anchor it to authoritative state.

## The operating pattern

**Streams are the system of record; reads are anchors.** The firm-scoped [Drop Copy execution and position streams](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md) drive your projection in real time. Unary reads exist for discovery, user-driven views, and reconciliation — they are not polling feeds.

* **Replay before new work.** Persist a stream response's `resume_token` only after every record in it is durably applied. Reconnect with the last committed token; deduplicate replayed events by stable exchange IDs.
* **Single active subscriber.** Run one leader-elected consumer per firm, environment, and stream. Followers take over from the durable cursor — never one subscription per pod, and never one stream per customer. How to open and hold those streams: [Streaming Best Practices](https://docs.polymarket.us/streaming-endpoints/streaming-best-practices.md).
* **Reconcile after gaps.** After an outage: resume and replay the streams first, then compare your projections against the reads below, and surface freshness caveats rather than presenting incomplete state as final.
* **No cron pollers.** Reads are triggered by onboarding, user views, bounded workflow recovery, reconnect reconciliation, or an incident — not recurring schedules.

> [!NOTE]
>
> **A process restart is not a cold start.** Resume from your persisted checkpoint against your existing local database — don't re-run the unary reads below.

"Cold start" means true first contact for a firm/account/environment your integration has never seen before — no persisted `resume_token` or `resume_time`, and no local projection to reconcile against. If you already persist your checkpoint, a restart just reconnects with it and keeps applying deltas to the state you already have, deduplicating anything replayed. Only a genuine no-checkpoint start (or a checkpoint too old to resume) falls back to the reads below.

## Reconciliation reads

The anchors are the standard gRPC read APIs — the same `polymarket.v1` services documented under [Institutional API](https://docs.polymarket.us/grpc-api/overview.md), called with your partner credentials over TLS with a Bearer token. Full message definitions are in the [proto download](https://docs.polymarket.us/grpc-api/overview.md); the tables below map each reconciliation concern to its RPC.

> [!WARNING]
>
> **These are low-volume anchors, not a data-access layer.** Every RPC below is rate-limited per firm and must not be polled.

The correct architecture is **stream-first**: build your local database from [Drop Copy](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md) and [Order Stream](https://docs.polymarket.us/streaming-endpoints/order-stream.md), serve reads from that database, and call these RPCs only for cold-start hydration, point-in-time queries, and gap recovery — never as a substitute for a subscription. See [Rate Limits](https://docs.polymarket.us/trader-guide/rate-limits.md) for the full list; `SearchOrders`, `SearchExecutions`, and `SearchTrades`, for example, are capped at 12 requests/minute, and sustained call volume against any of these endpoints will get throttled.

### Cash balances — `polymarket.v1.PositionAPI`

An account balance is the authoritative cash figure for one account and currency, plus the risk context used to size orders — see [Balance Data](https://docs.polymarket.us/institutional/positions/overview.md#balance-data) for the full field reference.

| RPC | Use |
| - | - |
| `GetAccountBalance` | Authoritative cash balance for one account and currency. Returns `balance` plus risk context: `buying_power`, `capital_requirement`, `excess_capital`, `unsettled_funds`, `margin_requirement`, `open_orders`, and an `update_time`. |
| `ListAccountBalances` | All currencies for one account in one call. |

This balance read is the authoritative confirmation to take before initiating a [`WITHDRAWAL` transfer](https://docs.polymarket.us/partners/funding/deposits-withdrawals#withdrawals) — confirm the participant's free cash covers the amount (net of accrued vendor fees) before creating the transfer.

#### Stream it instead

> [!TIP]
>
> **Streaming equivalent:** no dedicated balance-push stream exists — derive live balances from [Balance Ledger](#cash-ledger-polymarket-v1-fundingapi) deltas instead of polling this RPC.

* Apply `CreateBalanceLedgerSubscription` entries (`before_balance` / `after_balance`) to your projection as they arrive.
* Reserve `GetAccountBalance` / `ListAccountBalances` for a true first-time cold start and the pre-withdrawal confirmation above.
* On an ordinary restart, resume from the last `update_time` you persisted and keep applying deltas to the balance you already have — don't re-fetch it.

### Positions — `polymarket.v1.PositionAPI`

A position tracks net quantity, cost basis, and realized P\&L for one account and symbol — see [Position Data](https://docs.polymarket.us/institutional/positions/overview.md#position-data) for the full field reference.

| RPC | Use |
| - | - |
| `ListAccountPositions` | Positions for one account, optionally filtered by `symbol`. Supports point-in-time queries via `as_of_time` (timestamp) or `as_of_date` (end of trade date) for after-the-fact reconciliation. Each `Position` carries net position, bought/sold quantities, cost, realized value, and `update_time`; the response carries `available_position` per row. |

#### Stream it instead

> [!TIP]
>
> **Streaming equivalent:** `CreatePositionChangeSubscription` on the [Drop Copy stream](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md) keeps positions current in real time.

* Call `ListAccountPositions` to hydrate a brand-new projection (true cold start) or to answer point-in-time (`as_of_time` / `as_of_date`) queries a stream can't answer — not on every process restart.
* A restarting service persists its position projection alongside the stream's `resume_token` and reconnects with that token; a routine restart is never a reason to re-fetch positions.

### Orders — `polymarket.v1.ReportAPI`

An order carries its full lifecycle state — quantity, price, fills, and status — see [Order Message Structure](https://docs.polymarket.us/streaming-endpoints/order-stream.md#order-message-structure) for the full field reference (the same fields these reads return).

| RPC | Use |
| - | - |
| `SearchOrders` | Paginated order search with filters for `order_id`, `clord_id`, `accounts`, `symbol`, time range, trade-date range, and order state (`order_state_filter`; use it to list open orders after an outage). Set `with_last_execution` to get each order's latest execution inline. |
| `GetOrder` | Single order by ID. |
| `SearchExecutions` / `SearchTrades` | Execution- and trade-level detail when reconciling fills rather than order state. |

#### Stream it instead

> [!TIP]
>
> **Streaming equivalent:** `CreateOrderSubscription` on the [Order Stream](https://docs.polymarket.us/streaming-endpoints/order-stream.md) is snapshot **and** stream on one connection — no unary call is needed for cold start.

* Open with the default `snapshot_only: false`; the first message carries a `snapshot` of every currently-open order, then `update` messages push executions continuously.
* This request carries no `resume_token`, so a restart simply reconnects and gets a fresh snapshot for free — there's no checkpoint to persist for this one.
* Reserve `SearchOrders` / `GetOrder` for one-off lookups the live snapshot doesn't cover (e.g. a specific historical/closed order by ID).
* Drop Copy's execution and Trade Capture Report subscriptions, by contrast, carry a `resume_token` and no snapshot — hydrate firm-wide historical fills once via `SearchExecutions` / `SearchTrades` on true cold start, then resume the stream with the persisted token on every subsequent restart instead of re-querying.

### Cash ledger — `polymarket.v1.FundingAPI`

A ledger entry records a single cash-balance change with its before/after amounts — see [BalanceLedgerEntry Fields](https://docs.polymarket.us/institutional/funding/overview.md#balanceledgerentry-fields) for the full field reference.

| RPC | Use |
| - | - |
| `GetAccountBalanceLedger` | Paginated, typed ledger of every cash balance change (deposits, withdrawals, fills, fees, adjustments) with before/after balances — see the [Funding reference](https://docs.polymarket.us/institutional/funding/overview.md) for entry types and query semantics. |
| `CreateBalanceLedgerSubscription` | The streaming counterpart with replay — see [Balance Ledger Stream](https://docs.polymarket.us/streaming-endpoints/balance-ledger-stream.md). |

The cash ledger is where every [transfer](https://docs.polymarket.us/partners/funding/transfers.md) (deposits, withdrawals, vendor fee collections), fill, exchange fee, and settlement credit lands with before/after balances — it is the platform-side record your funding entity's books reconcile against, per account.

#### Stream it instead

> [!TIP]
>
> **Streaming equivalent:** `CreateBalanceLedgerSubscription` *is* the streaming equivalent here — it replays from `resume_time` and then pushes new entries live.

* Use `GetAccountBalanceLedger` only for paginated historical lookups and CSV exports, not as a live feed.
* Persist the `update_time` of the last applied entry and pass it back as `resume_time` on reconnect — a restart resumes the stream from that point, it does not re-run history from the beginning.

#### Firm-wide ledger consumption

The ledger subscription is **per-account** — one fully-qualified account per stream — and concurrent ledger streams per firm are tightly capped. Opening one stream per customer does not scale and is not the intended pattern.

> [!NOTE]
>
> **COMING SOON — firm-wide balance ledger subscription.** A firm-scoped subscription that delivers ledger entries for **all accounts under your Firm** on a single stream — with the same `resume_time` replay semantics and `entry.account` on every row for routing — is planned. The final consumption pattern will be documented when it ships; contact [institutional@polymarket.com](mailto:institutional@polymarket.com) if your rollout depends on it.

Until then, cover the firm-wide need with the surfaces that are already firm-scoped:

* **Executions and positions:** the [Drop Copy streams](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md) are firm-wide — one execution stream and one position stream cover every account's trading activity.
* **Cash events:** drive per-account cash projections from your own transfer records (you initiate every deposit, withdrawal, and fee collection) plus firm-wide execution data, and reconcile against `GetAccountBalanceLedger` / CSV export per account on a batch cadence — not with per-account live streams.

> [!NOTE]
>
> **Decoding fees on fills.** Commission fields on execution reports are fixed-point notional units, scaled by both `price_scale` and `fractional_quantity_scale` — see [Fees on execution reports](https://docs.polymarket.us/partners/orders/data-model.md#fees-on-execution-reports) before reconciling fill-level fees against the [fee schedule](https://docs.polymarket.us/fees.md).

> [!NOTE]
>
> **Joining orders to fees and funding.** For orders placed through the partner order API, the `clord_id` on execution streams is the **partner-assigned** `order.clord_id` from [`CreateVendorOrder`](https://docs.polymarket.us/partners/orders/create-order), and the execution account is the same DCM identifier supplied as `order.account`. `SearchOrders` filters by `clord_id` directly. Keep the exchange `order_id` as the canonical venue identifier: it and your `clord_id` are the join keys on the [Vendor Fees report](https://docs.polymarket.us/partners/funding/vendor-fees.md#the-vendor-fees-report). Persist the create response's correlation fields so ledger rows, stream events, fee records, and transfers all join cleanly.

## Related pages

> [card] [Transfers](https://docs.polymarket.us/partners/funding/transfers.md)
>
> The cash-movement API these reads gate.

> [card] [Drop Copy Stream](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md)
>
> The firm-scoped execution stream that drives your projection.

> [card] [Order Stream](https://docs.polymarket.us/streaming-endpoints/order-stream.md)
>
> Real-time order and execution updates for your accounts.

> [card] [Rate Limits](https://docs.polymarket.us/trader-guide/rate-limits.md)
>
> Per-endpoint limits for the reads on this page.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.