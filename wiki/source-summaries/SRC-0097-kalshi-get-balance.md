---
page_id: SOURCE-SUMMARY-0096
title: Kalshi Get Balance
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-12'
source_id: SRC-0097
sources:
- SRC-0097
related_pages:
- PLATFORM-0002
tags:
- kalshi
- portfolio
- reconciliation
- rate-limits
---

# Kalshi Get Balance

## Citation

SRC-0097 · Kalshi · Retrieved 2026-12-12. Publication or page-level update date not stated (OpenAPI spec version `3.40.0`). [Canonical artifact](https://docs.kalshi.com/api-reference/portfolio/get-balance.md) · [Immutable capture](../../raw/sources/SRC-0097-kalshi-get-balance.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document the authenticated `GET /portfolio/balance` contract for member cash and portfolio valuation reconciliation. Evidence is the complete publisher Markdown/OpenAPI artifact, not runtime verification.

## API Behavior, Authentication, and Mutable Limits

- **Request & Scoping**: Accepts optional `subaccount` (`0` for primary, `1–63` for subaccounts; defaults to `0`) and optional `exchange_index` (exchange shard identifier). When `exchange_index` is omitted, `balance` and `portfolio_value` aggregate across all exchange shards. When `exchange_index` is supplied and `subaccount` is omitted, `balance` sums across all subaccounts on that shard; pass `subaccount=0` for primary-only on that shard. Subaccount-restricted keys always read their locked subaccount and omit `balance_breakdown`. [SRC-0097, lines 15, 111–119, 137–152]
- **Response Fields**: Requires `balance` (int64 cents), `balance_dollars` (`FixedPointDollars`, up to 6 decimals in responses), deprecated `portfolio_value` (int64 cents rounded down—use `portfolio_value_dollars`), and `updated_ts` (Unix timestamp). Optional `balance_breakdown` lists `{exchange_index, balance}` across every shard including zero balances, unaffected by `subaccount` and `exchange_index` filters. [SRC-0097, lines 153–219]
- **Authentication**: Requires `KALSHI-ACCESS-KEY`, `KALSHI-ACCESS-SIGNATURE` (Base64 RSA-PSS/SHA-256 or Ed25519 over `timestamp + method + path`), and `KALSHI-ACCESS-TIMESTAMP` (ms); also accepts keys with `read::portfolio_balance` scope. [SRC-0097, lines 15, 131–134, 245–263]
- **Dedicated Rate Limit (Mutable)**: Separate bucket from the general Read budget—**1 req/s** for Basic and Advanced tiers, **5 req/s** for higher tiers, with **no burst**. Kalshi advises reacting to fills, settlements, and transfers (e.g., User Fills WebSocket) instead of polling. [SRC-0097, lines 19, 102–109]

## Main Findings and Important Claims

- [CLM-0303] `GET /portfolio/balance` returns available balance in cents and fixed-point dollars, fixed-point portfolio value, `updated_ts`, and per-exchange-index `balance_breakdown` (omitted for subaccount-restricted keys); balance and portfolio value aggregate all exchange shards unless `exchange_index` is supplied. [SRC-0097, lines 15, 153–201]
- [CLM-0304] `GET /portfolio/balance` has a dedicated rate-limit bucket separate from the Read budget: 1 request/second on Basic and Advanced tiers and 5 requests/second on higher tiers, with zero burst; Kalshi advises reacting to fills, settlements, and transfers rather than polling balance. [SRC-0097, lines 19, 102–109]

## Limitations and Documented Ambiguities

- `balance_breakdown` uses portfolio valuation snapshots; separate requests may reflect different stages of transfer processing, and entry counts can differ from `GET /portfolio/subaccounts/balances`. [SRC-0097, line 17]
- Rate limits, API schemas, and deprecation timelines are mutable and require runtime confirmation against the operator's account tier.
- Does not establish atomic snapshot consistency between `GET /portfolio/balance` and concurrent `GET /portfolio/positions` or `GET /portfolio/orders` calls.

## Relevance to Invariant

Establishes the documented cash-reconciliation endpoint, exchange-shard scoping, and strict 1 req/s no-burst rate bucket required for fail-closed startup recovery and risk accounting on Kalshi.

## Conflicts With Existing Knowledge

None identified. Complements `SRC-0040`, `SRC-0057`, and `SRC-0082` in [Kalshi](../platforms/kalshi.md).

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
