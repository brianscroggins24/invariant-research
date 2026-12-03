---
page_id: PLATFORM-0003
title: Polymarket US
page_type: platform
status: reviewed
created_at: 2026-09-09
updated_at: 2026-12-03
sources:
  - SRC-0046
  - SRC-0047
  - SRC-0048
  - SRC-0050
  - SRC-0051
  - SRC-0052
  - SRC-0053
  - SRC-0054
  - SRC-0056
  - SRC-0060
  - SRC-0061
  - SRC-0062
  - SRC-0063
  - SRC-0064
  - SRC-0065
  - SRC-0066
  - SRC-0067
  - SRC-0068
  - SRC-0079
  - SRC-0080
  - SRC-0081
  - SRC-0086
  - SRC-0087
  - SRC-0088
  - SRC-0089
  - SRC-0090
  - SRC-0091
  - SRC-0094
  - SRC-0095
related_pages:
  - PLATFORM-0001
tags:
  - polymarket-us
  - public-market-data
  - rest-order-book
---

# Polymarket US

## Scope and Freshness

This page separates public and retail data from institutional REST and gRPC. The December 3 refresh adds institutional access and current retail evidence. The earlier September and October captures remain historical where replaced. The active retail source set also retains the September introduction, authentication and event-market guide and October order and fractional contract captures. No page-level publication dates are stated for those earlier API captures. Review on 2026-11-08 is not a new retrieval date or verification of current operations. All mutable findings remain capture-date scoped; announced effective dates are not evidence of implementation.

Keep this scope distinct from the [international CLOB synthesis](polymarket.md). Do not transfer its outcome-token identifiers, authentication, order-book ordering, settlement, or collateral assumptions into US behavior. This is a research boundary, not a claim that the international documentation is incorrect.

## Market discovery by API product

**Institutional gRPC is a push-discovery option.** On `CreateMarketDataSubscription`, both `symbols=[]` and `symbols=["*"]` follow the current non-combo universe and automatically add new single-leg listings while the stream is open. Multi-leg instruments need an explicit symbol list. Opening books arrive per symbol, interleaved with live updates for other symbols. There is no documented globally complete opening-book barrier. The documented named request cap is 50,000, and up to three full-universe streams per firm share a pooled 20-stream limit. These are capture-date documentation, not staging observations. [SRC-0060, lines 42–97, CLM-0235–0236; SRC-0066, lines 31–75, CLM-0248–0249]

**A book is not evidence that trading is open.** `MarketDataUpdate.state` is optional. Use institutional `POST /v1/refdata/instruments` with `symbols:[symbol]` for exact-symbol resolution, including current state, timing and instrument-specific metadata. For enumeration the same request documents `states` and pagination (50 default, 1,000 maximum). `INSTRUMENT_STATE_OPEN` permits continuous order entry and matching. Do not treat pending, preopen without continuous matching, suspended or halted as open. The state-change RPC sends transitions only, not a starting snapshot. Seed with `ListInstruments` and follow `CreateInstrumentStateChangeSubscription`. It accepts one of an applied resume token or a resume time on reconnect. Keep tokens from applicable empty responses, reload current state if the token expires, and do not treat the list-to-stream handoff as atomic. A state replay does not replay books. [SRC-0060, lines 609–628, 729–759; SRC-0064, lines 279–342, 422–456, CLM-0245–0246; SRC-0065, lines 49–86, CLM-0247; SRC-0066, lines 65–77]

**Access is product-specific.** Institutional streams use provisioned Auth0 credentials and bearer JWTs. Book RPCs require `read:marketdata`. Reference and instrument-state access require `read:instruments`. The state and market data streams do not require participant context or KYC as documented for those methods, which does not establish entitlement. The gRPC guide differentiates `grpc-api.preprod.polymarketexchange.com:443` from `grpc-api.prod.polymarketexchange.com:443`, with distinct Auth0 domains. Institutional REST preproduction is `https://api.preprod.polymarketexchange.com` in the reference guide, and production is `https://api.prod.polymarketexchange.com` in the operation schema. Neither host is a retail sandbox. Confirm actual entitlements before testing. The retail gateway exemption is for public REST. Retail WebSocket keys and institutional credentials are not interchangeable. The institutional historical trade-statistics endpoint requires participant context and `read:reports`, and candles or trade reports do not provide a book replay. [SRC-0060, lines 11–15; SRC-0061, lines 17–39; SRC-0065, lines 18–24; SRC-0088, lines 78–94, CLM-0292; SRC-0062, lines 34–121, 214–229, CLM-0242–0243; SRC-0063, lines 17–64, CLM-0244; SRC-0064, lines 279–287]

