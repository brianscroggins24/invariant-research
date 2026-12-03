---
page_id: PLATFORM-0002
title: Kalshi
page_type: platform
status: reviewed
created_at: 2026-06-28
updated_at: 2026-12-03
sources:
  - SRC-0019
  - SRC-0020
  - SRC-0040
  - SRC-0042
  - SRC-0043
  - SRC-0044
  - SRC-0023
  - SRC-0024
  - SRC-0057
  - SRC-0026
  - SRC-0028
  - SRC-0029
  - SRC-0058
  - SRC-0032
  - SRC-0059
  - SRC-0060
  - SRC-0066
  - SRC-0069
  - SRC-0070
  - SRC-0071
  - SRC-0072
  - SRC-0073
  - SRC-0074
  - SRC-0075
  - SRC-0076
  - SRC-0077
  - SRC-0078
  - SRC-0082
  - SRC-0083
  - SRC-0084
  - SRC-0085
  - SRC-0092
  - SRC-0093
  - SRC-0096
related_pages:
  - CONCEPT-0001
  - CONCEPT-0002
  - CONCEPT-0003
  - STRATEGY-0001
tags:
  - kalshi
  - platform
  - fixed-point
  - authentication
  - rate-limits
---

# Kalshi

## Scope and Freshness

The December 3 refresh is documentary evidence. The earlier captured versions remain available for historical questions. None of these captures constitutes staging observation, permission to use data, or verification of current runtime behavior.

- Core documentation capture date: 2026-06-27 for `SRC-0019` through `SRC-0034`.
- The August 31 authentication capture SRC-0040 and the September 2 environment and scope captures SRC-0042–0044 remain active. The December REST book capture replaces SRC-0041, itself the successor to SRC-0022.
- The December Quick Start replaces September SRC-0045. Keep differences between those revisions separate from current runtime behavior.
- Order-placement and fee-rounding refreshes SRC-0057/SRC-0058, plus cancellation SRC-0059, were captured 2026-10-14 and reviewed in November. They replace the source layer of SRC-0025/SRC-0030 without changing historical raw bytes or establishing a runtime migration date.
- Schemas, authentication, migration timelines, fees, historical cutoffs, lifecycle fields, and limits remain mutable and require scope-specific refresh before implementation. Review date is not retrieval date or current operational validation.

## Series, Events, and Markets

- A series is the top-level template for recurring events. [CLM-0080] [CLM-0081]
- Events sit under series and can contain one or more markets. [CLM-0082] [CLM-0083]
- Kalshi’s venue-local hierarchy is series → event → market.

## Identifiers and Tickers

- The reviewed event and market schemas expose series ticker, event ticker, and market ticker fields. [CLM-0081] [CLM-0083]
- These identifiers are venue-local and should not be collapsed into Polymarket’s condition/outcome-token vocabulary.

## Market discovery and catch-up

A listing is eligible under the session design whenever it is observed open, including listings created before the collector started. Use a current open-market inventory plus a live lifecycle subscription, and reconcile after a disconnect. Use targeted reads for reference metadata. A historical bulk backfill is an integration-test input, not a required production startup step. These are design choices, not guarantees of venue coverage.

