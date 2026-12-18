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

# IBs

> Introducing Brokers building a trading experience on Polymarket US.

Introducing Brokers (IBs) integrate with Polymarket US using the **same workflow and APIs as ISVs** — the difference is regulatory, not technical. Start with [Your Role](https://docs.polymarket.us/partners/your-role.md) and the [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md) for the build path; this page covers the IB-specific agreement and regulatory requirements.

> [!NOTE]
>
> **Audience: business, legal, and compliance teams.** This page is about IB eligibility and regulatory obligations. Developers can go straight to the [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md).

## Overview

> [card] [IB Participant Agreement](https://drive.google.com/uc?export=download\&id=18wye7vrDbXUdNpYMRrilXE92-KrUdz0P)
>
> Download the IB Participant Agreement for Polymarket Exchange

Polymarket US partners with licensed Introducing Brokers (IBs) to provide customers access to prediction markets on our platform. Polymarket US reviews all IB applications and may approve, deny, or condition applications at its discretion in an impartial and transparent manner. Decisions are communicated in writing with specified rationale. IBs may request reconsideration within 28 business days. To learn more about becoming an Introducing Broker with Polymarket US, please contact **[institutional@polymarket.com](mailto:institutional@polymarket.com)**

## How IBs integrate

The technical integration is identical to an ISV's — same APIs, same workflow. Follow the standard path:

> [card] [Your Role](https://docs.polymarket.us/partners/your-role.md)
>
> What you do, what Polymarket US does, and what you never handle.

> [card] [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md)
>
> The recommended order to build your integration.

> [!NOTE]
>
> **Funding.** Participant trading accounts are funded by your funding entity via [Partner Funding](https://docs.polymarket.us/partners/funding/overview.md) *(Beta)*.

> [!WARNING]
>
> **The requirements below are regulatory obligations** specific to Introducing Brokers — they apply *in addition to* the technical integration above.

## Requirements

To become an IB with Polymarket US, you must:

* Be a U.S.-based entity in good standing
* Hold current CFTC registration as an Introducing Broker
* Be a member of the National Futures Association (NFA)
* Maintain adequate financial resources per CFTC Rule 1.17
* Execute an IB Agreement with Polymarket US
* Designate a supervisor responsible for all employee trading activities
* Maintain written compliance and supervisory policies per NFA Compliance Rule 2-9
* Submit annual Business Continuity and Disaster Recovery plans that coordinate with Polymarket US systems

IBs must provide their customers with:

* Current and complete copy of Polymarket US Rulebook
* Terms and conditions for all listed contracts
* Rules and mechanisms for executing transactions
* Updates on new products, rule changes, and platform modifications
* All information relevant to platform operations

IBs are also required to:

* Ensure customers clear through an FCM that is a clearing member, or are Self-Clearing Members
* Maintain and enforce NFA-compliant compliance policies
* Provide compliance documentation to Polymarket US, CFTC, or NFA upon request

Approved IBs receive:

* Access to intermediate customer transactions on Polymarket US
* Rights to distribute market data to customers under data distribution agreements
* API access for trading and account management

IB customers must:

* Adhere to both IB procedures and Polymarket US rules
* Acknowledge the Rulebook and Source Agency Prohibition before placing orders
* Use clearing services through an FCM or be a Self-Clearing Member
* Disclose all accounts if trading through multiple IBs
* Follow all position limits across all accounts


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.