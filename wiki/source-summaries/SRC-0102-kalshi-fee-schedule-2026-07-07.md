---
page_id: SOURCE-SUMMARY-0101
title: Kalshi Fee Schedule (July 7, 2026)
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-16'
source_id: SRC-0102
sources:
- SRC-0102
- SRC-0112
- SRC-0116
- SRC-0122
- SRC-0129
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
- The July Perpetual Futures schedule spans tiers 0–10. Taker and maker fees fall from 12.0 and 5.0 basis points at tier 0 to 2.6 and 0.6 at tier 10. Maker tiers 6–10 accept either the 30-day combined Perps and Predictions volume threshold or the minimum share of Perps maker volume for that tier. [SRC-0102, PDF p. 12, Tables 1–2]

## Main Findings and Important Claims

- [CLM-0313] Kalshi's July 7, 2026 Fee Schedule defines general event-contract taker fees for immediately matched orders as `round up(M × 0.07 × C × P × (1 - P))`, where `P` is price in dollars, `C` is contract count, default `M` is `1`, and `round up` aligns `fee + positionCost` to a centicent; the pp. 4–5 illustrative table lists whole-cent fees peaking at `$0.02` for 1 contract and `$1.75` for 100 contracts at `$0.50`. [SRC-0102, PDF pp. 2, 4–5]
- [CLM-0314] Kalshi's July 7, 2026 Fee Schedule defines event-contract maker fees on executed resting orders as `round up(M × 0.0175 × C × P × (1 - P))`, where `round up` aligns `fee + positionCost` to a centicent, with default `M = 0` and zero fees for canceling a resting order. [SRC-0102, PDF p. 2]
- [CLM-0315] Kalshi's July 7, 2026 Non-Standard Fees schedule lists series-specific Maker and Taker multipliers, including `KXMVE` (Combos excluding uncorrelated NFL combos) at Maker `2` and Taker `1`, listed macro and sports series (such as `KXCPI`, `KXFED`, `KXPAYROLLS`, `KXNFLGAME`, `KXMLBGAME`, `KXNBA`) at Maker `1` and Taker `1`, and specified zero-fee series (such as `KXBTCY`, `KXETHY`, `KXDOED`, `KXGREENLAND`) at Maker `0` and Taker `0`. [SRC-0102, PDF pp. 6–11]
- [CLM-0316] Kalshi's July 7, 2026 Fee Schedule states zero settlement fees, zero membership fees, and zero ACH deposit/withdrawal fees, notes up to 2% fees on debit-card deposits and under `Alternate Payment Method Deposit and Withdrawal Fees` reserves the right to charge 0%–2% on all rails at its discretion, notes FCM customers may face separate FCM fees, and includes a 30-day trailing-volume Perpetual Futures fee table starting at `12.0 bps` taker and `5.0 bps` maker in Tier 0. [SRC-0102, PDF pp. 3, 12]

## Limitations and Documented Ambiguities

- The July schedule directs readers to its publication page for upcoming fees. The December series endpoint includes prior changes only with `show_historical=true`. The event endpoint lists only pending overrides. Neither establishes a complete fee history for a particular trade. [SRC-0102, PDF p. 2. SRC-0122, line 15. SRC-0116, lines 15–17]
- A series listed in July may have different multipliers on another date. Verify the instrument, date and account type before attributing a particular fee.

## Relevance to Invariant

The schedule provides a dated basis for comparing immediate and resting executions. Account eligibility, overrides and actual charges remain separate questions.

## Conflicts With Existing Knowledge

- The fee schedule states that there is no settlement fee. The settlement guide allows a fee on scalar determinations when a payout would leave the balance between permitted increments. It describes conditional rounding across qualifying markets within a subaccount. The documents do not resolve which statement governs an individual scalar payout. [SRC-0102, PDF p. 3, CLM-0316. SRC-0129, lines 31–35]
- The schedule describes aligning fee plus position cost to a centicent, while its examples show whole cents. The December trade-fee guide rounds the model fee up to $0.000001 and separately aligns balances to $0.0001 for direct members or $0.01 for non-direct members. It accumulates rounding overpayments by order. The table alone cannot establish per-fill precision. [SRC-0102, PDF pp. 2, 4–5. SRC-0112, lines 19–56]

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass (preserving literal p. 3 "on all rails" reservation and enumerated series scope) and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