- On the authenticated WebSocket, subscribe to `market_lifecycle_v2` for regular Predictions markets, `multivariate_market_lifecycle` for `KXMVE*`, and `cover_market_lifecycle` for `KXRFQ*`. All three carry event creation as well. On the ordinary lifecycle channel, ticker filtering is not supported. `created` announces a listing and supplies initial metadata including open time. Cover creation omits ordinary additional_metadata, so hydrate it with a targeted market read. A newly created market can still be initialized, and the first scheduled open switches it implicitly to active without an `activated` message. `activated` can instead indicate reactivation or reopening. A targeted GET can briefly 404 after creation. The lifecycle contract does not document a startup list of already-open tickers or replay across a socket disconnect. [SRC-0071, lines 9–14, 52–60, 306–447, CLM-0260; SRC-0072, lines 7–15, CLM-0263; SRC-0073, lines 367–383, CLM-0264; SRC-0074, lines 246–263; SRC-0078, lines 36–62, 77–85, 118–130, CLM-0271]
- `GET /markets?status=open` supplies the current REST discovery baseline, subject to cache lag and paging. To recover listings created in a bounded interval, use `min_created_ts` and `max_created_ts` (Unix seconds), with status `open`, `unopened`, or omitted. Results are current membership in the filter, not historical as-of state or all transitions. Close bounds permit `closed` or no status, settlement bounds permit `settled` or no status, and update bounds take no status or other filters except `mve_filter=exclude` and an optional series ticker with that exclusion. `paused` appears in the schema but is not given timestamp compatibility in the prose. Get Market's lifecycle status and the listing-filter labels are distinct. [SRC-0070, lines 7–26, 130–255, CLM-0257–0259; SRC-0078, lines 11–32]
- Follow the exact cursor to exhaustion and deduplicate by ticker. An undecodable cursor silently restarts at the first page. An event-ticker-only or explicit-tickers-only query is unpaged and unordered, and `limit` is ignored. Most paginated listings are newest-created first, update-time scans run oldest-update first, and unscoped close/settlement sorts have their own time keys. Close-time edits can skip or repeat entries during paging. Overlap scans can reduce risk but do not produce a proven atomic snapshot. A market that settled before the historical cutoff belongs to `GET /historical/markets`. The separate buffered whole-event handoff is for positions, not nested market lists. A current-state reconciliation cannot recover listings that both opened and ceased qualifying in an outage from the open filter alone. [SRC-0070, lines 18–26; SRC-0077, Overview, Cutoff Timestamps and Impacted Live Endpoints, CLM-0270]

## Native grouping and metadata

The REST grouping key is the market ticker. The book WebSocket also supplies a separate market UUID, which does not select a subscription. The market's `event_ticker` points to an event whose `series_ticker` identifies the recurring template. The grouping schemas do not require a separate URL slug. Avoid treating any venue URL path as the native schema key. Keep MVE collections and selected legs separate from event/series parentage. A milestone has its own ID and plural `primary_event_tickers` and `related_event_tickers`; the latter often contains the former, but the documentation does not make this invariant. The documented Wyoming General Elections example has `SENATEWY-26` as a primary event and also relates `GOVPARTYWY-26` and `KXHOUSERACE-WYAL-26`. Do not substitute milestone grouping for a verified payout relationship. The published example concerns event tickers, not separately observed market records. To obtain the requested dated trace, record independently observed market ticker and event ticker pairs plus the parent series ticker, and resolve any applicable MVE collection or milestone as of each observation. [SRC-0019–0020 and SRC-0092, CLM-0080–0087; SRC-0069, lines 227–239; SRC-0075, lines 16–53, CLM-0267; SRC-0092, lines 139–208]

`milestone_updated` supplies a whole current revision when an existing public field changes, including ticker links. A timestamp-only change does not emit it. It is best effort even with contiguous sequence numbers. The lifecycle guide prescribes a paged REST scan from the previous successful scan start with an overlap, plus deduplication by ID and revision, and warns about stale revisions after ID reuse. This can reconcile current groups. It is not an immutable historical membership log. [SRC-0071, lines 926–1048, CLM-0262; SRC-0078, lines 87–115, CLM-0272]