**Retail WebSocket is a named-slug subscription.** The API-key-authenticated `wss://api.polymarket.us/v1/ws/markets` accepts an array of market slugs (documented maximum 100 per subscription). Full market data returns top levels plus statistics, with best bid first and lowest offer first. Lite returns prices and does not supply the full depth ladder. The trade subscription publishes trade messages, not just last-trade statistics. The page does not document an all-listings subscription. For retail, public REST catalog reconciliation remains the fallback when the slug is not yet known, without assuming a listing-push or replay guarantee. [SRC-0068, lines 13–149, 179–212, CLM-0251–0253; SRC-0063, lines 57–64]

## Native grouping and rule metadata

Retail event IDs, event slugs, market IDs and market slugs are separate fields. Retail events contain a markets array, and their market slugs are the keys in retail book requests. Institutional reference data instead uses an instrument `symbol`, along with event, series and product metadata. The December ASTATC changelog explicitly says retail slugs follow institutional instrument IDs for that change. A similar-looking slug is not a universal key, and there is no general documented mapping from retail IDs to institutional symbols. Distinguish institutional `metadata.event_id` from `eventAttributes.eventId` and preserve the native values. A current response can show group membership as returned, not when membership started or ended. Two distinct venue creation times returned by one response are not two separate observations. Event-list responses are documented as primary-market-only when available after the October change. Use event detail for the full event, requesting `groups=true` for separate groups with `marketIds` and optional parent links. The event can contain multiple markets and groups, and a group multiple markets. Neither exclusivity nor history is guaranteed. The published institutional Atlanta–Charlotte example has symbols `atc-mls-atl-clt-2026-03-22-draw` and `atc-mls-atl-clt-2026-03-22-atl` under event `mls-atl-clt-2026-03-22`, series MLS and product ATC. The example does not link retail IDs or show observation times. [SRC-0048, Event and Market Relationships, CLM-0202–0203; SRC-0061, lines 35–118, CLM-0239–0240; SRC-0067, Complete Hierarchy, Instrument ID Format and Complete Metadata Reference, CLM-0250; SRC-0081, lines 14–46 and 229–241, CLM-0278–0279; SRC-0090, lines 25–55 and 766–794, CLM-0295]

Institutional reference data shows instrument `description`, event question/display fields and `metadata.instrument_rules`, as well as current state and creation/update timestamp fields in the instrument operation schema. The instrument-state RPC is specifically a trading-state notification, not a contract-term or membership change subscription. Reference-data guidance calls changes infrequent in general. It does not quantify change frequency for any specific field. Revalidate metadata and compare revisions as a research design proposal. Retail metadata separates title, subtitle, description and status from nullable typed `assetPriceTerms` in supported automated families and the short `rulesDisclaimer`, which is not full contract prose. The slug-operation prose says crypto-only, but the nested schema also describes commodity assets. Handle that as a documented discrepancy. Contract specifications may change under the exchange rulebook, including settlement date or payout condition, with notices to participants and the Commission under the stated conditions. That does not establish API notice delivery or a rate of edits. A changed title is not necessarily a changed settlement condition. [SRC-0061, lines 45–118, 214–269, CLM-0240–0241; SRC-0064, lines 279–316; SRC-0065, instrument schema; SRC-0086, Rule 10.3, p. 80, CLM-0289; SRC-0089, lines 96–99, 165–197, 279–291 and 386–496, CLM-0293]

## Book recovery and quantity inputs

