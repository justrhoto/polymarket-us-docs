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

# Streaming Best Practices

> Keep gRPC streams long-lived. One Drop Copy per firm. Persist resume_token after you apply. Do not cancel mid-replay.

Use **long-lived gRPC streams** for continuous updates on Polymarket US. Keep the stream open and apply each message. For market data, `snapshot_only=true` requests provide a one-time snapshot instead.

> [!WARNING]
>
> **A short deadline on Drop Copy is not a reconnect strategy.**
>
> Opening `CreateDropCopySubscription` every few seconds and cancelling it a few seconds later never catches up. Each reconnect starts a replay from your last `resume_token`. If you cancel before that replay finishes, the next connect starts the same replay again.
>
> Do not put a 5–10 second deadline on a streaming RPC. Do not open one Drop Copy stream per order. The request has no order id.

> [card] One Drop Copy
>
> Empty `symbols` is the whole firm. One leader-elected consumer per environment.

> [card] Commit, then resume
>
> Persist `resume_token` only after every execution in that batch is durable. Dedup on `execution.id`.

> [card] 20 streams total
>
> The 20 concurrent-stream budget is pooled across **all** gRPC subscriptions, not 20 per RPC.

## How many streams

| RPC | Typical use | Why |
| - | - | - |
| `CreateDropCopySubscription` | **1** per firm per environment | Firm-wide executions. `symbols=[]` is all symbols. There is no order-id filter. |
| `CreateTradeCaptureReportSubscription` | **1** | Same shape as Drop Copy. |
| `CreatePositionChangeSubscription` | **1** | Firm-wide position changes. |
| `CreateInstrumentStateChangeSubscription` | **1** | Instrument state updates. See [Snapshot vs resume](#snapshot-vs-resume). |
| `CreateOrderSubscription` | **1** | Empty `symbols` is all symbols for the requested accounts. **No** per-stream symbol cap. |
| `CreateMarketDataSubscription` | Based on symbol coverage and redundancy needs | Stay within the [symbol limit](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#symbol-limit) and shared concurrent-stream limit. See [Market data streams](#market-data-streams). |
| `BiDirectionalStreamMarketData` | For frequently changing symbol sets | Add or remove symbols on the same connection; batch changes to reduce repeated books. |
| `CreateBalanceLedgerSubscription` | 1 **per account** | Per-account today. Each one counts toward 20. Do not open one per customer at scale. |
| `StreamRFQEvents` | 1 | New opens are limited to **1 per firm per second**. |

Full numbers: [Rate Limits](https://docs.polymarket.us/trader-guide/rate-limits.md#grpc-streaming).

> [!TIP]
>
> For large symbol sets and redundancy considerations, see [Market data streams](#market-data-streams). The **20** concurrent-stream budget is shared by Drop Copy, orders, ledger, RFQ, and market data.

## Market data streams

When a market data stream opens, it sends the current book for the subscribed symbols, followed by ongoing updates. Intermediate book states may be superseded if the client is reading too slowly.

Up to **three full-universe streams per firm** may be held concurrently, within the shared [20-stream budget](https://docs.polymarket.us/trader-guide/rate-limits.md#grpc-streaming).

* **Choose streams and symbols for your application.** Avoid rapidly opening streams, requesting unused symbols, and excessive duplication across streams. Duplicate subscriptions resend the same data and count toward the shared [concurrent-stream limit](https://docs.polymarket.us/trader-guide/rate-limits.md#grpc-streaming).
* **Keep streams open.** Except for `snapshot_only=true` requests, market data streams should remain open to receive continuous updates. Reconnect if the stream ends or [heartbeats go silent](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#heartbeats).
* **Request the depth you need.** If your application needs fewer price levels, consider `depth=1`, `5`, or `10`. Leaving `depth` unset or at `0` returns the full book. Request `unaggregated` when you need individual orders.
* **Choose how to follow listings.** `CreateMarketDataSubscription` with `symbols=[]` or `["*"]` [automatically adds new single-leg listings](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#new-listings), and is useful when an explicit list would approach the **50,000-symbol cap**. Multi-leg instruments need an explicit symbol list within the cap.
* **Batch symbol changes.**
* **Refresh symbol lists periodically.** Remove terminated symbols when refreshing your list. Expired instruments can still send settlement updates until termination; expiry alone is not a reason to drop them. See [unknown-symbol handling](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#unknown-symbols) when reopening a named-symbol subscription.
* **Keep the receive loop fast.** Read in one loop and process updates elsewhere. On `CreateMarketDataSubscription`, [slow readers](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#slow-readers) can skip intermediate book states and receive the latest book for each symbol. If client flow control blocks a server send for five minutes, that stream closes with `UNAVAILABLE`. This five-minute rule does not apply to `BiDirectionalStreamMarketData`.

## Snapshot vs resume

Not every stream starts with a snapshot. Do not copy a snapshot client onto Drop Copy.

| Stream | On connect | After a drop |
| - | - | - |
| Drop Copy / trade capture / position change | **No snapshot.** Live (or replay from token). | Pass the last **committed** `resume_token`. Dedup `execution.id` / trade id. |
| Order stream | Snapshot of open orders, then updates. No `resume_token`. | Reconnect. Take the new snapshot. |
| Market data | Snapshot, then updates (`snapshot_only: false`). | Reconnect. Take the new snapshot. |
| [Instrument state change](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md#starting-and-resuming) | Instrument state updates; confirm snapshot and resume support for your endpoint. | Reconcile current states with `ListInstruments`; confirm resume support before using a checkpoint. |
| Balance ledger | Replay from `resume_time`, then live. | Pass the last applied `update_time`. |

Unary reads (`SearchExecutions`, `SearchTrades`, `GetOrderBook`) are **anchors**, not a substitute for the stream. See [Reconciliation](https://docs.polymarket.us/partners/reconciliation.md).

## The reconnect-cancel loop

```mermaid theme={null}
flowchart TD
  A[Open CreateDropCopySubscription with a behind resume_token] --> B[Server starts replay from that token]
  B --> C{Client deadline 5-10s?}
  C -->|Cancel| D[Stream ends Canceled]
  D --> E[Client opens again immediately]
  E --> A
  C -->|Keep open| F[Replay finishes]
  F --> G[Live executions]
  G --> H[Persist token after each applied batch]
```

> [accordion] What goes wrong
>
> A behind `resume_token` is normal after a restart. The server replays from that point up to live. Replay can take longer than a few seconds.
>
> If the client sets a short RPC deadline, or a 10-second “no message means dead” timer that fires during replay, it cancels the stream. The next connect uses the same behind token. Replay starts over. You never reach live, and the exchange keeps replaying.

> [accordion] What to do instead
>
> 1. Open **one** Drop Copy stream with `symbols=[]`.
> 2. Do **not** set a per-RPC timeout of a few seconds.
> 3. Apply each batch, then persist `response.resume_token`.
> 4. On `UNAVAILABLE` or a real disconnect, back off and reconnect with that token.
> 5. Treat `CANCELLED` you caused (process restart, deadline) as your bug, not a signal to hammer reconnect.

## Knowing you are caught up

An execution Drop Copy stream opened with a `resume_token` or `resume_time` delivers the backlog first. A fill for an order you just placed arrives only after the replay reaches it. The fill is not missing — it is queued behind older executions. If you do not need past executions, open the stream with neither field. See [Resume semantics](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md#resume-semantics).

The stream sends no explicit caught-up message. Use this heuristic:

1. Compare each execution's `transact_time` with your wall clock.
2. While replaying, `transact_time` lags well behind now.
3. Replay is complete once `transact_time` is close to now and responses start arriving with a `resume_token` but no executions (heartbeats during quiet periods).

`transact_time` is ordered per symbol, not across symbols, so judge the trend rather than a single execution.

> [!NOTE]
>
> **Not every order produces a fill.** A fill-or-kill order that cannot fill in full reports `EXECUTION_TYPE_NEW` followed by `EXECUTION_TYPE_EXPIRED`, with no fill. A consumer that waits only for fills never sees an outcome for it. Handle every [execution type](https://docs.polymarket.us/streaming-endpoints/order-stream.md#execution-types).

## Do / don't

> [tab] Drop Copy
>
> | Do | Don't |
> | - | - |
> | One long-lived `CreateDropCopySubscription` per environment | One stream per order, per user, or per pod |
> | `symbols=[]` for the firm | Fan out a stream per symbol “to go faster” |
> | Persist `resume_token` **after** durable apply | Persist the token, then crash before apply |
> | Dedup on `execution.id` | Assume exactly-once delivery |
> | Reconnect only after the TCP/gRPC stream actually died | Cancel at 5–10s and open again |
> | Leader-elect if you run many replicas | Every replica opens the same stream |

> [tab] Market data
>
> | Do | Don't |
> | - | - |
> | Use live streams for continuous updates and `snapshot_only: true` for one-time snapshots | Close and reopen a live stream after each update |
> | Stay within the [symbol limit](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#symbol-limit) per `CreateMarketDataSubscription` | Send a longer list and expect a stream (that is `INVALID_ARGUMENT`) |
> | [KeepAlive](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) every 30–60 min on **bidirectional** MD | Send keepalive on server-streaming MD (not used there) |

> [tab] Orders and ledger
>
> | Do | Don't |
> | - | - |
> | One `CreateOrderSubscription` with empty `symbols` | Copy the market-data symbol cap onto orders |
> | Reconnect order stream and take the snapshot | Look for an order-stream `resume_token` (there isn't one) |
> | One ledger stream per **account** you must watch live | One ledger stream per customer when you have thousands of accounts |
> | Persist ledger `update_time` as `resume_time` | Re-fetch the full ledger on every process restart |

> [!NOTE]
>
> `CreateOrderSubscription` has no per-stream symbol cap. A market-data list over the [symbol limit](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#symbol-limit) is `INVALID_ARGUMENT`. Hitting `RESOURCE_EXHAUSTED` on a stream is the **20 concurrent-stream** budget, ingress rate, or a too-large message — not the symbol cap. Details: [Order stream](https://docs.polymarket.us/streaming-endpoints/order-stream.md).

## Limits that matter here

| Limit | Value | If you exceed it |
| - | - | - |
| Concurrent gRPC streams per firm | **20** pooled | `RESOURCE_EXHAUSTED` |
| Ingress (client → server), all streams | 100 msg/s, 1-minute average | Throttle / reject |
| Egress (server → client) | Unlimited | — |
| Explicit symbols per `CreateMarketDataSubscription` | 50,000 ([details](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#symbol-limit)) | `INVALID_ARGUMENT` |
| `StreamRFQEvents` new opens | 1/sec | Open-rate limit |
| Access token lifetime | 24 hours (86400 seconds) | Refresh **credentials** before expiry. Do not cancel a healthy stream to rotate JWT. |

See [Rate Limits](https://docs.polymarket.us/trader-guide/rate-limits.md#grpc-streaming) and [Authentication](https://docs.polymarket.us/streaming-endpoints/authentication.md).

> [!WARNING]
>
> Access tokens expire in **24 hours**. Cache the token and refresh it in the background before `expires_in`. Use the new token on the **next** connect. Do not tear down a live stream to re-auth. The streaming RPC is authenticated when it starts.

## Client shape

### Wrong

```python theme={null}
# Short deadline on a streaming RPC. Cancels during replay.
stub.CreateDropCopySubscription(
    request,
    metadata=metadata,
    timeout=10,  # seconds — too short for replay
)
```

```python theme={null}
# One stream per order. CreateDropCopySubscription has no order id.
for order_id in open_orders:
    stub.CreateDropCopySubscription(request, metadata=metadata)
```

### Right

```python theme={null}
import random
import time
import grpc
from polymarket.v1 import dropcopy_pb2
from polymarket.v1 import dropcopy_pb2_grpc

# last_token: bytes persisted after the previous batch was applied
# persist_resume_token / refresh_auth_metadata / apply_batch: your code

def run_dropcopy(stub, metadata, last_token: bytes, apply_batch):
    request = dropcopy_pb2.CreateDropCopySubscriptionRequest(
        resume_token=last_token or b"",
        symbols=[],  # whole firm
    )
    # No per-RPC timeout. The stream is the session.
    stream = stub.CreateDropCopySubscription(request, metadata=metadata)
    for response in stream:
        apply_batch(response.executions)          # durable write + dedup execution.id
        if response.resume_token:
            last_token = bytes(response.resume_token)
            persist_resume_token(last_token)      # only after apply succeeded
        yield last_token

def connect_forever(stub, metadata, last_token: bytes, apply_batch):
    backoff = 1
    while True:
        try:
            for last_token in run_dropcopy(stub, metadata, last_token, apply_batch):
                backoff = 1  # A delivered message resets consecutive-failure backoff.
        except grpc.RpcError as e:
            if e.code() == grpc.StatusCode.UNAUTHENTICATED:
                metadata = refresh_auth_metadata()
                continue
            if e.code() != grpc.StatusCode.UNAVAILABLE:
                raise
        # Spread reconnects after both clean closure and UNAVAILABLE.
        time.sleep(random.uniform(backoff / 2, backoff))
        backoff = min(backoff * 2, 30)
```

`apply_batch` must be idempotent. Delivery is **at-least-once**. Use `execution.id` (and `trade_id` on fills) as the unique key.

## FIX Drop Copy

If you consume fills on FIX instead of gRPC, that is **one** Drop Copy session, not a gRPC stream per order. See [FIX Drop Copy](https://docs.polymarket.us/institutional/fix-api/fix-drop-copy-overview.md). Do not run a reconnecting gRPC Drop Copy **and** a FIX DC session against the same work unless you can dedup.

## Related

> [card] [Drop Copy stream](https://docs.polymarket.us/streaming-endpoints/dropcopy-stream.md)
>
> Executions, trade capture, state change, positions

> [card] [Reconciliation](https://docs.polymarket.us/partners/reconciliation.md)
>
> Streams first, unary reads as anchors

> [card] [Market data stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md)
>
> Symbol cap, snapshot vs live, keepalive

> [card] [Rate limits](https://docs.polymarket.us/trader-guide/rate-limits.md)
>
> 20 streams, 100 msg/s ingress, RFQ open rate


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.