The current market schema documents deprecated title, subtitle and NO subtitle fields alongside YES subtitle, `rules_primary` and `rules_secondary` for settlement prose, status and timing. Creation metadata includes initial rules. A later `metadata_updated` carries **only the documented optional changed strike/label fields** `strike_type`, `floor_strike`, `cap_strike`, `custom_strike`, and `yes_sub_title`, in addition to the envelope and market ticker. The documented event does not cover `rules_primary` or `rules_secondary` edits, title edits generally, or arbitrary metadata. A strike change may still change a usable settlement predicate. Close-date, determination, settlement and price-level structure updates have distinct events. The changelog names the floor, cap, strike-type and YES subtitle as triggers, but does not say a standalone custom-strike edit triggers a push. This does not establish whether a given API rule-text field is changed or separately announced. Binding product terms can change. KalshiEX’s June 25 DEBTSIZE filing amended source, payout and fallback provisions. It does not show an already-open ticker changing in place, an API field edit or a notification. The frequency of metadata and rule changes is not documented. [SRC-0096, PDF p. 1 and Appendix A pp. 7–8, CLM-0302] Re-fetch the relevant source before relying on a prior rule revision. [SRC-0092, Market schema, CLM-0086–0087; SRC-0070, Market schema; SRC-0071, lines 396–423, 455–503, 597–742, CLM-0261; SRC-0083, June 18 entry, lines 2392–2403; SRC-0092, lines 139–208, 363–368]

## Book coverage and cross-market overlap

- Kalshi WebSocket returns a per-market replacement snapshot followed by signed size deltas on native YES and NO bid sides. Dollar strings and fixed-point contract counts are not cents and integer contracts. Derive the opposite ask by complement. The delta's `ts_ms` is when the change was recorded in Unix milliseconds and the envelope's `sending_ts_ms` is when it was queued at the network layer. Treat them and local receipt time as different evidence. The book subscription targets tickers, not market IDs. A repeat subscribe does not refresh existing markets. When a market is determined, an empty replacement snapshot clears it before it is removed. [SRC-0023, CLM-0090–0091; SRC-0069, lines 9–42 and snapshot/delta schema, CLM-0254–0256]
- `seq` is scoped to the subscription (`sid` in a connection epoch). A verified hole within that scope indicates missing subscription messages, but cannot identify the affected market, payload or intermediate quote path on its own. In real-time mode the same market's exchange `clock` can match updates across redundant connections, but can skip, be shared by several deltas, or reset at maintenance. It is not comparable between markets and a jump in it is not a sequence gap. In conflated mode net changes can hide transients, clocks may decrease and flushes are not atomic. Even a perfectly continuous conflated sequence does not show all exchange changes. [SRC-0069, lines 22–43]
- The explicit conflated gap recipe is `get_snapshot` for **all** subscribed markets, or unsubscribe, await acknowledgment and resubscribe. Replacement snapshots and snapshot-first subscribe are generally documented features. Qualify real-time response ordering and any handling of deltas during the recovery window rather than claiming the conflated section supplies a stronger real-time contract. On reconnect the old subscription and `sid` are gone. A WebSocket idle Ping occurs after 10 seconds without data, with normal activity deferring it. A waiting delivery can close a slow connection after 15 seconds with code 1008. A fresh snapshot repairs current book state per market, not the missing historical interval. [SRC-0069, lines 15–20, 31–43; SRC-0074, lines 188–196, 246–263, CLM-0265–0266]
- **Worked example, an inference from the feed limits.** If A's ask rises from 55¢ to 63¢ as B's falls from 48¢ to 42¢, the lower asks coexisted on the displayed books only if B's 42¢ ask began before A's 55¢ ask ended and sufficient size was present on both during the intersection. A complete relevant transition trace with comparable exchange timing or authoritative ordering can establish that. If A lost 55¢ first and no intervening changes restored either quote, there is no overlap for those intervals. Local arrival order, two before/after snapshots, an equal timestamp at insufficient resolution, a trade print, conflated updates or a recovery snapshot do not settle it. If the relevant ordering cannot be established, record uncertain coverage. This is displayed depth evidence, not proof that both orders would fill. [SRC-0069, lines 22–43 and delta schema; SRC-0060, lines 82–104, 609–628; SRC-0066, lines 51–77]

## Binary Prose and Scalar Schema Nuance

- The prose description emphasizes binary YES/NO markets. [CLM-0085]
- The Market schema separately permits `market_type` values of both `binary` and `scalar`. [CLM-0085]
- Downstream modeling should preserve that distinction rather than assuming every Kalshi market is binary.

## YES and NO Contracts

