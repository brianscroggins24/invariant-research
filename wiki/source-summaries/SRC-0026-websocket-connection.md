---
page_id: SOURCE-SUMMARY-0025
title: WebSocket Connection
page_type: source-summary
status: superseded
created_at: 2026-06-27
updated_at: '2026-12-16'
source_id: SRC-0026
sources:
  - SRC-0026
  - SRC-0069
  - SRC-0074
related_pages:
  - PLATFORM-0002
tags:
  - kalshi
  - official-documentation
  - websocket
  - authentication

---

# Source Summary

> Historical capture. See [SRC-0135](SRC-0135-kalshi-websocket-connection-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi documentation. "WebSocket Connection". Source ID: `SRC-0026`. Canonical URL: `https://docs.kalshi.com/websockets/websocket-connection.md`.

## Source Type

Official documentation / primary platform. This page documents a Kalshi API or websocket surface and should be treated as platform reference material.

## Purpose or Scope

The June capture describes authentication and commands on Kalshi’s main WebSocket connection.

## Key Facts and Important Claims

- [CLM-0098] The AsyncAPI root names the production host `external-api-ws.kalshi.com` with address `/`. The handshake requires API-key headers even for channels that carry public market data. [SRC-0026, lines 7–10, 34–40]
- [CLM-0099] Clients generate command IDs. The server assigns subscription IDs used to unsubscribe or modify a subscription. The command schema limits UUID selectors (`market_id` or `market_ids`) to the ticker channel. [SRC-0026, lines 63–77, 108–147, 415–446, 510–538, 565–627]
- [CLM-0100] The ticker channel supports `send_initial_snapshot`. The order-book channel’s `use_yes_price` setting selects the price convention on NO-side snapshots and deltas. The documented default is false, which uses NO prices. True reports those levels in YES prices. [SRC-0026, lines 148–190]

## Limitations

- The June capture announces a future default change and eventual removal of `use_yes_price` without effective dates. An already converted YES price requires no additional complement. [SRC-0026, lines 160–190]
- The December Quick Start gives the full production URL as `wss://external-api-ws.kalshi.com/trade-api/ws/v2`. A first book subscription that supplies only UUIDs can be acknowledged without producing snapshots or deltas. [SRC-0074, lines 18–36. SRC-0069, lines 9–15]

## Relevance to Invariant

- Preserve the channel and the pricing convention with the evidence used to interpret a book.
- The auth requirement matters for adapter design and credential handling.

## Comparison to Polymarket / `SRC-0004`

- Kalshi’s WebSocket requires authentication even for public market data, which is a venue-specific constraint that should not be assumed from Polymarket docs.
- The connection page does not support the `SRC-0004` claims about unthrottled parallel execution or same-block fill certainty.

## Open Questions

- When will Kalshi confirm the default change and the removal of `use_yes_price`?
- Should downstream code treat `send_initial_snapshot` as a bootstrapping helper only for ticker data?

## Review Notes

Kalshi published this Markdown documentation. The June 27, 2026 capture states no page-level update date. The `official-documentation` playbook applies.
