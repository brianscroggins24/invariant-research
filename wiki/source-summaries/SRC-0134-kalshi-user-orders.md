---
page_id: SOURCE-SUMMARY-0133
title: Kalshi User Orders
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0134
sources:
- SRC-0134
- SRC-0121
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- user-orders
---

# Kalshi User Orders

## Citation

SRC-0134 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/websockets/user-orders.md) · [Immutable capture](../../raw/sources/SRC-0134-kalshi-user-orders.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the channel documentation and AsyncAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do authenticated order updates describe order state and market coverage?

## Findings and Important Claims

- [CLM-0392] Authenticated `user_orders` sends order changes. Repeated subscriptions and filter updates read only `market_tickers`. Removing the last filter restores all-market coverage. [SRC-0134, lines 15–22]
- [CLM-0393] User order updates carry order status, shard, direction, fixed-point counts and separate maker and taker costs and fees. The documented envelope has sid and no seq field. [SRC-0134, lines 115–195, 266–313]

## Limitations

A filter update using the singular ticker can succeed without changing coverage. The required message fields include no sequence number [SRC-0134, lines 17–22, 273–313].

## Related Evidence and Conflicts

The order reference warns that these updates are asynchronous. The stream alone cannot resolve every ambiguous response. [SRC-0121, line 15] [SRC-0131, lines 125–143]

## Relevance to Invariant and Open Questions

Invariant can interpret reported order changes in light of the active filter. The required fields alone cannot demonstrate an uninterrupted history.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
