---
page_id: PLATFORM-0002
title: Kalshi
page_type: platform
status: reviewed
created_at: 2026-06-28
updated_at: '2026-12-16'
sources:
  - SRC-0023
  - SRC-0060
  - SRC-0066
  - SRC-0069
  - SRC-0072
  - SRC-0073
  - SRC-0074
  - SRC-0075
  - SRC-0076
  - SRC-0077
  - SRC-0084
  - SRC-0085
  - SRC-0093
  - SRC-0096
  - SRC-0097
  - SRC-0098
  - SRC-0099
  - SRC-0100
  - SRC-0101
  - SRC-0102
  - SRC-0103
  - SRC-0104
  - SRC-0105
  - SRC-0106
  - SRC-0107
  - SRC-0108
  - SRC-0109
  - SRC-0110
  - SRC-0111
  - SRC-0112
  - SRC-0113
  - SRC-0114
  - SRC-0115
  - SRC-0116
  - SRC-0117
  - SRC-0118
  - SRC-0119
  - SRC-0120
  - SRC-0121
  - SRC-0122
  - SRC-0123
  - SRC-0124
  - SRC-0125
  - SRC-0126
  - SRC-0127
  - SRC-0128
  - SRC-0129
  - SRC-0130
  - SRC-0131
  - SRC-0132
  - SRC-0133
  - SRC-0134
  - SRC-0135
related_pages:
  - CONCEPT-0001
  - CONCEPT-0002
  - CONCEPT-0003
  - STRATEGY-0001
  - STRATEGY-0002
tags:
  - kalshi
  - platform
  - fixed-point
  - authentication
  - rate-limits
---

# Kalshi

## Scope and Freshness

This page covers Kalshi Predictions as documented through **December 16, 2026**. It combines the December 3 market-data review, December 12 portfolio and fee captures, and December 16 API refresh. Retrieval dates describe the evidence available to this review. Earlier captures remain available for historical comparisons. The findings establish neither observed exchange behavior nor permission to access credentials, store data or trade.

Keep the observation time, environment, account scope, exchange shard and source version with any comparison. Recheck mutable schemas, migration dates, fees, cutoffs and limits before downstream use. A dated changelog announcement can describe a future rollout.

## Native grouping and metadata

The venue hierarchy is **series → event → market**. A series is a template for recurring events. Each event contains one or more markets. A market's `ticker` identifies it, `event_ticker` names the parent event and the event's `series_ticker` identifies the series. Preserve these keys separately from website slugs, the book's market UUID and Polymarket condition or outcome-token IDs. Keep the original series filing (`contract_url`), current terms (`contract_terms_url`) and official determination sources together when comparing rules. [SRC-0123, lines 15, 115–156, 165–183] [SRC-0117, lines 15–17, 156–172, 237–244] [SRC-0118, lines 147–184] [SRC-0069, lines 227–239]

- **Exclusivity and collateral.** `mutually_exclusive=true` means `MECNET` and at most one YES winner in that event. Whether at least one must win requires separate evidence. False covers both directional netting (`DIRECNET`) and no collateral-return netting (empty string). Netting is event-specific and requires enablement for the account or subtrader. Check `netting_enabled` on the position. [SRC-0117, lines 179–200] [SRC-0098, lines 329–335]
- **Combos.** Keep `mve_collection_ticker` and `mve_selected_legs` separate from the parent event. The collection's immutable `allowed_leg_misses` determines how many legs may lose while still resolving YES. Zero requires every leg to win. With a positive allowance, the minimum wins equal the number of selected legs minus that allowance. A combo whose collection disappeared can omit this field, leaving the rule unknown. [SRC-0118, lines 376–397] [SRC-0109, lines 209–220]
- **Milestones.** A milestone has its own ID and plural `primary_event_tickers` and `related_event_tickers`. These can overlap. Wyoming General Elections lists `SENATEWY-26` as primary and also relates `GOVPARTYWY-26` and `KXHOUSERACE-WYAL-26`. This example describes event links. For a dated trace, independently observe the market, event, series and applicable group links at each observation. Verify payout relationships separately. [SRC-0075, lines 16–53]

`milestone_updated` supplies a full public revision after changes to public fields, including ticker links. Timestamp-only changes do not trigger it. Even consecutive sequence numbers can miss corrections. Use the microsecond revision `last_updated_ts_us` and verify identity after ID reuse, since an equal revision can refer to a deleted milestone. For periodic and reconnect reconciliation, scan REST from the previous successful scan's start minus an overlap for lag, skew and rounding. Keep the cutoff and limit fixed, exhaust cursors, deduplicate by ID and revision, then checkpoint the scan's **start** only after all pages succeed. This recovers current mappings with no assurance of historical completeness. [SRC-0127, lines 957–997] [SRC-0128, lines 103–127]

### Rule revisions and field coverage

Get Market describes a binary market in prose while `market_type` permits both `binary` and `scalar`. It exposes YES and NO bid/ask prices, explicit YES bid/ask sizes, last price, volume, open interest, timing, status and settlement rules. `updated_time` tracks non-trading changes. Title, subtitle and NO subtitle are deprecated. Preserve the YES subtitle and both `rules_primary` and `rules_secondary`. [SRC-0118, lines 15, 147–267, 370–375]

An ordinary `created` payload requires `market_ticker` and `event_type`. `open_ts` and `additional_metadata` are optional. When present, the latter includes the initial rules. Later `metadata_updated` messages can carry changed `strike_type`, `floor_strike`, `cap_strike`, `custom_strike` and `yes_sub_title`. A strike edit can change the settlement predicate. The June 18 trigger list leaves standalone custom-strike edits unclear. General title changes and rule-text edits have no documented coverage in this message. Close-date, grid, determination and settlement notices are distinct. [SRC-0127, lines 17–24, 332–359, 407–419, 692–741] [SRC-0109, lines 2637–2648] [SRC-0128, lines 89–95]

KalshiEX's June 25 DEBTSIZE filing amended source, payout and fallback provisions. The filing leaves open whether an already-open ticker changed, a corresponding API rule field was edited or a notification was sent. Change frequency is unknown. Re-fetch the relevant rules and terms before relying on a prior revision. [SRC-0096, PDF p. 1 and Appendix A pp. 7–8]