- Institutional book messages carry explicit buy bids and sell offers. Aggregated depth is the default, `unaggregated` requests raw book orders, and depth 0 requests all levels. Decode integer prices and quantities using the instrument's respective scales, with a reported zero quantity scale treated as one. Resolve absent scales from qualified instrument reference rather than using a universal scale. A hidden book is not an empty tradable book. `transact_time` is the server update timestamp, not a cross-symbol sequence. Optional last-trade price/quantity report the latest trade, not a lossless tape. [SRC-0060, lines 48–60, 609–678, CLM-0235, CLM-0237–0238]
- Institutional bidirectional subscriptions can modify named symbols and document an application no-op keepalive after subscription, distinct from the server heartbeat. Institutional unidirectional market data has a server heartbeat every 30 seconds even during data flow. Slow readers may skip intermediate states and receive the latest book per symbol. A blocked send for five minutes closes that RPC with `UNAVAILABLE`. That rule does not apply to the bidirectional RPC. Reconnect and take per-symbol fresh snapshots. No market-data resume token or sequence marker is documented in this message contract, so a disconnect or slow reader cannot identify an individual missed book message. A heartbeat is not evidence of every book transition. [SRC-0060, lines 82–104, 317–369, 609–628; SRC-0066, lines 51–77]
- The retail WebSocket overview describes periodic JSON heartbeats and exponential-backoff reconnect, but gives no cadence or replay protocol. The overview uses snake_case fields and numeric types, while the Markets guide uses camelCase and named enums. Resolve the wire-format conflict on the actual product. [SRC-0080, lines 29–77, 92–133, CLM-0276–0277; SRC-0068, lines 33–149]
- Retail full-book examples show USD amounts, decimal contract quantities and `transactTime`. Debouncing batches changes. The market channel page shows no sequence scope, slow-reader bound, snapshot/delta marker or replay guarantee. Do not infer a universal snapshot protocol or exact completeness from the example, and do not size from the lite feed. [SRC-0068, lines 33–149, 179–212]
- For candidate sizing, match the side and executable levels of the intended action, honor the documented instrument-specific tick and minimum quantity, and validate increments and fees separately. Retail Get Market by Slug exposes nullable `minimumTradeQty`, `orderPriceMinTickSize` and `feeCoefficient`, which are evidence inputs rather than a complete policy. [SRC-0089, lines 126–130, 213–217, 247–253, CLM-0294] Visible book depth is a bound on displayed quantity at observation, not a fill guarantee. See the fee and fractional documentation below for the distinction between an announced policy and per-market applicability. For cross-book coexistence, see [Kalshi’s overlap test](kalshi.md#book-coverage-and-cross-market-overlap).

## Retail access and environments

- The introduction separates the authenticated API at `https://api.polymarket.us` from public market data at `https://gateway.polymarket.us`. It explicitly exempts the public gateway from API-key requirements and includes order books in that surface. [SRC-0046, CLM-0200]
- Authentication prose explicitly exempts public market data and events, while requiring keys for trading, portfolio, and WebSockets. [SRC-0047, CLM-0201]
- The book operation declares the gateway as a production server, `security: []`, and no operation-level security override. [SRC-0091, lines 18–40]
- The retail evidence does not establish a staging/demo gateway, environment equivalence, failover safety, actual account eligibility, or successful authenticated access. Absence here is not proof that no staging environment exists.

The authentication page also says identity verification precedes API access in its onboarding instructions, and that each raw request needs headers. Preserve that broad wording alongside the explicit public exemption. Interpretation: those paragraphs describe the authenticated workflow; the introduction and book operation provide more specific support for public book requests. This does not establish optional authentication or authorize a credential fallback. [SRC-0047, lines 9-41 and 72-106; SRC-0046, lines 32-46; SRC-0091, lines 18–40]

API-key onboarding describes app account creation, identity verification, developer-portal sign-in using the same method, and a Key ID plus one-time-visible Secret Key. These instructions neither require creating a key for public capture nor prove the scope of any credential. [SRC-0047, CLM-0202]

## Identifiers and Operation

Events have one or more markets. A market slug identifies an order-book request. An event URL is therefore insufficient to assume a particular market slug or outcome selection; a complete slug grammar is not supplied. [SRC-0048, CLM-0203]

The documented operation is `GET https://gateway.polymarket.us/v1/markets/{slug}/book`, with a required string path parameter. The response list includes HTTP 200 with a JSON schema, 404 for market not found, and 500 for an internal server error. This is not a complete runtime failure catalogue. [SRC-0091, lines 18–57]

## Native Response Structure

The response defines `marketData`, containing `marketSlug`, `bids`, `offers`, `state`, `stats`, and `transactTime`. Book entries define `px` and string `qty`; price refers to an Amount with `value` and `currency`. The timestamp is declared a date-time string, not a freshness or synchronization guarantee. [SRC-0091, lines 58–92 and 171–185]

The response, MarketData, and BookEntry schemas do not list their properties as required. Amount does explicitly require `value` and `currency`. Requiring an identity or a complete ladder before accepting a capture would therefore be a local engineering restriction, not a documentary claim that every successful response includes those fields. [SRC-0091, lines 58–92 and 171–185, CLM-0296]

Amount.value is declared a string with decimal format and a decimal-string description, but its example is the unquoted number `123.45`. The December refresh preserves this discrepancy and removes the previous deprecation marker on lastPriceSample. It does not guarantee that field is present. [SRC-0091, lines 166–178, CLM-0296] It does not prove that either wire type is always emitted, that both are accepted, or that the decimal format defines a complete lexical grammar. [SRC-0091, lines 171–185, CLM-0296]

## Order and Execution Semantics

These are the captured order-route semantics. The November changelog announces separate v2 endpoints and YES-denominated BID and ASK prices on that version. Do not apply these existing route schemas to Orders v2 without a route-specific review. [SRC-0081, lines 58–69]

- The concept guide describes one YES instrument per market, with selling YES economically equivalent to buying NO, and order prices referring to YES. The price guide calls bids buy orders, offers sell orders, and BBO the highest bid/lowest offer. These conceptual descriptions do not establish a complete mapping from every raw-book entry or alternate order encoding into trusted payoff exposure. [SRC-0050, CLM-0208, lines 9–22; SRC-0051, CLM-0211, lines 21–34]
- IOC is described as filling available quantity and canceling the remainder; FOK must fill entirely or not at all. Those are per-order policies, not cross-order atomicity or quantitative latency guarantees. The API's maker-only flag rejects an order that would immediately match. [SRC-0050, CLM-0209; SRC-0052, CLM-0214]
- The authenticated Create Order request accepts either intent or outcomeSide plus action, with the latter taking priority. Its quantity field is number/double, Amount.value is a decimal string with required currency, and Execution.lastShares is a string. These types must not be collapsed into the public book's schema or one universal numeric wire type. [SRC-0052, CLM-0213–0216, lines 73–102, 144–159, 227–286]
- An Execution event can be a fill, cancel, reject or other event; it must not automatically be counted as a fill. Synchronous execution can wait up to maxBlockTime, but that option does not establish measured latency or a complete history at timeout. [SRC-0052, CLM-0215–0216]
- Get Order exposes original quantity, cumulative filled quantity and remaining unfilled quantity as number/double properties. NEW is accepted/resting; PENDING_NEW and PENDING_CANCEL mean received but not yet processed. Property declarations without a required list are not universal field-presence guarantees. [SRC-0053, CLM-0217–0218, lines 68–97 and 229–251]
- Cancel Order requires a path order ID and request body; its marketSlug property lacks a required declaration, and success has an empty response schema. It does not supply canceled quantity, prior fills or processing time. Conceptual terminal-state shorthand must not be read as cancellation reversing earlier fills. [SRC-0054, CLM-0219–0220; SRC-0050, lines 44–52]

## Contract Increments and Cash Sizing

The October capture says most US markets use 0.01-contract steps while a small number, mostly futures, remain whole-contract-only. Dollar-amount purchases include the fee, round down to the market's step and leave unused funds in cash. The numerical example explicitly excludes fees. Do not infer a specific market's increment, a universal fractional rule, or a complete multi-price fee-inclusive sizing algorithm. [SRC-0056, CLM-0225–0226, lines 9–32; SRC-0052, lines 73–78]

## Fee Evidence and Effective Periods

- The current page announces a 70% taker rebate on straight trades via API from November 21, 2026 at 00:01 ET through December 31, on gross fees at base coefficient 0.0695. It describes the special combo change as pending. This is neither a reduced cash charge at every fill nor a claim about any particular market or account. [SRC-0079, lines 9–18, CLM-0273]
- The November 25, 2026 at 21:45 ET schedule separates API base fees from app/web volume tiers (coefficients 0.11, 0.10, 0.09 and 0.0695). Coefficient can depend on account onboarding, override, venue channel, role and time. Confirm applicability at order insertion. Distinguish ongoing tier rebates from the temporary API announcement and do not assume stacking. [SRC-0079, lines 20–54, 81–114, CLM-0274]
- Standard rounding still uses nearest-cent half-even, with separate cumulative and per-fill treatment. Combo pricing uses its own curve on the combo execution as a whole, with no maker rebate. October numbers and rollout notices in SRC-0055 are historical, not the current schedule. [SRC-0079, lines 258–262, 311–346, CLM-0275; SRC-0055, CLM-0221–0224]
- The fractional concept page still describes 0.01-contract steps on most markets and whole contracts on some. The rulebook permits fractional units and gives a default quote increment of 0.001 dollars unless contract terms specify otherwise. Neither is a particular market's applicability evidence. The November retail changelog distinguishes rejected excess price precision from quantity precision that may be truncated. [SRC-0056, lines 9–32, CLM-0225–0226; SRC-0086, Rule 10.1(a,c), p. 79; SRC-0089, lines 126–130, 213–217, 247–253; SRC-0081, lines 126–131, CLM-0280]

## Interpretation and Boundaries for Downstream Use

The following are research interpretations, not implementation authorization:

- A public US capture adapter should be treated as distinct from an international CLOB adapter; merely changing a hostname would not reconcile identifiers and schemas.
- Preserve received native fields, exact numeric representations, and ordering. Conceptual YES/buy/sell descriptions above do not settle a complete raw-book/alternate-encoding-to-outcome mapping. Do not infer sorting, duplicate aggregation, economic meaning of empty arrays, atomicity, freshness, or cross-venue synchronization. [SRC-0091, lines 58–92 and 171–185, CLM-0296]
- A bounded schema-first policy could require decimal strings and reject numeric values while retaining raw evidence. That is a proposed engineering policy under uncertainty, not resolution of the example discrepancy. Any broader wire-type support requires an explicit contract.
- Local required-field, identifier, numeric grammar, currency, size, timeout, and failure policies must be stated as local choices. Public authentication evidence does not authorize account access, orders, trading, or automatic credential fallback.
- A capture is acquisition evidence, not a trusted historical observation, relationship, opportunity, execution decision, or trading permission.

## Remaining Dependencies

Choose the retail or institutional adapter, confirm actual staging access, and test catalog-to-state reconciliation, quiet initial books, combo handling, retail wire typing, missed coverage and stale depth. A two-observation group trace requires an entitled capture, not just two creation times in one response. Runtime availability and actual responses require a separately authorized trial. Order interpretation additionally needs an explicit, supported price/outcome mapping, applicable market increments and time-scoped fees for the exact use. Latency distributions, queue position, cancellation-race outcomes, and complete fill-history reconciliation remain unestablished here. Documentary lifecycle descriptions do not authorize capture-to-history or capture-to-analysis trust transfer. This page does not activate a milestone or authorize production requests.

## Storage and data rights

Targeted private retention of IDs, titles, rule text, quotes and raw messages is a design assumption pending confirmation, with no inferred right to post-close replay, bulk history, redistribution or hosted-model transfer. Identify the exact acquisition channel, account and controlling terms first.

- The QC Tech App terms effective October 23, 2026 cover the ISV front end and its related sites, portals and APIs, with direct and intermediary App paths. They limit App-data use to personal noncommercial trading-related purposes, restrict redistribution, scraping, bulk downloading and commercialization absent express licensing, and restrict training, fine-tuning and improving AI/ML. They do not separately settle hosted inference-only processing, or which unauthenticated public-gateway activities those terms cover. [SRC-0087, §§1–5 and 7(c),(h),(i), CLM-0290–0291]
- The exchange Rulebook makes Participants and ISVs subject to data-access criteria and separately imposes a public data publication obligation. Neither is a use license. A data-only institutional grant and any signed account or intermediary agreement need separate review. Do not apply retail App rules to a permissioned feed by inference. [SRC-0086, Rules 3.16(a) and 5.10(a), pp. 44 and 57, CLM-0288]

- The published individual and entity participant forms govern their respective System access, not every retail request or a standalone market-data-only license. They require API conformance and written approval for live production and limit redistribution of System data to what PMUS expressly permits. Neither proves what any operator accepted. Get the executed agreement covering the specific route and use, including any processor permissions. [SRC-0094, §§I.19, I.22, pp. 2–3, CLM-0300; SRC-0095, §§I.21, I.24, p. 3, CLM-0301]

## Source Summaries

- [API Introduction](../source-summaries/SRC-0046-polymarket-us-introduction.md): CLM-0200.
- [Authentication](../source-summaries/SRC-0047-polymarket-us-authentication.md): CLM-0201–0202.
- [Events and Markets](../source-summaries/SRC-0048-polymarket-us-events-and-markets.md): CLM-0203.
- [Historical September Get Market Book](../source-summaries/SRC-0049-polymarket-us-get-market-book.md) preserves the earlier schema and dated claims.

- [Orders & Trading](../source-summaries/SRC-0050-polymarket-us-orders-and-trading.md): CLM-0208–0210.
- [Prices & Market Data](../source-summaries/SRC-0051-polymarket-us-prices-and-market-data.md): CLM-0211–0212.
- [Create Order](../source-summaries/SRC-0052-polymarket-us-create-order.md): CLM-0213–0216.
- [Get Order](../source-summaries/SRC-0053-polymarket-us-get-order.md): CLM-0217–0218.
- [Cancel Order](../source-summaries/SRC-0054-polymarket-us-cancel-order.md): CLM-0219–0220.
- [Historical October Fee Schedule](../source-summaries/SRC-0055-polymarket-us-fee-schedule.md) preserves the earlier schedule and dated claims.
- [Fractional Contracts](../source-summaries/SRC-0056-polymarket-us-fractional-contracts.md): CLM-0225–0226.

## December capture summaries

- [Polymarket US Institutional Market Data Stream](../source-summaries/SRC-0060-polymarket-us-institutional-market-data-stream.md) — SRC-0060, CLM-0235–CLM-0238.
- [Polymarket US Institutional Reference Data](../source-summaries/SRC-0061-polymarket-us-institutional-reference-data.md) — SRC-0061, CLM-0239–CLM-0241.
- [Polymarket US Institutional Streaming Authentication](../source-summaries/SRC-0062-polymarket-us-institutional-stream-authentication.md) — SRC-0062, CLM-0242–CLM-0243.
- [Polymarket US Data Guide Overview](../source-summaries/SRC-0063-polymarket-us-data-guide-overview.md) — SRC-0063, CLM-0244.
- [Polymarket US Drop Copy Stream](../source-summaries/SRC-0064-polymarket-us-institutional-dropcopy-state.md) — SRC-0064, CLM-0245–CLM-0246.
- [Polymarket US Institutional List Instruments](../source-summaries/SRC-0065-polymarket-us-institutional-list-instruments.md) — SRC-0065, CLM-0247.
- [Polymarket US Institutional Streaming Best Practices](../source-summaries/SRC-0066-polymarket-us-institutional-streaming-best-practices.md) — SRC-0066, CLM-0248–CLM-0249.
- [Polymarket US Institutional Asset Naming Conventions](../source-summaries/SRC-0067-polymarket-us-institutional-asset-naming.md) — SRC-0067, CLM-0250.
- [Polymarket US Retail Markets WebSocket](../source-summaries/SRC-0068-polymarket-us-retail-markets-websocket.md) — SRC-0068, CLM-0251–CLM-0253.
- [Polymarket US Fee Schedule, December 2026 capture](../source-summaries/SRC-0079-polymarket-us-fee-schedule-2026-12-03.md) — SRC-0079, CLM-0273–CLM-0275.
- [Polymarket US Retail WebSocket Overview](../source-summaries/SRC-0080-polymarket-us-retail-websocket-overview.md) — SRC-0080, CLM-0276–CLM-0277.
- [Polymarket US API Changelog](../source-summaries/SRC-0081-polymarket-us-changelog.md) — SRC-0081, CLM-0278–CLM-0280.
- [Polymarket US Exchange Rulebook, September 30, 2026](../source-summaries/SRC-0086-polymarket-us-exchange-rulebook-2026-09-30.md) — SRC-0086, CLM-0288–CLM-0289.
- [QC Tech Polymarket App Terms and Conditions](../source-summaries/SRC-0087-polymarket-us-tech-app-terms.md) — SRC-0087, CLM-0290–CLM-0291.
- [Polymarket US Institutional gRPC Overview](../source-summaries/SRC-0088-polymarket-us-institutional-grpc-overview.md) — SRC-0088, CLM-0292.
- [Polymarket US Get Market by Slug](../source-summaries/SRC-0089-polymarket-us-get-market-by-slug.md) — SRC-0089, CLM-0293–CLM-0294.
- [Polymarket US Get Event by Slug](../source-summaries/SRC-0090-polymarket-us-get-event-by-slug.md) — SRC-0090, CLM-0295.
- [Polymarket US Get Market Book, December 2026 capture](../source-summaries/SRC-0091-polymarket-us-get-market-book-2026-12-03.md) — SRC-0091, CLM-0296.
- [Polymarket US Individual Participant Agreement](../source-summaries/SRC-0094-polymarket-us-individual-participant-agreement.md) — SRC-0094, CLM-0300.
- [Polymarket US Entity Participant Agreement](../source-summaries/SRC-0095-polymarket-us-entity-participant-agreement.md) — SRC-0095, CLM-0301.
