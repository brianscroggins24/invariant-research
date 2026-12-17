---
page_id: SOURCE-SUMMARY-0099
title: Kalshi Get Fills
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-16'
source_id: SRC-0100
sources:
- SRC-0100
related_pages:
- PLATFORM-0002
tags:
- kalshi
- fills
- reconciliation
- fees
---

# Kalshi Get Fills

## Citation

SRC-0100 · Kalshi · Retrieved 2026-12-12. Publication or page-level update date not stated (OpenAPI spec version `3.40.0`). [Canonical artifact](https://docs.kalshi.com/api-reference/portfolio/get-fills.md) · [Immutable capture](../../raw/sources/SRC-0100-kalshi-get-fills.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document the authenticated `GET /portfolio/fills` endpoint for trade-execution history, per-fill fee auditing, and P&L reconciliation. Evidence is the complete publisher Markdown/OpenAPI artifact, not runtime verification.

## API Behavior, Authentication, and Mutable Limits

- **Request & Filtering**: Accepts optional `ticker` (comma-separated list of up to 100 tickers), `order_id`, `min_ts`/`max_ts` (Unix timestamps), `limit` (1–1000, default 100), `cursor`, `subaccount` (defaults to all subaccounts when omitted on unrestricted keys), and `exchange_index`. Fills before the historical cutoff live on `GET /historical/fills`. [SRC-0100, lines 15–17, 95–199]
- **Response Fields**: `Fill` requires `fill_id` (legacy `trade_id`), `exchange_index`, `order_id`, `ticker` (legacy `market_ticker`), canonical `outcome_side` (`yes` | `no`) and `book_side` (`bid` = YES, `ask` = NO), `count_fp`, `yes_price_dollars`, `no_price_dollars`, `is_taker`, and `fee_cost` (`FixedPointDollars`, up to 6 decimal places in responses). Also exposes `created_time`, legacy `ts`, and optional `subaccount_number`. Legacy `side` and `action` are deprecated (not removed before May 28, 2026). [SRC-0100, lines 201–370]
- **Authentication & Account Scope**: Requires signed API-key headers (`KALSHI-ACCESS-*`, RSA-PSS/SHA-256 or Ed25519) or authorized partner OAuth token (`read::compliance_partner`). Direct member accounts only; FCM accounts receive `403 permission_denied` and use `GET /fcm/fills`. [SRC-0100, lines 16–18, 124–128, 371–397]

## Main Findings and Important Claims

- [CLM-0309] `GET /portfolio/fills` returns authenticated member trade fills filtered by up to 100 comma-separated tickers, `order_id`, `min_ts`, `max_ts`, `subaccount`, or `exchange_index`; fills before the historical cutoff live on `GET /historical/fills`, and FCM accounts receive `403 permission_denied`. [SRC-0100, lines 15–18, 95–199]
- [CLM-0310] Kalshi `Fill` records require `fill_id` (legacy `trade_id`), `order_id`, `exchange_index`, `ticker`, canonical `outcome_side` and `book_side`, fixed-point `count_fp`, `yes_price_dollars`, `no_price_dollars`, `is_taker`, and fixed-point `fee_cost` in dollars. [SRC-0100, lines 213–330]

## Limitations and Documented Ambiguities

- REST fills carry `order_id` but omit `client_order_id`. The required `trade_id` is the legacy alias of `fill_id`, and `market_ticker` is the legacy alias of `ticker`. [SRC-0100, lines 213–246, 247–330]
- Sort order and read-after-write visibility lag are not explicitly specified on this page.
- `fee_cost` reports the realized fee on a fill but does not disclose the underlying market-level fee rate formula.

## Relevance to Invariant

The per-fill quantity, liquidity role and fee support analysis of [partial fills](../strategies/arbitrage-and-execution-risk.md#partial-fills). The live endpoint routes older fills to a separate historical endpoint. [SRC-0100, lines 15–18, 213–246, 297–319]

## Conflicts With Existing Knowledge

This capture documents live REST fill records. The separate archive schema and the completeness of a recovery interval require further evidence.

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