## Market discovery and catch-up

For session research, include any listing observed open, even if it predates startup. Combine a current REST inventory with authenticated lifecycle subscriptions and targeted reads. Reconcile after disconnects. A historical backfill can test coverage. The open inventory alone misses listings that opened and ceased qualifying during a gap, and the captured lifecycle contracts offer no startup inventory or disconnect replay guarantee. [SRC-0119, lines 17–36, 43, 259–272] [SRC-0128, lines 85–101] [SRC-0074, lines 246–263]

| Lifecycle channel | Coverage and limitations |
| --- | --- |
| `market_lifecycle_v2` | Regular markets, excluding `KXMVE*` and `KXRFQ*`. No ticker filter. Valid repeat subscriptions and subscription updates acknowledge without changing coverage. [SRC-0127, lines 17–24] |
| `multivariate_market_lifecycle` | `KXMVE*` only. [SRC-0072, lines 7–15] |
| `cover_market_lifecycle` | `KXRFQ*` only. Creation omits `additional_metadata`. Read the market for title, rules and strike. [SRC-0073, lines 7–15] |

All three announce event creation. A targeted GET can briefly return 404 after creation. Unscoped live and historical market listings skip on-demand `KXRFQ` markets. Target the series, event or tickers explicitly and account for `mve_filter=exclude` also dropping these markets. Their trades require a ticker on REST and named markets for the trade stream. [SRC-0128, lines 85–95, 137–139] [SRC-0109, lines 850–871]

### Market filters and paging

Treat `GET /markets?status=open` as a cached candidate list. Prices, sizes and status can lag by several seconds. `unopened` matches initialized markets before open, `open` matches stored active, `paused` matches inactive, `closed` matches past-close markets awaiting finalization and `settled` matches finalized. A stored active market past close can match **both open and closed** and return `status=closed` because the response accounts for time at read. [SRC-0119, lines 17–36, 43, 259–272]

Choose one timestamp family in Unix seconds and at most one compatible status. [SRC-0119, lines 17–26, 189–258]

| Bounds | Permitted status and scope |
| --- | --- |
| `min_created_ts`, `max_created_ts` | Inclusive, with `unopened`, `open`, `paused` or no status. |
| `min_close_ts`, `max_close_ts` | `closed` or no status. |
| `min_settled_ts`, `max_settled_ts` | `settled` or no status. |
| `min_updated_ts`, `max_updated_ts` | Non-trading metadata only, after the minimum through the inclusive maximum. Omit status. Only `mve_filter=exclude` and an optional `series_ticker` with that exclusion are compatible. |

Pass cursors unchanged to exhaustion. An undecodable cursor silently restarts at page one. Most pages run newest creation first. Update scans run oldest update first. Without event or ticker filters, closed listings and close or settlement bounds use the corresponding time, latest first. Close edits can skip or duplicate rows. Overlap scans and deduplicate by ticker, retaining uncertainty about completeness. [SRC-0119, lines 28–36]

**Paging conflict.** Get Event recommends `event_ticker`, limit and cursor for bounded child pages. Get Markets explicitly makes an initial event-only or tickers-only query unordered and unpaged, ignoring `limit`. Verify any assumed page bound. Get Event defaults to separate child markets, permits nesting or exclusion separately, and omits markets settled before the historical cutoff even if the event remains queryable. [SRC-0117, lines 15–17, 97–114] [SRC-0119, lines 28–34]

## Fixed-Point Fields

Read each field's unit. The November 25 migration guide specifies `*_dollars` price strings with up to four decimal places. Contract `*_fp` strings accept zero to two decimal places and emit two, with 0.01-contract granularity. Paired integer and fixed-point request quantities must agree. V2 order `price` and `count` also use fixed-point strings despite lacking suffixes. Whole-contract orders can receive fractional fills where supported. [SRC-0113, lines 17–27, 41–43, 87–102]

The April announcement directs clients to treat every active Predictions market returned by the named responses as fractional. July removed `fractional_trading_enabled` from the Market schema. The migration guide retains conditional language and the order-error guide still gives a whole-contract-only example for `invalid_order_size`. Revalidate acceptance for the specific product and market. [SRC-0109, lines 3290–3298, 2332–2341] [SRC-0113, lines 87–102] [SRC-0131, line 77]

The market's `price_ranges` bands define valid prices. `price_level_structure` labels the grid. Refresh the bands on `price_level_structure_updated` for regular markets. Combo and cover channels omit this notice, so read those markets directly. The July 23 changelog says a move to a finer tick preserves resting orders. Price ticks and contract-size increments are independent. [SRC-0109, lines 2354–2374] [SRC-0113, lines 45–50, 83, 97–102]

## Book coverage and cross-market overlap

**Record the price convention before deriving asks.** On orders and fills, `outcome_side=yes` corresponds to `book_side=bid` (buy YES or sell NO), and NO corresponds to ask (buy NO or sell YES). Public trades report the taker's `taker_outcome_side` and `taker_book_side`. These replace deprecated direction labels. Translating direction alone leaves the trade price unchanged. [SRC-0130, lines 17–69]

| Observation | How to interpret a native 30¢ NO bid |
| --- | --- |
| REST `orderbook_fp` | `no_dollars` contains 30¢. The corresponding YES ask is 70¢. Likewise, subtract a native YES bid from $1 to get the NO ask. [SRC-0023, lines 104–119, 127–135] [SRC-0076, lines 7, 109–159] |
| WebSocket `use_yes_price=false` | The captured default reports the NO level at 30¢ in snapshots and deltas. Complement once for a YES ask. [SRC-0130, lines 71–95] |
| WebSocket `use_yes_price=true` | The same NO level already reads 70¢ in YES pricing. Complementing again would misstate the ask. YES levels are unchanged. [SRC-0130, lines 82–95] |

Kalshi announces a future switch to unified YES pricing by default, followed by flag removal. Dates are unspecified. Preserve the actual subscription convention when interpreting historical data. [SRC-0130, lines 97–106] [SRC-0135, lines 363–391]

### REST and WebSocket state

