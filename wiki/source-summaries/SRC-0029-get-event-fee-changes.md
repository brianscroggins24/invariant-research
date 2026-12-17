---
page_id: SOURCE-SUMMARY-0028
title: Get Event Fee Changes
page_type: source-summary
status: superseded
created_at: 2026-06-27
updated_at: '2026-12-16'
source_id: SRC-0029
sources:
  - SRC-0029
related_pages: []
tags:
  - kalshi
  - official-documentation
  - fees

---

# Source Summary

> Historical capture. See [SRC-0116](SRC-0116-kalshi-get-event-fee-changes-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

Kalshi documentation. "Get Event Fee Changes". Source ID: `SRC-0029`. Canonical URL: `https://docs.kalshi.com/api-reference/events/get-event-fee-changes.md`.

## Source Type

Official documentation / primary platform. This page documents a Kalshi API or websocket surface and should be treated as platform reference material.

## Purpose or Scope

Documents event-level fee overrides and how they layer on top of the series fee structure.

## Key Facts

- Event fees are overrides layered on top of the parent series fee structure.
- If `fee_type_override` and `fee_multiplier_override` are null, the override is cleared and the series fee applies again.
- The response is paginated with `event_fee_changes` and `cursor`.

## Important Claims

- [CLM-0106] Event fee changes are overrides layered on series fees, and null override fields clear the event override so the series defaults apply again.
- [CLM-0107] The event fee-changes response is paginated with `event_fee_changes` and `cursor`, and each record includes event ticker, series ticker, override fields, and scheduled effective time.

## Limitations

- The June operation describes scheduled overrides and a `scheduled_ts` field. It gives no guarantee that already effective changes remain queryable. [SRC-0029, lines 64–82, 119–172]
- The endpoint is mutable because future overrides can be scheduled.

## Relevance to Invariant

- Critical for modeling inheritance from series to event.
- Important for adapter logic that needs to distinguish default fees from event overrides.

## Comparison to Polymarket / `SRC-0004`

- Kalshi explicitly models fee inheritance and override clearing; do not assume the same pattern from Polymarket docs.
- This page does not establish anything about multi-leg execution or arbitrage settlement.

## Open Questions

- Should downstream code store effective fees separately from scheduled overrides?
- How should a null override be represented internally so that inheritance remains explicit?

## Review Notes

Kalshi published this Markdown documentation. The June 27, 2026 capture states no page-level update date. The `official-documentation` playbook applies.
