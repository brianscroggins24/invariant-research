---
page_id: SOURCE-SUMMARY-0108
title: Kalshi API Changelog, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0109
sources:
- SRC-0109
- SRC-0103
related_pages:
- PLATFORM-0002
tags:
- kalshi
- changelog
---

# Kalshi API Changelog, 2026-12-16 capture

## Citation

SRC-0109 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/changelog.md) · [Immutable capture](../../raw/sources/SRC-0109-kalshi-changelog-2026-12-16.md). Previous version [SRC-0083](SRC-0083-kalshi-api-changelog.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the dated release entries and advance notices. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

Which changes to amendment requirements and historical data access had Kalshi announced by capture time?

## Findings and Important Claims

- [CLM-0283] Kalshi's April 17 changelog says active Predictions markets support fractions, and the July 9 entry removes the legacy REST `fractional_trading_enabled` field. [SRC-0109, lines 2332–2341, 3290–3298]
- [CLM-0284] Kalshi identifies `price_ranges` as per-market price bands and documents bands on the `price_level_structure_updated` lifecycle event. [SRC-0109, lines 2354–2374, 2409–2421]
- [CLM-0330] The December 10 REST amendment entry permits omission of price to retain the resting price. The December 24 notice announces a requirement to send both price and count. [SRC-0109, lines 27–35, 228–238]
- [CLM-0331] The December 17 notice schedules a gradual change from 60 to 35 days for settled markets, candles, trades, fills and settled positions, leaving the order window unchanged. [SRC-0109, lines 37–41]
- [CLM-0332] The December 17 notice announces revised OpenAPI error declarations, including several possible 400 response bodies, without announcing a runtime response change. [SRC-0109, lines 81–108]
- [CLM-0333] The December 17 notice describes per-market, per-subaccount multipliers on future fills counted toward Predictions order-group limits. [SRC-0109, lines 124–135]
- [CLM-0334] December entries document `allowed_leg_misses` for combos and their collections. A missing rule for a combo must not be read as zero allowed losses. [SRC-0109, lines 209–220, 332–356]
- [CLM-0335] On-demand KXRFQ markets are excluded from unscoped live and historical market lists. Explicit series, event or market filters can select them, but `mve_filter=exclude` still skips them. [SRC-0109, lines 850–871]

## Limitations

The December 17 history rollout and December 24 amendment requirements were future announcements on the December 16 capture date [SRC-0109, lines 27–41, 228–238].

## Related Evidence and Conflicts

The amendment reference requires price and count even though the December 10 changelog allows omission of price and the December 24 notice announces a later requirement. The effective rule at capture remains uncertain. [SRC-0103, lines 15–20, 141–147] [SRC-0109, lines 27–35, 228–238]

## Relevance to Invariant and Open Questions

Invariant can date assumptions about required fields and retention. Later evidence is needed to establish whether each rollout occurred as announced.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
