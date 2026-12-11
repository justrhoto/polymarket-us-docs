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

# List users

> Returns the users that the caller may trade on behalf of



## OpenAPI

````yaml /institutional/oapi-schemas/accounts-schema.json get /v1/users
openapi: 3.0.3
info:
  title: Accounts API
  version: v1.0.0
servers:
  - url: https://api.prod.polymarketexchange.com
    description: Production server
security:
  - bearerAuth: []
tags:
  - name: AccountsAPI
paths:
  /v1/users:
    get:
      tags:
        - Accounts
      summary: List users
      description: Returns the users that the caller may trade on behalf of
      operationId: UsersAPI_ListUsers
      responses:
        '200':
          description: A successful response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/v1ListUsersResponse'
components:
  schemas:
    v1ListUsersResponse:
      type: object
      properties:
        users:
          type: array
          items:
            type: string
        displayNames:
          type: array
          items:
            type: string
        firms:
          type: array
          items:
            type: string
        firmsDisplayNames:
          type: array
          items:
            type: string
      title: >-
        ListUsersResponse - List of exchange participant names (migrated from
        AccountsAPI)
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.