- Kalshi markets expose YES/NO quote fields and settlement-relevant metadata. [CLM-0086]
- The reviewed docs describe the payout meaning of those contracts at settlement. [CLM-0114]

## Price and Payout Representation

- Prices are exposed in fixed-point form. [CLM-0092] [CLM-0093]
- `Get Market` exposes YES and NO bid/ask prices, last price, volume, open interest, settlement timer, and status. [CLM-0086] [CLM-0087]
- The payout side remains a $1-per-contract binary interpretation for YES/NO outcomes, while scalar settlement has separate fee rules. [CLM-0114]

## Fixed-Point Fields

- Fixed-point price strings support the migration away from legacy representations. [CLM-0092]
- Contract-count `_fp` fields use string encoding with 0-2 decimal places on input and emit 2 decimals in responses. [CLM-0093]
- For Predictions, the changelog announces support for fractional contracts in active markets and later removal of the legacy fractional-trading flag. Use actual price_ranges for the price grid and revalidate after a grid change. Price granularity is not inferred from the contract count string. [SRC-0083, lines 2087–2096, 2116–2129, 2162–2176 and 3045–3053, CLM-0283–0284]

## REST Order-Book Snapshot

- `Get Market Orderbook` returns a snapshot for a specific market and uses an optional depth parameter. [CLM-0088]
- The response is `orderbook_fp` with `yes_dollars` and `no_dollars` arrays of `[price_dollars, contract_count_fp]` values. [CLM-0089]

The current REST prose specifies bid ladders ascending by price, all levels at omitted or zero depth, and 1–100 for that many best levels per side. A fresh REST book does not establish stream continuity or market openness. [SRC-0076, lines 7, 70–85 and 109–159, CLM-0269]

## API Environments and Origins

- Production and demo credentials are explicitly not shared. Demo keys work only with demo endpoints, and production keys work only with production endpoints. [CLM-0190]
- For REST, the recommended production and demo bases are `https://external-api.kalshi.com/trade-api/v2` and `https://external-api.demo.kalshi.co/trade-api/v2`. The shared `https://api.elections.kalshi.com/trade-api/v2` and `https://demo-api.kalshi.co/trade-api/v2` bases are documented as compatibility alternatives. [CLM-0191]
- For WebSocket, the recommended production and demo origins are `wss://external-api-ws.kalshi.com/trade-api/ws/v2` and `wss://external-api-ws.demo.kalshi.co/trade-api/ws/v2`. The shared `wss://api.elections.kalshi.com/trade-api/ws/v2` and `wss://demo-api.kalshi.co/trade-api/ws/v2` origins are also supported. [CLM-0193]
- Recommendation and compatibility support do not establish automatic failover safety, data equivalence between hosts, or credential portability between hosts within one environment. [CLM-0190] [CLM-0191] [CLM-0193]

## REST Request Authentication and Signing

- The historical August operation declared three signing headers. The September Quick Start described the same request without them. The earlier schema/prose conflict is preserved in superseded SRC-0041/SRC-0045 and historical CLM-0180.
- That operation/Quick Start conflict is historical. The December operation has empty root security and no operation override, and the refreshed Quick Start still makes the unauthenticated request. The current schema still lists 401 and 404, although its prose also allows 200 empty for a missing book/ticker. Declared security now aligns, but failure conditions and universal behavior across environments are unconfirmed. [SRC-0076, lines 7, 30, 62–98, 160–172, CLM-0268–0269; SRC-0093, lines 9–21, 119–161, CLM-0299]
- The demonstrated signing input concatenates timestamp and HTTP method with the full `/trade-api/v2` request path. The hostname and query string are excluded. [CLM-0176] [CLM-0192]
- Captured examples use Base64-encoded RSA-PSS/SHA-256 signatures with digest-length salt; this is example-level evidence rather than a normative test vector. [CLM-0177]
- Path encoding and normalization, HTTP-method normalization, timestamp tolerance, replay behavior, and normative signing vectors remain open. [CLM-0173] [CLM-0175] [CLM-0192]
- Authentication mechanics do not authorize credential access, orders, or trading.

