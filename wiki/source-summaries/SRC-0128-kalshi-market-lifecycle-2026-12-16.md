---
page_id: SOURCE-SUMMARY-0127
title: Kalshi Market Lifecycle, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0128
sources:
- SRC-0128
- SRC-0129
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-lifecycle
---

# Kalshi Market Lifecycle, 2026-12-16 capture

## Citation

SRC-0128 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/getting_started/market_lifecycle.md) · [Immutable capture](../../raw/sources/SRC-0128-kalshi-market-lifecycle-2026-12-16.md). Previous version [SRC-0078](SRC-0078-kalshi-market-lifecycle-2026-12-03.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the published guide. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How do individual market transitions, event completion and milestone corrections appear in REST and WebSocket data?

## Findings and Important Claims

- [CLM-0110] REST market statuses include `initialized`, `active`, `inactive`, `closed`, `determined`, `disputed`, `amended`, and `finalized`. [SRC-0128, lines 19–32]
- [CLM-0271] Initial scheduled opening changes initialized to active without an activated WebSocket event. Reactivation and reopening have explicit lifecycle notices. [SRC-0128, lines 44–60, 133–139]
- [CLM-0272] Milestone ticker-link edits can emit a best-effort update. Kalshi recommends paged REST scans with overlap and deduplication by milestone ID and revision. [SRC-0128, lines 103–127]
- [CLM-0371] Determination starts a dispute window and amendment restarts the timer. The market’s settled message corresponds to REST finalized with payout complete and `settlement_ts` populated. [SRC-0128, lines 25–32, 59–60, 73–79, 129]
- [CLM-0372] After close a new or still-resting order request gets REST 409 `market_inactive` or FIX `MARKET_INACTIVE`. After automatic cancellation, cancel, amend or decrease gets REST 404 `not_found` or FIX `NOT_FOUND`. Batch cancellation reports the item error inside HTTP 200. [SRC-0128, lines 81–83]
- [CLM-0373] Event listing status matches any qualifying child. The regular lifecycle channel emits `event_finalized` only after the final child’s settled message, excluding combo and cover events. [SRC-0128, lines 91–101, 141–143]

## Limitations

A milestone correction can be missed even with consecutive sequence numbers. A settled event search can match just one settled child [SRC-0128, lines 111–127, 143].

## Related Evidence and Conflicts

The settlement guide describes automatic payout after determination and allows variable timing. It does not make the initial result final. [SRC-0129, lines 17–29]

## Relevance to Invariant and Open Questions

Invariant can distinguish a search result from evidence of complete settlement. Confidence in milestone history also depends on independent checks for missed revisions.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
