---
page_id: CONCEPT-0003
title: Resolution and Settlement
page_type: concept
status: reviewed
created_at: 2026-06-28
updated_at: 2026-12-16
sources:
  - SRC-0008
  - SRC-0010
  - SRC-0011
  - SRC-0017
  - SRC-0077
  - SRC-0097
  - SRC-0098
  - SRC-0102
  - SRC-0106
  - SRC-0109
  - SRC-0117
  - SRC-0118
  - SRC-0119
  - SRC-0124
  - SRC-0128
  - SRC-0129
  - SRC-0133
related_pages:
  - CONCEPT-0001
  - CONCEPT-0002
  - STRATEGY-0001
  - PLATFORM-0001
  - PLATFORM-0002
tags:
  - settlement
  - resolution
  - payout
  - lifecycle
---

# Resolution and Settlement

## Purpose

Distinguish outcome determination, payout, redemption, finalization and available cash. Polymarket here refers to the international platform. The US platform requires separate evidence.

## Resolution and Determination

- Polymarket resolves markets through the UMA Optimistic Oracle and defined market rules. [CLM-0058] [CLM-0059]
- Kalshi sets `result` after close when it knows the outcome. A settlement timer runs while the market is `determined`. A challenge can lead to `disputed` and then `amended`, which restarts the timer. [SRC-0128, lines 25–32 and 73–79, CLM-0110]
- Repository interpretation distinguishes an outcome decision from order matching.

## Settlement

- Polymarket order settlement is scoped to an individual matched trade, not to a whole multi-leg strategy. [CLM-0054]
- Kalshi settles net positions automatically after determination and transfers funds. Timing can vary with the market type, availability of data and need for manual review. [SRC-0129, lines 17–29]
- The two venues use different settlement language, so the same term must not be assumed to mean the same mechanism.

## Payout and Redemption

- Polymarket winning tokens redeem for $1 each through the collateral adapter into pUSD. [CLM-0060]
- Polymarket positions are balances of outcome tokens, so payout is a token-redemption process. [CLM-0048] [CLM-0049] [CLM-0050]
- On Kalshi, a simple YES or NO determination pays $1 per winning contract. For a scalar result each YES contract receives the settlement value and each NO contract receives $1 minus that value. These are per-contract amounts before settlement adjustments. [SRC-0129, lines 21–24 and 33–35]

## Finalization

- Kalshi’s WebSocket `settled` event corresponds to processing the payout. REST reports the terminal market status `finalized` with `settlement_ts`. The two labels describe the same transition. [SRC-0128, lines 25–32, 59–60, 73–79 and 129, CLM-0110]
- A Kalshi event can match `GET /events?status=settled` as soon as any child settles. The `market_lifecycle_v2` channel sends `event_finalized` after the last child settles. The notice excludes multivariate (`KXMVE`) and cover (`KXRFQ`) events. [SRC-0128, lines 91–101 and 143] [SRC-0109, lines 184–190]

## Cash Availability

- A closed Kalshi market can still have unsettled positions with nonzero quantities and cost basis. The default positions query includes these. Determination alone gives no assurance of spendable cash. [SRC-0098, lines 15–21, CLM-0305] [SRC-0128, lines 73–79]
- With collateral return, a prior credit can make the settlement balance change smaller than the sum of reported payouts. Kalshi defines the netting type per event and requires account or subtrader enablement. The position reports `netting_enabled`. [SRC-0129, lines 33–35] [SRC-0117, lines 179–200, CLM-0083] [SRC-0098, lines 329–333, CLM-0306]
- Kalshi’s balance endpoint aggregates shards by default. For unrestricted access, specifying only `exchange_index` sums balances across subaccounts on that shard. In the API balance guide’s scope, a Predictions order draws only on its own subaccount and market shard. The guide excludes FCM and self-clearing members. [SRC-0097, lines 15–19, CLM-0303] [SRC-0106, lines 17–22, 32–34 and 53–55]
- For Polymarket, the redemption path is explicit, but the settlement of one matched trade is not the same as the completion of a multi-leg strategy. [CLM-0054] [CLM-0060]

## Order Settlement Versus Market Settlement

- Order settlement concerns how a matched trade is closed out.
- Market settlement concerns how the market’s final outcome turns into payouts or redemptions.
- Compare Polymarket’s account of a matched trade [SRC-0010, CLM-0054] with Kalshi’s account of net positions at payout [SRC-0129, lines 17–24].

## Polymarket Model

- Market resolution uses an oracle and market rules.
- Winning tokens redeem through the collateral adapter.
- Atomicity applies to the settlement of one matched trade, not to a strategy with multiple independently submitted legs. [CLM-0054] [CLM-0060]

## Kalshi Model

### Scalar fees and settlement records