## API-Key Scopes and Visibility

- Kalshi documents broad `read` and `write` scopes plus narrower child scopes. Broad `write` requires broad `read`, while child scopes may be granted without their broad parent scope. [CLM-0194] [CLM-0195]
- Scope selection is explicit when the `scopes` field is supplied. Omitting it is documented to default to broad `read` plus `write`, so omission must not be interpreted as least privilege. [CLM-0195]
- The Generate API Key response documents required API-key ID and one-time PEM private-key material. This is documentation about the response, not authorization to generate a key. [CLM-0196]
- The Get API Keys response requires a `scopes` array for each returned key, establishing documented response-side scope visibility without authorizing credential enumeration or inspection. [CLM-0197]
- Documented scope labels do not prove the actual scopes or effective permissions of any uninspected credential, universal scope availability, or runtime enforcement. [CLM-0194] [CLM-0197]

## YES Bids and NO Bids

- Kalshi returns YES bids and NO bids directly in the order-book snapshot. [CLM-0089]
- The opposite-side ask can be derived from the complementary side. [CLM-0090] [CLM-0091]

## Derived Asks

- A YES bid implies a NO ask, and a NO bid implies a YES ask, via complementary pricing. [CLM-0090] [CLM-0091]
- This is a derived relation, not a separately published ask ladder.

## WebSocket Authentication

- The websocket connection requires authentication during the handshake. [CLM-0098]
- Subscription commands support client-generated IDs and subscription IDs. [CLM-0099] [CLM-0100]

## Snapshot and Delta Updates

