---
page_id: SOURCE-SUMMARY-0128
title: Kalshi Market Settlement, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0129
sources:
- SRC-0129
- SRC-0102
- SRC-0133
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-settlement
---

# Kalshi Market Settlement, 2026-12-16 capture

## Citation

SRC-0129 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/market_settlement.md) · [Immutable capture](../../raw/sources/SRC-0129-kalshi-market-settlement-2026-12-16.md). Previous version [SRC-0032](SRC-0032-market-settlement.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do settlement payouts and rounding affect the balance credited to a subaccount?

## Findings and Important Claims

- [CLM-0374] Kalshi resolves net positions and transfers funds automatically after determination. Timing varies with data availability, market type and review. [SRC-0129, lines 17–29]
- [CLM-0375] Winning binary contracts pay $1. For scalar outcomes YES pays the settlement value and NO pays $1 less that value. [SRC-0129, lines 19–24]
- [CLM-0376] The settlement guide states zero fees for simple YES or NO determinations. Scalar payouts can leave a remainder charged as a fee when the balance is rounded down to $0.0001 for direct or $0.01 for non-direct members. [SRC-0129, lines 31–33]
- [CLM-0377] For a MECNET or DIRECNET event’s markets settling together, Kalshi groups rounding by subaccount for direct members and netting-enabled subaccounts of non-direct members. [SRC-0129, line 33]
- [CLM-0378] The reported payout is net of the reported fee. Earlier collateral credits can leave a settlement-time balance increase smaller than the sum of payouts. [SRC-0129, lines 33–35]

## Limitations

When eligible markets settle together, their rounding fees can appear on a single market. Previously credited collateral can reduce the balance change seen at settlement [SRC-0129, lines 33–35].

## Related Evidence and Conflicts

The July fee schedule says there is no settlement fee. This guide allows a scalar rounding fee, with account-specific precision and conditional grouping. The applicable charge for any individual settlement remains unresolved. The bounds guide separately describes floors as prelaunch. [SRC-0102, PDF p. 3] [SRC-0129, lines 23–25, 31–35] [SRC-0133, lines 17–21]

## Relevance to Invariant and Open Questions

Invariant can examine discrepancies between market payouts and a balance change. Attribution requires the relevant settlement group and any earlier collateral credits.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
