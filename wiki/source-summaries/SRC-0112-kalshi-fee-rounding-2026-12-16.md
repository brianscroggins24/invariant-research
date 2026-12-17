---
page_id: SOURCE-SUMMARY-0111
title: Kalshi Fee Rounding, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0112
sources:
- SRC-0112
- SRC-0102
related_pages:
- PLATFORM-0002
tags:
- kalshi
- fee-rounding
---

# Kalshi Fee Rounding, 2026-12-16 capture

## Citation

SRC-0112 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/fee_rounding.md) · [Immutable capture](../../raw/sources/SRC-0112-kalshi-fee-rounding-2026-12-16.md). Previous version [SRC-0058](SRC-0058-kalshi-fee-rounding-2026-10-14.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do balance precision, rounding charges and rebates interact across fills of one order?

## Findings and Important Claims

- [CLM-0231] The trade-fee guide specifies balance increments of $0.0001 for direct members and $0.01 for non-direct members. The model fee rounds up to $0.000001 before the signed balance change rounds down to the applicable increment. [SRC-0112, lines 19–52]
- [CLM-0232] Rounding overpayments accumulate per order across maker and taker fills. Rebates use increments of $0.0001 for direct members or $0.01 for non-direct members, capped to avoid negative net fees on a fill. [SRC-0112, lines 49–60]
- [CLM-0341] The rounding guide classifies individual trading accounts opened directly on Kalshi’s app or website as direct members, including when they use the API. [SRC-0112, lines 19–28]

## Limitations

The worked example assumes the final fill has enough fees to cover a rebate. Smaller fees can cap that rebate [SRC-0112, lines 76–86].

## Related Evidence and Conflicts

The July schedule discusses centicent alignment and shows whole-cent examples. Those examples do not establish the per-fill rounding sequence or an account’s balance increment. [SRC-0102, PDF pp. 2, 4–5] [SRC-0112, lines 19–60]

## Relevance to Invariant and Open Questions

Invariant can evaluate rounding across partial fills. What happens to any unrecovered rounding amount when an order closes remains unclear.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