REST returns ascending `yes_dollars` and `no_dollars` bid ladders of price and contract-count strings. The best bid is last and order counts are absent. Omitted or zero depth requests all levels, while 1–100 requests that many best levels per side. A snapshot alone cannot establish stream continuity or market openness. [SRC-0076, lines 7, 70–85, 109–159] [SRC-0023, line 52]

The book stream selects by ticker. A first subscription using only UUIDs can receive acknowledgment and no data. Repeating a subscription adds new markets without refreshing existing ones. Replace each market's state on every `orderbook_snapshot`, allowing an absent ladder for an empty side and an empty UUID with clock zero when there is no recorded change. Apply signed `delta_fp` changes at the specified side and dollar price. Determination sends an empty replacement and removes the market. [SRC-0069, lines 9–21, 227–278, 474–541]

Keep the optional `ts_ms` for the recorded change separate from `sending_ts_ms` for network queuing and local receipt time. Track `seq` per subscription (`sid` within a connection). A verified hole indicates missing messages without identifying the market or quote path. Reconnecting loses the prior subscription. Idle Ping follows 10 seconds without data. A stalled delivery can close a slow connection after 15 seconds with code 1008. [SRC-0069, lines 23–30, 542–571] [SRC-0074, lines 188–196, 246–263]

- **Real time.** With `update_interval_ms` omitted or zero, a market's exchange `clock` can match updates across connections. A snapshot includes changes through its clock and subsequent deltas have higher clocks. Several deltas can share one clock. Values can skip, decrease at maintenance and cannot be compared across markets. [SRC-0069, lines 23–30]
- **Conflation.** Intervals of 100 or 1,000 ms combine changes by level. Transient levels can disappear. Own updates bypass the interval, flushes are non-atomic and clocks can decrease. Even a continuous sequence can show an apparent cross or miss an intermediate quote. Follow the subscription's sequence and avoid merging conflated feeds by clock. [SRC-0069, lines 33–42]
- **Recovery.** The explicit conflated gap procedure requests `get_snapshot` for all subscribed markets or unsubscribes, waits for acknowledgment and resubscribes. Verify real-time recovery ordering and handling of in-flight deltas separately. Replacement snapshots repair current state while leaving the historical interval unresolved. [SRC-0069, lines 15–21, 26–30, 38–42]

**Worked example.** Suppose A's ask rises from 55¢ to 63¢ while B's falls from 48¢ to 42¢. To establish displayed overlap at **55¢ and 42¢**, show that B reached 42¢ before A lost 55¢, with sufficient depth on both throughout the relevant intersection. If A moved first and neither quote returned, those intervals never overlapped. A complete transition trace with comparable exchange timing or authoritative ordering could decide this. Local arrival order, equal coarse timestamps, two snapshots, a trade print, conflated changes or a recovery snapshot leave uncertainty. Even proven overlap cannot establish simultaneous fills. This is an inference from the feed limits. [SRC-0069, lines 23–42, 542–571] For comparison, Polymarket US documents its own stream and recovery rules. [SRC-0060, lines 82–104, 609–628] [SRC-0066, lines 51–77]

## API Environments and Origins

Production and demo use separate credentials. Kalshi lists these Predictions origins and paths. [SRC-0104, lines 17–54]

| Service | Production | Demo |
| --- | --- | --- |
| Recommended REST | `https://external-api.kalshi.com/trade-api/v2` | `https://external-api.demo.kalshi.co/trade-api/v2` |
| Compatible REST | `https://api.elections.kalshi.com/trade-api/v2` | `https://demo-api.kalshi.co/trade-api/v2` |
| Recommended WebSocket | `wss://external-api-ws.kalshi.com/trade-api/ws/v2` | `wss://external-api-ws.demo.kalshi.co/trade-api/ws/v2` |
| Compatible WebSocket | `wss://api.elections.kalshi.com/trade-api/ws/v2` | `wss://demo-api.kalshi.co/trade-api/ws/v2` |
| Dedicated user WebSocket | `wss://user-ws.kalshi.com/trade-api/ws/v2` | `wss://user-ws.demo.kalshi.co/trade-api/ws/v2` |

Dedicated hosts serve only `fill` and `user_orders` with the same authentication, signed path and formats. Kalshi describes lower latency and deprecates `warp-ws`. The captures provide no latency measurements or guarantee of identical data and automatic failover between hosts. [SRC-0104, lines 43–54, 95–117]

## REST Request Authentication and Signing

The December REST book operation has empty root security and no override. The Quick Start demonstrates public access. The earlier operation required signing headers while the older Quick Start omitted them. That conflict is historical. [SRC-0041, lines 98–101] [SRC-0045, lines 9–20, 123–138] The current schema retains 401 and 404 while the prose allows 200 with an empty book for a missing ticker or book. The exact failure conditions across environments remain open. [SRC-0076, lines 7, 30, 62–98, 160–172] [SRC-0093, lines 9–21, 119–161]

For signed REST requests, `KALSHI-ACCESS-KEY` identifies the key. `KALSHI-ACCESS-TIMESTAMP` is in milliseconds and must be within 30 seconds of Kalshi's clock in either direction. Outside that window the guide specifies 401 `header_timestamp_expired`. `KALSHI-ACCESS-SIGNATURE` is Base64 of the signature over timestamp, HTTP method and full path including `/trade-api/v2`, excluding host and query. Ed25519 signs the text directly. RSA uses PSS with SHA-256, MGF1/SHA-256 and digest-length salt. Encoding and normalization edge cases, replay behavior and normative test vectors remain open. [SRC-0105, lines 21–38, 78–96] [SRC-0104, lines 95–117]

## API-Key Scopes and Visibility

- The settings page preselects Ed25519. Generate API Key defaults to RSA when `key_type` is omitted and returns an ID and one-time PEM private key. Parse the key to determine its algorithm because a generic PEM header is ambiguous. Get API Keys requires `scopes` for each key and can omit `key_type` for an unknown algorithm. [SRC-0105, lines 21–38, 48, 68–72] [SRC-0114, lines 158–175, 187–200] [SRC-0115, lines 124–157]
- Broad `write` requires `read`. A child may stand alone. `write::trade` alone permits order writes without order, fill or position reads. Balance has a dedicated `read::portfolio_balance` scope. Omitting scopes defaults to broad read and write, except that data-only accounts remain read-only. Account permissions cap key permissions. [SRC-0105, lines 254–267, 280–284]
- A single-subaccount restriction and `fcm_subtrader_id` are mutually exclusive. Actual credential permissions, option availability and enforcement remain unverified. [SRC-0114, lines 124–157]

