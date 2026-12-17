---
page_id: SOURCE-SUMMARY-0112
title: Kalshi Fixed-Point Representation, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0113
sources:
- SRC-0113
- SRC-0109
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- fixed-point-migration
---

# Kalshi Fixed-Point Representation, 2026-12-16 capture

## Citation

SRC-0113 · Kalshi · Retrieved 2026-12-16. Kalshi marks this page last updated 2026-11-25. [Publisher](https://docs.kalshi.com/getting_started/fixed_point_migration.md) · [Immutable capture](../../raw/sources/SRC-0113-kalshi-fixed-point-migration-2026-12-16.md). Previous version [SRC-0024](SRC-0024-fixed-point-migration.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do field precision, valid price increments and fractional fills differ across markets?

## Findings and Important Claims

- [CLM-0092] Price fields ending in `_dollars` use up to four decimal places. The `price_ranges` bands specify the valid price grid and `price_level_structure` names it. [SRC-0113, lines 19–27, 41–50, 83]
- [CLM-0093] Contract-count `_fp` fields are strings with 0-2 decimal places on input, always emit 2 decimals in responses, have 0.01 minimum granularity, and must match legacy integer fields when both are provided. [SRC-0113, lines 87–102]
- [CLM-0342] Grid changes on regular markets carry `price_ranges`. Combo and cover lifecycle channels omit `price_level_structure_updated`, so Kalshi directs readers to the market’s own `price_ranges`. [SRC-0113, lines 45–50, 83]
- [CLM-0343] On markets that support fractional quantities, an order for whole contracts may fill in fractional amounts. [SRC-0113, lines 87–102]

## Limitations

The price grid notification guidance excludes combo and cover markets [SRC-0113, line 83].

## Related Evidence and Conflicts

The April changelog describes fractional support for active Predictions markets. The order error guide still illustrates a whole-contract restriction. The example alone cannot identify the eligible markets on a particular date. [SRC-0109, lines 3290–3298] [SRC-0131, line 77]

## Relevance to Invariant and Open Questions

Invariant can distinguish a field's decimal precision from permissible prices. For excluded markets, a quiet stream leaves the current grid unconfirmed.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
