---
page_id: SOURCE-SUMMARY-0019
title: Get Event
page_type: source-summary
status: superseded
created_at: 2026-06-27
updated_at: '2026-12-16'
source_id: SRC-0020
sources:
  - SRC-0020
related_pages: []
tags:
  - kalshi
  - official-documentation
  - events
  - event-model

---

# Source Summary

> Historical capture. See [SRC-0117](SRC-0117-kalshi-get-event-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi documentation. "Get Event". Source ID: `SRC-0020`. Canonical URL: `https://docs.kalshi.com/api-reference/events/get-event.md`.

## Source Type

Official documentation / primary platform. This page documents a Kalshi API or websocket surface and should be treated as platform reference material.

## Purpose or Scope

Defines an event, its relation to a series, and how the API optionally nests markets inside the event response.

## Key Facts

- An event is a real-world occurrence that can be traded on, and it contains one or more markets.
- The response exposes `event_ticker`, `series_ticker`, `collateral_return_type`, `mutually_exclusive`, `settlement_sources`, and fee overrides.
- The event record remains available after its markets move to the archive. `with_nested_markets=true` nests the eligible markets in the event object. The response excludes child markets settled before the historical cutoff. [SRC-0020, lines 7–9, 89–96, 127–135]

## Important Claims

- [CLM-0082] An event is a real-world occurrence that can contain one or more markets, and `with_nested_markets=true` nests those markets in the event response.
- [CLM-0083] The EventData schema exposes `event_ticker`, `series_ticker`, `collateral_return_type`, `mutually_exclusive`, `settlement_sources`, `fee_type_override`, and `fee_multiplier_override`.
- [CLM-0084] The June description allows at most one YES resolution when `mutually_exclusive` is true and says multiple YES resolutions are possible when false. It gives no guarantee that a market in the event must resolve YES. [SRC-0020, lines 165–169]

## Limitations

- The page does not define a standalone event lifecycle separate from market lifecycle.
- The June response schema deprecates the top-level `markets` field in favor of nested `event.markets`. [SRC-0020, lines 118–135, 191–199]

## Relevance to Invariant

- This is the key page for modeling the series→event→market hierarchy.
- The fee override fields matter for fee inheritance and adapter refresh logic.

## Comparison to Polymarket / `SRC-0004`

- Kalshi events are not the same thing as Polymarket conditions or event collections.
- The page does not support any claim that multi-leg strategies execute atomically.

## Open Questions

- Should event-level fee overrides be treated as mutable runtime configuration in downstream systems?
- How should older markets that fell past the historical cutoff be merged with nested event data?

## Review Notes

Kalshi published this Markdown documentation. The June 27, 2026 capture states no page-level update date. The `official-documentation` playbook applies.