## WebSocket Authentication

The handshake requires API key headers even for public channels. Each connection supports at most one subscription per channel. UUID selectors are specific to the `ticker` channel. Narrowing an all-market `ticker` subscription requires unsubscribing, waiting for acknowledgment and resubscribing. A handshake 429 `too_many_requests` can indicate either the concurrent cap or rapid connection attempts. The guide recommends exponential backoff. [SRC-0135, lines 15–37, 334–350]

Book subscription error 26 means the addition would exceed 500,000 markets. Error 27 means subscribe or add commands arrived too quickly. Neither adds the requested markets. [SRC-0135, lines 2435–2442]

## Rate Limits

Authenticated budgets refill in tokens. Most operations cost 10 tokens. Operation assignment determines the bucket and `GET /account/endpoint_costs` lists exceptions. Predictions Read on Basic and Advanced and Write above Basic store three seconds of budget. Higher Read and Basic Write store one second. The dedicated balance bucket has separate rules. [SRC-0132, lines 17–36, 46–48, 61–67]

Single REST order writes explicitly targeting a positive shard consume that shard's Write budget. Explicit zero consumes the unscoped bucket, auto-routing charges every shard's Write bucket and batches bill the unscoped bucket per order. Read budgets span shards. [SRC-0132, lines 50–59]

429 responses carry `X-RateLimit-*` information without `Retry-After`. Counters can lag or be absent, public-cacheable responses omit these headers and other limits can cause a 429 after bucket admission. Public reads charge IP first, with signed requests falling through to account Read after IP rejection. Concurrent WebSocket limits are separate and shared per user across Predictions and Perps. The December 16 table lists 2,000 for Prestige. [SRC-0132, lines 80–110, 133–147]

## Order Creation and Placement Results

The authenticated V2 `POST /portfolio/events/orders` requires `ticker`, `side`, `count`, `price`, `time_in_force` and `self_trade_prevention_type`. Both `bid` and `ask` specify the YES price. Legacy `/portfolio/orders` write paths return 410 `deprecated_v1_order_endpoint`. Reads still use `/portfolio/orders`. [SRC-0110, lines 15, 21, 79–84, 114–128, 147–167, 290–315] [SRC-0099, lines 15–16, 73–86]

**201 means acceptance.** The required `order_id`, immediate `fill_count`, post-placement `remaining_count` and matching-engine `ts_ms` in Unix milliseconds describe processing. `client_order_id` is optional. With positive fills, `average_fill_price` and `average_fee_paid` describe volume-weighted averages, with fees expressed per contract. An IOC can finish with zero remaining and zero filled because the unfilled portion was canceled. [SRC-0110, lines 248–289] [SRC-0131, lines 49–57]

### Time in Force, Constraints and Cancellation

- `good_till_canceled` optionally takes `expiration_time` in Unix seconds. `GTT` is internal. `post_only` requires good-till-canceled. A crossing post-only order returns 400 on single create or an entry error inside a 201 batch. `immediate_or_cancel` excludes expiration and is the only mode allowing `reduce_only`, which caps size to the position. [SRC-0110, lines 168–212, 225–229] [SRC-0131, lines 49–64]
- A 409 `fill_or_kill_insufficient_resting_volume` means no trade. Separately, the self-crossing fill-or-kill notice preserves prior partial fills. `taker_at_cross` stops and cancels the taker. `maker` cancels the resting maker and continues matching, with any residual fill-or-kill taker quantity canceled. [SRC-0131, lines 59–64, 106] [SRC-0110, lines 317–327] [SRC-0109, lines 4448–4458]
- Batch create and cancel can fail validation as a whole before submission. After preliminary checks, entries execute sequentially in request order without atomicity. Inspect each entry for `error` even on 201 create or 200 cancel. Service errors can leave outcomes uncertain. [SRC-0107, lines 15–19, 80–90] [SRC-0131, lines 165–182]
- V2 cancel returns `order_id`, `reduced_by` and matching-engine `ts_ms`, optionally `client_order_id`. `reduced_by` measures contracts still available to cancel at processing. Prior fills and cancel-versus-fill ordering require independent reconciliation. [SRC-0108, lines 15–19, 95–107, 159–185]

### Routing, priority and amendment

`exchange_index` identifies the shard. An omitted index auto-routes when given `ticker` on create or amend, or `market_ticker` on cancel or decrease. Omitting both defaults to shard zero. Explicit `-1` requires a ticker. An order ID alone cannot establish routing. A wrong-shard single cancel can return 404 while the order remains live. Order groups are shard-specific. [SRC-0111, lines 60–76, 109] [SRC-0131, lines 153–161]

`queue_position_fp` measures contracts ahead on the same side at the same price, excluding better prices. Even a canceled order can return 200 and a value including zero for its former place while live data retains the order. Archival leads to 404. Verify order status separately. Queue position alone gives no empirical fill probability. [SRC-0120, lines 15, 107–117]

An amendment's `count` equals already-filled quantity plus desired remaining quantity. Expiry-only changes or size decreases preserve priority. Price changes or size increases send the order to the back of the queue. Omitting the expiry preserves the existing value, zero removes it and a new expiry must be in the future. [SRC-0103, lines 15–20, 167–198]

**Amendment conflict.** The December 10 changelog says omitted `price` preserves the resting price. The captured operation already requires both price and count and a future December 24 notice calls for both. Both the December 10 entry and the captured operation reject explicit `"0.0000"` on event markets. For an expiry-only amendment, the reference calls for the existing price and total count. Changing nothing returns 400 `AMEND_ORDER_NO_OP`. Enforcement of the price requirement remains uncertain. [SRC-0103, lines 15–20, 141–147, 167–198] [SRC-0109, lines 27–35, 228–238]

### Unknown outcomes and reconciliation

