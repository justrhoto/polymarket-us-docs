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

# Authentication

> How to get API keys and make authenticated requests.

> [!TIP]
>
> **Now through EOY, get a 70% taker rebate and our lowest API pricing**
>
> Through December 31, 2026, get a 70% rebate back on taker fees and our lowest taker pricing on Polymarket US via API - no minimum volume required. The taker rebate applies to all API taker trades (straight and combos).
>
> * **70% taker rebate.** All API taker trades use the standard taker fee coefficient Θ = 0.0695 in both the [straight](https://docs.polymarket.us/fees.md#standard-trading) and [combo fee equation](https://docs.polymarket.us/fees.md#taker-fees). 70% of the taker fees you pay on all API taker trades (straight and combos) will be rebated back.
> * **Maker rebates still apply on straights.** When your resting order on a straight is filled, you continue to earn a tiered rebate up to \~15% of the standard fee on that fill. Combo fills do not earn maker rebates. More on tiered rebates [here](https://docs.polymarket.us/fees.md).

Authenticated endpoints - trading, portfolio, and WebSocket - require an API key. Public endpoints like market data and events don't need one.

## Get your API keys

1. **Download the app** - Get the [Polymarket US app](https://apps.apple.com/us/app/polymarket/id6648798962) and create an account.

2. **Complete identity verification** - You'll be asked to verify your identity before you can trade or access the API. Once approved, you'll see a confirmation in the app.

![Approved to Start Trading](https://polymarket-upload.s3.us-east-2.amazonaws.com/approved-to-start-trading-6d9aa7abb3.png)

3. **Go to the developer portal** - Visit [polymarket.us/developer](https://polymarket.us/developer) and sign in with the same method you used in the app (Apple, Google, or email).

![Developer Portal](https://polymarket-upload.s3.us-east-2.amazonaws.com/developer-api-access-ae4cff5410.png)

4. **Create an API key** - Click to create a new key. You'll get a **Key ID** and a **Secret Key**.

![Create API Key](https://polymarket-upload.s3.us-east-2.amazonaws.com/create-api-key-825cc3e241.png)

> [!WARNING]
>
> Your secret key is shown **only once**. Copy it somewhere safe before closing the dialog.

If you need help getting set up or need an invite code to access the app, email [support@polymarket.us](mailto:support@polymarket.us).

> [!WARNING]
>
> Always sign in with the same method (Apple, Google, or email). Switching between sign-in methods may break your API key access.

***

## Using the SDK

If you're using the Python or TypeScript SDK, just pass your keys when creating the client - authentication is handled for you automatically.

```typescript TypeScript theme={null}
import { PolymarketUS } from 'polymarket-us';

const client = new PolymarketUS({
  keyId: process.env.POLYMARKET_KEY_ID,
  secretKey: process.env.POLYMARKET_SECRET_KEY,
});
```

```python Python theme={null}
import os
from polymarket_us import PolymarketUS

client = PolymarketUS(
    key_id=os.environ["POLYMARKET_KEY_ID"],
    secret_key=os.environ["POLYMARKET_SECRET_KEY"],
)
```

***

## Making raw requests

If you're not using an SDK, each request needs three headers:

| Header | Value |
| - | - |
| `X-PM-Access-Key` | Your Key ID |
| `X-PM-Timestamp` | Current time in milliseconds |
| `X-PM-Signature` | A signature generated from your secret key |

The signature is built by combining the timestamp, HTTP method, and path, then signing it with your secret key. Timestamps must be within **30 seconds** of server time.

```python theme={null}
import time, base64, requests
from cryptography.hazmat.primitives.asymmetric import ed25519

private_key = ed25519.Ed25519PrivateKey.from_private_bytes(
    base64.b64decode("YOUR_SECRET_KEY")[:32]
)

def auth_headers(method, path):
    timestamp = str(int(time.time() * 1000))
    message = f"{timestamp}{method}{path}"
    signature = base64.b64encode(private_key.sign(message.encode())).decode()
    return {
        "X-PM-Access-Key": "YOUR_KEY_ID",
        "X-PM-Timestamp": timestamp,
        "X-PM-Signature": signature,
        "Content-Type": "application/json",
    }

response = requests.get(
    "https://api.polymarket.us/v1/portfolio/positions",
    headers=auth_headers("GET", "/v1/portfolio/positions")
)
```

***

## Tips

* Store your keys in environment variables, never in code
* Don't commit keys to version control
* Revoke compromised keys immediately at [polymarket.us/developer](https://polymarket.us/developer)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.