The July 7, 2026 Kalshi fee schedule states that there are no settlement fees. The settlement guide agrees for simple YES/NO determinations but allows a scalar fee when the payout would leave a balance finer than the member’s precision. It rounds the balance down to $0.0001 for direct members or $0.01 for non-direct members and charges the remainder. The sources leave the fee treatment for a specific scalar settlement unresolved without applicable account and settlement evidence. [SRC-0102, p. 3, CLM-0316] [SRC-0129, line 33]

For markets settling together in a `MECNET` or `DIRECNET` event, the guide groups rounding separately per subaccount for direct members and for non-direct subaccounts with netting enabled. It permits the entire group fee to appear on one market. In that case, truncating each reported payout can leave the summed reports up to $0.0001 per market below the amount paid. [SRC-0129, lines 33–35]

For direct members, `GET /portfolio/settlements` reports live settlement records. `value_dollars` gives one YES contract’s payout and may be absent when no value was recorded. Zero is a distinct result. `revenue_dollars` gives the position payout after any settlement rounding fee. Deprecated cent fields discard sub-cent amounts. [SRC-0124, lines 15–17 and 245–282]

Archived positions have different fields. The historical guide describes a buffered handoff of an entire event and identifies no historical endpoint with equivalent settlement fields. A position cutoff alone cannot establish which records have moved. [SRC-0077, lines 15–35 and 65–69, CLM-0115, CLM-0116, CLM-0270] [SRC-0098, lines 15–21, CLM-0305]

### Announced settlement floors

Kalshi’s market schema describes a lower bound on YES payouts and the settlement guide describes possible early credits. The dedicated bounds guide explicitly says floors are not live and gives no launch date. Exclude hypothetical floor credits from claims of available cash. [SRC-0118, lines 300–314, CLM-0298] [SRC-0129, line 25] [SRC-0133, lines 17–21]

## Cross-Platform Differences

- Polymarket’s model is token-and-redemption based.
- Kalshi’s model is exchange lifecycle and payout based.
- Repository interpretation keeps each platform’s evidence for matching, payout and cash availability separate.

## Timing Uncertainty

- Polymarket resolution can involve oracle challenge windows. [CLM-0059]
- Scheduled opening can occur without an activation event. Reactivation and reopening have explicit notices. After close, new orders and requests against still-resting orders receive REST `409 market_inactive`. After automatic cancellation, cancel, amend and decrease requests receive `404 not_found`. A batch cancel can return `200` with the error on the individual entry. FIX has its own error names. [SRC-0128, lines 48–58 and 83, CLM-0271]
- Timing therefore requires venue-specific handling.

## Mutable Platform Facts

See the venue notes on [Kalshi rule fields and notifications](../platforms/kalshi.md#native-grouping-and-metadata) and [Polymarket US contract modifications](../platforms/polymarket-us.md#native-grouping-and-rule-metadata).

- Polymarket oracle/resolution details and fee behavior are venue-specific and date-sensitive. [CLM-0058] [CLM-0059] [CLM-0076] [CLM-0077]
- Kalshi market listing filters can disagree with the returned status. For example, a stored active market past close can match both `open` and `closed` while returning `closed`. Cached listing data may lag. [SRC-0119, lines 17–26, 36 and 259–272]

## Open Questions

- Which evidence establishes the time a particular payout became available on the intended shard and subaccount?
- How much settlement detail can an archived position recover when the live settlement record has left the endpoint?
- Which applicable policy and records resolve the scalar fee discrepancy for a given membership class?

## Related Pages

- [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md)
- [Arbitrage and Execution Risk](../strategies/arbitrage-and-execution-risk.md)
- [Polymarket](../platforms/polymarket.md)
- [Kalshi](../platforms/kalshi.md)

## Sources and Claims

- `SRC-0008`, `SRC-0010`, `SRC-0011`: [CLM-0048], [CLM-0049], [CLM-0050], [CLM-0054], [CLM-0058], [CLM-0059], [CLM-0060]
- Polymarket fees [SRC-0017, CLM-0076, CLM-0077]
- Kalshi market and event timing [SRC-0128, CLM-0110, CLM-0271] [SRC-0109, lines 184–190] [SRC-0119, lines 17–36 and 259–272]
- Kalshi payout policy and bounds [SRC-0129, lines 17–35] [SRC-0102, CLM-0316] [SRC-0118, CLM-0298] [SRC-0133, lines 17–21]
- Kalshi balances and netting [SRC-0097, CLM-0303] [SRC-0098, CLM-0305, CLM-0306] [SRC-0106, lines 17–34 and 53–55] [SRC-0117, CLM-0083]
- Kalshi settlement and historical records [SRC-0124, lines 15–17 and 245–282] [SRC-0077, CLM-0115, CLM-0116, CLM-0270]
