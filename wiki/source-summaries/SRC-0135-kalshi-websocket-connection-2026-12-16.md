---
page_id: SOURCE-SUMMARY-0134
title: Kalshi WebSocket Connection, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0135
sources:
- SRC-0135
- SRC-0069
- SRC-0127
related_pages:
- PLATFORM-0002
tags:
- kalshi
- websocket-connection
---

# Kalshi WebSocket Connection, 2026-12-16 capture

## Citation

SRC-0135 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/websockets/websocket-connection.md) · [Immutable capture](../../raw/sources/SRC-0135-kalshi-websocket-connection-2026-12-16.md). Previous version [SRC-0026](SRC-0026-websocket-connection.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the channel documentation and AsyncAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do WebSocket subscriptions handle repeated commands and recovery from order book gaps?

## Findings and Important Claims

- [CLM-0098] Kalshi requires authentication during the WebSocket handshake even for channels carrying public market data. [SRC-0135, lines 15–18]
- [CLM-0099] Clients assign command IDs. Subscription changes use server-assigned subscription IDs. The `market_id` and `market_ids` UUID selectors apply to the ticker channel. [SRC-0135, lines 25–37, 311–345]
- [CLM-0100] `send_initial_snapshot` can seed the ticker channel, and `use_yes_price` is an orderbook-channel migration flag that defaults to false in this capture. [SRC-0135, lines 351–389]
- [CLM-0394] WebSocket handshake 429 `too_many_requests` can indicate excessive connection attempts or reaching the simultaneous connection limit. [SRC-0135, lines 20–23]
- [CLM-0395] Each connection has at most one subscription per channel. A repeated subscribe addresses the same subscription and can change filters according to the channel. [SRC-0135, lines 25–37]
- [CLM-0396] A conflated book sequence gap calls for replacement snapshots for every subscribed market or unsubscribing and resubscribing. Repeating subscribe alone does not resynchronize the books. [SRC-0135, lines 425–432]

## Limitations

Clocks on conflated updates can decrease and cannot reliably identify duplicates across connections. Repeating a subscription alone leaves a gap unresolved [SRC-0135, lines 643–656].

## Related Evidence and Conflicts

Command fields depend on the channel. A book subscription requires ticker selection, and the regular lifecycle channel ignores valid update requests. [SRC-0069, lines 9–20] [SRC-0127, lines 17–22]

## Relevance to Invariant and Open Questions

Invariant can assess continuity within a subscription. Establishing recovery requires evidence of fresh snapshots across the affected markets or a new subscription.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