A 408, any 5xx, timeout, dropped response or corresponding batch-entry failure leaves the result unknown. Kalshi directs readers to reconcile via `user_orders` or order reads before considering another submission. A client ID is reserved within the subaccount and shard while the order is open, can change on amendment and can become reusable immediately after fill, cancellation or expiry. It provides no durable retry protection. [SRC-0131, lines 125–143, 180–182]

Match case-sensitive codes under `error.code`, then top-level `code` where applicable. The future December 17 OpenAPI notice describes generated-model changes for existing response shapes, including 400s with only `msg`. Another December 17 notice announces per-market subaccount multipliers for order-group limits. Recheck both announcements before use. [SRC-0131, lines 43–47] [SRC-0109, lines 81–108, 124–135]

## Portfolio and private streams

Use explicit subaccount and shard scope when comparing records. Defaults differ across operations. A subaccount-restricted key remains limited to its locked account. [SRC-0097, line 15] [SRC-0098, lines 235–245] [SRC-0099, lines 183–195] [SRC-0100, lines 177–195]

- **Cash.** A Predictions order draws on the specified subaccount's balance on its market shard. The balance guide excludes FCM and self-clearing members. Get Balance normally reads the primary account across shards. Providing only `exchange_index` sums `balance` across subaccounts on that shard for an unrestricted key. Specify `subaccount=0` for primary there. Keep available `balance_dollars` separate from `portfolio_value_dollars`. Valuation snapshots and per-subaccount reads can reflect different transfer stages. This endpoint allows one request per second on Basic and Advanced, five on higher tiers, with no burst. [SRC-0106, lines 17–35, 53–65] [SRC-0097, lines 15–19, 153–201] [SRC-0132, lines 46–48]
- **Positions.** Direct member reads default to primary and unsettled, including closed markets awaiting resolution. Fully exited rows can remain unless filtered by `count_filter=position`. Pages count events, with cursors specific to settlement status. `position_fp` is positive for YES, negative for NO. `market_exposure_dollars` is remaining cost basis excluding fees. `total_traded_dollars` includes past trades. Realized P&L is before fees, reported separately. Netting is set at the subaccount's first order in the event. [SRC-0098, lines 15–27, 235–245, 283–333]
- **Orders.** Unrestricted Get Orders defaults to all subaccounts, newest creation first, with `resting`, `canceled` or `executed` status filters. Ticker and event filters cannot be combined. Initial, filled and remaining counts describe the order's state. A single read can briefly show stale data or 404 after a write and currently omits the creation-time `cancel_order_on_pause` setting. [SRC-0099, lines 15–16, 118–191, 308–340] [SRC-0121, lines 15, 261–266]
- **Fills.** Unrestricted Get Fills defaults to all subaccounts. REST `fill_id` and legacy `trade_id` name the same fill. Join by `order_id` and retain quantity, YES and NO prices, taker flag, `fee_cost` and available execution time. The captured REST fill schema lacks a client order ID. Private WebSocket `fill` includes `trade_id`, `order_id`, optional `client_order_id`, fee and `post_position_fp`. [SRC-0100, lines 15–17, 129–199, 213–330] [SRC-0101, lines 93–207]
- **Subscriptions.** Authenticated `user_orders` reports creations, fills, cancellations and other updates. Its status can also be `unknown`. Repeated subscribe and updates read only plural `market_tickers` and can acknowledge a singular ticker without changing coverage. Both `user_orders` and `fill` use an empty filter for all markets. Adding tickers to an unfiltered subscription narrows it, and removing the last restores all. [SRC-0134, lines 15–24, 115–127, 160–195] [SRC-0101, lines 15–22]

Combine write responses, private updates and REST reconciliation. `GET /exchange/user_data_timestamp` gives approximate validation freshness for balances, order reads, fills and positions. The captured private schemas supply no equivalent to the book's sequence recovery contract. Cross-stream ordering, complete correction history, replay and atomic agreement remain unverified. [SRC-0125, lines 15, 21, 89–97] [SRC-0101, lines 77–207, 209–361] [SRC-0134, lines 75–127, 230–313]

The settlement endpoint names `read::mcp_portfolio` for resource-bound access. Its shared OAuth description names `read::compliance_partner` and omits settlements from its list. Delegated access requires clarification. [SRC-0124, lines 15–17, 85–89, 354–361]

## Historical Data Routing

Read `GET /historical/cutoff` per resource. `market_settled_ts` governs markets and their candles, `trades_created_ts` trades and fills, and `orders_updated_ts` canceled or fully executed orders. Resting orders and unsettled positions stay live. Events and series remain available through their original endpoints. A notice dated December 17, still in the future at capture, announces a gradual move from 60 to 35 days for settled markets, candles, trades, fills and settled positions, with order lookback unchanged. Use observed cutoffs to qualify any interval. [SRC-0077, lines 13–35, 41–61] [SRC-0109, lines 37–41]

`market_positions_last_updated_ts` is a backfill horizon. Settled positions transfer after a buffered whole-event handoff. For each subaccount, page live `settlement_status=all` first, then historical positions. Deduplicate by subaccount and ticker, allowing for overlap and movement across reads. Historical positions lack an equivalent set of settlement-record fields. [SRC-0077, lines 15–22, 31–35, 63–69]

## Market Lifecycle

An `initialized` market becomes `active` at scheduled open without an `activated` message. A market can become `inactive` during a pause. Reactivation of that market cancels resting orders. Scheduled closure is implicit for active or inactive markets, and close time can move. Moving a closed market's close into the future emits `close_date_updated` followed by `activated`. Expected expiration can precede trading close. [SRC-0128, lines 23–32, 44–60, 133–135]

**After close**, order operations including cancellations are rejected. New orders and requests against still-resting orders encounter REST 409 `market_inactive` or FIX `MARKET_INACTIVE`. After the exchange cancels those resting orders, a single cancel, amend or decrease instead finds REST 404 `not_found` or FIX `NOT_FOUND`. Batch cancel reports the error inside HTTP 200. A missing order needs timing and routing context. [SRC-0128, lines 81–83] [SRC-0111, lines 65–76]

