---
page_id: STRATEGY-0001
title: Arbitrage and Execution Risk
page_type: strategy
status: reviewed
created_at: 2026-06-28
updated_at: 2026-12-16
sources:
  - SRC-0003
  - SRC-0004
  - SRC-0005
  - SRC-0009
  - SRC-0010
  - SRC-0014
  - SRC-0016
  - SRC-0053
  - SRC-0054
  - SRC-0076
  - SRC-0097
  - SRC-0098
  - SRC-0099
  - SRC-0100
  - SRC-0101
  - SRC-0102
  - SRC-0103
  - SRC-0106
  - SRC-0107
  - SRC-0108
  - SRC-0109
  - SRC-0110
  - SRC-0112
  - SRC-0113
  - SRC-0116
  - SRC-0117
  - SRC-0118
  - SRC-0120
  - SRC-0121
  - SRC-0122
  - SRC-0126
  - SRC-0128
  - SRC-0129
  - SRC-0130
  - SRC-0131
related_pages:
  - CONCEPT-0001
  - CONCEPT-0002
  - CONCEPT-0003
  - THEORY-0001
  - PLATFORM-0001
  - PLATFORM-0002
  - PLATFORM-0003
tags:
  - arbitrage
  - execution-risk
  - slippage
  - multi-leg
---

# Arbitrage and Execution Risk

## Purpose

Connect logical and mathematical arbitrage conditions to the execution requirements for fee-adjusted profit. Unless explicitly labeled US, Polymarket references concern the international platform. US token, settlement and API behavior require separate evidence.

## Theoretical Arbitrage

- `SRC-0003` defines Market Rebalancing Arbitrage and Combinatorial Arbitrage as logical-price inconsistencies. [CLM-0005] [CLM-0006]
- `SRC-0005` provides the coherent-price and projection framework that explains why those inconsistencies matter. [CLM-0024] [CLM-0026] [CLM-0027]

## Logical Arbitrage

- Logical arbitrage is a statement about the payoff structure, not about whether a real order can fill.
- `SRC-0003` shows that logical structure alone still leaves room for non-atomic execution risk. [CLM-0013]

## Market-Rebalancing Arbitrage

- Within a single market or condition, `SRC-0003` identifies long opportunities when summed YES prices are below one and short opportunities when they are above one. [CLM-0005]
- Applying the long case to a Kalshi event requires proof that a winning outcome is guaranteed. `mutually_exclusive=true` gives only an upper bound of one YES. A false flag covers both directional netting and no netting. Neither value alone proves the required payoff coverage. [SRC-0117, lines 179–200, CLM-0083]

## Combinatorial Arbitrage

- Across dependent markets, `SRC-0003` defines combinatorial arbitrage as a portfolio that guarantees at least one winning payoff and satisfies the market-value inequality. [CLM-0006]
- `SRC-0005` gives the coherent-price geometry behind that notion. [CLM-0024] [CLM-0026]
- A Kalshi combo may allow selected legs to lose. Only an explicit `allowed_leg_misses` of zero establishes that all selected legs must win. An omitted rule on a combo leaves the winning states unresolved. [SRC-0118, lines 381–397, CLM-0298] [SRC-0109, lines 209–220]

## Guaranteed Payoff Versus Executable Opportunity

- A guaranteed payoff in the abstract can still be unexecutable at a profitable size once depth, fees, and slippage are applied.
- `SRC-0004` treats this as the central operational issue, but that article’s sizing advice is practitioner interpretation rather than primary theory. [CLM-0015] [CLM-0019] [CLM-0023]

## Position Sizing

- `SRC-0004` argues that Bregman projection identifies trading direction and sizing information. That is a roadmap claim, not a theorem stated by `SRC-0005`. [CLM-0015] [CLM-0026]
- Execution-aware sizing must remain separate from mathematical feasibility.

## Order-Book Depth

