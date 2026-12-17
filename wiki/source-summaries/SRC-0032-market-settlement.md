---
page_id: SOURCE-SUMMARY-0031
title: Market Settlement
page_type: source-summary
status: superseded
created_at: 2026-06-27
updated_at: '2026-12-16'
source_id: SRC-0032
sources:
  - SRC-0032
related_pages: []
tags:
  - kalshi
  - official-documentation
  - settlement

---

# Source Summary

> Historical capture. See [SRC-0129](SRC-0129-kalshi-market-settlement-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi documentation. "Market Settlement". Source ID: `SRC-0032`. Canonical URL: `https://docs.kalshi.com/getting_started/market_settlement.md`.

## Source Type

Official documentation / primary platform. This page documents a Kalshi API or websocket surface and should be treated as platform reference material.

## Purpose or Scope

Explains how market outcomes are determined and how positions are resolved into payouts.

## Key Facts

- The June guide associates settlement with determination and describes automatic resolution and funds transfer. It allows timing to vary with the market, data and review process. [SRC-0032, lines 9–19]
- After netting, each winning YES or NO contract pays $1 for its corresponding outcome. [SRC-0032, lines 13–15]
- The June guide describes a possible fee on sub-cent scalar settlements and whole-cent rounding of `CollateralAmountChange`. [SRC-0032, line 23]

## Important Claims

- [CLM-0113] The June guide describes automatic position resolution and transfer of funds when the outcome is determined. The timing section allows delays. [SRC-0032, lines 9–19]
- [CLM-0114] The June guide describes net settlement at $1 per winning binary contract and zero fees for simple YES/NO outcomes. It allows a fee on sub-cent scalar settlement. [SRC-0032, lines 13–15, 23]

## Limitations

- The page is short and does not define every exceptional resolution path.
- The wording in this capture alone cannot establish the instant of finality or the availability of cash. Later account-specific precision rules require separate evidence.

## Relevance to Invariant

- Important for cash-settlement and payout modeling.
- Useful for distinguishing determination from settlement timing, finalization, and eventual cash movement.

## Comparison to Polymarket / `SRC-0004`

- This page supports Kalshi-specific settlement semantics and does not corroborate Polymarket execution or arbitrage claims.
- It also does not imply any same-block or multi-leg atomicity guarantee.

## Open Questions

- Should scalar-settlement fees be modeled separately from ordinary yes/no settlement?
- How should downstream code represent netting before payout?

## Review Notes

Kalshi published this Markdown documentation. The June 27, 2026 capture states no page-level update date. The `official-documentation` playbook applies.
