---
page_id: SOURCE-SUMMARY-0068
title: Kalshi Orderbook Updates, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-16'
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

The channel description and AsyncAPI schema specify how book snapshots and deltas represent changes, including where the feed loses detail.

## Main Findings and Important Claims

- [CLM-0101] [CLM-0102] Messages begin with a snapshot and continue with deltas. Both require `sid` and `seq`. The snapshot omits `yes_dollars_fp` or `no_dollars_fp` when the corresponding side is empty. [SRC-0069, lines 15, 210–278, 472–532]
- [CLM-0254] The Kalshi orderbook_delta channel selects markets by ticker and sends an opening snapshot followed by incremental deltas. A client applies each get_snapshot response as a local replacement without changing subscription membership. [SRC-0069, Requirements, lines 9–20 and payload lines 227–239, 249–285, 489–532]
- [CLM-0255] In real-time mode, seq counts messages on one subscription and the same market's exchange clock can match changes on redundant connections. [SRC-0069, Matching real-time updates, lines 23–30 and payload lines 545–571]
- [CLM-0256] For a conflated sequence gap, Kalshi specifies get_snapshot for every subscribed market or unsubscribing, awaiting acknowledgment and subscribing again. [SRC-0069, Conflated updates, lines 32–43]

## Limitations

- An unchanged market can have an empty snapshot `market_id` and a zero `clock`. A UUID-only initial subscription can be acknowledged without selecting any books. A repeated subscribe leaves existing books intact. Determination clears a book with an empty snapshot before removing it from the subscription. [SRC-0069, lines 11–20, 234–248]
- Real-time clocks skip values, can be shared by multiple deltas and can decrease during maintenance. Clocks across markets are incomparable. Both delta timestamps are optional. `ts_ms` records change time and `sending_ts_ms` records network queue time. [SRC-0069, lines 24–30, 550–570]
- Conflation combines changes by price level. The feed can omit offsetting changes and a flush can span multiple messages. A replacement snapshot recovers the current book while leaving the intervening price path unknown. [SRC-0069, lines 32–42]

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0027](SRC-0027-orderbook-updates.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