**Venue pauses** have their own rules. Scheduled Thursday maintenance runs 3–5 a.m. ET, normally as a trading pause. Both trading and full exchange pauses block creation and amendment. Trading pauses allow cancellation and decrease. Full exchange pauses block both. Resting orders remain by default unless `cancel_order_on_pause` was enabled at creation. Read status flags only on a 200 response. A nondefault index returning all false can reflect a failed status read and merits confirmation. [SRC-0126, lines 17–21, 27–58]

**Determination and finalization.** A `determined` result starts the settlement timer. A challenge can produce `disputed` and a new determination can produce `amended`, restarting the timer. Payout at completion corresponds to WebSocket `settled` and REST `finalized` with `settlement_ts` populated. Timing depends on sources and review. Determination alone leaves cash availability unresolved, and these documents supply no basis for describing settlement as on-chain. [SRC-0128, lines 23–32, 59–60, 73–79, 129] [SRC-0129, lines 17, 27–29]

An event can match both `GET /events?status=settled` and `status=open` because any qualifying child suffices. On the ordinary lifecycle stream, `event_finalized` follows the last child's `settled` message and `finalized_ts` equals that child's `settled_ts` in Unix seconds. This notice excludes multivariate and cover events. [SRC-0128, lines 99–101, 141–143] [SRC-0127, lines 1231–1266] [SRC-0109, lines 184–190]

## Settlement and Payout

Only net positions settle. Binary winning contracts pay $1 each. For scalar outcomes each YES pays the settlement value and each NO pays $1 minus that value. Earlier collateral credits can make the balance change at settlement smaller than summed payouts. [SRC-0129, lines 17–25, 35]

**Settlement fee conflict.** The July fee schedule states zero settlement fees. The settlement guide specifies zero for simple YES/NO determinations and possible scalar rounding fees. A payout that would exceed balance precision rounds the balance down to $0.0001 for direct or $0.01 for non-direct members, charging the remainder. Keep both descriptions visible and confirm applicable terms. [SRC-0102, PDF p. 3] [SRC-0129, lines 31–35]

For `MECNET` or `DIRECNET` markets settling together, direct members and netting-enabled subaccounts of non-direct members receive grouped rounding per subaccount. The group fee can appear on one market, with other markets reporting zero. Reported payouts in this case are cut to $0.0001 and their sum can undershoot settlement by up to $0.0001 per market. [SRC-0129, lines 33–35]

Get Settlements covers direct members' live records and defaults to all subaccounts for unrestricted keys. `revenue_dollars` reports the position's payout after settlement rounding fees. `value_dollars` is the exact per-YES payout. An omitted value means no recorded value, distinct from explicit zero. Deprecated cent fields round down. Archived positions have different fields. [SRC-0124, lines 15–17, 172–179, 245–282] [SRC-0077, line 69]

**Settlement floors have no announced launch date.** The schema's `settlement_floor_dollars` describes a minimum YES payout, distinct from the settlement predicate's `floor_strike`. The guide explicitly says floors are not live. It describes early credit for direct members holding YES, different FCM treatment, cancellation at or below a raised YES floor, and possible cancellations in other markets after a downward correction. `MECNET` and `DIRECNET` events would remain on default bounds. [SRC-0118, lines 300–314, 337–362] [SRC-0129, line 25] [SRC-0133, lines 17–53]

## Fees and Fee Changes

The **July 7, 2026** effective schedule gives these event-contract models before rounding. `P` is price in dollars, `C` is contract count and `M` is the applicable multiplier for the role. Cancellation of a resting order has no maker fee. [SRC-0102, PDF p. 2]

| Execution role | Model | Default multiplier |
| --- | --- | --- |
| Immediate taker match | `M × 0.07 × C × P × (1 − P)` | 1 |
| Executed resting maker | `M × 0.0175 × C × P × (1 − P)` | 0 |

Match exact series and exceptions. The schedule lists maker/taker multipliers of 1/1 for `KXCPI`, 0/0 for `KXETHY`, and 2/1 for `KXMVE` excluding uncorrelated NFL combos. The series API distinguishes quadratic, quadratic with maker fees, combo maker fees and flat pricing. The API compares a 0.5 combo maker factor with a 0.25 standard maker factor. The schedule lists multipliers against its separate maker formula. An exact mapping between these conventions needs verification. Avoid applying both representations cumulatively. [SRC-0102, PDF pp. 2, 6–8] [SRC-0123, lines 189–207]

Check the current series type and multiplier, any event override taking precedence and the market's fee-waiver expiration. Both scheduled-change endpoints return latest scheduled time first. `GET /series/fee_changes` defaults to upcoming changes and supports `show_historical=true`. `GET /events/fee_changes` covers upcoming overrides only. Paired null overrides indicate clearing. The ordinary lifecycle channel emits `event_fee_update` when overrides are set or cleared. Preserve dated observations when evaluating an earlier fee. [SRC-0123, lines 189–207] [SRC-0117, lines 249–263] [SRC-0118, lines 325–330] [SRC-0122, lines 15, 21, 77–98, 113–148] [SRC-0116, lines 15–17, 24, 136–189] [SRC-0128, line 97] [SRC-0127, lines 1085–1145]

## Fee Rounding

The schedule defines upward rounding so fee plus position cost aligns to a centicent ($0.0001). Its illustrative tables show whole cents. The API rounding guide separately rounds the model fee up to $0.000001, then floors signed revenue less trade fee to the balance grid ($0.0001 direct or $0.01 non-direct). The difference is the rounding fee. Verify account class, time and actual fill reports before relying on the examples. [SRC-0102, PDF pp. 2, 4–5] [SRC-0112, lines 19–52] [SRC-0100, lines 297–319]

Rounding overpayment accumulates per order across maker and taker fills. Rebates use balance-grid increments and cannot make a fill's net fee negative. A terminal refund of every residual is unspecified. Keep trade rounding separate from settlement fees and credit timing. [SRC-0112, lines 36–60] [SRC-0129, lines 31–35]

## Storage and data rights

