---
page_id: SOURCE-SUMMARY-0068
title: Kalshi Orderbook Updates, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0069
sources:
- SRC-0069
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Orderbook Updates, December 2026 capture

## Citation

SRC-0069 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/websockets/orderbook-updates.md) · [Immutable capture](../../raw/sources/SRC-0069-kalshi-orderbook-updates-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0254] The Kalshi orderbook_delta channel selects markets by ticker and sends an opening snapshot followed by incremental deltas. A client applies each get_snapshot response as a local replacement without changing subscription membership. [SRC-0069, Requirements, lines 9–20 and payload lines 227–239, 249–285, 489–532]
- [CLM-0255] In real-time mode, seq counts messages on one subscription and the same market's exchange clock can match changes on redundant connections. [SRC-0069, Matching real-time updates, lines 23–30 and payload lines 545–571]
- [CLM-0256] For a conflated sequence gap, Kalshi specifies get_snapshot for every subscribed market or unsubscribing, awaiting acknowledgment and subscribing again. [SRC-0069, Conflated updates, lines 32–43]

## Limitations

- market_id is a distinct message UUID, not a selection key. Repeating subscribe does not refresh existing books. Determination clears and removes a market.
- Clock skips values, can be shared by multiple deltas and can reset in maintenance. It cannot compare markets. ts_ms records change time and sending_ts_ms records network queue time.
- Explicitly scoped to conflation. Net changes can hide transients and flushes are not atomic. A snapshot does not reconstruct the interval.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0027](SRC-0027-orderbook-updates.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
