---
page_id: SOURCE-SUMMARY-0077
title: Kalshi Market Lifecycle, December 2026 capture
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0078
sources:
- SRC-0078
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Market Lifecycle, December 2026 capture

> Historical capture. See [SRC-0128](SRC-0128-kalshi-market-lifecycle-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0078 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/getting_started/market_lifecycle.md) · [Immutable capture](../../raw/sources/SRC-0078-kalshi-market-lifecycle-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0271] Initial scheduled opening changes initialized to active without an activated WebSocket event. Reactivation and reopening have explicit lifecycle notices. [SRC-0078, Statuses and Transitions, lines 13–52. WebSocket, lines 77–89 and FAQ lines 124–126]
- [CLM-0272] Milestone ticker-link edits can emit a best-effort update. Kalshi recommends paged REST scans with overlap and deduplication by milestone ID and revision. [SRC-0078, Milestone updates, lines 89–114]

## Limitations

- Created does not prove open. Market lookup can briefly return 404 after the notification.
- A contiguous sequence does not rule out a missed milestone correction. A scan reconciles current revisions, not full historical revisions.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0031](SRC-0031-market-lifecycle.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
