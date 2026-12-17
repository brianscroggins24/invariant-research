---
page_id: CONCEPT-0002
title: Prediction Market Mechanics
page_type: concept
status: reviewed
created_at: 2026-06-28
updated_at: 2026-12-16
sources:
  - SRC-0003
  - SRC-0004
  - SRC-0005
  - SRC-0008
  - SRC-0009
  - SRC-0010
  - SRC-0014
  - SRC-0015
  - SRC-0016
  - SRC-0017
  - SRC-0018
  - SRC-0023
  - SRC-0050
  - SRC-0051
  - SRC-0052
  - SRC-0053
  - SRC-0054
  - SRC-0056
  - SRC-0069
  - SRC-0076
  - SRC-0077
  - SRC-0079
  - SRC-0097
  - SRC-0098
  - SRC-0099
  - SRC-0100
  - SRC-0101
  - SRC-0102
  - SRC-0108
  - SRC-0109
  - SRC-0110
  - SRC-0112
  - SRC-0113
  - SRC-0116
  - SRC-0118
  - SRC-0119
  - SRC-0120
  - SRC-0121
  - SRC-0122
  - SRC-0123
  - SRC-0125
  - SRC-0130
  - SRC-0131
  - SRC-0132
  - SRC-0134
  - SRC-0135
related_pages:
  - CONCEPT-0001
  - CONCEPT-0003
  - STRATEGY-0001
  - PLATFORM-0001
  - PLATFORM-0002
  - PLATFORM-0003
tags:
  - prediction-markets
  - order-book
  - liquidity
  - execution
---

# Prediction Market Mechanics

## Purpose

Explain how quoted prices, executable quantities and costs differ. The platform pages carry the detailed schemas. Unless labeled US, Polymarket references below concern the international platform. Its token and settlement model cannot be assumed for the US. The US order evidence dates to October 14, 2026. The Kalshi references combine December 2026 captures with earlier evidence.

## Quoted Price Versus Executable Price

- Polymarket shows probability-style prices, but the displayed value is not a promise of executable size at that price. [CLM-0051] [CLM-0052] [CLM-0053]
- Kalshi’s Get Market schema lists bid and ask prices for both outcomes. Its explicit size fields are `yes_bid_size_fp` and `yes_ask_size_fp`. A cached listing can lag the exchange. [SRC-0118, lines 222–246, CLM-0086] [SRC-0119, line 36]
- Repository synthesis: a quoted price is informational until there is sufficient depth to execute at that level.

## Bids and Asks

- Polymarket documents both bids and asks directly. [CLM-0051] [CLM-0053]
- Kalshi’s binary REST order book supplies ascending YES and NO bid levels. The final level on each nonempty side is its best bid. Subtracting a native NO bid from $1 gives the implied YES ask at the same quantity. Even an unknown ticker can return `200` with empty arrays. [SRC-0076, lines 7 and 109–159, CLM-0088, CLM-0089] [SRC-0023, lines 52 and 98–135, CLM-0090, CLM-0091]
- Kalshi V2 order prices use the YES scale. A `bid` buys YES and an `ask` sells YES. On order and fill responses `outcome_side` YES/NO maps to `book_side` bid/ask. Public trades report the taker’s direction. Direction alone does not change the price. [SRC-0110, lines 158–166 and 292–299, CLM-0094, CLM-0095] [SRC-0130, lines 17–51]

## Spread

- The spread is the gap between the best bid and the best ask.
- `SRC-0009` explicitly treats spread as a price gap that matters for trade quality. [CLM-0053]
- `SRC-0023` shows that when only bid books are returned, the spread must be derived from the complementary side rather than read directly. [CLM-0090] [CLM-0091]

## Midpoint

- The midpoint is a descriptive summary of the top of book, not an execution guarantee.
- `SRC-0009` uses midpoint as a display convention and separately warns that execution happens at the bid or ask. [CLM-0052]
- Repository synthesis: midpoint can be useful for visualization, but executable evaluation must still use depth and fill assumptions.

## Order-Book Depth

- Depth is the available size at each price level.
- Large orders can move price significantly, so theoretical profit must be checked at executable size, not only at quoted top-of-book size. [CLM-0053]
- `SRC-0004` treats depth as an execution constraint and proposes limiting position size relative to depth, but that is practitioner guidance rather than venue policy. [CLM-0023] [CLM-0019]

## Liquidity

- Liquidity is the practical capacity to trade without moving the market too much.
- `SRC-0003` and `SRC-0004` both treat liquidity constraints as central to whether a logical opportunity is worth pursuing. [CLM-0009] [CLM-0010] [CLM-0023]

