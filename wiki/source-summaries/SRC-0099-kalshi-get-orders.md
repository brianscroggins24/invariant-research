---
page_id: SOURCE-SUMMARY-0098
title: Kalshi Get Orders
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-16'
source_id: SRC-0099
sources:
- SRC-0099
- SRC-0121
- SRC-0131
related_pages:
- PLATFORM-0002
tags:
- kalshi
- orders
- reconciliation
---

# Kalshi Get Orders

## Citation

SRC-0099 · Kalshi · Retrieved 2026-12-12. Publication or page-level update date not stated (OpenAPI spec version `3.40.0`). [Canonical artifact](https://docs.kalshi.com/api-reference/orders/get-orders.md) · [Immutable capture](../../raw/sources/SRC-0099-kalshi-get-orders.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document the authenticated `GET /portfolio/orders` endpoint for listing resting, canceled, and executed orders during crash recovery and order-lifecycle reconciliation. Evidence is the complete publisher Markdown/OpenAPI artifact, not runtime verification.

## API Behavior, Authentication, and Mutable Limits

- **Request & Filtering**: Lists orders newest-first by creation time. Supports `ticker` OR comma-separated `event_ticker` (max 100; cannot be combined with `ticker`), `min_ts`/`max_ts` (Unix creation timestamps), exact `status` (`resting`, `canceled`, or `executed`), `limit` (1–1000, default 100), `cursor`, `subaccount` (defaults to all subaccounts when omitted on unrestricted keys), and `exchange_index`. [SRC-0099, lines 15, 90–206]
- **Historical Cutoff Routing**: Orders canceled or fully executed before the historical cutoff are only available via `GET /historical/orders`; `resting` orders always remain available here. [SRC-0099, line 16]
- **Response Fields & Direction Vocabulary**: `Order` requires `order_id`, `user_id`, `client_order_id`, `ticker`, canonical `outcome_side` (`yes` | `no`) and `book_side` (`bid` = YES, `ask` = NO), `type` (`limit` | `market`), `status`, `yes_price_dollars`, `no_price_dollars`, `fill_count_fp`, `remaining_count_fp`, `initial_count_fp`, `taker_fill_cost_dollars`, `maker_fill_cost_dollars`, `taker_fees_dollars`, and `maker_fees_dollars`. Legacy `side` and `action` are deprecated (documented not to be removed before May 28, 2026). `cancel_order_on_pause` is not returned by order reads. [SRC-0099, lines 220–379, 392–401]
- **Authentication**: Requires signed API-key headers (`KALSHI-ACCESS-*`, RSA-PSS/SHA-256 or Ed25519). [SRC-0099, lines 113–116, 460–478]

## Main Findings and Important Claims

- [CLM-0307] `GET /portfolio/orders` lists orders newest-first by creation time with exact statuses `resting`, `canceled`, or `executed`; `ticker` and `event_ticker` cannot be combined, and orders canceled or fully executed before the historical cutoff move to `GET /historical/orders` while resting orders remain live. [SRC-0099, lines 15–16, 118–160]
- [CLM-0308] Kalshi `Order` responses require `order_id`, `client_order_id`, `ticker`, canonical `outcome_side` (`yes`/`no`) and `book_side` (`bid`=yes, `ask`=no) replacing deprecated `action`/`side`, fixed-point fill/remaining/initial counts, and separate taker and maker fill cost and fee dollar fields. [SRC-0099, lines 220–340, 392–401]

## Limitations and Documented Ambiguities

- The listed query parameters exclude `client_order_id`. Filters such as `ticker` and `min_ts` are optional. Matching the client ID locally is one way to identify candidate rows. [SRC-0099, lines 90–99, 118–160, 183–206]
- Does not state read-after-write propagation latency or post-write visibility guarantees.
- Legacy deprecation dates and schemas remain mutable.

## Relevance to Invariant

Order rows show aggregate quantities plus fees and fill costs by role. A matching client ID alone cannot resolve an ambiguous write. Its uniqueness is scoped to open orders on a particular shard and subaccount, and it can change on amendment. [SRC-0099, lines 316–340. SRC-0131, lines 127–143]

## Conflicts With Existing Knowledge

The separate single-order reference warns of asynchronous reads. A recent change can briefly produce an older result or a 404. [SRC-0121, line 15]

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass (uncited external reference removed) and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
