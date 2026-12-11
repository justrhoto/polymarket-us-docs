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

# Error Handling & Best Practices

> Handle errors, implement reconnection strategies, and follow best practices with Python

Learn how to handle errors gracefully, implement robust reconnection strategies, and follow production-ready best practices for gRPC streaming in Python.

## gRPC Status Codes

gRPC uses standard status codes to indicate errors. Understanding these codes is essential for proper error handling in Python.

### Common Status Codes

| Code | Name | Description | Action |
| - | - | - | - |
| `0` | `OK` | Success | Continue processing |
| `1` | `CANCELLED` | Operation canceled | Clean up resources |
| `3` | `INVALID_ARGUMENT` | Invalid request parameters | Fix request and retry. See [Request Parameters](https://docs.polymarket.us/streaming-endpoints/proto-reference.md) for details. |
| `4` | `DEADLINE_EXCEEDED` | Operation timeout | Retry with backoff |
| `7` | `PERMISSION_DENIED` | Insufficient permissions | Check account permissions |
| `14` | `UNAVAILABLE` | Service unavailable | Reconnect with backoff |
| `16` | `UNAUTHENTICATED` | Authentication failed | Refresh token and retry |

### Checking Error Codes in Python

```python theme={null}
import grpc

try:
    for response in response_stream:
        # Process response
        pass

except grpc.RpcError as e:
    status_code = e.code()

    if status_code == grpc.StatusCode.UNAUTHENTICATED:
        print("Authentication failed")
    elif status_code == grpc.StatusCode.UNAVAILABLE:
        print("Service unavailable")
    elif status_code == grpc.StatusCode.INVALID_ARGUMENT:
        print("Invalid request")
    else:
        print(f"Error: {status_code} - {e.details()}")
```

***

## Common Errors and Solutions

### 1. UNAUTHENTICATED - Authentication Failed

**Causes:**

* Invalid access token
* Expired access token
* Missing authorization metadata

### 2. UNAVAILABLE - Service Unavailable

**Causes:**

* Network connectivity issues
* Server temporarily unavailable
* Firewall blocking connection

### 3. INVALID\_ARGUMENT - Bad Request

**Causes:**

* Invalid symbol
* Invalid depth value
* Malformed request

***

## Next Steps

> [card] [Streaming Best Practices](https://docs.polymarket.us/streaming-endpoints/streaming-best-practices.md)
>
> Long-lived streams, resume tokens, the 20-stream budget

> [card] [Authentication](https://docs.polymarket.us/streaming-endpoints/authentication.md)
>
> Review authentication best practices

> [card] [Market Data Stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md)
>
> Learn about market data streaming

> [card] [Order Stream](https://docs.polymarket.us/streaming-endpoints/order-stream.md)
>
> Learn about order streaming


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.