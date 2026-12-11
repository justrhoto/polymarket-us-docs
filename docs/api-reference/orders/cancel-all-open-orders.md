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

# Cancel All Open Orders

> Submit asynchronous cancellation requests for all open orders, optionally filtered by market slugs. Confirm final states on the private order stream. If this request errors, some cancellations may still have been accepted.



## OpenAPI

````yaml /api-reference/oapi-schemas/orders-schema.json post /v1/orders/open/cancel
openapi: 3.0.1
info:
  title: Orders API
  description: >-
    Order management endpoints for trading. All endpoints require Ed25519
    signature authentication.
  version: v1.0.0
servers:
  - url: https://api.polymarket.us
security:
  - X-PM-Access-Key: []
    X-PM-Timestamp: []
    X-PM-Signature: []
tags:
  - name: Orders
paths:
  /v1/orders/open/cancel:
    post:
      tags:
        - Orders
      summary: Cancel All Open Orders
      description: >-
        Submit asynchronous cancellation requests for all open orders,
        optionally filtered by market slugs. Confirm final states on the private
        order stream. If this request errors, some cancellations may still have
        been accepted.
      operationId: OrdersService_CancelOpenOrders
      requestBody:
        description: Request to cancel all open orders
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CancelOpenOrdersRequest'
      responses:
        '200':
          description: >-
            All matching cancellation requests accepted for asynchronous
            processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CancelOpenOrdersResponse'
        '400':
          description: Bad request - invalid cancel open orders request
        '401':
          description: Unauthorized - invalid or missing authentication token
        '500':
          description: Internal server error
components:
  schemas:
    CancelOpenOrdersRequest:
      type: object
      properties:
        slugs:
          type: array
          items:
            type: string
          description: >-
            List of market slugs to filter by. If empty, cancels all open
            orders.
      description: Request to cancel all open orders
    CancelOpenOrdersResponse:
      type: object
      properties:
        canceledOrderIds:
          type: array
          items:
            type: string
          description: >-
            Order IDs accepted for asynchronous cancellation. Confirm final
            states on the private order stream.
      description: Response containing order IDs accepted for cancellation
  securitySchemes:
    X-PM-Access-Key:
      type: apiKey
      in: header
      name: X-PM-Access-Key
      description: >-
        Your API key ID (UUID). Generate at
        [polymarket.us/developer](https://polymarket.us/developer).
    X-PM-Timestamp:
      type: apiKey
      in: header
      name: X-PM-Timestamp
      description: >-
        Unix timestamp in milliseconds. Must be within 30 seconds of server
        time.
    X-PM-Signature:
      type: apiKey
      in: header
      name: X-PM-Signature
      description: >-
        Base64-encoded Ed25519 signature of `timestamp + method + path`. See
        [Authentication](/api/authentication) for details.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.