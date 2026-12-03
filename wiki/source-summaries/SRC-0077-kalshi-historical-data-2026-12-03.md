---
page_id: SOURCE-SUMMARY-0076
title: Kalshi Historical Data, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0077
sources:
- SRC-0077
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Historical Data, December 2026 capture

## Citation

SRC-0077 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/getting_started/historical_data.md) · [Immutable capture](../../raw/sources/SRC-0077-kalshi-historical-data-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0270] Kalshi routes markets settled before market_settled_ts to historical markets, while older event and series records remain on their original routes. [SRC-0077, Overview lines 9–22, cutoffs lines 24–35, impacted live routes lines 50–67]

## Limitations

- Live nested market lists can omit cutoff markets. The buffered whole-event handoff is for positions, not markets. Cutoffs differ by type.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0033](SRC-0033-historical-data.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