- The market-data websocket documents an initial `orderbook_snapshot` followed by incremental `orderbook_delta` updates. [CLM-0101] [CLM-0102]
- The December capture documents explicit gap recovery for conflated mode. See [Book coverage and cross-market overlap](#book-coverage-and-cross-market-overlap). The June capture remains historical evidence. [SRC-0027, CLM-0103; SRC-0069, lines 22–43]

## Sequence Metadata

- Both snapshot and delta messages carry `sid` and `seq`. [CLM-0102] [CLM-0255]
- Sequence metadata is useful for ordering and gap detection, but the reviewed docs stop short of a full recovery algorithm.

## Recovery Boundary

The December documentation improves the recovery contract. A replacement snapshot restores present state for the named market and does not replay the gap. Real-time sequencing and redundant-connection matching are separate from conflated recovery. [SRC-0069, lines 15–43, CLM-0254–0256]

## Order Creation and Placement Results

The October capture documents authenticated POST /portfolio/events/orders with required ticker, side, count, price, time_in_force and self_trade_prevention_type. Unchanged request claims CLM-0094–0095 now cite SRC-0057. Counts/prices retain native string semantics. [SRC-0057, CLM-0094–0095, CLM-0229; lines 102–192 and 265–291]

The response requires order_id, fill_count, remaining_count and ts_ms; client_order_id is optional. fill_count describes immediate fills; IOC remaining_count is after unfilled contracts are canceled. average_fill_price and average_fee_paid are conditional on positive fills, and the latter is a volume-weighted fee per contract, not total commission. This replaces the older undifferentiated response-field summary CLM-0096 with CLM-0228. [SRC-0057, lines 223–264]

## Time in Force, Constraints and Cancellation

- YES-side bid/ask pricing, good_till_canceled plus optional expiration_time, and IOC's incompatibility with expiration_time remain documented. post_only is exposed as a boolean here, not a complete separately specified rejection policy. [SRC-0057, CLM-0095; lines 149–187 and 265–274]
- reduce_only is explicitly IOC-only in this capture. Exchange routing when the index is omitted depends on supplied ticker. These differ from the older capture's descriptions; no runtime transition date is inferred. [SRC-0057, CLM-0227, lines 199–222]
- taker_at_cross self-trade prevention cancels the taker while preserving already matched partial fills; maker cancels the resting maker and continues matching. CLM-0230 replaces the less precise historical CLM-0097. These specific rules do not establish a general cancellation-race model. [SRC-0057, lines 292–302]
- The authenticated V2 cancel operation returns required order_id, reduced_by and ts_ms. reduced_by is the remaining count canceled at processing, not original size or prior filled quantity; ts_ms is the matching-engine processing time. Routing has its own market_ticker requirement. Neither field proves that cancellation wins against a competing fill or supplies complete historical reconciliation. [SRC-0059, CLM-0233–0234, lines 84–116 and 137–163]
- The refreshed placement signature description permits RSA-PSS/SHA-256 or Ed25519 according to key algorithm. This order endpoint’s signature description does not resolve the remaining REST book response ambiguities or establish any credential’s algorithm and permissions. [SRC-0057, lines 364–382]

## Market Lifecycle

- REST market statuses include `initialized`, `active`, `inactive`, `closed`, `determined`, `disputed`, `amended`, and `finalized`. [CLM-0110]
- The lifecycle transitions include open-time activation, close-time closure, and transitions through determination and finalization. [CLM-0271]

## Determination

- The documentation distinguishes `determined` from later `finalized` status. [CLM-0110] [CLM-0271]
- Determination is therefore not identical to finality.

## Dispute and Amendment

- The lifecycle includes `disputed` and `amended` states. [CLM-0110] [CLM-0271]
- Those states show that Kalshi’s market lifecycle can remain mutable after an initial outcome-related change.

## Finalization

- `settled` transitions a market to `finalized`. [CLM-0271]
- Finalization is a later lifecycle state, not a synonym for determination.

## Settlement and Payout

- Settlement begins when an outcome is determined and positions are automatically resolved with funds transferred. [CLM-0113]
- The review layer does not describe Kalshi settlement as on-chain. [CLM-0113]
- Determination should not be equated with immediate final cash availability. [CLM-0113]

## Fees and Fee Changes

- Series and event fee-change endpoints expose fee schedules and overrides. [CLM-0104] [CLM-0105] [CLM-0106] [CLM-0107]
- Fee behavior is mutable and must be refreshed before implementation.

## Fee Rounding

- In the October capture, model trade fees round upward to $0.000001. Signed revenue less fee is aligned downward to the member's balance grid: $0.0001 for direct members or $0.01 for non-direct members. Do not conflate balance precision with fee precision. [SRC-0058, CLM-0231, lines 11–38]
- Rounding overpayment accumulates per order across maker and taker fills. Rebates use the member's balance grid and cannot make a fill's net fee negative. A terminal-order refund of all residual rounding is not established. [SRC-0058, CLM-0232, lines 30–46 and 63–72]
- Historical SRC-0030/CLM-0108–0109 remain discoverable but do not describe the refreshed fee-precision and rebate-increment rules. This version difference has no established runtime effective date. The rounding page alone does not provide the underlying market fee formula or identify a user's membership class.
- Rounding behavior remains separate from payout timing, settlement finality and cash availability.

## Historical Data Routing

- Historical data is routed through a cutoff-based split between live and historical endpoints. [CLM-0115] [CLM-0116]
- The reviewed docs distinguish historical cutoff routing from the live endpoints that still serve current state.

## Rate Limits

- Kalshi documents token-based limits, burst capacity, and tier-specific budgets. [CLM-0281] [CLM-0282]
- The December rate-limit capture changes the old no-header description. It describes X-RateLimit headers on 429, no Retry-After, and exceptions for public-cacheable reads. Public reads use IP limits first, with a qualifying signed request able to fall back to an account budget. Concurrent socket limits are separate and tier/account-dependent. [SRC-0082, lines 34–36, 72–102 and 125–167, CLM-0281–0282]

## Mutable Facts and Refresh Requirements

- Fixed-point migration details are mutable. [CLM-0092] [CLM-0093]
- Fee schedules and fee-change behavior are mutable. [CLM-0104] [CLM-0105] [CLM-0106] [CLM-0107] [SRC-0058, CLM-0231, CLM-0232]
- Historical routing is mutable. [CLM-0115] [CLM-0116]
- Rate limits are mutable. [CLM-0281] [CLM-0282]
- Refresh all of these before implementation.

## Documented Ambiguities

- For the REST book, current declared security aligns with the Quick Start, but the retained 401 and 404 cases require qualification. Preserve the old signing conflict only as historical evidence. [SRC-0041, SRC-0045, SRC-0076, SRC-0093]
- Data equivalence between recommended and compatibility hosts, same-environment credential portability, and automatic failover safety are not established. [CLM-0190] [CLM-0191] [CLM-0193]
- Signing-path encoding and normalization, HTTP-method normalization, timestamp tolerance, replay behavior, and normative test vectors are not established. [CLM-0176] [CLM-0177] [CLM-0192]
- Actual operator-credential scopes, universal scope availability, and runtime enforcement remain unverified. [CLM-0194] [CLM-0195] [CLM-0197]
- No snapshot-based recovery reconstructs the missing interval. Confirm real-time resync ordering, timing comparability and coverage in the intended environment. [SRC-0069, lines 15–43]
- Placement and cancellation quantity fields are documented, but a complete fill-history/correction/ordering/reconciliation contract remains absent. No measured latency distribution, queue position, empirical fill probability or generic cancel-versus-fill ordering is established by these captures.
- Response freshness, atomicity, completeness, exact ordering, and stable retry behavior remain unspecified where not otherwise covered by reviewed sources.
- Settlement should not be described as on-chain.

## Storage and data rights

Targeted private storage is a design assumption pending confirmation for the operator's agreement, account and acquisition channel. The Developer Agreement limits member API use and storage to facilitating the member's own Kalshi trading, and requires prior written authorization for third-party sharing. It does not provide per-field carve-outs for IDs, titles, rule text, quotes or raw payloads, or an express research archive, retention period, post-close replay, bulk-history or hosted-model exemption. Public REST access does not establish a legal exemption. The website Data Terms separately cover website data and associated metadata, with restrictions on extraction, archived data distribution and AI use including inference that generates output. Do not transfer website terms to API data or assume a negotiated market-data license. Confirm intended own-account purpose, retention, test backfills, hosted processing and any redistribution with the venue or legal owner. [SRC-0084, §§1, 3.1, 4.1 and 8, CLM-0285–0286; SRC-0085, §§I–II, CLM-0287]

## Related Pages

- [Market Relationship Taxonomy](../concepts/market-relationship-taxonomy.md)
- [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md)
- [Resolution and Settlement](../concepts/resolution-and-settlement.md)
- [Arbitrage and Execution Risk](../strategies/arbitrage-and-execution-risk.md)

## Sources and Claims

- `SRC-0019`: [CLM-0080], [CLM-0081]
- `SRC-0020`: [CLM-0082], [CLM-0083], [CLM-0084]
- `SRC-0092`: [CLM-0085], [CLM-0086], [CLM-0087]
- `SRC-0040`: [CLM-0171], [CLM-0172], [CLM-0173], [CLM-0174], [CLM-0175], [CLM-0176], [CLM-0177], [CLM-0178]
- `SRC-0076`: [CLM-0088], [CLM-0089], [CLM-0179], [CLM-0181], [CLM-0182], [CLM-0184], [CLM-0185], [CLM-0186], [CLM-0187], [CLM-0188], [CLM-0189]
- `SRC-0042`: [CLM-0190], [CLM-0191], [CLM-0192], [CLM-0193]
- `SRC-0043`: [CLM-0194], [CLM-0195], [CLM-0196]
- `SRC-0044`: [CLM-0197]
- `SRC-0093`: [CLM-0198], [CLM-0199]
- `SRC-0023`: [CLM-0090], [CLM-0091]
- `SRC-0024`: [CLM-0092], [CLM-0093]
- `SRC-0057`: [CLM-0094], [CLM-0095], [CLM-0227], [CLM-0228], [CLM-0229], [CLM-0230]. Historical replacements: CLM-0096 → CLM-0228; CLM-0097 → CLM-0230.
- `SRC-0026`: [CLM-0098], [CLM-0099], [CLM-0100]
- `SRC-0069`: [CLM-0101], [CLM-0102]
- `SRC-0028`: [CLM-0104], [CLM-0105]
- `SRC-0029`: [CLM-0106], [CLM-0107]
- `SRC-0058`: [CLM-0231], [CLM-0232]. Historical replacements: CLM-0108 → CLM-0231; CLM-0109 → CLM-0232.
- `SRC-0059`: [CLM-0233], [CLM-0234].
- `SRC-0078`: [CLM-0110], [CLM-0271], [CLM-0112]
- `SRC-0032`: [CLM-0113], [CLM-0114]
- `SRC-0077`: [CLM-0115], [CLM-0116]
- `SRC-0082`: [CLM-0282], [CLM-0281], [CLM-0282]

## December capture summaries

- [Kalshi Orderbook Updates, December 2026 capture](../source-summaries/SRC-0069-kalshi-orderbook-updates-2026-12-03.md) — SRC-0069, CLM-0254–CLM-0256.
- [Kalshi Get Markets](../source-summaries/SRC-0070-kalshi-get-markets.md) — SRC-0070, CLM-0257–CLM-0259.
- [Kalshi Market and Event Lifecycle Channel](../source-summaries/SRC-0071-kalshi-market-and-event-lifecycle-channel.md) — SRC-0071, CLM-0260–CLM-0262.
- [Kalshi Multivariate Market Lifecycle Channel](../source-summaries/SRC-0072-kalshi-multivariate-market-lifecycle-channel.md) — SRC-0072, CLM-0263.
- [Kalshi Cover Market Lifecycle Channel](../source-summaries/SRC-0073-kalshi-cover-market-lifecycle-channel.md) — SRC-0073, CLM-0264.
- [Kalshi WebSocket Quick Start](../source-summaries/SRC-0074-kalshi-websocket-quick-start.md) — SRC-0074, CLM-0265–CLM-0266.
- [Kalshi Targets and Milestones](../source-summaries/SRC-0075-kalshi-targets-and-milestones.md) — SRC-0075, CLM-0267.
- [Kalshi Get Market Orderbook, December 2026 capture](../source-summaries/SRC-0076-kalshi-market-orderbook-2026-12-03.md) — SRC-0076, CLM-0268–CLM-0269.
- [Kalshi Historical Data, December 2026 capture](../source-summaries/SRC-0077-kalshi-historical-data-2026-12-03.md) — SRC-0077, CLM-0270.
- [Kalshi Market Lifecycle, December 2026 capture](../source-summaries/SRC-0078-kalshi-market-lifecycle-2026-12-03.md) — SRC-0078, CLM-0271–CLM-0272.
- [Kalshi Rate Limits and Tiers, December 2026 capture](../source-summaries/SRC-0082-kalshi-rate-limits-2026-12-03.md) — SRC-0082, CLM-0281–CLM-0282.
- [Kalshi API Changelog](../source-summaries/SRC-0083-kalshi-api-changelog.md) — SRC-0083, CLM-0283–CLM-0284.
- [Kalshi Developer Agreement v1.1](../source-summaries/SRC-0084-kalshi-developer-agreement.md) — SRC-0084, CLM-0285–CLM-0286.
- [Kalshi Data Terms of Service](../source-summaries/SRC-0085-kalshi-data-terms-of-service.md) — SRC-0085, CLM-0287.
- [Kalshi Get Market, December 2026 capture](../source-summaries/SRC-0092-kalshi-get-market-2026-12-03.md) — SRC-0092, CLM-0297–CLM-0298.
- [Kalshi Quick Start Market Data, December 2026 capture](../source-summaries/SRC-0093-kalshi-quick-start-market-data-2026-12-03.md) — SRC-0093, CLM-0299.
- [KalshiEX DEBTSIZE Contract Amendment Filing](../source-summaries/SRC-0096-kalshi-debtsize-contract-amendment.md) — SRC-0096, CLM-0302.
