---
page_id: SOURCE-SUMMARY-0115
title: Kalshi Get Event Fee Changes, 2026-12-16 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-16'
updated_at: '2026-12-16'
source_id: SRC-0116
sources:
- SRC-0116
- SRC-0122
related_pages:
- PLATFORM-0002
tags:
- kalshi
- get-event-fee-changes
---

# Kalshi Get Event Fee Changes, 2026-12-16 capture

## Citation

SRC-0116 · Kalshi · Retrieved 2026-12-16. No page-level publication date is stated. [Publisher](https://docs.kalshi.com/api-reference/events/get-event-fee-changes.md) · [Immutable capture](../../raw/sources/SRC-0116-kalshi-get-event-fee-changes-2026-12-16.md). Previous version [SRC-0029](SRC-0029-get-event-fee-changes.md).

## Source Type and Evidence

Official documentation from the platform. The `official-documentation` playbook applies to the endpoint description and OpenAPI schema. The evidence describes published behavior as of retrieval. No live accounts or operations were tested.

## Research Question

How are pending event fee overrides and reversions to series terms represented?

## Findings and Important Claims

- [CLM-0106] Event fees override the series fee structure. When both `fee_type_override` and `fee_multiplier_override` are null the override is cleared. [SRC-0116, lines 15–17, 170–185]
- [CLM-0107] The event fee-changes response is paginated with `event_fee_changes` and `cursor`, and each record includes event ticker, series ticker, override fields, and scheduled effective time. [SRC-0116, lines 88–99, 136–189]
- [CLM-0347] Get Event Fee Changes lists overrides that have yet to take effect, latest scheduled time first. [SRC-0116, lines 15–17, 78–86]

## Limitations

The overview describes both override fields becoming null together. The schema describes each separately, leaving the effect of clearing just one field ambiguous [SRC-0116, lines 15–17, 170–185].

## Related Evidence and Conflicts

The series endpoint has an explicit historical option. The event operation covers pending changes only. [SRC-0122, lines 15, 92–98] [SRC-0116, lines 15–17]

## Relevance to Invariant and Open Questions

Invariant can identify scheduled fee changes. Reconstructing a past override requires evidence beyond the pending schedule.

See [Kalshi](../platforms/kalshi.md) for the platform synthesis.
