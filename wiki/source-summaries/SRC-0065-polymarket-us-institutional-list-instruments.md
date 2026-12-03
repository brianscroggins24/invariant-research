---
page_id: SOURCE-SUMMARY-0064
title: Polymarket US Institutional List Instruments
page_type: source-summary
status: reviewed
created_at: '2026-12-03'
updated_at: '2026-12-03'
source_id: SRC-0065
sources:
- SRC-0065
related_pages:
- PLATFORM-0003
tags:
- polymarket-us
- market-discovery
---

# Polymarket US Institutional List Instruments

## Citation

SRC-0065 · Polymarket US · Retrieved 2026-12-03. Publication or page-level update date not stated. [Canonical artifact](https://docs.polymarket.us/api-reference/referencedata/list-instruments.md) · [Immutable capture](../../raw/sources/SRC-0065-polymarket-us-institutional-list-instruments.md).

## Source Type and Selected Playbook

Official documentation, primary-platform authority. Primary playbook `official-documentation`. No secondary playbook used.

## Purpose and Evidence

Establish what Polymarket US documents on this surface and what remains outside its stated contract. Evidence is the complete publisher artifact, not runtime measurement.

## Main Findings and Important Claims

- [CLM-0247] Institutional List Instruments supports exact symbols, states and cursor pagination, 50 by default and up to 1,000 per request. [SRC-0065, Operation schema lines 49–86 and instrument fields lines 250–330]

## Limitations

- The state enum omits CLOSED while its prose describes the state. No atomic catalog or membership history established.

## Relevance to Invariant

This publisher evidence describes the indicated document surface. Invariant interpretation and integration questions are separated in the linked platform page.

## Conflicts With Existing Knowledge

See the explicit limitations above and the linked platform synthesis for cross-source conflicts.

## Wiki Pages Affected and Open Questions

See [the platform synthesis](../platforms/polymarket-us.md) for dated interpretation, unresolved questions and validation needs.

## Review Notes

Documentary evidence only. Current lifecycle status is recorded in frontmatter and the registries. Nothing here establishes runtime behavior beyond the document’s scope.
