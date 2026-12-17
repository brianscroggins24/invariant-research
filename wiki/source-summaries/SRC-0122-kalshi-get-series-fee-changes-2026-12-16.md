---
page_id: SOURCE-SUMMARY-0121
title: Kalshi Get Series Fee Changes, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0122
sources:
- SRC-0122
- SRC-0116
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-series-fee-changes
---

# Kalshi Get Series Fee Changes, 2026-12-16 capture

## Citation

SRC-0122 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/exchange/get-series-fee-changes.md) · [Immutable capture](../../raw/sources/SRC-0122-kalshi-get-series-fee-changes-2026-12-16.md). Previous version [SRC-0028](SRC-0028-get-series-fee-changes.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How can a series fee schedule be separated into pending and effective changes?

## Findings and Important Claims

- [CLM-0104] Get Series Fee Changes accepts optional `series_ticker` and `show_historical` query parameters. Its `series_fee_change_arr` response entries contain id, `series_ticker`, `fee_type`, `fee_multiplier` and `scheduled_ts`. [SRC-0122, lines 82–99, 113–148]
- [CLM-0105] Get Series Fee Changes lists quadratic, `quadratic_with_maker_fees`, `quadratic_with_combo_maker_fees` and flat as fee types. [SRC-0122, lines 161–173]
- [CLM-0359] Get Series Fee Changes defaults to pending changes. Setting `show_historical=true` includes changes that have taken effect. [SRC-0122, lines 15, 77–80, 92–98]

## Limitations

The historical option includes effective changes without specifying how far back coverage extends [SRC-0122, line 15 and lines 92–99].

## Related Evidence and Conflicts

The event schedule covers pending changes only. A historical series entry cannot resolve earlier event-level exceptions. [SRC-0116, lines 15–17]

## Relevance to Invariant and Open Questions

Invariant can compare scheduled terms over time. A series record alone leaves the fee on a particular trade unresolved.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
