---
page_id: SOURCE-SUMMARY-0091
title: Kalshi Get Market, December 2026 capture
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0092
sources:
- SRC-0092
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Get Market, December 2026 capture

> Historical capture. See [SRC-0118](SRC-0118-kalshi-get-market-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0092 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/api-reference/market/get-market.md) · [Immutable capture](../../raw/sources/SRC-0092-kalshi-get-market-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

The single-market response supplies identification, lifecycle state, quotes, settlement metadata and any applicable combo rules. The response can lag the exchange. [SRC-0092, lines 7, 114–125, 139–234, 288–302, 369–390]

## Main Findings and Important Claims

- [CLM-0086] The schema includes bid and ask prices for both outcomes. Its explicit best-level size fields are `yes_bid_size_fp` and `yes_ask_size_fp`. It defines no separate NO size fields. [SRC-0092, lines 114–124, 210–234]
- [CLM-0297] Kalshi Get Market shows ticker, event_ticker, status, yes_sub_title, rules_primary and rules_secondary. updated_time reflects non-trading metadata. [SRC-0092, Market fields lines 139–208 and 363–368, cache caveat line 7]
- [CLM-0298] Kalshi Get Market distinguishes settlement floors and MVE-specific composition, including allowed_leg_misses when present. [SRC-0092, Market fields lines 287–302 and 369–390]

## Limitations

- title, subtitle and no_sub_title are deprecated. No historical rules or mutation rate follows from updated_time.
- For a combo, `allowed_leg_misses` counts how many selected legs can lose while YES still wins. Zero requires all legs to win. A missing value can mean that the collection no longer exists and its rule is unknown. [SRC-0092, lines 369–390]
- A settlement floor describes the minimum YES payout. This schema alone does not establish rollout or availability. [SRC-0092, lines 288–302]

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0021](SRC-0021-get-market.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
