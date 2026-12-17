---
page_id: SOURCE-SUMMARY-0097
title: Kalshi Get Positions
page_type: source-summary
status: reviewed
created_at: '2026-12-12'
updated_at: '2026-12-16'
source_id: SRC-0098
sources:
- SRC-0098
- SRC-0077
- SRC-0118
related_pages:
- PLATFORM-0002
tags:
- kalshi
- portfolio
- reconciliation
---

# Kalshi Get Positions

## Citation

SRC-0098 · Kalshi · Retrieved 2026-12-12. Publication or page-level update date not stated (OpenAPI spec version `3.40.0`). [Canonical artifact](https://docs.kalshi.com/api-reference/portfolio/get-positions.md) · [Immutable capture](../../raw/sources/SRC-0098-kalshi-get-positions.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Document the authenticated `GET /portfolio/positions` contract for inspecting open, closed-unsettled, and unarchived settled positions on Kalshi direct member accounts. Evidence is the complete publisher Markdown/OpenAPI artifact, not runtime verification.

## API Behavior, Authentication, and Mutable Limits

- **Request & Filtering**: Defaults to `settlement_status=unsettled` (including closed markets awaiting determination or settlement, which may retain non-zero quantities and cost basis). Supports `settlement_status=settled|all`, `count_filter=position` (non-zero net holdings) or `total_traded` (comma-separated OR), `ticker`, single `event_ticker` (`ticker` takes precedence over `event_ticker`), `sort_by=event_ticker`, `subaccount`, `exchange_index`, `cursor`, and `limit` (1–1000, default 100). [SRC-0098, lines 15–23, 140–257]
- **Pagination Semantics**: Pages count **`event_positions`**, not `market_positions`; every matching market position for those events is returned, so `market_positions` may exceed `limit`. Cursors are specific to `settlement_status`, and filters/`sort_by` must remain unchanged while paginating. Archived positions move to `GET /historical/positions`. [SRC-0098, lines 17, 21, 181–198]
- **Response Fields**: `MarketPosition` requires `ticker`, `exchange_index`, `total_traded_dollars`, signed `position_fp` (positive YES, negative NO, zero flat; 2-decimal `FixedPointCount`), `market_exposure_dollars` (remaining cost basis excluding fees, not mark-to-market value), `realized_pnl_dollars` (**before fees**), separate `fees_paid_dollars`, `last_updated_ts`, and `netting_enabled`. `EventPosition` aggregates matching positions in the event. [SRC-0098, lines 259–365, 390–398]
- **Authentication & Account Scope**: Requires signed API-key headers (`KALSHI-ACCESS-*`, RSA-PSS/SHA-256 or Ed25519) or authorized partner OAuth token (`read::compliance_partner`). Direct member accounts only; FCM accounts receive `403 permission_denied` and must use `GET /fcm/positions`. [SRC-0098, lines 25–27, 174–178, 418–444]

## Main Findings and Important Claims

- [CLM-0305] `GET /portfolio/positions` defaults to unsettled positions (including closed markets awaiting determination or settlement), paginates by `event_positions` rather than `market_positions`, supports `count_filter=position` for non-zero net holdings and `settlement_status=unsettled|settled|all`, and routes archived positions to `GET /historical/positions`. [SRC-0098, lines 15–23, 140–220]
- [CLM-0306] Kalshi `MarketPosition` reports signed fixed-point `position_fp` (positive YES, negative NO, zero flat), `market_exposure_dollars` (remaining cost basis excluding fees), `realized_pnl_dollars` before fees, separate `fees_paid_dollars`, `exchange_index`, and `netting_enabled`; FCM accounts receive `403 permission_denied` and use `GET /fcm/positions`. [SRC-0098, lines 27, 283–333]

## Limitations and Documented Ambiguities

- Does not reflect real-time trading status of a market—callers must check `GET /markets/{ticker}` for market `status`. [SRC-0098, line 15]
- Without `count_filter`, fully exited positions with historical P&L or fees can be returned. [SRC-0098, line 19]
- Does not document read-after-write consistency delay after a fill or guarantee an atomic snapshot across paginated pages.

## Relevance to Invariant

Establishes the exact position-reconciliation schema (including signed `position_fp`, fee separation from `realized_pnl_dollars`, and event-based paging) needed to detect orphan/legged positions after restarts or disconnects.

## Conflicts With Existing Knowledge

None identified. Complements `SRC-0077` (historical cutoff) and `SRC-0118` in [Kalshi](../platforms/kalshi.md).

## Review Notes

Documentary evidence only. Reviewed in bounded consistency pass and promoted to `reviewed` under user authorization on 2026-12-12. Nothing here establishes runtime behavior beyond the captured document's scope.
