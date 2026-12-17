---
page_id: SOURCE-SUMMARY-0100
title: Kalshi User Fills WebSocket
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-16'
source_id: SRC-0101
sources:
- SRC-0101
- SRC-0074
- SRC-0098
- SRC-0100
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
- **Message Envelope & Payload**: Sends `type: "fill"`, `sid` (subscription ID), optional `sending_ts_ms` (Unix ms queued at network layer), and `msg` requiring `trade_id` (UUID), `order_id` (UUID), `market_ticker`, `exchange_index`, `is_taker`, `side`, `yes_price_dollars`, `count_fp` (2 decimals), `fee_cost` (fixed-point dollars), `action` (legacy enum including empty string `""` when unknown), `post_position_fp` (fixed-point position after fill), `purchased_side`, `outcome_side`, `book_side`, deprecated `ts`, and `ts_ms` (Unix ms). Optional fields include `client_order_id` and `subaccount`. [SRC-0101, lines 77–207, 209–390]

## Main Findings and Important Claims

- [CLM-0311] Kalshi's authenticated `fill` WebSocket channel pushes private fill notifications immediately on execution; omitting `market_ticker`/`market_tickers` subscribes to all fills, while `add_markets` narrows an unfiltered subscription and removing the last market via `delete_markets` restores all-fills delivery. [SRC-0101, lines 17–22, 32, 63]
- [CLM-0312] User Fills WebSocket messages carry `type: "fill"`, `sid`, optional `sending_ts_ms`, and a `msg` payload with `trade_id`, `order_id`, optional `client_order_id`, `market_ticker`, `exchange_index`, `is_taker`, `yes_price_dollars`, `count_fp`, `fee_cost`, `post_position_fp`, `outcome_side`, `book_side`, and `ts_ms`, with no `seq` field in the documented payload schema. [SRC-0101, lines 77–207, 209–361]

## Limitations and Documented Ambiguities

- The documented envelope and payload contain no `seq` field. This page gives no replay guarantee after disconnect. The connection guide says previous subscriptions and identifiers are lost on reconnect. [SRC-0101, lines 209–361. SRC-0074, lines 253–255]
- The `fee_cost` serializer name mentions microcents. The field description specifies fixed-point dollars without promising a particular number of decimal places. [SRC-0101, lines 313–318]
- `client_order_id` is marked optional on the fill payload, and `sending_ts_ms` is optional. The included JSON example payload (lines 364–389) is illustrative rather than a contractual guarantee.
- "Updates sent immediately when your orders are filled" is descriptive prose, not a numeric latency SLA or ordering guarantee relative to REST write responses or `orderbook_delta` frames.

## Relevance to Invariant

After an interruption, the stream alone cannot establish completeness. A reconciliation can compare fill IDs and order IDs with REST fills and inspect positions separately, respecting historical cutoffs and account scope. [SRC-0101, lines 229–264. SRC-0100, lines 15–18, 213–246. SRC-0098, lines 15–27]

## Conflicts With Existing Knowledge

Book sequence checks cannot establish continuity of private fills. See [Kalshi](../platforms/kalshi.md) for channel-specific limits.

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
