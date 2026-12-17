---
page_id: SOURCE-SUMMARY-0132
title: Kalshi Settlement Bounds
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0133
sources:
- SRC-0133
- SRC-0118
- SRC-0129
related_pages:
- PLATFORM-0002
tags:
- kalshi
- settlement-bounds
---

# Kalshi Settlement Bounds

## Citation

SRC-0133 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/settlement_bounds.md) · [Immutable capture](../../raw/sources/SRC-0133-kalshi-settlement-bounds.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How would early scalar settlement credits and later corrections affect subaccounts?

## Findings and Important Claims

- [CLM-0390] Settlement floors are described as prelaunch with no launch date. The proposed design excludes MECNET and DIRECNET events from floors. [SRC-0133, lines 17–21, 27–31]
- [CLM-0391] Under the proposed floor rules a rise would credit direct YES holders early. A downward correction could lead to cancellation of unaffordable orders in other markets of the subaccount. [SRC-0133, lines 35–53]

## Limitations

Kalshi explicitly describes settlement floors as unlaunched with timing undecided. The correction scenario includes cancellations in other markets [SRC-0133, lines 17–25, 45–53].

## Related Evidence and Conflicts

The market schema and settlement guide already mention floors. This guide explicitly labels the feature as unlaunched. [SRC-0118, lines 300–314] [SRC-0129, lines 23–25] [SRC-0133, lines 17–21]

## Relevance to Invariant and Open Questions

Invariant can study potential interactions between markets sharing funds. Applying these scenarios to observed balances requires evidence of launch and market eligibility.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
