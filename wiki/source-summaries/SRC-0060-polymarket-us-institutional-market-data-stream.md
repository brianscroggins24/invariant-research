---
page_id: SOURCE-SUMMARY-0059
title: Polymarket US Institutional Market Data Stream
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0060
sources:
- SRC-0060
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Institutional Market Data Stream

## Citation

SRC-0060 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) · [Immutable capture](../../raw/sources/SRC-0060-polymarket-us-institutional-market-data-stream.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0235] The institutional CreateMarketDataSubscription accepts symbols=[] or ["*"] to follow new single-leg listings with combos excluded. [SRC-0060, Request Parameters and Subscription behavior, lines 42–87]
- [CLM-0236] Institutional opening books are per symbol and can interleave with live updates for other symbols. The unidirectional RPC sends a heartbeat every 30 seconds. [SRC-0060, Subscription behavior and Heartbeat Messages, lines 82–104]
- [CLM-0237] Institutional book updates expose buy bids, sell offers, a server update timestamp, optional state, and per-instrument raw integer price and quantity scaling. [SRC-0060, Update and BookEntry structure, lines 609–650]
- [CLM-0238] Institutional MarketDataUpdate statistics include optional last trade price and quantity, which report the most recent trade. [SRC-0060, InstrumentStats Structure, lines 651–679]

## Limitations

- Combos need named subscriptions. Not evidence of entitlement or that every listing is trading when first seen.
- No synchronized opening barrier. Slow readers can skip intermediate books and a five-minute blocked send closes only the documented unidirectional method.
- A zero quantity scale means one. Use instrument reference if scales are absent. A hidden book, missing state or timestamp is not proof of tradability or synchronized depth.
- These statistics are not individual trade delivery. The published update does not include a book sequence or replay marker.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