## Slippage

- Slippage is the gap between a quoted edge and the realized fill quality once the order consumes depth.
- `SRC-0004` uses VWAP language to estimate fill quality, but the reviewed sources do not establish a universal slippage formula. [CLM-0023]
- Repository synthesis: slippage is a venue- and size-dependent execution effect, not a fixed constant.

## Price Levels and Size

- Polymarket order books expose price levels with size arrays. [CLM-0067] [CLM-0068] [CLM-0073]
- Kalshi uses fixed-point strings for dollar prices and contract counts. A market’s `price_ranges` sets the valid price grid. Combo and cover lifecycle channels omit grid-change notices, so the market record matters even when a stream is available. [SRC-0113, lines 17–27, 45–50 and 83, CLM-0092] [SRC-0118, lines 402–411]
- A whole-contract order can receive fractional fills on a supporting market. The April changelog describes all active markets in the specified responses as fractional and July records removal of `Market.fractional_trading_enabled`. The migration guide still qualifies support and Order Errors still gives a whole-contract-only example. Preserve fractional quantities and flag the unresolved scope of the example. [SRC-0113, lines 87–102, CLM-0093] [SRC-0109, lines 3290–3298 and 2332–2341] [SRC-0131, line 77]

## Partial Fills

- Polymarket distinguishes trade and order status and permits cancellation of the unfilled portion. [SRC-0010, CLM-0057]
- Kalshi V2 `fill_count` measures immediate fills. `remaining_count` reflects the state after placement, including cancellation of the unmatched portion of an immediate-or-cancel order. A zero remainder can therefore accompany zero fills. `average_fee_paid` is a volume-weighted fee per contract, present only for a positive fill. [SRC-0110, lines 266–283, CLM-0228] [SRC-0131, lines 51–57]
- Order records distinguish initial, cumulative filled and remaining counts and separate maker and taker costs and fees. V2 cancellation reports `reduced_by` for the remaining quantity actually canceled and `ts_ms` for matching-engine processing. Earlier executions still count. [SRC-0099, lines 15–17 and 316–340, CLM-0307, CLM-0308] [SRC-0108, lines 159–185, CLM-0234]

### Kalshi fill and position records

Direct members’ REST fills have `fill_id` (also called `trade_id`), `order_id`, count, prices, role and fee. Older fills move to `GET /historical/fills`. Private WebSocket fills identify the trade and order with an optional client order ID. The documented message has no `seq` field. The schema alone cannot establish replay support. The separate `user_orders` stream reports order changes asynchronously. [SRC-0100, lines 15–18 and 213–330, CLM-0309, CLM-0310] [SRC-0101, lines 15–22 and 209–361, CLM-0311, CLM-0312] [SRC-0134, lines 15–24] [SRC-0121, line 15]

Unrestricted order and fill queries default to all subaccounts. Positions default to the primary subaccount and unsettled positions, with pages counted by event. Signed `position_fp` tracks net exposure, `market_exposure_dollars` tracks remaining cost basis excluding fees, and `realized_pnl_dollars` is before fees. A comparison requires the same account scope, time and filters. [SRC-0099, lines 184–191] [SRC-0100, lines 177–184] [SRC-0077, lines 65–67] [SRC-0098, lines 15–27 and 283–333, CLM-0305, CLM-0306]

## US Order State and Quantity Evidence

US conceptual documentation describes one YES instrument and separately identifies buy bids and sell offers. That helps explain the concept but does not prove a complete mapping for all raw-book or alternate API encodings. [SRC-0050, CLM-0208] [SRC-0051, CLM-0211]

The US Order schema distinguishes original, cumulative filled and remaining quantity. Pending cancellation means received but still awaiting processing. A successful cancellation response is empty. These observations and Kalshi’s cancellation quantities cannot establish which request wins a race. [SRC-0053, CLM-0217, CLM-0218] [SRC-0054, CLM-0220] [SRC-0108, lines 159–185, CLM-0234]

US Execution events may be fills or non-fill events, and lastShares uses a string while aggregate Order quantities use number/double. Quantity increments depend on the market. The US guide describes most markets at 0.01 contracts with whole-contract exceptions. Do not generalize one market's precision or infer missing values. [SRC-0052, CLM-0213, CLM-0216] [SRC-0053, CLM-0217] [SRC-0056, CLM-0225–0226, lines 9–32]

## Conditional Analysis Versus Empirical Prediction