The Developer Agreement limits API access and data collection, caching, aggregation and storage to facilitating the member's own Kalshi trading. Third-party sharing needs prior written authorization. It prohibits monitoring Kalshi service availability, performance or functionality and use for benchmarking or competitive purposes. It separately addresses monitoring one’s own application, bounded retries with exponential backoff and compliance with limits. [SRC-0084, §§1, 3.1, 3.5, 4.1, 4.3, 5 and 8, PDF pp. 1–4]

The separate website Data Terms cover website data and metadata, restrict bulk extraction and archived data distribution, and prohibit AI use including output generation. The terms caution against using website data to validate or supplement feeds. Check API, website and negotiated feed rights independently. [SRC-0085, definition and §§I–II, PDF pp. 1–3]

Targeted private storage remains a design assumption. Public access alone establishes no exemption. The captured agreement gives no express field carve-out for IDs, titles, rules, quotes or raw payloads and no general research archive, retention period, post-close replay, bulk-history or hosted-model exemption. Confirm the operator's agreement, account, purpose, retention, test backfills, hosted processing and redistribution with the venue or legal owner. [SRC-0084, §§1, 3.1, 4.1 and 8, PDF pp. 1–4] [SRC-0085, §§I–II, PDF pp. 1–3]

## Related Pages

- [Market Relationship Taxonomy](../concepts/market-relationship-taxonomy.md)
- [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md)
- [Resolution and Settlement](../concepts/resolution-and-settlement.md)
- [Arbitrage and Execution Risk](../strategies/arbitrage-and-execution-risk.md)
- [Liquidity Provision and Execution Quality](../strategies/liquidity-provision-and-execution-quality.md)

## Sources and Claims

