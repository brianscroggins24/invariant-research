---
page_id: SOURCE-SUMMARY-0070
title: Kalshi Market and Event Lifecycle Channel
page_type: source-summary
status: superseded
created_at: '2026-12-03'
updated_at: '2026-12-16'
source_id: SRC-0071
sources:
- SRC-0071
related_pages:
- PLATFORM-0002
tags:
- kalshi
- market-discovery
---

# Kalshi Market and Event Lifecycle Channel

> Historical capture. See [SRC-0127](SRC-0127-kalshi-market-and-event-lifecycle-2026-12-16.md) for the December 16 revision. Claim IDs shared across versions now point to the later evidence. Use the original capture for historical wording.

## Citation

SRC-0071 · Kalshi · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.kalshi.com/websockets/market-and-event-lifecycle.md) · [Immutable capture](../../raw/sources/SRC-0071-kalshi-market-and-event-lifecycle-channel.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Kalshi documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0260] The market_lifecycle_v2 channel carries regular market creation and state events and event creation, excludes KXMVE and KXRFQ, and has no ticker filter. [SRC-0071, Requirements, lines 7–14 and creation schema lines 306–447]
- [CLM-0261] The metadata_updated schema exposes optional strike_type, floor_strike, cap_strike, custom_strike and yes_sub_title on the identified market. [SRC-0071, Metadata Updated schema, lines 597–742. Compare creation rules, lines 396–423, and grid update, lines 455–503]
- [CLM-0262] A milestone_updated message supplies the milestone ID, Unix-microsecond revision and complete public milestone object after a public field changes. [SRC-0071, receiveMilestoneUpdated, lines 929–1059]

## Limitations

- Creation metadata and open_ts do not prove the market is currently open. No startup inventory or replay is documented.
- No stated coverage of primary/secondary rule text or general titles. No frequency or universal no-change claim.
- No guarantee of historical membership or complete delivery.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/kalshi.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