The hypothetical [55¢/42¢ example](../platforms/kalshi.md#book-coverage-and-cross-market-overlap) separates evidence of displayed quote overlap from proof of simultaneous fills. See also [Polymarket US fee evidence](../platforms/polymarket-us.md#fee-evidence-and-effective-periods).

- Depth limits how much of an apparent edge can actually be traded. The international Polymarket market channel distinguishes full snapshots from incremental price-level changes. [SRC-0016, CLM-0073]
- Polymarket and Kalshi expose price levels and quantities. Kalshi’s binary REST book represents both sides as bids. On its WebSocket book, `use_yes_price=true` already expresses NO levels on the YES scale. A second conversion can manufacture an apparent price discrepancy. [SRC-0009, CLM-0053] [SRC-0014, CLM-0067, CLM-0068] [SRC-0076, line 7, CLM-0088, CLM-0089] [SRC-0130, lines 71–106]
- Kalshi’s queue position measures contracts ahead at the same price on the same side. Better-priced orders are excluded. A canceled order can still return a queue reading. Estimating the likelihood of filling all legs requires more evidence than displayed depth and queue position. [SRC-0120, line 15]

## Slippage

- Slippage turns a quoted edge into a smaller realized edge.
- `SRC-0004` uses VWAP language to approximate that effect, but the reviewed sources do not establish a universal formula. [CLM-0023]

## Fees

- Fee treatment matters even when the logical edge is real.
- `SRC-0003` reports extracted profit under a no-per-executed-trade-fee assumption in the analyzed setting. [CLM-0010]
- Kalshi’s July 7, 2026 schedule distinguishes immediately matched and executed resting orders and lists series exceptions. Effective fees also depend on series changes and event overrides. The event change list covers upcoming changes only. [SRC-0102, PDF pp. 2 and 6–11, CLM-0313, CLM-0314, CLM-0315] [SRC-0122, line 15, CLM-0104] [SRC-0116, lines 15–17, CLM-0106]
- Rounding overpayments carry across maker and taker fills of the same order. Member precision and a per-fill rebate cap matter. A scalar settlement raises a separate conflict between the schedule’s zero settlement fee and the settlement guide’s possible rounding charge. An estimate must disclose which terms it assumes. [SRC-0112, lines 19–60, CLM-0231, CLM-0232] [SRC-0102, PDF p. 3, CLM-0316] [SRC-0129, lines 33–35]

## Partial Fills

- Partial fills can leave a strategy exposed even when part of it executed successfully.
- International Polymarket permits cancellation of the unfilled portion. Kalshi V2 `fill_count` covers immediate executions, and `remaining_count` reflects post-placement state. Immediate-or-cancel can return `201` with no fills and no remainder. Fill-or-kill with insufficient resting volume returns `409` without trading. Each condition applies to the individual order. [SRC-0010, CLM-0057] [SRC-0110, lines 266–283, CLM-0228] [SRC-0131, lines 51–64 and 105–106]
- A Kalshi amend specifies total maximum fills including prior executions. A cancellation reports the remainder actually canceled. The order record separates initial, filled and remaining quantities. On a market supporting fractional contracts, even a whole order can receive a fractional fill. [SRC-0103, lines 15–19 and 174–179] [SRC-0108, lines 159–185, CLM-0234] [SRC-0099, lines 316–340, CLM-0308] [SRC-0113, line 102, CLM-0093]
- Direct members’ REST fills identify the trade, order, quantity, role and fee. Older fills move to the historical endpoint. The private fill stream includes trade and order IDs but has no documented sequence field. An order read can briefly lag a write. A single response or stream gap cannot establish the complete exposure. [SRC-0100, lines 15–18 and 213–330, CLM-0309, CLM-0310] [SRC-0101, lines 209–361, CLM-0312] [SRC-0121, line 15]

## Conditional Outcomes Are Not Fill Predictions

A scenario can separate all-filled, partially filled, rejected and unknown outcomes without assigning probabilities. Explicit assumptions are essential. A static book cannot establish event order, and zero immediate fills leave open the possibility of later execution or operational costs.

The October 2026 Polymarket US captures distinguish cumulative fills, remaining quantity and pending cancellation. Kalshi’s cancel response gives the canceled quantity and matching-engine processing time. These fields cannot establish cross-leg ordering, race probabilities, availability or guaranteed unwinding. [SRC-0053, CLM-0217, CLM-0218] [SRC-0054, CLM-0220] [SRC-0108, lines 159–185, CLM-0234]

A conditional exposure report requires a complete payoff relationship, applicable costs and trustworthy inputs. It supplies no forecast, realized portfolio return, risk approval or operational authorization.

## Multi-Leg Execution

- Multi-leg execution is the core operational difficulty in combinatorial and cross-market arbitrage.
- `SRC-0003` explicitly warns that different legs can succeed or fail independently. [CLM-0013]
- `SRC-0004` gives practitioner guidance on this risk. Its roadmap offers no operational proof. [CLM-0023]
- Kalshi V2 batch creation processes entries sequentially in request order. Preliminary checks can reject the entire batch. After those checks, `201` can contain both successes and entry errors. A timeout or unavailable error can leave placement uncertain. No batch-wide fill guarantee follows from acceptance. [SRC-0107, lines 15–19 and 80–90] [SRC-0131, lines 125–132 and 165–182]
- A `408`, `5xx` or dropped connection leaves the outcome unknown. Duplicate client order IDs are rejected within a subaccount and exchange shard while the order remains open. An amendment can replace the ID, and protection can lapse immediately after closure. A second submission can therefore create additional exposure. [SRC-0131, lines 125–143]

## Failed-Leg Risk

- If one leg fails, the trader may be left with directional exposure instead of a neutral arbitrage.
- This risk is visible in both the primary paper and the practitioner article. [CLM-0013] [CLM-0023]
- Cancellation can fail with the original exposure intact. A request sent to the wrong shard can return `404` without affecting the order. Trading pauses allow cancellation and decreases, exchange pauses block both, and market close has separate rejection and automatic cancellation rules. [SRC-0131, lines 151–163] [SRC-0126, lines 29–35] [SRC-0128, line 83]
- Aggregate balance can overstate the cash available to a leg. For accounts covered by Kalshi’s balance guide, each Predictions order spends only the balance on its subaccount and market shard. Position cost basis excludes fees and realized P&L is reported before fees. Netting also depends on the event and account. [SRC-0097, lines 15–17, CLM-0303] [SRC-0106, lines 17–22 and 32–34] [SRC-0098, lines 307–333, CLM-0306] [SRC-0117, lines 179–200, CLM-0083]

## Atomic Settlement Versus Atomic Strategy Execution

- Polymarket documents atomic settlement of an individual matched trade. [CLM-0054]
- That does not imply atomic execution across multiple independently submitted orders or arbitrage legs. [CLM-0054]
- Kalshi’s scheduled opening can pass without an activation message. The later settlement transition pays out net positions after determination. Neither lifecycle notice timing nor eventual payout establishes simultaneous execution across orders. [SRC-0128, lines 48–60 and 73–79, CLM-0271] [SRC-0129, lines 17–29] [SRC-0107, line 15]

## Empirical Findings

- `SRC-0003` reports total extracted profit of $39,587,585.02 and a top-account total of $2,009,631.76. [CLM-0010]
- `SRC-0004` reports total extracted profit of $39,688,585 and a rounded top-single-extractor profit of $2,009,632. [CLM-0020]
- The sources disagree on total profit. Preserve both estimates and their provenance.

## Practitioner Recommendations

- `SRC-0004` recommends a modified Kelly-style sizing rule, a cap at 50% of order-book depth, and monitoring alerts for drawdown, solver timeouts, and fill failures. [CLM-0019]
- These are recommendations, not validated production architecture.

## Unsupported Practitioner Assertions

- Same-block execution.
- Direct-RPC or mempool-latency advantages.
- Specific execution-success rates.
- Specific capital requirements.
- Specific latency windows.
- Exact number of Frank-Wolfe iterations as a guaranteed operational property.
- These claims remain unsupported unless corroborated by other reviewed evidence. [CLM-0021] [CLM-0022] [CLM-0033] [CLM-0034]

## Risk Controls Suggested by the Evidence

- Respect executable depth rather than quoted spread alone.
- Apply fees before deciding a trade is profitable.
- Separate signal generation from execution authorization.
- Monitor partial fills and failed legs explicitly.
- Treat the logical-arbitrage signal as a candidate, not as a completed trade.

## Open Questions

- What fill-probability model is appropriate for venue-local depth?
- How should fee-adjusted profit be computed for partially filled multi-leg trades?
- What deterministic rules can safely replace the heuristic parts of the dependency pipeline?

## Related Pages

- [Market Relationship Taxonomy](../concepts/market-relationship-taxonomy.md)
- [Prediction Market Mechanics](../concepts/prediction-market-mechanics.md)
- [Resolution and Settlement](../concepts/resolution-and-settlement.md)
- [Combinatorial Market Making](../theory/combinatorial-market-making.md)
- [Polymarket](../platforms/polymarket.md)
- [Kalshi](../platforms/kalshi.md)
- [Polymarket US](../platforms/polymarket-us.md)

## Sources and Claims

- `SRC-0003`: [CLM-0005], [CLM-0006], [CLM-0009], [CLM-0010], [CLM-0011], [CLM-0012], [CLM-0013]
- `SRC-0004` practitioner interpretation only: [CLM-0014], [CLM-0015], [CLM-0016], [CLM-0017], [CLM-0018], [CLM-0019], [CLM-0020], [CLM-0021], [CLM-0022], [CLM-0023]
- `SRC-0005`: [CLM-0024], [CLM-0026], [CLM-0027], [CLM-0031], [CLM-0033], [CLM-0034]
- Polymarket order execution [SRC-0009, CLM-0053] [SRC-0010, CLM-0054, CLM-0057] [SRC-0014, CLM-0067, CLM-0068] [SRC-0016, CLM-0073]
- Polymarket US order and cancellation state [SRC-0053, CLM-0217, CLM-0218] [SRC-0054, CLM-0220]
- Kalshi payoff and pricing [SRC-0117, CLM-0083] [SRC-0118, CLM-0298] [SRC-0109, lines 209–220] [SRC-0076, CLM-0088, CLM-0089] [SRC-0130, lines 71–106] [SRC-0120, line 15]
- Kalshi costs and balances [SRC-0102, CLM-0313, CLM-0314, CLM-0315, CLM-0316] [SRC-0122, CLM-0104] [SRC-0116, CLM-0106] [SRC-0112, CLM-0231, CLM-0232] [SRC-0097, CLM-0303] [SRC-0098, CLM-0306] [SRC-0106, lines 17–34]
- Kalshi order and fill quantities [SRC-0110, CLM-0228] [SRC-0103, lines 15–19 and 174–179] [SRC-0108, CLM-0234] [SRC-0113, CLM-0093] [SRC-0099, CLM-0308] [SRC-0100, CLM-0309, CLM-0310] [SRC-0101, CLM-0312] [SRC-0121, line 15]
- Kalshi order failures and settlement [SRC-0107, lines 15–19 and 80–90] [SRC-0131, lines 51–64 and 125–182] [SRC-0126, lines 29–35] [SRC-0128, lines 48–83, CLM-0271] [SRC-0129, lines 17–35]