In a hypothetical sequence, the filled quantity constrains the remaining exposure. Kalshi’s `taker_at_cross` preserves earlier fills when it cancels the incoming order at a self-cross. The `maker` option cancels the resting order and continues matching. Actual latency and event ordering still require evidence. [SRC-0050, CLM-0209, CLM-0210] [SRC-0052, CLM-0215, CLM-0216] [SRC-0053, CLM-0218] [SRC-0110, lines 317–327, CLM-0230]

Kalshi’s queue position counts contracts ahead at the same price and side. It excludes better prices and can return `200` for an already canceled order still in live data. A recent write can briefly read as `404` or stale state, and the user-data timestamp is approximate. A queue observation by itself gives no fill probability. [SRC-0120, lines 15 and 107–117] [SRC-0121, line 15] [SRC-0125, line 15]

A scenario cannot establish realized profit, liquidation value, cash availability or authority to submit or cancel an order. Record missing relationships, outcomes, costs and sequencing evidence explicitly. The ability to describe an order does not validate the captured data.

## Fee Aggregation and Date Scope

The discussion below remains capture-date scoped. For current documentary fee, quantity and book semantics, see the December refresh on [Polymarket US](../platforms/polymarket-us.md#fee-evidence-and-effective-periods) and [Kalshi](../platforms/kalshi.md#book-coverage-and-cross-market-overlap). Exact fees still require applicable market, account, channel and time.

The US standard rules distinguish cumulative adjustments for aggressive orders from independently rounded maker rebates. The December capture separates API and app/web pricing and announces a time-limited API straight-trade rebate. A published date alone cannot establish individual eligibility, rollout or payment timing. [SRC-0079, lines 9–54, 258–262 and 311–346, CLM-0273, CLM-0274, CLM-0275]

Kalshi’s July 7, 2026 schedule separates maker and taker fees, with series exceptions. Its text aligns fee plus position cost to a centicent while the examples show whole cents. The rounding guide rounds the model fee up to $0.000001 and aligns the signed balance change down to $0.0001 for direct members or $0.01 for non-direct members. Accumulated overpayment carries across maker and taker fills of one order. Rebates cannot push the net fill fee below zero. The table alone cannot establish per-fill precision. [SRC-0102, PDF pp. 2 and 4–11, CLM-0313, CLM-0314, CLM-0315] [SRC-0112, lines 19–60, CLM-0231, CLM-0232]

A fee estimate also needs the applicable series terms and any event override. The series schema describes a 0.5 maker multiplier for `quadratic_with_combo_maker_fees` and 0.25 for the ordinary maker variant. Keep these values distinct from the July table’s series multipliers. [SRC-0123, lines 195–207] [SRC-0102, PDF pp. 2 and 6–11, CLM-0315] The series change list includes earlier changes only with `show_historical=true`. The event change list covers upcoming overrides and identifies a cleared override when both fields are null. These lists alone leave gaps in a historical fee reconstruction. [SRC-0123, lines 189–207, CLM-0081] [SRC-0122, lines 15, 77–98 and 161–167, CLM-0104, CLM-0105] [SRC-0116, lines 15–17 and 136–189, CLM-0106, CLM-0107]

## Execution Quantity

- Execution quantity is the amount that can actually be filled at acceptable cost.
- `SRC-0004` argues that theoretical profit must be evaluated at executable size, but `SRC-0005` shows that the underlying math only guarantees a profit bound under its assumptions. [CLM-0015] [CLM-0026]
- Practical sizing should therefore respect depth, fees, and order-book shape.

## Venue-Local Order-Book Representations

- Polymarket exposes both sides directly in its order-book surfaces. [CLM-0051] [CLM-0067] [CLM-0068]
- Kalshi’s WebSocket order book selects markets by ticker and sends a snapshot followed by deltas. At the captured default (`use_yes_price=false`), a 30¢ NO level implies a 70¢ YES ask. With `true`, the NO side already reports 70¢ in both message types. Complementing again would reverse the price. Kalshi plans a default change followed by flag removal, with dates pending. [SRC-0069, lines 12–20, CLM-0101, CLM-0102, CLM-0254] [SRC-0130, lines 71–106] [SRC-0135, lines 363–392, CLM-0100]
- `seq` counts messages per subscription. Real-time exchange clocks can align changes for the same market across connections outside maintenance. Conflated clocks can decrease. A conflated gap calls for replacement snapshots for every subscribed market or acknowledged unsubscription followed by resubscription. These recovery instructions do not promise replay. [SRC-0069, lines 24–42, CLM-0255, CLM-0256]

## Why Midpoint Is Not an Execution Guarantee

- `SRC-0009` explicitly distinguishes display price from execution price. [CLM-0052]
- `SRC-0014` and `SRC-0076` show that actual order-book snapshots carry depth and side-specific levels, so execution must still consume available size. [CLM-0067] [CLM-0088] [CLM-0089]
- Repository synthesis: midpoint can be misleading if depth is thin or if the complementary side moves while the order is staged.

## Mutable Platform Details

- Polymarket websocket and fee behavior are mutable and date-sensitive. [CLM-0069] [CLM-0070] [CLM-0071] [CLM-0076] [CLM-0077] [CLM-0078] [CLM-0079]
- Kalshi’s balance endpoint has its own request budget. The general rate-limit guide distinguishes operation buckets from a concurrent WebSocket cap shared across Predictions and Perps. Publicly cacheable responses omit the rate-limit headers. [SRC-0097, line 19, CLM-0304] [SRC-0132, lines 80–110 and 133–147, CLM-0281, CLM-0282]
- Refresh these facts before implementation.

## Open Questions

- What is the best venue-neutral way to model depth when one venue publishes both sides and the other publishes complementary bid books?
- Which gaps can be reconciled across private fills and order records when no replay guarantee is documented?
- How should fixed-point quantities be normalized without losing the original venue semantics?

## Related Pages

- [Market Relationship Taxonomy](../concepts/market-relationship-taxonomy.md)
- [Resolution and Settlement](../concepts/resolution-and-settlement.md)
- [Arbitrage and Execution Risk](../strategies/arbitrage-and-execution-risk.md)
- [Polymarket](../platforms/polymarket.md)
- [Kalshi](../platforms/kalshi.md)
- [Polymarket US](../platforms/polymarket-us.md)

## Sources and Claims

- `SRC-0008` and `SRC-0009`: [CLM-0048], [CLM-0049], [CLM-0050], [CLM-0051], [CLM-0052], [CLM-0053]
- `SRC-0010`, `SRC-0014`, `SRC-0015`, `SRC-0016`: [CLM-0054], [CLM-0055], [CLM-0056], [CLM-0057], [CLM-0067], [CLM-0068], [CLM-0069], [CLM-0070], [CLM-0071], [CLM-0072], [CLM-0073], [CLM-0074], [CLM-0075]
- Theory and practitioner guidance [SRC-0003, CLM-0009, CLM-0010] [SRC-0004, CLM-0015, CLM-0019, CLM-0023] [SRC-0005, CLM-0026]
- International Polymarket fees and limits [SRC-0017, CLM-0076, CLM-0077] [SRC-0018, CLM-0078, CLM-0079]
- Polymarket US order evidence [SRC-0050, CLM-0208, CLM-0209, CLM-0210] [SRC-0051, CLM-0211] [SRC-0052, CLM-0213, CLM-0215, CLM-0216] [SRC-0053, CLM-0217, CLM-0218] [SRC-0054, CLM-0220] [SRC-0056, CLM-0225, CLM-0226] [SRC-0079, CLM-0273, CLM-0274, CLM-0275]
- Kalshi price and quantity [SRC-0118, CLM-0085, CLM-0086] [SRC-0119, line 36] [SRC-0076, CLM-0088, CLM-0089] [SRC-0023, CLM-0090, CLM-0091] [SRC-0113, CLM-0092, CLM-0093] [SRC-0109, lines 2332–2341 and 3290–3298] [SRC-0131, lines 51–57 and 77]
- Kalshi book pricing and recovery [SRC-0130, lines 17–51 and 71–106] [SRC-0135, CLM-0100] [SRC-0069, CLM-0101, CLM-0102, CLM-0254, CLM-0255, CLM-0256]
- Kalshi orders, fills and positions [SRC-0110, CLM-0094, CLM-0095, CLM-0228, CLM-0230] [SRC-0108, CLM-0234] [SRC-0099, CLM-0307, CLM-0308] [SRC-0100, CLM-0309, CLM-0310] [SRC-0101, CLM-0311, CLM-0312] [SRC-0098, CLM-0305, CLM-0306] [SRC-0077, lines 65–67]
- Kalshi order visibility [SRC-0120, line 15] [SRC-0121, line 15] [SRC-0125, line 15] [SRC-0134, lines 15–24]
- Kalshi fees [SRC-0102, CLM-0313, CLM-0314, CLM-0315] [SRC-0112, CLM-0231, CLM-0232] [SRC-0123, CLM-0081] [SRC-0122, CLM-0104, CLM-0105] [SRC-0116, CLM-0106, CLM-0107]
- Kalshi limits [SRC-0097, CLM-0304] [SRC-0132, CLM-0281, CLM-0282]
