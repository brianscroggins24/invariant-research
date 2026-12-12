---
page_id: SOURCE-SUMMARY-0100
title: Kalshi User Fills WebSocket
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-12'
source_id: SRC-0101
sources:
- SRC-0101
related_pages:
- PLATFORM-0002
tags:
- kalshi
- websocket
- fills
- execution
---

# Kalshi User Fills WebSocket

## Citation

SRC-0101 · Kalshi · Retrieved 2026-12-12. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/websockets/user-fills.md) · [Immutable capture](../../raw/sources/SRC-0101-kalshi-user-fills-websocket.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document Kalshi's private authenticated `fill` WebSocket channel for real-time fill notifications and post-fill position tracking. Evidence is the complete publisher Markdown/AsyncAPI artifact, not runtime verification.

## Channel Behavior, Authentication, and Schema

- **Subscription & Filtering**: Requires API-key authentication during the WebSocket handshake (`wss://external-api-ws.kalshi.com`, channel `fill`). `market_ticker`/`market_tickers` is optional—omitting it subscribes to all user fills. Supports `update_subscription` with `add_markets` and `delete_markets`. Adding markets to an unfiltered subscription narrows it to only those markets; deleting the last market removes the filter and restores all-fills delivery. [SRC-0101, lines 17–22, 57–63, 407–415]
- **Message Envelope & Payload**: Sends `type: "fill"`, `sid` (subscription ID), optional `sending_ts_ms` (Unix ms queued at network layer), and `msg` requiring `trade_id` (UUID), `order_id` (UUID), `market_ticker`, `exchange_index`, `is_taker`, `side`, `yes_price_dollars`, `count_fp` (2 decimals), `fee_cost` (microcent-precision fixed-point dollars in schema extension), `action` (legacy enum including empty string `""` when unknown), `post_position_fp` (fixed-point position after fill), `purchased_side`, `outcome_side`, `book_side`, deprecated `ts`, and `ts_ms` (Unix ms). Optional fields include `client_order_id` and `subaccount`. [SRC-0101, lines 77–207, 209–390]

## Main Findings and Important Claims

- [CLM-0311] Kalshi's authenticated `fill` WebSocket channel pushes private fill notifications immediately on execution; omitting `market_ticker`/`market_tickers` subscribes to all fills, while `add_markets` narrows an unfiltered subscription and removing the last market via `delete_markets` restores all-fills delivery. [SRC-0101, lines 17–22, 32, 63]
- [CLM-0312] User Fills WebSocket messages carry `type: "fill"`, `sid`, optional `sending_ts_ms`, and a `msg` payload with `trade_id`, `order_id`, optional `client_order_id`, `market_ticker`, `exchange_index`, `is_taker`, `yes_price_dollars`, `count_fp`, `fee_cost`, `post_position_fp`, `outcome_side`, `book_side`, and `ts_ms`, with no `seq` field in the documented payload schema. [SRC-0101, lines 77–207, 209–361]

## Limitations and Documented Ambiguities

- **No sequence number or replay contract**: Unlike `orderbook_delta` (`SRC-0069`), the documented `fill` payload schema has no `seq` field and no replay across WebSocket disconnects. *Invariant interpretation*: missed fills across a disconnect must be reconciled via `GET /portfolio/fills` (`SRC-0100`) and `GET /portfolio/positions` (`SRC-0098`).
- `client_order_id` is marked optional on the fill payload, and `sending_ts_ms` is optional. The included JSON example payload (lines 364–389) is illustrative rather than a contractual guarantee.
- "Updates sent immediately when your orders are filled" is descriptive prose, not a numeric latency SLA or ordering guarantee relative to REST write responses or `orderbook_delta` frames.

## Relevance to Invariant

Documents the real-time private fill feed (including `client_order_id`, `fee_cost`, and `post_position_fp`) while revealing a key safety boundary: lack of `seq`/replay means the execution engine must never rely on this stream alone across disconnects without REST fill/position reconciliation.

## Conflicts With Existing Knowledge

None identified. Complements `SRC-0069` (orderbook updates) and `SRC-0074` (WebSocket quick start) in [Kalshi](../platforms/kalshi.md).

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