- [Orderbook Responses](../source-summaries/SRC-0023-orderbook-responses.md) · SRC-0023 · [CLM-0090] [CLM-0091]
- [Polymarket US Institutional Market Data Stream](../source-summaries/SRC-0060-polymarket-us-institutional-market-data-stream.md) · SRC-0060 · [CLM-0235] [CLM-0236] [CLM-0237] [CLM-0238]
- [Polymarket US Institutional Streaming Best Practices](../source-summaries/SRC-0066-polymarket-us-institutional-streaming-best-practices.md) · SRC-0066 · [CLM-0248] [CLM-0249]
- [Orderbook Updates](../source-summaries/SRC-0069-kalshi-orderbook-updates-2026-12-03.md) · SRC-0069 · [CLM-0101] [CLM-0102] [CLM-0254] [CLM-0255] [CLM-0256]
- [Multivariate Market Lifecycle Channel](../source-summaries/SRC-0072-kalshi-multivariate-market-lifecycle-channel.md) · SRC-0072 · [CLM-0263]
- [Cover Market Lifecycle Channel](../source-summaries/SRC-0073-kalshi-cover-market-lifecycle-channel.md) · SRC-0073 · [CLM-0264]
- [WebSocket Quick Start](../source-summaries/SRC-0074-kalshi-websocket-quick-start.md) · SRC-0074 · [CLM-0265] [CLM-0266]
- [Targets and Milestones](../source-summaries/SRC-0075-kalshi-targets-and-milestones.md) · SRC-0075 · [CLM-0267]
- [Get Market Orderbook](../source-summaries/SRC-0076-kalshi-market-orderbook-2026-12-03.md) · SRC-0076 · [CLM-0088] [CLM-0089] [CLM-0179] [CLM-0181] [CLM-0182] [CLM-0184] [CLM-0185] [CLM-0186] [CLM-0187] [CLM-0188] [CLM-0189] [CLM-0268] [CLM-0269]
- [Historical Data](../source-summaries/SRC-0077-kalshi-historical-data-2026-12-03.md) · SRC-0077 · [CLM-0115] [CLM-0116] [CLM-0270]
- [Developer Agreement v1.1](../source-summaries/SRC-0084-kalshi-developer-agreement.md) · SRC-0084 · [CLM-0285] [CLM-0286]
- [Data Terms of Service](../source-summaries/SRC-0085-kalshi-data-terms-of-service.md) · SRC-0085 · [CLM-0287]
- [Quick Start Market Data](../source-summaries/SRC-0093-kalshi-quick-start-market-data-2026-12-03.md) · SRC-0093 · [CLM-0198] [CLM-0199] [CLM-0299]
- [KalshiEX DEBTSIZE Contract Amendment Filing](../source-summaries/SRC-0096-kalshi-debtsize-contract-amendment.md) · SRC-0096 · [CLM-0302]
- [Get Balance](../source-summaries/SRC-0097-kalshi-get-balance.md) · SRC-0097 · [CLM-0303] [CLM-0304]
- [Get Positions](../source-summaries/SRC-0098-kalshi-get-positions.md) · SRC-0098 · [CLM-0305] [CLM-0306]
- [Get Orders](../source-summaries/SRC-0099-kalshi-get-orders.md) · SRC-0099 · [CLM-0307] [CLM-0308]
- [Get Fills](../source-summaries/SRC-0100-kalshi-get-fills.md) · SRC-0100 · [CLM-0309] [CLM-0310]
- [User Fills WebSocket](../source-summaries/SRC-0101-kalshi-user-fills-websocket.md) · SRC-0101 · [CLM-0311] [CLM-0312]
- [Fee Schedule (July 7, 2026)](../source-summaries/SRC-0102-kalshi-fee-schedule-2026-07-07.md) · SRC-0102 · [CLM-0313] [CLM-0314] [CLM-0315] [CLM-0316]
- [Amend Order (V2)](../source-summaries/SRC-0103-kalshi-amend-order-v2.md) · SRC-0103 · [CLM-0317] [CLM-0318]
- [API Environments and Endpoints](../source-summaries/SRC-0104-kalshi-api-environments-2026-12-16.md) · SRC-0104 · [CLM-0190] [CLM-0191] [CLM-0192] [CLM-0193] [CLM-0319]
- [API Keys](../source-summaries/SRC-0105-kalshi-api-keys-2026-12-16.md) · SRC-0105 · [CLM-0171] [CLM-0173] [CLM-0175] [CLM-0176] [CLM-0177] [CLM-0178] [CLM-0320] [CLM-0321] [CLM-0322] [CLM-0323] [CLM-0324]
- [Balances and Transfers](../source-summaries/SRC-0106-kalshi-balances.md) · SRC-0106 · [CLM-0325] [CLM-0326]
- [Batch Create Orders (V2)](../source-summaries/SRC-0107-kalshi-batch-create-orders-v2.md) · SRC-0107 · [CLM-0327] [CLM-0328]
- [Cancel Order (V2)](../source-summaries/SRC-0108-kalshi-cancel-order-v2-2026-12-16.md) · SRC-0108 · [CLM-0233] [CLM-0234] [CLM-0329]
- [API Changelog](../source-summaries/SRC-0109-kalshi-changelog-2026-12-16.md) · SRC-0109 · [CLM-0283] [CLM-0284] [CLM-0330] [CLM-0331] [CLM-0332] [CLM-0333] [CLM-0334] [CLM-0335]
- [Create Order (V2)](../source-summaries/SRC-0110-kalshi-create-order-v2-2026-12-16.md) · SRC-0110 · [CLM-0094] [CLM-0095] [CLM-0227] [CLM-0228] [CLM-0229] [CLM-0230] [CLM-0336] [CLM-0337] [CLM-0338]
- [Exchange Sharding](../source-summaries/SRC-0111-kalshi-exchange-sharding.md) · SRC-0111 · [CLM-0339] [CLM-0340]
- [Fee Rounding](../source-summaries/SRC-0112-kalshi-fee-rounding-2026-12-16.md) · SRC-0112 · [CLM-0231] [CLM-0232] [CLM-0341]
- [Fixed-Point Representation](../source-summaries/SRC-0113-kalshi-fixed-point-migration-2026-12-16.md) · SRC-0113 · [CLM-0092] [CLM-0093] [CLM-0342] [CLM-0343]
- [Generate API Key](../source-summaries/SRC-0114-kalshi-generate-api-key-2026-12-16.md) · SRC-0114 · [CLM-0194] [CLM-0195] [CLM-0344] [CLM-0345]
- [Get API Keys](../source-summaries/SRC-0115-kalshi-get-api-keys-2026-12-16.md) · SRC-0115 · [CLM-0197] [CLM-0346]
- [Get Event Fee Changes](../source-summaries/SRC-0116-kalshi-get-event-fee-changes-2026-12-16.md) · SRC-0116 · [CLM-0106] [CLM-0107] [CLM-0347]
- [Get Event](../source-summaries/SRC-0117-kalshi-get-event-2026-12-16.md) · SRC-0117 · [CLM-0082] [CLM-0083] [CLM-0348] [CLM-0349] [CLM-0350]
- [Get Market](../source-summaries/SRC-0118-kalshi-get-market-2026-12-16.md) · SRC-0118 · [CLM-0085] [CLM-0086] [CLM-0087] [CLM-0297] [CLM-0298] [CLM-0351] [CLM-0352]
- [Get Markets](../source-summaries/SRC-0119-kalshi-get-markets-2026-12-16.md) · SRC-0119 · [CLM-0258] [CLM-0259] [CLM-0353] [CLM-0354]
- [Get Order Queue Position](../source-summaries/SRC-0120-kalshi-get-order-queue-position.md) · SRC-0120 · [CLM-0355] [CLM-0356]
- [Get Order](../source-summaries/SRC-0121-kalshi-get-order.md) · SRC-0121 · [CLM-0357] [CLM-0358]
- [Get Series Fee Changes](../source-summaries/SRC-0122-kalshi-get-series-fee-changes-2026-12-16.md) · SRC-0122 · [CLM-0104] [CLM-0105] [CLM-0359]
- [Get Series](../source-summaries/SRC-0123-kalshi-get-series-2026-12-16.md) · SRC-0123 · [CLM-0080] [CLM-0081] [CLM-0360] [CLM-0361]
- [Get Settlements](../source-summaries/SRC-0124-kalshi-get-settlements.md) · SRC-0124 · [CLM-0362] [CLM-0363] [CLM-0364]
- [Get User Data Timestamp](../source-summaries/SRC-0125-kalshi-get-user-data-timestamp.md) · SRC-0125 · [CLM-0365]
- [Maintenance and Pauses](../source-summaries/SRC-0126-kalshi-maintenance-and-pauses.md) · SRC-0126 · [CLM-0366] [CLM-0367] [CLM-0368]
- [Market & Event Lifecycle](../source-summaries/SRC-0127-kalshi-market-and-event-lifecycle-2026-12-16.md) · SRC-0127 · [CLM-0260] [CLM-0261] [CLM-0262] [CLM-0369] [CLM-0370]
- [Market Lifecycle](../source-summaries/SRC-0128-kalshi-market-lifecycle-2026-12-16.md) · SRC-0128 · [CLM-0110] [CLM-0271] [CLM-0272] [CLM-0371] [CLM-0372] [CLM-0373]
- [Market Settlement](../source-summaries/SRC-0129-kalshi-market-settlement-2026-12-16.md) · SRC-0129 · [CLM-0374] [CLM-0375] [CLM-0376] [CLM-0377] [CLM-0378]
- [Order direction (outcome_side and book_side)](../source-summaries/SRC-0130-kalshi-order-direction.md) · SRC-0130 · [CLM-0379] [CLM-0380] [CLM-0381]
- [Order Errors](../source-summaries/SRC-0131-kalshi-order-errors.md) · SRC-0131 · [CLM-0382] [CLM-0383] [CLM-0384] [CLM-0385] [CLM-0386]
- [Rate Limits and Tiers](../source-summaries/SRC-0132-kalshi-rate-limits-2026-12-16.md) · SRC-0132 · [CLM-0281] [CLM-0282] [CLM-0387] [CLM-0388] [CLM-0389]
- [Settlement Bounds](../source-summaries/SRC-0133-kalshi-settlement-bounds.md) · SRC-0133 · [CLM-0390] [CLM-0391]
- [User Orders](../source-summaries/SRC-0134-kalshi-user-orders.md) · SRC-0134 · [CLM-0392] [CLM-0393]
- [WebSocket Connection](../source-summaries/SRC-0135-kalshi-websocket-connection-2026-12-16.md) · SRC-0135 · [CLM-0098] [CLM-0099] [CLM-0100] [CLM-0394] [CLM-0395] [CLM-0396]
