---
page_id: SOURCE-SUMMARY-0090
title: Polymarket US Get Market Book, December 2026 capture
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0091
sources:
- SRC-0091
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Get Market Book, December 2026 capture

## Citation

SRC-0091 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/markets/get-market-book.md) · [Immutable capture](../../raw/sources/SRC-0091-polymarket-us-get-market-book-2026-12-03.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0296] The current retail book schema still declares Amount.value a string with the numeric example 123.45. lastPriceSample no longer has its previous deprecated marker. [SRC-0091, MarketStats and Amount lines 166–178, BookEntry lines 86–92]

## Limitations

- The schema/example discrepancy remains. Compare SRC-0049. The marker change does not establish field presence or actual emit behavior.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

December revision of [SRC-0049](SRC-0049-polymarket-us-get-market-book.md). The earlier version remains available for historical questions. The registry records the reciprocal version links.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
