---
page_id: SOURCE-SUMMARY-0101
title: Kalshi Fee Schedule (July 7, 2026)
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-12'
source_id: SRC-0102
sources:
- SRC-0102
related_pages:
- PLATFORM-0002
tags:
- kalshi
- fees
- fee-schedule
- event-contracts
---

# Kalshi Fee Schedule (July 7, 2026)

## Citation

SRC-0102 · Kalshi · Last updated and effective 2026-07-07 (footer on PDF pp. 2–12) · Retrieved 2026-12-12 (user-supplied official PDF downloaded from `https://kalshi.com/fee-schedule`). [Canonical URL](https://kalshi.com/fee-schedule) · [Immutable capture](../../raw/sources/SRC-0102-kalshi-fee-schedule-2026-07-07.pdf).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document Kalshi's published event-contract (Predictions) taker and maker fee formulas, series-level Non-Standard fee multipliers, ancillary account/settlement fees, and the July 7, 2026 Perpetual Futures fee tier schedule. Evidence is the complete 12-page publisher PDF, not runtime fee verification.

## Conceptual Model, Formulas, and Mutable Schedules

- **Event-Contract Taker Fees**: Applies to all event contract markets unless overridden in the Non-Standard Fees table (PDF pp. 6–11). Charged only on orders immediately matched against resting orders (`fees = round up(M × 0.07 × C × P × (1 - P))`), where `P` is contract price in dollars (`$0.50` = `0.5`), `C` is contract count, `M` defaults to `1`, and `round up` is described as rounding up so `fee + positionCost` aligns to a centicent (`$0.0001`). [SRC-0102, PDF p. 2]
- **Event-Contract Maker Fees**: Charged only when resting orders execute (`fees = round up(M × 0.0175 × C × P × (1 - P))`), with default `M = 0` (no maker fee on unlisted standard series) and no fee for canceling a resting order. [SRC-0102, PDF p. 2]
- **General Trading Fees Table (Illustrative)**: Lists 1-contract and 100-contract taker fee examples from `$0.01` to `$0.99`, peaking at `$0.02` for 1 contract and `$1.75` for 100 contracts at `$0.50`, and tapering to `$0.01` / `$0.07` at `$0.01` and `$0.99`. [SRC-0102, PDF pp. 4–5]
- **Non-Standard Fees (Series Multipliers)**: Lists per-series `(Maker Multiplier, Taker Multiplier)` overrides, including:
  - `KXMVE` (Combos excluding uncorrelated NFL combos): Maker `2`, Taker `1` (PDF p. 8).
  - Explicitly enumerated macro, equity-index, awards, and major sports series tickers (not prefix wildcards; e.g., `KXCPI`, `KXCPIYOY`, `KXFED`, `KXFEDDECISION`, `KXGDP`, `KXPAYROLLS`, `KXRATECUTCOUNT`, `KXU3`, `KXINXY`, `KXNASDAQ100Y`, `KXNFLGAME`, `KXNBA`, `KXMLBGAME`, `KXNHL`, `KXNCAAF`, `KXMARMAD`, `KXUCL`, `KXATPMATCH`, `KXWTAMATCH`, `KXPGATOUR`, `KXWNBA`, among 76 listed rows): Maker `1`, Taker `1` (PDF pp. 6–11).
  - Zero-fee series (`Maker = 0`, `Taker = 0`): `KXBTCY`, `KXCITRINI`, `KXDOED`, `KXELECTIRAN`, `KXETHY`, `KXGAMBLINGREPEAL`, `KXGREENLAND`, `KXIRANDEMOCRACY`, `KXLAYOFFSYINFO`, `KXPAHLAVIHEAD` (PDF pp. 6–10).
- **Ancillary & Account Fees**: No settlement fee, no membership fee, and no ACH deposit or withdrawal fee. Kalshi charges no additional wire deposit fee (wire withdrawals are not supported under `$500,000`), charges up to 2% on debit-card deposits, and under the `Alternate Payment Method Deposit and Withdrawal Fees` section reserves the right to charge between 0% and 2% fees on all rails at its discretion; crypto transfers may incur third-party processor fees, and FCM customers may face separate FCM fees. [SRC-0102, PDF p. 3]
- **Perpetual Futures Fees (July 7, 2026 Snapshot)**: Includes 11 volume tiers (`0` through `10` based on 30D trailing Perps + Prediction volume, plus optional Perps maker-volume share for maker Tiers 6–10), from `12.0 bps` taker / `5.0 bps` maker at Tier 0 down to `2.6 bps` taker / `0.6 bps` maker at Tier 10. [SRC-0102, PDF p. 12]

## Main Findings and Important Claims

- [CLM-0313] Kalshi's July 7, 2026 Fee Schedule defines general event-contract taker fees for immediately matched orders as `round up(M × 0.07 × C × P × (1 - P))`, where `P` is price in dollars, `C` is contract count, default `M` is `1`, and `round up` aligns `fee + positionCost` to a centicent; the pp. 4–5 illustrative table lists whole-cent fees peaking at `$0.02` for 1 contract and `$1.75` for 100 contracts at `$0.50`. [SRC-0102, PDF pp. 2, 4–5]
- [CLM-0314] Kalshi's July 7, 2026 Fee Schedule defines event-contract maker fees on executed resting orders as `round up(M × 0.0175 × C × P × (1 - P))`, where `round up` aligns `fee + positionCost` to a centicent, with default `M = 0` and zero fees for canceling a resting order. [SRC-0102, PDF p. 2]
- [CLM-0315] Kalshi's July 7, 2026 Non-Standard Fees schedule lists series-specific Maker and Taker multipliers, including `KXMVE` (Combos excluding uncorrelated NFL combos) at Maker `2` and Taker `1`, listed macro and sports series (such as `KXCPI`, `KXFED`, `KXPAYROLLS`, `KXNFLGAME`, `KXMLBGAME`, `KXNBA`) at Maker `1` and Taker `1`, and specified zero-fee series (such as `KXBTCY`, `KXETHY`, `KXDOED`, `KXGREENLAND`) at Maker `0` and Taker `0`. [SRC-0102, PDF pp. 6–11]
- [CLM-0316] Kalshi's July 7, 2026 Fee Schedule states zero settlement fees, zero membership fees, and zero ACH deposit/withdrawal fees, notes up to 2% fees on debit-card deposits and under `Alternate Payment Method Deposit and Withdrawal Fees` reserves the right to charge 0%–2% on all rails at its discretion, notes FCM customers may face separate FCM fees, and includes a 30-day trailing-volume Perpetual Futures fee table starting at `12.0 bps` taker and `5.0 bps` maker in Tier 0. [SRC-0102, PDF pp. 3, 12]

## Limitations and Documented Ambiguities

- **Fee mutability**: The PDF itself directs users to `https://kalshi.com/fee-schedule` for scheduled upcoming fee changes (PDF p. 2). Series and event overrides are mutable and separately queryable via `GET /series/fee_changes` (`SRC-0028`) and `GET /events/fee_changes` (`SRC-0029`).
- **Rounding nuance vs. `SRC-0058`**: PDF p. 2 defines `round up` to a centicent (`$0.0001`), while the pp. 4–5 table displays 1-contract fees rounded to whole cents (`$0.01` / `$0.02`). Separately, the later October 14, 2026 `Fee Rounding` capture (`SRC-0058`, `CLM-0231`–`0232`) documents `$0.000001` model fee rounding, member balance grids (`$0.0001` direct / `$0.01` non-direct), and per-order overpayment accumulation. Both records must be preserved; runtime fee precision for a specific account must be verified empirically against exchange fill reports.
- **Unlisted series & runtime verification**: The Non-Standard table is a point-in-time list as of July 7, 2026; it does not prove whether later-listed series or subsequent exchange notices changed any multiplier or Perps tier.

## Relevance to Invariant

Closes the blocking Phase 0 evidence gap for modeling Kalshi event-contract taker and maker fees in arbitrage sizing and fee-survival evaluation, while documenting `KXMVE` maker multipliers and zero-fee series exceptions.

## Conflicts With Existing Knowledge

Preserves the documented precision difference between the July 7, 2026 Fee Schedule prose (`centicent`), its pp. 4–5 whole-cent table examples, and the October 14, 2026 Fee Rounding guide (`SRC-0058`, `$0.000001` model rounding + member balance grid). Does not overwrite or supersede `SRC-0058`.

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass (preserving literal p. 3 "on all rails" reservation and enumerated series scope) and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
