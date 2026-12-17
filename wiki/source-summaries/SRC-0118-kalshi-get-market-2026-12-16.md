---
page_id: SOURCE-SUMMARY-0117
title: Kalshi Get Market, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0118
sources:
- SRC-0118
- SRC-0133
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-market
---

# Kalshi Get Market, 2026-12-16 capture

## Citation

SRC-0118 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/market/get-market.md) · [Immutable capture](../../raw/sources/SRC-0118-kalshi-get-market-2026-12-16.md). Previous version [SRC-0092](SRC-0092-kalshi-get-market-2026-12-03.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which market details describe contract rules, prices and settlement outcomes?

## Findings and Important Claims

- [CLM-0085] The page describes a market as a tradable outcome within an event with YES/NO positions, while the Market schema permits `market_type` values of both `binary` and `scalar`. [SRC-0118, lines 15, 148–159]
- [CLM-0086] The Market schema defines YES and NO bid and ask prices, YES bid and ask sizes, last price, volume, open interest, settlement timer, status and price ranges. [SRC-0118, lines 110–146, 203–269, 402–411]
- [CLM-0087] The market status enum includes `initialized`, `inactive`, `active`, `closed`, `determined`, `disputed`, `amended`, and `finalized`. [SRC-0118, lines 206–221]
- [CLM-0297] Kalshi Get Market shows ticker, `event_ticker`, status, `yes_sub_title`, `rules_primary` and `rules_secondary`. `updated_time` reflects non-trading metadata. [SRC-0118, lines 15, 148–189, 370–375]
- [CLM-0298] Kalshi Get Market distinguishes settlement floors and MVE-specific composition, including `allowed_leg_misses` when present. [SRC-0118, lines 300–314, 376–397]
- [CLM-0351] The single-market read is cached. Its prices, sizes and status can trail exchange state by several seconds. [SRC-0118, lines 15, 203–246]
- [CLM-0352] A combo can still resolve YES with up to `allowed_leg_misses` losing legs. Zero requires all legs to win. If its collection no longer exists the rule is unknown and omitted. [SRC-0118, lines 376–397]

## Limitations

The introduction describes binary outcomes while the schema permits scalar markets. Missing `allowed_leg_misses` can leave a combo rule unknown [SRC-0118, line 15 and lines 152–158, 387–397].

## Related Evidence and Conflicts

Settlement floor fields describe a planned capability. The bounds guide gives no launch date. [SRC-0118, lines 300–314] [SRC-0133, lines 17–21]

## Relevance to Invariant and Open Questions

Invariant can identify the fields needed to interpret a market. Missing combo terms leave the winning condition unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
